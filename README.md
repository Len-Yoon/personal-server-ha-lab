# 🖥️ personal-server-ha-lab

**개인 서버의 DB가 실행되는 VM이 멈췄을 때, 대기 VM으로 쓰기 역할을 넘기고 데이터를 이어갈 수 있는지 검증한 프로젝트입니다.**

기존 [personal-server](https://github.com/Len-Yoon/personal-server)는 Intel N100 한 대에서 Portal, 뉴스 수집, 책·영상 메모, 차량관리 등 앱 일곱 개를 운영합니다. 기존 단일 구성에서는 앱이 사용하는 DB에 문제가 생기면 원래 실행 환경을 복구하거나 백업에서 데이터를 복원해야 했습니다. 이번에는 **같은 장비 안에 실행 환경을 하나 더 두고, DB를 처음부터 복원하지 않고도 대기 환경에서 서비스를 이어갈 수 있는 조건**을 확인하고 싶었습니다.

그래서 Windows의 Hyper-V에 Linux VM 두 대를 만들었습니다. A에는 앱과 PostgreSQL을 두고 쓰기를 허용했습니다. B에는 같은 DB의 변경 내역을 실시간으로 복제했습니다. A가 내려가면 B를 바로 켜는 대신, **기존 A가 다시 쓰지 못하는지 확인하고, B가 어디까지 데이터를 반영했는지 확인한 뒤, 검증을 통과한 한쪽에만 쓰기를 열도록** 복구 순서를 만들었습니다.

실제 N100에서는 A만 DB에 쓰고 B가 동기 복제하는 상태에서 앱 7개와 Portal을 복구했습니다. A를 중지하고 B를 쓰기 노드로 바꾼 뒤 새 A를 붙이는 과정은 격리 시험으로 검증했습니다. 실험 후에는 백업과 기동 기록을 보존하고 운영을 Windows·WSL2의 단일 K3s·Compose 구성으로 되돌렸습니다. 이 저장소에 이중화 코드와 검증 근거를 모아 두었습니다.

![N100의 공개 요청, 쓰기 권한과 PostgreSQL 복제 흐름](docs/images/n100-vm-architecture.svg)

| 빠르게 보기 | 내용 |
|---|---|
| **구성** | Hyper-V VM A·B, PostgreSQL 17 Active–Standby, Cloudflare Tunnel·Windows Caddy |
| **가장 어려웠던 점** | N100의 CPU·메모리·저장장치 안에서 평상시 운영과 장애 복구에 필요한 여유를 함께 확보하는 일 |
| **실제 운영** | A 단일 쓰기·B 동기 대기, 앱 7개와 내부 브로커 복구, Portal 외부 응답 확인 |
| **격리 장애 시험** | A 중지 → B 실제 승격 → 새 A를 대기로 재합류 → 논리 데이터 해시 대조 |
| **구조적 한계** | 두 VM이 N100의 전원·Windows·물리 저장장치를 공유함. 운영에서 앱과 외부 경로까지 이어지는 B 자동 전환은 확인 필요 |

[구조와 복구 흐름](#architecture) · [어려움과 배운 점](#lessons) · [검증 결과](#validation) · [면접 설명](#interview) · [재현 방법](#reproduction)

---

## 🎯 무엇을 검증하려 했나

<details open>
<summary><strong>평상시 운영, A 재기동, B 인계의 차이</strong></summary>

| 상황 | 기대하는 동작 | 확인해야 하는 이유 |
|---|---|---|
| 평상시 | A에서 앱을 실행하고 DB에 씀. B는 A가 보낸 변경을 반영함. | 앱과 쓰기를 한곳에서 처리하면 어느 데이터가 기준인지 분명해짐. |
| A를 다시 시작할 수 있음 | A가 쓰기를 이어받고, 중단된 앱 기동은 기존 기록에서 재개함. | 원격 명령의 응답이 끊겨도 일부 앱은 이미 실행됐을 수 있음. |
| A를 계속 사용할 수 없음 | A를 격리한 뒤 B를 새 쓰기 노드로 전환하고, B를 기준으로 대기 노드를 다시 만듦. | A와 B가 동시에 쓰면 두 DB의 데이터가 갈라질 수 있음. |

**쓰기 권한**은 복구 중 어느 VM의 DB에 앱이 데이터를 기록할 수 있는지 결정하는 운영 제어입니다. **WAL**은 PostgreSQL이 데이터 변경을 남기는 로그입니다. B는 이 로그를 받아 A의 변경을 따라갑니다. **승격**은 변경을 받아 적용하던 B를 직접 쓰기를 받는 노드로 바꾸는 작업입니다. **격리**는 이전 A가 판정 도중이나 승격 직후 다시 살아나 쓰기를 재개하지 못하도록 막는 단계입니다.

</details>

---

<a name="architecture"></a>

## 🏗️ 어떤 구조로 이중화했나

<details>
<summary><strong>🧱 N100 · Windows · Hyper-V · 앱 7개 배치</strong></summary>

| 계층 | 배치 | 역할 |
|---|---|---|
| 물리 호스트 | Intel N100 · Windows · Hyper-V | Linux VM 두 대와 운영 앞단 실행. 전원·스토리지·호스트 OS 공유 |
| 외부 진입점 | Cloudflare Tunnel · Windows Caddy | 공개 HTTPS 요청을 Active에서 제공하는 앱으로 전달 |
| Active | Linux VM A · PostgreSQL 17 | 앱 7개와 내부 브로커 실행. 운영 DB 쓰기 담당 |
| Standby | Linux VM B · PostgreSQL 17 | A의 WAL을 동기 복제하고 적용. 격리와 복제 조건을 충족할 때 승격 후보 |
| 복구 제어 | Windows 쓰기 권한 서비스 · 격리 확인 서비스 · 복구 조정기 | VM 격리, 두 DB의 상태, 쓰기 권한 및 종료·기동 기록 대조 |

<br>

| 앱 | 제공 기능 |
|---|---|
| Portal | 개인 서비스 접속과 상태 확인 |
| Crawler Worker | 뉴스 수집과 가공 |
| Book Memo | 도서 검색과 메모 관리 |
| YouTube Memo | 영상 메모 관리 |
| Car Care Worker | 차량 상태·정비 기록·알림 관리 |
| System Agent | 시스템 상태 수집과 운영 지원 |
| HomeOps Executor | HomeOps 운영 작업 실행 |

내부 브로커는 앱 7개와 별도로 실행함. 외부 시스템으로 나가는 일부 동작은 실행 상태와 응답 기록을 별도로 관리함. 이를 통해 앱이 실행 중이어도 외부 제공자의 응답이 확인되지 않은 경우를 구분할 수 있었음. [외부 요청 처리 코드](infra/k8s/ha_egress)

</details>

<br>

<details>
<summary><strong>🔀 공개 요청과 PostgreSQL 쓰기·복제</strong></summary>

예를 들어 사용자가 Portal을 열면 Tunnel과 Caddy를 거쳐 A의 웹 앱에 도달합니다. 책 메모처럼 데이터를 저장하는 요청을 처리할 때는 해당 앱이 A의 PostgreSQL에 씁니다. DB 간 복제는 별도 경로에서 진행되며 B는 A의 변경 내역을 적용합니다. 따라서 **외부 화면 접속**, **A에서의 쓰기**, **B의 복제**는 각각 따로 확인할 수 있습니다.

1. **공개 요청**은 사용자 → Cloudflare Tunnel → Windows Caddy → VM A의 공개 앱 순서로 전달됨.
2. **DB 쓰기**가 필요한 앱 요청은 A의 PostgreSQL에 전달됨. 제어 경로에서는 앱 신원과 세대, 지정된 Primary, 복구 모드, 쓰기 승인 조건을 대조함.
3. **복제**는 A의 WAL을 B로 전달하는 방식임. 격리 시험에서 [검증한 설정](#validation)은 B가 WAL을 적용한 뒤 A가 커밋 응답을 완료하는 `remote_apply`였음.
4. **실패 시 제어**는 상태를 확인하지 못하면 권한 발급을 중단하는 방식임. 동기 복제 경로가 끊기거나 B가 응답하지 않으면 커밋이 지연되거나 실패할 수 있음.

PostgreSQL 권한 검사에는 현재 쓰기 세대와 노드를 포함함. 이전 세대의 권한이나 대기 노드가 유효한 writer처럼 동작하는 상황을 막기 위한 설계임. [DB 쓰기 권한 강제 코드](infra/k8s/ha_runtime/enforcement.sql)

</details>

<br>

<details>
<summary><strong>▶️ A 재기동과 중단된 기동 기록 인계</strong></summary>

이 흐름은 A를 다시 사용할 수 있고 B는 대기로 유지하는 상황에 해당합니다. 원격 호출이 중단되면 먼저 실제 컨테이너 상태와 직전 기동 기록을 확인합니다. 이미 끝난 단계는 건너뛰고, 아직 완료되지 않은 단계부터 이어갑니다.

| 순서 | 확인·실행 |
|---|---|
| 1. 이전 실행 확인 | 이전 권한 실행 주체, 종료 기록, 진행 중이던 시작 요청을 대조함. |
| 2. 양쪽 쓰기 폐쇄 확인 | A와 B가 모두 쓰기 차단 상태인지 확인하고 복제 상태와 복구 계획을 검증함. |
| 3. A에만 쓰기 권한 부여 | 검증된 권한을 A에만 부여하고 B의 동기 대기 상태를 확인함. |
| 4. 앱 시작 이력 인계 | 실행 의도·진행 기록과 실제 컨테이너 상태를 대조함. 기존 기록을 보존하고 후속 기동 기록을 추가함. |
| 5. 외부 요청 확인 | 앱 7개·브로커가 준비된 뒤 Portal 첫 화면과 공개 상태 응답을 확인함. |

Windows 예약 작업의 역할은 등록된 두 VM을 B → A 순서로 시작하는 것임. 새 Windows 부팅에서 이전 권한과 앱 기동 기록을 이어 자동 복구하려면 별도의 인계 절차가 필요함. 실제 운영에서 앱을 재개한 증거와 새 부팅 자동 복구의 검증 범위는 [검증 결과](#validation)에 기록함. [VM 시작 코드](infra/k8s/ha_control/windows-vm-boot.ps1) · [앱 기동 기록 연결](infra/k8s/ha_control/initial_app_resume.py)

</details>

<br>

<details>
<summary><strong>🔄 A 장애 시 B 승격과 새 A 재합류</strong></summary>

이 흐름은 A를 계속 사용할 수 없어 B에 쓰기를 넘기는 상황에 해당합니다. B에서 받기 시작한 새 쓰기가 이후의 기준 데이터가 됩니다. A를 복구한 뒤에는 B에서 받은 PostgreSQL 백업으로 A를 다시 구성해 B의 변경을 따라가게 합니다.

1. **이전 A 격리** — A가 다시 쓰지 못하도록 정지·격리 상태와 자동 재기동 가능성을 확인함. 상태가 불확실하면 다음 단계로 진행하지 않음.
2. **B의 데이터 위치 확인** — B에 남은 WAL과 새 복제 계획을 대조함. 대기 상태와 마지막 반영 위치를 확인함.
3. **B 승격 및 새 대기 구성** — B를 Primary로 승격한 뒤 B에서 받은 base backup으로 새 A를 대기로 구성함. 이 단계를 격리 물리 복제쌍에서 수행하고 논리 데이터 해시 일치를 확인함.
4. **앱·외부 경로 전환** — 새 writer 기준으로 앱을 올리고 Caddy 경로와 외부 요청을 전환하는 운영 흐름을 설계함. 운영 전체 자동 전환은 확인 필요임.

승격하기 전 A를 차단하는 이유는 PostgreSQL 두 노드가 각각 기록을 받아 서로 다른 상태로 갈라지는 문제를 방지하기 위해서임. 승격 후에는 B의 데이터를 기준으로 새 대기를 재구성함. [B 인계 코드](infra/k8s/ha_control/native_b_recovery.py) · [격리 시험 결과](#validation)

</details>

<br>

<details>
<summary><strong>📐 장애 범위와 단일 운영으로 복귀한 이유</strong></summary>

| 질문 | 판단 |
|---|---|
| 무엇을 이중화했나 | VM과 DB 역할을 두 인스턴스로 분리해, 장애 시 DB 쓰기 역할을 넘길 수 있게 설계함. |
| 어떤 장애가 공유되는가 | 두 VM의 전원·Windows·물리 저장장치가 같아 N100 전체 장애에 함께 영향받음. |
| 자원 비용은 무엇인가 | 동기 커밋은 B의 적용을 기다림. 복구 중에는 두 DB와 앱 기동, 제어 경로의 시간이 겹침. |
| 지금 무엇을 운영하는가 | 이중화 자료 보존 뒤 Windows·WSL2의 단일 구성으로 복귀함. K3s와 Compose로 앱을 나눠 운영함. |

[어려움과 배운 점](#lessons) · [검증 결과와 확인 필요 항목](#validation)

</details>

---

<a name="lessons"></a>

## 🛠️ 어려웠던 점과 배운 점

<details open>
<summary><strong>💾 가장 어려웠던 점 — N100 사양에 맞춰 이중화하기</strong></summary>

**상황.** Windows, Hyper-V, VM 두 대, PostgreSQL 복제, 앱 일곱 개가 같은 장비의 CPU·메모리·스토리지를 사용함. 평시에는 B가 WAL을 적용하지만, 전환 구간에는 DB 상태 확인, 역할 이전, 앱 초기 기동이 겹침. 앱이 개별적으로 실행된다는 결과만으로 이 구간까지 감당할 수 있는지 판단하기 어려웠음.

**대응.** 평상시 앱과 쓰기는 A에 두고 B는 복제에 집중시킴. 앱 시작 부하는 격리 환경에서 별도로 보고, N100에서는 DB 복제 상태·앱 준비 상태·외부 응답을 단계별로 확인함. 격리 환경과 실제 N100은 호스트, 데이터, 외부 의존성이 다르므로 결과를 따로 해석함.

**배운 점.** 용량을 산정할 때는 평시 사용률 외에 부팅과 장애 전환 시점의 여유를 봐야 함. 특히 같은 물리 장비에 대기 노드를 추가하면 VM 장애 복구를 실험할 수 있는 대신 CPU·메모리·디스크를 더 공유하게 됨. 운영 복잡도까지 포함하면 장비 규모에 따라 단일 구성과 검증된 백업·복원의 조합이 더 적합할 수 있음을 배움.

</details>

<br>

<details>
<summary><strong>⏱️ Windows 권한 조회가 6초를 넘겨 복구가 멈춘 문제</strong></summary>

일부 앱과 브로커가 시작된 상태에서 Windows 권한 확인 시간이 제한을 넘겨 복구 절차가 멈춤. Windows 내부 읽기와 SSH 왕복을 나눠 측정하니 정상 단일 응답에도 약 3.2~3.3초가 들었음. 같은 6초 안에 독립 SSH 왕복 두 번을 순서대로 넣기에는 여유가 부족했음.

제한 시간은 유지하고, 기존 Windows 연결 안에서 갱신과 겹쳤던 읽기만 한 번 더 확인하도록 변경함. 최종 권한과 DB 복제 증거도 다시 대조함. 실제 재확인은 약 4.4~4.5초였고, 기존 기동 이력을 연결해 앱 7개와 내부 브로커를 기동한 뒤 Portal 외부 응답을 확인함. **전체 시간을 늘리기 전에 어느 경계를 오갈 때 지연되는지 나눠 측정하는 방법**을 배움. [운영 측정과 복구 사례](https://github.com/Len-Yoon/personal-server/blob/434f0785a5b205cf769fe327d1e92f05c83a4b15/docs/portfolio-devops.md)

</details>

<br>

<details>
<summary><strong>🔒 두 노드가 동시에 DB를 쓰는 상황을 막는 문제</strong></summary>

A의 응답이 끊겨도 A가 중지됐거나 쓰기 권한을 잃었다는 증거는 별도로 필요함. 그 상태에서 B에 쓰기를 허용하면 두 노드가 서로 다른 데이터를 기록하는 split-brain이 발생할 수 있음.

정상 재개에서는 이전 권한과 종료 기록, A·B 쓰기 차단, 복제 상태를 확인한 뒤 A에만 권한을 부여함. B 인계 경로에서는 이전 A의 정지·격리와 자동 재시작 가능성, B에서 반영한 WAL을 확인하도록 설계함. 격리 환경에서 B를 실제 승격하고 새 A를 재합류시켜 논리 데이터 해시를 대조함. **장애 감지, 기존 writer 차단, 새 writer 발급은 각각 근거를 확인해야 한다**는 점을 배움. [쓰기 안전성과 승격 순서](#architecture)

</details>

<br>

<details>
<summary><strong>🧾 기동 명령의 응답이 끊기고 일부 앱만 준비된 문제</strong></summary>

원격 호출이 시간 초과돼도 그 요청으로 컨테이너 일부가 이미 시작됐을 수 있음. 다시 같은 명령을 발급하면 문제가 생긴 구간의 기록을 덮거나, 같은 작업을 두 번 실행할 수 있음.

기존 종료·기동 기록과 현재 컨테이너 상태를 대조하고 후속 기동을 새 기록으로 이어 붙임. 실행 의도, 실제 실행 관측, 완료를 구분해 남겼으며, 완료되지 않은 단계를 찾았을 때만 그 단계부터 재개함. **재시도 가능성을 설계하려면 명령이 실패했다고 보고된 경우와 실제로 실행되지 않은 경우를 구분할 수 있어야 한다**는 점을 배움. [기동 기록 인계 코드](infra/k8s/ha_control/initial_app_resume.py)

</details>

<br>

<details>
<summary><strong>🔗 DB 복구와 외부 서비스 복구를 구분한 문제</strong></summary>

DB가 정상이어도 Telegram이나 현대차 API 호출의 과거 결과가 남아 있지 않을 수 있음. 운영 복귀 때 차량관리의 미확정 요청 두 건은 다시 보내지 않았고, 확인되지 않은 과거 결과는 그대로 남김. 사용자가 새 인증으로 복구를 승인한 뒤 기존 봇·현대차 앱 등록을 사용하고, 이전 OAuth 파일을 보존한 채 새 OAuth 동의로 연결함. 이후 운영 DB에 새 차량 상태가 저장되는 것까지 확인함.

**DB 복원, 앱 생존 여부, 외부 자격 증명, 실제 업무 처리 결과는 각각 확인해야 한다**는 점을 배움. 운영 복귀에서는 암호화 DB 백업을 별도 환경에서 복원 검증하고 A·B 기동 기록을 VM 밖에 보존한 뒤 VM과 디스크를 정리함. [운영 복귀 검증](#validation)

</details>

---

<a name="validation"></a>

## 📊 검증 결과와 남은 범위

<details>
<summary><strong>✅ N100 운영 · 격리 DB 시험 · 코드 검증</strong></summary>

| 환경 | 항목 | 결과 | 증거 |
|---|---|---|---|
| N100 운영 | 쓰기·복제 | A만 쓰기, B 동기 대기 확인 | [운영 기록의 쓰기 전환] |
| N100 운영 | 앱 복구·HTTPS | 기존 기동 기록 인계. 앱 7개 및 브로커 준비. Portal 첫 화면 200, 공개 health 3회 200 | [운영 기록의 검증 결과] |
| N100 운영 | 권한 확인 지연 | 6초 제한을 유지한 상태에서 같은 호출 안의 재확인 약 4.4~4.5초 관측 | [운영 기록의 검증 결과] |
| N100 격리 VM | PostgreSQL 동기 복제 | TLS 1.3·`streaming/sync`·`remote_apply`. A의 합성 레코드 커밋 후 B에서 읽기 확인 | [N100 격리 검증] |
| 격리 물리 복제쌍 | 장애 전환과 재합류 | 기존 A 중지·분리, B 승격, 새 A 역방향 basebackup 및 논리 데이터 해시 대조 | [격리 승격 실험] |
| 저장소 | 복구 코드 | 원본 최신 복구 커밋 검사 15개와 독립 검토를 통과. A 재개, B 격리 조건, 중복 발급 차단 테스트 포함 | [복구 PR] · [별도 저장소 재현 절차](#reproduction) |
| N100 운영 준비 | Windows 부팅 계정 복구 | VM A에 복구 패키지를 기존 런타임과 별도 위치에 준비. Windows 전용 인증 및 자동 복구 작업 활성화 미완료 | [복구 PR] |

</details>

<br>

<details>
<summary><strong>🧪 HA 운영에서 확인이 남은 범위</strong></summary>

| 항목 | 상태 | 완료 기준 |
|---|---|---|
| Windows 재부팅 이후 자동 복구 | 확인 필요 | 새 Windows 부팅 → 쓰기 권한 인계 → 앱 7개 기동 → Portal 접속의 연속 기록 확보 |
| 운영 A 장애의 B 자동 인계 | 확인 필요 | A 차단 → B 쓰기 및 앱 동작 → Caddy 경로 전환 → 외부 응답 회복을 연속 확인 |
| 운영 RTO·RPO | 확인 필요 | 장애 주입·복구 타임스탬프와 마지막 보존 거래를 기록해 산정 |
| 물리 호스트 장애 내성 | 구조적 한계 | 두 VM이 같은 Windows·전원·저장장치를 공유함 |

</details>

<br>

<details>
<summary><strong>📎 검증 근거 읽는 법</strong></summary>

격리 DB 승격은 복제와 역할 전환의 검증 자료임. 운영 기록은 N100의 A 단일 쓰기, B 동기 대기와 앱 복구의 증거임. 원본 CI와 이 저장소의 자동 테스트는 코드 경로의 재현 근거로 사용함.

</details>

<br>

<details>
<summary><strong>↩️ 단일 구성 운영 복귀 이후 확인한 결과</strong></summary>

이후 N100은 Windows·WSL2·K3s·Compose 단일 운영으로 복귀함. 아래는 **HA 실험 종료 후의 운영 검증**이며, 위 표의 HA 자동 전환 검증과는 별도임. 운영 로그 원본·백업·자격 증명은 이 저장소 외부에 보존함.

| 항목 | 확인 결과 |
|---|---|
| 백업과 기록 | 암호화 DB 백업을 분리 환경에서 복원 검증함. A·B 기동 기록과 암호화 백업은 VM 밖에 보존함. |
| VM 정리 | N100에 등록된 Hyper-V VM 0대, HA VM 부팅 예약 작업 비활성 확인. |
| 앱과 공개 경로 | Windows 재부팅 후 K3s 4개·Compose 3개 기동을 확인함. 이후 Portal·뉴스·책·영상 외부 HTTP 상태를 각각 3회 확인함. |
| 모니터링 | 이후 N100 점검에서 Prometheus 대상 17개 모두 수집 정상, Grafana 로그인 HTTP 200 확인. |
| 차량관리 | 기존 Telegram 봇 인증과 기존 현대차 앱 등록을 재사용함. 이전 OAuth 파일은 보존했고 새 OAuth 동의 뒤 새 차량 상태가 운영 DB에 저장됨. |
| 확인 필요 | 운영 복귀 점검에서 OAuth 재연결 뒤 Windows 재부팅, 뉴스 Telegram 신규 실수신은 별도로 확인하지 않음. |

</details>

---

<a name="interview"></a>

## 🎙️ 면접에서 설명하는 법

<details>
<summary><strong>💬 1분 프로젝트 소개</strong></summary>

> Intel N100 한 대에서 운영하던 개인 서버를 Hyper-V Linux VM 두 대로 옮겼습니다. A는 앱 7개와 PostgreSQL 쓰기를 담당했고, B는 WAL을 동기 복제했습니다. 가장 어려웠던 점은 작은 장비에서 평상시 운영과 장애 복구 때 필요한 자원을 모두 확보하는 것이었습니다. 여기에 Windows 권한 조회 지연까지 겹쳐 복구가 중간에 멈췄습니다. Windows 내부 조회와 SSH 시간을 나눠 보고, 같은 연결에서 읽기만 재확인한 뒤 기존 기동 기록으로 앱 7개와 Portal을 재개했습니다. 격리 시험에서는 A를 중지하고 B를 실제로 승격한 뒤 새 A를 대기로 재합류시켰습니다. 실험에서 얻은 결과를 보존하고, 실제 운영은 장비 자원과 복구 복잡도를 고려해 단일 구성으로 돌렸습니다.

</details>

<br>

<details>
<summary><strong>❓ 추가 질문과 답변</strong></summary>

| 질문 | 답변 요지 |
|---|---|
| 왜 Active–Standby를 선택했나요? | N100에서 두 앱 집합을 상시 운영하는 비용과 동시 쓰기 조정 부담을 줄이고, 한 시점에 쓰는 노드를 명확히 하기 위해 선택함. |
| 동기 복제가 항상 무손실을 보장하나요? | 격리 시험에서는 B 적용 뒤 A 커밋이 완료되는 설정을 확인함. 양쪽이 같은 물리 장비에 있으므로 호스트 전체 장애 내성은 없으며, 운영 RPO 수치는 측정하지 않았음. |
| 장애 전환을 직접 해봤나요? | 격리 PostgreSQL 물리 복제쌍에서 A를 중지하고 B를 실제로 승격했으며 새 A의 재합류와 데이터 해시를 확인함. 운영에서 앱과 공개 주소까지 이어지는 B 자동 전환은 확인 필요임. |
| VM을 자동 시작하면 서비스도 복구되나요? | VM 부팅 뒤에는 이전 실행과 DB 권한을 인계하고, 앱과 앞단이 준비됐는지까지 확인해야 함. HA 실험 당시 VM 시작과 전체 HA 자동 복구는 별도 단계였음. |
| 왜 실제 운영은 단일 구성으로 돌렸나요? | 같은 물리 호스트라는 한계에 더해 이중화가 쓰는 자원과 운영 부담이 컸음. 이중화에서 배운 내용과 실험 증거를 보존하고, 서비스 운영에는 백업·복원과 재부팅 후 자동 기동이 확인된 단일 구성을 선택함. |

[검증 결과와 확인 필요 사항](#validation)

</details>

---

<a name="reproduction"></a>

## 🧰 소스와 재현 방법

<details>
<summary><strong>📦 저장소에 포함한 코드</strong></summary>

코드를 처음 읽는다면 [A의 기동 기록 인계](infra/k8s/ha_control/initial_app_resume.py)와 [B 인계 조건](infra/k8s/ha_control/native_b_recovery.py)을 먼저 읽으면 됩니다. 이어서 [PostgreSQL 쓰기 검사](infra/k8s/ha_runtime/enforcement.sql)를 보면 조정기가 판단한 쓰기 권한을 DB에서 어떻게 확인하는지 연결됩니다.

| 경로 | 내용 |
|---|---|
| [ha_control](infra/k8s/ha_control) | Windows·VM·DB 권한, 복구 조정, 쓰기 이력 연속성 |
| [ha_runtime](infra/k8s/ha_runtime) | PostgreSQL 스키마, 앱 데이터 이전 및 접근 검증 |
| [ha_egress](infra/k8s/ha_egress) | 앱 외부 호출과 내부 브로커 |
| [ha-lab](infra/k8s/ha-lab) · [ha-package](infra/k8s/ha-package) | 원본의 전체 앱 시험과 패키징 코드 참고 |
| [tests](tests) | 부팅 인증, 복구 기록, B 인계, Windows 보호 경로 회귀와 필요한 테스트 fixture |
| [n100_ha_pg_lab.py](infra/k8s/tools/n100_ha_pg_lab.py) | 독립 실행 가능한 PostgreSQL 동기 복제·단절 시험 |

</details>

<br>

<details>
<summary><strong>🐍 이 저장소에서 실행하는 회귀 테스트</strong></summary>

Python 3.11 환경에서 저장소 루트 기준으로 실행함. 일부 Windows 스크립트 검증은 PowerShell 7의 `pwsh`가 PATH에 필요함. Python 및 PowerShell을 실행하는 코드 회귀 검증이며 N100에 연결하지 않음.

```sh
python3 -B -m unittest -q \
  tests.test_ha_b_recovery \
  tests.test_ha_boot_authorization \
  tests.test_ha_boot_ssh_scope \
  tests.test_ha_initial_app_resume \
  tests.test_ha_postboot \
  tests.test_ha_windows_protected_io
```

이 별도 저장소의 초기 스냅샷에서 위 187개 테스트를 실행해 통과함. 원본 PR의 GitHub 검사 결과와 별도 증거임.

</details>

<br>

<details>
<summary><strong>🐘 격리 PostgreSQL 실험 재현</strong></summary>

macOS의 로컬 OrbStack 컨텍스트와 이미 로컬에 있는 `postgres:17-bookworm` 이미지가 필요함. 아래 명령으로 전용 내부 네트워크와 임시 PostgreSQL 인스턴스를 생성함. 도구는 컨테이너의 소유권을 확인하고 시험 자원을 회수함.

```sh
python3 -B infra/k8s/tools/n100_ha_pg_lab.py
```

이 스냅샷에서는 회귀 스위트를 다시 실행했으며, 독립 PostgreSQL 컨테이너 실험은 재실행하지 않음. 이전 격리 승격 실험의 증거는 [검증 결과](#validation)에 연결함.

</details>

<br>

<details>
<summary><strong>🧩 원본 체크아웃에서 재현하는 전체 앱 통합</strong></summary>

앱 7개를 함께 사용하는 `ha-lab/run.py`와 `ha-package/build.py`는 원본 애플리케이션 소스·Dockerfile·특정 Git 커밋을 참조함. 전체 앱 통합 실험이나 이미지 생성은 [personal-server](https://github.com/Len-Yoon/personal-server)를 받아 [SOURCE_REVISION](SOURCE_REVISION)의 커밋과 대응해 수행함. 이 별도 저장소에는 원본 앱 소스, 운영 파일 및 자동 배포 워크플로를 보관하지 않음.

</details>

---

## 🔎 기준 자료

- [기준 원본 커밋](SOURCE_REVISION)
- [원본 복구 변경 내역](https://github.com/Len-Yoon/personal-server/pull/678)

운영 데이터, 키·토큰, 운영 설정과 호스트별 실행 기록 원본은 저장소 외부에 보존합니다. 이 저장소에는 운영 배포용 GitHub Actions를 두지 않습니다.

[운영 기록의 쓰기 전환]: https://github.com/Len-Yoon/personal-server/blob/434f0785a5b205cf769fe327d1e92f05c83a4b15/docs/n100-vm-operations.md#검증-결과
[운영 기록의 검증 결과]: https://github.com/Len-Yoon/personal-server/blob/434f0785a5b205cf769fe327d1e92f05c83a4b15/docs/n100-vm-operations.md#검증-결과
[N100 격리 검증]: https://github.com/Len-Yoon/personal-server/blob/434f0785a5b205cf769fe327d1e92f05c83a4b15/docs/20261109_N100_강제소유권_구조전환.md#61-n100-ab-격리-기동과-동기-복제-검증--2026-11-11
[격리 승격 실험]: https://github.com/Len-Yoon/personal-server/blob/434f0785a5b205cf769fe327d1e92f05c83a4b15/docs/20261109_N100_강제소유권_구조전환.md#51-배포-전-실제-설치-입력닫힌-복제-검증--2026-11-10
[복구 PR]: https://github.com/Len-Yoon/personal-server/pull/678

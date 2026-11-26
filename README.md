# personal-server-ha-lab

`personal-server`의 N100 Active–Standby 구축, 장애 전환 실험, 운영 복구를 정리한 기술 포트폴리오입니다. Linux VM 두 대에 PostgreSQL을 구성하고, 동시에 한 노드만 쓰도록 제어했습니다. 앱 7개와 외부 요청 경로를 실제로 운영한 기록과 격리 환경에서 DB를 승격한 검증 기록을 함께 보관합니다.

| 항목 | 내용 |
|---|---|
| 원본 프로젝트 | [personal-server](https://github.com/Len-Yoon/personal-server) |
| 대상 | Intel N100 한 대, Windows·Hyper-V, Linux VM A/B, PostgreSQL 17 |
| 운영 기준 | A 단일 쓰기, B 동기 대기, Windows Caddy·Cloudflare Tunnel |
| 기준 소스 | [원본 커밋](SOURCE_REVISION), [복구 기능 변경 내역](https://github.com/Len-Yoon/personal-server/pull/678) |
| 기준일 | 2026-11-26 |

![N100의 요청, 권한과 DB 복제 흐름](docs/images/n100-vm-architecture.svg)

## 확인한 결과

| 검증 범위 | 결과 |
|---|---|
| N100 운영 | A 단일 쓰기와 B 동기 대기 확인. 기동 기록을 이어 받아 앱 7개와 내부 브로커 복구. Portal 공개 HTTPS 응답 확인 |
| 격리 DB 시험 | A 중지·격리 → B 실제 승격 → 새 A를 복제 대상으로 재구성. 논리 데이터 해시 일치 확인 |
| 복구 코드 | 두 DB 쓰기 폐쇄 확인, 재기동 기록 인계, 중복 실행 차단, A 격리 확인 후 B 전환을 허용하는 경로 구현 및 회귀 검증 |
| 운영 자동 복구 | VM 시작 예약 작업 확인. Windows 재부팅 후 앱 자동 복구 및 B로의 앱·외부 요청 자동 전환은 확인 필요 |

A와 B는 같은 N100 안에 있습니다. VM 단위 장애를 실험할 수 있었으며, Windows·전원·저장장치 장애는 두 VM에 동시에 영향을 줄 수 있습니다.

## 문서와 코드

| 필요한 내용 | 위치 |
|---|---|
| 공개 요청, 쓰기 권한, 복제 및 장애 전환의 흐름 | [구조와 설계](docs/20261126_N100이중화_구조설계.md) |
| 실제 운영·격리 실험·코드 테스트 근거 | [검증 결과](docs/20261126_N100이중화_검증결과.md) |
| 장비 제약, 어려웠던 점, 면접 설명 | [면접 정리](docs/20261126_N100이중화_면접정리.md) |
| 보관 범위와 테스트 재현 | [소스 및 재현 안내](docs/20261126_N100이중화_재현안내.md) |

운영 데이터, 키·토큰, 실제 운영 설정 파일, 호스트별 실행 기록 원본은 이 저장소에서 제외했습니다. 이 저장소에는 운영 배포용 GitHub Actions를 두지 않습니다.

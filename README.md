# sap-basis-lab
SAP Basis project notes, tools and automation scripts for ECC &amp; S/4HANA

SAP Basis 운영과 프로젝트에서 직접 만들어 쓰는 ABAP 프로그램, DB 스크립트, 작업 기록 모음

## Repository Structure

| 폴더 | 내용 |
|---|---|
| [`db/`](db/) | DB 운영 스크립트: 백업, 공간 관리, 점검 ([MSSQL](db/mssql/) · [HANA](db/hana/) · [Oracle](db/oracle/)) |
| [`basis/`](basis/) | Basis 일상 운영: 트랜스포트, 클라이언트 카피, 커널 패치, 사용자·권한 관리 |
| [`projects/`](projects/) | 프로젝트 수행 기록: 업그레이드, 마이그레이션, 시스템 구축 |
| [`troubleshooting/`](troubleshooting/) | 장애 대응 사례: 증상, 원인 분석, 조치 |
| [`sap-programs/`](sap-programs/) | 운영 자동화를 위한 ABAP 프로그램 |

## Color Guide

| 표시 | 의미 | Meaning |
|---|---|---|
| 🔴 빨강 | 원인, 문제가 있던 상태 | Cause, state before the fix |
| 🟢 초록 | 해결된 상태, 확인 방법 | State after the fix, checks |
| 🟠 주황 | 주의할 점 | Warning |
| 🔵 파랑 | 참고, 배경 설명 | Background information |
| 🟣 보라 | 꼭 지켜야 할 것 | Must follow |
| <mark>형광펜</mark> | 글의 핵심 한 줄 | Key point |

## Contents

### DB

| 작업 | 설명 |
|---|---|
| [MSSQL 백업 구성 및 자동 삭제](db/mssql/backup-cleanup/) | Maintenance Plan으로 매일 Full·Log 백업, SQL Agent Job으로 지난 백업 자동 삭제 |
| [HANA NetBackup(Backint) 백업 설정](db/hana/netbackup-backint/) | 데이터·로그·카탈로그 백업을 Backint로 NetBackup에 저장하는 `global.ini` 설정, 필요한 포트, 확인 방법 |
| [HANA 백업 카탈로그 정리](db/hana/backup-catalog-cleanup/) | 커진 백업 카탈로그를 HANA Studio, `hdbsql` 명령어, HANACleaner로 정리하는 방법과 주의사항 (Note 2096851, 2921915) |

### SAP Programs

| 프로그램 | 설명 |
|---|---|
| [`ZBC_USER_PWD_RESET`](sap-programs/user-password-reset/) | 여러 사용자의 초기 비밀번호를 일괄 설정. 테스트 실행으로 대상을 확인한 뒤 실제 변경, 비밀번호 오류 잠금 자동 해제 |

### Troubleshooting

| 사례 | 설명 |
|---|---|
| [HR Support Package 적용 중 덤프](troubleshooting/kernel-753-spam-dump/) | SPAM 적용 중 `DBSQL_INTERNAL_ERROR` 덤프, 커널 버그(Note 3332161) 확인 후 7.53 PL 1000에서 PL 1500으로 패치 |
| [스탠다드 펑션모듈 삭제로 인한 덤프](troubleshooting/deleted-function-module-dump/) | `SUGZ` 펑션모듈 삭제로 `SYNTAX_ERROR` 덤프, 품질 시스템에서 복사본 전송으로 복원 후 Repair Function Group(Note 1634194) 실행 |
| [HANA 카탈로그 백업 실패로 인한 로그 볼륨 증가](troubleshooting/hana-log-volume-catalog-backup/) | 카탈로그 백업 경로가 옛 NAS로 남아 로그 세그먼트가 `Truncated`로 누적, `RECLAIM LOG`로 해결되지 않아 원인을 찾아 경로를 수정하고 카탈로그도 Backint(NetBackup)로 백업 (Note 2083715) |
| [SUM 오류: Oracle Client 버전이 낮아 전환 중단](troubleshooting/sum-oracle-client-version/) | S/4HANA 전환 중 `No definition for SQL task id` 오류, 테스트 서버와 비교해 Oracle Client 버전이 최소 조건보다 낮은 것을 확인하고 11.2.0.4에서 12.2로 교체 (Note 2976852, 998004) |
| [SAP 재시작 후 T-code 첫 실행 지연](troubleshooting/mssql-slow-first-tcode/) | `dbs/mss/server`에 포트가 없어 TCP/IP 대신 Named Pipes로 DB에 연결, DEFAULT 프로파일에 호스트와 포트를 지정해 해결 (Note 208632, 98678) |

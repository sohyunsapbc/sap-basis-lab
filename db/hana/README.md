# SAP HANA

SAP HANA 환경의 백업, 모니터링, 성능 점검 스크립트입니다.

| 작업 | 설명 |
|---|---|
| [HANA NetBackup(Backint) 백업 설정](netbackup-backint/) | 데이터·로그·카탈로그 백업을 Backint로 NetBackup에 저장하는 `global.ini` 설정, 필요한 포트, 확인 방법 |
| [HANA 백업 카탈로그 정리](backup-catalog-cleanup/) | 커진 백업 카탈로그를 HANA Studio, `hdbsql` 명령어, HANACleaner로 정리하는 방법과 주의사항 (Note 2096851, 2921915) |

## 관련 장애 사례

| 사례 | 설명 |
|---|---|
| [HANA 로그 볼륨 96% 도달, 운영 장애 전 조치 (카탈로그 백업 실패)](../../troubleshooting/hana-log-volume-catalog-backup/) | 카탈로그 백업 경로가 옛 NAS로 남아 로그 세그먼트가 `Truncated`로 누적, `RECLAIM LOG`로 해결되지 않아 원인 확인 후 경로 수정 후 카탈로그도 Backint(NetBackup)로 백업 (Note 2083715) |

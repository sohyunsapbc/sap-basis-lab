# Troubleshooting

SAP 시스템 장애 대응 사례입니다.
사례마다 증상, 원인 분석, 조치, 재발 방지를 정리합니다.

| 사례 | 설명 |
|---|---|
| [HR Support Package 적용 중 덤프](kernel-753-spam-dump/) | SPAM 적용 중 `DBSQL_INTERNAL_ERROR` 덤프, 커널 버그(Note 3332161) 확인 후 7.53 PL 1000에서 PL 1500으로 패치 |
| [스탠다드 펑션모듈 삭제로 인한 덤프](deleted-function-module-dump/) | `SUGZ` 펑션모듈 삭제로 `SYNTAX_ERROR` 덤프, 품질 시스템에서 복사본 전송으로 복원 후 Repair Function Group(Note 1634194) 실행 |
| [HANA 로그 볼륨 96% 도달, 운영 장애 전 조치 (카탈로그 백업 실패)](hana-log-volume-catalog-backup/) | 카탈로그 백업 경로가 옛 NAS로 남아 로그 세그먼트가 `Truncated`로 누적, `RECLAIM LOG`로 해결되지 않아 원인 확인 후 경로 수정 후 카탈로그도 Backint(NetBackup)로 백업 (Note 2083715) |

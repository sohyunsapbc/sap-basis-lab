# Troubleshooting

- SAP 시스템 장애 대응 사례
- 사례마다 증상, 원인 분석, 조치, 재발 방지 정리

| 사례 | 설명 |
|---|---|
| [HR Support Package 적용 중 덤프](kernel-753-spam-dump/) | SPAM 적용 중 `DBSQL_INTERNAL_ERROR` 덤프, 커널 버그(Note 3332161) 확인 후 7.53 PL 1000에서 PL 1500으로 패치 |
| [스탠다드 펑션모듈 삭제로 인한 덤프](deleted-function-module-dump/) | `SUGZ` 펑션모듈 삭제로 `SYNTAX_ERROR` 덤프, 품질 시스템에서 복사본 전송으로 복원 후 Repair Function Group(Note 1634194) 실행 |
| [HANA 카탈로그 백업 실패로 인한 로그 볼륨 증가](hana-log-volume-catalog-backup/) | 카탈로그 백업 경로가 옛 NAS로 남아 로그 세그먼트가 `Truncated`로 누적, `RECLAIM LOG`로 해결되지 않아 원인을 찾아 경로를 수정하고 카탈로그도 Backint(NetBackup)로 백업 (Note 2083715) |
| [SUM 오류: Oracle Client 버전이 낮아 전환 중단](sum-oracle-client-version/) | S/4HANA 전환 중 `No definition for SQL task id` 오류, 테스트 서버와 비교해 Oracle Client 버전이 최소 조건보다 낮은 것을 확인하고 11.2.0.4에서 12.2로 교체 (Note 2976852, 998004) |
| [SAP 재시작 후 T-code 첫 실행 지연](mssql-slow-first-tcode/) | `dbs/mss/server`에 포트가 없어 TCP/IP 대신 Named Pipes로 DB에 연결, DEFAULT 프로파일에 호스트와 포트를 지정해 해결 (Note 208632, 98678) |

# HANA 카탈로그 백업 실패로 인한 로그 볼륨 증가

[한국어](#한국어) | [English](#english)

## 한국어

### 환경

- 2025년 모 고객사 사례
- SAP_BASIS 7.40
- SAP HANA 2.0 (시스템 DB + 테넌트 DB)
- Veritas NetBackup (Backint)

### 증상

- `/hana/log` 사용량이 계속 증가 (운영 1000 GB 중 957 GB, 96%)
- 로그 세그먼트 대부분이 `Truncated` 상태 (운영 indexserver 920개)
- 백업 실행 시 카탈로그 백업 단계에서 오류

```
447: backup could not be completed: [110090] Error while backing up backup catalog,
[2000004] Cannot open file ... root= "/backup/<SID>/HDB00/backup/log/SYSTEMDB/"
usage= CATALOG_BACKUP, fs= nfs, rc=2: No such file or directory
```

### 원인

- 백업 업체가 구성한 NetBackup 백업에 데이터와 로그만 포함되고 카탈로그는 빠져 있었음
- `basepath_catalogbackup`이 더 이상 사용하지 않는 NAS 경로(`/backup`)로 남아 있었음
- HANA 2.0부터 카탈로그 백업 경로는 로그 백업 경로와 별도로 설정 (SAP Note 2504911)
- 로그 백업은 카탈로그까지 저장되어야 성공으로 처리됨. 카탈로그 백업이 실패하면 세그먼트가 `Truncated`로 남아 재사용되지 않음 (SAP Note 2083715)

#### 로그 세그먼트 상태 (SAP Note 2083715)

| 상태 | 의미 | 백업 | 재시작에 필요 | 재사용 |
|---|---|---|---|---|
| Formatting | 포맷 중, 아직 사용 전 | - | - | - |
| Preallocated | 미리 할당됨, 사용된 적 없음 | - | - | - |
| Writing | 현재 로그를 쓰는 중 | - | - | - |
| Closed | 쓰기 완료, 아직 백업되지 않음 | X | O | X |
| **Truncated** | 재시작에는 필요 없지만 아직 백업되지 않음 | X | X | X |
| BackedUp | 백업 완료, 세이브포인트가 아직 기록되지 않아 보관 | O | O | X |
| RetainedFree | 백업 완료, 시스템 복제 재동기화를 위해 보관 | O | X | X |
| **Free** | 백업 완료, 재사용 가능 | O | X | O |

- `Truncated`가 많으면 로그 백업 문제, `BackedUp`이 많으면 세이브포인트 문제를 의심
- `Free`가 많으면 이미 해결된 상태이며, `ALTER SYSTEM RECLAIM LOG`로 공간 회수 가능

### 조치

1. 로그 세그먼트 상태 확인

```sql
SELECT b.host, b.service_name, a.state, COUNT(*)
  FROM "PUBLIC"."M_LOG_SEGMENTS" a
  JOIN "PUBLIC"."M_SERVICES" b ON (a.host = b.host AND a.port = b.port)
 GROUP BY b.host, b.service_name, a.state;
```

2. 카탈로그 백업 경로 확인 후 예전 경로 제거. 테넌트 DB와 시스템 DB 모두 확인

HANA Studio에서도 변경할 수 있지만, 당시 보안 정책으로 접속 포트가 열려 있지 않아 시스템 DB는 DB 서버에서 `hdbsql`로 접속해 명령어로 변경

```bash
hdbsql -n localhost:3<nn>13 -u SYSTEM
```

```sql
SELECT * FROM M_INIFILE_CONTENTS WHERE KEY = 'basepath_catalogbackup';

ALTER SYSTEM ALTER CONFIGURATION ('global.ini', 'SYSTEM')
  UNSET ('persistence', 'basepath_catalogbackup') WITH RECONFIGURE;
```

3. 개발 시스템에서는 세그먼트가 `Free`로 바뀐 뒤 공간 회수

```sql
ALTER SYSTEM RECLAIM LOG;
```

4. 카탈로그도 Backint로 백업하도록 설정 (`global.ini`)

```ini
[backup]
log_backup_using_backint = true
catalog_backup_using_backint = true
catalog_backup_parameter_file = /usr/openv/netbackup/script/init<SID>.utl

[persistence]
basepath_catalogbackup = $(DIR_INSTANCE)/backup/log
```

### 결과

| 시스템 | `/hana/log` 조치 전 | 조치 후 |
|---|---|---|
| 운영 | 957 GB (96%) | 30 GB (3%) |
| 개발 | 87 GB (68%) | 2.4 GB (2%) |

- NetBackup에서 시스템 DB와 테넌트 DB의 카탈로그 백업 성공 확인

### 확인할 점

- 백업 구성을 외부 업체가 하더라도 데이터, 로그, 카탈로그가 모두 포함됐는지 Basis에서 직접 확인해야 함
- 처음에는 테넌트 DB의 경로만 수정해 시스템 DB에서 같은 문제가 다시 발생함. 두 DB를 모두 확인해야 함
- 카탈로그 백업 파일명은 `log_backup_0_0_0_0.<백업 ID>`라서 로그 백업으로 착각하기 쉬움

## English

### Environment

- Customer case, 2025
- SAP_BASIS 7.40
- SAP HANA 2.0 (system DB + tenant DB)
- Veritas NetBackup (Backint)

### Symptom

- `/hana/log` usage kept growing (production: 957 GB of 1000 GB, 96%)
- Most log segments were in state `Truncated` (920 for the production indexserver)
- Backups failed at the catalog backup step

```
447: backup could not be completed: [110090] Error while backing up backup catalog,
[2000004] Cannot open file ... root= "/backup/<SID>/HDB00/backup/log/SYSTEMDB/"
usage= CATALOG_BACKUP, fs= nfs, rc=2: No such file or directory
```

### Cause

- The NetBackup setup by the backup vendor covered data and logs, but left out the catalog
- `basepath_catalogbackup` still pointed to a NAS path (`/backup`) that was no longer in use
- Since HANA 2.0, the catalog backup path is configured separately from the log backup path (SAP Note 2504911)
- A log backup only counts as successful once the catalog is saved too. When the catalog backup fails, segments stay `Truncated` and cannot be reused (SAP Note 2083715)

#### Log segment states (SAP Note 2083715)

| State | Meaning | Backed up | Needed for restart | Reusable |
|---|---|---|---|---|
| Formatting | Being formatted, not used yet | - | - | - |
| Preallocated | Allocated in advance, never used | - | - | - |
| Writing | Currently being written | - | - | - |
| Closed | Closed, not backed up yet | No | Yes | No |
| **Truncated** | Not needed for restart, but not backed up yet | No | No | No |
| BackedUp | Backed up, kept because the savepoint has not been written yet | Yes | Yes | No |
| RetainedFree | Backed up, kept to resync system replication sites | Yes | No | No |
| **Free** | Backed up, can be reused | Yes | No | Yes |

- Many `Truncated` segments point to a log backup problem, many `BackedUp` segments to a savepoint problem
- Many `Free` segments mean the problem is already over, and `ALTER SYSTEM RECLAIM LOG` can release the space

### Solution

1. Checked the log segment states

```sql
SELECT b.host, b.service_name, a.state, COUNT(*)
  FROM "PUBLIC"."M_LOG_SEGMENTS" a
  JOIN "PUBLIC"."M_SERVICES" b ON (a.host = b.host AND a.port = b.port)
 GROUP BY b.host, b.service_name, a.state;
```

2. Checked the catalog backup path and removed the old one, in both the tenant DB and the system DB

This can also be done in HANA Studio, but its ports were not open due to security policy, so the system DB was changed with commands in `hdbsql` on the DB server

```bash
hdbsql -n localhost:3<nn>13 -u SYSTEM
```

```sql
SELECT * FROM M_INIFILE_CONTENTS WHERE KEY = 'basepath_catalogbackup';

ALTER SYSTEM ALTER CONFIGURATION ('global.ini', 'SYSTEM')
  UNSET ('persistence', 'basepath_catalogbackup') WITH RECONFIGURE;
```

3. On the development system, released the space once the segments had changed to `Free`

```sql
ALTER SYSTEM RECLAIM LOG;
```

4. Set the catalog to be backed up through Backint as well (`global.ini`)

```ini
[backup]
log_backup_using_backint = true
catalog_backup_using_backint = true
catalog_backup_parameter_file = /usr/openv/netbackup/script/init<SID>.utl

[persistence]
basepath_catalogbackup = $(DIR_INSTANCE)/backup/log
```

### Result

| System | `/hana/log` before | After |
|---|---|---|
| Production | 957 GB (96%) | 30 GB (3%) |
| Development | 87 GB (68%) | 2.4 GB (2%) |

- Confirmed in NetBackup that catalog backups succeeded for both the system DB and the tenant DB

### Notes

- Even when a vendor sets up the backup, Basis should check that data, logs and the catalog are all included
- At first only the tenant DB path was corrected, so the same problem came back in the system DB. Both need to be checked
- Catalog backup files are named `log_backup_0_0_0_0.<backup ID>`, so they are easy to mistake for log backups

## SAP Notes

- 2083715 - Analyzing log volume full situations
- 2504911 - Backup location for backup catalog is not expected

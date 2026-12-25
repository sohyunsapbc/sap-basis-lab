# HANA 카탈로그 백업 실패로 인한 로그 볼륨 증가

[한국어](#한국어) | [English](#english)

## 한국어

### 환경

- 2025년 모 고객사 운영 서버 사례
- SAP_BASIS 7.40
- SAP HANA 2.0 (시스템 DB + 테넌트 DB)
- Veritas NetBackup (Backint)

### 증상

- 운영 서버 `/hana/log` 사용량이 1000 GB 중 **957 GB** (96%)까지 증가
- 로그 볼륨이 가득 차면 DB가 새 요청을 처리하지 못하거나 시작되지 않으므로 (SAP Note 2083715), 장애가 발생하기 전에 조치
- 로그 세그먼트 대부분이 `Truncated` 상태 (운영 indexserver 920개)
- 백업 실행 시 카탈로그 백업 단계에서 오류

```
447: backup could not be completed: [110090] Error while backing up backup catalog,
[2000004] Cannot open file ... root= "/backup/<SID>/HDB00/backup/log/SYSTEMDB/"
usage= CATALOG_BACKUP, fs= nfs, rc=2: No such file or directory
```

### 처음 시도한 방법

운영 서버의 공간을 바로 확보하려고 `RECLAIM LOG`를 먼저 실행했지만 사용량이 줄지 않음

```sql
ALTER SYSTEM RECLAIM LOG;
```

- 안 된 이유: <mark>`RECLAIM LOG`는 `Free` 상태의 세그먼트만 파일 시스템에 반환</mark>함. 당시에는 대부분 아직 백업되지 않은 `Truncated` 상태라 회수할 수 있는 공간이 없었음 (SAP Note 2083715)
- 개발 시스템과 비교하니 세그먼트 상태에 따라 결과가 다름

| 시스템 | indexserver 세그먼트 상태 | `RECLAIM LOG` 결과 |
|---|---|---|
| 운영 | `Truncated` 920개 | 효과 없음 |
| 개발 | `Free` 58개 | `/hana/log` 87 GB → 29 GB |

- 공간을 비우는 것보다 로그가 왜 백업되지 않는지를 먼저 찾아야 한다고 판단해, 백업 오류와 카탈로그 백업 경로를 확인

### 원인

> [!CAUTION]
> - 백업 업체가 구성한 NetBackup 백업에 데이터와 로그만 포함되고 **카탈로그는 빠져 있었음**
> - `basepath_catalogbackup`이 **더 이상 사용하지 않는 NAS 경로**(`/backup`)로 남아 있었음

- HANA 2.0부터 카탈로그 백업 경로는 로그 백업 경로와 별도로 설정 (SAP Note 2504911)
- 로그 백업은 카탈로그까지 저장되어야 성공으로 처리됨. 카탈로그 백업이 실패하면 세그먼트가 `Truncated`로 남아 재사용되지 않음 (SAP Note 2083715)

#### 로그 세그먼트 상태 (SAP Note 2083715)

| 상태 | 의미 | 백업 | 재시작에 필요 | 재사용 |
|---|---|---|---|---|
| Formatting | 포맷 중, 아직 사용 전 | - | - | - |
| Preallocated | 미리 할당됨, 사용된 적 없음 | - | - | - |
| Writing | 현재 로그를 쓰는 중 | - | - | - |
| Closed | 쓰기 완료, 아직 백업되지 않음 | X | O | X |
| **Truncated** | 재시작에는 필요 없지만 <mark>아직 백업되지 않음</mark> | X | X | X |
| BackedUp | 백업 완료, 세이브포인트가 아직 기록되지 않아 보관 | O | O | X |
| RetainedFree | 백업 완료, 시스템 복제 재동기화를 위해 보관 | O | X | X |
| **Free** | 백업 완료, 재사용 가능 | O | X | O |

- `Truncated`가 많으면 로그 백업 문제, `BackedUp`이 많으면 세이브포인트 문제를 의심
- `Free`가 많으면 이미 해결된 상태이며, `ALTER SYSTEM RECLAIM LOG`로 공간 회수 가능

### 조치

1. DBACOCKPIT SQL 편집기에서 로그 세그먼트 상태 확인 (SAP Note 2083715)

```sql
SELECT b.host, b.service_name, a.state, COUNT(*)
  FROM "PUBLIC"."M_LOG_SEGMENTS" a
  JOIN "PUBLIC"."M_SERVICES" b ON (a.host = b.host AND a.port = b.port)
 GROUP BY b.host, b.service_name, a.state;
```

운영 서버 결과. 백업되지 않은 `Truncated`가 대부분이고 재사용할 수 있는 `Free`는 1개뿐

```
HOST     SERVICE_NAME   STATE       COUNT
<host>   indexserver    Truncated     920
<host>   indexserver    Writing         1
<host>   xsengine       Truncated     222
<host>   xsengine       Writing         1
<host>   scriptserver   Writing         1
<host>   scriptserver   Free            1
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

3. 같은 쿼리로 다시 확인. 로그 백업이 성공하면서 운영 서버의 `Truncated`가 `Free`로 바뀌기 시작 (indexserver: `Truncated` 920개 → 720개, xsengine: `Truncated` 222개 → 0개)

```
HOST     SERVICE_NAME   STATE          COUNT
<host>   indexserver    Writing            1
<host>   indexserver    Truncated        720
<host>   indexserver    Free             208
<host>   xsengine       Free             223
<host>   xsengine       RetainedFree       1
<host>   xsengine       Writing            1
<host>   scriptserver   Writing            1
<host>   scriptserver   Free               1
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
| 운영 | 957 GB (96%) | **30 GB (3%)** |
| 개발 | 87 GB (68%) | **2.4 GB (2%)** |

- NetBackup에서 시스템 DB와 테넌트 DB의 카탈로그 백업 성공 확인

### 확인할 점

> [!WARNING]
> 로그 세그먼트 파일은 OS에서 직접 삭제하면 DB가 손상되므로 **삭제 금지** (SAP Note 2083715)

- `RECLAIM LOG` 전에 세그먼트 상태를 먼저 확인. 공간이 회수돼도 `0 rows affected`로 표시되므로 결과는 `df -h`로 확인
- 백업 구성을 외부 업체가 하더라도 데이터, 로그, 카탈로그가 모두 포함됐는지 Basis에서 직접 확인해야 함
- 처음에는 테넌트 DB의 경로만 수정해 시스템 DB에서 같은 문제가 다시 발생함. **두 DB 모두** 확인 필요
- 카탈로그 백업 파일명은 `log_backup_0_0_0_0.<백업 ID>`라서 로그 백업으로 착각하기 쉬움

## English

### Environment

- Production system at a customer, 2025
- SAP_BASIS 7.40
- SAP HANA 2.0 (system DB + tenant DB)
- Veritas NetBackup (Backint)

### Symptom

- `/hana/log` on the production server grew to **957 GB of 1000 GB (96%)**
- When the log volume is full, the database stops accepting new requests or cannot be started (SAP Note 2083715), so this was fixed before it caused an outage
- Most log segments were in state `Truncated` (920 for the production indexserver)
- Backups failed at the catalog backup step

```
447: backup could not be completed: [110090] Error while backing up backup catalog,
[2000004] Cannot open file ... root= "/backup/<SID>/HDB00/backup/log/SYSTEMDB/"
usage= CATALOG_BACKUP, fs= nfs, rc=2: No such file or directory
```

### What was tried first

Ran `RECLAIM LOG` on the production server first to free up space quickly, but the usage did not go down

```sql
ALTER SYSTEM RECLAIM LOG;
```

- Why it did not work: <mark>`RECLAIM LOG` only returns `Free` segments to the file system</mark>. Most segments were still `Truncated`, meaning not backed up yet, so there was no space to release (SAP Note 2083715)
- Compared with the development system, the result depended on the segment state

| System | indexserver segments | Result of `RECLAIM LOG` |
|---|---|---|
| Production | 920 `Truncated` | No effect |
| Development | 58 `Free` | `/hana/log` 87 GB → 29 GB |

- The real question was why the logs were not being backed up, so the next step was to check the backup error and the catalog backup path

### Cause

> [!CAUTION]
> - The NetBackup setup by the backup vendor covered data and logs, but **left out the catalog**
> - `basepath_catalogbackup` still pointed to a NAS path (`/backup`) that was **no longer in use**

- Since HANA 2.0, the catalog backup path is configured separately from the log backup path (SAP Note 2504911)
- A log backup only counts as successful once the catalog is saved too. When the catalog backup fails, segments stay `Truncated` and cannot be reused (SAP Note 2083715)

#### Log segment states (SAP Note 2083715)

| State | Meaning | Backed up | Needed for restart | Reusable |
|---|---|---|---|---|
| Formatting | Being formatted, not used yet | - | - | - |
| Preallocated | Allocated in advance, never used | - | - | - |
| Writing | Currently being written | - | - | - |
| Closed | Closed, not backed up yet | No | Yes | No |
| **Truncated** | Not needed for restart, but <mark>not backed up yet</mark> | No | No | No |
| BackedUp | Backed up, kept because the savepoint has not been written yet | Yes | Yes | No |
| RetainedFree | Backed up, kept to resync system replication sites | Yes | No | No |
| **Free** | Backed up, can be reused | Yes | No | Yes |

- Many `Truncated` segments point to a log backup problem, many `BackedUp` segments to a savepoint problem
- Many `Free` segments mean the problem is already over, and `ALTER SYSTEM RECLAIM LOG` can release the space

### Solution

1. Checked the log segment states in the DBACOCKPIT SQL editor (SAP Note 2083715)

```sql
SELECT b.host, b.service_name, a.state, COUNT(*)
  FROM "PUBLIC"."M_LOG_SEGMENTS" a
  JOIN "PUBLIC"."M_SERVICES" b ON (a.host = b.host AND a.port = b.port)
 GROUP BY b.host, b.service_name, a.state;
```

Result on the production server. Almost all segments were `Truncated`, meaning not backed up, and only one was `Free`

```
HOST     SERVICE_NAME   STATE       COUNT
<host>   indexserver    Truncated     920
<host>   indexserver    Writing         1
<host>   xsengine       Truncated     222
<host>   xsengine       Writing         1
<host>   scriptserver   Writing         1
<host>   scriptserver   Free            1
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

3. Ran the same query again. As log backups succeeded, `Truncated` segments on the production server started changing to `Free` (indexserver: `Truncated` 920 → 720, xsengine: `Truncated` 222 → 0)

```
HOST     SERVICE_NAME   STATE          COUNT
<host>   indexserver    Writing            1
<host>   indexserver    Truncated        720
<host>   indexserver    Free             208
<host>   xsengine       Free             223
<host>   xsengine       RetainedFree       1
<host>   xsengine       Writing            1
<host>   scriptserver   Writing            1
<host>   scriptserver   Free               1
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
| Production | 957 GB (96%) | **30 GB (3%)** |
| Development | 87 GB (68%) | **2.4 GB (2%)** |

- Confirmed in NetBackup that catalog backups succeeded for both the system DB and the tenant DB

### Notes

> [!WARNING]
> **Never delete log segment files at OS level**, as this corrupts the database (SAP Note 2083715)

- Check the segment states before running `RECLAIM LOG`. It shows `0 rows affected` even when space is released, so check the result with `df -h`
- Even when a vendor sets up the backup, Basis should check that data, logs and the catalog are all included
- At first only the tenant DB path was corrected, so the same problem came back in the system DB. **Both need to be checked**
- Catalog backup files are named `log_backup_0_0_0_0.<backup ID>`, so they are easy to mistake for log backups

## SAP Notes

- 2083715 - Analyzing log volume full situations
- 2504911 - Backup location for backup catalog is not expected

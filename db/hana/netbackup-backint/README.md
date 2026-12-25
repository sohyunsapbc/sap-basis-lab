# HANA NetBackup(Backint) 백업 설정

[한국어](#한국어) | [English](#english)

## 한국어

SAP HANA의 데이터, 로그, 카탈로그 백업을 Backint로 Veritas NetBackup에 저장하도록 구성한 설정

### 환경

- SAP_BASIS 7.40
- SAP HANA 2.0 (시스템 DB + 테넌트 DB)
- Veritas NetBackup 10.5

### 백업 대상

> [!IMPORTANT]
> 세 가지를 **각각 설정** 필요, 시스템 DB와 테넌트 DB도 **따로 확인** 필요

| 대상 | Backint 사용 여부 | 파라미터 파일 |
|---|---|---|
| 데이터 | 백업 실행 시 Backint 지정 | `data_backup_parameter_file` |
| 로그 | `log_backup_using_backint` | `log_backup_parameter_file` |
| 카탈로그 | `catalog_backup_using_backint` | `catalog_backup_parameter_file` |

### 필요한 포트

NetBackup Master 서버와 DB 서버 사이에 양방향으로 열려 있어야 함

| 포트 | 용도 |
|---|---|
| 1556 | NetBackup 기본 통신 포트 (PBX) |
| 13724 | NetBackup 네트워크 데몬 (vnetd), 1556으로 연결되지 않을 때 사용 |

### 설정

`global.ini`에 설정하며 변경 방법은 세 가지

| 방법 | 위치 |
|---|---|
| HANA Studio | Administration > Configuration 탭 > `global.ini` |
| DBACOCKPIT | Configuration > INI Files |
| 명령어 | DB 서버에서 `hdbsql`로 접속 (아래 5번) |

이 환경에서는 보안 정책으로 HANA Studio 접속 포트가 열려 있지 않아 시스템 DB를 명령어로 변경

#### 1. 파라미터 파일

- `.utl` 파일은 NetBackup 담당자가 작성
- Basis는 전달받은 파일 경로를 `global.ini`에 등록, 시스템 DB와 테넌트 DB에 서로 다른 파일 지정

| DB | 파일 |
|---|---|
| 시스템 DB | `/usr/openv/netbackup/script/init<SID>_SYSTEM.utl` |
| 테넌트 DB | `/usr/openv/netbackup/script/init<SID>.utl` |

#### 2. `[backup]` 섹션 (테넌트 DB 예시)

```ini
[backup]
data_backup_parameter_file = /usr/openv/netbackup/script/init<SID>.utl
log_backup_using_backint = true
log_backup_parameter_file = /usr/openv/netbackup/script/init<SID>.utl
catalog_backup_using_backint = true
catalog_backup_parameter_file = /usr/openv/netbackup/script/init<SID>.utl
```

병렬 백업과 응답 대기 시간은 시스템 규모에 맞게 조정 (아래는 개발 시스템 설정 예시)

```ini
[backup]
parallel_data_backup_backint_channels = 4
parallel_data_backup_backint_size_threshold = 32
backint_response_timeout = 1800
```

| 파라미터 | 의미 |
|---|---|
| `parallel_data_backup_backint_channels` | 데이터 백업에 사용할 병렬 채널 수 |
| `parallel_data_backup_backint_size_threshold` | 병렬 채널을 사용하기 시작하는 서비스별 크기 (GB) |
| `backint_response_timeout` | Backint 응답 대기 시간 (초) |

#### 3. `[persistence]` 섹션

```ini
[persistence]
basepath_catalogbackup = $(DIR_INSTANCE)/backup/log
enable_auto_log_backup = yes
log_backup_timeout_s = 900
```

`basepath_catalogbackup`에 사용하지 않는 경로가 남아 있지 않은지 확인

#### 4. 로그 모드 (`log_mode`)

로그 백업은 <mark>`log_mode`가 `normal`일 때만 실행</mark>

| 값 | 로그 백업 | 복구 가능 시점 | 용도 |
|---|---|---|---|
| `normal` | 실행 | 원하는 시점까지 복구 가능 | 운영 시스템 |
| `overwrite` | 실행하지 않음 | 데이터 백업 시점까지만 복구 가능 | 로그 백업이 필요 없는 개발·테스트 시스템 |

> [!WARNING]
> `overwrite`에서 `normal`로 바꾼 뒤에는 데이터베이스를 재시작하고 **전체 데이터 백업 수행**

```sql
SELECT * FROM M_INIFILE_CONTENTS WHERE KEY = 'log_mode';

ALTER SYSTEM ALTER CONFIGURATION ('global.ini', 'SYSTEM')
  SET ('persistence', 'log_mode') = 'normal' WITH RECONFIGURE;
```

#### 5. 명령어로 변경

- DB 서버에서 `hdbsql`로 접속해 명령어로도 변경 가능 (`<nn>`은 HANA 인스턴스 번호)
- `-p` 옵션을 빼면 비밀번호를 따로 입력받으므로 명령 기록에 남지 않음

```bash
hdbsql -n localhost:3<nn>13 -u SYSTEM
```

```sql
-- 시스템 DB
ALTER SYSTEM ALTER CONFIGURATION ('global.ini', 'SYSTEM')
  SET ('backup', 'catalog_backup_using_backint') = 'true',
      ('backup', 'catalog_backup_parameter_file') = '/usr/openv/netbackup/script/init<SID>_SYSTEM.utl'
  WITH RECONFIGURE;

-- 테넌트 DB
ALTER SYSTEM ALTER CONFIGURATION ('global.ini', 'DATABASE', '<TENANT>')
  SET ('backup', 'catalog_backup_using_backint') = 'true',
      ('backup', 'catalog_backup_parameter_file') = '/usr/openv/netbackup/script/init<SID>.utl'
  WITH RECONFIGURE;
```

### 확인

설정값 조회

```sql
SELECT * FROM M_INIFILE_CONTENTS
 WHERE FILE_NAME = 'global.ini'
   AND (SECTION = 'backup' OR KEY LIKE 'basepath_%backup');
```

- NetBackup Job에서 시스템 DB와 테넌트 DB의 `log_backup_0_0_0_0`(카탈로그) 백업 성공 여부 확인
- `/hana/log` 사용량과 로그 세그먼트 상태 확인. `Truncated`가 계속 늘면 로그 백업이나 카탈로그 백업이 실패하고 있을 가능성 있음

### 주의점

> [!WARNING]
> 로그만 Backint로 설정하면 **카탈로그는 계속 파일로 백업됨**. 실제 사례: [HANA 카탈로그 백업 실패로 인한 로그 볼륨 증가](../../../troubleshooting/hana-log-volume-catalog-backup/)

- 카탈로그에는 전체 백업 이력이 들어 있어 정리하지 않으면 계속 커지므로, 오래된 백업 이력의 정기 정리 필요 (SAP Note 2505218)

## English

Setup for backing up SAP HANA data, logs and the backup catalog to Veritas NetBackup through Backint.

### Environment

- SAP_BASIS 7.40
- SAP HANA 2.0 (system DB + tenant DB)
- Veritas NetBackup 10.5

### What to back up

> [!IMPORTANT]
> - Each of the three has **its own settings**
> - Check the system DB and the tenant DB **separately**

| Target | Use Backint | Parameter file |
|---|---|---|
| Data | Choose Backint when running the backup | `data_backup_parameter_file` |
| Log | `log_backup_using_backint` | `log_backup_parameter_file` |
| Catalog | `catalog_backup_using_backint` | `catalog_backup_parameter_file` |

### Required ports

- Must be open in both directions between the NetBackup master server and the DB server

| Port | Used by |
|---|---|
| 1556 | Main NetBackup port (PBX) |
| 13724 | NetBackup network daemon (vnetd), used when 1556 cannot be reached |

### Setup

- Set in `global.ini`, in one of three ways

| Method | Where |
|---|---|
| HANA Studio | Administration > Configuration tab > `global.ini` |
| DBACOCKPIT | Configuration > INI Files |
| Commands | `hdbsql` on the DB server (see 5 below) |

- In this environment, the HANA Studio ports were not open due to security policy, so the system DB was changed with commands

#### 1. Parameter files

- The NetBackup administrator prepares the `.utl` files, and Basis registers their paths in `global.ini`
- The system DB and the tenant DB use different files

| DB | File |
|---|---|
| System DB | `/usr/openv/netbackup/script/init<SID>_SYSTEM.utl` |
| Tenant DB | `/usr/openv/netbackup/script/init<SID>.utl` |

#### 2. `[backup]` section (tenant DB example)

```ini
[backup]
data_backup_parameter_file = /usr/openv/netbackup/script/init<SID>.utl
log_backup_using_backint = true
log_backup_parameter_file = /usr/openv/netbackup/script/init<SID>.utl
catalog_backup_using_backint = true
catalog_backup_parameter_file = /usr/openv/netbackup/script/init<SID>.utl
```

- Adjust parallel backup and the response timeout to the size of the system. Example from a development system:

```ini
[backup]
parallel_data_backup_backint_channels = 4
parallel_data_backup_backint_size_threshold = 32
backint_response_timeout = 1800
```

| Parameter | Meaning |
|---|---|
| `parallel_data_backup_backint_channels` | Number of parallel channels for data backups |
| `parallel_data_backup_backint_size_threshold` | Size per service (GB) from which parallel channels are used |
| `backint_response_timeout` | How long to wait for a Backint response (seconds) |

#### 3. `[persistence]` section

```ini
[persistence]
basepath_catalogbackup = $(DIR_INSTANCE)/backup/log
enable_auto_log_backup = yes
log_backup_timeout_s = 900
```

- Make sure `basepath_catalogbackup` does not point to a path that is no longer in use

#### 4. Log mode (`log_mode`)

- <mark>Log backups only run when `log_mode` is `normal`</mark>

| Value | Log backup | Recovery | Used for |
|---|---|---|---|
| `normal` | Yes | To any point in time | Production systems |
| `overwrite` | No | Only to the time of a data backup | Development and test systems that do not need log backups |

> [!WARNING]
> After changing from `overwrite` to `normal`, restart the database and **take a full data backup**

```sql
SELECT * FROM M_INIFILE_CONTENTS WHERE KEY = 'log_mode';

ALTER SYSTEM ALTER CONFIGURATION ('global.ini', 'SYSTEM')
  SET ('persistence', 'log_mode') = 'normal' WITH RECONFIGURE;
```

#### 5. Changing parameters with commands

- Parameters can also be changed with commands in `hdbsql` on the DB server. `<nn>` is the HANA instance number
- Without the `-p` option, the password is prompted for and does not stay in the command history

```bash
hdbsql -n localhost:3<nn>13 -u SYSTEM
```

```sql
-- System DB
ALTER SYSTEM ALTER CONFIGURATION ('global.ini', 'SYSTEM')
  SET ('backup', 'catalog_backup_using_backint') = 'true',
      ('backup', 'catalog_backup_parameter_file') = '/usr/openv/netbackup/script/init<SID>_SYSTEM.utl'
  WITH RECONFIGURE;

-- Tenant DB
ALTER SYSTEM ALTER CONFIGURATION ('global.ini', 'DATABASE', '<TENANT>')
  SET ('backup', 'catalog_backup_using_backint') = 'true',
      ('backup', 'catalog_backup_parameter_file') = '/usr/openv/netbackup/script/init<SID>.utl'
  WITH RECONFIGURE;
```

### Checks

- Current settings

```sql
SELECT * FROM M_INIFILE_CONTENTS
 WHERE FILE_NAME = 'global.ini'
   AND (SECTION = 'backup' OR KEY LIKE 'basepath_%backup');
```

- NetBackup jobs for `log_backup_0_0_0_0` (catalog) succeed for both the system DB and the tenant DB
- `/hana/log` usage and log segment states. If `Truncated` keeps growing, log or catalog backups may be failing

### Notes

> [!WARNING]
> If only the log is set to Backint, **the catalog is still backed up to files**. Real case: [HANA log volume growth caused by failed catalog backups](../../../troubleshooting/hana-log-volume-catalog-backup/)

- The catalog holds the full backup history and keeps growing without housekeeping. Clean up old entries regularly (SAP Note 2505218)

## SAP Notes

- 2504911 - Backup location for backup catalog is not expected
- 2505218 - Large Log Backups due to large backup catalog

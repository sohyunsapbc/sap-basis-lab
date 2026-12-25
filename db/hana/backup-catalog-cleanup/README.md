# HANA 백업 카탈로그 정리

[한국어](#한국어) | [English](#english)

## 한국어

- 백업 이력이 쌓여 커진 HANA 백업 카탈로그 정리 기록
- HANA Studio에서 1년이 지난 이력 삭제, 이후에도 1년 기준으로 관리
- 목표 크기: SAP 점검 기준인 50 MB 이하

| 방법 | 용도 |
|---|---|
| HANA Studio | 화면에서 확인하며 정리 (실제 사용한 방법) |
| `hdbsql` 명령어 | OS에서 한 번만 정리 |
| HANACleaner | 주기적으로 자동 정리 |

### 환경

- SAP_BASIS 7.40
- SAP HANA 2.0 (시스템 DB + 테넌트 DB)
- 백업: Backint (Veritas NetBackup)

### 데이터, 로그, 카탈로그의 차이

| 구분 | 내용 | 복구할 때의 역할 |
|---|---|---|
| 데이터 백업 | 특정 시점의 DB 전체 데이터 | 복구의 시작점 |
| 로그 백업 | 데이터 백업 이후의 변경 내역 (redo log) | 원하는 시점까지 변경 내역을 다시 적용 |
| 백업 카탈로그 | 언제, 어떤 백업을, 어디에 받았는지 기록한 이력 | 복구에 필요한 데이터 백업과 로그 백업을 찾음 |

- 카탈로그에 들어 있는 것은 <mark>실제 데이터가 아니라 백업 목록</mark>
- 카탈로그 자체는 HANA DB 안에 저장, 백업할 때는 로그 백업의 일부로 함께 저장

### 저장 위치와 파일 이름

- 파일로 백업할 때의 기본 경로
- 하위 폴더: 시스템 DB는 `SYSTEMDB`, 테넌트 DB는 `DB_<TENANT>`

| 구분 | 기본 경로 | 경로 파라미터 (`global.ini` > `persistence`) |
|---|---|---|
| 데이터 백업 | `/usr/sap/<SID>/HDB<nn>/backup/data` | `basepath_databackup` |
| 로그 백업 | `/usr/sap/<SID>/HDB<nn>/backup/log` | `basepath_logbackup` |
| 카탈로그 백업 | `/usr/sap/<SID>/HDB<nn>/backup/log` | `basepath_catalogbackup` |

로그 백업과 카탈로그 백업은 기본 경로가 같아 한 폴더에 섞여 있으므로 파일 이름으로 구분

| 구분 | 파일 이름 |
|---|---|
| 데이터 백업 | `<prefix>_databackup_<볼륨 ID>_<파티션 ID>` |
| 로그 백업 | `log_backup_<볼륨 ID>_<파티션 ID>_<시작 로그 위치>_<끝 로그 위치>.<백업 ID>` |
| 카탈로그 백업 | `log_backup_0_0_0_0.<백업 ID>` |

- 이름이 `log_backup_0_0_0_0`으로 시작하면 카탈로그 백업
- 백업 ID는 백업한 시각을 밀리초로 나타낸 UNIX 시간 (예: `1737540343221` = 2025-01-22 19:05:43 KST)
- `basepath_logbackup`을 바꿔도 카탈로그 경로는 자동으로 바뀌지 않으므로 `basepath_catalogbackup`도 따로 확인 필요 (SAP Note 2504911)
- Backint 사용 시 파일 대신 NetBackup에 저장, 카탈로그 백업 이름은 백업 ID 없이 `log_backup_0_0_0_0`

### 카탈로그가 계속 커지는 이유

1. 데이터 백업과 로그 백업을 할 때마다 카탈로그에 이력 추가 (실패한 백업도 포함)
2. 로그 백업은 로그 세그먼트가 가득 차거나 `log_backup_timeout_s`(기본 900초)가 지나면 실행, 15분 간격이면 하루 약 96번
3. 백업이 끝날 때마다 늘어난 부분만이 아니라 **카탈로그 전체를 다시 백업**
4. 오래된 이력은 자동으로 삭제되지 않음

결과: 카탈로그가 커질수록 로그 백업 공간이 빠르게 차고 HANA의 CPU, 메모리 사용량도 증가

### 당시 쌓여 있던 크기 (실제 고객사 사례)

2025년 모 고객사 품질 서버의 로그 백업 폴더에서 확인한 파일 1개의 크기

| 구분 | 1월 | 4~5월 |
|---|---|---|
| 시스템 DB 카탈로그 백업 | 약 46 MB | 약 310 MB |
| 테넌트 DB 카탈로그 백업 | - | **약 628 MB** |
| 일반 로그 백업 | 약 1 MB | - |

- <mark>테넌트 DB의 카탈로그는 기준인 50 MB의 **12배 초과**</mark>
- 1월의 시스템 DB는 15분마다 약 46 MB의 카탈로그 백업 생성, 카탈로그만으로 하루 약 4.3 GB 누적

### 1. 현재 크기 확인

시스템 DB와 테넌트 DB에서 각각 확인

```sql
-- 카탈로그 항목 수
SELECT COUNT(*) FROM M_BACKUP_CATALOG;

-- 최근 카탈로그 백업 크기 (byte)
SELECT TOP 1 BACKUP_SIZE FROM M_BACKUP_CATALOG_FILES
 WHERE SOURCE_TYPE_NAME = 'catalog' ORDER BY BACKUP_ID DESC;

-- 가장 오래된 백업
SELECT MIN(SYS_START_TIME) FROM M_BACKUP_CATALOG;
```

### 2. HANA Studio로 정리

최근 1년의 이력은 남기고 그 이전 이력 삭제

1. 시스템 DB 또는 테넌트 DB의 Backup 메뉴에서 Backup Catalog 탭 열기
2. 남길 가장 오래된 데이터 백업 선택 후 우클릭 (1년을 남기려면 최근 1년 안에서 가장 오래된 데이터 백업)
3. Delete Older Backups 선택
4. 삭제 범위 선택 후 Finish
5. 1번 쿼리로 크기와 가장 오래된 백업 날짜 재확인

| 삭제 범위 | 의미 |
|---|---|
| Catalog | 카탈로그 항목만 삭제 |
| Catalog and Backup Location | 카탈로그 항목과 실제 백업을 함께 삭제 |

카탈로그가 너무 커서 화면이 멈추거나 메모리 오류가 나면 3번의 명령어로 정리 (SAP Note 2921915)

### 3. 명령어로 한 번만 정리

- DB 서버에서 `<sid>adm` 사용자로 `hdbsql` 실행, 비밀번호는 실행 후 입력
- DB 사용자에게 필요한 권한: `BACKUP ADMIN`, `CATALOG READ`

```bash
su - <sid>adm

# 성공한 데이터 백업 목록에서 남길 가장 오래된 백업의 BACKUP_ID 확인
hdbsql -n localhost:3<nn>13 -u SYSTEM -d <TENANT> "SELECT BACKUP_ID, SYS_START_TIME FROM M_BACKUP_CATALOG WHERE ENTRY_TYPE_NAME = 'complete data backup' AND STATE_NAME = 'successful' ORDER BY SYS_START_TIME DESC"

# 그 백업보다 이전 항목을 카탈로그에서 삭제
hdbsql -n localhost:3<nn>13 -u SYSTEM -d <TENANT> "BACKUP CATALOG DELETE ALL BEFORE BACKUP_ID <backup_id>"
```

- 시스템 DB는 `-d SYSTEMDB`로 지정
- 정리 후 1번 쿼리로 항목 수와 크기 재확인

### 4. HANACleaner로 주기 정리

#### Python 확인

HANACleaner는 Python 스크립트이며 Python은 HANA 서버에 함께 설치됨. OS에 따로 설치할 필요 없이 `<sid>adm` 사용자로 실행

```bash
su - <sid>adm
which python
python --version
```

| HANA 버전 | Python |
|---|---|
| HANA 2.0 SPS05 이하 | 2.7 |
| HANA 2.0 SPS06 이상 | 3.7 |

`SyntaxError: Missing parentheses in call to 'print'` 오류가 나면 스크립트가 예전 버전이므로 최신 `hanacleaner.py`로 교체 (SAP Note 3190681)

#### 스크립트와 접속 키 준비

- `hanacleaner.py`는 SAP Note 2399996의 링크에서 받아 파일 그대로 업로드
- DB 사용자에게 필요한 권한: `BACKUP ADMIN`, `CATALOG READ`

```bash
# 접속 키 등록 (HANACleaner 기본 키 이름: SYSTEMKEY)
hdbuserstore SET SYSTEMKEY <host>:3<nn>13 <user> <password>
hdbuserstore LIST SYSTEMKEY
```

테넌트 DB까지 정리할 때는 `-k`에 키를 여러 개 지정하거나 `-dbs`로 대상 DB 지정

#### 보존 기준

| 옵션 | 의미 |
|---|---|
| `-be 10` | 최근 데이터 백업 10개는 보존 |
| `-bd 30` | 최근 30일의 데이터 백업은 보존 |
| `-bb true` | 카탈로그 항목과 함께 실제 백업도 삭제 (기본값 `false`) |

- `-be`와 `-bd`를 함께 쓰면 더 많이 남기는 쪽 적용
- 위 숫자는 예시이며 백업 보존 정책에 맞게 결정 (1년을 남기려면 `-bd 365`)

#### 실행

> [!TIP]
> 먼저 **삭제하지 않고 실행될 SQL만 확인**

```bash
# 시험 실행: SQL을 실행하지 않고 출력만
python hanacleaner.py -be 10 -bd 30 -es false -os true

# 실제 정리
python hanacleaner.py -be 10 -bd 30
```

실행이 끝나면 1번 쿼리로 항목 수와 크기 재확인

#### 주기 실행

cron은 `<sid>adm`의 환경 변수를 읽지 않으므로 셸 스크립트에서 환경을 먼저 불러오기

```bash
#!/bin/bash
# hanacleaner.sh
source $HOME/.bashrc
python <path>/hanacleaner.py -be 10 -bd 30 -op <path>/log -or 30
```

```bash
# crontab -e (<sid>adm): 매주 일요일 02:00
0 2 * * 0 <path>/hanacleaner.sh
```

### 주의사항

> [!WARNING]
> - HANA Studio의 Catalog and Backup Location, SQL의 `COMPLETE`, HANACleaner의 `-bb true`는 **NetBackup에 저장된 백업까지 삭제**, 보존 정책 확인 후 사용
> - 카탈로그 항목만 삭제하면 해당 백업은 이후 HANA에서 삭제할 수 없으므로 NetBackup의 보존 기간으로 관리
> - 삭제한 시점 이전으로는 특정 시점 복구(Point-in-time recovery) 불가
> - 백업 파일을 OS에서 **직접 삭제 금지**
> - HANACleaner는 SAP 공식 지원 대상이 아니므로 테스트 시스템에서 먼저 확인

## English

How I cleaned up a HANA backup catalog that had grown over time. I deleted the history older than one year in HANA Studio and keep one year of history since then. The target size is below 50 MB, the threshold used in the SAP mini checks.

| Method | Use |
|---|---|
| HANA Studio | Clean up on screen (the method actually used) |
| `hdbsql` command | One-time cleanup from the OS |
| HANACleaner | Regular automatic cleanup |

### Environment

- SAP_BASIS 7.40
- SAP HANA 2.0 (system DB + tenant DB)
- Backup: Backint (Veritas NetBackup)

### Data, log and catalog

| Type | Content | Role in a recovery |
|---|---|---|
| Data backup | All data of the database at a point in time | Starting point |
| Log backup | Changes made after the data backup (redo log) | Replays the changes up to the required time |
| Backup catalog | History of which backup was taken, when and where | Finds the data and log backups needed |

The catalog holds <mark>the list of backups, not the data itself</mark>. It is stored inside the HANA database and is backed up as part of the log backups.

### Locations and file names

These are the default paths for file-based backups. The system DB uses the subfolder `SYSTEMDB` and each tenant DB uses `DB_<TENANT>`.

| Type | Default path | Path parameter (`global.ini` > `persistence`) |
|---|---|---|
| Data backup | `/usr/sap/<SID>/HDB<nn>/backup/data` | `basepath_databackup` |
| Log backup | `/usr/sap/<SID>/HDB<nn>/backup/log` | `basepath_logbackup` |
| Catalog backup | `/usr/sap/<SID>/HDB<nn>/backup/log` | `basepath_catalogbackup` |

Log backups and catalog backups share the same default folder, so tell them apart by file name.

| Type | File name |
|---|---|
| Data backup | `<prefix>_databackup_<volume ID>_<partition ID>` |
| Log backup | `log_backup_<volume ID>_<partition ID>_<first log position>_<last log position>.<backup ID>` |
| Catalog backup | `log_backup_0_0_0_0.<backup ID>` |

- A name starting with `log_backup_0_0_0_0` is a catalog backup.
- The backup ID is the backup time as a UNIX timestamp in milliseconds. For example, `1737540343221` is 2025-01-22 19:05:43 (KST).
- Changing `basepath_logbackup` does not change the catalog path, so check `basepath_catalogbackup` as well. (SAP Note 2504911)
- With Backint, the backups go to NetBackup instead of files, and the catalog backup is named `log_backup_0_0_0_0` without a backup ID.

### Why the catalog keeps growing

1. Every data backup and log backup adds an entry to the catalog. Failed backups are recorded too.
2. A log backup runs when a log segment is full or when `log_backup_timeout_s` (default 900 seconds) has passed. At 15-minute intervals, that is about 96 times a day.
3. After each backup, **the whole catalog is backed up again**, not only the new entries.
4. Old entries are not deleted automatically.

As the catalog grows, the log backup space fills up faster and HANA uses more CPU and memory.

### Size at that time (real customer case)

Size of a single file in the log backup folders of a customer's QA server in 2025:

| Type | January | April to May |
|---|---|---|
| System DB catalog backup | about 46 MB | about 310 MB |
| Tenant DB catalog backup | - | **about 628 MB** |
| Ordinary log backup | about 1 MB | - |

<mark>The tenant DB catalog was **more than 12 times** the 50 MB threshold.</mark> In January, the system DB wrote a catalog backup of about 46 MB every 15 minutes, which adds up to about 4.3 GB a day for the catalog alone.

### 1. Check the current size

Run this in the system DB and in each tenant DB.

```sql
-- Number of catalog entries
SELECT COUNT(*) FROM M_BACKUP_CATALOG;

-- Size of the latest catalog backup (bytes)
SELECT TOP 1 BACKUP_SIZE FROM M_BACKUP_CATALOG_FILES
 WHERE SOURCE_TYPE_NAME = 'catalog' ORDER BY BACKUP_ID DESC;

-- Oldest backup
SELECT MIN(SYS_START_TIME) FROM M_BACKUP_CATALOG;
```

### 2. Clean up in HANA Studio

I kept the last year of history and deleted everything older.

1. Open the Backup Catalog tab from the Backup menu of the system DB or tenant DB.
2. Right-click the oldest data backup you want to keep. To keep one year, choose the oldest data backup within the last year.
3. Choose Delete Older Backups.
4. Select what to delete and choose Finish.
5. Run the queries from step 1 again to check the size and the date of the oldest backup.

| Option | Meaning |
|---|---|
| Catalog | Delete the catalog entries only |
| Catalog and Backup Location | Delete the catalog entries and the backups themselves |

If the catalog is so large that the screen freezes or a memory error occurs, use the commands in step 3. (SAP Note 2921915)

### 3. One-time cleanup by command

Run `hdbsql` as `<sid>adm` on the DB server. The DB user needs `BACKUP ADMIN` and `CATALOG READ`. The password is entered at the prompt.

```bash
su - <sid>adm

# Find the BACKUP_ID of the oldest successful data backup to keep
hdbsql -n localhost:3<nn>13 -u SYSTEM -d <TENANT> "SELECT BACKUP_ID, SYS_START_TIME FROM M_BACKUP_CATALOG WHERE ENTRY_TYPE_NAME = 'complete data backup' AND STATE_NAME = 'successful' ORDER BY SYS_START_TIME DESC"

# Delete everything before that backup from the catalog
hdbsql -n localhost:3<nn>13 -u SYSTEM -d <TENANT> "BACKUP CATALOG DELETE ALL BEFORE BACKUP_ID <backup_id>"
```

For the system DB, use `-d SYSTEMDB`. Then run the queries from step 1 again to compare the number of entries and the size.

### 4. Regular cleanup with HANACleaner

#### Check Python

HANACleaner is a Python script. Python is delivered with the HANA server, so no separate OS installation is needed. Run it as `<sid>adm`.

```bash
su - <sid>adm
which python
python --version
```

| HANA version | Python |
|---|---|
| HANA 2.0 SPS05 and lower | 2.7 |
| HANA 2.0 SPS06 and higher | 3.7 |

If you get `SyntaxError: Missing parentheses in call to 'print'`, the script is outdated. Replace it with the latest `hanacleaner.py`. (SAP Note 3190681)

#### Prepare the script and the user key

Download `hanacleaner.py` from the link in SAP Note 2399996 and upload it as a file. The DB user needs `BACKUP ADMIN` and `CATALOG READ`.

```bash
# Register the key (HANACleaner default key name: SYSTEMKEY)
hdbuserstore SET SYSTEMKEY <host>:3<nn>13 <user> <password>
hdbuserstore LIST SYSTEMKEY
```

To clean up tenant DBs as well, pass several keys with `-k` or list the databases with `-dbs`.

#### Retention

| Option | Meaning |
|---|---|
| `-be 10` | Keep the latest 10 data backups |
| `-bd 30` | Keep the data backups of the last 30 days |
| `-bb true` | Also delete the backups themselves (default `false`) |

When `-be` and `-bd` are used together, the one that keeps more entries applies. The numbers are examples; set them according to your backup retention policy. To keep one year, use `-bd 365`.

#### Run

> [!TIP]
> First check the SQL that would be executed, **without deleting anything**.

```bash
# Test run: print the SQL only
python hanacleaner.py -be 10 -bd 30 -es false -os true

# Actual cleanup
python hanacleaner.py -be 10 -bd 30
```

Then run the queries from step 1 again to compare the number of entries and the size.

#### Schedule

cron does not load the `<sid>adm` environment, so load it in a shell script first.

```bash
#!/bin/bash
# hanacleaner.sh
source $HOME/.bashrc
python <path>/hanacleaner.py -be 10 -bd 30 -op <path>/log -or 30
```

```bash
# crontab -e (<sid>adm): every Sunday at 02:00
0 2 * * 0 <path>/hanacleaner.sh
```

### Notes

> [!WARNING]
> - Catalog and Backup Location in HANA Studio, `COMPLETE` in SQL and `-bb true` in HANACleaner **also delete the backups stored in NetBackup**. Check the retention policy first.
> - If only the catalog entries are deleted, HANA can no longer delete those backups later, so they are managed by the NetBackup retention period.
> - Point-in-time recovery to a time before the deleted entries is no longer possible.
> - **Do not delete backup files directly at OS level.**
> - HANACleaner is not officially supported by SAP, so test it on a test system first.

## SAP Notes

- 1642148 - FAQ: SAP HANA Database Backup & Recovery
- 2504911 - Backup location for backup catalog is not expected
- 2096851 - Backup related Housekeeping using HANA Studio
- 2399996 - How-To: Configuring automatic SAP HANA Cleanup with SAP HANACleaner
- 2951885 - Using SAP HANACleaner with Multitenant Database Containers
- 3190681 - Error "SyntaxError: Missing parentheses in call to 'print'" when calling SAP HANACleaner
- 2921915 - Backup related Housekeeping using BACKUP CATALOG DELETE Statement
- 2505218 - Large Log Backups due to large backup catalog
- 2962726 - HANA DB generating many catalog backup files
- 3339034 - SAP HANA multiple issue (Alert ID: 2, 36, 55, 65) caused by large Log Backups due to large Backup Catalog size

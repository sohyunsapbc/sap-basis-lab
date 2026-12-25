# HANA 백업 카탈로그 정리

[한국어](#한국어) | [English](#english)

## 한국어

백업 이력이 쌓여 커진 HANA 백업 카탈로그를 정리하는 방법입니다. SAP 점검 기준인 50 MB 이하로 관리하는 것이 목표입니다.

| 방법 | 용도 |
|---|---|
| HANA Studio | 화면에서 확인하며 정리 (실제 사용한 방법) |
| `hdbsql` 명령어 | OS에서 한 번만 정리 |
| HANACleaner | 주기적으로 자동 정리 |

### 환경

- SAP_BASIS 7.40
- SAP HANA 2.0 (시스템 DB + 테넌트 DB)
- 백업: Backint (Veritas NetBackup)

### 정리가 필요한 이유

백업 카탈로그에는 모든 백업 이력이 저장되며 자동으로 줄어들지 않습니다. 로그 백업을 할 때마다 카탈로그도 함께 백업되므로, 카탈로그가 커지면 다음 문제가 생깁니다.

- 로그 백업 용량 증가
- HANA CPU, 메모리 사용량 증가
- 백업 저장 공간 부족

### 1. 현재 크기 확인

시스템 DB와 테넌트 DB에서 각각 확인합니다.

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

1. 시스템 DB 또는 테넌트 DB의 Backup 메뉴에서 Backup Catalog 탭을 엽니다.
2. 남길 가장 오래된 데이터 백업을 선택하고 우클릭합니다.
3. Delete Older Backups를 선택합니다.
4. 삭제 범위를 선택하고 Finish를 누릅니다.

| 삭제 범위 | 의미 |
|---|---|
| Catalog | 카탈로그 항목만 삭제 |
| Catalog and Backup Location | 카탈로그 항목과 실제 백업을 함께 삭제 |

카탈로그가 너무 커서 화면이 멈추거나 메모리 오류가 나면 3번의 명령어로 정리합니다. (SAP Note 2921915)

### 3. 명령어로 한 번만 정리

DB 서버에서 `<sid>adm` 사용자로 `hdbsql`을 실행합니다. DB 사용자에게는 `BACKUP ADMIN`, `CATALOG READ` 권한이 필요하며, 비밀번호는 실행 후 입력합니다.

```bash
su - <sid>adm

# 성공한 데이터 백업 목록에서 남길 가장 오래된 백업의 BACKUP_ID 확인
hdbsql -n localhost:3<nn>13 -u SYSTEM -d <TENANT> "SELECT BACKUP_ID, SYS_START_TIME FROM M_BACKUP_CATALOG WHERE ENTRY_TYPE_NAME = 'complete data backup' AND STATE_NAME = 'successful' ORDER BY SYS_START_TIME DESC"

# 그 백업보다 이전 항목을 카탈로그에서 삭제
hdbsql -n localhost:3<nn>13 -u SYSTEM -d <TENANT> "BACKUP CATALOG DELETE ALL BEFORE BACKUP_ID <backup_id>"
```

시스템 DB는 `-d SYSTEMDB`로 지정합니다. 정리 후 1번 쿼리로 항목 수와 크기를 다시 확인합니다.

### 4. HANACleaner로 주기 정리

#### Python 확인

HANACleaner는 Python 스크립트입니다. HANA 서버에는 Python이 함께 설치되므로 OS에 따로 설치하지 않고 `<sid>adm` 사용자로 실행합니다.

```bash
su - <sid>adm
which python
python --version
```

| HANA 버전 | Python |
|---|---|
| HANA 2.0 SPS05 이하 | 2.7 |
| HANA 2.0 SPS06 이상 | 3.7 |

`SyntaxError: Missing parentheses in call to 'print'` 오류가 나면 스크립트가 예전 버전이므로 최신 `hanacleaner.py`로 교체합니다. (SAP Note 3190681)

#### 스크립트와 접속 키 준비

`hanacleaner.py`는 SAP Note 2399996의 링크에서 받아 파일 그대로 업로드합니다. DB 사용자에게는 `BACKUP ADMIN`, `CATALOG READ` 권한이 필요합니다.

```bash
# 접속 키 등록 (HANACleaner 기본 키 이름: SYSTEMKEY)
hdbuserstore SET SYSTEMKEY <host>:3<nn>13 <user> <password>
hdbuserstore LIST SYSTEMKEY
```

테넌트 DB까지 정리할 때는 `-k`에 키를 여러 개 지정하거나 `-dbs`로 대상 DB를 지정합니다.

#### 보존 기준

| 옵션 | 의미 |
|---|---|
| `-be 10` | 최근 데이터 백업 10개는 보존 |
| `-bd 30` | 최근 30일의 데이터 백업은 보존 |
| `-bb true` | 카탈로그 항목과 함께 실제 백업도 삭제 (기본값 `false`) |

`-be`와 `-bd`를 함께 쓰면 더 많이 남기는 쪽이 적용됩니다. 위 숫자는 예시이며 백업 보존 정책에 맞게 정합니다.

#### 실행

먼저 삭제하지 않고 실행될 SQL만 확인합니다.

```bash
# 시험 실행: SQL을 실행하지 않고 출력만
python hanacleaner.py -be 10 -bd 30 -es false -os true

# 실제 정리
python hanacleaner.py -be 10 -bd 30
```

실행이 끝나면 1번 쿼리로 항목 수와 크기를 다시 확인합니다.

#### 주기 실행

cron은 `<sid>adm`의 환경 변수를 읽지 않으므로 셸 스크립트에서 환경을 먼저 불러옵니다.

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

- HANA Studio의 Catalog and Backup Location, SQL의 `COMPLETE`, HANACleaner의 `-bb true`는 NetBackup에 저장된 백업까지 삭제합니다. 보존 정책을 확인한 뒤 사용합니다.
- 카탈로그 항목만 삭제하면 해당 백업은 이후 HANA에서 삭제할 수 없으므로 NetBackup의 보존 기간으로 관리합니다.
- 삭제한 시점 이전으로는 특정 시점 복구(Point-in-time recovery)를 할 수 없습니다.
- 백업 파일을 OS에서 직접 삭제하지 않습니다.
- HANACleaner는 SAP 공식 지원 대상이 아니므로 테스트 시스템에서 먼저 확인합니다.

## English

How to clean up a HANA backup catalog that has grown over time. The goal is to keep it below 50 MB, the threshold used in the SAP mini checks.

| Method | Use |
|---|---|
| HANA Studio | Clean up on screen (the method actually used) |
| `hdbsql` command | One-time cleanup from the OS |
| HANACleaner | Regular automatic cleanup |

### Environment

- SAP_BASIS 7.40
- SAP HANA 2.0 (system DB + tenant DB)
- Backup: Backint (Veritas NetBackup)

### Why it is needed

The backup catalog keeps the history of every backup and does not shrink on its own. It is backed up together with every log backup, so a large catalog causes:

- Larger log backups
- Higher HANA CPU and memory usage
- Shortage of backup space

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

1. Open the Backup Catalog tab from the Backup menu of the system DB or tenant DB.
2. Right-click the oldest data backup you want to keep.
3. Choose Delete Older Backups.
4. Select what to delete and choose Finish.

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

When `-be` and `-bd` are used together, the one that keeps more entries applies. The numbers are examples; set them according to your backup retention policy.

#### Run

First check the SQL that would be executed, without deleting anything.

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

- Catalog and Backup Location in HANA Studio, `COMPLETE` in SQL and `-bb true` in HANACleaner also delete the backups stored in NetBackup. Check the retention policy first.
- If only the catalog entries are deleted, HANA can no longer delete those backups later, so they are managed by the NetBackup retention period.
- Point-in-time recovery to a time before the deleted entries is no longer possible.
- Do not delete backup files directly at OS level.
- HANACleaner is not officially supported by SAP, so test it on a test system first.

## SAP Notes

- 2096851 - Backup related Housekeeping using HANA Studio
- 2399996 - How-To: Configuring automatic SAP HANA Cleanup with SAP HANACleaner
- 2951885 - Using SAP HANACleaner with Multitenant Database Containers
- 3190681 - Error "SyntaxError: Missing parentheses in call to 'print'" when calling SAP HANACleaner
- 2921915 - Backup related Housekeeping using BACKUP CATALOG DELETE Statement
- 2505218 - Large Log Backups due to large backup catalog
- 3339034 - SAP HANA multiple issue (Alert ID: 2, 36, 55, 65) caused by large Log Backups due to large Backup Catalog size

# SUM 오류: No definition for SQL task id 'ORA_SPACECHK_SELTABLESPACE'

# SUM error: No definition for SQL task id 'ORA_SPACECHK_SELTABLESPACE'

## 한국어

### 환경

- 2025년 고객사 S/4HANA 전환 프로젝트, 운영 서버 리허설 중 발생
- SAP ECC 6.0 (커널 721) → SAP S/4HANA 2023
- SUM 2.0 SP22, DMO with System Move
- Oracle 12.1.0.2, Windows Server 2012 R2
- DB 서버와 애플리케이션 서버(CI, AP) 분리 구성

### 증상

- SUM 사전 점검 중 오류로 중단

```
No definition for SQL task id 'ORA_SPACECHK_SELTABLESPACE'
```

- 앞선 테스트 전환에서는 없던 오류
- 문구만으로는 Oracle Client 문제인지 알기 어려움

### 시도한 조치

| 조치 | 결과 |
| --- | --- |
| Oracle `PATH` 환경 변수 수정 후 SUM 재시작 | 같은 오류 |
| SUM 폴더 전체를 SAP에 전달, 개발팀 분석 요청 | 분석 대기, 자체 점검 병행 |
| 테스트 서버와 운영 서버의 Oracle 환경 비교 | Oracle Client 버전이 서로 다른 것을 확인 |

### 원인을 찾은 과정

1. 오류의 작업 이름이 `ORA_`로 시작하고 테이블스페이스 점검 단계여서 DB 쪽 문제로 판단
2. <mark>같은 SUM으로 테스트 서버에서는 성공, 운영 서버에서만 실패</mark> → 두 서버의 차이 비교
3. Oracle Client 버전이 다른 것을 확인
4. SUM의 Client 버전 요구 사항 확인 후 직접 교체

### 원인

> [!CAUTION]
> 애플리케이션 서버의 Oracle Client가 **SUM의 최소 조건 미달**

| 항목 | 최소 조건 | 당시 버전 | 충족 |
| --- | --- | --- | --- |
| Oracle DB | 12 이상 | 12.1.0.2 | O |
| Oracle Client (CI, AP) | 12.1.0.2 V2 이상 | <mark>**11.2.0.4**</mark> | <mark>**X**</mark> |

- 최소 조건은 전환 목표가 S/4HANA처럼 NetWeaver 7.5 이상일 때 적용 (SAP Note 2976852)
- SUM 전환 가이드(2.0 SP22, 4.3.5)의 시작 전 조건: DB 서버와 애플리케이션 서버가 분리된 경우 애플리케이션 서버에 최신 DB Client 설치
- 가이드에는 Oracle Client의 버전 번호가 없고, 번호는 노트에서 확인 가능

> [!NOTE]
> 12.1 DB와 11.2.0.4 Client는 평소 ECC 운영에서는 **지원되는 조합** (SAP Note 1914631), 그래서 전환 전에는 드러나지 않음

### 해결

Oracle Client를 12.2로 직접 교체 (SAP Note 998004)

```diff
- Oracle Client 11.2.0.4: SUM 최소 조건 미달
+ Oracle Client 12.2: 최소 조건 충족
```

교체한 위치

| 위치 | 파라미터 | 경로 |
| --- | --- | --- |
| 공유 폴더 (`sapmnt`) | `DIR_CT_RUN` | `\\<SAPGLOBALHOST>\sapmnt\<SID>\SYS\exe\uc\NTAMD64` |
| CI | `DIR_EXECUTABLE` | `F:\usr\sap\<SID>\DVEBMGS00\exe` |
| AP | `DIR_EXECUTABLE` | `F:\usr\sap\<SID>\D00\exe` |

1. 커널 디렉터리 백업
2. SAP 서비스 중지
3. 기존 Client 삭제: 중앙 실행 디렉터리(`DIR_CT_RUN`)와 각 인스턴스의 `DIR_EXECUTABLE`에서 실행

   ```
   cscript.exe //nologo deldbclient.vbs
   ```

4. 같은 디렉터리에 새 Client 압축 해제

   ```
   SAPCAR -xvf OCL12264.SAR
   ```

5. SAP 서비스 시작
6. `DB02`, `ST22`, `SM21` 점검
7. SUM 재실행 → 정상 진행

> [!WARNING]
> **AP 서버의 Client만 교체하면 적용되지 않음.** `sapmnt`의 `DIR_CT_RUN`도 함께 교체, CI도 중지 필요
>
> SAP을 시작할 때 `DIR_CT_RUN`의 Client가 각 서버의 `DIR_EXECUTABLE`로 복사되기 때문 (SAP Note 998004)

### 전환 전 확인 사항

> [!TIP]
> - DB 버전과 함께 **모든 애플리케이션 서버의 Oracle Client 버전** 확인
> - 테스트 서버와 운영 서버의 Client 버전이 같은지 비교

### 관련 SAP Note

| 노트 | 내용 |
| --- | --- |
| 2976852 | Oracle 환경의 SUM 추가 정보, 최소 버전 |
| 998004 | Windows의 Oracle Instant Client 업데이트 |
| 1914631 | Oracle 12.1 기술 정보, 지원 Client 버전 |
| 2588519 | 낮은 Client 버전으로 SUM이 중단되는 다른 사례 |

## English

### Environment

- Customer S/4HANA conversion project in 2025, during the rehearsal on the production servers
- SAP ECC 6.0 (kernel 721) to SAP S/4HANA 2023
- SUM 2.0 SP22, DMO with System Move
- Oracle 12.1.0.2, Windows Server 2012 R2
- Database server separate from the application servers (CI, AP)

### Symptom

- SUM stopped during the pre-checks

```
No definition for SQL task id 'ORA_SPACECHK_SELTABLESPACE'
```

- Not seen in the earlier test conversions
- The message itself does not point to the Oracle Client

### What was tried

| Action | Result |
| --- | --- |
| Corrected the Oracle `PATH` variable and restarted SUM | Same error |
| Sent the full SUM folder to SAP for analysis by development | Own checks continued while waiting |
| Compared the Oracle setup of the test and production servers | Different Oracle Client versions found |

### How the cause was found

1. The task name starts with `ORA_` and belongs to the tablespace check, so the problem was likely on the database side
2. <mark>The same SUM version worked on the test server and failed only on production</mark>, so I compared the two servers
3. The Oracle Client versions were different
4. I checked the client version SUM requires and replaced the client myself

### Cause

> [!CAUTION]
> The Oracle Client on the application servers was **below the minimum required by SUM**

| Item | Minimum | Version in place | Met |
| --- | --- | --- | --- |
| Oracle database | 12 or higher | 12.1.0.2 | Yes |
| Oracle Client (CI, AP) | 12.1.0.2 V2 or higher | <mark>**11.2.0.4**</mark> | <mark>**No**</mark> |

- The minimum applies when the target is NetWeaver 7.5 or higher, such as S/4HANA (SAP Note 2976852)
- Prerequisite in the SUM conversion guide (2.0 SP22, section 4.3.5): if the database server and the application server are separate, install the latest database client on the application server
- The guide gives no Oracle Client version number; the number is in the note

> [!NOTE]
> A 12.1 database with an 11.2.0.4 client is **supported for normal ECC operation** (SAP Note 1914631), so nothing showed up before the conversion

### Fix

I replaced the Oracle Client with 12.2 (SAP Note 998004)

```diff
- Oracle Client 11.2.0.4: below the SUM minimum
+ Oracle Client 12.2: meets the SUM minimum
```

Directories that were updated

| Location | Parameter | Path |
| --- | --- | --- |
| Shared folder (`sapmnt`) | `DIR_CT_RUN` | `\\<SAPGLOBALHOST>\sapmnt\<SID>\SYS\exe\uc\NTAMD64` |
| CI | `DIR_EXECUTABLE` | `F:\usr\sap\<SID>\DVEBMGS00\exe` |
| AP | `DIR_EXECUTABLE` | `F:\usr\sap\<SID>\D00\exe` |

1. Back up the kernel directories
2. Stop the SAP services
3. Delete the old client in the central executable directory (`DIR_CT_RUN`) and in `DIR_EXECUTABLE` of each instance

   ```
   cscript.exe //nologo deldbclient.vbs
   ```

4. Extract the new client in the same directories

   ```
   SAPCAR -xvf OCL12264.SAR
   ```

5. Start the SAP services
6. Check `DB02`, `ST22` and `SM21`
7. Rerun SUM: continued without the error

> [!WARNING]
> **Replacing the client only on the AP server had no effect.** The client in `DIR_CT_RUN` on `sapmnt` also had to be replaced, with the CI stopped as well
>
> At startup, SAP copies the client from `DIR_CT_RUN` to `DIR_EXECUTABLE` on each server (SAP Note 998004)

### Check before a conversion

> [!TIP]
> - The Oracle Client version on **every application server**, not only the database version
> - Whether the test and production servers have the same client version

### Related SAP Notes

| Note | Content |
| --- | --- |
| 2976852 | Additional information on SUM with Oracle, minimum versions |
| 998004 | Updating the Oracle Instant Client on Windows |
| 1914631 | Oracle 12.1 technical information, supported client versions |
| 2588519 | Another case of SUM stopping because of an old client |

# 스탠다드 펑션모듈 삭제로 인한 SYNTAX_ERROR 덤프

[한국어](#한국어) | [English](#english)

## 한국어

2026년 모 고객사 개발 시스템에서 실제로 발생한 장애 사례

### 환경

- SAP S/4HANA 2023 (SAP_BASIS 7.58), 개발 시스템

### 증상

- ST22에 `SYNTAX_ERROR` 덤프 대량 발생
- SE10, STMS 등 여러 트랜잭션에서 덤프 발생
- SU01도 오류로 사용자 생성 불가. SAP 지원용 계정을 새로 만들 수 없어 SAP 지원을 받는 데 제약

```
Runtime Errors         SYNTAX_ERROR
ABAP: Program          SAPLSUGZ
Application Component  BC-UPG-TLS-TLA
Transaction            SE10

Short Text
    Syntax error in program "SAPLSUGZ".

    In include "LSUGZU15", in line 15 of program "SAPLSUGZ",
    the following syntax errors have occurred:
    FORM "CHECK_SOI_UPGRADE" does not exist.
```

### 원인

> [!CAUTION]
> 스탠다드 펑션그룹 `SUGZ`의 펑션모듈 `UPGRUNT_CHECK_ZDM_RUNNING`이 **개발 시스템에서 삭제됨** (개발 패키지 정리 중 함께 삭제된 것으로 추정)

- 펑션그룹은 하나의 프로그램(`SAPLSUGZ`)으로 컴파일되므로, 구문 오류가 생기면 같은 그룹의 펑션모듈을 모두 사용할 수 없음
- SE10은 검색 도움말(F4) 처리 중 `UPG_IS_TMP_SYSTEM` 호출 시점에 종료

SE80에서 비교한 `SUGZ`의 서브루틴 (7개 중 5개 누락):

| 서브루틴 | 정상 시스템 | 개발 시스템 |
|---|---|---|
| `CHECK_ANY_UPGRADE_RUNNING` | 있음 | **없음** |
| `CHECK_BRIDGE_SIMULATION` | 있음 | **없음** |
| `CHECK_SOI_UPGRADE` | 있음 | **없음** |
| `CHECK_SZDM_SIMULATION` | 있음 | **없음** |
| `CHK_BRIDGE_SIMULATION_CLI_SPEC` | 있음 | **없음** |
| `OLDBATCH` | 있음 | 있음 |
| `SET_CLASS` | 있음 | 있음 |

펑션그룹 `SUGZ`의 펑션모듈 (SAP_BASIS 8.16에서 조회, 릴리스에 따라 다를 수 있음):

| Include | 펑션모듈 | 비고 |
|---|---|---|
| LSUGZU01 | `UPGRUNT_START_BATCHJOB` | |
| LSUGZU02 | `UPGRUNT_CHECK_SHADOW_SYSTEM` | |
| LSUGZU03 | `UPGRUNT_CHECK_CENTRAL_BASIS` | |
| LSUGZU04 | `UPGRUNT_PARAMETER_SET_USERMODE` | |
| LSUGZU05 | `UPG_GET_SYSTEM_INFO` | |
| LSUGZU07 | `UPG_GET_BUFFER` | |
| LSUGZU08 | `UPGRUNT_CHECK_ZDM_RUNNING` | <mark>**삭제됨**</mark> |
| LSUGZU09 | `UPG_IS_BRIDGE_SYSTEM` | |
| LSUGZU10 | `UPG_BRI_GET_TABNAME` | |
| LSUGZU11 | `UPG_BRI_GET_TAB_FOR_COL_VIEW` | |
| LSUGZU12 | `UPG_GET_CURRENT_SCHEMA_HDB` | |
| LSUGZU13 | `UPG_IS_TMP_SYSTEM` | SE10에서 호출, 덤프 발생 |
| LSUGZU14 | `UPG_COMPONENT_INFO` | |
| LSUGZU15 | `UPGRUNT_CHECK_SOI_UPGRADE` | 구문 오류 위치 |

### 조치

1. 정상 시스템과 SE80에서 `SUGZ`를 비교해 누락된 오브젝트 확인
2. 해당 펑션그룹이 포함된 전송 요청을 검색해 변경 시점 확인
3. 품질 시스템에서 복사본 전송(Transport of Copies) 생성. <mark>패키지 전체가 아닌 펑션그룹 `SUGZ`만 포함</mark>해 영향 범위 최소화
4. STMS import는 덤프로 실패하여 `RSBDCOS0`에서 `tp` 명령어로 개발 시스템에 import

   ```
   tp import <전송번호> <SID> client=<클라이언트> pf=/usr/sap/trans/bin/TP_DOMAIN_<SID>.PFL
   ```

5. SE37 → Utilities → Repair Function Group 실행 (SAP Note 1634194)
6. SE80에서 `SUGZ`의 Rebuild Object List 실행

## English

Real incident in a customer's development system, 2026

### Environment

- SAP S/4HANA 2023 (SAP_BASIS 7.58), development system

### Symptom

- Mass `SYNTAX_ERROR` dumps in ST22
- Several transactions affected, including SE10 and STMS
- SU01 also failed, so no new users could be created. Without a new account for SAP Support, getting help from SAP was limited

```
Runtime Errors         SYNTAX_ERROR
ABAP: Program          SAPLSUGZ
Application Component  BC-UPG-TLS-TLA
Transaction            SE10

Short Text
    Syntax error in program "SAPLSUGZ".

    In include "LSUGZU15", in line 15 of program "SAPLSUGZ",
    the following syntax errors have occurred:
    FORM "CHECK_SOI_UPGRADE" does not exist.
```

### Cause

> [!CAUTION]
> Standard function module `UPGRUNT_CHECK_ZDM_RUNNING` in function group `SUGZ` **had been deleted in the development system**, presumably while a development package was being cleaned up

- A function group is compiled as one program (`SAPLSUGZ`), so a syntax error makes every function module in the group unusable
- SE10 was terminated during search help (F4) processing, when calling `UPG_IS_TMP_SYSTEM`

Subroutines of `SUGZ` compared in SE80 (5 of 7 missing):

| Subroutine | Healthy system | DEV |
|---|---|---|
| `CHECK_ANY_UPGRADE_RUNNING` | Yes | **Missing** |
| `CHECK_BRIDGE_SIMULATION` | Yes | **Missing** |
| `CHECK_SOI_UPGRADE` | Yes | **Missing** |
| `CHECK_SZDM_SIMULATION` | Yes | **Missing** |
| `CHK_BRIDGE_SIMULATION_CLI_SPEC` | Yes | **Missing** |
| `OLDBATCH` | Yes | Yes |
| `SET_CLASS` | Yes | Yes |

Function modules in `SUGZ` (listed from SAP_BASIS 8.16, may differ by release):

| Include | Function module | Remark |
|---|---|---|
| LSUGZU01 | `UPGRUNT_START_BATCHJOB` | |
| LSUGZU02 | `UPGRUNT_CHECK_SHADOW_SYSTEM` | |
| LSUGZU03 | `UPGRUNT_CHECK_CENTRAL_BASIS` | |
| LSUGZU04 | `UPGRUNT_PARAMETER_SET_USERMODE` | |
| LSUGZU05 | `UPG_GET_SYSTEM_INFO` | |
| LSUGZU07 | `UPG_GET_BUFFER` | |
| LSUGZU08 | `UPGRUNT_CHECK_ZDM_RUNNING` | <mark>**Deleted**</mark> |
| LSUGZU09 | `UPG_IS_BRIDGE_SYSTEM` | |
| LSUGZU10 | `UPG_BRI_GET_TABNAME` | |
| LSUGZU11 | `UPG_BRI_GET_TAB_FOR_COL_VIEW` | |
| LSUGZU12 | `UPG_GET_CURRENT_SCHEMA_HDB` | |
| LSUGZU13 | `UPG_IS_TMP_SYSTEM` | Called by SE10, dumped |
| LSUGZU14 | `UPG_COMPONENT_INFO` | |
| LSUGZU15 | `UPGRUNT_CHECK_SOI_UPGRADE` | Location of the syntax error |

### Solution

1. Compared `SUGZ` with a healthy system in SE80 to find the missing objects
2. Searched the transport requests containing the function group to find when it was changed
3. Created a transport of copies in QAS <mark>with only function group `SUGZ`, not the whole package</mark>, to limit the impact
4. The STMS import failed with a dump, so imported it into DEV with `tp` from report `RSBDCOS0`

   ```
   tp import <request> <SID> client=<client> pf=/usr/sap/trans/bin/TP_DOMAIN_<SID>.PFL
   ```

5. Ran SE37 → Utilities → Repair Function Group (SAP Note 1634194)
6. Ran Rebuild Object List for `SUGZ` in SE80

## SAP Notes

- 1634194 - How to repair Function Group

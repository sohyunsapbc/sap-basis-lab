# HR Support Package 적용 중 DBSQL_INTERNAL_ERROR 덤프

[한국어](#한국어) | [English](#english)

## 한국어

### 환경

- 작업 기간: 2025.12.29 ~ 2025.12.31
- SAP ERP 6.0 EHP7, SAP_BASIS 7.40, SAP HANA
- SAP Kernel 7.53 PL 1000

| 컴포넌트 | 적용 전 | 적용 후 |
|---|---|---|
| SAP_BASIS 740 | SP 29 | SP 30 |
| SAP_HR 604 | SP 212 | SP 225 |
| EA-HR 607 | SP 150 | SP 176 |

### 증상

- SPAM으로 HR Support Package 적용 중 `DBSQL_INTERNAL_ERROR` 덤프 발생, 진행 불가
- 처음에는 DDIC 오류로 판단

### 원인

- 커널 버그. Support Package나 DDIC 문제 아님
- SPAU 조정 모드를 결정하는 프로그램 `SAPRUPGM`이 커널 오류로 종료 (SAP Note 3381207)
- `FOR ALL ENTRIES` SELECT의 서브쿼리에 JOIN이 있고, ON 조건이 `FOR ALL ENTRIES` 테이블의 컬럼을 참조할 때 발생 (SAP Note 3332161)

### 조치

- 커널 7.53 PL 1000 → PL 1500 패치 (PL 1210부터 수정됨)
- 패치 후 HR Support Package 정상 적용
- 개발(12/29) → 품질(12/30) → 운영(12/31) 순으로 진행

## English

### Environment

- Date: Dec 29–31, 2025
- SAP ERP 6.0 EHP7, SAP_BASIS 7.40, SAP HANA
- SAP Kernel 7.53 PL 1000

| Component | Before | After |
|---|---|---|
| SAP_BASIS 740 | SP 29 | SP 30 |
| SAP_HR 604 | SP 212 | SP 225 |
| EA-HR 607 | SP 150 | SP 176 |

### Symptom

- `DBSQL_INTERNAL_ERROR` dump while importing HR Support Packages with SPAM, import blocked
- First suspected a DDIC error

### Cause

- Kernel bug, not a Support Package or DDIC issue
- `SAPRUPGM`, which determines the SPAU adjustment modes, was terminated by a kernel error (SAP Note 3381207)
- Occurs when a `FOR ALL ENTRIES` SELECT has a subquery with a JOIN whose ON condition refers to a column of the `FOR ALL ENTRIES` table (SAP Note 3332161)

### Solution

- Patched kernel 7.53 from PL 1000 to PL 1500 (fixed as of PL 1210)
- HR Support Packages imported successfully after the patch
- Rolled out in order: DEV (Dec 29) → QAS (Dec 30) → PRD (Dec 31)

## SAP Notes

- 3381207 - Dump DBSQL_INTERNAL_ERROR when doing "Determine adjustment modes" in transaction SPAU
- 3332161 - Open SQL: FAE and FAE condition in ON conditions in subqueries

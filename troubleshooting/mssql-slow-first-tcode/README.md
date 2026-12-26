# SAP 재시작 후 T-code 첫 실행 지연 (SQL Server 접속 포트)

[한국어](#한국어) | [English](#english)

## 한국어

### 환경

- 2023년 모 고객사 실제 사례
- Windows Server, SQL Server 2019
- SAP Kernel 7.53
- SAP 서버와 DB 서버가 분리된 구성

### 증상

- SAP 재시작 후 모든 T-code의 첫 실행이 매우 느림
- 같은 T-code를 다시 실행하면 정상
- `SU01` 사용자 검색도 느림
- `STAD`로 확인한 `SE37` 응답 시간 (조치 전): <mark>첫 실행 49,261 ms, 약 1분 뒤 재실행 1 ms</mark>
- 개발 서버는 증상 없음 (SAP와 DB가 같은 서버, 1433 포트 사용)

### 원인

> [!CAUTION]
> **SAP가 TCP/IP가 아닌 Named Pipes로 DB에 연결됨.** T-code나 프로그램 문제 아님

![변경 전후 DB 접속 경로](images/mssql-tcp-before-after.png)

- SQL Server가 기본 포트 1433이 아닌 5만 번대 포트를 사용
- SAP는 1433 포트로 접속을 시도해 TCP/IP 연결 실패, 이후 Named Pipes로 연결
- 서버가 분리된 구성에서 Named Pipes를 쓰면 DB 응답이 크게 느려짐 (보통 10ms 미만 → 100ms 초과 가능, SAP Note 208632)
- 재시작 직후에는 SAP 버퍼가 비어 있어 DB 조회가 많음 → 첫 실행에서 지연이 두드러짐

> [!NOTE]
> **Named Pipes란?** Windows에서 프로그램끼리 데이터를 주고받는 통로. 같은 서버에서는 문제없지만 네트워크를 거치면 왕복이 많아 느려짐
>
> 1433 포트가 아닌 Windows 파일 공유 포트(445)를 사용 → <mark>포트 설정이 틀려도 연결은 되고 느리기만 해서 원인 파악이 어려움</mark>

### 효과가 없었던 조치

| 조치 | 결과 |
| --- | --- |
| SAP 커널 패치 | 증상 동일 |
| ODBC Driver 18로 업그레이드 | 증상 동일 |
| SQL Server에서 Named Pipes 끄기 | SAP가 DB에 접속하지 못함 |

> [!TIP]
> Named Pipes를 끄면 접속이 안 된다는 것은 TCP/IP로는 연결되지 않고 있었다는 의미

### 조치

```diff
- dbs/mss/server = <DB 호스트>          (포트 없음, 1433으로 접속 시도)
+ dbs/mss/server = <DB 호스트>,<포트>   (실제 포트로 접속)
```

1. SQL Server Configuration Manager에서 TCP/IP 상태와 실제 포트 확인
2. `RZ10`에서 <mark>DEFAULT 프로파일의 `dbs/mss/server`에 호스트와 포트를 함께 입력</mark>
3. SAP 중지 (AP → ASCS)
4. SAP 인스턴스의 Windows 서비스 재시작
5. SAP 시작 후 로그 확인

- 변경 후 첫 실행 지연 해결

> [!WARNING]
> SAP 커널은 환경 변수 `MSSQL_SERVER`를 무시하고 프로파일 값을 사용 (SAP Note 98678). 환경 변수는 `R3trans`, `tp` 같은 독립 실행 프로그램에 적용되므로 두 값을 같게 유지

### 확인 방법

> [!TIP]
> `DBACOCKPIT` → Performance → Database Processes의 **Transport** 값이 `TCP/IP`이면 정상

```sql
select hostname, net_library, count(*)
from master..sysprocesses
group by hostname, net_library
```

- SAP 서버의 `net_library`가 `Named Pipes`이면 같은 문제
- 환경 변수와 프로파일 값이 다르면 work process 로그(`dev_w*`)에 경고가 남음 (SAP Note 2369093)
- 프로파일에 포트를 직접 적은 경우 SQL Server도 고정 포트로 설정 (동적 포트는 재시작 후 바뀔 수 있음)

### SAP Note 핵심 내용

**[3265673](https://me.sap.com/notes/3265673)** - Connection to SQL Server database fails with "Server is not found or not accessible" (로그의 오류로 찾은 첫 단서)

- 원인은 잘못 지정된 DB 서버 이름 또는 포트
- 실제 포트는 SQL Server의 ERRORLOG에서 확인
- <mark>기본 포트가 아니면 `<서버명>,<포트>` 형식으로 지정</mark>

**[208632](https://me.sap.com/notes/208632)** - TCP/IP network protocol for MSSQL

- SAP와 DB 서버가 분리된 경우 <mark>TCP/IP가 가장 효율적이며, Named Pipes는 심한 성능 저하의 원인</mark>
- 같은 서버인 경우 Shared Memory(LPC) 권장
- `dbs/mss/server = tcp:<서버명>`으로 TCP/IP 사용을 강제할 수 있음

**[98678](https://me.sap.com/notes/98678)** - SQL Server Connection Issues

- SAP 커널은 프로파일의 `dbs/mss/server` 사용, 환경 변수는 무시
- `R3trans`, `tp` 같은 독립 실행 프로그램은 환경 변수 `MSSQL_SERVER` 사용
- 현재 연결 방식 확인용 SQL 제공

**[2369093](https://me.sap.com/notes/2369093)** - Developer Trace warning due to Environment variable x Profile parameter wrong settings

- 환경 변수와 프로파일 값이 다르면 로그에 경고가 남고 프로파일 값이 적용됨
- 두 값을 같게 맞추는 것이 해결 방법

**[3260340](https://me.sap.com/notes/3260340)** - How to define MSSQL_SERVER to connect to a remote named instance SQL Server

- Default instance의 기본 포트는 1433, named instance는 다른 포트 사용
- 고정 포트: `<호스트>,<포트>` 형식으로 지정
- 동적 포트: `<호스트>\<인스턴스명>` 형식으로 지정, SQL Server Browser 서비스와 UDP 1434 필요

## English

### Environment

- Real customer case in 2023
- Windows Server, SQL Server 2019
- SAP Kernel 7.53
- SAP and the database on separate servers

### Symptom

- After an SAP restart, the first run of every transaction was very slow
- Running the same transaction again was fast
- User search in `SU01` was also slow
- `SE37` response time in `STAD` (before the fix): <mark>49,261 ms on the first run, 1 ms when run again about a minute later</mark>
- The development server had no such problem (SAP and the database on one server, port 1433)

### Cause

> [!CAUTION]
> **SAP was connected to the database through Named Pipes instead of TCP/IP.** Not a transaction or program issue

- SQL Server was listening on a port in the 50000 range, not on the default port 1433
- SAP tried port 1433, the TCP/IP connection failed, and it connected through Named Pipes
- Named Pipes over a network causes a severe slowdown (round trips can exceed 100 ms instead of the normal under 10 ms, SAP Note 208632)
- SAP buffers are empty right after a restart, so the first run reads more from the database and the delay is most visible there

> [!NOTE]
> **What is Named Pipes?** A Windows channel for programs to exchange data. It works well on the same server, but the extra round trips make it slow across a network
>
> It uses the Windows file sharing port (445), not port 1433 → <mark>even with the wrong port, SAP still connects and is only slow, which makes the cause hard to find</mark>

### What did not help

| Action | Result |
| --- | --- |
| SAP kernel patch | Same symptom |
| Upgrade to ODBC Driver 18 | Same symptom |
| Turning off Named Pipes in SQL Server | SAP could not connect to the database |

> [!TIP]
> No connection without Named Pipes means that the TCP/IP connection was not working

### Solution

```diff
- dbs/mss/server = <DB host>          (no port, so SAP tried 1433)
+ dbs/mss/server = <DB host>,<port>   (connects to the actual port)
```

1. Check the TCP/IP status and the actual port in SQL Server Configuration Manager
2. In `RZ10`, <mark>set `dbs/mss/server` in the DEFAULT profile to the host and port</mark>
3. Stop SAP (application servers → ASCS)
4. Restart the Windows services of the SAP instances
5. Start SAP and check the logs

- The first-run delay was resolved after the change

> [!WARNING]
> The SAP kernel ignores the environment variable `MSSQL_SERVER` and uses the profile value (SAP Note 98678). Standalone programs such as `R3trans` and `tp` use the environment variable, so keep both values the same

### How to check

> [!TIP]
> In `DBACOCKPIT` → Performance → Database Processes, **Transport** should show `TCP/IP`

```sql
select hostname, net_library, count(*)
from master..sysprocesses
group by hostname, net_library
```

- `Named Pipes` in `net_library` for an SAP server means the same problem
- If the environment variable and the profile value differ, the work process trace (`dev_w*`) shows a warning (SAP Note 2369093)
- If the port is written in the profile, configure SQL Server with a static port (a dynamic port can change after a restart)

### Key points from SAP Notes

**[3265673](https://me.sap.com/notes/3265673)** - Connection to SQL Server database fails with "Server is not found or not accessible" (the first clue, found from the error in the log)

- The cause is a wrong database server name or port
- Check the actual port in the SQL Server ERRORLOG
- <mark>If the port is not the default, use the format `<server name>,<port>`</mark>

**[208632](https://me.sap.com/notes/208632)** - TCP/IP network protocol for MSSQL

- When SAP and the database run on separate servers, <mark>TCP/IP is the most efficient protocol and Named Pipes causes a severe slowdown</mark>
- On the same server, Shared Memory (LPC) is recommended
- `dbs/mss/server = tcp:<server name>` forces TCP/IP

**[98678](https://me.sap.com/notes/98678)** - SQL Server Connection Issues

- The SAP kernel uses `dbs/mss/server` from the profile and ignores environment variables
- Standalone programs such as `R3trans` and `tp` use the environment variable `MSSQL_SERVER`
- Includes the SQL query for checking the current protocol

**[2369093](https://me.sap.com/notes/2369093)** - Developer Trace warning due to Environment variable x Profile parameter wrong settings

- If the two values differ, a warning is written to the trace and the profile value is used
- The fix is to set both to the same value

**[3260340](https://me.sap.com/notes/3260340)** - How to define MSSQL_SERVER to connect to a remote named instance SQL Server

- A default instance uses port 1433 by default; a named instance uses another port
- Static port: use `<host>,<port>`
- Dynamic port: use `<host>\<instance name>`; SQL Server Browser and UDP port 1434 are required

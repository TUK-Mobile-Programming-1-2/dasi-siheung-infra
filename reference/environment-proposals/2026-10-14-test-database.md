# 임시 로컬 PostgreSQL 테스트 서버

**이전 설계 참고자료** — 새 개발팀의 확정 계약이나 새 코드의 실행 결과가 아닙니다.
최신 범위는 [개발 인계 기준](https://github.com/TUK-Mobile-Programming-1-2/dasi-siheung-docs/blob/main/docs/product-scope.md)을 우선합니다. 관리자 웹은 제외하며 이전 시제품 코드는 이관하지 않습니다.

준비일: 2026-10-14  
목적: 백엔드 담당의 실제 PostgreSQL 조회·FK 통합 테스트를 위한 격리된 일회용 개발 DB.  
상태: 실행 중이며 백엔드 담당 사용을 위해 유지한다.

## 접속 정보

- JDBC URL: `jdbc:postgresql://127.0.0.1:54272/dasi_siheung_test`
- 사용자: `dasi_test` (임시 테스트 전용)
- 인증: `trust`, 이 서버의 `127.0.0.1` loopback 연결에만 적용. 암호는 설정하거나 기록하지 않았다.
- PostgreSQL: 18.6 (Homebrew), Apple Silicon 빌드
- 바인딩 확인: `inet_server_addr()`가 `127.0.0.1`, 포트가 `54272`로 반환됨. 서버 시작 옵션도 `-h 127.0.0.1`로 제한했다.
- 프로세스 소유자: `woojin` (작업 당시 셸 사용자)
- 데이터 디렉터리: `/tmp/dasi-siheung-pg-test.Av4URo/data`
- Unix socket 디렉터리: `/tmp/dasi-siheung-pg-test.Av4URo/socket`
- 서버 로그: `/tmp/dasi-siheung-pg-test.Av4URo/server.log`
- 격리 데이터 루트 권한: 소유자 전용 (`0700`). 기존 PostgreSQL 인스턴스·데이터베이스·계정에는 접속하거나 변경하지 않았다.

`trust`는 임시 개발 인스턴스에 한정한 선택이다. 외부 인터페이스에는 바인딩하지 않았고, 포트는 사용 가능 여부를 확인한 로컬 임시 포트에서 선택했다. 이 접속 정보를 운영이나 공유 네트워크에서 사용하지 않는다.

## 생성 및 시작 기록

설치되어 있던 `/opt/homebrew/Cellar/postgresql@18/18.6/bin`의 `initdb`, `pg_ctl`, `createdb`만 사용했다. 전역 설치나 서비스 등록은 하지 않았다. 실제 생성·시작 절차는 다음과 같으며, 이미 실행된 인스턴스에 대해 재실행할 필요는 없다.

```sh
PG_BIN=/opt/homebrew/Cellar/postgresql@18/18.6/bin
PG_ROOT=/tmp/dasi-siheung-pg-test.Av4URo
PORT=54272

mkdir -m 700 "$PG_ROOT/data" "$PG_ROOT/socket"
"$PG_BIN/initdb" -D "$PG_ROOT/data" --username=dasi_test --auth-local=trust --auth-host=trust --no-instructions
"$PG_BIN/pg_ctl" -D "$PG_ROOT/data" -l "$PG_ROOT/server.log" -o "-h 127.0.0.1 -p $PORT -k $PG_ROOT/socket" -w start
"$PG_BIN/createdb" -h 127.0.0.1 -p "$PORT" -U dasi_test dasi_siheung_test
```

Port `54272`는 시작 전에 loopback의 임의 포트를 커널에서 할당받아 확인한 뒤 사용했다. 생성 직후 서버 응답에서 대상 사용자, DB명, 주소, 포트를 조회했다.

## 확인 결과

- `SELECT current_user, current_database(), inet_server_addr(), inet_server_port()`에서 `dasi_test`, `dasi_siheung_test`, `127.0.0.1`, `54272`가 확인됐다.
- `SELECT version()`에서 PostgreSQL 18.6이 확인됐다.
- 같은 접속 세션에서 임시 테이블을 만들고 행을 넣은 후 `ROLLBACK`했다. 이후 `to_regclass('pg_temp.rollback_probe')`가 `NULL`로 반환되어 롤백을 확인했다.
- 위 확인 쿼리는 비밀번호나 사용자 데이터를 출력하지 않았다.

예시 접속 명령:

```sh
/opt/homebrew/Cellar/postgresql@18/18.6/bin/psql -X -h 127.0.0.1 -p 54272 -U dasi_test -d dasi_siheung_test
```

## 소유 및 종료

현재 로컬 사용자 `woojin`이 PostgreSQL 서버 프로세스를 소유한다. 백엔드 담당가 통합 테스트에 사용하는 동안 실행 상태로 유지한다. 필요 여부가 끝난 뒤 **이 프로세스만** 정상 종료하려면 다음 명령을 실행한다.

```sh
/opt/homebrew/Cellar/postgresql@18/18.6/bin/pg_ctl -D /tmp/dasi-siheung-pg-test.Av4URo/data -m fast -w stop
```

이 명령은 이 임시 data 디렉터리의 서버만 정지한다. `brew services`, 시스템 전체 서비스 또는 다른 PostgreSQL 프로세스를 조작하지 않는다. 종료 후에도 테스트 증거와 데이터가 필요한 동안 `/tmp/dasi-siheung-pg-test.Av4URo`를 보존하고, 백엔드 담당 사용 완료를 확인한 뒤에만 이 전용 임시 디렉터리를 삭제한다.

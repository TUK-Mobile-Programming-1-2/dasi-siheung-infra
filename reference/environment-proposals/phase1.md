# 다시 시흥 인프라 1단계

**이전 설계 참고자료** — 새 개발팀의 확정 계약이나 새 코드의 실행 결과가 아닙니다.
최신 범위는 [개발 인계 기준](https://github.com/TUK-Mobile-Programming-1-2/dasi-siheung-docs/blob/main/docs/product-scope.md)을 우선합니다. 관리자 웹은 제외하며 이전 시제품 코드는 이관하지 않습니다.

기준일: 2026-10-02. 범위는 인프라 도구와 검증 자동화다. Kotlin/Compose, Spring Boot/PostgreSQL, React 앱 구현·빌드·배포는 시작하지 않았다.

## 제품 범위와 결정 대기

Notion의 21개 기능을 모두 MVP 범위로 잡는다. 관리자 후보 관리·검수, 신고, 취소 처리를 포함한다.

1. 역할 기반 회원가입·로그인
2. 역할별 접근 제어(RBAC)
3. 개인정보 최소 수집·파기·비식별화
4. 공간 상세 등록
5. 공간 정보 수정과 공개 중단
6. 관리자 권한 증빙·시설 정보 검수, 수정 요청·공개 승인
7. 전체 지도 마커와 지도 탐색
8. 다중 조건 필터·목록 검색
9. 명시적 태그/카테고리 기반 테마 탐색
10. 공간 상세와 관심 저장
11. 이용 신청서 작성·제출
12. 희망 가격 제안과 협의
13. 제공자 승인·거절
14. 트랜잭션 기반 일정 중복 차단
15. 확정 일정과 상태 확인
16. 제공자-이용자 1:1 소통
17. 지역 커뮤니티 게시판
18. 집기·물품 거래
19. 이용 전후 사진 아카이빙
20. 후기·평점
21. 관리자 통합 운영과 신고 센터

별도 지시된 관리자 후보 관리와 취소 처리를 MVP 운영 범위에 포함한다. 결제·전자계약·AI 가격 산정·AI 매칭은 추가하지 않는다.

전체 지도를 탐색 대상으로 한다. 초기 운영 지역 후보는 정왕·거북섬·배곧이며 아직 확정되지 않았다. 과거 논의의 오이도·배곧 조합도 최신 확정안으로 취급하지 않는다. 카카오맵과 Google Maps 중 제공자 선택은 결정 대기다. 지도 제공자·이용 조건·키 발급 절차는 후속 통합의 차단 의존성으로 남긴다. 14일 최신성 기준과 취소 상세 규칙도 사용자 답변 대기이며 확정된 정책처럼 구현하거나 문서화하지 않는다. 테마 탐색은 운영자가 지정한 태그/카테고리로만 분류·필터한다. AI 가격 산정·매칭, 결제, 전자계약은 범위에 추가하지 않는다.

일정 제한은 두지 않는다. 기존 팀 학생 역할·업무를 다시 배정하지 않는다.

## 로컬 도구 조사

다음은 지정 worktree가 있는 개발 호스트에서 확인한 상태다. 버전은 이 환경의 관찰값이며 모든 팀원의 설치 상태를 뜻하지 않는다.

| 도구          | 확인 결과                                                                                                    | 다음 조치                                                                                            |
| ------------- | ------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------- |
| JDK           | OpenJDK 21.0.12 설치                                                                                         | 사용 가능. Spring Boot 기준 버전은 앱 저장소가 생길 때 정하고 Gradle에 toolchain으로 고정            |
| Android SDK   | `이전-로컬-작업경로`; platform-tools의 adb 37.0.1, Android platforms 35·37.0, build-tools 35.0.0·36.0.0 확인 | 설치됨. 선택한 compile SDK에 맞는 추가 구성은 Android 담당이 로컬 SDK Manager로 설치                 |
| Gradle        | 전역 `gradle` 없음, 이 저장소에 `gradlew` 없음                                                               | 앱 저장소 초기화 때 Gradle Wrapper를 커밋해 고정 사용. 전역 설치는 대안이며 불필요                   |
| Kotlin CLI    | `kotlinc` 없음                                                                                               | Compose 빌드는 Gradle Wrapper와 Android Studio Kotlin 플러그인으로 수행; 독립 CLI가 필요할 때만 검토 |
| Node.js / npm | Node 26.8.2, npm 11.19.1                                                                                     | 사용 가능. 도구 패키지 호환 조건을 만족                                                              |
| PostgreSQL    | psql 18.6 설치, `pg_isready`에서 localhost:5432 응답 없음                                                    | 로컬 서버가 필요할 때 PostgreSQL 18 설치/실행 또는 Docker Compose 사용                               |
| Docker        | CLI 29.7.2 설치, daemon socket 연결 실패                                                                     | Docker Desktop/Engine을 시작해야 컨테이너 대안 사용 가능. 현재 실행 불가                             |
| Android CLI   | Android CLI 22.0, adb 37.0.1; `sdkmanager`는 deprecated 안내                                                 | `android sdk` 명령 사용. 프로젝트별 emulator 필요성은 Android 담당이 결정                            |

현재 앱 소스와 계약 파일은 없다. 따라서 Android, 서버, 관리자 웹의 빌드·테스트 성공으로 보고할 결과는 없다. PostgreSQL 서버와 Docker daemon도 지금 실행 상태가 아니다.

## 도구 버전과 잠금

프로젝트는 승인받은 최소 개발 의존성만 사용한다: `prettier@3.9.9`, `markdownlint-cli2@0.23.3`, `@redocly/cli@2.57.0`. 2026-10-02 npm registry의 `latest` 태그와 각 패키지의 `engines` 메타데이터를 확인하고 정확 버전 및 integrity를 `package-lock.json`에 기록했다. markdownlint-cli2와 Redocly CLI는 Node 22 이상을 요구하고, Redocly는 Node 22.12 이상 및 npm 10 이상을 요구한다. CI는 Node 22.12.0과 `npm ci`를 쓴다. 최신버전은 변할 수 있으므로 업데이트는 별도 의존성 변경으로 기획·조정 담당 검토를 거친다.

## 스크립트

저장소 루트에서 실행한다.

```sh
npm ci
npm run format
npm run format:check
npm run lint:markdown
npm run lint:contracts
# 기획·조정 담당의 계약 동결 manifest 작성 뒤에는 필수 모드 사용
npm run lint:contracts:required
npm run lint:secrets
npm run lint:ownership
npm run test:infra
```

`lint:contracts` package script는 `--phase1-allow-missing`을 명시해 실행한다. `lint:contracts:required`는 반대로 필수 모드로 실행한다. 계약 정본인 `docs/api-spec/`, `docs/design-tokens/`, `docs/screens/`만 조사하므로 worktree root를 넘겨도 `.git`, `node_modules` 및 앱 전체를 순회하지 않는다. 각 폴더의 Markdown, JSON, YAML을 Prettier로 형식 확인하고 Markdown은 markdownlint-cli2, JSON은 JSON.parse, 루트 `openapi` 키가 있는 YAML/JSON만 Redocly CLI로 검사한다. 디자인 토큰 YAML은 OpenAPI로 오인하지 않는다. missing/empty/partial이면 현재 파일을 검사한 뒤 `PHASE 1 ALLOW-MISSING`과 남은 경로를 출력하며 완전한 계약 통과로 표시하지 않는다. 명시한 target-root 자체가 없으면 실패한다. 테스트는 임시 worktree를 만들어 missing/empty/partial을 확인하므로 실제 저장소 계약 추가 여부와 독립적이다. 기획·조정 담당이 동결 manifest를 만든 뒤 `lint:contracts:required`로 전환한다. required 모드는 세 정본 폴더 모두에 계약 파일이 있어야 통과한다; manifest와 파일 목록을 대조하는 검사는 기획·조정 담당 manifest 수령 후 추가해야 한다. Markdown 전체 lint와 저장소 형식 확인은 별도 스크립트다. `test:infra`는 Node 내장 테스트 러너로 missing/empty/partial/full 계약 루트, 잘못된 JSON/OpenAPI, 무시 디렉터리, 비밀 파일 및 비밀 패턴, 전체 이전 내부 AI 팀 소유 경계, direct-push 차단을 검증한다.

## 다른 worktree에서 도구 재사용

먼저 인프라 담당 도구를 설치한다.

```sh
npm --prefix '이전-로컬-작업경로 Siheung/feat-infra' ci
```

현재 확인된 역할별 절대 경로는 다음과 같다.

| 담당           | 브랜치         | 검사 대상 worktree                        |
| -------------- | -------------- | ----------------------------------------- |
| 기획·조정 담당 | `feat/docs`    | `이전-로컬-작업경로 Siheung`              |
| 백엔드 담당    | `feat/backend` | `이전-로컬-작업경로 Siheung/feat-backend` |
| Android 담당   | `feat/app`     | `이전-로컬-작업경로 Siheung/feat-app`     |
| 디자인 담당    | `feat/design`  | `이전-로컬-작업경로 Siheung/feat-design`  |
| QA 담당        | `feat/qa`      | `이전-로컬-작업경로 Siheung/feat-qa`      |
| 검토 담당      | `feat/review`  | `이전-로컬-작업경로 Siheung/feat-review`  |
| 인프라 담당    | `feat/infra`   | `이전-로컬-작업경로 Siheung/feat-infra`   |
| 이전 웹 담당   | `feat/app-b`   | `이전-로컬-작업경로 Siheung/feat-app-b`   |

각 역할은 아래 `TARGET_ROOT` 값만 자신의 표 경로로 바꾸고, 명령 인수에도 그 절대 경로를 전달한다. 파일 인수는 contract 루트 안의 실제 파일 절대경로로 바꾼다.

```sh
TOOL_ROOT='이전-로컬-작업경로 Siheung/feat-infra'
TARGET_ROOT='이전-로컬-작업경로 Siheung/feat-backend'
npm --prefix "$TOOL_ROOT" exec -- prettier --config "$TOOL_ROOT/.prettierrc.json" --no-editorconfig --check -- "$TARGET_ROOT/docs/api-spec/contract.md"
npm --prefix "$TOOL_ROOT" exec -- markdownlint-cli2 --config "$TOOL_ROOT/.markdownlint-cli2.jsonc" --no-globs -- "$TARGET_ROOT/docs/api-spec/contract.md"
npm --prefix "$TOOL_ROOT" exec -- redocly lint -- "$TARGET_ROOT/docs/api-spec/openapi.yaml"
npm --prefix "$TOOL_ROOT" run lint:contracts -- --target-root "$TARGET_ROOT"
npm --prefix "$TOOL_ROOT" run lint:contracts:required -- --target-root "$TARGET_ROOT"
```

마지막 required 명령은 기획·조정 담당의 동결 manifest와 세 계약 폴더의 필수 파일이 준비된 뒤에만 완전한 계약 검증 용도로 쓴다. 앱 전체의 포맷·Markdown 검증은 각 worktree의 절대 파일/폴더 경로를 지정해 위 CLI를 호출한다. 소유권 검사는 해당 worktree를 현재 디렉터리로 지정하고 인프라 스크립트를 절대경로로 호출한다.

```sh
cd '이전-로컬-작업경로 Siheung/feat-backend'
bash '이전-로컬-작업경로 Siheung/feat-infra/scripts/check-ownership.sh'
bash '이전-로컬-작업경로 Siheung/feat-infra/scripts/check-ownership.sh' --pr feat/backend origin/develop
```

`origin/develop` 대상 PR 검사는 원격 `develop`을 기준으로 실행한다. 기본 브랜치는 `develop`으로 설정되어 있다. 기획·조정 담당 원본 checkout은 위 역할 경로 표에 있지만 인프라 담당은 지정된 인프라 worktree 밖을 수정하지 않는다.

## CI와 브랜치 보호

`.github/workflows/infra-validate.yml`은 `develop` 또는 `main` 대상 PR 및 두 브랜치 push에서 잠금 도구 설치, 포맷, Markdown, 계약, 비밀 파일과 조직 공통 이전 내부 AI 팀 소유 경계를 검사한다. secret 검사 및 ownership 검사는 인프라 담당이 유지하는 공통 자동화지만 인프라 담당 코드만 검사하는 제한은 아니다. 현재 계약 단계는 CI에서도 `phase1-allow-missing`이며, 누락·부분 계약은 전체 계약 통과를 뜻하지 않는다. 앱 build/test는 이 workflow에서 실행하지 않는다. 앱 코드가 추가될 때 각 담당 PR에서 실제 빌드·테스트 명령을 CI에 추가한다.

`scripts/hooks/pre-commit`은 비밀 파일과 `feat/infra`의 인프라 담당 소유 경로를 검사하고, `scripts/hooks/pre-push`는 `main`·`develop` 직접 push를 막는다. 설치는 `bash scripts/install-hooks.sh`다. Git client hook은 `--no-verify` 등으로 로컬에서 우회할 수 있으므로 팀 전체의 무단 우회를 막는 보안 경계가 아니다. 원격 `develop`이 있고 기본 브랜치는 `develop`으로 설정되어 있다. 기획·조정 담당의 GitHub branch protection API 시도는 HTTP 403과 Pro 업그레이드 요구로 거부되어 보호 규칙은 적용되지 않았다. 보호가 성공했다고 표시하지 않는다. 필요한 권한/플랜을 확보한 뒤 저장소 관리자가 `main`·`develop`에 PR 필수, `repository-validation` required check, 직접/force push 차단, 관리자 포함 bypass 금지를 설정해야 한다.

## 환경변수와 비밀

`lint:secrets`는 파일명 차단과 일반적인 키·토큰 패턴 검사를 한다. 이 검사는 제한된 패턴의 휴리스틱이며 모든 비밀을 찾는 완전한 검사는 아니다. 오류에는 감지 값 대신 파일·행·패턴 이름만 출력한다. allowlist는 `scripts/tests/fixtures/fake-secret-markers.txt` 경로에서 지정한 패턴 ID별 구체적인 테스트 문자열만 허용한다. 같은 파일의 다른 값이나 다른 경로의 값은 허용되지 않는다.

`.env.example`은 빈 값/로컬 기본값만 포함한다. 로컬 개발자는 `.env.example`을 `.env`로 복사한 뒤 개인 로컬 값만 넣는다. `.env`, `.env.*`(예외 `.env.example`), 인증서·키 파일은 `.gitignore` 및 커밋 훅에서 거부한다. 지도 공급자와 키는 결정·발급 전까지 비워둔다. 실키·토큰·개인정보를 로그, 문서, 저장소에 넣지 않는다.

## 공식 근거

- npm package metadata and current tags: [Prettier](https://www.npmjs.com/package/prettier), [markdownlint-cli2](https://www.npmjs.com/package/markdownlint-cli2), [Redocly CLI](https://www.npmjs.com/package/@redocly/cli).
- GitHub branch protections and bypass behavior: [protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches), [secure use of Actions](https://docs.github.com/en/actions/reference/security/secure-use).

## 남은 의존성

- 기획·조정 담당 저장소 관리자: 원격 `develop` 및 기본 브랜치 설정은 완료. Branch protection은 HTTP 403/Pro 업그레이드 요구로 미완료.
- 기획·조정 담당 또는 저장소 관리자: 업그레이드 후 branch protection을 실제 API/설정 화면에서 적용하고 검증. 현재 보호 성공 아님.
- 기획·조정 담당: 계약 동결 manifest와 expected-file manifest 검증 규칙 작성; 그 뒤 CI를 `lint:contracts:required`로 전환.
- 기획·조정 담당 → 검토 담당: GitHub Actions SHA 고정 검토 요청 (이전 자료의 참조, 이관 제외)은 별도 전달·검토가 남아 있다. 검토 후에만 반영.
- 제품/개발팀: 지도 제공자와 지도 키·사용 조건 결정.
- 제품/개발팀: 14일 최신성 임계값 및 취소 요청/동의/관리자 확정의 상세 규칙 결정.
- 각 앱 담당: 앱 소스 생성 뒤 Gradle Wrapper, Spring Boot/PostgreSQL 실행 방식, React build/test 스크립트, 실환경 검증을 소유 PR로 추가.

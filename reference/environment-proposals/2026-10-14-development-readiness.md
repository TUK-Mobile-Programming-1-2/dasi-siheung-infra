# 2단계 개발 환경 준비 점검

**이전 설계 참고자료** — 새 개발팀의 확정 계약이나 새 코드의 실행 결과가 아닙니다.
최신 범위는 [개발 인계 기준](https://github.com/TUK-Mobile-Programming-1-2/dasi-siheung-docs/blob/main/docs/product-scope.md)을 우선합니다. 관리자 웹은 제외하며 이전 시제품 코드는 이관하지 않습니다.

기준일: 2026-10-14  
담당: 인프라 담당 인프라  
범위: 로컬 도구·네트워크 점검, 초기 백엔드 빌드 권고, 2단계 소유권 가드 조정. 의존성 설치, 앱 소스 생성, 데이터베이스 기동은 수행하지 않았다.

## 로컬 도구 현황

| 도구        | 발견                                            | 상태 및 영향                                                                                                                                                                                          |
| ----------- | ----------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| JDK         | OpenJDK 21.0.12.1, `JAVA_HOME`은 jenv의 Java 21 | 사용 가능. Spring Boot 4.1.1 최소 Java 17 요구를 충족한다.                                                                                                                                            |
| Gradle      | `gradle` 명령 없음, 저장소에 Wrapper 없음       | 현재 저장소만으로는 백엔드 빌드를 실행할 수 없다. 백엔드 담당가 승인된 backend 구현과 함께 Wrapper를 추가해야 한다.                                                                                   |
| Android SDK | `ANDROID_HOME=이전-로컬-작업경로`, adb 37.0.1   | SDK 설치됨. 플랫폼 android-35 및 android-37.0, Build Tools 35.0.0 및 36.0.0을 찾았다. 에뮬레이터 도구와 시스템 이미지 디렉터리도 있다. 연결된 기기나 에뮬레이터 실행은 이번 작업에서 확인하지 않았다. |
| Node/npm    | Node v26.8.2, npm 11.19.1                       | 현재 infra package의 Node >=22.12 및 npm >=10.9.2 조건 충족.                                                                                                                                          |
| PostgreSQL  | psql 18.6                                       | 클라이언트 설치됨. 서버 연결은 확인하지 않았다.                                                                                                                                                       |
| Docker      | Docker CLI 29.7.2 및 Compose 플러그인 설치      | Docker Desktop daemon에 연결 불가: `이전-로컬-작업경로` 없음. 컨테이너 DB를 사용하려면 daemon을 먼저 실행해야 한다.                                                                                   |

## 네트워크 및 빌드 제약

Gradle 배포 리디렉션과 Maven Central 및 Gradle Plugin Portal의 Spring Boot 4.1.1 플러그인 POM에 실제 HTTPS 요청을 보냈다. Maven Central과 Plugin Portal은 HTTP 200을 반환했고, `gradle-9.8.0-bin.zip` 배포 URL도 HTTP 200으로 접근됐다. `gradle-9.8-bin.zip`은 HTTP 404였으므로 버전 문자열에 `.0`을 포함해야 한다. 따라서 이번 확인에서는 외부 아티팩트 저장소 접근 장애를 재현하지 못했다. 저장소 의존성 다운로드 및 전체 빌드는 Wrapper가 없어 실행되지 않았으며, Docker daemon 부재는 컨테이너 기반 통합 DB 실행을 막는다.

검증 시점의 셸은 macOS arm64이며, 설치 도구 버전은 위 표에 기록했다. 로컬 버전만으로 팀 전체의 재현성을 보장할 수 없으므로 Wrapper를 저장소에 고정하고 CI에서도 Wrapper 기반으로 실행해야 한다. Android SDK의 현재 플랫폼은 설치됐지만 각 프로젝트의 compileSdk/minSdk 계약은 정본 또는 담당 PR에서 정해야 한다.

## 초기 백엔드 버전·의존성 제안

Spring Boot **4.1.1**은 공식 문서에서 최신 안정판으로 표시된다. 공식 시스템 요구사항은 Java 17 이상 및 Gradle 8.x(8.14 이상) 또는 9.x이며, Spring Boot Gradle Plugin 문서도 같은 Gradle 범위를 제시한다. JDK 21과 호환되며, Java 21에서 Gradle을 실행하려면 Gradle 8.5 이상이 필요하다. 재현 가능한 초기 선택으로 **Gradle Wrapper 9.8.0 + Java toolchain 21 + Spring Boot plugin 4.1.1**을 권한다. 버전 변경이나 종속성 추가는 기획·조정 담당 승인 전 적용하지 않는다.

제안할 최소 빌드 의존성은 다음과 같다. 버전은 Spring Boot BOM에 맡기고 각 라이브러리에 개별 버전을 지정하지 않는다.

| 용도                 | 제안 좌표                                                    | 구성                                                     |
| -------------------- | ------------------------------------------------------------ | -------------------------------------------------------- |
| REST/MVC 웹          | `org.springframework.boot:spring-boot-starter-webmvc`        | implementation                                           |
| 입력 검증            | `org.springframework.boot:spring-boot-starter-validation`    | implementation                                           |
| 인증·인가 기반       | `org.springframework.boot:spring-boot-starter-security`      | implementation                                           |
| JPA/Hibernate        | `org.springframework.boot:spring-boot-starter-data-jpa`      | implementation                                           |
| PostgreSQL JDBC      | `org.postgresql:postgresql`                                  | runtimeOnly                                              |
| 일반 테스트          | `org.springframework.boot:spring-boot-starter-test`          | testImplementation                                       |
| Security 테스트 보조 | `org.springframework.boot:spring-boot-starter-security-test` | 보안 테스트를 작성할 때 testImplementation으로 포함 권고 |

Boot 4의 공식 문서는 기존 `spring-boot-starter-web`보다 `spring-boot-starter-webmvc`를 권장하며, MVC/JPA의 전용 테스트 스타터도 제공한다. 요청된 최소 세트는 위 표의 첫 여섯 항목이고, Security 테스트 보조는 테스트 코드를 추가할 때 함께 검토한다. 인증 방식, 마이그레이션 도구, Testcontainers 등은 요구사항 또는 기획·조정 담당의 의존성 승인이 있을 때 별도 제안한다.

### 백엔드 담당에 전달할 첫 빌드 명령

백엔드 담당가 승인된 backend 프로젝트에 Gradle Wrapper와 최소 소스·테스트를 만든 뒤 아래 명령으로 시작한다.

```sh
cd backend && ./gradlew clean test
```

이 명령은 테스트 컴파일과 실행까지 포함해 새 프로젝트의 기본 빌드 가능성을 확인한다. 현재는 `backend/` 및 Wrapper가 없어 실행하지 않았다. API 계약이 동결되면 담당자가 API 통합 테스트와 DB를 사용하는 테스트 실행 조건을 추가해야 한다.

## 소유권 자동검사 변경

사용자의 개발 착수 권한은 root AGENTS의 최신 문서에 명시되어 있고, 역할 경계는 백엔드 담당=`backend/`, Android 담당=`android/`, 이전 웹 담당=`admin-web/`이다. 이에 따라 인프라 담당 소유의 `scripts/check-ownership.sh`에서 각 base leader 브랜치(`feat/backend`, `feat/app`, `feat/app-b`)만 각 앱 코드 루트를 수정할 수 있도록 추가했다. 기존 이전 내부 AI 팀 계약 문서 경계와 aggregate branch의 owner 판정은 그대로 유지했다. 팀원(`feat/team-tN-mM`) 분기는 그대로 자신의 지정 docs/requests 하위 경로만 허용하므로 앱 소스 수정은 거부한다.

관련 자동화 테스트는 세 leader 브랜치의 코드 경로가 untracked, staged, PR diff에서 허용되는지 확인하고, 백엔드 담당/Android 담당/이전 웹 담당 member branch의 같은 코드 경로는 거부하는 경우를 추가했다. 이는 소유권 경계의 2단계 안전한 확장에 한정하며 앱 코드·Wrapper·새 의존성은 만들지 않았다.

## 근거 링크

- [Spring Boot 시스템 요구사항](https://docs.spring.io/spring-boot/system-requirements.html)
- [Spring Boot Gradle Plugin](https://docs.spring.io/spring-boot/gradle-plugin/index.html)
- [Spring Boot Build Systems 및 starters](https://docs.spring.io/spring-boot/reference/using/build-systems.html)
- [Spring Boot Web MVC](https://docs.spring.io/spring-boot/reference/web/index.html)
- [Gradle Java 호환성 표](https://docs.gradle.org/current/userguide/compatibility.html)

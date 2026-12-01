# 다시시흥 — 인프라 (초기 문서 보관)

이 저장소에는 별도 인프라 코드가 없습니다. 실제 배포는 각 저장소와 아래 서비스에서 관리합니다.

| 대상 | 서비스 | 관리 위치 |
| --- | --- | --- |
| API 서버 | Cloudtype (서울, 무료 플랜) | backend의 GitHub Actions(`cd.yml`) — main 병합 시 자동 배포 |
| DB · 파일 | Supabase (서울) — PostgreSQL + PostGIS, Storage | backend 설정·Flyway 마이그레이션 |
| DB 백업 | GitHub Actions (`db-backup.yml`) | backend — 매주 운영 DB 백업 |
| 관리자 웹 | Vercel (Git 미연결, CLI 수동 배포) | web의 `vercel.json` — `vercel deploy --prod` |
| Android 앱 | APK 배포 (스토어 미배포) | android 빌드 설정 |
| iOS 앱 | 스토어 미배포 (Xcode로 빌드·실행) | ios 프로젝트 설정 |

- Cloudtype 무료 플랜이라 서버가 하루 한 번 중지됩니다.
- 비밀키·인증키는 Git에 올리지 않고 각 서비스의 환경 변수로 관리합니다.

관련 저장소: [backend](https://github.com/TUK-Mobile-Programming-1-2/dasi-siheung-backend) · [android](https://github.com/TUK-Mobile-Programming-1-2/dasi-siheung-android) · [ios](https://github.com/TUK-Mobile-Programming-1-2/dasi-siheung-ios) · [web](https://github.com/TUK-Mobile-Programming-1-2/dasi-siheung-web)

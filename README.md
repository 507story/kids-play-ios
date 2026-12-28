# 집에서 아이랑 뭐하고 놀까 (iOS / Web)

0세~8세+ 나이별 실내 놀이 300선을 한눈에 찾아보는 육아 도우미 앱입니다. 파스텔 일러스트, 놀이 상세·안전 정보, 상황별 랜덤 추천(준비물 없는 놀이·10분 놀이·조용한 놀이·신체 활동 놀이), 6대 카테고리(미술·신체 활동·창의력·과학·역할놀이·보드게임)를 담았습니다.
로그인·광고·외부 전송 없이 모든 기록(찜, 완료 체크, 직접 추가한 놀이)은 기기 안에만 저장됩니다.

## 라이브 웹앱 (GitHub Pages, 무료)

- 웹앱: https://507story.github.io/kids-play-ios/
- 개인정보처리방침: https://507story.github.io/kids-play-ios/privacy.html

아이폰 사파리에서 열고 **공유 → 홈 화면에 추가**하면 앱처럼 전체 화면으로 쓸 수 있습니다.

## 구성

- `www/` — 웹앱 원본 (Capacitor `webDir`)
  - `index.html` — v2.0 화면·로직 (`data/activities.js` 로드)
  - `data/activities.js` — 놀이 데이터 300개 (`window.KP_ACTIVITIES`, `b01`~`b60` 기존 + `b61`~`b300` 신규, 나이대별 60개·카테고리별 50개)
  - `img/cat-*.jpg` — 파스텔 동화풍 카테고리 일러스트 6장 (art·body·creative·science·roleplay·board)
  - `manifest.json`, 아이콘 이미지들
  - `privacy.html` — App Store Connect 제출용 공개 개인정보처리방침
- `resources/` — iOS 앱 아이콘(1024×1024)과 스플래시(2732×2732) 원본
- `capacitor.config.json` — 앱 ID `com.yong507.kidsplay`, 앱 이름 `아이랑 뭐하고 놀까`
- `package.json` — Capacitor 6 + Haptics / Share / SplashScreen / StatusBar
- `PRIVACY_POLICY_KO.html`, `APP_STORE_METADATA_KO.md` — 앱스토어 제출 자료

## 무료 iOS 빌드 체크 (유료 개발자 인증서 없이)

GitHub Actions의 macOS 러너에서 아래 과정을 실행해 Xcode 시뮬레이터용 빌드가 깨지지 않는지 확인하는
워크플로입니다. 내용은 `ci/ios-build-check.yml` 에 보관되어 있습니다.

> 워크플로를 실행하려면 GitHub 웹에서 **Add file → Create new file** 로 경로 `.github/workflows/ios-build-check.yml` 을 만들고
> `ci/ios-build-check.yml` 내용을 그대로 붙여넣어 커밋하세요. (저장소 연결 권한에 `workflows` 권한이 없으면 파일을 직접 올릴 수 없습니다.)

1. `npm install`
2. `npx cap add ios` (없을 때만) → `npx @capacitor/assets generate --ios` → `npx cap sync ios`
3. `xcodebuild -sdk iphonesimulator CODE_SIGNING_ALLOWED=NO build`

수동 실행: 저장소 **Actions** 탭 → **iOS Build Check (No Paid Cert Required)** → **Run workflow**
또는 터미널에서:

```bash
gh workflow run ios-build-check.yml -R 507story/kids-play-ios
```

> 이 워크플로는 빌드 가능 여부만 검증합니다.

## App Store 자동 업로드 (GitHub Actions, Mac 없이 가능)

클라우드 macOS 러너에서 Capacitor iOS 프로젝트 생성 → Release 아카이브 → 자동 서명(인증서·프로파일 자동 생성) →
App Store Connect 업로드(TestFlight)까지 한 번에 처리하는 워크플로입니다. 내용은 `ci/ios-appstore-upload.yml` 과
`ci/ExportOptions.plist` 에 보관되어 있습니다.

1. GitHub 저장소 **Settings → Secrets and variables → Actions** 에 Secret 3개 등록:
   - `ASC_KEY_ID` — App Store Connect API Key ID (10자리)
   - `ASC_ISSUER_ID` — Issuer ID (UUID)
   - `ASC_KEY_P8` — `AuthKey_XXXXXXXXXX.p8` 파일의 전체 내용 (`-----BEGIN PRIVATE KEY-----` 부터 끝까지)
2. GitHub 웹에서 **Add file → Create new file** 로 경로 `.github/workflows/ios-appstore-upload.yml` 을 만들고
   `ci/ios-appstore-upload.yml` 내용을 그대로 붙여넣어 커밋 (저장소 연결 권한에 `workflows` 권한이 없으면 직접 올릴 수 없습니다).
3. **Actions** 탭 → **iOS App Store Upload (Build + Sign + TestFlight)** → **Run workflow**
4. App Store Connect → TestFlight 에서 빌드 처리가 끝나면 테스터 배포 또는 심사 제출

매번 실행할 때마다 빌드 번호(`CURRENT_PROJECT_VERSION`)는 실행 번호(`GITHUB_RUN_NUMBER`)로 자동 증가하고,
`Info.plist` 에 `ITSAppUsesNonExemptEncryption = false` 가 자동으로 들어가 암호화 수출 규정 팝업을 건너뜁니다.

## 브랜치

- `main` — 프로젝트 원본 및 `www/` 웹앱
- `gh-pages` — GitHub Pages에 서빙되는 `www/` 빌드 내용

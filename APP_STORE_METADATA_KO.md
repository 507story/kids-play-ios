# 집에서 아이랑 뭐하고 놀까 — Apple App Store 출시 패키지

## 1. 앱스토어 등록 정보 (App Store Connect 복붙용)
- **앱 이름 (30자 이내)**: `집에서 아이랑 뭐하고 놀까: 실내놀이` (20/30자 · 홈 화면 아이콘 아래 짧은 표시명은 `capacitor.config.json`의 `appName: "아이랑 뭐하고 놀까"` 그대로 유지)
- **부제 (30자 이내)**: `0~8세 연령별 육아 놀이 300선·랜덤 추천` (25/30자)
- **Bundle ID**: `com.yong507.kidsplay`
- **카테고리**: 기본 `교육(Education)` / 보조 `라이프스타일(Lifestyle)`
- **연령 등급**: `4+` (외부 광고·결제·로그인·유해 요소 없음)
- **키워드 (100자 이내)**: `엄마표,아빠표,유아,어린이,초등,초1,유치원,어린이집,집콕,주말,비오는날,방학,미술,과학,보드게임,역할놀이,신체,창의,준비물,안전,조용한,10분,부모,감각,두뇌,놀이법` (93/100자)
- **프로모션 텍스트**: `비 오는 날·집에 있는 날, 0세부터 8세+까지 나이별 실내 놀이 300개! 상황별 랜덤 추천, 안전 주의사항, 찜·완료 체크까지 한눈에.`
- **설명**:
  집에서 아이와 무엇을 하고 놀지 고민될 때, 0세부터 8세 이상까지 나이대별로 딱 맞는 실내 놀이 300가지를 한눈에 찾아볼 수 있는 육아 도우미 앱입니다.

  [주요 기능]
  - 0~1세, 2~3세, 4~5세, 6~7세, 8세+ 나이대별 60개씩 총 300가지 실내 놀이
  - 준비물·놀이 종류·소요 시간까지 한 번에 검색 (종이컵, 미술, 과학, 10분 등)
  - 미술 · 신체 활동 · 창의력 · 과학 · 역할놀이 · 보드게임 6대 카테고리
  - 상황별 랜덤 추천: 준비물 없는 놀이, 10분 놀이, 조용한 놀이, 신체 활동 놀이
  - 놀이마다 준비물·놀이 방법·소요 시간·난이도·부모 도움 여부·안전 주의사항을 한눈에
  - 해 본 놀이 완료(✓) 체크, 좋아하는 놀이 찜(★), 우리 집만의 놀이 직접 추가
  - 로그인·광고·외부 전송 없음: 모든 기록은 내 기기에만 안전하게 저장

- **심사 메모 (Review Notes)**:
  This app works completely offline with no login, ads, or in-app purchases. All user progress (favorites, completed activities, custom activities) is stored locally on device only. Includes native iOS haptic feedback (@capacitor/haptics) and native share sheet (@capacitor/share) for sharing play ideas with family.

## 2. Mac + Xcode에서 빌드 & 업로드 순서 (10분 코스)
1. Node.js(LTS) + Xcode 설치 확인
2. 터미널에서 이 폴더로 이동 후 실행:
   ```bash
   npm install
   npm run ios:setup
   npm run ios:sync
   npm run ios:open
   ```
3. Xcode가 열리면 왼쪽 `App` → `Signing & Capabilities`:
   - `Team`에 본인 **Apple Developer 계정($99/년)** 선택
   - `Bundle Identifier`: `com.yong507.kidsplay` (중복 시 뒷자리 숫자 추가)
4. 상단 기기를 `Any iOS Device (arm64)`로 바꾸고 **`Product → Archive`**
5. **`Distribute App → App Store Connect → Upload`**
6. App Store Connect에서:
   - `PRIVACY_POLICY_KO.html`을 무료 웹(Netlify/GitHub Pages)에 올리고 URL 입력 (본인 이메일 주소 수정 후 업로드!)
   - 아이폰 6.9"/6.5" 스크린샷 4장 업로드 후 **심사 제출** — `appstore-screenshots/appstore-ss-01-home.png` · `appstore-ss-02-random.png` · `appstore-ss-03-detail.png` · `appstore-ss-04-search.png` (모두 1290×2796 px RGB PNG)

## 3. 중요 체크 (심사 가이드라인 4.2 대비)
단순 HTML 1장 웹뷰로 보이면 애플 심사에서 "기능 부족(Minimum Functionality)"으로 거절될 수 있습니다.
이 앱은 이미 아래 네이티브 기능과 오프라인 동작을 `www/index.html`에 연동해 두었습니다:
- `@capacitor/haptics` — 버튼·랜덤 뽑기·완료 체크 시 가벼운 햅틱 진동 (웹에서는 `navigator.vibrate` 폴백)
- `@capacitor/share` — 선택한 놀이를 카톡/문자로 바로 공유 (웹에서는 `navigator.share` → 클립보드 복사 폴백)
- `@capacitor/splash-screen`, `@capacitor/status-bar` — 스플래시·상태바 배경 `#FFF9F2` 로 크림 톤 통일
- 웹폰트(`Jua`, `Pretendard`)는 CDN에서 불러오며, 오프라인에서는 자동으로 시스템 폰트(`-apple-system`, `Apple SD Gothic Neo`)로 폴백되어 글자가 깨지지 않습니다.
- 300개 놀이 데이터(`www/data/activities.js`)와 일러스트 6장(`www/img/`)은 모두 앱 번들에 포함되어 인터넷 없이도 전체 기능이 동작합니다.

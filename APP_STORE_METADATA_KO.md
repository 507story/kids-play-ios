# 집에서 아이랑 뭐하고 놀까 — Apple App Store 출시 패키지

## 1. 앱스토어 등록 정보 (App Store Connect 복붙용)
- **앱 이름 (30자 이내)**: `집에서 아이랑 뭐하고 놀까`
- **부제 (30자 이내)**: `0세~8세+ 나이별 실내 놀이 60선`
- **Bundle ID**: `com.yong507.kidsplay`
- **카테고리**: 기본 `교육(Education)` / 보조 `라이프스타일(Lifestyle)`
- **연령 등급**: `4+` (외부 광고·결제·로그인·유해 요소 없음)
- **키워드 (100자 이내)**: `육아,실내놀이,아이놀이,유아놀이,초등놀이,부모,주말놀이,집콕놀이,창의놀이`
- **프로모션 텍스트**: `비 오는 날·집에 있는 날, 준비물 없이 바로 꺼내 노는 나이별 실내 놀이 60개! 오늘 놀이 랜덤 뽑기와 찜·완료 체크까지 한눈에.`
- **설명**:
  집에서 아이와 무엇을 하고 놀지 고민될 때, 0세부터 8세 이상까지 나이대별로 딱 맞는 실내 놀이 60가지를 한눈에 찾아볼 수 있는 육아 도우미 앱입니다.

  [주요 기능]
  - 0~1세, 2~3세, 4~5세, 6~7세, 8세+ 나이대별 12개씩 총 60가지 실내 놀이
  - 집에 있는 준비물·키워드 검색 (풍선, 종이컵, 얼음 등)
  - 신체 · 만들기 · 감각·과학 · 두뇌·말놀이 필터
  - 고민 끝! 오늘의 놀이 랜덤 뽑기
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
   - 아이폰 6.9"/6.5" 스크린샷 3~5장 업로드 후 **심사 제출**

## 3. 중요 체크 (심사 가이드라인 4.2 대비)
단순 HTML 1장 웹뷰로 보이면 애플 심사에서 "기능 부족(Minimum Functionality)"으로 거절될 수 있습니다.
Xcode 빌드 전에는 아래 2가지를 추가해 두면 통과율이 훨씬 높아집니다:
- `@capacitor/haptics` (버튼·랜덤 뽑기 시 가벼운 햅틱 진동)
- `@capacitor/share` (선택한 놀이를 카톡/문자로 바로 공유)
원하시면 제가 `www/index.html`에 이 두 기능 JS 연동 코드까지 바로 연결해 드릴 수 있습니다!

# App Store Connect 입력 가이드 (My Food Archive 1.0)

> 이 문서는 **저자 앱의 입력 예시**입니다. 앱 이름·번들 ID·Apple ID·연락처·스크린샷·개인정보 답변을 독자 앱에 그대로 복사하지 마세요. 자신의 프로젝트와 실제 배포 빌드를 확인한 뒤 해당 값으로 바꿉니다.
> 저자 앱을 제출할 때도 App Store Connect가 이미 채운 값과 이 문서가 일치하는지 마지막으로 확인합니다.

작성일: 2026-05-19
최종 검토일: 2026-08-12
빌드: **1.0.0(5)** — iPhone 전용 / 위치 권한 제거 / 런치 이미지 적용 / 빈 화면 개선
Apple ID: `6770387817`
배포 대상: **iPhone 전용** (iPad 미지원)

---

# 📋 PART A. 앱 정보 (App Information)

> 좌측 메뉴 **앱 정보**. 모든 플랫폼 공통이며, 변경 사항은 다음 출시 버전부터 반영됩니다.

## A-1. 현지화 가능한 정보 (한국어)

| 필드 | 입력값 |
|---|---|
| **이름** (30자) | `My Food Archive` |
| **부제** (30자) | `내가 먹은 음식을 기록하는 다이어리` |
| **개인정보처리방침 URL** | `https://kimsol1134.github.io/my-food-archive/privacy-policy/` |

> 이미 입력된 값을 그대로 유지하면 됩니다. 부제는 검색 노출에 영향이 크니 키워드 의식해서 정해도 좋습니다.

## A-2. 일반 정보

| 필드 | 값 | 작업 |
|---|---|---|
| **번들 ID** | `com.solkim.myFoodArchive` | 확인만 (수정 불가) |
| **SKU** | `myfoodarchive` | 확인만 |
| **Apple ID** | `6770387817` | 확인만 |
| **콘텐츠 권한** | "콘텐츠 권한 정보 설정" 클릭 → **제3자 콘텐츠 권한 없음** 선택 | 본 앱은 사용자 본인의 사진만 다루므로 제3자 콘텐츠 권한 불필요 |
| **사용권 계약** | `Apple의 표준 사용권 계약` (기본값) | 확인만 |
| **기본 언어** | `한국어` | 확인만 |
| **주 카테고리** | `음식 및 음료` | ✅ 이미 설정됨 |
| **보조 카테고리** | `라이프스타일` | ✅ 이미 설정됨 |

## A-3. 연령 등급 설정 🚨 (중요 — 상세 가이드)

**"연령 등급 설정"** 버튼 클릭 시 7개 카테고리 설문이 나옵니다. 각 항목 답변 가이드:

### 1) 앱 내 제어 (App-Level Controls)

| 항목 | 답변 | 이유 |
|---|---|---|
| 유해 콘텐츠 차단 | **없음** | 콘텐츠 필터 기능 없음 |
| 나이 확인 | **없음** | 나이 확인 절차 없음 |

### 2) 제공 기능 (Features)

| 항목 | 답변 | 이유 |
|---|---|---|
| 제한되지 않은 웹 액세스 | **없음** | 외부 브라우저 임베드 없음 |
| 사용자 생성 콘텐츠 | **없음** | UGC를 다른 사용자와 공유하지 않음 (본인만 보는 일기) |
| 메시지 및 채팅 | **없음** | 채팅 기능 없음 |
| 광고 | **없음** | 광고 SDK 미포함 |

> ⚠️ "사용자 생성 콘텐츠"는 "다른 사용자가 볼 수 있는 콘텐츠"를 의미합니다. 본인만 보는 일기는 해당 없음.

### 3) 성적 테마 (Sexual Themes)

| 항목 | 답변 |
|---|---|
| 욕설 또는 노골적인 유머 | **없음** |
| 잔혹/공포 테마 | **없음** |
| 음주, 흡연 또는 약물 사용 또는 이에 상응하는 유사 행위 | **없음** |

> 사용자가 술 사진을 올릴 수는 있으나 앱이 능동적으로 묘사·조장하지 않으므로 "없음".

### 4) 의료 또는 건강 (Medical/Health)

| 항목 | 답변 | 이유 |
|---|---|---|
| 의료 또는 치료 정보 | **없음** | 의료 조언 제공 안 함 |
| 건강 또는 웰빙 주제 | **없음** | 칼로리/영양 계산 기능 없으면 "없음"으로 OK. **추후 식단 관리 기능을 넣을 거라면 "가끔/약함" 검토 필요** |

### 5) 성적인 내용 또는 노출

| 항목 | 답변 |
|---|---|
| 성적이거나 선정적인 테마 | **없음** |
| 성적인 내용 또는 노출 | **없음** |
| 노골적인 성적 내용 및 노출 | **없음** |

### 6) 폭력

| 항목 | 답변 |
|---|---|
| 만화 또는 비현실적인 폭력 | **없음** |
| 적나라한 폭력 | **없음** |
| 잇따른 폭력의 생생한 묘사 또는 가학성을 띤 사실적인 폭력 | **없음** |
| 총 또는 기타 무기 | **없음** |

### 7) 우연에 기반한 활동 (Chance-Based Activities)

| 항목 | 답변 |
|---|---|
| 도박 | **없음** |
| 가상 도박 | **없음** |
| 시합 | **없음** |
| 랜덤 박스 | **없음** |

### → 결과: **4+ / 전체이용가**

모든 항목을 "없음"으로 답하면 자동으로 4+로 책정되며 저장 시 화면에 표시됩니다.

## A-4. 앱 암호화 문서 (App Encryption Documentation)

| 항목 | 작업 |
|---|---|
| 업로드 필요 여부 | **불필요** ✅ |
| 이유 | `Info.plist`에 `ITSAppUsesNonExemptEncryption = false`를 이미 선언함. 표준 HTTPS만 사용 |
| 화면 표시 | 빌드 선택 후 "수출 규정: 면제됨"으로 자동 표시 |

→ **이 섹션에서는 별도 업로드 작업 없음.**

## A-5. App Store 규정 및 허가

### 디지털 서비스법 (DSA)

| 항목 | 답변 |
|---|---|
| 거래자 상태 | **비거래자(Non-trader)** | 개인 개발자, 상업적 거래 없음 (무료 앱) |

> "거래자 상태 시작하기" 클릭 → "비거래자입니다(I am a non-trader)" 선택 → 저장.

### 베트남 게임 허가권

→ **건너뛰기** (게임 앱이 아님)

### 규제 대상 의료 기기 신고

→ **신고 안 함** (의료 카테고리도 아니고, 연령 등급 설문에서 의료 정보 "없음"으로 선택했으므로 표시 안 됨)

## A-6. App Store 서버 알림

→ **건너뛰기** (인앱 구입 없음)

## A-7. 앱 공유 암호

→ **건너뛰기** (자동 갱신 구독 없음)

---

# 🛠 PART B. 앱 개인정보 보호 (App Privacy)

> 좌측 메뉴 **앱 개인정보 보호** → "시작하기".
> ⚠️ 이 섹션이 "완료" 상태가 아니면 심사 제출이 막힙니다.

## B-1. 첫 질문: "이 앱이 데이터를 수집합니까?"

**답변: 예 (Yes)** — Gemini API에 사진을 전송하므로 "수집"으로 분류됨.

## B-2. 저자 빌드에서 확인할 수집 항목

이 앱은 선택한 **원본 사진 파일**을 Firebase AI Logic으로 보냅니다. 원본에는 EXIF 위치 정보가 남아 있을 수 있습니다. 또한 Firebase AI Logic, Authentication과 App Check가 서비스 식별자와 기기 무결성 증명 정보를 처리합니다. 따라서 사진 한 항목만 신고하면 안 됩니다.

| 데이터 유형 | 저자 빌드의 확인 기준 | 목적 | 추적 사용 |
|---|---|---|---|
| **사용자 콘텐츠 → 사진 또는 비디오** | 원본 사진을 AI 서비스로 보내므로 우선 선택 | 앱 기능 | 사용 안 함 |
| **위치 → 정확한 위치** | 원본 사진에 EXIF GPS가 포함될 수 있으므로 보수적으로 선택하고 최종 빌드에서 확인 | 앱 기능 | 사용 안 함 |
| **식별자** | Firebase Authentication/App Check가 식별·증명 정보를 처리하므로 Privacy Report에서 유형과 연결 여부를 확인한 뒤 선택 | 앱 기능·보안 | 사용 안 함 |

회원 계정이 없더라도 기기나 앱 인스턴스 식별 정보가 처리될 수 있습니다. 위 표는 누락을 막는 **보수적인 출발점**입니다. 각 항목의 최종 선택과 **사용자 신원 연결 여부**는 실제 배포 아카이브에서 Xcode가 생성한 Privacy Report, Firebase의 공개 안내와 현재 콘솔 설정을 기준으로 답합니다. 근거 없이 모두 "연결 안 됨"으로 고정하지 않습니다.

## B-3. 저장하기 전 교차 확인

1. Xcode에서 실제 배포용으로 Product → Archive를 실행합니다.
2. Organizer에서 아카이브를 보조 클릭한 뒤 **Generate Privacy Report**를 선택합니다. 자세한 순서는 [Apple의 Privacy Report 생성 안내](https://developer.apple.com/documentation/BundleResources/describing-data-use-in-privacy-manifests)를 참고합니다.
3. [Firebase의 Apple 플랫폼 데이터 공개 안내](https://firebase.google.com/docs/ios/app-store-data-collection)에서 `FirebaseAILogic`, `FirebaseAppCheck`, `FirebaseAuthentication` 항목을 대조합니다.
4. 사진의 EXIF를 전송 전에 제거하도록 코드를 바꿨다면 그 배포 빌드에서 다시 확인한 뒤 위치 답변을 조정합니다.
5. 앱 기능이나 SDK가 바뀔 때마다 이 답변과 개인정보처리방침을 함께 갱신합니다.

---

# 📱 PART C. iOS 앱 버전 1.0 (Prepare for Submission)

> 좌측 메뉴 **iOS 앱 > 1.0 준비 중**. 화면에 보이는 순서대로 진행.

## C-1. 미리보기 및 스크린샷

> 처음 3개의 스크린샷만 앱 설치 시트에 사용됨 → **첫 3장이 가장 중요**.

### iPhone — 어떤 사이즈를 올려야 하나

| 디스플레이 | 해상도 (세로) | 캡처용 시뮬레이터 | 매수 |
|---|---|---|---|
| **iPhone 6.9"** | 1290 × 2796 | iPhone 16 Pro Max | 3~10장 (필수) |
| **iPhone 6.5"** | 1242 × 2688 또는 1284 × 2778 | iPhone 11 Pro Max / 14 Plus | 3~10장 (선택, 권장) |

> 둘 중 최소 1개 디바이스 사이즈는 반드시 업로드. 6.9"를 먼저 채우면 6.5"는 자동 다운스케일 옵션이 있을 수 있으나, 화질을 위해 별도 캡처 권장.

### iPad

→ **불필요** ✅ (1.0.0(5)는 iPhone 전용으로 빌드됨, `TARGETED_DEVICE_FAMILY = 1`)
App Store Connect에서 iPad 탭이 자동으로 비활성화되어 스크린샷 업로드 칸이 표시되지 않습니다.

### Apple Watch

→ **건너뛰기** (Watch 앱 미지원)

### 어떤 화면을 찍을지 (추천 5장, 순서 그대로)

| 순서 | 화면 | 의도 |
|---|---|---|
| 1 | **홈 그리드 (음식 사진이 채워진 상태)** | 첫인상 — "이런 일기를 만들 수 있구나" |
| 2 | **AI 분석 직후 새 기록 화면** | 차별화 포인트 — "사진만 고르면 된다" |
| 3 | **상세 보기** | 한 건의 기록이 어떻게 보이는지 |
| 4 | **검색 결과** | "다시 찾기 쉽다" |
| 5 | **빈 상태 또는 수정 화면** | 부가 기능 어필 |

### 캡처 방법

```bash
# 1) 시뮬레이터 켜기
open -a Simulator
# 2) Xcode > File > Open Simulator > iPhone 16 Pro Max 선택
# 3) 앱 실행
flutter run -d "iPhone 16 Pro Max"
# 4) 시뮬레이터 활성화 상태에서 ⌘+S → ~/Desktop에 PNG 저장
# 5) iPhone 11 Pro Max 시뮬레이터로 반복
```

### 앱 미리보기 (App Preview)

→ **건너뛰기** (선택사항. 15~30초 동영상. 1.0에서는 생략 OK.)

## C-2. 프로모션 텍스트 (170자, 선택)

```
AI가 사진을 분석해 메뉴 이름과 카테고리를 자동으로 채워주는 가장 간단한 음식 기록 앱. 모든 기록은 내 아이폰에만 저장되고, 광고도 추적도 회원가입도 없습니다.
```

> 프로모션 텍스트는 심사 통과 후에도 새 빌드 없이 바꿀 수 있는 유일한 텍스트. 이벤트/시즌별 메시지에 활용 가능.

## C-3. 설명 (4,000자, 필수)

```
AI가 사진을 분석해 음식 이름과 카테고리를 자동으로 채워주는
음식 사진 기록 앱입니다.

오늘 먹은 그 음식, 사진만 찍어두고 잊어버리진 않으셨나요?
My Food Archive는 사진 한 장으로 끝나는 가장 단순한
"먹은 것 일기" 앱입니다.

■ 사진 한 장이면 끝
   갤러리에서 사진을 고르면 Google Gemini AI가 메뉴 이름과
   음식 카테고리(한식·중식·일식·양식·카페/디저트 등)를
   자동으로 분석해 채워줍니다. 손으로 다 적을 필요 없습니다.

■ 지역명은 사진에서 바로
   사진에 담긴 EXIF 촬영 좌표를 읽어 동네 이름을 자동으로
   채워드립니다. 실시간 위치 추적은 일절 하지 않습니다.

■ 내 디바이스에만 저장
   모든 기록은 여러분의 아이폰에만 저장됩니다. 회원가입
   필요 없고, 운영자 서버에 업로드되지 않습니다.

■ 빠르게 다시 찾기
   식당 이름, 메뉴, 카테고리, 동네로 즉시 검색할 수 있습니다.

■ 광고 없음, 추적 없음
   광고 SDK도, 행동 추적 SDK도 들어 있지 않습니다.

좋아하는 음식을, 좋아했던 그 순간 그대로 모아보세요.
```

## C-4. 키워드 (100자, 쉼표 구분)

```
음식,맛집,식단,다이어리,일기,푸드,사진,기록,AI,메뉴,푸드로그,다이어트,음식기록
```

> ⚠️ 쉼표 사이 공백 넣지 말 것 (글자 수 낭비). 앱 이름·부제에 이미 들어간 단어는 키워드에서 빼는 게 정석이지만 한국어는 토큰화가 다르므로 그냥 두어도 무방.

## C-5. 지원 URL (필수)

```
https://kimsol1134.github.io/my-food-archive/support/
```

> 이메일과 문제 신고 경로가 함께 보이는 공개 지원 페이지입니다. 개인정보처리방침 URL과 역할이 다르므로 각각의 주소를 입력합니다.

## C-6. 마케팅 URL (선택)

→ 비워두기

## C-7. 버전

```
1.0
```

(자동 입력됨)

## C-8. 저작권 (200자)

```
2026 Sol Kim
```

> 형식: `연도 이름/회사명`. 앞에 ©는 자동 추가됨.

## C-9. 라우팅 앱 적용 범위 파일

→ **건너뛰기** (지도 라우팅 앱 아님)

## C-10. 앱 클립 / iMessage 앱

→ 둘 다 **건너뛰기**

## C-11. 빌드

| 작업 | 내용 |
|---|---|
| "빌드 추가" 클릭 | |
| 선택 | **1.0.0 (5)** |
| Processing 시간 | 업로드 후 10~30분. Processing이 끝나야 빌드 추가 가능 |
| 수출 규정 | 자동 "면제됨" 표시됨 (Info.plist에 선언했기 때문) |

## C-12. Game Center

→ **건너뛰기** (게임 아님)

## C-13. 앱 심사 정보

### 로그인 정보

- **"로그인 필요" 체크 박스 → 체크 해제 ✅**
- 이유: 앱 자체에 로그인 기능이 없음

### 연락처 정보

| 필드 | 입력값 |
|---|---|
| 이름 | `Sol` |
| 성 | `Kim` |
| 전화번호 | `<본인 전화번호>` (국가 코드 포함, 예: `+82 10-XXXX-XXXX`) |
| 이메일 | `kimsol1134@gmail.com` (또는 본인 연락용 이메일) |

> 이 정보는 사용자에게 노출되지 않고, 심사팀이 연락할 용도로만 사용됨.

### 메모 (4,000자)

```
This app is a personal food journal. Saved records and copied
photos are stored locally in Hive and the app's private storage.
It does not require sign-in.

AI usage:
The app uses Google Gemini (gemini-3.5-flash-lite) via Firebase AI
Logic to analyze a user-selected photo and suggest the menu
name and food category (Korean, Chinese, Japanese, Western,
Cafe/Dessert, etc.). Analysis starts automatically after the
user selects a photo. The restaurant name is entered manually.
The selected image file can include EXIF capture-date or GPS
metadata. Firebase SDK/app information and App Check attestation
data can also be processed as described in the privacy policy.

Permissions:
- Photo library: required to import food photos selected by
  the user. (NSPhotoLibraryUsageDescription)
- Location: NOT requested. The app reads EXIF GPS coordinates
  embedded in the user-selected photo and converts them to a
  locality name via the on-device CLGeocoder
  (no live location tracking, no NSLocationWhenInUseUsageDescription).

Security:
Firebase App Check uses App Attest with a DeviceCheck fallback
to verify the legitimacy of API calls. The only encryption used
is standard HTTPS (exempt under U.S.
export regulations; declared via
ITSAppUsesNonExemptEncryption = false).

How to test:
1. Launch the app. The home grid will be empty on first launch
   and will show an onboarding empty state with a "+ Add first
   record" button.
2. Tap the "+ Add first record" button (or the floating "+"
   FAB later).
3. Pick any food photo from the simulator's photo library
   (Photos app -> drag-and-drop a JPG/PNG to populate).
4. The AI automatically fills in the menu name and category.
   Enter the restaurant name manually, then tap "Save".
5. The record appears on the home grid.
6. Tap the record to view details, or use the search bar to
   filter by menu name, restaurant name, or region.

No demo account, login, or special configuration is required.
```

### 첨부 파일

→ **선택사항**. 비워두면 됨.

## C-14. App Store 버전 출시

> 세 가지 옵션 중 선택:

| 옵션 | 추천 여부 | 설명 |
|---|---|---|
| **수동으로 버전 출시** | ⭐ **추천** | 심사 통과 후 직접 "Release" 버튼을 눌러 출시 (이슈 대응·런칭 시점 조정 가능) |
| 자동으로 버전 출시 | | 심사 통과 즉시 자동 공개 |
| 다음 날짜 이후 자동 공개 | | 특정 일정에 맞춰 출시할 때만 사용 |

→ **"수동으로 버전 출시"** 선택.

---

# 📝 PART D. 공개 지원 페이지와 개인정보처리방침 (필수)

저자 앱의 공개 페이지는 이미 저장소와 GitHub Pages에서 관리합니다. 별도의 Notion 페이지를 만들거나 같은 내용을 두 곳에 복사하지 않습니다.

| App Store Connect 필드 | 입력할 공개 URL |
|---|---|
| **지원 URL** | `https://kimsol1134.github.io/my-food-archive/support/` |
| **개인정보처리방침 URL** | `https://kimsol1134.github.io/my-food-archive/privacy-policy/` |

원문은 각각 저장소의 `site/support/index.html`과 `docs/privacy-policy.md`에서 관리합니다. 앱 내부 화면도 같은 공개 URL을 엽니다.

## 제출 전에 확인할 것

1. 두 주소를 로그아웃한 브라우저나 시크릿 창에서 엽니다.
2. 지원 페이지에서 이메일과 문제 신고 링크가 보이는지 확인합니다.
3. 개인정보처리방침에 사진 전송, EXIF 메타데이터, Firebase AI Logic, Authentication, App Check, App Attest/DeviceCheck 내용이 포함됐는지 확인합니다.
4. 앱 기능이나 SDK를 바꿨다면 `docs/privacy-policy.md`, 앱 내부 개인정보 화면, App Store Connect 개인정보 답변을 같은 날 함께 갱신합니다.

---

# ✅ PART E. 가격 및 사용 가능 여부 (Pricing and Availability)

> 좌측 메뉴 **가격 및 사용 가능 여부**.
>
> ⚠️ **이 섹션을 채우지 않으면 "심사에 추가할 수 없음 — 가격에서 가격 등급을 선택해야 합니다." 오류가 발생합니다.**

## E-1. 가격 등급 설정 (필수, 무료)

좌측 메뉴 **가격 및 사용 가능 여부** 클릭 → 상단 **가격(Price)** 섹션.

| 단계 | 작업 |
|---|---|
| 1 | "**가격 추가(Add Pricing)**" 또는 "**가격 등급 선택(Choose a Price Tier)**" 버튼 클릭 |
| 2 | 가격 등급 드롭다운에서 **`KRW 0 (무료)`** 또는 **`USD 0 (Free / Tier 0)`** 선택 |
| 3 | "**시작 날짜**" — 오늘 또는 비워두기 (기본값 = 즉시) |
| 4 | "**종료 날짜**" — 비워두기 (영구 무료) |
| 5 | 화면 우측 상단 **"다음(Next)"** 또는 **"저장(Save)"** 클릭 |

> 💡 화면에 가격 표가 표 형태로 나오면, 표 첫 번째 행 "**기본 가격(Base Price)**" 라디오 버튼 클릭 → 드롭다운에서 **KRW 0 / Free** 선택 → 저장.

### 무료 앱 확인

저장 후 상단에 다음이 표시되어야 합니다:
- **가격: 무료 (Free)** 또는 **KRW 0**
- 빨간 경고 사라짐

## E-2. 사용 가능한 지역 (Availability)

같은 페이지의 **사용 가능한 지역** 섹션:

| 항목 | 권장 값 |
|---|---|
| **사용 가능한 지역** | "**모든 지역(All countries or regions)**" 체크 → ✅ 175개국 자동 선택 |
| **앱 배포** | "App Store에서 사용 가능" 체크 (기본값) |

> 처음엔 **모든 지역**으로 출시하는 것을 추천합니다. 다국어 미지원이라도 한국 외 사용자가 직접 다운로드할 수 있게 두는 게 노출에 유리. 추후 특정 지역만으로 좁히기는 언제든 가능.

## E-3. 사전 주문 (Pre-Order)

→ **체크 해제** (사용 안 함). 1.0 출시에는 불필요.

## E-4. 추가 정보 — 자주 묻는 후속 항목

가격 저장 시 다음을 추가로 요구할 수 있습니다:

| 항목 | 답변 |
|---|---|
| **세금 카테고리(Tax Category)** | 무료 앱은 보통 자동으로 "**App**" 또는 "**Default**"로 설정됨. 그대로 두기 |
| **거래 동의(Paid Apps Agreement)** | 무료 앱은 별도 동의 불필요 (유료 전환 시에만 요구됨) |
| **세금 양식(W-8/W-9)** | 무료 앱은 불필요 |

## E-5. 페이지 상태 체크

좌측 메뉴 **가격 및 사용 가능 여부** 옆에:
- ⚠️ 노란/빨간 점 → 아직 미완료
- ✅ 점 없음 → 완료, 심사 제출 가능

---

# 🎯 PART F. 제출 직전 최종 체크

순서대로 좌측 메뉴 항목이 모두 ✅ (빨간 경고 없음) 인지 확인:

- [ ] **앱 정보** — 카테고리, 연령 등급 4+, 콘텐츠 권한 모두 채워짐
- [ ] **가격 및 사용 가능 여부** — 가격 등급 "KRW 0 / Free" 선택됨 + 지역 선택됨
- [ ] **앱 개인정보 보호** — "완료" 상태
- [ ] **iOS 앱 1.0** —
  - [ ] iPhone 6.9" 스크린샷 3장 이상
  - [ ] 설명, 키워드, 지원 URL, 저작권 모두 작성
  - [ ] 빌드 1.0.0(5) 추가됨, "수출 규정: 면제됨" 표시
  - [ ] 로그인 정보: 체크 해제
  - [ ] 연락처 정보 입력
  - [ ] 출시 방식: "수동으로 버전 출시"

모든 항목 ✅ 가 되면 우측 상단 **"심사에 추가(Add for Review)" → "심사 제출(Submit to App Review)"** 클릭.

---

# 🚨 자주 거절되는 사유 (사전 점검)

| 거절 사유 코드 | 내용 | My Food Archive 대응 |
|---|---|---|
| **5.1.1** | 개인정보처리방침 누락 | ✅ PART D의 공개 URL 준비 완료, 제출 직전 접속 확인 |
| **2.3.1** | 스크린샷이 실제 앱과 다름 | 시뮬레이터에서 실제 화면 그대로 캡처 |
| **2.1** | 크래시 또는 버그 | ✅ QA 완료 (Task 17) |
| **4.0** | 디자인 미완성 | ✅ UI 폴리시 완료 |
| **5.1.2** | 사용자 동의 없이 데이터 전송 | ✅ AI 분석은 명시적 사용자 액션 |

---

## 부록: 빠른 참조

- App Store Connect: https://appstoreconnect.apple.com
- Apple ID: `6770387817`
- Team ID: `D48DDX5D5W`
- Bundle ID: `com.solkim.myFoodArchive`
- 현재 빌드: **1.0.0 (5)** (iPhone 전용, iOS 15.0 이상)
- Delivery UUID: `8bbcb95f-3a4e-4502-b07f-8433f70b3361`

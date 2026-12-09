# 물따라 바람따라 — 로그인 · 경비 · 사진 설정 (한 번만)

`index.html` 과 `upload.html` 은 **Google 계정 로그인 + 공유 Google Drive 폴더**로 동작합니다
(Camino 사이트의 올리기 페이지와 같은 방식). 아래 1–5단계를 한 번 해 두면 됩니다.

## 0. 어떻게 보호되나요?
- **페이지:** 로그인한 Google 계정의 이메일이 `USERS` 목록에 없으면 화면을 열지 않습니다.
- **Drive:** 사진·영수증·경비 기록은 모두 공유 폴더에 있고, 이 폴더를 **등록된 사람에게만** 공유합니다.
  누가 페이지 코드를 고쳐도, 폴더 공유를 받지 못한 계정은 파일을 읽을 수 없습니다.
- **Google 로그인 화면:** OAuth 동의 화면을 "테스트" 상태로 두고, 테스트 사용자로 등록된 사람만 로그인할 수 있게 합니다.

## 1. Google Cloud 프로젝트 만들기
1. https://console.cloud.google.com 에 benc…@gmail.com 으로 들어가기
2. 위쪽 프로젝트 선택 → **새 프로젝트** → 이름 `mulbaram-2027` → 만들기
3. 왼쪽 메뉴 **API 및 서비스 → 라이브러리** → `Google Drive API` 검색 → **사용**

## 2. OAuth 동의 화면
1. **API 및 서비스 → OAuth 동의 화면** (또는 "Google 인증 플랫폼")
2. 사용자 유형 **외부** → 앱 이름 `물따라 바람따라`, 지원 이메일 benc…@gmail.com
3. 게시 상태는 **테스트** 그대로 두기
4. **테스트 사용자**에 등록된 사람 이메일 추가:
   - jiny…@gmail.com (JY)
   - benc…@gmail.com (Lim팀)
   - asag…@naver.com (Hwang팀)
   - ches…@naver.com (Hwang팀)
   - ches…@gmail.com (Hwang팀)
   - a010…@gmail.com (Hwang팀, 황 OO Gmail 예비)
   (네이버 주소는 그 주소로 만든 Google 계정이 있어야 로그인됩니다)

## 3. OAuth 클라이언트 ID 만들기
1. **API 및 서비스 → 사용자 인증 정보 → 사용자 인증 정보 만들기 → OAuth 클라이언트 ID**
2. 애플리케이션 유형 **웹 애플리케이션**
3. **승인된 JavaScript 원본**에 사이트 주소 추가 (경로 없이):
   - `https://benchvue.github.io`
   - (PC에서 시험하려면) `http://localhost:8000`
4. 만들기 → 나온 **클라이언트 ID**(`xxxx.apps.googleusercontent.com`) 복사

## 4. 두 파일에 클라이언트 ID 넣기
`index.html` 과 `upload.html` 에서 `CLIENT_ID: ""` 를 찾아 따옴표 안에 붙여 넣기:

```js
CLIENT_ID: "1234567890-abcdefg.apps.googleusercontent.com",
```

두 파일 모두 같은 값이어야 합니다. 같은 사이트에서 열면 한쪽에서 로그인하면 다른 쪽도 로그인된 상태로 열립니다(약 1시간).

## 5. Drive 폴더 공유
폴더: https://drive.google.com/drive/folders/1p4wTyifHOO1L31-CBL-GYsKZVc2PAM9k
1. 폴더 오른쪽 클릭 → **공유**
2. 등록된 사람 이메일을 **편집자**로 추가 (올리기를 하려면 편집자여야 함)
3. "일반 액세스"는 **제한됨** (링크가 있는 모든 사용자 ✗)

페이지가 처음 경비를 저장할 때 폴더 안에 다음이 자동으로 생깁니다:
- `_expenses.json` — 경비 기록 (지우지 마세요)
- `receipts 영수증/` — 영수증 파일
- 폴더 바로 안의 사진 파일들이 여행 페이지 갤러리에 나옵니다.

## 6. 올리기
GitHub 저장소(예: `benchvue/canada2027`)에 `index.html`, `upload.html` 두 파일을 올리고 Pages 를 켜면 됩니다.
claude.ai 미리보기 화면에서는 Google 로그인이 막혀 있어 로그인 버튼이 동작하지 않습니다 — 실제 사이트에서 열어 주세요.

## 사람 추가 · 바꾸기
두 파일의 `USERS` 목록에 한 줄 추가 + 2단계 테스트 사용자 추가 + 5단계 폴더 공유, 세 곳을 함께 바꿉니다.

```js
"hwang@example.com": { team: "hw", name: "Hwang팀" },
```

## 예산 · 환율 바꾸기
`CATS` 의 `budget`(미국 달러)과 `CAD_USD`(1 캐나다 달러 = ? 미국 달러) 숫자를 고치면 됩니다. 두 파일 모두.

## 정산 방식
- 올릴 수 있는 경비는 **1/N 공동 경비만** (저장 전에 체크 필수)
- 팀 부담 = 전체 × 팀 인원 / 6 → Hwang 3/6 · Lim 2/6 · JY 1/6
- 차액 = 그 팀이 낸 돈 − 부담 (+ 받을 돈, − 낼 돈), 아래에 "누가 누구에게 얼마"가 자동으로 나옵니다.
- 자기가 올린 경비만 지울 수 있고, 지우면 영수증 파일은 Drive 휴지통으로 갑니다.

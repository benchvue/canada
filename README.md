# 물따라 바람따라 · 2027 캐나다 서부 여행

2027년 9월 11일–17일 · 캐나다 로키(캔모어 4박) · 밴쿠버(2박) · 빅토리아(당일)
Hwang팀 (3명, 한국) · Lim팀 (2명, 뉴어크) · JY (1명, 달라스)

사이트 주소: **https://benchvue.github.io/canada/**

---

## 페이지 목록

| 페이지 | 링크 | 설명 |
|---|---|---|
| 서부 여행 계획 (메인) | https://benchvue.github.io/canada/ | 여행 전체 안내. 오른쪽 아래 **☰ 목차** 버튼으로 원하는 곳으로 바로 이동 |
| 사진 · 경비 | https://benchvue.github.io/canada/upload.html | 등록된 사람만 로그인. 날짜별 사진 올리기, 1/N 공동 경비 올리기, 팀별 정산 |
| 로그인 방법 | https://benchvue.github.io/canada/login-help.html | upload.html에 처음 로그인하는 방법 (그림 6단계 · 안 될 때) |
| 네이버 메일로 Google 계정 만들기 | https://benchvue.github.io/canada/google-account.html | Gmail이 없는 분이 네이버 주소로 Google 계정을 만드는 방법 (휴대폰 화면 그림) |

---

## 1. 서부 여행 계획 · index.html

https://benchvue.github.io/canada/

- **개요 · 팀**: 일정 요약, 숙소, 팀별 출발지와 항공편
- **동선 지도**: 전체 경로 · 캘거리/로키 · 밴쿠버/빅토리아 지도
- **날짜별 일정**: 9/11–9/17 시간표 (9/15는 오전 비행기로 밴쿠버 점심)
- **숙박 정리**
  - 캔모어: **예약 완료** · 1606 Spring Creek Gate, Canmore · 9/11 16:00 체크인 → 9/15 11:00 체크아웃 · 집 구조 3D 그림 (방 · 문 · 목욕할 수 있는 곳)
  - 밴쿠버: 예약 전 (스위트 호텔 후보)
- **식사 계획**: 날짜별 식당 · 한국 식당(캘거리 4 · 밴쿠버 3) · 캘거리 캐나다 식당(스테이크 · 들소 · 푸틴 · 연어 · 버터 타르트)
- **항공편 · 배편**: 팀별 항공편, BC 페리
- **Air Canada 시간표**: 캘거리 ↔ 밴쿠버 편명 · 시간대 (2026년 9월 기준)
- **사전 예약 · 준비**: 체크리스트 (렌트카 SUV 8–9인승 등)
- 로그인 없이 누구나 볼 수 있어요. 사진과 경비는 여기서 보이지 않고 upload.html에서만 보여요.

## 2. 사진 · 경비 · upload.html

https://benchvue.github.io/canada/upload.html

- **Google 로그인**: 등록된 사람만 들어올 수 있어요 (아래 등록된 사람).
- **사진 탭**: D1 9/11 … D7 9/17 날짜별로 올리기 · 여러 장 · 동영상 · 자동으로 가볍게(WebP) · 내가 올린 사진만 지우기
- **경비 올리기 탭**: 6명이 똑같이 나누는 **1/N 공동 경비만** · 날짜 · 카테고리 · C$ 또는 US$ · 결제한 팀 · 영수증 사진
- **정산 탭**: 전체 사용액 · 팀별 낸 돈과 차액 · 누가 누구에게 얼마 보내면 되는지 · 카테고리별 사용 · 영수증 보기
- 금액 보기: C$ 또는 US$ (원화 ₩는 참고용 환산) · 환율은 최근 3개월 평균 (유럽중앙은행 기준)
- 저장 위치: Google Drive 폴더 (사진 day1–day7 폴더 · 영수증 폴더 · `_expenses.json`)

## 3. 로그인 방법 · login-help.html

https://benchvue.github.io/canada/login-help.html

1. 크롬에서 upload.html 열기 (카톡 안에서 열지 않기)
2. "Google 계정으로 로그인"
3. 등록된 계정 고르기
4. "확인하지 않은 앱" → 계속
5. **Google Drive 칸 체크** → 계속
6. 완료 화면 확인
- 안 될 때: 403 오류 · 등록되지 않은 계정 · Drive 권한 · 사진 안 보임 · 팝업 차단

## 4. 네이버 메일로 Google 계정 만들기 · google-account.html

https://benchvue.github.io/canada/google-account.html

- Gmail 없이 **네이버 주소로** Google 계정 만드는 10단계 (휴대폰 화면 그림)
- 핵심: "Gmail 주소 선택" 화면에서 **기존 이메일 주소 사용**을 누르기

---

## 등록된 사람 (upload.html)

| 이메일 | 팀 |
|---|---|
| benc…@gmail.com | Lim팀 (관리자) |
| jiny…@gmail.com | JY |
| a010…@gmail.com | Hwang팀 |
| ches…@gmail.com | Hwang팀 |
| asag…@naver.com | Hwang팀 (예비) |
| ches…@naver.com | Hwang팀 (예비) |

사람을 추가할 때는 세 곳 모두 넣어야 해요.

1. upload.html 안의 사용자 목록 (`USERS`)
2. Google Cloud → Google Auth Platform → Audience → **Test users**
3. Google Drive 사진 폴더 → Share → **Editor**

자세한 설정은 `SETUP.md`를 보세요.

---

## 파일

| 파일 | 내용 |
|---|---|
| `index.html` | 서부 여행 계획 (메인) |
| `upload.html` | 사진 · 경비 · 정산 (로그인 필요) |
| `login-help.html` | 로그인 방법 안내 |
| `google-account.html` | 네이버 메일로 Google 계정 만들기 |
| `SETUP.md` | Google 로그인 · Drive 설정 방법 (관리자용) |
| `README.md` | 이 문서 |

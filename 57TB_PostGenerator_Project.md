# 57TB Post Generator — Claude Code 작업 브리프

## 프로젝트 개요
57 Total Beauty (방콕 미용실 체인) 직원들이 SNS 게시물 이미지를 손쉽게 만들 수 있는 **웹 기반 포스트 생성기**

- 결과물: 1080×1080 PNG (Instagram/Facebook 최적화)
- 사용자: 직원 (비개발자), 태국 현지 스태프
- 현재 파일: `57tb-post-generator-v2.html` (단일 HTML 파일)

---

## 현재 구현 상태

### ✅ 완료된 기능
- 2장 사진 업로드 (메인 큰 사진 좌측 + 서브 작은 사진 우측)
- 드래그 앤 드롭 지원
- 실시간 미리보기 (스케일 자동 조정)
- 텍스트 입력: 서비스명, 디자이너명, 가격, 태그 문구, 하단 태국어 문구
- PNG 다운로드 (html2canvas 사용, 2x 해상도)
- 파일명 자동 생성: `57TB_서비스명_날짜.png`

### ❌ 미해결 문제
- **HEIC 파일 업로드 불가** ← 핵심 이슈
  - iPhone으로 찍은 사진 기본 포맷이 HEIC
  - `heic2any` 라이브러리 시도했으나 변환 실패
  - CDN 내장까지 해봤으나 최신 iPhone HEIC 코덱 미지원으로 오류
  - **권장 해결 방향**: Node.js 백엔드에서 `sharp` 라이브러리로 서버사이드 변환, 또는 WebAssembly 기반 HEIC 디코더 (`libheif-js`) 사용

---

## 디자인 스펙

### UI (컨트롤 패널)
57TB Rich Menu 디자인과 동일한 컨셉:
- 배경: `linear-gradient(145deg, #EDE8E2, #DFD9D1)`
- 카드: `rgba(255,255,255,0.72)` glassmorphism + `border-radius: 40px`
- 아이콘 컬러: `#5C5248`, stroke-width: `1.4px`
- 폰트: `Plus Jakarta Sans` (영어) + `Noto Sans Thai` (태국어)
- 텍스트: `#3A342E`
- 강조색 (rose gold): `#C4957A`

### 게시물 템플릿 (1080×1080)
타겟: 태국 여성 20~40대 / Korean beauty / Editorial 감성

- 배경: 크림 베이지 그라디언트 `#F5F0EA → #E2D9CE`
- 코너 장식: rose gold thin line
- 로고: Cormorant Garamond italic "57" + "Total Beauty"
- 서비스명: Cormorant Garamond italic 52px
- 디자이너: letter-spacing 5px, rose gold
- 사진 레이아웃:
  - 메인(1): `left:56px, top:284px, width:572px, height:660px, border-radius:24px`
  - 서브(2): `right:56px, top:284px, width:354px, height:416px, border-radius:20px`
- 가격 배지: 다크 rounded pill `#3A342E`, Cormorant 52px
- 하단 문구: Noto Sans Thai 18px, muted

---

## 기술 스택
- 순수 HTML/CSS/JS (단일 파일)
- `html2canvas 1.4.1` — PNG 캡처
- `heic2any 0.0.4` — HEIC 변환 시도 (현재 실패)
- Google Fonts: Cormorant Garamond, Plus Jakarta Sans, Noto Sans Thai

---

## Claude Code 작업 요청사항

### 1순위: HEIC 지원 해결
```
iPhone HEIC 파일을 브라우저에서 업로드했을 때 자동으로 JPG로 변환되어 표시되어야 함
옵션 A: libheif-js (WebAssembly) — 브라우저 전용
옵션 B: 간단한 Express 백엔드 + sharp 라이브러리로 서버사이드 변환 엔드포인트 추가
```

### 2순위: 기타 개선사항 (선택)
- 다운로드 시 html2canvas가 Google Fonts를 못 잡는 경우 폰트 내장 처리
- 모바일 반응형 (태블릿에서도 사용 가능하게)

---

## 파일 위치
현재 작업 파일: `57tb-post-generator-v2.html`
(다운로드 폴더에 있음)

---

## 참고: 게시물 샘플
원본 레퍼런스 이미지:
- 대리석 배경 + 골드 테두리 스타일 (기존 회사 게시물)
- 서비스명 리본 배너에 표시
- 사진 2장 + 가격 원형 배지

현재 버전은 이를 Korean editorial 감성으로 재해석한 디자인

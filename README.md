# 단러닝봇

강의자료를 올리고 시험범위를 말하면 AI가 **범위 요약본**과 **퀴즈**를 만들어 주는 챗봇이에요. 틀린 문제는 **오답노트**에 모이고, 결과는 **PDF로 저장**할 수 있어요.
2026 CTL Membership 역량 공모전 「AI로 바꾸는 단국 라이프」 개인 부문 출품작입니다.

## 폴더 구성
- `public/index.html` — 챗봇 화면 전체 (대화 흐름, 파일 읽기, 요약, 퀴즈, 오답노트, PDF 저장)
- `public/demo.js` — "예시로 체험하기"에 쓰는 연습용 노트 (행정학원론 3~5주차)
- `api/gemini.js` — Gemini API를 부르는 서버 함수. API 키는 서버에만 있고 브라우저에는 노출되지 않아요.
- `vercel.json`, `package.json` — Vercel 배포 설정

## 배포 방법 (무료, 약 15분)

### 1. Gemini API 키 받기
1. https://aistudio.google.com 에 Google 계정으로 로그인
2. 왼쪽 메뉴 **Get API key** → **Create API key** 클릭
3. 나온 키(AIza…로 시작)를 복사해 메모장에 잠깐 보관
   - 결제 카드를 등록하지 않으면 무료 등급이라 요금이 나가지 않아요.
   - 키는 비밀번호처럼 다루고, 코드나 GitHub에 직접 적지 마세요.

### 2. GitHub에 올리기
1. https://github.com 가입·로그인 → 오른쪽 위 **+** → **New repository**
2. 이름 `danlearningbot`, **Public** 또는 Private 아무거나 → **Create repository**
3. 새 저장소 화면의 **uploading an existing file** 링크 클릭
4. 압축을 푼 `danlearningbot` 폴더 **안의 내용물**(api, public 폴더와 README.md, package.json, vercel.json)을 한꺼번에 끌어다 놓기 → **Commit changes**
   - `api`와 `public` 폴더 구조가 그대로 올라갔는지 확인하세요.

### 3. Vercel로 배포하기
1. https://vercel.com → **Sign Up** → **Continue with GitHub** (Hobby 무료 요금제 선택)
2. **Add New… → Project** → 방금 만든 `danlearningbot` 저장소 **Import**
3. Framework Preset은 **Other** 그대로 두고, **Environment Variables**를 펼쳐서
   - Name: `GEMINI_API_KEY` / Value: 1단계에서 복사한 키 → **Add**
4. **Deploy** 클릭 → 1분쯤 뒤 `https://danlearningbot-xxxx.vercel.app` 주소가 나와요.
5. 주소 뒤에 `/api/gemini`를 붙여 열어 보세요. `"hasKey":true`가 보이면 키 설정이 된 거예요.

### 4. 확인
- 사이트에서 **예시로 체험하기** → "4주차부터 5주차까지" → 요약본 → 퀴즈까지 해 보세요.
- 내 강의자료 PDF 하나로도 해 보세요. (스캔 이미지로 된 PDF는 글자를 못 읽어요.)

## 문제 해결
- **"AI 키 설정에 문제가 있어요"**: Vercel 프로젝트 → Settings → Environment Variables에서 키 이름이 정확히 `GEMINI_API_KEY`인지 확인하고, Deployments에서 **Redeploy** 하세요.
- **"지금 AI 사용량이 많아요"**: 무료 등급 한도에 걸린 거예요. 1분 뒤 다시 하면 돼요.
- **모델을 바꾸고 싶을 때**: 환경변수 `GEMINI_MODEL`에 모델 이름을 쉼표로 적으면 앞에서부터 차례로 시도해요. (기본: gemini-3.6-flash, gemini-3.8-flash, gemini-3.5-flash-lite)
- 수정한 파일을 GitHub에 다시 올리면 Vercel이 자동으로 다시 배포해요.

## 개인정보·저작권
- 과목·요약본·오답노트는 **사용자 브라우저(localStorage)에만** 저장되고 서버에는 저장하지 않아요.
- 무료 Gemini API는 입력 내용이 Google 제품 개선에 쓰일 수 있어서, 화면에 개인정보를 올리지 말라는 안내를 넣었어요.
- 강의자료는 학생이 직접 내려받은 자료를 본인 공부용으로만 쓰도록 안내해요. 학교 포털 계정 정보는 받지 않아요.

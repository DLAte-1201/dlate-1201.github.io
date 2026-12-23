# ReSeorch.AI · 리서치에이아이

서경민 대표가 운영하는 개인사업자 리서치에이아이(ReSeorch.AI)의 업무와 공개 포트폴리오입니다. 명함의 업무명은 “AI Systems Evaluation & Analysis”입니다. 한국어 텍스트·오디오/TTS AI 평가 업무, 직접 판단한 공개 개인 사례, QA 경험과 개인 연구의 진행 상태를 소개합니다. 계약 업무와 개인 프로젝트, 기술 확인과 연구 결과를 구분합니다.

업무 연락: reseorchai@gmail.com · FAX 0504-469-5898. GitHub·LinkedIn은 대표자의 기존 공개 프로필입니다.

공개 주소: https://dlate-1201.github.io/

`assets/reseorch-ai-logo.png`는 사용자가 제공한 원본 R.AI 로고입니다. 헤더와 연락 영역에 사용하며 이미지의 색·글자·형태를 변경하지 않습니다. 명함 스캔과 QR은 포함하지 않습니다.

## 페이지 구성

| 경로 | 내용 |
| --- | --- |
| `/` | 소개, 평가 사례, 현재 평가 업무, 경력·학력, 개인 프로젝트와 연구 요약 |
| `/practice/` | 음성 비교·QA·작업 설계·한국어 문맥의 작업 과정과 단계별 설명 |
| `/experience/` | 업무 경력, 학력, 평가 역량·도구 및 프로젝트 활동 |
| `/work/` | 공개 평가·QA 기록, 독립 연구와 개인 개발 프로젝트 |
| `/work/ai-response-evaluation/` | 요청·AI 응답·당시 판단과 해석의 한계를 기록한 사례 |
| `/work/web-qa/` | 웹 QA·기초 회귀 테스트의 확인 범위와 한계 |
| `/research/` | 개인 연구 목록과 진행 상태 |
| `/research/nunchi/`, `/research/mirrorrun/`, `/research/goose/` | 연구 질문·기여·진행 기록·아직 없는 결과의 구분 |
| `/personal-development/` | 프로젝트 검토 기록과 메모 탐색·작업 상태 체험 |
| `/en/` | 영문 요약 |
| `/404.html` | 없는 페이지의 복귀 안내 |

연락처는 각 페이지 하단에 있습니다.

## 화면과 동작

- Corporate Minimal의 밝은 배경·slate 본문·파란 주요 동작을 사용합니다.
- 모바일에서는 소개·작업 사례·연구·문의 하단 탐색을, 넓은 화면에서는 상단 탐색을 제공합니다.
- 본문 바로가기, 키보드 초점, 직접 앵커 이동과 reduced motion을 고려했습니다. 기본 콘텐츠와 탐색은 JavaScript 없이도 읽을 수 있습니다.
- 합성 메모와 작업 상태 시연은 실제 개인 글·원장·고객 정보에 연결하지 않으며 새로고침하면 초기화됩니다.
- 연구 준비·인간 판단·기술 확인을 실증 결과나 모델의 일반 성능으로 확대하지 않습니다.

## 공개 파일과 개발 경계

이 저장소는 HTML과 `assets/`의 CSS·JavaScript·아이콘 등 정적 결과물을 제공합니다. 페이지별 `index.html`과 `404.html`을 사용하며, 현재 화면의 주 자산은 `assets/styles.css`, `assets/site.js`입니다. 루트의 `styles.css`, `script.js`는 보존된 이전 파일이며 현재 페이지의 주 자산이 아닙니다.

개발 소스와 빌드·검증 도구는 별도 작업본에서 관리합니다. 공개 파일 자체에는 서버 인증·DB·추적·외부 폰트/CDN 의존성을 추가하지 않았습니다. 화면 검증은 실제 기기·화면 낭독기 또는 전체 접근성 적합성의 인증과 다릅니다.

개발 작업본의 `pilot-dist`와 `public-dist`는 생성기 전용 출력입니다. 수동 `index.html`이나 다른 프로젝트를 이 안에 섞어 보존된다고 가정하면 안 됩니다. 현황판 등 별도 프로젝트는 승인된 하위 경로와 별도 자산 namespace 또는 별도 저장소를 사용하며, 포트폴리오 루트와 `/assets`를 덮어쓰지 않습니다.

## 작업 과정과 시각 원본

Voice AI Evaluation, Quality Assurance & Evidence, AI Systems & Orchestration, Korean Language & Context를 네 가지 작업 과정으로 소개합니다. 음성 평가와 QA는 업무 경험을 바탕으로 설명하고, 작업 구조와 한국어 맥락은 독립 프로젝트·연구로 구분합니다. 각 설명 블록의 캡션에서 자료의 성격을 확인할 수 있습니다. 파형은 음성 측정값이 아닌 합성 신호이며, 작업 데이터와 대화는 설명을 위해 작성했습니다.

장면은 정지 상태로 시작하며, 사용자가 단계 버튼을 누르면 설명이 바뀝니다. JavaScript 없이도 전체 과정과 판단 범위를 읽을 수 있습니다. 영상·음성 재생, 모델 호출, 영구 저장 기능은 없습니다. 프로젝트별 SVG는 공개 기록을 바탕으로 정리한 설명도입니다.

`assets/evidence.css`, `assets/evidence.js`, `assets/scene-*.svg`, `assets/project-*.svg`가 해당 화면을 구성합니다. 별도의 시각 소스 팩에는 단계별 가로·세로 SVG/PNG, 텍스트, JSON과 생성 코드가 있습니다. 사이트 루트에는 공개 정적 파일만 반영하며, 최종 push는 소유자가 담당합니다.

## T5 백엔드·빌드 도구

문의 Worker, OG 이미지 생성, AVIF/WebP 변환과 Cloudflare Web Analytics 빌드 후처리 도구는 [tools/site-addons/README.md](tools/site-addons/README.md)에 있습니다. 공개 정적 출력과 분리한 도구이며, 개발 작업본의 빌드 연결과 Cloudflare 실환경 검증은 아직 완료되지 않았습니다.

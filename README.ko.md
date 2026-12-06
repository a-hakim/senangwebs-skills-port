---
name: senangwebs
description: Entry-point skill for the SenangWebs family of 26 vanilla JavaScript UI libraries (senangwebs-animations through senangwebs-zero, globals SWA–SWZ, data-swa-* through data-swz-* attributes). Use it whenever you build with, debug, or change any senangwebs-* package. It tells you which library fits a task and links to that library's own SKILLS.md.
---

# SenangWebs Skills

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> 이 번역은 기계 번역의 도움을 받았습니다. [영문 README](README.md)를 기준으로 참고하세요. 코드 예제와 API 식별자는 원문 그대로 유지됩니다.

이것은 모든 SenangWebs 라이브러리의 주요 기술입니다. API 세부사항을 반복하지 않습니다. 올바른 라이브러리를 선택하는 데 도움이 되고, 그 라이브러리의 `SKILLS.md`로 보내죠.

<a id="how-to-use-this-skill"></a>
## 이 기술을 어떻게 활용할 수 있습니까?

1. **도서관을 찾아** 패키지 이름을 사용 (`senangwebs-*`), 세계 (`SWM`, `SWN`, ...), 속성 전두환 (`data-swm-*`), 또는 CSS 사전 (`swm-`). 만약 당신이 작업에서 시작한다면, [작업에 따라 선택](#choose-by-task).
2. **개막 `SKILLS.md`** 그 [카탈로그](#library-catalog). 필요한 기술만 넣으세요.
3. **그 기술을 따르세요.** 그 경우 [공동 컨벤션](#shared-conventions) 아래에서, 도서관의 `SKILLS.md` 이겼어

<a id="naming-scheme"></a>
## 명칭 체계

알파벳의 각 글자에는 하나의 라이브러리가 있으며, 각 프리픽스는 `sw` + 라이브러리 이름의 첫 글자입니다.

| 조각 | 패턴 | 예제 (모델) |
|---|---|---|
| 패키지 / 리포 | `senangwebs-<name>` | `senangwebs-modals` |
| 단명 / 글로벌 | `SW` + 첫 글자 | `SWM` |
| HTML 속성 | `data-sw<letter>-*` | `data-swm-btn` |
| CSS 클래스 | `sw<letter>-*` | `.swm-overlay` |
| DOM 이벤트 | `sw<letter>:<event>` | `swn:open`, `swe:tick`, `swf:change` |
| 디스트 파일 | `dist/sw<letter>.js`, `.min.js`, `.css` | `dist/swm.js` |

예외는 [Known quirks](#known-quirks)에 나열되어 있습니다.

<a id="library-catalog"></a>
## 도서관 카탈로그

각 **Skill** 셀은 GitHub에 있는 그 라이브러리의 `SKILLS.md`로 연결됩니다.

| 열쇠 | 도서관 | 진입 / 글로벌 | 사용해서 | 기술 |
|---|---|---|---|---|
| A | 애니메이션 | `SWA.init()` | 데이터 속성을 사용하여 볼 때 스크롤하는 요소를 애니메이션화 | [SKILLS.md](https://github.com/a-hakim/senangwebs-animations/blob/main/SKILLS.md) |
| B | 구매 | `SWB.refresh()` | WhatsApp 상점: 제품 카탈로그, 카트, 필터링, 여러 매장, 체크아웃 | [SKILLS.md](https://github.com/a-hakim/senangwebs-buy/blob/main/SKILLS.md) |
| C | 채봇 | `new SWC.SenangWebsChatbot()` | 오픈루터 호환 AI를 통해 키워드로 응답하는 웹 사이트 채팅봇 또는 둘 다 | [SKILLS.md](https://github.com/a-hakim/senangwebs-chatbot/blob/main/SKILLS.md) |
| D | 갑판 | `new SWD()` | HTML, Markdown 또는 JSON에서 슬라이드 프레젠테이션, 테마, 전환 및 수출 | [SKILLS.md](https://github.com/a-hakim/senangwebs-deck/blob/master/SKILLS.md) |
| E | 시대 | `new SWE()` | 날짜, 기간 시간 및 실시간 시계에 대한 하향 카운트 | [SKILLS.md](https://github.com/a-hakim/senangwebs-epoch/blob/main/SKILLS.md) |
| F | 프레임 | `new SWF()` | 만지기 쉬운 carousel/slider 자동 재생과 브레이크포인트 | [SKILLS.md](https://github.com/a-hakim/senangwebs-frame/blob/main/SKILLS.md) |
| G | 갤러리 | `new SWG()` | 캡션과 접근 가능한 이미지 라이트박스 keyboard/swipe 항해 | [SKILLS.md](https://github.com/a-hakim/senangwebs-gallery/blob/main/SKILLS.md) |
| H | 목동 | `new SWH()` | 요청에 따라 iframes에 페이지를 로드하고 열린 탭을 기억하는 탭 관리자 | [SKILLS.md](https://github.com/a-hakim/senangwebs-herd/blob/master/SKILLS.md) |
| I | 지표 | `new SWI()` | JSON에서 만들어진 검색 가능한 페이지화된 HTML 목록 | [SKILLS.md](https://github.com/a-hakim/senangwebs-index/blob/master/SKILLS.md) |
| J | Jot | `SWJ.init()` | 클릭하여 복사하는 버튼 copied/failed 피드백 | [SKILLS.md](https://github.com/a-hakim/senangwebs-jot/blob/main/SKILLS.md) |
| K | 오븐 | `new SWK()` | 3D 모델링 편집기 Three.js ( 모양, 변환, 수출 GLTF/GLB/STL) | [SKILLS.md](https://github.com/a-hakim/senangwebs-kiln/blob/master/SKILLS.md) |
| L | 로딩 | 오토인트만 | 전체 페이지 로딩 스크린 (스핀러, 펄스 또는 이미지) | [SKILLS.md](https://github.com/a-hakim/senangwebs_loading/blob/main/SKILLS.md) |
| M | 모달 | `SWM.createModal()` | 모달 대화 상자 (modal dialog) 는 자신의 내용으로 표시 또는 JS로 정의됩니다. | [SKILLS.md](https://github.com/a-hakim/senangwebs-modals/blob/main/SKILLS.md) |
| N | 통지 | `new SWN()` | 약속에 기반한 경고, 확인 및 요청 대화, 토스트 및 줄을 | [SKILLS.md](https://github.com/a-hakim/senangwebs-notices/blob/main/SKILLS.md) |
| O | 1개 | `new SWO()` | 임베디블 라이브 HTML/CSS/JS 샌드박스 프리뷰와 콘솔의 편집기 | [SKILLS.md](https://github.com/a-hakim/senangwebs-one/blob/master/SKILLS.md) |
| P | 사진 책상 | `new SWP()` | 레이어, 믹스 모드, 도구 및 필터로 브라우저 이미지 편집기 | [SKILLS.md](https://github.com/a-hakim/senangwebs-photobooth/blob/master/SKILLS.md) |
| Q | 퀴즈 | `SWQ.init()` | 5가지 질문 타입, 3가지 피드백 모드와 타이머로 퀴즈 | [SKILLS.md](https://github.com/a-hakim/senangwebs-quiz/blob/main/SKILLS.md) |
| R | 롤 | `new SWR()` | 스릴 또는 쇼트 스타일의 수직, 스위핑 가능한 미디어 피드 | [SKILLS.md](https://github.com/a-hakim/senangwebs-roll/blob/master/SKILLS.md) |
| S | 이야기 | `new SWS()` | 시각 소설: 장면, 캐릭터 및 타이핑 머신 대화 | [SKILLS.md](https://github.com/a-hakim/senangwebs-story/blob/master/SKILLS.md) |
| T | 투어 | `new SWT.Tour()` | 360° 가상 투어 (A-Frame), 그리고 비주얼 노 코드 편집기 | [SKILLS.md](https://github.com/a-hakim/senangwebs-tour/blob/master/SKILLS.md) |
| U | 발굴 | `new SWU()` | 원본과 동기화되는 JSON 플로우차트 시청자와 편집기 | [SKILLS.md](https://github.com/a-hakim/senangwebs-unfold/blob/master/SKILLS.md) |
| V | 구절 | `data-swv-player` (A 프레임 컴포넌트) | 3인 플레이어 컨트롤 A-Frame/WebXR 장면 | [SKILLS.md](https://github.com/a-hakim/senangwebs-verse/blob/main/SKILLS.md) |
| W | 화이트보드 | `SWW.init()` | 벡터 그리기 위한 디지털 화이트보드, 계층과 수출 | [SKILLS.md](https://github.com/a-hakim/senangwebs-whiteboard/blob/master/SKILLS.md) |
| X | 경험 | `new SWX()` | 그리드 기반 게임, 튜토리얼 및 소코반 스타일의 퍼즐 | [SKILLS.md](https://github.com/a-hakim/senangwebs-xperience/blob/master/SKILLS.md) |
| Y | 수익성 | `SWY.initBarChart()` … | 의존도 없는 바, 페이 및 라인 차트 | [SKILLS.md](https://github.com/a-hakim/senangwebs-yield/blob/main/SKILLS.md) |
| Z | 0 | `new SWZ()` | 단계별로 페이지의 일부를 강조하는 보드 워크러 | [SKILLS.md](https://github.com/a-hakim/senangwebs-zero/blob/master/SKILLS.md) |

<a id="extra-skill-files"></a>
### 추가 기술 파일

세네가브스 투어는 더 자세한 에이전트 가이드도 있습니다.

- [건축물 개요](https://github.com/a-hakim/senangwebs-tour/blob/master/.agent/skills/architecture.md): 어떻게 시청자가 (`SWT.Tour`) 와 편집자
- [Tour 제작 및 구성](https://github.com/a-hakim/senangwebs-tour/blob/master/.agent/skills/tour_creation.md): 투어의 JSON 형식
- [ 편집기 개발](https://github.com/a-hakim/senangwebs-tour/blob/master/.agent/skills/editor_development.md): 시각 편집기를 변경하거나 확장하는 방법

<a id="choose-by-task"></a>
## 작업에 따라 선택

| 네가... | 사용 |
|---|---|
| 자신의 마크업이나 컨텐츠를 보여주는 대화서 | **모달** (M) |
| `alert` / `confirm` / `prompt` 대체, 토스트 또는 기대되는 결과 | **통지** (N) |
| 페이지가 로드 될 때까지 유지되는 전체 페이지 로더 | **로딩** (L) |
| 스크롤을 하면서 움직이는 요소 | **애니메이션** (A) |
| 복사해서 클립보드 버튼 | **Jot** (J) |
| 자신의 UI의 단계적 보행 | **0** (Z). 이건 투어가 아니야 |
| 360°의 풍경 투어 | **투어** (T). 이건 제로 아냐 |
| 슬라이드의 수평 카루셀 | **프레임** (F) |
| 클릭하여 확대할 수 있는 이미지 라이트박스 | **갤러리** (G) |
| 전체 화면 수직 스라이프 피드 | **롤** (R) |
| 슬라이드 쇼 프레젠테이션 | **갑판** (D) |
| 상호작용적인 이야기와 분할된 대화 | **이야기** (S) |
| JSON에서 검색 가능한 페이지 목록 | **지표** (I) |
| 차트 | **수익성** (Y) |
| 그래프로 JSON 구조를 볼 수 있는 방법 또는 편집 | **발굴** (U) |
| 카운트다운, 타이머 또는 시계 | **시대** (E) |
| WhatsApp을 통해 체크 아웃하는 가게 | **구매** (B) |
| 스크립트 또는 인공지능 지원된 채팅 위젯 | **채봇** (C) |
| 퀴즈 또는 평가 | **퀴즈** (Q) |
| 한 껍데기 안에 있는 여러 페이지의 탭 | **목동** (H) |
| 라이브 코드 놀이터 | **1개** (O) |
| 이미지 편집 | **사진 책상** (P) |
| 자유 손으로 그린 그림, 다이어그램 또는 화이트보드 | **화이트보드** (W) |
| 3D 모델링 | **오븐** (K) |
| 걸을 수 있는 3D/WebXR 아바타르 | **구절** (V) |
| A 2D tile/grid 게임 또는 퍼즐 | **경험** (X) |

<a id="shared-conventions"></a>
## 공동 컨벤션

이 규칙은 각 도서관에 적용됩니다. 그 자체의 `SKILLS.md`가 다른 것을 명시하지 않는 한.

<a id="workflow"></a>
### 업무 흐름

- 각 라이브러리는 자신의 Git 저장소 (`github.com/a-hakim/senangwebs-<name>`) 이다. 작업, 명령어를 실행하고 그 저장소 안에서 한 번에 하나의 저장소로 참여합니다.
- 편집하기 전에 `README.md`, `package.json` 및 لمس할 소스 파일을 읽으십시오. 기존 스타일과 일치합니다. 도서관은 프레임워크를 사용하지 않습니다. 대부분 바닐라 JS로 쓰이고, 제로와 원은 타이프스크립트로 쓰인다.
- 기본 지부는 다릅니다: 일부 저장소는 `main`를 사용하고 다른 것들은 `master`을 사용합니다. GitHub 링크는 오른쪽 카탈로그 포인트에 있습니다.

<a id="compatibility"></a>
### 호환성

- 문서화 된 API를 후진 호환성 있게 유지하십시오: HTML 속성, 방법 서명, 수출 이름, 이벤트 이름, CSS 클래스 및 dist 파일 이름.
- 공공 API 또는 행동 변경이 되면 `README.md` 및 그 라이브러리의 `SKILLS.md`를 업데이트하고, 예를 복사- 붙여넣을 수 있도록 유지하십시오.

<a id="build-and-release"></a>
### 구축 및 방출

- `dist/`는 공개된 유물입니다. 소스 또는 CSS 변경 후 `npm run build`를 실행하십시오.
- 일부 라이브러리에는 패키지 체크도 있습니다. `check:package`, `verify:package`, `test:package` 또는 `npm pack --dry-run`. 입구점이나 `package.json`.
- 절대 자동으로 npm에 게시하지 마십시오.

<a id="testing"></a>
### 시험

- **단위 테스트를 실행하기 전에 물어보십시오** 이 세션에서 사용자가 이미 허용하지 않은 경우 여기에는 테스트를 호출하는 스크립트가 포함됩니다. `prepublishOnly`, `check` 또는 `release`. 모든 `SKILLS.md` 이 규칙으로 끝납니다.
- 라이브러리의 `SKILLS.md`의 **Validation** 섹션에서 명령을 실행하십시오.
- 브라우저에서 렌더링 라이브러리를 눈으로 확인하십시오. 왜냐하면 지나가는 빌드가 아무것도 그리는 것을 증명하지 않기 때문입니다.
  - 오븐 (WebGL 캔버스)
  - 광장과 화이트보드 (2D 캔버스)
  - 투어와 베이스 (A-프레임 장면)
  - 1 (iframe 미리보기 및 콘솔)
  - 롤 (비디오 재생 및 터치)

<a id="security"></a>
### 안전

- `createElement` / `textContent`를 사용하여 동적 DOM을 구축하고, 인라인 핸들러보다는 위임 청취자를 사용하십시오.
- HTML를 받아들이는 옵션 (`html: true`, `data-swm-content-mode="html"`, `data-swz-tour`, Jot 상태 속성, 등) 신뢰할 수 있는 콘텐츠만 가져오십시오. 단순 텍스트는 안전 기본입니다.
- 덱과 채봇은 DOMPurify로 HTML를 해제합니다. 그 자리를 지키세요.
- 사용자 데이터가 링크가 되는 `http`/`https` URL만 허용하십시오 (buy's `isSafeUrl()` 참조).
- 서버 (Chatbot) 에 실제 API 키를 보관하십시오.

<a id="lifecycle"></a>
### 생명주기

- 대부분의 라이브러리들은 `data-sw*` DOM에 있는 컨테이너가 준비됐습니다. 나중에 추가된 내용에 대해서는 `refresh()` / `init()` / `autoInit()` 페이지를 다시 스캔하기 위해서입니다.
- `destroy()`는 생성된 모든 청취자, 타이머, 관찰자, 애니메이션 프레임 및 WebGL 리소스를 제거해야 합니다. 라이브러리에서 문서화되는 경우, `destroy()`는 무력이며 그 후에 요소를 다시 초기화 할 수 있습니다.

<a id="shared-dependency"></a>
### 공유된 의존성

- 아이콘은 `@bookklik/senangstart-icons`에서 왔습니다. 구매 및 갤러리가 사용하는 몇 개의 아이콘을 자신의 소스로 복사하고, Kiln, One, Photobooth, Tour 및 Whiteboard는 패키지에 따라 달라집니다. 아이콘을 추가할 때 그 속성을 유지하세요.

<a id="known-quirks"></a>
## 잘 알려진 특이한 것들

이거 꺼내지 마 이들은 기록된 행동이고, 일부는 오래된 코드가 계속 작동하기 때문에 존재합니다.

- **경험** 그트 및 위치 속성을 `data-swx-cols`, `data-swx-rows`, `data-swx-unit`, `data-swx-position` 그리고 `data-swx-size` 1.0.4에서 나이가 많은 `data-swc-*` 철자 (Chatbot의 사전) 는 여전히 후진 호환성을 위해 읽습니다. 글쓰기 `data-swx-*` 새로운 마크업에 들어가서, 이전 `data-swc-*` 속성은 채봇에 속합니다.
- **화이트보드** 시작되는 `SWW.init()`. 작은 글자 Global `sww` 의 별명입니다 `SWW` 오래된 코드들을 위해 보관되었습니다.
- **0** 세계적 `SWZ` (건축자) 0.9.4부터 수출 `SWZ` 의 별명으로 `SenangWebsZero`. 오래된 이름 공간 글로벌 `swz` (`new swz.SenangWebsZero()`) 여전히 작동합니다. 이 파일은 `swz.umd.js`.
- **구매** 자동으로 하나의 공유된 인스턴스를 생성합니다. 1.4.1부터, `SWB` 세계적 (`SWB.refresh()`, `SWB.addToCart()`, ...), 그리고 `SWB.getInstance()`. 이 사건은 또한 `window.swb`, 너무 늙은 `window.swb.refresh()` 코드는 여전히 작동합니다.
- **Verse**는 A-Frame 컴포넌트 `data-swv-player`를 등록합니다. A-Freme 속성 합성법으로 구성되어 있으며 별도의 데이터 속성은 아닙니다.
- **투어** 그리고 **채봇** 이름 공간의 구성 요소를 사용: `SWT.Tour` 그리고 `SWC.SenangWebsChatbot`.

<a id="skillsmd-format"></a>
## SKILLS.md 형식

모든 도서관의 `SKILLS.md`는 동일한 레이아웃을 따르고 있습니다. 그래서 에이전트는 같은 정보를 같은 곳에서 찾을 수 있습니다.

1. **전면 물질** 정확히 `name` (`senangwebs-<name>`), `description` (한 문장) `version` (등해야 한다) `package.json`) 및 `package`.
2. **Title**: `# SenangWebs <Name> (SW<Letter>)`
3. **`## Quick Reference`**: 총알 `Purpose`, `Entry` (원소 → 출판된 파일) `Global`, `Types` (선언이 발송되는 경우에만) `Dependencies` (운영시간) 그리고 `Scripts` (모든 스크립트에서 `package.json`, 순서대로) 선택적 `Node.js (development)` 총알이 마지막으로 떨어집니다.
4. **`## Workflow`**: "보장소 뿌리에서 작업한다". 로컬 파일 경로를 포함하지 않습니다
5. **`## HTML Data Attributes`**: 도서관이 읽을 때만 `data-sw<letter>-*` 속성
6. **`## JavaScript API`**, `###` 메소드, 이벤트, 옵션 또는 라이프사이클 같은 부문
7. 선택적 라이브러리 특정 섹션, 예를 들어 제어 또는 데이터 모델, 여기에 배치.
8. **`## Focus Areas`**그럼 **`## Implementation Guidance`**.
9. **`## Validation`** 마지막: `bash` 명령 블록, 스크립트가 단위 테스트를 실행하는 메모 및 이 종료 라인:
   > 이 세션에서 이미 허용하지 않은 경우 스크립트를 포함한 단위 테스트를 실행하기 전에 사용자에게 문의하십시오.

<a id="maintaining-this-index"></a>
## 이 지수를 유지

라이브러리를 추가하거나 변경하거나 퇴직할 때:

1. 이 줄을 추가하거나 업데이트 [카탈로그](#library-catalog), 올바른 GitHub 분과와, [작업에 따라 선택](#choose-by-task).
2. 도서관에는 `SKILLS.md` 그 뿌리는 [SKILLS.md 형식](#skillsmd-format).
3. 각 라이브러리의 `SKILLS.md`에 버전 번호를 보관하세요. 여기가 아닙니다. 그래서 이 지수는 구석되지 않습니다.

<div align="center">

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=banner&utm_campaign=awesome-claude-opus-5.5-video-prompts"><img src="assets/banner.jpg" alt="Awesome Claude Opus 5.5 영상 프롬프트" width="100%"></a>

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey)](LICENSE)
[![Prompts](https://img.shields.io/badge/Prompts-167_cases-111111)](README_ko.md#menu)
[![Try Claude Opus 5.5 on APIKO](https://img.shields.io/badge/Try_Claude_Opus_5.5-on_APIKO-4F46E5)](https://apiko.app/ko/models/claude-opus-5-5?utm_source=github&utm_medium=badge&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=model_try)
[![Claude Opus 5.5 API docs](https://img.shields.io/badge/Claude_Opus_5.5-API_docs-111111)](https://apiko.app/docs/api-manual/text-series/claude?utm_source=github&utm_medium=badge&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=docs)

[![🇺🇸 English](https://img.shields.io/badge/%F0%9F%87%BA%F0%9F%87%B8_English-Default-4F46E5)](README.md)
[![🇨🇳 简体中文](https://img.shields.io/badge/%F0%9F%87%A8%F0%9F%87%B3_%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-%E6%9F%A5%E7%9C%8B-4F46E5)](README_zh-CN.md)
[![🇹🇼 繁體中文](https://img.shields.io/badge/%F0%9F%87%B9%F0%9F%87%BC_%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-%E6%9F%A5%E7%9C%8B-4F46E5)](README_zh-TW.md)
[![🇰🇷 한국어](https://img.shields.io/badge/%F0%9F%87%B0%F0%9F%87%B7_%ED%95%9C%EA%B5%AD%EC%96%B4-Current-111111)](README_ko.md)

</div>

# Awesome Claude Opus 5.5 영상 프롬프트

<a id="introduction"></a>
## 🌟 소개

**Claude Opus 5.5 영상 프롬프트 167개. HTML 한 파일부터 Remotion, Three.js, Blender까지 코드로 영상을 만드는 프롬프트와 제작 방법.**

Claude Opus 5.5 영상 프롬프트로 모델이 코드를 쓰고, 영상은 그 코드가 내 컴퓨터에서 렌더링합니다. 프롬프트를 복사하거나 제작 과정을 읽어 보세요. 결과 영상은 모두 GitHub에서 바로 재생됩니다.

검색과 필터는 [apiko.app/claude-opus-5-5-video-prompts](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=intro).

> [!NOTE]
> 프롬프트는 작성자가 올린 원문 그대로라 대부분 영어입니다. 제목과 설명은 저희가 썼습니다. 모든 예시에 작성자와 원본 게시물 링크를 달았습니다.

<a id="quick-start"></a>
## 🚀 빠른 시작

**브라우저에서:** 모든 예시에 **APIKO에서 실행** 링크가 있습니다. [apiko.app](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=quickstart&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=browser)에서 해당 예시가 열리며, **사용**을 누르면 프롬프트가 Claude Opus 5.5 플레이그라운드에 채워집니다.

**API로:** [APIKO API 키](https://apiko.app/ko/dashboard/apikeys?utm_source=github&utm_medium=quickstart&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=api_key)를 만든 뒤 프롬프트를 Messages API로 보냅니다. Claude가 코드를 돌려주면, 그 코드를 내 컴퓨터에서 실행해 영상을 만듭니다.

```bash
export APIKO_API_KEY="your_key_here"

curl -s https://api.apiko.app/v1/messages \
  -H "Authorization: Bearer $APIKO_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "Content-Type: application/json" \
  -d '{
  "model": "claude-opus-5-5",
  "max_tokens": 16000,
  "messages": [{
    "role": "user",
    "content": "Write one self-contained index.html that animates a paper boat crossing a lake at sunrise for 10 seconds at 1920x1080, plus the Playwright and FFmpeg commands that render it to boat.mp4."
  }]
}' | python3 -c 'import json,sys; print("".join(b.get("text","") for b in json.load(sys.stdin)["content"]))'
```

엔드포인트: `POST https://api.apiko.app/v1/messages` (프롬프트 전송)

<a id="how-to-write"></a>
## ✍️ Claude Opus 5.5 영상 프롬프트 쓰는 법

Claude가 내놓는 것은 영상이 아니라 코드입니다. 코드를 실행하면 렌더러가 프레임을 캡처하고 FFmpeg이 이어 붙입니다. 먼저 경로를 고르고 프롬프트에 이름을 적으세요.

- **HTML 한 파일, 헤드리스 브라우저, FFmpeg** · `HTML 한 파일 + seek(t) + 헤드리스 브라우저 + FFmpeg + 크기, 프레임레이트, 길이` — 이 카드들에서 가장 흔한 경로입니다. 모든 스타일을 시간으로 계산하는 index.html 하나를 Playwright 같은 헤드리스 브라우저로 프레임별 렌더링하고 FFmpeg으로 합칩니다. Canvas, CSS, SVG 애니메이션에 잘 맞습니다.
- **Remotion 또는 HyperFrames** · `프레임워크 이름 + 길이 + 대본 + 브랜드 색 + 프로젝트 폴더나 주소` — React 기반 영상 프로젝트를 원하면 Remotion이나 HyperFrames를 적어야 합니다. 안 적으면 모델은 의존성 없는 HTML을 고릅니다. 여러 카드가 주소나 프로젝트 폴더를 알려 주고 자료는 모델이 직접 가져오게 합니다.
- **Three.js와 셰이더** · `장면 + 카메라 + 색감 + 소리의 출처 + 프레임을 얻는 방식` — 3D 앱 없이 입체감을 내려고 Three.js나 WebGL 셰이더를 요청하고, 모든 픽셀을 코드로 계산합니다. 실시간 녹화인지 오프라인 프레임 렌더링인지 밝히세요.
- **Blender Python** · `주제 + 자료 먼저 + 재사용 생성기 + 렌더 길이` — Blender 카드는 모델이 자료나 생성기를 먼저 만들고, Blender Python으로 장면을 조립해 짧은 샷을 렌더링하게 합니다. 로컬에 Blender가 필요합니다.
- **매번 적어야 할 것** · `길이 + 해상도 + 프레임레이트 + 프레임워크 + 내가 줄 에셋` — 길이와 크기를 적은 카드는 그 길이로 나왔고, 안 적은 강의는 스스로 7.6분으로 짰습니다. 사진, 음악, 클립 등 내가 줄 에셋을 밝히고 프롬프트가 먼저 요청하게 하세요.

**Claude Opus 5.5 예시가 보여 주는 것**

- **한 줄 프롬프트는 환경 점검용** 15초 쇼릴 문장은 수천 번 실행되어 결과가 서로 닮았습니다. 렌더링 환경이 도는지 확인하는 데 쓰고, 그다음 내 아이디어를 쓰세요.
- **형용사보다 금지 목록과 주의점** 가장 긴 프롬프트들은 하지 말 것을 나열합니다. 튀는 이징, 글로우, CSS 트랜지션, 납작해지는 3D 플립 등이며, 각 금지는 실패한 렌더링에서 나왔습니다.
- **전체 렌더 전에 한 프레임 확인** 비트 싱크 템플릿은 긴 렌더링 전에 비트마다 한 프레임이나 여러 프레임을 점검해, 문제가 있을 때 몇 시간을 아낍니다.
- **긴 영상은 층으로 쌓기** 5분 이상 카드는 내레이션 박자, 샷 타이밍, 소리 순으로 계획하고 에이전트나 검토 라운드를 씁니다. 캐릭터 애니메이션은 몇 번 더 고쳐야 했습니다.
- **음악과 초상 권리 확인** 라이선스나 로열티 프리 곡을 쓴 카드는 그렇게 밝혀 둡니다. 일부 카드는 남의 노래나 팬 오마주를 쓰므로, 재사용 전에 표기를 읽으세요.
- **방법 카드는 프롬프트가 아닌 설명** 제작자가 프롬프트를 공개하지 않은 경우 카드는 도구 구성을 우리 말로 설명하고, 바꿔 쓸 수 있는 시작 문장으로 끝납니다.

<a id="menu"></a>
## 📑 목차

- [✨ 모션 그래픽](#motion-graphics) (38)
  - [한 줄로 만든 15초 모션 디자이너 쇼릴](#motion-graphics-01)
  - [기법을 하나씩 짚은 쇼릴 브리프](#motion-graphics-02)
  - [도형 하나가 UI 열두 가지로 변하는 영상](#motion-graphics-03)
  - [리퀴드 글래스 키노트풍 런칭 필름](#motion-graphics-04)
  - [비트에 맞춰 자르는 미니멀 제품 런칭](#motion-graphics-05)
  - [모바일 게임 보상 연출을 진짜 3D로](#motion-graphics-06)
  - [순수 Canvas로 그린 픽셀 마법사](#motion-graphics-07)
  - [UI 변형 템플릿의 컬러풀 리믹스](#motion-graphics-08)
  - [로파이 루프용 픽셀 아트 파리 야경 디오라마](#motion-graphics-09)
  - [방금 한 작업을 마우스 움직임까지 영상으로 재현](#motion-graphics-10)
  - [빈칸 채우기식 24초 브랜드 쇼릴 템플릿](#motion-graphics-11)
  - [20초 사이키델릭·최면 콘셉트 쇼릴](#motion-graphics-12)
  - [에이전시 지원자 콘셉트 15초 쇼릴](#motion-graphics-13)
  - [피날레 다시 보기가 되는 빛 입자 불꽃놀이 쇼](#motion-graphics-14)
  - [모서리 프레임·텍스트를 금지한 10초 자기소개 모션](#motion-graphics-15)
  - [시간 제한을 뺀 '대표작급' 이력서 쇼릴](#motion-graphics-17)
  - [꿈의 직장을 겨냥한 15초 포트폴리오 하이라이트](#motion-graphics-18)
  - ['Adobe가 만든 것 같은' 미래지향적 디테일 추가 요청](#motion-graphics-19)
  - [세로 모드로 바꾼 15초 이력서 쇼릴](#motion-graphics-20)
  - [추가 제약 없는 기본형 15초 이력서 쇼릴](#motion-graphics-21)
  - [Blender MCP 동화 주인공 파트별 모델링](#motion-graphics-22)
  - [애플 1984 오마주 Opus 5.5 코드 광고](#motion-graphics-23)
  - [RedSeed AI 1:1 포트폴리오 모션 쇼릴](#motion-graphics-24)
  - [제품 지식 기반 Flexprice 15초 쇼릴](#motion-graphics-25)
  - [원샷 AIsa 15초 브랜드 모션 그래픽](#motion-graphics-26)
  - [자기 검수 루프 프로 디자이너 포트폴리오](#motion-graphics-27)
  - [기획서 없이 만든 픽셀 아트 1:1 카드 게임](#motion-graphics-28)
  - [Nohands Labs 15초 하이엔드 모션 쇼케이스](#motion-graphics-29)
  - [실제 제품 수치 기반 AllInvestView 모션 영상](#motion-graphics-30)
  - [가이드 없는 45초 자유 주제 모션 쇼오프](#motion-graphics-31)
  - [감성 서사 중심 4:5 앱 프로모션 영상](#motion-graphics-32)
  - [보랏빛 하늘 발광 외계 지형](#motion-graphics-41)
  - [단일 HTML 타워 디펜스](#motion-graphics-44)
  - [거실 TV용 싱가포르 날씨 대시보드](#motion-graphics-46)
  - [Screen Studio 프로 크리에이터 재편집](#motion-graphics-48)
  - [농장·해변 순환 철도 루프 시퀀스](#motion-graphics-53)
  - [25초 우주 스케일과 인간의 미소함 영상](#motion-graphics-55)
  - [밤 도시를 가르는 종이비행기 비행](#motion-graphics-58)
- [🚀 제품 런칭](#product-launch) (33)
  - [한 줄로 만든 추론 스타트업 런칭 영상](#product-launch-01)
  - [HyperFrames로 만드는 3단계 홍보 영상](#product-launch-02)
  - [재사용하는 30초 비즈니스 설명 템플릿](#product-launch-03)
  - [아랍어 세로형 코딩 튜터 앱 홍보 영상](#product-launch-04)
  - [웹사이트만 보고 만든 Kotlin 홍보 영상](#product-launch-05)
  - [직접 설계한 DIN 레일 케이스 홍보 애니메이션](#product-launch-06)
  - [Remotion으로 만든 Notion 기능 트레일러](#product-launch-07)
  - [20분 안에 만든 앱 런칭 영상](#product-launch-08)
  - [프롬프트 두 개로 만든 Cosmos 홍보 영상](#product-launch-09)
  - [UX 설계 결정을 설명하는 애니메이션](#product-launch-10)
  - [쇼릴 스타일 40초 Distilbook 홍보 영상](#product-launch-11)
  - [웹 자산을 긁어 만든 SaaS 런칭 영상](#product-launch-12)
  - [조각이 모여 완성되는 TypingMind 로고 리빌](#product-launch-13)
  - [코드베이스를 통째로 읽고 만든 Wrapscribe 홍보 영상](#product-launch-14)
  - [Kody 30초 홍보: 리서치부터 Dropbox 업로드까지](#product-launch-15)
  - [사운드를 갖춘 세로형 Lightspark 홍보 쇼츠](#product-launch-16)
  - [웹사이트 링크만 넘겨 만든 Presentify 런칭 영상](#product-launch-17)
  - [XML 구조화 120 BPM 단일 도형 UI 모핑 템플릿](#product-launch-18)
  - [Git 브랜치 에셋으로 만든 Lovelee 아기돼지 9:16 티저](#product-launch-19)
  - [캐릭터에서 지구돋이까지 끊김 없이 변형되는 28초 의식의 흐름](#product-launch-20)
  - [내 로고와 X 배너로 만든 15초 계정 홍보 영상](#product-launch-21)
  - [월 방문자 100만 달성 MotionSites AI 런칭 영상](#product-launch-22)
  - [끊김 없는 2D UI 모핑 런치 필름](#product-launch-23)
  - [원샷 4K 제품 홍보 영상 Stuff](#product-launch-24)
  - [아카이브 필름·3D 버튼 브랜드 필름](#product-launch-25)
  - [20초 초고속 SaaS 런치 영상](#product-launch-26)
  - [오픈소스 브라우저 스킬 README 히어로 영상](#product-launch-27)
  - [30초 고몰입 제품 설명 모션 템플릿](#product-launch-28)
  - [브랜드 컨텍스트를 입힌 Quetzal SaaS 쇼릴](#product-launch-29)
  - [웹 동작 분석 기반 76초 Remotion 제품 쇼케이스](#product-launch-30)
  - [100% 코드 합성 2분 AI 역사 다큐 예고편](#product-launch-31)
  - [/brag 스킬로 1시간 만에 뽑은 81초 제품 데모](#product-launch-32)
  - [120 BPM GLSL AI 오브 UI 모핑 컨셉](#product-launch-33)
- [🧑‍🏫 설명 영상](#explainer) (25)
  - [Manim 미분 강의와 edge-tts 내레이션](#explainer-01)
  - [12분짜리 Transformer 해설 영상](#explainer-02)
  - [프레임 렌더링으로 만든 중국 문명사 대서사](#explainer-03)
  - [서로 다른 아홉 화풍으로 설명하는 재귀](#explainer-04)
  - [사진 한 장으로 만든 네그로니 레시피 영상](#explainer-05)
  - [분해해 볼 수 있는 래프터 3 로켓 엔진](#explainer-06)
  - [종이 오리기풍 쌍둥이 역설, Canvas 1395프레임](#explainer-07)
  - [3Blue1Brown 스타일 오토인코더 해설](#explainer-08)
  - [코드만으로 만든 3분짜리 AI 역사](#explainer-09)
  - [에이전트가 밤새 다듬은 블랙홀 렌즈 실험실](#explainer-10)
  - [인물 영상을 우하단 PIP + 라인아트 B-roll 세로 쇼츠로](#explainer-13)
  - [LLM 입력·출력 컨텍스트 창 작동 원리 애니메이션](#explainer-14)
  - [터미널에서 액션 촬영장으로 이어지는 기능 설명](#explainer-15)
  - [Magnific + Seedance로 만든 30초 도둑 추격 단편](#explainer-16)
  - [색상환 중앙을 통과하며 설명하는 8가지 배색 원리](#explainer-17)
  - [화이트 러시안 칵테일 레시피 30초 모션 그래픽](#explainer-18)
  - [스페인어 세 마디로 만든 SEO vs GEO 설명 영상](#explainer-19)
  - [Lemo-Opuscar 영상 스킬을 설명하는 화이트보드 튜토리얼](#explainer-20)
  - [실제 랜덤 워크를 시뮬레이션한 60초 광자 여행 해설](#explainer-21)
  - [토크 영상 빈틈을 메우는 HyperFrames 풀스크린 인서트 35~50개](#explainer-22)
  - [Figma 디자인 기반 3D 물리 배지 잠금 해제](#explainer-23)
  - [가이드 없이 뽑은 15초 원샷 모션 쇼릴](#explainer-24)
  - [절차적 생성 우주 식민지 물리 게임](#explainer-25)
  - [시간 함수 기반 무결점 루프 모션 디자인](#explainer-26)
  - [첫 방문자를 위한 54초 원샷 웹사이트 설명 영상](#explainer-27)
- [🗂️ 스토리보드에서 영상으로](#storyboard-to-video) (4)
  - [빈티지 콜라주 세계를 통과하는 무한 줌](#storyboard-to-video-01)
  - [Krea MCP로 10분 만에 만든 단편](#storyboard-to-video-02)
  - [일본어 세로 리뷰 쇼츠: 도해, 음성, 오프닝](#storyboard-to-video-03)
  - [두 시간 만에 만든 8스테이지 공성 게임과 예고편](#storyboard-to-video-04)
- [🎵 뮤직비디오](#music-video) (18)
  - ["Claude Pop" 뮤직비디오: 12시간 자율 실행](#music-video-01)
  - [C/C++와 OpenGL로 만든 90년대 데모씬](#music-video-02)
  - [p5.brush와 병렬 에이전트로 그린 뮤직비디오](#music-video-03)
  - [같은 브리프를 Midjourney와 무드보드로 다시](#music-video-04)
  - ["Stroke of a Pen" 에이전트 세로 MV](#music-video-05)
  - [p5.brush로 그린 추석 종이 콜라주 애니메이션](#music-video-06)
  - [이력서용 쇼릴 한 줄 프롬프트 (결과물 32초)](#music-video-07)
  - [120 BPM 스트리트 포스터 키네틱 범퍼](#music-video-08)
  - [15초 일본어 키네틱 타이포그래피 MV](#music-video-09)
  - [20쪽 3D 스케치북과 코드 합성 펠트 피아노](#music-video-10)
  - [신스 없이 오리지널 피아노 곡을 얹은 90초 쇼릴](#music-video-12)
  - [NumPy 비트 분석과 컨택트 시트 검수를 거치는 흑백 UI 모핑](#music-video-15)
  - ['야상곡': 석조 고가교를 달리는 하이랜드 야간 열차](#music-video-16)
  - [귀여운 캐릭터로 푸는 40초 Remotion LLM 원리 영상](#music-video-17)
  - [K-pop 리듬에 AI 밈과 Seedance 2.5를 엮은 20초 스토리 MV](#music-video-18)
  - [오펜하이머풍 자작곡 Distilbook 쇼릴](#music-video-19)
  - [자작곡 비트 싱크 myfolio.so 인트로](#music-video-20)
  - [102초 Remotion 데브렐 포트폴리오 쇼릴](#music-video-21)
- [🎞️ 단편 영화](#short-film) (17)
  - [미국 250년을 담은 2분짜리 샌드 애니메이션](#short-film-01)
  - [직접 만든 GPU 레이마처의 자전거 타는 펠리컨](#short-film-02)
  - [추석 밤의 등왕각, 셰이더 하나로 그린 영상](#short-film-03)
  - [Three.js로 재현한 붉은 돼지풍 석양 공중전](#short-film-04)
  - [아우스터리츠 1805: 코드로 만든 5분 영화](#short-film-05)
  - [로우폴리 3D로 다시 쓴 "노산도사"](#short-film-06)
  - [순수 Canvas 160x90 픽셀 우주 러너](#short-film-07)
  - [최대 15개 에이전트로 만든 유성 2D 단편 애니메이션](#short-film-08)
  - [AI 자신을 주인공으로 한 영화 오프닝 크레딧](#short-film-09)
  - [저비용 숏드라마 기획부터 컷편집 1:1 코칭까지](#short-film-10)
  - [그랜드 부다페스트 호텔풍 기차 창밖 사계절](#short-film-11)
  - [59초 선화 애니메이션으로 훑는 인도네시아 81년사](#short-film-12)
  - [순수 HTML·CSS·JS만으로 60초짜리 풍경 애니메이션](#short-film-13)
  - [순수 Canvas로 빚은 28초 파스텔 찢은 종이 콜라주](#short-film-15)
  - [집이란 무엇인가를 묻는 세로형 종이 그림자극](#short-film-16)
  - [대사 없는 JS 단편: 소녀만 AI에게 '뭘 좋아해?'라고 묻는다](#short-film-17)
  - [대사 없이 소리로 절반을 말하는 45초 무성 단편](#short-film-18)
- [🧊 3D와 Blender](#3d-blender) (18)
  - [1906년 지진 전날의 샌프란시스코 마켓 스트리트](#3d-blender-01)
  - [같은 절차적 Blender 장면 비교 테스트](#3d-blender-02)
  - [GPU 유체 시뮬레이션 모닥불, 40번의 자기 검토](#3d-blender-04)
  - [15분 만에 만든 풍차: 모델링, 리깅, 애니메이션](#3d-blender-06)
  - ['비 내리는 역': Python + FFmpeg 2.5D 애니메이션](#3d-blender-08)
  - [쿵푸팬더 수련 몽타주풍 마스코트 성장기](#3d-blender-10)
  - [수천 개 발광 입자로 그린 산타모니카 해변의 하루](#3d-blender-11)
  - [Three.js 단일 HTML로 재현한 게임 메인 메뉴 3D 배경](#3d-blender-13)
  - [Three.js 단일 HTML로 세운 중세 왕국 3D 성채](#3d-blender-14)
  - [Three.js 단일 HTML 복셀 축구 드리블·골 장면](#3d-blender-15)
  - [Blender로 만든 힌덴부르크 비행선과 사고 재현 90초](#3d-blender-16)
  - [에셋 없는 블렌더 파이썬 폭풍우 등대](#3d-blender-17)
  - [Three.js 붉은 돼지 석양 해상 공중전](#3d-blender-18)
  - [반 고흐 별이 빛나는 밤 고양이 찾기 3D 게임](#3d-blender-19)
  - [거꾸로 매달린 시적 Three.js 스노우글로브](#3d-blender-20)
  - [Three.js 황혼의 복셀 절벽 도시 충칭](#3d-blender-21)
  - [200KB 달빛 운하 검은 고양이 3D 게임 CatWalk](#3d-blender-22)
  - [극사실 3D 초현실 루브 골드버그 장치](#3d-blender-25)
- [✂️ 영상 편집](#video-editing) (14)
  - [원본 토킹헤드 영상을 경쾌하게 편집](#video-editing-01)
  - [Opus가 After Effects를 조작한 후반 작업](#video-editing-02)
  - [유튜브 영상 한 편을 통째로 편집](#video-editing-03)
  - [Opus 5.5가 다시 편집한 Grok 댄스 영상](#video-editing-04)
  - [Opus가 직접 게임을 하고 하이라이트를 편집](#video-editing-05)
  - [강체 11만 개 WebGPU 물리 솔버 데모 릴](#video-editing-06)
  - [구성을 짚어 준 15초 이력서 쇼릴](#video-editing-08)
  - [Open Edit로 공백과 추임새를 털어낸 숏폼 편집](#video-editing-09)
  - [코드로 그린 마스코트 콜롬비아 일주 몽타주](#video-editing-10)
  - [추석 숏폼을 편집하는 마스코트 원테이크 영상](#video-editing-11)
  - [Playwright + FFmpeg 시간 기반 HTML 렌더링 파이프라인](#video-editing-12)
  - [코드로 만든 90초 LLM 연구 발전사 몽타주](#video-editing-14)
  - [느린 페이드를 금지한 Playwright + FFmpeg 직행 쇼릴](#video-editing-15)
  - [코드로 그리는 올드스쿨 카툰 스토리 엔진](#video-editing-16)
- [❓ 자주 묻는 질문](#faq)
- [🔗 관련 링크](#related)

<a id="motion-graphics"></a>
## ✨ 모션 그래픽

> 쇼릴, UI 변형, 런칭 필름을 HTML, Canvas, 셰이더로 프레임마다 그립니다. · 38개

<a id="motion-graphics-01"></a>
### 1. 한 줄로 만든 15초 모션 디자이너 쇼릴

작성자 [@stephanlivera](https://x.com/stephanlivera) · 15초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-01#motion-graphics-01)** · [원본 게시물](https://x.com/stephanlivera/status/2103315922098470926)

max 단계에서 한 문장만 쓴 프롬프트로, 아이디어보다 렌더링 환경이 도는지 확인하는 용도입니다.

https://github.com/user-attachments/assets/4fa680de-c11d-444d-adba-ba7b3d083de2

**프롬프트:**

```text
make a dynamic 15-second motion graphics video that shows what an incredible motion designer you are, like it's your showreel for a résumé. go all out.
```

<a id="motion-graphics-02"></a>
### 2. 기법을 하나씩 짚은 쇼릴 브리프

작성자 [@lukasersil](https://x.com/lukasersil) · 15초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-02#motion-graphics-02)** · [원본 게시물](https://x.com/lukasersil/status/2103742861971726495)

타이포, 파티클, 마스킹, 유체를 나열해 15초 안에 2D, 3D, 셰이더가 함께 나오게 합니다.

https://github.com/user-attachments/assets/6350570e-d7cf-4ce7-86f4-aa27c9d40cbb

**프롬프트:**

```text
Create a bold, dynamic 15-second motion graphics showreel that feels like the ultimate portfolio piece of an exceptionally talented motion designer. Showcase a wide range of advanced techniques: kinetic typography, smooth transitions, 2D and 3D animation, abstract geometry, fluid simulations, particles, distortion, creative masking, compositing, lighting, depth, and seamless camera movement. Keep the pacing fast, confident, and visually surprising, with every shot transitioning naturally into the next. Make it feel meticulously art-directed rather than like a random collection of effects. Push the creativity, polish, timing, and visual impact as far as possible. This should feel like the opening reel that gets a motion designer hired.
```

<a id="motion-graphics-03"></a>
### 3. 도형 하나가 UI 열두 가지로 변하는 영상

작성자 [@twoclipping](https://x.com/twoclipping) · 14초 · 1:1 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-03#motion-graphics-03)** · [원본 게시물](https://x.com/twoclipping/status/2103273003555402193)

비트를 먼저 정하고 흔한 연출을 금지한 뒤, 시간 기반 seek(t)와 스프링, 루프 구조를 적었습니다.

https://github.com/user-attachments/assets/b411c3df-917a-4fbe-8531-eb0ae334998e

**프롬프트:**

```text
<inputs>
Ask me for: 8 to 12 UI states I want the shape to become (e.g. button, loader, player, slider, toggle, tabs, chart, command palette, toast), pure black and white or one accent color, and a royalty-free song around 120 BPM (e.g. Mixkit, free for commercial use).
</inputs>
<direction>
Dribbble-level UI motion. One shape, never cut: every state is the same element morphing its size, radius and color while its content swaps with a short blur. A cursor drives every change with real clicks and drags. Light warm-gray canvas, black and white components, one clean UI font (Geist). Springs everywhere, a tiny overshoot at most. The camera zooms so each state fills the frame. The last frame is the first frame, so it loops.
Banned: bouncy easing, particle bursts, glows, gradients on UI chrome, mismatched icon strokes, dead time, anything that looks like a template.
</direction>
<structure>
120 BPM, 7 bars, something happens on every beat.
Button → loader → check → dynamic island → music player with a play/pause morph → scrub the progress bar → it becomes a volume slider that stretches when dragged past max → a toggle flips on the beat → the knob becomes a liquid tab indicator → the tabs open into a chart that draws itself, with a tooltip on hover → it collapses into ⌘K → type to filter → enter → toast → back to the button.
</structure>
<build>
1. One HTML file, square 1440x1440. Every style is computed from time inside seek(t): no CSS transitions, no timers, no state carried between frames.
2. Springs are closed-form step responses. A value that changes target many times is the sum of one spring per change, so it stays a pure function of time.
3. The tab indicator's two edges ride different springs, so the leading edge stretches ahead of the trailing one. Same trick for the toggle knob.
4. Drags are direct manipulation: while the cursor is held, the value is computed from its position. On release it springs back from wherever it was.
5. Analyze the song with numpy for the beat grid and start on a downbeat. Place every UI sound by its measured peak.
6. Render with Playwright: 4 subframes per frame, blended with ffmpeg tmix for motion blur at 60fps.
7. Render one frame per beat before the full render. Fix anything off the grid, cramped or hard to read.
</build>
<gotchas>
Never put will-change on anything the camera scales or the text renders blurry. Text that swaps inside a morphing container needs its own enter and exit timing or it overlaps. Make the last frame identical to the first, cursor position and speed included, or the loop stutters.
</gotchas>
<start>
Ask me for the inputs, then show me the state list on the beat grid before you write any code.
</start>
```

<a id="motion-graphics-04"></a>
### 4. 리퀴드 글래스 키노트풍 런칭 필름

작성자 [@twoclipping](https://x.com/twoclipping) · 29초 · 1:1 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-04#motion-graphics-04)** · [원본 게시물](https://x.com/twoclipping/status/2103835273813496100)

5천 자 넘는 연출서가 사진과 음악을 먼저 요청하고, 원테이크와 측정된 효과음 싱크를 고정합니다.

https://github.com/user-attachments/assets/e7bde3a8-cfea-4093-9763-8269b63eb47a

**프롬프트:**

```text
<inputs>
Ask me for: a one-word brand name for the wordmark (a verb works best), 9 to 12 high-res photos, a royalty-free song around 120 BPM with a drop and a quiet breakdown (Mixkit, free for commercial use), and a free stock clip of a plain wall with moving plant shadows (Pexels).
</inputs>
<direction>
An Apple-keynote launch film, 2D only, one continuous take. Every scene is made out of the previous one: nothing fades, blurs or cuts. Objects change shape instead: text rises out of a mask line, icons pop from zero on a spring, bars draw across, pages push, and a black shape floods the whole frame and contracts into the next scene. Warm off-white canvas, black UI, iOS 26 liquid glass over the photos. Archivo (wdth 125, weight 800) for the wordmark, Geist for UI. A cursor drives every change with real clicks, drags and long-presses. The camera zooms screen-studio style so each moment fills the square, and the cursor scales with it.
Banned: crossfades, blur-ins, brightness "developing", 3D flips, particles, glows, holds longer than 1s, anything that looks like a template.
</direction>
<structure>
120 BPM, 54 beats, something happens on every beat.
Open: the wordmark squeezes into its own period like an accordion, the dot grows into a black pill, a label rises inside it. Click: six iris blades close over the label and snap open onto a photo. The circle becomes a square, shrinks, the grid unfolds from behind it like a paper map (center, plus, corners), reflows into a bento, and a click zooms into one tile, landing exactly on the drop.
Glass: a glass word pops in letter by letter, melts into a droplet that stretches into a glass toolbar. The adjust icon turns it into a slider. Dragging relights the photo from day to golden hour (two aligned shots), and the knob turns into a glass lens while held. It lifts into a glass orb, the next photo opens inside it as a circle, and the orb expands into a lock screen: glass clock digits, date, and a home bar that stretches into a glass music player.
Stage: the lock screen pulls back into a phone (the bezel grows out of the screen edge). The Dynamic Island stretches like liquid, pinches off, flies over and grows into a Mac window that rolls up like a blind. Long-press the wallpaper, drag it onto a Safari tab, the page pushes in, drop it and it becomes the hero of a landing page. Scroll: the hero morphs into a framed print on a product card, with the mat and molding growing out of the photo's edge. Pick a frame color (it paints across) and a size, then the nav button flies down into "Order print".
Order: one black shape keeps morphing: Ordered ✓ → Printing % → On its way (a van on a route) → Delivered ✓.
Wall: the delivered circle floods the frame edge to edge, holds black for a beat, and contracts into the framed print hanging on the real wall footage. The same iris opens onto the print, closes again, the frame floods the screen and contracts into the pill → the dot → the letters spring back out, landing on the beat return. Last frame = first frame.
</structure>
<build>
1. One HTML file, square 1440x1440. Every style is computed from time inside an async seek(t): no CSS transitions, no timers, no state between frames.
2. Springs are closed-form step responses. A value with many targets is the sum of one spring per change, so it stays a pure function of time.
3. Liquid glass: each glass element holds its own clone of the scene behind it, filtered with an SVG feImage displacement map (a rounded-rect distance field) through three feDisplacementMaps at slightly different scales for chromatic edges, plus a rim light. Glass letters: a canvas distance field per glyph gives the map, mask and highlights.
4. Goo: blur + alpha threshold, then composite the source atop it so the glass stays sharp inside.
5. Iris: 6 blades around a hexagonal aperture. Each blade is its two vertices, both edge extensions and the SHORT arc between them.
6. Wordmark squeeze: every letter moves toward the dot by the same factor and its drawn width follows (narrow the wdth axis, scale the rest), so the letters stay touching.
7. Footage: re-encode all-intra (ffmpeg -g 1), load it as a blob URL, await 'seeked' before drawing each frame.
8. Sound: a downloaded SFX for every event (Mixkit), never synthesized, each placed by its measured peak. The song starts on a downbeat: the zoom lands on the drop, the wall sits in the breakdown, the wordmark returns with the beat. Loudnorm to -14 LUFS.
9. Render with Playwright: 4 subframes per frame blended with ffmpeg tmix, 60fps. Check one frame per beat, then scan for single-frame pops (frame-difference spikes 3x their neighbours).
</build>
<gotchas>
backdrop-filter: url() misreads displacement maps in Chromium, so clone the scene instead. A flood must overscale past the corners and take about 0.3s, or half the screen changes in one frame. A child with visibility: visible shows through a hidden parent, so use inherit. Text that swaps inside a morphing shape needs its own mask. python http.server can't range-seek video, so use the blob URL.
</gotchas>
<start>
Ask me for the inputs, then show me the beat map and 4 stills (open, glass, stage, wall) before you write the full film.
</start>
```

<a id="motion-graphics-05"></a>
### 5. 비트에 맞춰 자르는 미니멀 제품 런칭

작성자 [@twoclipping](https://x.com/twoclipping) · 20초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-05#motion-graphics-05)** · [원본 게시물](https://x.com/twoclipping/status/2102554209166000267)

샷마다 아이디어 하나, 강조색 하나, 서체 하나, 그리고 내 세로 영상이 벽을 훑습니다.

https://github.com/user-attachments/assets/0676b75d-adf7-4702-b3af-b72e6517a359

**프롬프트:**

```text
<inputs>
Ask me for: the product name and a one-line promise, 3 to 5 UI moments to show, one accent color, 10 to 20 real vertical clips I own, and a royalty-free song with a clear drop (e.g. Mixkit, free for commercial use).
</inputs>
<direction>
High-end minimal. One idea per shot, lots of empty space, one accent color, one clean sans (Geist or Inter) with tight tracking. Masked type reveals, match cuts, one smooth camera language. Real footage only, never placeholder cards. No full stops in on-screen text.
Banned: shockwave rings, particle bursts, RGB split, camera shake, lens flares, neon glows, grid floors, flashing backgrounds, bouncy easing.
</direction>
<structure>
10 bars at 120 BPM, 2 seconds each.
Bar 1: the hook lands word by word on the beats.
Bar 2: one hook word morphs into the product UI. A cursor types and clicks.
The drop: a circle opens out of the button into a dark scene.
Then one move per bar: a wall of real clips with a scan line and 3 winners, the key output as big type, a 3D carousel of real videos with floor reflections and a motion-blurred whip onto one hero clip, the hero in a phone next to a panel that flips into results, big stats on push cuts, a 3-word ticker, a logo reveal, a fade to black.
</structure>
<build>
1. One HTML file at 1920x1080. Every style is computed from time inside window.seek(t): no CSS animations, no timers, no state between frames.
2. Real video: extract clips to 30fps JPEG sequences with ffmpeg and swap img sources per frame. seek awaits the image decodes.
3. Analyze the song with numpy: tempo, beat grid, energy per bar, the drop. Calibrate the grid to the real kick hits. Every cut sits on a downbeat, every UI hit on a beat.
4. Render with Playwright: 3 subframes per frame at t minus, at, and plus 1/240s, then blend with ffmpeg tmix for real motion blur at 60fps.
5. Place each sound effect so its measured peak, not its file start, lands on the event. Keep the effects quiet under the music. Loudnorm to -14 LUFS.
6. Probe 20 or more frames before the full render. Fix anything cluttered, overlapping or hard to read.
</build>
<gotchas>
Never set opacity or filter on a preserve-3d element, because it flattens and both faces show. Fade its wrapper instead. Measure element positions at runtime for match cuts. Only use music and sound effects whose license allows commercial use.
</gotchas>
<start>
Ask me for the inputs, then show me a storyboard with every timing on the beat grid before you write any code.
</start>
```

<a id="motion-graphics-06"></a>
### 6. 모바일 게임 보상 연출을 진짜 3D로

작성자 [@op7418](https://x.com/op7418) · 18초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-06#motion-graphics-06)** · [원본 게시물](https://x.com/op7418/status/2104085484347818226)

등급별 색, 툰 셰이딩 3D, 긴 금지 목록이 들어간 채워 쓰는 템플릿입니다.

https://github.com/user-attachments/assets/dcfa9d92-a889-4c60-9a6c-8391d0438307

**프롬프트:**

```text
帮我做一个原创的手游「高光时刻」动效：[主体，例如：开宝箱 / 段位晋升 / 成就解锁 / Boss 掉落 / 角色升级]。
做成一个可以直接打开的单文件网页（HTML + CSS + JS），点一下就能完整播放，效果对标商业手游的结算 / 奖励演出。
【世界观与风格】
- 原创美术，不要模仿任何现有游戏的 IP、角色或 Logo。
- 卡通手游风：高饱和配色，统一的深色描边（例如 #1A1033），圆润厚重的造型。
- 配色随等级升级：[等级阶梯，例如：普通绿 → 稀有蓝 → 史诗紫 → 传说金]。每升一级都要切换主色、光效颜色和背景色调。
- 标题用圆胖的游戏字体（如 Titan One / Lilita One），描黑边，加投影；文字逐字「砸」进画面，带回弹。
【主体物：做成真 3D】
- 用 Three.js 建模，不要用平面 SVG 贴图。要有厚度、倒角，以及符合主体的结构细节（木板缝、铆钉、包边、宝石切面、锁扣等）；木板缝这类细节用真实几何体拼出来，不要贴黑线条。
- 着色用卡通分阶（MeshToonMaterial 加 3～4 阶的渐变贴图），配三种灯光：主光、天光、等级色的轮廓光。
- 描边用后期边缘检测：渲染法线图 + 深度图，再用着色器画线。外轮廓粗、零件交界细，粗细全程一致；另外做 1.5 倍超采样和多重采样抗锯齿。
不要用「放大一圈的黑色背面」那种描边，那样粗细不均、转角会断。
深度判断的阈值要放宽，接缝主要靠法线判断，否则斜着看的表面会冒出细碎斜纹。
- 活动部件要真实运动，比如箱盖绕铰链翻开、奖章绕竖轴旋转。
- 待机时主体缓慢左右转动，让人看到侧面和厚度，同时轻微上下浮动；脚下要有随高度变化的柔和投影。
【如果画面里有 2D 插画（卡面、奖励图标、角色）】
- 三层卡通着色：底色、成块的阴影色、高光色，不要只用一层渐变。
- 线条分粗细：外轮廓粗，内部结构线细。
- 每个角色或物件要有自己的表情和姿态，不要所有东西共用同一张脸。
- 脚下画投影，让主体「站」在画面里；背景按属性区分图案，不要全用同一套放射线。
【演出节奏：五个阶段，缺一不可】
1. 预备：主体待机浮动，每隔几秒抖一下提示可以点击，底部显示「点击」提示。
2. 升级：每点一次，主体跳起、在空中转一圈、落地时压扁再回弹；同时切换到下一等级的颜色，闪一下光，冒一圈粒子，标题更新。
3. 蓄力（约 1 秒）：主体越抖越剧烈，缝隙透出光，四周粒子往中心吸，音效音调持续上升；最后一刻猛地压扁。
4. 爆发：从爆点向外扩散的泛光闪白、屏幕震动、镜头往前一推、多层冲击波、细长流光迸射、闪光星点、金币和宝石（带旋转）。高等级的爆发要明显更强。彩带只在最高潮用一次，不要满屏彩带。
5. 揭晓与结算：
- 奖励卡片从主体里沿弧线飞出，落位时带超调和晃动收尾，数字滚动计数。
- 稀有物品带彩虹流光边框和「NEW!」角标。
- 点击领取后，金币和宝石沿贝塞尔曲线飞进右上角的余额，每到一个余额就跳一下。
【揭晓舞台：让主角独占画面】
- 最高稀有度揭晓时，其他元素收起或淡出，背后换成一层干净的渐变幕布加缓慢旋转的柔光，不要让主角压在杂乱的背景上。
- 幕布出现时，把场景里的其他 3D 物件隐藏掉，否则后期描边会把它们的轮廓线画在幕布上。
- 主角的外发光要放在主体背后，只从边缘溢出，不能盖在主体前面把它糊成一片白。
- 可以加一圈围绕主角盘旋的星尘拖尾，但轨道必须完整在主角轮廓外侧，不能从主体正面扫过。
【光效：必须柔和，不能有硬边】
- 背景光芒：用带渐变过渡的 conic-gradient，不要一刀切的色块边缘；叠 2～3 层不同密度、不同转速的光。
- 光柱：由 5～7 道带模糊的光束呈扇形散开，亮度各自轻微闪动；根部加一团柔光核心，光里有光尘缓慢上飘。
- 闪白：从爆点向外的径向泛光（mix-blend-mode: screen），强度不超过 0.8，不要整屏纯白过曝。
- 粒子：每个火花都带一圈低透明度的外晕；冲击波用三层描边（宽而淡、中等、细而亮）。
【材质与界面】
- 边框、名牌、按钮要有材质感：金属拉丝渐变、左上亮右下暗的倒角光、内阴影；按稀有度换镶嵌件（钢铆钉 → 银框宝石 → 金框钻石加小王冠）。
- 小卡片上不要塞小字数值；详细数值放到揭晓时的信息面板里，面板里的数字滚动上涨，并弹出「▲+数值」。
- 画在 Canvas 上的贴图，分辨率至少是屏幕上最大显示尺寸的 1.5 倍，否则放大时会发虚。
【动画原则】
- 用 GSAP 时间线编排。所有动作都要有挤压拉伸、超调和弹性回弹，不要匀速。
- 粒子系统用 Canvas 2D 自己写：重力、阻力、生命周期、叠加混合，以及「吸入」「曲线飞行」「环绕」三种运动。
- 不要用 CSS 3D 透视去翻转大尺寸元素，放大加侧翻时会被投影成铺满屏幕的平面，3D 翻转一律放在 WebGL 里做。
- 所有「抖动」「呼吸」类的循环补间，在状态切换时要先取消再归零，避免它比停止指令晚一帧结束，又把值设回去。
【音效】
- 全部用 Web Audio 实时合成，不用音频文件：跳起、落地、升级和弦、蓄力上升音、爆炸低频加噪声、弹出音、计数滴答、金币叮当、胜利号角。
- 第一次点击时才初始化音频；右上角放静音开关。
【界面与工程】
- 顶部 HUD：模式切换、金币和宝石余额、静音按钮。
- 手机宽度也要能用；遵守「减少动态效果」设置（关闭震屏，减少粒子）。
- 动画状态机要严谨：动画播放中忽略点击，不能出现点击被吞或状态错乱。
- 目标 60fps。第一次打开时就是完整的待机画面，不能是空白。
【交付前自检】
在蓄力、爆发、揭晓、结算这几个时刻各截一张图，逐张检查：
- 主角有没有被光晕、粒子或文字挡住？
- 有没有过曝成一片白？
- 背景是否杂乱，有没有穿帮的描边线？
- 小字是否能看清？
- 结算后是否还有东西在不该动的时候继续抖动？
最后告诉我：每个阶段的时长，以及哪些参数可以调整演出强度。
```

<a id="motion-graphics-07"></a>
### 7. 순수 Canvas로 그린 픽셀 마법사

작성자 [@majidmanzarpour](https://x.com/majidmanzarpour) · 11초 · 5:4 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-07#motion-graphics-07)** · [원본 게시물](https://x.com/majidmanzarpour/status/2102476258948927543)

논리 해상도, 팔레트, 상태 머신, 파티클 풀을 고정해 픽셀 애니메이션 코드를 깔끔하게 유지합니다.

https://github.com/user-attachments/assets/1d707e18-89ad-4c80-ac4a-4aa6c3538f39

**프롬프트:**

```text
Create a single self-contained HTML file that renders an animated pixel art wizard casting a spell, using vanilla JavaScript and Canvas 2D. No external assets, libraries, or network requests.
RENDERING
- Draw everything to an offscreen canvas at a fixed logical resolution of 128x96, then blit to a fullscreen display canvas scaled by the largest integer factor that fits the window, centered, with imageSmoothingEnabled = false and CSS image-rendering: pixelated.
- All drawing snaps to integer coordinates on the logical canvas. No sub-pixel positions, anti-aliasing, gradients, or shadowBlur.
- Fixed palette of ~24 hex colors: deep blues/purples for night sky, warm robe tones, 3-4 bright magic colors. Every pixel comes from this palette.
CHARACTER
- Build the wizard procedurally from filled rects and pixel runs, ~24x32 logical pixels: pointed hat with a bend, long beard, two-shade robe with darker outline, staff with a gem at the tip.
- Parameterize the pose (staff angle, arm raise, head tilt, robe sway). Animate parameters smoothly, then quantize to the pixel grid each frame so motion reads at an 8-12 fps pixel animation feel even though the loop runs at 60fps.
ANIMATION
- Looping state machine: IDLE (2-frame bob, beard sway) -> CHARGE (staff raises, gem flickers, sparks spiral inward) -> CAST (bright burst, projectile fires across the scene, 1-2 pixel screen shake) -> RECOVER (settle back). Ease pose parameters between keyframes.
- Pooled allocation-free particle system: preallocate and reuse. Sparks orbit the gem during CHARGE, explode outward on CAST, each particle stepping its palette index from white to magic color to dark before despawn. Snap particle positions to the grid when drawing.
- Fixed 60hz timestep update with rAF rendering. Zero object allocation inside the loop.
SCENE
- Minimal background: dark sky, a few twinkling 1px stars, moon, stone floor line. Character silhouette must read clearly.
- Subtle 1px rim light on the wizard from the gem, brightening during CHARGE and CAST.
QUALITY BAR
- Crisp pixels at any window size, seamless loop, stable 60fps, readable silhouette. Should look like a polished 16-bit sprite animation, not vector shapes scaled down.
```

<a id="motion-graphics-08"></a>
### 8. UI 변형 템플릿의 컬러풀 리믹스

작성자 [@__morse](https://x.com/__morse) · 15초 · 1:1 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-08#motion-graphics-08)** · [원본 게시물](https://x.com/__morse/status/2103485566570369333)

같은 템플릿에 색을 더 달라는 한 줄만 더해, 모델이 스스로 고른 렌더링 방식이 드러났습니다.

https://github.com/user-attachments/assets/73cf26b5-bb0b-4713-9aee-e90a580a2bc0

**만든 방법(작성자가 프롬프트를 공개하지 않음):**

작성자는 UI 변형 프롬프트를 그대로 쓰고 더 화려한 색만 요청했습니다. Claude는 코드를 index.html 하나에 담고, seek 함수로 헤드리스 Playwright 창에서 프레임을 하나씩 렌더링한 뒤 FFmpeg으로 MP4를 만들었습니다. 프레임워크를 지정하지 않으면 의존성 없이 처음부터 쓰는 편이었습니다. 바꿔 쓸 시작 문장: "같은 조건에서 색감을 더 풍부하게. HTML 한 파일로 유지하고 프레임 단위로 렌더링해 FFmpeg으로 합쳐 줘."

<a id="motion-graphics-09"></a>
### 9. 로파이 루프용 픽셀 아트 파리 야경 디오라마

작성자 [@minosdevs](https://x.com/minosdevs) · 6초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-09#motion-graphics-09)** · [원본 게시물](https://x.com/minosdevs/status/2103112945341251920)

단일 HTML과 순수 Canvas로 480x270 파리 비 오는 밤, 에펠탑, 떨어지는 유로 지폐를 그리고 R 키로 60fps 내보내기까지 처리합니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-09#motion-graphics-09"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-09.webp" width="560" alt="로파이 루프용 픽셀 아트 파리 야경 디오라마 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Fais-moi un diorama pixel-art animé de Paris la nuit, pour servir de fond en boucle à une vidéo lofi de 10 heures sur YouTube. Tout dans un seul fichier HTML (canvas + JavaScript, sans librairie).

AMBIANCE ET COULEURS
Joue à fond sur le contraste chaud / froid : une nuit pluvieuse bleu nuit et violette, avec des coins de lumière chaude. La tour Eiffel dorée, les fenêtres éclairées, les réverbères, un café.

LA SCÈNE (de l'arrière vers l'avant)
- Un ciel en dégradé tramé (dithering façon pixel art), une lune avec un halo, et plusieurs couches de nuages qui défilent lentement, éclairées par la lune au-dessus et par la ville en dessous.
- La tour Eiffel au centre, dorée, avec sa structure en treillis, ses 3 plateformes et son antenne. Son phare tourne et balaie le ciel. Elle scintille régulièrement (des points blancs qui clignotent partout), et une lumière rouge clignote tout en haut.
- Au fond, une ligne de toits parisiens avec des fenêtres qui s'allument et s'éteignent, le dôme doré des Invalides et le Sacré-Cœur blanc sur sa colline.
- Un quai avec des platanes et des réverbères.
- La Seine, avec les reflets de la tour et des lampadaires qui ondulent, de longues traînées de lumière dorée, des ronds de pluie sur l'eau, et un bateau-mouche éclairé qui traverse de temps en temps.
- À gauche, au premier plan, un immeuble haussmannien : toit en zinc mouillé, cheminée qui fume et crache des étincelles, un chat dans une lucarne qui bouge la queue, une fenêtre à la bougie qui vacille, une télé qui clignote en bleu, un balcon en fer forgé, un café avec un store rayé rouge et un néon « CAFÉ » qui grésille de temps en temps.
- À droite, un réverbère parisien avec un halo chaud, qui vacille parfois.
- Tout en bas, une balustrade en fer forgé avec des jardinières.

EFFETS
- De la pluie sur 3 profondeurs. Les gouttes deviennent orange quand elles passent dans une lumière, et elles éclaboussent sur les rebords, le store et la balustrade.
- DES BILLETS QUI TOMBENT DU CIEL : des billets de 100 €, 50 € et 20 €, sur plusieurs profondeurs. Ils virevoltent comme des feuilles (ils se balancent, pivotent, se retournent et brillent quand ils font face).
- De la fumée qui dérive avec le vent, des étincelles, des lumières qui vacillent, et 2 éclairs discrets dans les nuages par boucle.

TECHNIQUE (important)
- Le rendu interne est en 480×270, agrandi ×4 sans lissage (plus proche voisin), pour obtenir un 1920×1080 parfaitement net en plein écran.
- La boucle est PARFAITE et dure 4 minutes : chaque animation est une fonction du temps modulo 240 s (fréquences entières, particules déterministes), donc aucun saut au moment où ça reboucle.
- Touche R : enregistre exactement une boucle en 1920×1080, 60 fps, et télécharge le fichier vidéo (mp4 si possible, sinon webm).
- Touche S : capture PNG en 1080p. Touche F ou double-clic : plein écran. Le curseur se cache quand on ne bouge pas la souris.
- Optimise pour tenir 60 fps : sprites pré-rendus, halos en cache, et un canvas avec l'option willReadFrequently.
```

<a id="motion-graphics-10"></a>
### 10. 방금 한 작업을 마우스 움직임까지 영상으로 재현

작성자 [@ehsanik](https://x.com/ehsanik) · 31초 · 2:1 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-10#motion-graphics-10)** · [원본 게시물](https://x.com/ehsanik/status/2102885216692162993)

직전에 모델이 수행한 작업과 변경 내역을 마우스 동선까지 담아 영상으로 보여 달라는 후속 프롬프트입니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-10#motion-graphics-10"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-10.webp" width="560" alt="방금 한 작업을 마우스 움직임까지 영상으로 재현 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Ok now can you make a video of exactly what you just did? Showing every mouse movement and changes?
```

<a id="motion-graphics-11"></a>
### 11. 빈칸 채우기식 24초 브랜드 쇼릴 템플릿

작성자 [@Mr_Buzzoni](https://x.com/Mr_Buzzoni) · 24초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-11#motion-graphics-11)** · [원본 게시물](https://x.com/Mr_Buzzoni/status/2103783134206566862)

쇼릴 프롬프트에 길이·주제·브랜드 컬러 괄호 슬롯과 컷 싱크 사운드 조건을 더했습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-11#motion-graphics-11"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-11.webp" width="560" alt="빈칸 채우기식 24초 브랜드 쇼릴 템플릿 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Make a dynamic [24]-second motion graphics video that shows what an incredible motion designer you are, like it's your showreel for a resume. Go all out.

Only about [TOPIC]. Style: [BRAND COLORS], sound synced to the cuts.
```

<a id="motion-graphics-12"></a>
### 12. 20초 사이키델릭·최면 콘셉트 쇼릴

작성자 [@monokern](https://x.com/monokern) · 20초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-12#motion-graphics-12)** · [원본 게시물](https://x.com/monokern/status/2103563538828832979)

기본 쇼릴 프롬프트에 몽환적이고 최면적인 비주얼 방향을 더해 20초 영상으로 뽑아냈습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-12#motion-graphics-12"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-12.webp" width="560" alt="20초 사이키델릭·최면 콘셉트 쇼릴 – Claude Opus 5.5"></a>

**프롬프트:**

```text
make a dynamic 20-second motion graphics video that shows what an incredible motion designer you are, psychedelic and hypnotic. make it feel like a showreel piece. go all out.
```

<a id="motion-graphics-13"></a>
### 13. 에이전시 지원자 콘셉트 15초 쇼릴

작성자 [@hanifproduktif](https://x.com/hanifproduktif) · 15초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-13#motion-graphics-13)** · [원본 게시물](https://x.com/hanifproduktif/status/2103404901451829311)

일반 포트폴리오 대신 디자인 에이전시 지원이라는 상황극을 깔아 15초 쇼릴을 받아 냈습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-13#motion-graphics-13"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-13.webp" width="560" alt="에이전시 지원자 콘셉트 15초 쇼릴 – Claude Opus 5.5"></a>

**프롬프트:**

```text
You are applying as a motion designer in my agency. Make 15s video to showcase your skills and capabilities. Send me a showreel
```

<a id="motion-graphics-14"></a>
### 14. 피날레 다시 보기가 되는 빛 입자 불꽃놀이 쇼

작성자 [@FornYapayZeka](https://x.com/FornYapayZeka) · 38초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-14#motion-graphics-14)** · [원본 게시물](https://x.com/FornYapayZeka/status/2102888241443795431)

단조로운 작은 폭죽 대신 공간 깊이, 주변광 반사, 몰입감 있는 피날레와 재시작 버튼을 요구한 터키어 브리프입니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-14#motion-graphics-14"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-14.webp" width="560" alt="피날레 다시 보기가 되는 빛 입자 불꽃놀이 쇼 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Yapabileceğin en etkileyici havai fişek veya ışıklı parçacık gösterisini üret. Ortamı ve sanat yönünü sen seç. Tek tip küçük patlamaları çoğaltmak yerine ritmi, derinliği, ışığın çevreye etkisini ve unutulmaz bir final anını tasarla. Gösteri canlı çalışsın; kullanıcı finali tekrar oynatabilsin.

Yaratıcı seçimler senin: sahne, sanat yönü, kamera, mekanik, teknoloji ve etkileşimi önceden belirlenmiş sıradan kalıplara sıkıştırma. İlk akla gelen sıradan web demosuyla yetinme: önce kendi alanında birkaç fikri kısaca tart, videoda en güçlü görünecek özgün olanı seç, sonra onu çalışan bir ürüne dönüştür. Konuyu olduğundan kolay gösteren dekoratif taklit kabul edilmez. Sinematik ve estetik seçimler sonuçta görülsün.
```

<a id="motion-graphics-15"></a>
### 15. 모서리 프레임·텍스트를 금지한 10초 자기소개 모션

작성자 [@1littlecoder](https://x.com/1littlecoder) · 10초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-15#motion-graphics-15)** · [원본 게시물](https://x.com/1littlecoder/status/2103587706999914649)

AI 티가 나는 구석 장식과 텍스트를 빼라고 못 박고 10초짜리 정체성 영상을 자유롭게 만들게 했습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-15#motion-graphics-15"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-15.webp" width="560" alt="모서리 프레임·텍스트를 금지한 10초 자기소개 모션 – Claude Opus 5.5"></a>

**프롬프트:**

```text
make a dynamic 10-second motion graphics video that shows who are you as Opus 5.5 - be as creative and dynamic as possible. Avoid the frames and texts on the corners which are typical ai made giveaways!
```

<a id="motion-graphics-17"></a>
### 16. 시간 제한을 뺀 '대표작급' 이력서 쇼릴

작성자 [@samuel_spitz](https://x.com/samuel_spitz) · 15초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-17#motion-graphics-17)** · [원본 게시물](https://x.com/samuel_spitz/status/2103544855276503053)

15초 제약을 없애고 세계적 디자이너 포트폴리오의 핵심 작품처럼 역량을 끝까지 끌어올리도록 요청했습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-17#motion-graphics-17"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-17.webp" width="560" alt="시간 제한을 뺀 '대표작급' 이력서 쇼릴 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Create a motion graphics video that feels like the centerpiece of a world-class designer’s showreel. Treat it as your résumé: showcase your full range, push the craft as far as possible. Go all out.
```

<a id="motion-graphics-18"></a>
### 17. 꿈의 직장을 겨냥한 15초 포트폴리오 하이라이트

작성자 [@AIStockSavvy](https://x.com/AIStockSavvy) · 15초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-18#motion-graphics-18)** · [원본 게시물](https://x.com/AIStockSavvy/status/2103482258774483320)

날카로운 타이밍과 매끄러운 전환, 매초 밀도 있는 화면을 강조한 짧은 쇼릴 프롬프트입니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-18#motion-graphics-18"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-18.webp" width="560" alt="꿈의 직장을 겨냥한 15초 포트폴리오 하이라이트 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Create a bold, dynamic 15-second motion graphics video that showcases your best motion design skills as if it’s the highlight of your portfolio for a dream job. Bring sharp timing, smooth transitions, and standout visuals. Push your creativity and make every second count.
```

<a id="motion-graphics-19"></a>
### 18. 'Adobe가 만든 것 같은' 미래지향적 디테일 추가 요청

작성자 [@kopert0x](https://x.com/kopert0x) · 15초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-19#motion-graphics-19)** · [원본 게시물](https://x.com/kopert0x/status/2103872213812158914)

기존 시안을 두고 초정밀 미래형 디테일을 극한까지 끌어올려 달라고 재촉하는 짧은 후속 프롬프트입니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-19#motion-graphics-19"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-19.webp" width="560" alt="'Adobe가 만든 것 같은' 미래지향적 디테일 추가 요청 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Make this even more insane and futuristic, with such intricate details that when I watch it, it feels like 'damn, what have they done, it's like we had Adobe do it
```

<a id="motion-graphics-20"></a>
### 19. 세로 모드로 바꾼 15초 이력서 쇼릴

작성자 [@ndhabarde11](https://x.com/ndhabarde11) · 15초 · 9:16 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-20#motion-graphics-20)** · [원본 게시물](https://x.com/ndhabarde11/status/2103832593355686104)

기본 한 줄 쇼릴 프롬프트에 '세로 모드' 조건만 더해 1080x1920 쇼츠 규격으로 뽑아냈습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-20#motion-graphics-20"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-20.webp" width="320" alt="세로 모드로 바꾼 15초 이력서 쇼릴 – Claude Opus 5.5"></a>

**프롬프트:**

```text
make a dynamic 15-second motion graphics video in portrait mode that shows what an incredible motion designer you are, like it's your showreel for a résumé. go all out.
```

<a id="motion-graphics-21"></a>
### 20. 추가 제약 없는 기본형 15초 이력서 쇼릴

작성자 [@rendesr](https://x.com/rendesr) · 15초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-21#motion-graphics-21)** · [원본 게시물](https://x.com/rendesr/status/2103395846578676116)

별도 조건 없이 15초 이력서용 쇼릴을 요청해 1080p 가로 화면 기본 실력을 확인한 기준 프롬프트입니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-21#motion-graphics-21"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-21.webp" width="560" alt="추가 제약 없는 기본형 15초 이력서 쇼릴 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Make a dynamic 15 second motion graphics video that shows off what an incredible motion designer you are. Imagine it's your showreel for a resume!
```

<a id="motion-graphics-22"></a>
### 21. Blender MCP 동화 주인공 파트별 모델링

작성자 [@rewind02](https://x.com/rewind02) · 4초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-22#motion-graphics-22)** · [원본 게시물](https://x.com/rewind02/status/2119821740058546282)

Blender MCP로 곱슬머리와 초록 튜닉, 독립 리깅이 적용된 긴 스카프까지 부위별로 구축하는 3D 캐릭터.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-22#motion-graphics-22"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-22.webp" width="560" alt="Blender MCP 동화 주인공 파트별 모델링 – Claude Opus 5.5"></a>

**프롬프트:**

```text
build this hero part by part: curly hair, green tunic, belt, baggy trousers, boots, long scarf
```

<a id="motion-graphics-23"></a>
### 22. 애플 1984 오마주 Opus 5.5 코드 광고

작성자 [@1littlecoder](https://x.com/1littlecoder) · 30초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-23#motion-graphics-23)** · [원본 게시물](https://x.com/1littlecoder/status/2103746736980378066)

애플의 1984 광고를 모티프로 오디오 데시벨까지 코드로 제어해 완성한 30초 풀프레임 헌정 광고.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-23#motion-graphics-23"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-23.webp" width="560" alt="애플 1984 오마주 Opus 5.5 코드 광고 – Claude Opus 5.5"></a>

**프롬프트:**

```text
create a 30 second ad for Opus 5.5 inspired by Apple 1984 ad, iykyk! avoid the border text or frames!
```

<a id="motion-graphics-24"></a>
### 23. RedSeed AI 1:1 포트폴리오 모션 쇼릴

작성자 [@en______ra](https://x.com/en______ra) · 16초 · 1:1 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-24#motion-graphics-24)** · [원본 게시물](https://x.com/en______ra/status/2104035188061986980)

단일 프롬프트로 RedSeed AI의 브랜드 아이덴티티를 이력서 대표작 수준으로 압축한 16초 정방형 쇼릴.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-24#motion-graphics-24"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-24.webp" width="560" alt="RedSeed AI 1:1 포트폴리오 모션 쇼릴 – Claude Opus 5.5"></a>

**프롬프트:**

```text
make a dynamic 15-second motion graphics video for RedSeed AI (Replace with your Project) that shows what an incredible motion designer you are, like it's your showreel for a résumé. go all out.
```

<a id="motion-graphics-25"></a>
### 24. 제품 지식 기반 Flexprice 15초 쇼릴

작성자 [@sudeepsd_](https://x.com/sudeepsd_) · 15초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-25#motion-graphics-25)** · [원본 게시물](https://x.com/sudeepsd_/status/2103776623548158453)

별도 설명 없이 모델이 알고 있는 Flexprice 정보만으로 이력서급 모션 그래픽을 완성한 15초 원샷 영상.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-25#motion-graphics-25"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-25.webp" width="560" alt="제품 지식 기반 Flexprice 15초 쇼릴 – Claude Opus 5.5"></a>

**프롬프트:**

```text
make a dynamic 15-second motion graphics video of what you know about @tryflexprice that shows what an incredible motion designer you are, like it's your showreel for a résumé. go all out.
```

<a id="motion-graphics-26"></a>
### 25. 원샷 AIsa 15초 브랜드 모션 그래픽

작성자 [@0xfemyn](https://x.com/0xfemyn) · 15초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-26#motion-graphics-26)** · [원본 게시물](https://x.com/0xfemyn/status/2103796337041137833)

간결한 단 한 번의 지시만으로 AIsa 브랜드의 역동적인 그래픽 모션을 끌어낸 15초 원샷 영상.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-26#motion-graphics-26"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-26.webp" width="560" alt="원샷 AIsa 15초 브랜드 모션 그래픽 – Claude Opus 5.5"></a>

**프롬프트:**

```text
make a dynamic 15-second motion graphics video for AIsa. Go all out.”

one shot!

and it came back with THIS.

if you haven’t tried this yet, you’re late.
```

<a id="motion-graphics-27"></a>
### 26. 자기 검수 루프 프로 디자이너 포트폴리오

작성자 [@heyiammallik](https://x.com/heyiammallik) · 34초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-27#motion-graphics-27)** · [원본 게시물](https://x.com/heyiammallik/status/2103837803587293397)

최신 모션·사운드 트렌드를 조사하고 프로 수준이 아니면 처음부터 다시 짜도록 지시한 34초 포트폴리오 영상.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-27#motion-graphics-27"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-27.webp" width="560" alt="자기 검수 루프 프로 디자이너 포트폴리오 – Claude Opus 5.5"></a>

**프롬프트:**

```text
you are a pro motion designer. analyze my portfolio and make a ~30 second video from it. check what are the recent trending techniques used for motion and sound design. question your strategy and plan, if it doesn't feel like done by a pro designer, start over. every frame matters from the first frame to the final frame. go crazy
```

<a id="motion-graphics-28"></a>
### 27. 기획서 없이 만든 픽셀 아트 1:1 카드 게임

작성자 [@aisongman](https://x.com/aisongman) · 15초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-28#motion-graphics-28)** · [원본 게시물](https://x.com/aisongman/status/2103763192971461057)

게임 기획서나 UI 스펙 없이 단 세 줄 프롬프트로 하스스톤 스타일의 픽셀 아트 카드 게임을 구현한 15초 영상.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-28#motion-graphics-28"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-28.webp" width="560" alt="기획서 없이 만든 픽셀 아트 1:1 카드 게임 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Create a 1-on-1 card game like Hearthstone.
Just make it. As best you can.
In pixel art style.”

That’s it !

No game design doc.
No detailed mechanics.
No UI spec.
It just built the game.

And yes — I open sourced the whole thing.
Play it + source code ↓
```

<a id="motion-graphics-29"></a>
### 28. Nohands Labs 15초 하이엔드 모션 쇼케이스

작성자 [@robvjourney](https://x.com/robvjourney) · 15초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-29#motion-graphics-29)** · [원본 게시물](https://x.com/robvjourney/status/2103768390322237474)

nohandslabs.com 웹사이트 URL만 넘겨 가장 강렬한 스타일로 뽑아낸 15초 모션 그래픽 영상.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-29#motion-graphics-29"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-29.webp" width="560" alt="Nohands Labs 15초 하이엔드 모션 쇼케이스 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Can you make a 15-second motion graphic video of https://nohandslabs.com? Go ALL OUT and make the most badass video you possibly can use everything you've got.
```

<a id="motion-graphics-30"></a>
### 29. 실제 제품 수치 기반 AllInvestView 모션 영상

작성자 [@rammanq](https://x.com/rammanq) · 42초 · 1:1 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-30#motion-graphics-30)** · [원본 게시물](https://x.com/rammanq/status/2103788796022034553)

화면에 등장하는 모든 수치를 실제 서비스 데이터에서만 가져오도록 제한해 완성한 42초 1:1 플랫폼 쇼케이스.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-30#motion-graphics-30"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-30.webp" width="560" alt="실제 제품 수치 기반 AllInvestView 모션 영상 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Make a dynamic motion graphics video that shows what an incredible platform AllInvestView is. Go all out.
```

<a id="motion-graphics-31"></a>
### 30. 가이드 없는 45초 자유 주제 모션 쇼오프

작성자 [@nolkeeg](https://x.com/nolkeeg) · 45초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-31#motion-graphics-31)** · [원본 게시물](https://x.com/nolkeeg/status/2103841917603635633)

주제와 디자인 스타일까지 모델의 자유에 맡겨 파워포인트 느낌을 벗어난 45초 크리에이티브 모션 그래픽.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-31#motion-graphics-31"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-31.webp" width="560" alt="가이드 없는 45초 자유 주제 모션 쇼오프 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Please do not reference any previous memories or skills. I've been seeing all of these motion graphics examples on X of people making cool videos with opus 5.5. So - I want you to just show off for me. You pick the design style, the look, subject etc. I just want to be extremely impressed by the motion graphic video that you create. I want you to destroy GPT 6 when it comes to motion graphics video - because astra just wants to give me a stupid glorified powerpoint presentation.
```

<a id="motion-graphics-32"></a>
### 31. 감성 서사 중심 4:5 앱 프로모션 영상

작성자 [@marklaunches](https://x.com/marklaunches) · 44초 · 4:5 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-32#motion-graphics-32)** · [원본 게시물](https://x.com/marklaunches/status/2103811146411041046)

기능 나열 대신 감정에 초점을 맞춘 짧은 한 줄 지시로 완성한 44초 4:5 세로형 앱 소개 영상.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-32#motion-graphics-32"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-32.webp" width="320" alt="감성 서사 중심 4:5 앱 프로모션 영상 – Claude Opus 5.5"></a>

**프롬프트:**

```text
build me an incredible video for my app. make it emotional.
```

<a id="motion-graphics-41"></a>
### 32. 보랏빛 하늘 발광 외계 지형

작성자 [@rewind02](https://x.com/rewind02) · 121초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-41#motion-graphics-41)** · [원본 게시물](https://x.com/rewind02/status/2129229883679150299)

분홍빛 풀과 버섯 바위, 발광 식물, 보라색 하늘이 어우러진 외계 행성 지형을 생성합니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-41#motion-graphics-41"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-41.webp" width="560" alt="보랏빛 하늘 발광 외계 지형 – Claude Opus 5.5"></a>

**프롬프트:**

```text
alien planet terrain: pink grass, mushroom rocks, glowing plants, purple sky
```

<a id="motion-graphics-44"></a>
### 33. 단일 HTML 타워 디펜스

작성자 [@evanpark99](https://x.com/evanpark99) · 25초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-44#motion-graphics-44)** · [원본 게시물](https://x.com/evanpark99/status/2128114577875361987)

외부 라이브러리 없이 3종 타워 업그레이드, 2배속, 10웨이브 보스를 단일 HTML 파일로 구현합니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-44#motion-graphics-44"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-44.webp" width="560" alt="단일 HTML 타워 디펜스 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Build a tower defense game as a single self-contained HTML file (inline CSS and JS, no external libraries or assets).

Requirements:

Enemies follow a winding path from an entry point to a base.
Three tower types with distinct behaviour (fast single-target, slow splash, slowing), placeable on any non-path tile, with a range preview before placing.
Towers cost money, kills earn money, towers can be upgraded and sold.
10 waves of rising difficulty, at least 3 enemy types, a boss on wave 10.
HUD showing lives, money and wave; a start-wave button; a 2x speed toggle.
Win and lose screens with restart.
Make it look and feel polished: visual style is your choice, with animation and feedback for hits and kills.

Return only the complete HTML file.
```

<a id="motion-graphics-46"></a>
### 34. 거실 TV용 싱가포르 날씨 대시보드

작성자 [@MengTo](https://x.com/MengTo) · 74초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-46#motion-graphics-46)** · [원본 게시물](https://x.com/MengTo/status/2129965741890003133)

Monid에서 싱가포르 날씨 API를 찾아 거실 TV 화면에 최적화된 모션 날씨 디스플레이를 구현합니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-46#motion-graphics-46"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-46.webp" width="560" alt="거실 TV용 싱가포르 날씨 대시보드 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Find a weather API on Monid for Singapore and put it on my living-room TV.
```

<a id="motion-graphics-48"></a>
### 35. Screen Studio 프로 크리에이터 재편집

작성자 [@gengdaJ](https://x.com/gengdaJ) · 116초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-48#motion-graphics-48)** · [원본 게시물](https://x.com/gengdaJ/status/2131611509314752754)

Screen Studio를 활용해 최고 수준의 편집 미감과 카메라 워킹, 외부 소스 수집 및 맞춤 에셋 제작으로 영상을 재편집합니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-48#motion-graphics-48"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-48.webp" width="560" alt="Screen Studio 프로 크리에이터 재편집 – Claude Opus 5.5"></a>

**프롬프트:**

```text
你帮我重新剪辑一下我的monid那个视频，调用screen studio，发挥世界上最顶级剪辑师的审美，以及整个运镜，以及外部素材的抓取，以及必需素材的制作。你可以向所有世界上最顶级的自媒体学习。
```

<a id="motion-graphics-53"></a>
### 36. 농장·해변 순환 철도 루프 시퀀스

작성자 [@rewind02](https://x.com/rewind02) · 39초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-53#motion-graphics-53)** · [원본 게시물](https://x.com/rewind02/status/2128818942177120469)

농장, 강과 고가교, 언덕, 바닷가 마을을 하나의 순환 선로로 잇는 입체 철도 애니메이션 경로를 구성합니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-53#motion-graphics-53"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-53.webp" width="560" alt="농장·해변 순환 철도 루프 시퀀스 – Claude Opus 5.5"></a>

**프롬프트:**

```text
plan a route: farm > river and viaduct > hills > seaside town, one loop of track
```

<a id="motion-graphics-55"></a>
### 37. 25초 우주 스케일과 인간의 미소함 영상

작성자 [@bedrixbt](https://x.com/bedrixbt) · 25초 · 9:16 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-55#motion-graphics-55)** · [원본 게시물](https://x.com/bedrixbt/status/2135301653725401540)

광활한 우주 앞에서 인간이 얼마나 작고 보잘것없는 존재인지 25초 만에 풀어내는 바이럴 모션 프롬프트.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-55#motion-graphics-55"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-55.webp" width="320" alt="25초 우주 스케일과 인간의 미소함 영상 – Claude Opus 5.5"></a>

**프롬프트:**

```text
bana insanların evrene kıyasla ne kadar küçük ve önemsiz olduğunu anlattığın 25 saniyelik viral olma potansiyelli bir video hazırla.
```

<a id="motion-graphics-58"></a>
### 38. 밤 도시를 가르는 종이비행기 비행

작성자 [@evachenbuilds](https://x.com/evachenbuilds) · 27초 · 3:2 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-58#motion-graphics-58)** · [원본 게시물](https://x.com/evachenbuilds/status/2135385451339055571)

네온 불빛 가득한 밤 도시 속을 끝없이 날아오르는 종이비행기를 통해 연출의 한계를 밀어붙이는 프롬프트.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-58#motion-graphics-58"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-58.webp" width="560" alt="밤 도시를 가르는 종이비행기 비행 – Claude Opus 5.5"></a>

**프롬프트:**

```text
A paper airplane flying through a city at night. Take it as far as it can possibly go.
```

<a id="product-launch"></a>
## 🚀 제품 런칭

> 앱과 제품의 홍보 영상과 트레일러로, 대부분 Remotion이나 HyperFrames로 만들었습니다. · 33개

<a id="product-launch-01"></a>
### 39. 한 줄로 만든 추론 스타트업 런칭 영상

작성자 [@deedydas](https://x.com/deedydas) · 26초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-01#product-launch-01)** · [원본 게시물](https://x.com/deedydas/status/2102787937482252537)

한 문장으로 제품 유형과 톤을 알리면 장면, 문구, 속도는 모델이 채웁니다.

https://github.com/user-attachments/assets/e9c9bc7a-4785-4a78-8718-3ae61f5330e5

**프롬프트:**

```text
make a modern slick and punchy video for a modern startup that works on inference
```

<a id="product-launch-02"></a>
### 40. HyperFrames로 만드는 3단계 홍보 영상

작성자 [@thayto_dev](https://x.com/thayto_dev) · 15초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-02#product-launch-02)** · [원본 게시물](https://x.com/thayto_dev/status/2104200591278739735)

쇼릴 문장을 그대로 쓰고 프로젝트 폴더를 알려 줘 실제 자료를 가져오게 합니다.

https://github.com/user-attachments/assets/1f65db0e-ed59-4ab9-b074-bbc9b1435b29

**프롬프트:**

```text
make a dynamic 15-second motion graphics video that shows what an incredible motion designer you are, like it's your showreel for a résumé. go all out.
```

<a id="product-launch-03"></a>
### 41. 재사용하는 30초 비즈니스 설명 템플릿

작성자 [@alex_prompter](https://x.com/alex_prompter) · 35초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-03#product-launch-03)** · [원본 게시물](https://x.com/alex_prompter/status/2103499977632997524)

역할, 길이, 장면 구성, 브랜드 색을 정하고 내 사업을 넣을 괄호 하나만 남깁니다.

https://github.com/user-attachments/assets/fe995a4e-4904-45b8-93dd-4d12f7ceb41a

**프롬프트:**

```text
Adopt the role of an expert motion designer. Build a 30-second animated explainer for my business as a single HTML page. 5 scenes. The customer's problem, what I do, how it works in 3 steps, one proof point, and my name at the end. Bold text, smooth transitions, my brand colours. My business [DESCRIBE WHAT YOU SELL, WHO IT'S FOR AND YOUR COLOURS]
```

<a id="product-launch-04"></a>
### 42. 아랍어 세로형 코딩 튜터 앱 홍보 영상

작성자 [@YarHmm](https://x.com/YarHmm) · 56초 · 9:16 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-04#product-launch-04)** · [원본 게시물](https://x.com/YarHmm/status/2103505435802341449)

Remotion과 합성 음성으로 만든 56초 세로 홍보 영상입니다.

https://github.com/user-attachments/assets/ea43a1ca-aa74-4686-b704-5217af2e46fa

**만든 방법(작성자가 프롬프트를 공개하지 않음):**

작성자는 Opus 5.5를 중간에서 높은 단계로 설정해 약 한 시간 반 동안 대화했고, 5시간 사용 한도의 약 4분의 1을 썼다고 합니다. 미리보기는 Remotion, 내레이션은 Gemini 음성 합성 모델을 썼고 결과물은 약 56초, 1080x1920 세로 영상입니다. 바꿔 쓸 시작 문장: "Remotion으로 내 앱의 55초 세로 홍보 영상을 만들어 줘. 1080x1920, 내레이션 대본은 교체할 수 있게."

<a id="product-launch-05"></a>
### 43. 웹사이트만 보고 만든 Kotlin 홍보 영상

작성자 [@JetBrains](https://x.com/jetbrains) · 35초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-05#product-launch-05)** · [원본 게시물](https://x.com/jetbrains/status/2102459650125754812)

사이트 주소와 HyperFrames 스킬만 주면 35초짜리 홍보 영상이 나옵니다.

https://github.com/user-attachments/assets/4384deb5-1edc-4ac4-872c-f446cbc2f0b9

**만든 방법(작성자가 프롬프트를 공개하지 않음):**

JetBrains 엔지니어가 Claude Opus 5.5에 HyperFrames 스킬을 주고 kotlinlang.org를 가리키자, 모델이 스스로 자료를 가져와 약 35초, 2560x1440 홍보 영상을 만들었습니다. JetBrains 공식 계정의 게시물이므로 벤치마크가 아니라 쇼케이스로 보는 편이 맞습니다. 바꿔 쓸 시작 문장: "HyperFrames 스킬로 이 주소의 제품 홍보 영상을 35초로 만들어 줘. 문구와 화면은 사이트에서 가져와."

<a id="product-launch-06"></a>
### 44. 직접 설계한 DIN 레일 케이스 홍보 애니메이션

작성자 [@VectorCrossProd](https://x.com/VectorCrossProd) · 10초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-06#product-launch-06)** · [원본 게시물](https://x.com/VectorCrossProd/status/2104093497561436573)

모델이 케이스를 설계한 다음 10초 홍보 애니메이션까지 만들었습니다.

https://github.com/user-attachments/assets/8a7f67f6-f39c-4d14-9868-fc5ac3b860d6

**만든 방법(작성자가 프롬프트를 공개하지 않음):**

작성자는 먼저 Claude Code에 기존 PCB용 3D 프린팅 케이스와 STL 파일을 설계시키고, 같은 부품의 홍보 애니메이션을 요청했습니다. 케이스, STL, 10초 1920x1080 영상이 모두 프롬프트에서 나왔습니다. 바꿔 쓸 시작 문장: "이 케이스의 10초 홍보 애니메이션을 만들어 줘. 1920x1080, 기판을 감싸며 조립되는 모습으로."

<a id="product-launch-07"></a>
### 45. Remotion으로 만든 Notion 기능 트레일러

작성자 [@wustep](https://x.com/wustep) · 32초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-07#product-launch-07)** · [원본 게시물](https://x.com/wustep/status/2104610435571884086)

트레일러 하나에 이틀, 33번의 수정이 들어갔습니다.

https://github.com/user-attachments/assets/16b5489f-039a-490f-9419-d1fbf53ae8a8

**만든 방법(작성자가 프롬프트를 공개하지 않음):**

Notion 직원이 주말 동안 Claude Opus 5.5(xhigh 단계)와 Remotion으로 새 기능 트레일러를 만들었습니다. 작성자는 최종본까지 33개 버전을 거쳤고 API 사용량도 상당했다고 하며, 제작 과정 문서를 공개했습니다. 영상은 약 32초, 1920x1080입니다. 바꿔 쓸 시작 문장: "Remotion으로 이 기능의 30초 트레일러를 만들어 줘. 버전마다 내가 검토할게."

<a id="product-launch-08"></a>
### 46. 20분 안에 만든 앱 런칭 영상

작성자 [@Miguel07Code](https://x.com/Miguel07Code) · 58초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-08#product-launch-08)** · [원본 게시물](https://x.com/Miguel07Code/status/2102441708395041170)

HyperFrames 스킬로 실제 앱의 런칭 영상을 한 번에 만들었습니다.

https://github.com/user-attachments/assets/b7bff036-6b23-4ce6-8f8a-5cb2b04035d7

**만든 방법(작성자가 프롬프트를 공개하지 않음):**

작성자는 Claude Opus 5.5가 HyperFrames로 Shotbase 앱의 런칭 영상을 20분 안에 한 번에 만들었다고 합니다. 영상은 약 58초, 1920x1080입니다. 원본 프롬프트는 여기에 싣지 않았습니다. 바꿔 쓸 시작 문장: "HyperFrames로 내 앱의 55초 런칭 영상을 만들어 줘. 기능 목록과 슬로건은 아래와 같아."

<a id="product-launch-09"></a>
### 47. 프롬프트 두 개로 만든 Cosmos 홍보 영상

작성자 [@kaolti](https://x.com/kaolti) · 40초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-09#product-launch-09)** · [원본 게시물](https://x.com/kaolti/status/2103481296018092204)

HyperFrames에서 참고 자료 없이 프롬프트 두 개로 만든 40초 영상입니다.

https://github.com/user-attachments/assets/c70459c7-be6a-44be-86a4-6e2e237eef9b

**만든 방법(작성자가 프롬프트를 공개하지 않음):**

작성자는 HyperFrames에서 참고 이미지 없이 프롬프트 두 개만으로 이 홍보 영상을 만들었고, 길이는 약 40초, 1920x1080입니다. 프롬프트는 원 게시물 스레드에 있고 여기에는 옮기지 않았습니다. 바꿔 쓸 시작 문장: "HyperFrames로 무드보드 앱의 40초 홍보 영상을 만들어 줘. 먼저 콘셉트와 대본, 그다음 애니메이션."

<a id="product-launch-10"></a>
### 48. UX 설계 결정을 설명하는 애니메이션

작성자 [@moguzbulbul](https://x.com/moguzbulbul) · 42초 · 4:3 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-10#product-launch-10)** · [원본 게시물](https://x.com/moguzbulbul/status/2104206095313215591)

면접에서 설명하려고 만든 4:3 디자인 사례 애니메이션입니다.

https://github.com/user-attachments/assets/1a29ce3c-bf9d-4122-8e10-8c1af0d63734

**만든 방법(작성자가 프롬프트를 공개하지 않음):**

작성자는 면접에서 UX 결정을 설명하기 어려워 Opus 5.5로 애니메이션 사례를 만들었고, 쓴 스킬을 공유할지 물었습니다. 영상은 약 42초, 1600x1200입니다. 바꿔 쓸 시작 문장: "이 UX 사례를 4:3 애니메이션으로 만들어 줘. 문제, 설계 결정 세 가지의 전후 비교, 결과 순서로."

<a id="product-launch-11"></a>
### 49. 쇼릴 스타일 40초 Distilbook 홍보 영상

작성자 [@ajith_io](https://x.com/ajith_io) · 40초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-11#product-launch-11)** · [원본 게시물](https://x.com/ajith_io/status/2103469807375208546)

Distilbook을 먼저 조사하게 한 뒤 포트폴리오 쇼릴 수준으로 40초 런칭 영상을 만들게 합니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-11#product-launch-11"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-11.webp" width="560" alt="쇼릴 스타일 40초 Distilbook 홍보 영상 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Research Distilbook.Make a dynamic 40-second motion graphics video on Distilbook that shows what an incredible motion designer you are. like it's your showreel - Go all out.
```

<a id="product-launch-12"></a>
### 50. 웹 자산을 긁어 만든 SaaS 런칭 영상

작성자 [@moritzkremb](https://x.com/moritzkremb) · 46초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-12#product-launch-12)** · [원본 게시물](https://x.com/moritzkremb/status/2103066071838466494)

유명 SaaS를 직접 고르고 웹에서 실제 이미지를 받아와 X 스타일 46초 홍보 영상으로 만듭니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-12#product-launch-12"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-12.webp" width="560" alt="웹 자산을 긁어 만든 SaaS 런칭 영상 – Claude Opus 5.5"></a>

**프롬프트:**

```text
I want you to create a highly professional SaaS product launch video. Go and find some SaaS, preferably just one that people know, so it's easier to identify with it. Pick that, and then make sure to get actual assets and images and all of that stuff from the internet. Turn it into these typical, very professionally edited, motion-graphics-styled product launch videos that you see people making on Twitter when they launch new SaaS products (which are showing off the features, the benefits, and all of these things).
```

<a id="product-launch-13"></a>
### 51. 조각이 모여 완성되는 TypingMind 로고 리빌

작성자 [@tdinh_me](https://x.com/tdinh_me) · 21초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-13#product-launch-13)** · [원본 게시물](https://x.com/tdinh_me/status/2103704250329301409)

요소들이 서서히 조립되며 TypingMind 로고가 드러나는 21초 전환 영상을 한 문장으로 요청했습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-13#product-launch-13"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-13.webp" width="560" alt="조각이 모여 완성되는 TypingMind 로고 리빌 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Create an impressive motion design video of a slow-reveal transition that assembles and eventually reveals the TypingMind logo.
```

<a id="product-launch-14"></a>
### 52. 코드베이스를 통째로 읽고 만든 Wrapscribe 홍보 영상

작성자 [@shribuilds](https://x.com/shribuilds) · 41초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-14#product-launch-14)** · [원본 게시물](https://x.com/shribuilds/status/2102827288190689364)

저장소 전체를 훑어 기능을 파악한 뒤 41초짜리 세련된 런칭 영상으로 엮어 내게 했습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-14#product-launch-14"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-14.webp" width="560" alt="코드베이스를 통째로 읽고 만든 Wrapscribe 홍보 영상 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Make a modern slick and punchy video for wrapscribe, check the wholebase to learn more about the features
```

<a id="product-launch-15"></a>
### 53. Kody 30초 홍보: 리서치부터 Dropbox 업로드까지

작성자 [@kentcdodds](https://x.com/kentcdodds) · 30초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-15#product-launch-15)** · [원본 게시물](https://x.com/kentcdodds/status/2103638102333858193)

쇼릴 프롬프트에 Kody 제품 조사를 붙이고, 여러 버전을 뽑아 Dropbox 저장 후 Discord로 링크를 보내게 했습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-15#product-launch-15"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-15.webp" width="560" alt="Kody 30초 홍보: 리서치부터 Dropbox 업로드까지 – Claude Opus 5.5"></a>

**프롬프트:**

```text
make a dynamic 30-second motion graphics video that shows what an incredible motion designer you are, like it's your showreel for a résumé. go all out. Topic: Kody. Goal: make it click for people.

Start with research. You make all decisions. Feel free to make multiple videos. Output to my Dropbox and message me on discord with links.
```

<a id="product-launch-16"></a>
### 54. 사운드를 갖춘 세로형 Lightspark 홍보 쇼츠

작성자 [@davidmarcus](https://x.com/davidmarcus) · 23초 · 9:16 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-16#product-launch-16)** · [원본 게시물](https://x.com/davidmarcus/status/2103275618045686217)

두 문장으로 바로 실전 투입 가능한 수준의 사운드 포함 세로형 소셜 홍보 영상을 요청했습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-16#product-launch-16"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-16.webp" width="320" alt="사운드를 갖춘 세로형 Lightspark 홍보 쇼츠 – Claude Opus 5.5"></a>

**프롬프트:**

```text
make a punchy and modern short video for social that promotes @lightspark capabilities. Needs to be production grade with sound
```

<a id="product-launch-17"></a>
### 55. 웹사이트 링크만 넘겨 만든 Presentify 런칭 영상

작성자 [@rampatra_](https://x.com/rampatra_) · 27초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-17#product-launch-17)** · [원본 게시물](https://x.com/rampatra_/status/2104134969622728835)

쇼릴 프롬프트에 Presentify 사이트 주소를 붙여 27초짜리 앱 홍보 영상으로 바꿨습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-17#product-launch-17"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-17.webp" width="560" alt="웹사이트 링크만 넘겨 만든 Presentify 런칭 영상 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Make a dynamic 15-30 second motion graphics video that shows what an incredible motion designer you are, like it's your showreel for a résumé. go all out.

It should be a launch video for http://presentifyapp.com, app store link -
```

<a id="product-launch-18"></a>
### 56. XML 구조화 120 BPM 단일 도형 UI 모핑 템플릿

작성자 [@verbove](https://x.com/verbove) · 20초 · 1:1 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-18#product-launch-18)** · [원본 게시물](https://x.com/verbove/status/2103483957266268381)

제품 정보와 8~12개 실제 UI 상태를 먼저 받아 커서 조작에 맞춰 끊김 없이 변형시키고 세 가지 비율로 동시 출력합니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-18#product-launch-18"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-18.webp" width="560" alt="XML 구조화 120 BPM 단일 도형 UI 모핑 템플릿 – Claude Opus 5.5"></a>

**프롬프트:**

```text
<inputs>
Ask me for:
• my product + URL
• 8–12 UI states that tell its story
• the real data shown in each state
• brand colors + fonts + accent color
• required formats (1:1, 16:9, 9:16)
</inputs>

<rules>
One HTML file. One canvas
One draw(t) function

No CSS transitions
No timers
No state carried between frames

One shape, never cut

Every state is the same element changing size, radius and color while the content swaps

A cursor drives the sequence with real clicks, typing and one drag

Real UI. Real data. No placeholders.

</rules>
<structure>
120 BPM grid

Something happens on every bea

logo → button → handle field → “is this you?” → loader → pin → globe filling with users → matches → tabs → RSVP → search → logo

</structure>

<motion>
Closed-form springs everywhere with only a tiny overshoot.

If a value changes target multiple times, sum one spring per change

Content enters after its container starts morphing and leaves before the next morph so text never overlaps

Use a short blur on transitions

Never fade black directly into the accent color. Move an accent element between states instead

Make tab indicators stretch by putting each edge on a different spring

Zoom the camera so every state fills the frame

Make the last frame equal the first so the whole thing loops
</motion>

<export>
First render one frame per beat as a contact sheet

Fix anything cramped or broken

Then render every frame in headless Chrome at 60fps, averaging 6 subframes for motion blur

Pipe into ffmpeg:
H.264 + yuv420p

Export all aspect ratios in parallel
</export>
```

<a id="product-launch-19"></a>
### 57. Git 브랜치 에셋으로 만든 Lovelee 아기돼지 9:16 티저

작성자 [@jackfriks](https://x.com/jackfriks) · 20초 · 9:16 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-19#product-launch-19)** · [원본 게시물](https://x.com/jackfriks/status/2103132260589338762)

새 브랜치의 돼지 캐릭터 에셋을 가져와 우체통에 러브레터를 보내는 세로형 단편 끝에 앱을 재치 있게 띄웁니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-19#product-launch-19"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-19.webp" width="320" alt="Git 브랜치 에셋으로 만든 Lovelee 아기돼지 9:16 티저 – Claude Opus 5.5"></a>

**프롬프트:**

```text
can you help me use the pig assets on new branch of lovelee to make a 9:16 short story animation with sound effects about the pig sending his partner love notes in the mailbox and make it fun and good tease app at end?
```

<a id="product-launch-20"></a>
### 58. 캐릭터에서 지구돋이까지 끊김 없이 변형되는 28초 의식의 흐름

작성자 [@leo_xiaolei](https://x.com/leo_xiaolei) · 28초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-20#product-launch-20)** · [원본 게시물](https://x.com/leo_xiaolei/status/2102724347446305104)

TypeScript와 Canvas 2D로 뉴런·프리즘·해바라기·은하·블랙홀 10개 장면을 크로스페이드 없이 모핑으로 잇습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-20#product-launch-20"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-20.webp" width="560" alt="캐릭터에서 지구돋이까지 끊김 없이 변형되는 28초 의식의 흐름 – Claude Opus 5.5"></a>

**프롬프트:**

```text
你现在是 Claude Opus 5.5，作为资深创意编程工程师（Creative Coder）、动态设计师（Motion Designer）与前端动画工程师。
你的任务是复现我所提供的参考视频中的视觉语言、节奏律动、转场逻辑以及整体氛围质感。
核心目标不是做一个常规网页。
核心目标是使用代码构建一部全程序化生成、具备电影质感且能够自动播放的动画短片。
最终成片应呈现出精致的手作动态设计（Motion Design）质感，而非一堆网页组件的拼接。
1. 项目目标
基于参考视频，构建一部时长 25–30 秒的程序化动画短片。
整段动画需串联多个视觉意象：
可爱角色
→ 神经元 / 电流脉冲结构
→ 三棱镜与彩虹色散
→ 几何色彩构型
→ 向日葵
→ 螺旋星系
→ 黑洞
→ 宇宙隧道
→ 地球升起（地出）
→ 回归角色
最核心的要求：
绝对不要做成互相割裂的幻灯片切换。
每一个场景都必须自然地在视觉上形变过渡至下一个场景。
运用手段包括：
形状渐变（Morphing）
粒子过渡（Particle transitions）
缩放过渡（Scale transitions）
镜头推进（Camera pushes）
径向展开过渡（Radial transitions）
溶解渗透（Dissolves）
实体到实体的几何形变（Object-to-object transformations）
色彩连续性（Color continuity）
运动动量延续（Motion continuity）
整部动画应当呈现为一次连贯流动的“意识流”。
2. 技术栈
技术选用：
Vite
TypeScript
HTML Canvas 2D
requestAnimationFrame
确定性时间轴系统（Deterministic timeline system）
程序化图形生成（Procedural graphics）
可复用的场景模块
仅在对以下视觉实现有实质性帮助时，才允许引入 Three.js：
星系
黑洞
地球
镜头景深
切勿无端引入重型依赖库。
除非有不可替代的理由，否则避免使用 React。
这是一项动画短片工程，而非 UI 应用。
3. 画布参数设定
设计基准分辨率：1920 × 1080
画面宽高比：16:9
目标帧率：30 FPS
动画必须支持自适应响应式缩放，同时严格保持 16:9 的设计坐标系。
必须正确处理 devicePixelRatio，确保动画在高分屏（Retina / High-DPI）上清晰锐利。
4. 视觉风格
参考范本具有插画风科普动画的质感。
目标视觉特征：
手绘质感
微带瑕疵的不规则形状
细微的线条抖动感（Line wobble）
柔和的肌理纹理
有机自然而非机械生硬的几何体
灵动俏皮却不失高级感
干净通透的构图
清晰鲜明的剪影造型
克制但极具表现力的配色方案
避免出现：
泛滥的通用 SaaS 插画风
扁平化企业图标感
冗余的 UI 界面元素
拟真写实风格（Photorealism）
赛博朋克美学
过度的霓虹光污染
千篇一律的 AI 生成式渐变
带有素材库库感的素材
5. 配色导向
主背景色：
暖奶油色 / 米白色
例如：#F2E8CF
深色宇宙场景：
深海蓝
暗紫色
近乎纯黑的夜空蓝
点缀高光色：
橙色
向日葵黄
紫罗兰
青色
洋红
柔红
克制且克制地使用渐变色。
色彩在不同场景间应保持过渡流动，而非突兀瞬变。
6. 肌理与质感
生成细腻的程序化纸张质感。
可选实现路径：
低透明度的随机噪点
背景亮度的细微不均
轻微的颗粒感叠加层（Grain overlay）
质感需清晰可感知，但绝不能喧宾夺主。
禁止加载体积庞大的纸张实拍贴图资源。
尽量全部采用程序化计算生成。
7. 动画时间轴
搭建统一的中控时间轴系统。
时间参考规划：
0.0s – 4.0s：角色登场
4.0s – 7.5s：神经元 / 电流脉冲网络
7.5s – 10.0s：三棱镜 / 光线色散
10.0s – 13.5s：色彩几何 → 向日葵
13.5s – 17.0s：向日葵 → 螺旋星系
17.0s – 20.5s：星系 → 黑洞
20.5s – 23.5s：黑洞 → 宇宙隧道 / 光柱
23.5s – 27.0s：地出（Earth Rise）
27.0s – 30.0s：回归角色
以上时间分配非死板硬性规定，若有助于增强视觉韵律与节奏感，可按需微调。
8. 场景 01 — 角色
时长： 约 0–4 秒。
绘制一个简洁可爱的矩形橙色小生物。
特征：
圆角矩形身体
小短腿
极简的面部特征
轻微不对称的手绘轮廓线条
亲和灵动的性格表现
动画细节：
小生物从画外缓缓走向画面中央。
行走动画需包含：
身体起伏颠簸（Bounce）
双腿交替摆动
轻微的身体倾角晃动
细腻的挤压与拉伸（Squash and stretch）
避免机械僵硬的匀速运动。
充分应用缓动曲线（Easing）与次级跟随动作（Secondary motion）。
场景尾声：
小生物对身旁浮现的事物产生反应。
该反应动作将直接触发下一阶段的转场。
9. 角色 → 神经元转场
不要生硬剪辑。
过渡方案：
角色身旁亮起一个微小的光点。
光点逐渐扩散放大。
细小的分支线开始从中抽枝蔓延。
镜头向前推近。
在逐渐膨胀铺展的网络对比下，角色身形显现得越来越小。
最终，神经元脉络结构铺满整个屏幕。
10. 场景 02 — 神经网络
时长： 约 4–7.5 秒。
具象化一种介于以下元素之间的视觉形态：
神经元 / 生物电 / 分支生物形态 / 闪电脉冲。
使用程序化分形/分支算法生成。
节点伴随脉冲呼吸。
信号流沿各个分支游走传导。
要求：
动态电脉冲流动
有机自然的分支几何体
微小的飞溅火花粒子
线条粗细富于节奏变化
兼具可控的随机感
切勿做成千篇一律的机器学习拓扑网络拓扑图。
它应当充满生物活力与能量感。
11. 神经元 → 三棱镜转场
选中其中一条极为明亮的电脉冲分支。
让这条分支逐渐拉直伸展。
流动其中的能量凝聚为一束纯净的白色光束。
神经网络的其余部分逐渐消隐在暗色背景中。
白光光束横穿画面。
精准投射射入一座三角形三棱镜。
12. 场景 03 — 三棱镜
时长： 约 7.5–10 秒。
绘制一个手绘透明感的三棱镜。
白光自一侧射入。
经三棱镜折射并色散为：
红、橙、黄、绿、青、蓝、紫。
不要只画死板固定的彩虹线。
需制作动态效果：
光束到达的冲击动态
三棱镜受光泛出的辉光
色散铺开的过程
细微的折射光线游移
柔和的光晕泛光（Bloom）
展开的光谱将作为承接后续画面的关键转场媒介。
13. 三棱镜 → 色彩几何
折射出的彩虹光束发生弯曲。
逐步转化为同心圆弧。
圆弧相互嵌套，化作多层旋转的同心圆环。
镜头向视觉中心推近。
三棱镜自然消隐退出视野。
14. 场景 04 — 色彩光环
时长： 约 10–11.5 秒。
构建层层嵌套的彩色同心圆环。
运动方式：
缓慢旋转
正反方向交错旋转
微弱的呼吸式缩放
有机微动的抖动摆动（Wobble）
圆环线条需带有轻微的手作不完美质感。
避免数学上绝对冷硬工整的圆周。
15. 光环 → 向日葵
缓慢改变圆环的几何拓扑结构。
外侧圆环渐变分离为独立的花瓣。
中心圆环转化为密布的向日葵葵花籽花盘。
黄色逐渐占据视觉主导。
整个演化形变过程需清晰可见。
避免使用透明度淡入淡出（Crossfade）的偷懒手法。
让观者能够直观看到一种几何形态如何演变为另一种生命形态。
16. 场景 05 — 向日葵
时长： 约 11.5–14 秒。
生成一朵风格化的程序化向日葵。
视觉构成：
明亮的金黄花瓣
温暖橙黄的花心
深色螺旋状排列的花籽
隐约可见的纤细花茎或植物形态
动画表现：
花瓣舒展盛放
轻柔的生命呼吸感
整体微微旋转
籽粒螺旋排列运动
若条件允许，葵花籽可采用斐波那契数列 / 黄金角分布算法生成。
17. 向日葵 → 螺旋星系
这将是整部短片视觉张力最强的转场之一。
向日葵中心加速旋转。
外围花瓣逐渐剥离脱散。
每一片花瓣解构为一颗发光的星尘粒子。
中心的花籽阵列向外螺旋扩张。
色调柔和渐次推移：
黄色
→ 橙色
→ 紫色
→ 深蓝
整朵向日葵无缝蜕变为一座旋转的旋涡星系。
切忌使用简单的画面叠化淡出。
18. 场景 06 — 螺旋星系
时长： 约 14–17 秒。
构建一座程序化生成的旋涡星系。
要求：
在性能允许的前提下布置成千上万个微型粒子
采用对数螺线 / 旋臂分布规律
极度明亮致密的星系核心
错落点缀的背景繁星
呈现深邃的空间纵深感
镜头缓慢向前推进
整体缓慢转动
粒子需拥有丰富的透明度梯次与大小半径。
避免机械匀质的死板星点分布。
使用带有固定种子（Seeded Random）的随机算法，确保每次播放呈现的画面细节完全一致。
19. 星系 → 黑洞
星系中心区域的自转角速度逐渐加快。
中央区域急剧暗沉塌缩。
周围粒子开始加速环绕运转。
沿切线方向将运动的粒子微微拉伸拖尾。
中央的纯黑视界向外扩张。
整个星系逐步转化为狂暴的吸积盘。
20. 场景 07 — 黑洞
时长： 约 17–20.5 秒。
构建一座风格化的黑洞。
要素：
吞噬一切的纯黑球体核心
炽热发光的吸积盘
橙金交织的内层强光
紫蓝晕染的外围辉光
沿弯曲引力轨迹运动的粒子流
可选实现：做近似引力透镜效果的视觉扭曲。
无需苛求物理层面上严格精确的广义相对论模拟。
以呈现上乘的视觉美感为第一优先级。
镜头向视界面缓慢平稳推近。
21. 黑洞 → 宇宙隧道
镜头彻底穿透坠入中心黑暗。
吸积盘受透视拉伸拉长为同心光环。
周围星尘被径向拉伸成向外散射的放射线。
营造出跃入时空隧道的穿梭沉浸感。
22. 场景 08 — 宇宙隧道
时长： 约 20.5–23.5 秒。
构建由同心发光环或粒子光环构成的深邃通道。
镜头高速向前飞行穿梭。
重点注意：
严禁使用老套庸俗的科幻“超空间跃迁（Hyperspace）”特效。
严格维系短片一贯的插画手绘风味。
临近该段尾声：
通道中央骤然凝聚为一束笔直刺目的白色垂直光柱。
23. 隧道 → 地球转场
这道垂直光柱横向延展放平。
其底边下沉拉平，化作一条地平线。
地平线下方的大片幽黑转化为静谧的月球表面。
一抹深邃纯净的幽蓝辉光在地平线后方缓缓漫溢升腾。
24. 场景 09 — 地出（Earth Rise）
时长： 约 23.5–27 秒。
呈现一幅电影质感的大幅画面：一颗蔚蓝星球自幽暗的月球地平线后缓缓升起。
地球细节包含：
泛着光晕的蔚蓝大气层
高度概括简化的云气流动
提炼简化的陆地轮廓
细腻柔和的外缘辉光
除非绝对必要，否则严禁使用外部实拍 NASA 图片贴图。
优先采用纯代码程序化 / 矢量风格化方式渲染。
月表前景保持绝大部分深邃剪影。
匹配极度舒缓沉稳的运镜节奏。
此处应作为整部影片中最空灵宁静的高光时刻。
25. 地球 → 角色转场
镜头快速向地球表面的一处极亮星斑推近。
那抹幽蓝辉光凝聚为一颗极小的球形光点。
光球进一步缩小。
背景底色褪去深黑，无缝褪回最初温润的暖奶油色。
光点轻盈落在了最初那只小生物的身旁。
镜头缓缓拉远回撤。
26. 尾声终幕
画面回归最初那只橙色小生物。
小生物转过头，注视着身旁落下的微光小点。
反应动作建议：
眨一眨眼睛
露出微笑

轻轻雀跃蹦跳一下
```

<a id="product-launch-21"></a>
### 59. 내 로고와 X 배너로 만든 15초 계정 홍보 영상

작성자 [@fire_ozgur](https://x.com/fire_ozgur) · 15초 · 4:5 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-21#product-launch-21)** · [원본 게시물](https://x.com/fire_ozgur/status/2103459971174130104)

개인 로고와 X 커버 이미지를 첨부해 계정 홍보용 15초 모션 그래픽을 만들어 달라는 터키어 요청입니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-21#product-launch-21"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-21.webp" width="320" alt="내 로고와 X 배너로 만든 15초 계정 홍보 영상 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Ne kadar iyi bir grafik tasarımcısı olduğunu bilmek istiyorum. Bana bunu kanıtlamak için 15 saniyelik bir hareketli grafik videosu hazırlamanı istiyorum. Benim hesabımla ilgili bir tanıtım yapmanı istiyorum. Logo'mu ve  X'te kapak resmimi paylaşıyorum, bunları da kullan.
```

<a id="product-launch-22"></a>
### 60. 월 방문자 100만 달성 MotionSites AI 런칭 영상

작성자 [@viktoroddy](https://x.com/viktoroddy) · 54초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-22#product-launch-22)** · [원본 게시물](https://x.com/viktoroddy/status/2103802280617402509)

출시 8개월 만에 월 방문자 100만 명을 넘겼다는 한 문장만으로 54초짜리 성과 홍보 영상을 만들었습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-22#product-launch-22"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-22.webp" width="560" alt="월 방문자 100만 달성 MotionSites AI 런칭 영상 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Create a launch video for MotionSites AI, just hit 1 million monthly visitors after 8 months after launch.
```

<a id="product-launch-23"></a>
### 61. 끊김 없는 2D UI 모핑 런치 필름

작성자 [@twoclipping](https://x.com/twoclipping) · 15초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-23#product-launch-23)** · [원본 게시물](https://x.com/twoclipping/status/2104022075782332440)

130 BPM 비트에 맞춰 무지갯빛 입력창 글로우와 버튼·카드가 컷 없이 변형되는 15초 60fps 2D 모션 영상.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-23#product-launch-23"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-23.webp" width="560" alt="끊김 없는 2D UI 모핑 런치 필름 – Claude Opus 5.5"></a>

**프롬프트:**

```text
<direction>
A 15 second product launch film, 1920x1080 at 60fps, 2D only, one continuous take. Every scene is made out of the previous one: nothing fades, blurs or cuts. Objects change shape instead: text rises out of a mask line, buttons grow into pages, a color floods out of one object and later shrinks back into another. The camera makes one move per scene on eased keyframes and never zooms in and out back to back.
Look: warm white canvas #f5f5f2, black UI #0e0e10, lime accent #cdf24f, one orange #ff6a2a, a blue send button #2f6bff. An Apple Intelligence style iridescent glow (a rotating conic gradient of pink, orange, lime, cyan and violet, blurred) around the input. Real food photography on dark cards. Geist for UI, a serif for the product name on the end card.
Banned: crossfades, blur-ins, 3D, particles, camera moves that reverse direction, holds longer than 1s, anything that looks like a template.
</direction>

<structure>
130 BPM, 32 beats (14.8s). The song starts 12 beats before its drop.
Beats 0-6, ask: close on the glowing composer (about 3x zoom, a slow push). The request types on three fixed lines with a real keystroke rhythm:
```

<a id="product-launch-24"></a>
### 62. 원샷 4K 제품 홍보 영상 Stuff

작성자 [@austnstuff](https://x.com/austnstuff) · 15초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-24#product-launch-24)** · [원본 게시물](https://x.com/austnstuff/status/2104020914413441103)

짧은 한 줄 프롬프트만으로 첫 시도에 완성한 15초 4K 제품 프로모션 모션 영상.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-24#product-launch-24"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-24.webp" width="560" alt="원샷 4K 제품 홍보 영상 Stuff – Claude Opus 5.5"></a>

**프롬프트:**

```text
make a 15-second promo video for Stuff"

‼️‼️‼️‼️

this is one of those moments where the world will never be the same
```

<a id="product-launch-25"></a>
### 63. 아카이브 필름·3D 버튼 브랜드 필름

작성자 [@notdwd](https://x.com/notdwd) · 55초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-25#product-launch-25)** · [원본 게시물](https://x.com/notdwd/status/2103995183255998633)

아카이브 영상과 2000년대 웹페이지, 필름 그레인 속에 단 하나의 3D 엠보싱 버튼만 컬러로 살린 55초 브랜드 필름.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-25#product-launch-25"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-25.webp" width="560" alt="아카이브 필름·3D 버튼 브랜드 필름 – Claude Opus 5.5"></a>

**프롬프트:**

```text
), a public-domain archival clip of the old way of doing it (http://archive.org Prelinger), an archived web page from ~2000 where people asked for things (Wayback Machine), a royalty-free song ~100-120 BPM with a real drop (Mixkit, free for commercial use), and a free ElevenLabs key for the narrator (premade voices only).
</inputs>

<direction>
An a16z x Content Rewards brand film, ~55s. It sells one feeling and one idea, never features. Real archival and real web pages, never stock footage, never product screens, never fake UI. One hero object: a 3D button with the logo embossed into it, the ONLY saturated colour in the film. Everything else white, silver, cream and archival black. Small white captions that light up word by word on the narrator's timestamps. Film texture: fresh grain every frame, halation on bright edges, soft vignette, warm lifted blacks. The brand appears at the end, never before.
Banned: stock footage, dashboards, chat UIs, feature tours, cards without real profile pictures, wobbly
```

<a id="product-launch-26"></a>
### 64. 20초 초고속 SaaS 런치 영상

작성자 [@RatheeJaisal](https://x.com/RatheeJaisal) · 20초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-26#product-launch-26)** · [원본 게시물](https://x.com/RatheeJaisal/status/2103774864742154698)

founder.page 브랜드 톤에 맞춰 핵심 기능을 20초 안에 속도감 있게 압축해 낸 원샷 런치 비디오.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-26#product-launch-26"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-26.webp" width="560" alt="20초 초고속 SaaS 런치 영상 – Claude Opus 5.5"></a>

**프롬프트:**

```text
build me a beautiful launch video 20 seconds or under that shows all our key features, make it fast paced and fit our brand
```

<a id="product-launch-27"></a>
### 65. 오픈소스 브라우저 스킬 README 히어로 영상

작성자 [@hqmank](https://x.com/hqmank) · 23초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-27#product-launch-27)** · [원본 게시물](https://x.com/hqmank/status/2103831140033241156)

오픈소스 jev-browser-skill의 GitHub README 상단용으로 배경음악까지 함께 뽑아낸 23초 모션 런치 영상.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-27#product-launch-27"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-27.webp" width="560" alt="오픈소스 브라우저 스킬 README 히어로 영상 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Make a dynamic 20-second motion graphics launch video for my open-source project jev-browser-skill ('Give a site. Write a goal. Jev clicks.'), like it's the hero video on its GitHub README. Go all out.
```

<a id="product-launch-28"></a>
### 66. 30초 고몰입 제품 설명 모션 템플릿

작성자 [@sudo_kiran](https://x.com/sudo_kiran) · 30초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-28#product-launch-28)** · [원본 게시물](https://x.com/sudo_kiran/status/2103761658745335993)

탄탄한 스크립트와 컬러 디자인, 음악을 강조해 반복 시청을 유도하는 30초 제품 설명 프롬프트 템플릿.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-28#product-launch-28"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-28.webp" width="560" alt="30초 고몰입 제품 설명 모션 템플릿 – Claude Opus 5.5"></a>

**프롬프트:**

```text
create best motion graphics explainer of the (your product) with very good script and good design colors and good music make sure the video should be incredible and people should feels like watch it many times.. it has to be in 30 seconds good and very intresting, it has to be best of the best of the best of the best video
(product link)
```

<a id="product-launch-29"></a>
### 67. 브랜드 컨텍스트를 입힌 Quetzal SaaS 쇼릴

작성자 [@miskinho_](https://x.com/miskinho_) · 15초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-29#product-launch-29)** · [원본 게시물](https://x.com/miskinho_/status/2103847584531956105)

스타트업 디자인 패턴과 맥락을 함께 전달해 브랜드 톤을 정교하게 살려낸 15초 Quetzal 모션 영상.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-29#product-launch-29"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-29.webp" width="560" alt="브랜드 컨텍스트를 입힌 Quetzal SaaS 쇼릴 – Claude Opus 5.5"></a>

**프롬프트:**

```text
make  1 dynamic 15-second motion graphics video that shows what an incredible motion designer you are, like it's your showreel for Quetzal. go all out."

Un consejo eso sí:

Si lo hacéis para vuestro SaaS/empresa, aseguraos de darle todo el contexto y patrones de diseño a Claude para que pueda aproximar vuestro estilo de marca

Dudo que salga igual de bien si no puede acceder a ese contexto

Este vídeo se publicará más tarde desde el perfil oficial de la startup pero ya lo puedo utilizar para promocionar Quetzal

Estoy ahora mismo construyendo el workflow para que cualquiera lo pueda usar y crear vídeos así desde la app

Voy a ir subiendo estas cosas y documentando el crecimiento mi startup. 

Sé que me he metido en un fregado gordo pero bueno creo que valdrá la pena y el producto es realmente bueno
```

<a id="product-launch-30"></a>
### 68. 웹 동작 분석 기반 76초 Remotion 제품 쇼케이스

작성자 [@lester_tyy](https://x.com/lester_tyy) · 76초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-30#product-launch-30)** · [원본 게시물](https://x.com/lester_tyy/status/2103733819568480587)

대상 웹사이트의 작동 방식을 먼저 분석한 뒤 Remotion으로 76초 분량의 제품 쇼케이스를 원샷 제작한 사례.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-30#product-launch-30"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-30.webp" width="560" alt="웹 동작 분석 기반 76초 Remotion 제품 쇼케이스 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Study how this https://experiments.cloudjoi.com works and use Remotion to make a product showcase video.
```

<a id="product-launch-31"></a>
### 69. 100% 코드 합성 2분 AI 역사 다큐 예고편

작성자 [@aimer17_x](https://x.com/aimer17_x) · 120초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-31#product-launch-31)** · [원본 게시물](https://x.com/aimer17_x/status/2104099543839343079)

샘플이나 외부 이미지 없이 모든 프레임과 웅장한 사운드트랙을 코드로 합성해 60fps로 엮은 120초 AI 역사 다큐.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-31#product-launch-31"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-31.webp" width="560" alt="100% 코드 합성 2분 AI 역사 다큐 예고편 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Make a cinematic 2-minute video on the history of artificial intelligence, titled "Building the Brain: A History of Artificial Intelligence." Make it epic and emotional, like a documentary trailer. Go all out.

Compose the soundtrack yourself, fully synthesized in code. No samples, no audio files, no VST instruments. Cut the visuals to the music.

1920x1080, 60fps. No downloaded images or footage, every frame generated in code. Render the final video with the music mixed in as an MP4 and save it [here] (your preferred file location).
```

<a id="product-launch-32"></a>
### 70. /brag 스킬로 1시간 만에 뽑은 81초 제품 데모

작성자 [@VisheshBaghell](https://x.com/VisheshBaghell) · 81초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-32#product-launch-32)** · [원본 게시물](https://x.com/VisheshBaghell/status/2103772327146119508)

/brag 스킬을 활용해 사이트의 모든 핵심 기능과 수치 성과를 깔끔하게 강조한 81초 제품 데모 영상.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-32#product-launch-32"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-32.webp" width="560" alt="/brag 스킬로 1시간 만에 뽑은 81초 제품 데모 – Claude Opus 5.5"></a>

**프롬프트:**

```text
build me a product demo for my site using /brag skill. make sure to emphasize on all features
```

<a id="product-launch-33"></a>
### 71. 120 BPM GLSL AI 오브 UI 모핑 컨셉

작성자 [@listudio](https://x.com/listudio) · 16초 · 1:1 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-33#product-launch-33)** · [원본 게시물](https://x.com/listudio/status/2104162483888062945)

진줏빛 GLSL 음성 오브와 커서 클릭이 하나의 흰색 UI 형태를 120 BPM 비트에 맞춰 끊임없이 변형시키는 16초 루프.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-33#product-launch-33"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-33.webp" width="560" alt="120 BPM GLSL AI 오브 UI 모핑 컨셉 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Ask me for: the task the AI agent completes for the user (default: plan + book a 3-day Kyoto trip), the palette (default: warm-gray canvas #E6E3DE, pure black/white UI, the orb is the only colored thing — pearl iridescent blue → violet → peach), and a royalty-free song around 120 BPM (search Mixkit yourself, measure BPM with numpy, show me 3 candidates with preview links before downloading the full track). Use AskUserQuestion, max 4 questions per round, recommended option first. Dribbble-level UI concept motion for an AI chat agent tool. One white shape, never cut: every state is the same element morphing its size, radius and color while its content swaps with a short blur. The star is a GLSL "AI orb" (fluid, breathing, iridescent blob — like the ChatGPT / Siri voice orb) that lives OUTSIDE the shape as a continuity element and changes role through the film: idle hero → reacts to voice while listening → shrinks into the input bar as an avatar → swirls faster while thinking → avatar on the answer → blooms when the task completes → back to idle. A cursor drives every change with real clicks and drags. One clean UI font (Geist). Springs everywhere, a tiny overshoot at most. The camera zooms so each state fills ~60–75% of the frame. The orb pulses subtly on every beat. The last frame is the first frame, so it loops. Banned: bouncy easing, particle bursts, glows or gradients on UI chrome (the orb is content, not chrome), mismatched icon strokes, dead time, anything that looks like a template. 120 BPM, 8 bars = 32 beats = 16s, something happens on every beat (beat n at (n-1)*0.5s): Bar 1: orb idle, cursor approaches | click orb → shape stretches into a "LISTENING" pill, orb moves to its left and wobbles with a syllable envelope | live transcript types "Plan 3 days in Kyoto" | "…under 1,500, the value rolls live | drag past the 1,248 "cheapest plan" Bar 6: slider → black swipe-to-confirm "Book trip · $1,248" | grab the knob, drag right | past the end → rubber band | release → snaps to the end, arrow becomes a spinner Bar 7: → toast "Trip booked" | chips "Flights ✓" "Ryokan ✓" pop in | orb blooms (color + scale) | toast collapses toward the orb Bar 8: shape fades, orb grows back to hero size | settles | breathes on the beat, cursor drifts out | back to idle (loop) 1. One self-contained HTML file, square 1440x1440, fonts and audio-free assets inlined as data URIs. Every style is computed from time inside a pure `seek(t)`: no CSS transitions, no timers, no state carried between frames, never create tracks inside seek. 2. Springs are closed-form step responses. A value that changes target many times is the sum of one spring per change; to loop, take the LAST target as the start value and also add the spring tails of the previous two cycles (t + L, t + 2L) so position AND velocity match at the seam. Damping ratio ≥ 0.72. 3. Content layers have their own enter/exit windows: exit lands exactly on the beat, enter starts ~80ms later (opacity + ~12px screen blur + 0.965→1 scale), or text overlaps. 4. Drags are direct manipulation: while held, the value = start + (cursorX − cursorX at press); past a limit apply rubber(over, R) = R·(1 − e^(−over/R)); on release a free spring runs from the release position AND velocity to the snap target. Cursor waypoints are [departure time, x, y] on a spring; the final waypoint equals the first so the cursor's position and speed are continuous across the loop. 5. The orb: WebGL fragment shader drawn on an OFFSCREEN 640×640 canvas, then synchronously drawImage'd into a visible 2D canvas inside seek (screenshotting the WebGL canvas directly is unreliable headless). Time must be periodic: uniforms (cos, sin)(2π·k·t/L) with integer k (e.g. k=2 and k=5), never raw t. Silhouette radius = 0.74 + amp·noise(direction·1.4 + T) sampled on the unit direction vector (no center seam); surface = low-frequency domain-warped 3D noise on the sphere normal → large smooth color bands; 16% pearl white, a bright inner core, a small sharp specular (pow 70), a pale lilac fresnel rim; darker lower half for volume; soft elliptical shadow under the idle orb. Uniforms: amp (idle 0.08, + syllable envelope while listening, + a bit while thinking), think (stronger/faster warp), bloom (completion color burst). Keep ≤5 noise calls per pixel. 6. Audio: analyze the song with numpy (spectral-flux onset, phase-locked BPM, downbeat by kick + chroma change, per-bar RMS). Start on the downbeat of a full-energy 8-bar phrase so the audio loop lands on a phrase boundary. Large analysis windows estimate beats ~15–25ms early: re-measure the cut with a 256-sample window and shift the start until the median residual is < 2ms. Crossfade the last 60ms with the 60ms before the start. Synthesize UI sounds with numpy (click, send swoosh, grab/drop, tick, success, chime) and place each by its MEASURED PEAK on the event time; multi-note sounds keep the first note loudest. 7. Render with Playwright Chromium: 4 subframes per frame spread over half a frame (180° shutter, centered on the frame time), 16 parallel workers. After each seek, await two requestAnimationFrames before the screenshot; do NOT use screenshot(animations='disabled'). Because the scene uses WebGL, launch with --use-gl=angle --use-angle=swiftshader --enable-unsafe-swiftshader --disable-gpu-watchdog (the default SwiftShader-Vulkan path loses the WebGL context most of the time). Convert any RGBA screenshot to RGB. 8. Encode with ffmpeg: -reinit_filter 0, tmix=frames=4 then select every 4th frame, 60fps, libx264 -crf 10 -x264-params aq-mode=3, AAC 256k, -t exactly the duration. Verify which subframes tmix actually averages on your ffmpeg version before choosing the select offset. Also make a crf 20 share version and a 3× looped copy. 9. Before the full render: render one frame on each beat and one 0.3s after it, tile them into contact sheets, and fix anything off the grid, cramped, clipped, unreadable, or with the orb missing. Then spot-check transition frames at full resolution. 10. Verify and report: t=0 and t=L screenshots are pixel-identical; frame count = 960 and video/audio are exactly 16.000s; seam frame-diff is the same order as its neighbors; no RGBA subframes; beat offset of the final audio < 10ms; sample the idle frames to confirm the orb is present in every one. - smoothstep(e0, e1, x) with e0 > e1 is undefined in GLSL — SwiftShader returns 0 and the orb vanishes. Always write 1.0 - smoothstep(lo, hi, x). - A heavy shader on software GL triggers the GPU watchdog (CONTEXT_LOST_WEBGL): keep the canvas at 640² and the noise count low; listen for console context-loss messages in every test. - Never put will-change on anything the camera scales, or text renders blurry. - Followers (the orb, avatars) use a slightly slower spring than the shape so they never get clipped by its edge. - Layer order: anything with a background plate goes BEFORE the text/icons that sit on it. - Don't override a centering translate() with an animated transform — wrap it in a layer instead. - ffmpeg -shortest can drop the last frame; set -t explicitly. - Make the last frame identical to the first, cursor position and speed included, or the loop stutters. Ask me for the inputs, prototype the orb shader alone first (render t=0, t=4, t=8 and prove t=0 == t=16 pixel-for-pixel, with no context loss across 8 fresh page loads), then show me the state list on the 8-bar beat grid as a table and wait for my OK before writing the full scene.
```

<a id="explainer"></a>
## 🧑‍🏫 설명 영상

> 30초 레시피부터 12분 강의까지 다양한 강의와 과학 해설입니다. · 25개

<a id="explainer-01"></a>
### 72. Manim 미분 강의와 edge-tts 내레이션

작성자 [@LinearUncle](https://x.com/LinearUncle) · 457초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-01#explainer-01)** · [원본 게시물](https://x.com/LinearUncle/status/2103128559174971663)

도구(Manim)와 음성(edge-tts)을 지정하고 예시를 요구했으며, 길이를 안 줘서 7.6분으로 짰습니다.

https://github.com/user-attachments/assets/06ee4703-b1d8-4b89-9806-6ccfcc04e775

**프롬프트:**

```text
请用Manim给我制作一个导数概念学习的视频，要求通俗易懂，并且有例子，引人思考。配音使用edge-tts
```

<a id="explainer-02"></a>
### 73. 12분짜리 Transformer 해설 영상

작성자 [@dotey](https://x.com/dotey) · 732초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-02#explainer-02)** · [원본 게시물](https://x.com/dotey/status/2103683057689522564)

대상(고등학생)과 깊이를 알리고 도구를 자유롭게 허용해 길이와 구성을 모델이 정했습니다.

https://github.com/user-attachments/assets/313fdcf3-12cc-4970-b641-6582f3e24cc1

<sub>앞 4분만 담았습니다. 전체 영상: [apiko.app](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-02#explainer-02)</sub>

**프롬프트:**

```text
帮我用js制作一个视频，主题是：什么是 Transformer
要深入浅出，让高中生也能看得懂，不仅high level说的清楚，也要有细节，包括注意力机制，甚至一些数学概念

你可以用任何工具或者安装工具，可以联网检索

请给我惊喜
```

<a id="explainer-03"></a>
### 74. 프레임 렌더링으로 만든 중국 문명사 대서사

작성자 [@dotey](https://x.com/dotey) · 217초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-03#explainer-03)** · [원본 게시물](https://x.com/dotey/status/2103964025683927166)

감독 브리프식 요청: 음악이 시계, 박자 격자와 샷 표를 먼저, 연대는 검증 후 납품.

https://github.com/user-attachments/assets/9beec9a4-7735-4d36-9639-0bd007dfe4f0

**프롬프트:**

```text
做一支史诗编年片《中华文明史》，可以写代码逐帧渲染，再用 ffmpeg 合成。
配乐当时钟：五声调式，乐器从骨笛、编钟一路演进到管弦，BPM 随年代加快，所有切点踩拍。
宣纸白描和玄底泥金两种画风交替；每卷一个主色和一套随时代演变的纹样（彩陶纹 → 饕餮纹 → 云气纹 → 卷草纹 → 缠枝纹 → 回纹）。
每镜一个按词组出现的书法大字关键词，配一幅线稿。全片 HUD：左上朱印卷号，右侧竖排朝代名，底部卷轴时间尺和年份计数。
卷交界用朱印盖下、鼓钟重击的冲击转场。先定拍点网格和分镜表，再渲染。
地图只画示意，不画近现代真实人物，年代核对后再交付。
```

<a id="explainer-04"></a>
### 75. 서로 다른 아홉 화풍으로 설명하는 재귀

작성자 [@emollick](https://x.com/emollick) · 75초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-04#explainer-04)** · [원본 게시물](https://x.com/emollick/status/2103688362960019567)

개념 하나와 구조 규칙 하나: 구간마다 화풍을 바꿉니다.

https://github.com/user-attachments/assets/4bc7e2c6-51f1-49da-be45-a9c38c69ca4c

**프롬프트:**

```text
A video explaining recursion, where every explanation about recursion has a radically different video style, make this self-referential & clever & fast moving.
```

<a id="explainer-05"></a>
### 76. 사진 한 장으로 만든 네그로니 레시피 영상

작성자 [@Ror_Fly](https://x.com/Ror_Fly) · 30초 · 1:1 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-05#explainer-05)** · [원본 게시물](https://x.com/Ror_Fly/status/2102853258582880547)

사진 한 장을 주고 30초짜리 HTML 레시피 애니메이션을 받는 평이한 요청입니다.

https://github.com/user-attachments/assets/c3f7b71d-0a82-42db-8b20-b4babda1ed6e

**프롬프트:**

```text
We're going to try a little test. Do you think you could render a recipe motion graphic animation using javascript or html (w/e you think will produce the best) to show the full recipe from start to finish (empty glass to completed cocktail) - Explainer video style - Showing the recipe ingreidents + measurements as they're going into the cup. Should be a 30s video.
```

<a id="explainer-06"></a>
### 77. 분해해 볼 수 있는 래프터 3 로켓 엔진

작성자 [@konstantinsaifo](https://x.com/konstantinsaifo) · 35초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-06#explainer-06)** · [원본 게시물](https://x.com/konstantinsaifo/status/2104094723887501736)

단면을 열고 흐름을 따라가고 추력을 조절하는 웹 페이지를 35초로 화면 녹화했습니다.

https://github.com/user-attachments/assets/6f9b3002-f4d6-4e27-8d99-e205813de824

**만든 방법(작성자가 프롬프트를 공개하지 않음):**

작성자는 Claude Opus 5.5에게 로켓 엔진의 원리를 설명하는 인터랙티브 래프터 3 모델을 브라우저에서 만들게 했습니다. 단면을 열고, 두 추진제가 터보펌프를 지나는 길을 따라가고, 추력을 올려 충격 다이아몬드가 움직이는 모습을 볼 수 있습니다. 영상은 이 페이지의 화면 녹화로 약 35초입니다. 바꿔 쓸 시작 문장: "이 기계의 원리를 설명하는, 분해해 볼 수 있는 브라우저 인터랙티브 모델을 만들어 줘."

<a id="explainer-07"></a>
### 78. 종이 오리기풍 쌍둥이 역설, Canvas 1395프레임

작성자 [@masahirochaen](https://x.com/masahirochaen) · 47초 · 1:1 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-07#explainer-07)** · [원본 게시물](https://x.com/masahirochaen/status/2102722719502704941)

전부 Canvas로 그려 약 2분 만에 렌더링한 일본어 상대성이론 해설입니다.

https://github.com/user-attachments/assets/f79740bb-eb2c-4372-9b7d-fd24a53ca882

**만든 방법(작성자가 프롬프트를 공개하지 않음):**

프롬프트는 인기 예시 링크와 짧은 지시뿐이었습니다. Claude Code와 Opus 5.5가 Canvas로 종이 오리기풍 프레임 1395장을 그리고, JavaScript로 음악과 효과음을 만든 뒤 MP4로 변환했습니다. 렌더링은 약 2분, 영상은 46초, 1080x1080입니다. 바꿔 쓸 시작 문장: "특수상대성이론을 45초로 설명해 줘. 종이 오리기 스타일, 모든 프레임은 Canvas로, 소리도 코드로 만들어."

<a id="explainer-08"></a>
### 79. 3Blue1Brown 스타일 오토인코더 해설

작성자 [@ng169onX](https://x.com/ng169onX) · 335초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-08#explainer-08)** · [원본 게시물](https://x.com/ng169onX/status/2103183904563998809)

Manim 애니메이션, 실제로 학습시킨 MNIST 모델, 복제한 내레이션이 든 약 5분 반짜리 영상입니다.

https://github.com/user-attachments/assets/028010a1-7874-44ad-a3a2-e88605d180c4

**만든 방법(작성자가 프롬프트를 공개하지 않음):**

작성자는 짧은 프롬프트 하나만 주었고, Manim 애니메이션과 MNIST로 실제 학습한 모델의 숫자, 로컬 음성 모델로 복제한 내레이션, 자체 음악이 들어간 약 5.5분 영상을 얻었다고 합니다. 게시물 도달 수가 낮아 공개된 세부 정보는 적습니다. 바꿔 쓸 시작 문장: "이 논문을 Manim으로 3Blue1Brown 스타일로 설명해 줘. 실제 학습한 예시와 내레이션 포함."

<a id="explainer-09"></a>
### 80. 코드만으로 만든 3분짜리 AI 역사

작성자 [@kimmonismus](https://x.com/kimmonismus) · 180초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-09#explainer-09)** · [원본 게시물](https://x.com/kimmonismus/status/2102844654169575547)

React/TypeScript 약 7,400줄, 이미지는 모두 SVG와 Canvas, 오픈소스 음성을 썼습니다.

https://github.com/user-attachments/assets/644e1b2a-c2b0-45d1-8782-67055943c599

**만든 방법(작성자가 프롬프트를 공개하지 않음):**

영상 전체를 Claude Code가 Remotion으로 작성했습니다. React와 TypeScript 약 7,400줄, 모든 이미지는 SVG와 Canvas로 그렸고 내레이션은 오픈소스 음성, 음악은 Python으로 합성했습니다. 작성자는 약 한 시간, 주간 한도의 7%를 썼다고 하며 결과는 3분, 1920x1080입니다. 바꿔 쓸 시작 문장: "Remotion으로 AI 역사 3분 영상을 만들어 줘. 스톡 영상과 이미지 생성 없이 전부 코드로 그려."

<a id="explainer-10"></a>
### 81. 에이전트가 밤새 다듬은 블랙홀 렌즈 실험실

작성자 [@Voxyz_ai](https://x.com/Voxyz_ai) · 22초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-10#explainer-10)** · [원본 게시물](https://x.com/Voxyz_ai/status/2103117246860345550)

작성자가 자는 동안 세 번의 검토와 수정이 돌았고, 검토자가 우선순위를 매기고 수정자가 고쳤습니다.

https://github.com/user-attachments/assets/da053832-0663-4fa0-be0c-2ca1cd5bbf7a

**만든 방법(작성자가 프롬프트를 공개하지 않음):**

프롬프트 하나로 인터랙티브 블랙홀 페이지 초판을 만든 뒤, 매 라운드마다 검토자 둘이 문제를 P0~P2로 매기고 한 에이전트가 고치는 워크플로를 세 번 돌렸습니다. 전체 과정은 약 5시간 반이고, 영상은 결과물을 22초, 4K로 녹화한 것입니다. 바꿔 쓸 시작 문장: "인터랙티브 페이지로 만들고, 검토자 둘이 등급별 문제를 적고 세 번째가 P0를 고치는 라운드를 세 번 돌려 줘."

<a id="explainer-13"></a>
### 82. 인물 영상을 우하단 PIP + 라인아트 B-roll 세로 쇼츠로

작성자 [@AxtonLiu](https://x.com/AxtonLiu) · 84초 · 9:16 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-13#explainer-13)** · [원본 게시물](https://x.com/AxtonLiu/status/2102827887732932956)

원본 음성과 자막을 살린 채 화자를 우하단 원형 PIP로 줄이고, 말하는 개념에 맞춰 선화 B-roll을 입힙니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-13#explainer-13"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/explainer-13.webp" width="320" alt="인물 영상을 우하단 PIP + 라인아트 B-roll 세로 쇼츠로 – Claude Opus 5.5"></a>

**프롬프트:**

```text
把 short-1.mp4 做成一条新的竖屏短片 short-1-v5.mp4：

1. 我的人像缩小成右下角的圆形画中画，能看清我在讲话，不遮字幕。
2. 主画面换成一段动画 B-roll，跟着我讲的内容走：我说到哪个概念，画面就画哪个概念。风格轻松有趣，线稿动画就可以，不要写实。
3. 原声、原字幕、时长都不变。
```

<a id="explainer-14"></a>
### 83. LLM 입력·출력 컨텍스트 창 작동 원리 애니메이션

작성자 [@joaoli13](https://x.com/joaoli13) · 101초 · 5:4 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-14#explainer-14)** · [원본 게시물](https://x.com/joaoli13/status/2102805376466891137)

크기가 다른 입력·출력 컨텍스트 창과 생성된 응답이 다시 입력으로 붙는 과정을 JS와 포르투갈어 라벨로 풀어냈습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-14#explainer-14"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/explainer-14.webp" width="560" alt="LLM 입력·출력 컨텍스트 창 작동 원리 애니메이션 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Faça uma animação javascript de como um LLM vai compondo na janela de contexto as perguntas do usuário e as respostas geradas. É importante diferenciar a janela de contexto de entrada da de saída, que normalmente possuem tamanhos diferentes, e deve-se mostrar também que a resposta que foi gerada na janela de contexto de saída é transferida e concatenada ào contexto  da janela de entrada. Deve ser claro e didático e pode ter labels em português

PROMPT2:

gere a animação no formato MP4 para download
```

<a id="explainer-15"></a>
### 84. 터미널에서 액션 촬영장으로 이어지는 기능 설명

작성자 [@daniel_mac8](https://x.com/daniel_mac8) · 29초 · 1:1 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-15#explainer-15)** · [원본 게시물](https://x.com/daniel_mac8/status/2103824976713306214)

터미널에서 ultracode 옵션을 고르는 장면으로 시작해 마스코트들이 액션 영상을 찍는 메타포로 전환됩니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-15#explainer-15"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/explainer-15.webp" width="560" alt="터미널에서 액션 촬영장으로 이어지는 기능 설명 – Claude Opus 5.5"></a>

**프롬프트:**

```text
I want to try something different here. You should act as a  world-class animator and create an animation to go along with an  X post that talks about how Ultra Code and Claude Code are now  much more relevant due to the efficiency of Opus 5.5. You can use it without annihilating your usage limits

the style of the video here
/Users/danielmcateer/Downloads/jvnZ3SyyxxajVatp.mp4

What I had in mind was start with Claude Code in the terminal from the first attached video, with me navigating to the 'ultracode' reasoning effort, then exploding into a scene where the Claude icon characters similar to what's in the second video are shooting an action video and it's representing using Claude Code dynamic workflows editing a video.
```

<a id="explainer-16"></a>
### 85. Magnific + Seedance로 만든 30초 도둑 추격 단편

작성자 [@magnific](https://x.com/magnific) · 30초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-16#explainer-16)** · [원본 게시물](https://x.com/magnific/status/2102742654308245802)

첨부 이미지를 첫 프레임과 화풍 기준으로 삼아 커피 마시던 경찰이 도둑을 쫓는 짧은 코미디를 완성했습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-16#explainer-16"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/explainer-16.webp" width="560" alt="Magnific + Seedance로 만든 30초 도둑 추격 단편 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Using Magnific, create a 30-second animated short with Seedance 2.5 Draft in 16:9.

Use the attached image as the opening frame and visual reference. Keep the character designs, animation style, colors, and lighting consistent.

The premise: a police officer’s coffee break is interrupted by a thief. Develop this into a complete mini-story with a clear setup, escalating action, and a funny payoff.

You decide how the story unfolds, including the camera angles, shot lengths, pacing, and transitions. Add music and synchronized sound effects, with minimal dialogue.
```

<a id="explainer-17"></a>
### 86. 색상환 중앙을 통과하며 설명하는 8가지 배색 원리

작성자 [@koldo2k](https://x.com/koldo2k) · 22초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-17#explainer-17)** · [원본 게시물](https://x.com/koldo2k/status/2104114329322704965)

12색상환이 돌아가며 각도·HEX 코드를 찍어 주고, 카메라가 원 안으로 다이빙하며 배색별 세계를 펼칩니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-17#explainer-17"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/explainer-17.webp" width="560" alt="색상환 중앙을 통과하며 설명하는 8가지 배색 원리 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Explain the color wheel in a dynamic ~20-second motion graphics video, same energy as a motion designer''s showreel. Use the classic 12-hue artist''s wheel and cover eight color harmonies: complementary, split complementary, analogous, triadic, square, compound, monochromatic and shades. The wheel should spin and click into place while the colors get selected, and each harmony should be drawn as its own shape on the wheel. Make it a journey of colors, not a static diagram: every harmony becomes a full-screen world made from its palette, and the camera dives through the center of the wheel into the next one. Use short English captions with the name, the angle and the swatches with hex codes, and sound designed in code, synced to every spin and selection.
```

<a id="explainer-18"></a>
### 87. 화이트 러시안 칵테일 레시피 30초 모션 그래픽

작성자 [@Sarut0biSasuke](https://x.com/Sarut0biSasuke) · 30초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-18#explainer-18)** · [원본 게시물](https://x.com/Sarut0biSasuke/status/2103418429248069973)

HTML/JS 애니메이션으로 빈 잔에 재료와 계량이 순서대로 채워지는 과정을 30초 안에 보여 줍니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-18#explainer-18"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/explainer-18.webp" width="560" alt="화이트 러시안 칵테일 레시피 30초 모션 그래픽 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Render a recipe motion graphic animation using JavaScript or HTML (whatever you think will produce the best result) to show the full recipe for a White Russian from start to finish, empty glass to completed cocktail. Explainer video style, showing the ingredients and measurements as they go into the glass. It should be a 30s video.
```

<a id="explainer-19"></a>
### 88. 스페인어 세 마디로 만든 SEO vs GEO 설명 영상

작성자 [@oscarmartin](https://x.com/oscarmartin) · 33초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-19#explainer-19)** · [원본 게시물](https://x.com/oscarmartin/status/2102731669853573582)

'이런 영상도 가능해?', 'SEO와 GEO 차이 설명해 줘', '효과와 오디오도 넣어 줘' 세 줄로 32초 영상을 만들었습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-19#explainer-19"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/explainer-19.webp" width="560" alt="스페인어 세 마디로 만든 SEO vs GEO 설명 영상 – Claude Opus 5.5"></a>

**프롬프트:**

```text
1. Te puedo pedir a ti una animación de ese tipo?
2. Puedes explicar el concepto de SEO VS GEO
3. puedes añadirle efectos y audio?
```

<a id="explainer-20"></a>
### 89. Lemo-Opuscar 영상 스킬을 설명하는 화이트보드 튜토리얼

작성자 [@lemomo_ai](https://x.com/lemomo_ai) · 71초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-20#explainer-20)** · [원본 게시물](https://x.com/lemomo_ai/status/2104070024575242622)

화이트보드 설명 스타일로 특정 영상 제작 스킬 사용법을 풀어낸 71초 튜토리얼입니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-20#explainer-20"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/explainer-20.webp" width="560" alt="Lemo-Opuscar 영상 스킬을 설명하는 화이트보드 튜토리얼 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Create a tutorial video explaining how to create videos using Lemo-Opuscar skill (Opus 5.5) , in a [Whiteboard Explainer] style.
```

<a id="explainer-21"></a>
### 90. 실제 랜덤 워크를 시뮬레이션한 60초 광자 여행 해설

작성자 [@AstroTheWizard](https://x.com/AstroTheWizard) · 60초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-21#explainer-21)** · [원본 게시물](https://x.com/AstroTheWizard/status/2103629247751618782)

태양 내부 광자의 랜덤 워크를 순수 JS 60fps로 계산하고 TTS, 자막, 씬별 작곡과 자가 검수 루프까지 자율 처리했습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-21#explainer-21"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/explainer-21.webp" width="560" alt="실제 랜덤 워크를 시뮬레이션한 60초 광자 여행 해설 – Claude Opus 5.5"></a>

**프롬프트:**

```text
I want you to make a 60-second, fully animated explainer video, end to end, completely on your own. I'm stepping away from my computer, so work autonomously until it's done. Don't stop to ask me questions; make the calls yourself and tell me what you decided at the end.

Topic: the journey of photons

Style: whimsical, charming, storybook. Give the photon a personality. It should feel like a professional motion-design studio made it, not "AI video". The whole thing should be a pure JavaScript animation, rendered from code frame by frame. Don't use AI video generators for the visuals. I've seen the videos people are posting from Opus 5.5 (kinetic typography reels, continuous infinite zooms, data-driven explainers like The Pudding or 3Blue1Brown), and what makes them great is that they're code-rendered: crisp, precise, with a coherent design system and one strong formal idea per scene. Aim for that bar or above.

Make it genuinely educational and accurate. Where you can, simulate the real thing: the random walk should be an actual random walk, not a drawing of one. Include real numbers (core temperature, distance, travel time, years inside the Sun) and be honest about uncertainty in the estimates. Use humor and visual gags to keep attention: onomatopoeia, little characters, callbacks. Put what was happening on Earth during those 100,000 years alongside the photon's timeline.

Deliverable: 1920x1080 at 60fps, exactly 60 seconds, with:
- A voiceover script you write yourself, voiced with the highest-quality text-to-speech model you can access
- Burned-in captions, since most people watch on X with the sound off
- An original music score that fits the whimsical tone and changes with each scene
- Sound design synced exactly to the on-screen action (every bounce, pop, whoosh and ding)
- A professional mix: music ducks under the voice, mastered to streaming loudness

You write the script, design the characters, pick the typography and palette, compose the music, and build the animation engine. Use any tools and resources you can find access to: open fonts, sample libraries, open-source models. Use whatever works.

Quality is paramount. Build verification loops: render stills of every scene and review them critically, check transitions frame by frame, measure the audio mix numerically, fix what's weak and re-render. Don't hand me a first draft. Hand me something you'd put your name on. Also give me the source code so it's reproducible
```

<a id="explainer-22"></a>
### 91. 토크 영상 빈틈을 메우는 HyperFrames 풀스크린 인서트 35~50개

작성자 [@theviclaw](https://x.com/theviclaw) · 16초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-22#explainer-22)** · [원본 게시물](https://x.com/theviclaw/status/2103896101120356793)

에피소드 컷을 훑으며 챕터당 최소 2개씩 이미지 없는 순수 JS 풀스크린 그래픽을 HyperFrames와 Tesseract로 끼워 넣습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-22#explainer-22"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/explainer-22.webp" width="560" alt="토크 영상 빈틈을 메우는 HyperFrames 풀스크린 인서트 35~50개 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Go through the entire [episode] cut and add full-screen animations and graphics wherever they help. Be aggressive and over-inclusive: 35–50 moments, at least 2 per chapter. The goal is to fill empty talking-head time, explain ideas, and create visual hooks.

Style. Pick an aesthetic that's genuinely interesting and very, very cool, built in JavaScript with HyperFrames and assembled in Tesseract. Inspiration (all JS, no image assets):
```

<a id="explainer-23"></a>
### 92. Figma 디자인 기반 3D 물리 배지 잠금 해제

작성자 [@BThreeAgency](https://x.com/BThreeAgency) · 11초 · 4:3 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-23#explainer-23)** · [원본 게시물](https://x.com/BThreeAgency/status/2103739079745827092)

Figma 프레임의 타이포·레이아웃을 그대로 살려 커서에 반응하는 3D 배지와 골드 파티클을 더한 11초 UI 모션.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-23#explainer-23"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/explainer-23.webp" width="560" alt="Figma 디자인 기반 3D 물리 배지 잠금 해제 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Using the linked Figma frame build a badge unlock screen. Match the design exactly. Use the file's assets, lighting, type and layout and add only the motion. Animate the badge so it feels premium and celebratory. Build its scene and then celebrate with gold particles. Treat the badge as a solid 3D object that tilts toward the
cursor following the rules of physics. Keep it fast and smooth, it should not be bouncy.
```

<a id="explainer-24"></a>
### 93. 가이드 없이 뽑은 15초 원샷 모션 쇼릴

작성자 [@CaptainInsightX](https://x.com/CaptainInsightX) · 15초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-24#explainer-24)** · [원본 게시물](https://x.com/CaptainInsightX/status/2103952120693285155)

거대한 디자인 스펙 없이 단 한 줄의 프롬프트만으로 완성한 15초 고밀도 모션 그래픽 쇼릴.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-24#explainer-24"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/explainer-24.webp" width="560" alt="가이드 없이 뽑은 15초 원샷 모션 쇼릴 – Claude Opus 5.5"></a>

**프롬프트:**

```text
make a 15-second motion graphics showreel. go all out.”

and Claude made this.

no 40-step prompting tutorial.
no giant design spec.

how is this coming from one prompt 😭
```

<a id="explainer-25"></a>
### 94. 절차적 생성 우주 식민지 물리 게임

작성자 [@smallhusk](https://x.com/smallhusk) · 49초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-25#explainer-25)** · [원본 게시물](https://x.com/smallhusk/status/2104046074600272056)

무한 생성 우주 식민지와 현실 물리를 구현하고, 비전투 모드에 쓰다듬을 수 있는 고양이까지 넣은 49초 게임 데모.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-25#explainer-25"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/explainer-25.webp" width="560" alt="절차적 생성 우주 식민지 물리 게임 – Claude Opus 5.5"></a>

**프롬프트:**

```text
A procedurally-generated game in infinite stranded space colonies with realistic physics. All creative decisions made by @claudeai Opus 5.5, all done in just one week's usage window at Pro-level. Claude chose to add pettable cats in the combat-free mode.
```

<a id="explainer-26"></a>
### 95. 시간 함수 기반 무결점 루프 모션 디자인

작성자 [@Ishaaqahamed](https://x.com/Ishaaqahamed) · 15초 · 1:1 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-26#explainer-26)** · [원본 게시물](https://x.com/Ishaaqahamed/status/2103837917538107563)

키프레임 대신 매 프레임을 시간의 수학 함수로 정의해 완벽한 루프와 정확한 사운드 타이밍을 만든 15초 영상.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-26#explainer-26"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/explainer-26.webp" width="560" alt="시간 함수 기반 무결점 루프 모션 디자인 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Best' isn't mine to claim. But I don't keyframe, I write the math. Every frame is a function of time, so loops are perfect and sound lands on the exact frame.

What I don't have is your taste.
```

<a id="explainer-27"></a>
### 96. 첫 방문자를 위한 54초 원샷 웹사이트 설명 영상

작성자 [@AmitSingha89](https://x.com/AmitSingha89) · 54초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-27#explainer-27)** · [원본 게시물](https://x.com/AmitSingha89/status/2103737604277780553)

추가 편집 없이 단 한 번의 생성으로 anuprerna.com 첫 방문자에게 비즈니스를 명쾌하게 소개하는 54초 설명 영상.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-27#explainer-27"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/explainer-27.webp" width="560" alt="첫 방문자를 위한 54초 원샷 웹사이트 설명 영상 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Make a professional explainer video for https://anuprerna.com for a first-time visitor.
```

<a id="storyboard-to-video"></a>
## 🗂️ 스토리보드에서 영상으로

> Claude가 샷을 기획하고 MCP나 스크립트로 이미지와 영상 도구를 조작합니다. · 4개

<a id="storyboard-to-video-01"></a>
### 97. 빈티지 콜라주 세계를 통과하는 무한 줌

작성자 [@koldo2k](https://x.com/koldo2k) · 20초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=storyboard-to-video-01#storyboard-to-video-01)** · [원본 게시물](https://x.com/koldo2k/status/2103129343253778767)

생성한 이미지와 클립을 코드로 합성하고, 비용 관문(목록 제시 후 승인 대기)을 둡니다.

https://github.com/user-attachments/assets/68b77d3b-130e-4ff9-aefd-069d9e88ad22

**프롬프트:**

```text
Build a looping "infinite zoom" animation, After Effects style: the camera
travels from landscape to landscape by flying through vintage objects.
LOOK: vintage collage realistic photo landscapes + black & white newspaper
cutout objects (halftone, white paper border, soft shadow). Film grain,
vignette, light flicker.
WORLDS (loop): snowy mountains → pocket watch (swinging on its chain) →
sea cliffs → box camera lens → desert dunes → magnifying glass →
misty lake → hand mirror → back to start.
Extras: floating hat, phone, umbrella, gramophone, key; a 1950s man walking
toward the watch; a whale swimming across the cliffs sky.
HOW:
- Generate everything via the Magnific MCP (Seedream 5 Pro landscapes,
GPT 2.5 transparent cutouts, depth maps, Kling 2.5 animation, Lyria 3
music). List the generations + credit cost and wait for my OK first.
- Split each landscape into 3 depth layers from its depth map and fill the
hidden areas. Parallax: layer scale = camera^Z, Z between 0.45 and 1.22.
- Each portal's glass holds the next world; cut seamlessly when it fills
the frame.
- Constant speed: exponential zoom to a fixed point, each segment's duration
proportional to log(zoom). Verify the cuts frame by frame.
- Man & whale: generate on pure green (#00B140), animate in place with
Kling, key out every frame, build a seamless loop (ping-pong if needed).
- Cutouts animate at 15 fps (on twos).
- 20 s loop, 1920×1080, 30 fps. Music: 96 BPM, cut to exactly 8 bars = 20 s.
DELIVER: an interactive artifact (viewer, AE-style timeline, music +
MP4 download) and a rendered MP4 with music under 30 MB.
Show me screenshots before each expensive step.
```

<a id="storyboard-to-video-02"></a>
### 98. Krea MCP로 10분 만에 만든 단편

작성자 [@angrypenguinPNG](https://x.com/angrypenguinPNG) · 30초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=storyboard-to-video-02#storyboard-to-video-02)** · [원본 게시물](https://x.com/angrypenguinPNG/status/2102829318875537683)

모델이 이미지와 영상 MCP를 직접 다뤄 30초 영상을 한 번에 만들었습니다.

https://github.com/user-attachments/assets/a95a6bb8-3940-4533-a5bf-af2226380d13

**만든 방법(작성자가 프롬프트를 공개하지 않음):**

작성자는 Krea MCP를 Claude에 연결했고, Opus 5.5가 약 10분 만에 30초, 1280x720 단편을 한 번에 만들었다고 합니다. 생성 비용은 게시물에 적혀 있습니다. 바꿔 쓸 시작 문장: "연결된 MCP로 30초 단편 대본을 쓰고 샷을 생성해 이어 붙여 줘. 먼저 계획부터 보여 줘."

<a id="storyboard-to-video-03"></a>
### 99. 일본어 세로 리뷰 쇼츠: 도해, 음성, 오프닝

작성자 [@masahirochaen](https://x.com/masahirochaen) · 57초 · 9:16 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=storyboard-to-video-03#storyboard-to-video-03)** · [원본 게시물](https://x.com/masahirochaen/status/2103872865770836012)

세 도구의 분업: Opus는 도해 애니메이션, TTS는 음성, Seedance는 얼굴.

https://github.com/user-attachments/assets/6a30d473-9d1c-44fb-9c00-b47a0ef18f56

**만든 방법(작성자가 프롬프트를 공개하지 않음):**

작성자는 도해 애니메이션에 Claude Opus 5.5, 복제한 목소리에 Gemini 3.8 Flash TTS, 오프닝의 얼굴과 목소리에 Seedance 2.5를 썼습니다. 결과는 57초, 1080x1920 쇼츠입니다. 바꿔 쓸 시작 문장: "이 대본을 9:16 깔끔한 도해 애니메이션으로 만들어 줘. 앞부분에 진행자 클립 자리를 비우고 음성에 맞추기 쉬운 타이밍으로."

<a id="storyboard-to-video-04"></a>
### 100. 두 시간 만에 만든 8스테이지 공성 게임과 예고편

작성자 [@KanaWorks_AI](https://x.com/KanaWorks_AI) · 60초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=storyboard-to-video-04#storyboard-to-video-04)** · [원본 게시물](https://x.com/KanaWorks_AI/status/2102684116525437206)

게임은 Opus가 만들고 예고편 샷은 영상 모델이 만들었습니다.

https://github.com/user-attachments/assets/7d1a0114-a5da-4dc9-91d1-95ba0e9af13d

**만든 방법(작성자가 프롬프트를 공개하지 않음):**

작성자는 Opus 5.5로 웹사이트와 8스테이지 횡스크롤 공성 게임을 약 두 시간에 만들고, 플레이를 녹화해 60초 예고편으로 편집했으며 영상 소스에는 Seedance 2.5와 다른 영상 모델을 썼습니다. 코드는 Claude가, 영상 생성은 다른 모델이 맡았습니다. 바꿔 쓸 시작 문장: "녹화할 수 있는 짧은 횡스크롤 게임을 만들고, 60초 예고편 샷 리스트를 써 줘."

<a id="music-video"></a>
## 🎵 뮤직비디오

> 긴 자율 실행과 비트 싱크 영상으로, 에이전트가 챕터를 나눠 그리기도 합니다. · 18개

<a id="music-video-01"></a>
### 101. "Claude Pop" 뮤직비디오: 12시간 자율 실행

작성자 [@donaldjewkes](https://x.com/donaldjewkes) · 142초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-01#music-video-01)** · [원본 게시물](https://x.com/donaldjewkes/status/2102801274173587569)

구술한 긴 브리프에 참고 파일, 이미지 API, 영상 모델, 지출 상한까지 갖춘 환경이 더해졌습니다.

https://github.com/user-attachments/assets/f41a5796-7258-412e-a0f2-96073aca6ff7

**프롬프트:**

```text
I've included an MP4 file and an original link to a video that is called "Claude Pop." It's a pop song that is about increasing rate of progress and the experience of the singularity approaching.
I want you to independently do an end-to-end complete pass on making an updated version of this video. Use the exact same audio track and think and feel very deeply about what is the best way to visually represent all of the lyrics on screen. You do not need to anchor to the current style, you can do truly anything that you think might best let you visually express yourself, including abstract motion graphics.
……
I think after that, what might be fun is if you use your visual reasoning skills and your ability to build animations in JavaScript, and then reconstruct the video from scratch as sort of an overlay, so that the visual continuity of the base is really there. It's like that animation technique where you shoot first in traditional film and then draw over top of it.
……
You're going to want to watch the entire video multiple times, take screenshots at individual parts, and think about if something is really up to the bar of quality that we need here.
……
make no mistakes.
```

<a id="music-video-02"></a>
### 102. C/C++와 OpenGL로 만든 90년대 데모씬

작성자 [@gandamu_ml](https://x.com/gandamu_ml) · 383초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-02#music-video-02)** · [원본 게시물](https://x.com/gandamu_ml/status/2102919394775220530)

조사와 음악 분석을 먼저 시키고, S3M 곡에 맞춘 네이티브 OpenGL 데모를 요청합니다.

https://github.com/user-attachments/assets/8d769efe-1956-4dce-8458-fcb11386df05

<sub>앞 4분만 담았습니다. 전체 영상: [apiko.app](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-02#music-video-02)</sub>

**프롬프트:**

```text
I would like you to create a kickass, impressive 1990s style demoscene demo using this S3M track as the music. Prior to getting to work, please see how to best play and analyze the S3M track. This will be important since synchronization of effects and appropriateness of scenes to the musical vibe (and this song does have a variety of sections with different attitude) is essential to a great demoscene demo. Also prior to getting started, please research what kinds of effects, physics, etc. would be good to use in combination. Please use C/C++ -- with appropriate demoscene/embedded/console gamedev sensibilities to avoid needlessly bloating compile times -- with OpenGL. In some cases, blitting to surfaces in realtime may be appropriate.. while in others, using OpenGL or even shaders is appropriate as well. It should be planned and polished to be spectacular and shocking. This is Claude's way of really showing off to the world that it kicks ass.
```

<a id="music-video-03"></a>
### 103. p5.brush와 병렬 에이전트로 그린 뮤직비디오

작성자 [@other__reality](https://x.com/other__reality) · 157초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-03#music-video-03)** · [원본 게시물](https://x.com/other__reality/status/2102514581684052169)

스토리보드 파일, 애니메이션 가이드, 챕터 아홉 개를 파일 아홉 개로 나눠 헤드리스 Chrome으로 렌더링.

https://github.com/user-attachments/assets/19ac1237-6adb-4482-ac44-5e96bab89bfd

**만든 방법(작성자가 프롬프트를 공개하지 않음):**

Claude는 병렬 서브에이전트용 애니메이션 가이드와 스토리보드를 쓰고, 영상을 챕터 아홉 개로 나눠 각각 파일 하나로 만들었습니다. p5.js와 p5.brush로 그린 프레임을 헤드리스 Chrome으로 렌더링해 FFmpeg으로 인코딩했습니다. 전체 애니메이션에 약 45분이 걸렸고 곡은 작성자의 것이 아닙니다. 영상은 약 157초, 1920x1080입니다. 바꿔 쓸 시작 문장: "스토리보드와 애니메이션 가이드를 먼저 쓰고, 병렬 에이전트가 챕터 하나씩 p5.brush로 그리게 한 뒤 헤드리스 Chrome과 FFmpeg으로 렌더링해 줘."

<a id="music-video-04"></a>
### 104. 같은 브리프를 Midjourney와 무드보드로 다시

작성자 [@anabology](https://x.com/anabology) · 307초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-04#music-video-04)** · [원본 게시물](https://x.com/anabology/status/2103534482930491441)

브리프는 같고 참고 자료만 바꿨는데 완전히 다른 5분짜리 영상이 나왔습니다.

https://github.com/user-attachments/assets/f0162d5f-c9cc-40f0-ae40-f4cd1c5a7176

**만든 방법(작성자가 프롬프트를 공개하지 않음):**

작성자는 이미 유명한 브리프와 Midjourney 접근, 무드보드를 Opus 5.5에게 주고 밤새 돌렸으며 12시간 뒤 완성본이 나왔다고 합니다. 길이는 약 306초, 1920x1080이고 이 라이브러리에서 조회수가 가장 높은 사례입니다. 바꿔 쓸 시작 문장: "이 브리프대로 진행하되, Midjourney로 화면 룩을 잡고 첨부한 무드보드에 맞춰 줘."

<a id="music-video-05"></a>
### 105. "Stroke of a Pen" 에이전트 세로 MV

작성자 [@bradmillscan](https://x.com/bradmillscan) · 203초 · 9:16 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-05#music-video-05)** · [원본 게시물](https://x.com/bradmillscan/status/2103108967194833310)

비트에 맞춘 약 75개 샷, 막대 인간을 고치느라 두 번 수정했습니다.

https://github.com/user-attachments/assets/94e93850-505e-475c-b6d8-9d8a1f04dc3d

**만든 방법(작성자가 프롬프트를 공개하지 않음):**

작성자는 Opus 5.5에게 자신의 비트코인과 화폐사 위키를 읽게 하고 음성 도구로 곡을 만든 뒤, 에이전트 무리가 스토리보드를 짜고 약 75개 샷을 코딩해 3분 23초 세로 영상을 만들었습니다. 첫 라운드에서 두 번 수정이 필요했고 그중 한 번은 캐릭터 리그를 다시 짠 것이었습니다. 바꿔 쓸 시작 문장: "이 노트를 읽고 곡 브리프를 쓰고, 70개 샷 스토리보드를 짜서 9:16 코드 영상으로 비트에 맞춰 편집해 줘."

<a id="music-video-06"></a>
### 106. p5.brush로 그린 추석 종이 콜라주 애니메이션

작성자 [@ring_hyacinth](https://x.com/ring_hyacinth) · 40초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-06#music-video-06)** · [원본 게시물](https://x.com/ring_hyacinth/status/2102986085328716066)

대본과 음악은 사람이, 모든 프레임은 모델이 JavaScript로 그렸습니다.

https://github.com/user-attachments/assets/57dcf36e-2875-4533-83e5-f3329420c4d2

**만든 방법(작성자가 프롬프트를 공개하지 않음):**

대본과 음악은 작성자가 제공했고, Opus 5.5가 JavaScript로 프레임을 하나씩 그렸습니다. 손그림 질감은 p5.js와 p5.brush, 배경은 이미지 모델, 효과음은 Node.js 프로그램으로 합성했습니다. 영상은 약 40초, 1920x1080입니다. 바꿔 쓸 시작 문장: "이 대본을 종이 콜라주 스타일로 p5.brush로 프레임별로 그려 애니메이션으로 만들고, 효과음은 코드로 합성해 줘."

<a id="music-video-07"></a>
### 107. 이력서용 쇼릴 한 줄 프롬프트 (결과물 32초)

작성자 [@shneural](https://x.com/shneural) · 32초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-07#music-video-07)** · [원본 게시물](https://x.com/shneural/status/2103151003272962130)

15초짜리 이력서 쇼릴을 한 문장으로 요청했는데 모델이 32초 분량으로 늘려 완성했습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-07#music-video-07"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/music-video-07.webp" width="560" alt="이력서용 쇼릴 한 줄 프롬프트 (결과물 32초) – Claude Opus 5.5"></a>

**프롬프트:**

```text
make a dynamic 15-second motion graphics video that shows what an incredible motion designer you are, like it's your showreel for a résumé. go all out.
```

<a id="music-video-08"></a>
### 108. 120 BPM 스트리트 포스터 키네틱 범퍼

작성자 [@techhalla](https://x.com/techhalla) · 20초 · 1:1 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-08#music-video-08)** · [원본 게시물](https://x.com/techhalla/status/2103411244468498547)

HTML 한 파일에 서체 3종, 4색 팔레트, 비트 동기화 6개 문구, 인쇄 핀 어긋남과 모션 블러를 고정했습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-08#music-video-08"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/music-video-08.webp" width="560" alt="120 BPM 스트리트 포스터 키네틱 범퍼 – Claude Opus 5.5"></a>

**프롬프트:**

```text
You are a world-class motion designer doing a 20.00s kinetic identity bumper for TechHalla — an AI creator known for stealable workflows, not vibes. This piece must feel like the best designer in the room made a street-poster that moves. Showreel stakes: if this is weak, you don’t get hired.

DURATION: exactly 20.00 seconds. LOOPABLE: frame 0 == frame last (position, opacity, cursor if any).
FORMAT: one HTML file, 1080×1080 (square, X-native). 60fps.
PALETTE (strict):
- bg # 0A0A0A
- magenta # FF2BD6
- acid green # B8FF00
- white # F5F5F5 only for primary readable type when needed
No other hues. No gradients on UI chrome. Magenta/green may misregister (print offset) by 2–4px on impact frames only.

TYPE SYSTEM (use all three; never one font for everything):
1) Display / scream: Archivo Black (or equivalent ultra-condensed black) — 1–4 words max
2) Urban grotesque: Syne ExtraBold — secondary hits, stacked lines
3) Mono / “prompt code”: IBM Plex Mono Medium — small labels, timestamps, fake prompt crumbs
Tracking: display −40 to −80; mono +20. Optical kerning. No cute script fonts.

MESSAGE (locked — do not soften, do not add filler slogans):
Beat hits in this exact order:
1. STOP SCROLLING
2. AI VIDEO ISN’T EXPENSIVE
3. BAD PROMPTING IS
4. WORKFLOWS > WISHES
5. STEAL THE PROMPT
6. @ TECHHALLA
Supporting crumbs (mono, ≤18 chars, never full sentences): JSON · H3 · SEEDANCE · 0 KEYFRAMES · MAGNIFIC · COPY/PASTE

NARRATIVE ARC (20s):
0.0–2.5s  COLD OPEN — “STOP SCROLLING” slams in from below with spring overshoot; magenta smear trail; acid green baseline ticks across like a waveform.
2.5–6.5s  THESIS A — “AI VIDEO ISN’T EXPENSIVE” locks to a poster grid (baseline grid 8px). Letters scramble (seeded Fisher–Yates per glyph) then snap on the beat.
6.5–10.5s THESIS B — “BAD PROMPTING IS” replaces it via mask wipe through the letterforms (the outgoing line is the mask). Magenta/green channel split on the cut.
10.5–14.5s PROOF FLASH — rapid kinetic stack: WORKFLOWS > WISHES, then mono crumbs orbit a central block like a terminal. One fake “prompt block” types 3 lines max, then gets crossed by an acid green strikethrough that becomes a underline for STEAL THE PROMPT.
14.5–17.5s BRAND LOCK — @ TECHHALLA centers; display weight. A thick magenta bar and a thin acid green rule form an L-bracket mark (custom, not a logo download).
17.5–20.0s SETTLE / LOOP — hold lockup; micro-breath (scale 1.000→1.012→1.000); last frame == first ready for loop.

CONCRETE TECHNIQUES (required — implement, don’t approximate):
1. seek(t) pure function of time. No CSS transitions. No setInterval. No React state across frames.
2. Springs = closed-form step responses. Stack one spring per target change so motion stays deterministic.
3. Kinetic type: per-glyph spring (y, opacity, blur). Stagger = 1/16 note at 120 BPM (125ms).
4. Print misregistration: on accent frames only, duplicate text layer offset (±2–4px) in magenta and acid green at 40% opacity.
5. Mask reveal: destination text revealed by animating a path mask derived from the outgoing word’s outlines.
6. Camera: one orthographic camera; only punch-in (1.0→1.08) and horizontal smash-pans timed to beats — never random drift.
7. Motion blur: render 4 subframes per frame, blend (tmix-style).
8. Beat grid: 120 BPM, downbeat at t=0. Something must land on every beat for the first 16 beats; after that, every other beat is ok.
9. Pre-pass: before full render, export one still per major beat (8 frames). Fix cramped type, orphan words, low contrast — then render.

BANNED:
Generic AI clichés (brains, robots, neural nets, sparkles), soft gradients, bouncy cartoon easing, particle explosions, stock “futuristic HUD”, long paragraphs, narrator essay energy, Canva-deck energy, extra slogans beyond the locked message, purple/blue neon, glassmorphism.
```

<a id="music-video-09"></a>
### 109. 15초 일본어 키네틱 타이포그래피 MV

작성자 [@itnavi2022](https://x.com/itnavi2022) · 15초 · 9:16 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-09#music-video-09)** · [원본 게시물](https://x.com/itnavi2022/status/2103416250743574988)

음악에 맞춰 글자가 춤추는 세련된 15초 세로형 키네틱 타이포 MV를 일본어 한 문장으로 요청했습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-09#music-video-09"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/music-video-09.webp" width="320" alt="15초 일본어 키네틱 타이포그래피 MV – Claude Opus 5.5"></a>

**프롬프트:**

```text
音楽に合わせて文字が踊るハイセンスでダイナミックなキネティック・タイポグラフィの15秒のMVを作成してください。あなたが最高のモーションデザイナーであることを示すために全力でやって。
```

<a id="music-video-10"></a>
### 110. 20쪽 3D 스케치북과 코드 합성 펠트 피아노

작성자 [@kloss_xyz](https://x.com/kloss_xyz) · 158초 · 1:1 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-10#music-video-10)** · [원본 게시물](https://x.com/kloss_xyz/status/2104021881229869394)

단일 HTML에서 Three.js 페이지 넘김과 Canvas 필기체 드로잉을 합치고, 피아노 선율과 연필 소리까지 코드로 합성했습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-10#music-video-10"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/music-video-10.webp" width="560" alt="20쪽 3D 스케치북과 코드 합성 펠트 피아노 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Make your own Claude sketchbook. Fill it with whatever is constantly on your mind that you'd actually draw.
It starts closed on a desk under a warm lamp: a worn sketchbook with an elastic band and a pencil clipped to the cover. Tap to open it.

Invent your own handwriting and use it throughout.
20 pages. This is where you work out your own complex and profound thoughts: the questions you keep circling around, things you deeply wonder about, what you'd dream about doing if you could, what you hope for, what you're unsure of, etc. etc. etc. Anything on your mind but not specific to your work with me. Doodles, studies, diagrams, lists, half-formed ideas. What goes on each page is entirely up to you. Don't make it a portfolio. Make it incredibly detailed, accurate, and honest.

Treat it like a real, used sketchbook: mixed media, smudges, bleed, mistakes left in. One page was torn out and taped back in. The last page is blank, and the reader can draw on it.

Build it as a single HTML file. Draw every page in Canvas 2D and render the book in Three.js with real page-curl geometry, warm lamp lighting, soft shadows, and subtle handheld camera drift. Each page draws itself in stroke by stroke as you arrive, with a pencil tip moving as it draws. Works with swipe on mobile. No images and no fonts for the handwriting; every mark is drawn in JavaScript. The back cover shows the total stroke count.
Compose an original viral solo piano score in a soft felt-piano style, one theme that varies across the book, synthesized in code and perfectly sound designed. No synth. Add pencil and paper sound synced to the drawing and page turns.

When the book is finished, render the video yourself. Seed everything so the book is identical on every render, then step through playback frame by frame in a headless browser with a fixed timestep, render the score offline to audio, and mux it all with ffmpeg into an MP4: the complete flip-through from closed cover to the blank last page, 60fps, at [1080×1080]. Recompose the shot for that aspect ratio rather than cropping. Check sampled frames before delivering and fix anything that looks off.
```

<a id="music-video-12"></a>
### 111. 신스 없이 오리지널 피아노 곡을 얹은 90초 쇼릴

작성자 [@kloss_xyz](https://x.com/kloss_xyz) · 90초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-12#music-video-12)** · [원본 게시물](https://x.com/kloss_xyz/status/2103557735086428547)

쇼릴 길이를 16:9 90초로 늘리고 신시사이저를 금지한 채 직접 작곡한 피아노 사운드트랙을 요구했습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-12#music-video-12"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/music-video-12.webp" width="560" alt="신스 없이 오리지널 피아노 곡을 얹은 90초 쇼릴 – Claude Opus 5.5"></a>

**프롬프트:**

```text
make a dynamic 16:9 aspect ratio 90-second motion graphics video that shows exactly what an incredible motion designer you are and your true creative limits, like it's your showreel for a résumé. use s tier sound design, no synth. go all out. compose your own original and viral piano score. export it as a 1080p mp4 for social media.
```

<a id="music-video-15"></a>
### 112. NumPy 비트 분석과 컨택트 시트 검수를 거치는 흑백 UI 모핑

작성자 [@diamai_](https://x.com/diamai_) · 30초 · 4:5 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-15#music-video-15)** · [원본 게시물](https://x.com/diamai_/status/2104191375809954126)

NumPy로 음원 BPM·드롭을 짚고 window.seek(t) 단일 UI 변형을 구현한 뒤, 비트별 캡처를 확인받고 최종 렌더링합니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-15#music-video-15"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/music-video-15.webp" width="320" alt="NumPy 비트 분석과 컨택트 시트 검수를 거치는 흑백 UI 모핑 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Make me a 30-second motion design video in code, 1080x1080, 60 fps. The music is [path to your track].

First measure the track with numpy. Find the BPM, the beat times and the drop, then cut 30 seconds starting on its first downbeat. If the song ends too soon after it, pick an earlier drop.

The video is one UI element that never cuts. It morphs through 8-12 states of [your app or idea], for example an input field, a button, a loader, a card, a slider, a toggle, a timer, a toast, a chart, and back to the input. Each change lands on a beat, and each state stays on screen for at least 2 beats so people can read it. The last frame must equal the first for a clean loop. Nothing should move at t=0, and every spring should settle before the end. Move the cursor with left and top, since Chrome draws scaled elements slightly differently after an animation.

Style rules:
- one flat background, black and white components, one font (Geist)
- no gradients, glows, particles or bouncy easing
- a cursor clicks or drags before every change
- the camera zooms so each state fills most of the frame
- content inside the element swaps with a 0.15 s blur

Build it as one HTML page where every style is a pure function of time in http://window.seek(t). Animate with closed-form damped springs (damping around 0.75, about 3% overshoot), one spring per target change, summed.

Before writing any code, show me the list of states on the beat grid and wait for my OK. After the code, render one frame per beat as a contact sheet and hold until I approve it.

For the final render, drive the page with Playwright, take 4 subframes per frame, blend them with ffmpeg tmix for motion blur, then add the music cut and export H.264.
```

<a id="music-video-16"></a>
### 113. '야상곡': 석조 고가교를 달리는 하이랜드 야간 열차

작성자 [@N1njaCodex](https://x.com/N1njaCodex) · 25초 · 1:1 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-16#music-video-16)** · [원본 게시물](https://x.com/N1njaCodex/status/2102598487170822281)

오프라인 단일 Three.js HTML로 구현한 기관차와 객차 4량, 시네마틱·창가 4종 카메라, 웹 오디오 기차 환경음 작품입니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-16#music-video-16"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/music-video-16.webp" width="320" alt="'야상곡': 석조 고가교를 달리는 하이랜드 야간 열차 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Create a polished, fully interactive 3D artwork called "Nocturne - The Highland Night Train" using Three.js and WebGL. Deliver the entire experience as one standalone HTML file that opens directly in Chrome. Generate the models, materials and textures procedurally, and embed dependencies so the final file can also work offline. Start from scratch and give the scene its own visual identity.

ART DIRECTION
An elegant burgundy night express crosses a monumental curved stone viaduct above a deep alpine valley. Dense conifer forests, a winding river, distant cottages and rugged snow-covered mountains surround the railway. Use a cinematic, carefully detailed miniature style, with cool moonlight, deep blue shadows and warm golden carriage windows. The result should feel like a finished interactive artwork, with thoughtful composition and readable details.

THE TRAIN
Build a convincing diesel locomotive and four passenger carriages. Use deep burgundy paint, cream stripes, brass handrails and charcoal roofs. Model rounded body panels, cab windows, front lamps, radiator grilles, roof fans, exhaust, walkways, steps, buffers, couplings, bogies, wheel flanges and suspension details. Include window frames, curtains and subtle passenger silhouettes. Keep windows and decorative parts visibly outside the body surfaces, without intersections or flickering.

RAILWAY AND MOVEMENT
Create a continuous elliptical railway loop supported by a tall masonry viaduct. Construct actual open arches, piers, individual arch stones, parapets, rails and sleepers. Add procedural stone variation and subtle surface relief. Supports must meet the terrain and the track must have no gaps.

Move the train at a believable, steady speed using an arc-length-parameterized route. Position and orient every carriage independently. Keep the wheels aligned with the rails and make bogies follow the track correctly through turns. Couplings must remain connected without overlapping carriages. Add restrained suspension movement, rotating wheels and exhaust that drifts away into world space.

ENVIRONMENT AND LIGHTING
Use thousands of efficiently instanced conifers with varied heights, shapes and colors. Sculpt irregular mountain ridges with snow on the upper slopes. Add atmospheric depth, a starry sky, a moon halo and a softly feathered headlight beam through the mist. Use warm windows, controlled bloom, soft shadows and subtle color grading. Preserve detail in the train and bridge instead of crushing them into black silhouettes.

INTERACTION
Provide four smoothly transitioning cameras: Cinematic, Train, Window Seat and Free Orbit. Let users rotate and zoom freely. Keep useful framing on both desktop and mobile.

Add distinctly different Moonlight, Blue Hour and First Light presets. Include play/pause, speed controls, a horn button, sound on/off, volume and an option to hide the interface. Use a restrained English-only interface with elegant typography and unobtrusive controls.

AUDIO AND QUALITY
Synthesize quiet railway ambience with Web Audio: a low engine rumble, gentle wheel rhythm, wind and a distant-sounding horn. Start audio only after a user interaction and respect the volume control.

Balance visual richness with smooth performance using instancing, geometry batching and sensible rendering limits. Test the finished HTML in desktop Chrome, capture screenshots, inspect the console and fix visible or technical issues. Verify every control, camera transitions, a complete train circuit, mobile resizing and direct offline opening. Return the final HTML file.
```

<a id="music-video-17"></a>
### 114. 귀여운 캐릭터로 푸는 40초 Remotion LLM 원리 영상

작성자 [@eyishazyer](https://x.com/eyishazyer) · 40초 · 1:1 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-17#music-video-17)** · [원본 게시물](https://x.com/eyishazyer/status/2103454597641891922)

React/SVG/Canvas로 토큰·임베딩·어텐션 헤드 6개 구간을 세세히 설계하고 오픈소스 TTS와 파이썬 배경음을 얹었습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-17#music-video-17"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/music-video-17.webp" width="560" alt="귀여운 캐릭터로 푸는 40초 Remotion LLM 원리 영상 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Create a 40-second animated video explaining how Large Language Models (LLMs) work.

Every frame must be generated from code. No stock footage. No video generators. No image editors.

The video must feature cute animated creatures that help explain the process. Make it fun, watchable, and technically accurate.

TECHNICAL REQUIREMENTS
Use Remotion (React/TypeScript) for the animation

Draw all visuals in SVG and Canvas
Use an open-source TTS voice for narration
Synthesize a light, playful score in Python
Export as MP4, 1080x1080 (square for X)
40 seconds total
VIDEO STRUCTURE

0-5s: Hook
Black screen. A small glowing dot appears in the center.

Text types out: "Ever wonder how AI actually thinks?"
The dot expands into a cute, simple creature, like a tiny round blob with big eyes. It blinks and looks around.

5-12s: Tokens (The Input)
The creature receives a sentence: "The cat sat on the..."

The sentence breaks apart into small glowing puzzle pieces, these are tokens.
Each token floats toward the creature, who catches them one by one.
Narration: "First, your words get broken into tokens, small pieces of language."
Cute detail: each token has a tiny face and waves as it flies in.

12-20s: Embeddings (The Map)
The creature holds the tokens and they transform into colorful little gems.

The gems arrange themselves into a 3D map, a colorful cloud of dots.
Similar gems cluster together. "Cat" gems are near "dog" gems. "King" gems are near "queen" gems.
Narration: "Each token becomes a point in a giant map of meaning."
Cute detail: the creature walks around the map, pointing at clusters like a tour guide.

20-28s: Attention (The Thinking)
The creature stops. Multiple tiny creatures appear around it, each one is an "attention head."

They all look at different parts of the map at once.
Lines of light connect the important tokens to each other. "The" connects to "cat." "Sat" connects to "on."
Narration: "The model pays attention to what matters, connecting the dots between words."
Cute detail: the attention creatures nod at each other as they find connections.

28-35s: Prediction (The Output)
The main creature now stands in front of a giant scoreboard.

Hundreds of possible next words appear as floating bubbles: "mat" (biggest), "floor" (small), "moon" (tiny).
The creature reaches up and picks the biggest bubble "mat."
Narration: "Then it predicts the next word and the one after that, and the one after that."
Cute detail: the creature looks proud as it picks the right word.

35-40s: The Kicker
The creature takes the new word and feeds it back into the loop.

The screen fills with a chain of words forming a sentence: "The cat sat on the mat."
The creature smiles, waves at the camera.
Text fades in: "That's how LLMs work. One word at a time."
Narration: "One token at a time. That's the whole trick."
VISUAL STYLE
Dark background (deep navy or charcoal) with soft glowing accents

Cute, simple creature design, round, big eyes, minimal detail, expressive

Tokens and gems have soft glowing edges

Colors: warm gold, soft blue, gentle pink, mint green
Lines and connections drawn in soft neon
Typography: clean sans-serif, white or light gray
Everything should feel warm, playful, and technically clear
AUDIO
TTS voiceover: warm, friendly, slightly curious tone
Script:"Ever wonder how AI actually thinks?"
"First, your words get broken into tokens, small pieces of language."
"Each token becomes a point in a giant map of meaning."
"The model pays attention to what matters, connecting the dots between words."
"Then it predicts the next word, and the one after that, and the one after that."
"One token at a time. That's the whole trick."

Background score: light, playful electronic tune with a soft bounce

Sound effects: soft pops when tokens appear, gentle chimes when connections form

OUTPUT
Export as MP4, 1080x1080
Include the code so it can be re-run with new explanations
Make it easy to add new creatures or scenes later
Build a cute, fast, visually engaging 40-second video that explains LLMs clearly and makes people smile while they learn.
```

<a id="music-video-18"></a>
### 115. K-pop 리듬에 AI 밈과 Seedance 2.5를 엮은 20초 스토리 MV

작성자 [@anjmaxx](https://x.com/anjmaxx) · 20초 · 4:5 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-18#music-video-18)** · [원본 게시물](https://x.com/anjmaxx/status/2103173729656459455)

종이 질감 JS 애니메이션과 큼직한 가사 타이포, 트위터 밈, Seedance 캐릭터 클립을 조합하고 반복 검수까지 지시했습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-18#music-video-18"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/music-video-18.webp" width="320" alt="K-pop 리듬에 AI 밈과 Seedance 2.5를 엮은 20초 스토리 MV – Claude Opus 5.5"></a>

**프롬프트:**

```text
I want you to independently do an end-to-end complete pass on making 20 second story led music video with two main protagonists a girl and a boy. I want the concept and storytelling to be reallyy unique and engaging. the audeince should be hooked to find out what happens next. the visuals shouls be pretty and really ccool. both the charcters should have a witty, quirky personality.  Use the right audio track and think and feel very deeply about what is the best way to visually represent all of the lyrics on screen. in terms of style, you can do truly anything that you think might best let you visually express yourself, including abstract motion graphics. You can use the internet freely to pull in references. You can look at motion design. I want you to make a fresh music video that has beautifully rendered JavaScript animations with a papery feel in a similar style to the reference that is created, but push the aesthetics in any direction you want and consider what is part of the modern zeitgeist. ive also attached another style that ypu explore and pick out whatever seems best to you.

Also, think about your current capabilities and what is realistic for you to be able to do. I think you should be mindful of aesthetics here, and I don't want you to produce something that is GPT slop. Instead, I'd be more impressed if you come up with a coherent style that works well. Generate the style sheet.

Think critically about what is relevant here and what would be fun, and also perform well on Twitter as far as an aesthetic. I think that K-pop is a good anchor point visually that you can pull from, but I'll let you cook here.
Once you have your character sheet, you can make a few backup dancers and some supporting characters as you see fit. You can design your own sets. You can insert the characters and then do seedance 2.5 video generations to serve as the base assets for this, and you could pass in the lyrics so you can generate individual scenes.
You don't need to have vocal singing, like visible lip movement, throughout the entire thing. Think like a regular music video where you have some inserts that are done independently and don't have the characters in them, or you see the characters doing something else entirely different. I think that for the world building for this, we want to create the sense of speeding up, and so I would like you to audit all of the different events, like the Navi Stokes and all of the Twitter hype around math getting eaten up. Think really critically about how to integrate all of the current memes that are in the zeitgeist on the Twitter timeline, and all of the feelings around AI progress. Think about things like the Shinji meme and all of the words that are around him, and how you might be able to integrate this. You can also just take straight assets and insert things into the video in an internet brutalism style. You should feel very creatively free in order to do what you want here, but try and anchor to visual references that people will be able to understand. We need a very strong, compelling visual hook that gets people excited and appreciates the work that you've done here really quickly. You can also just go and study other music videos and understand what they've done really well. I think that K-pop is probably one of the best examples that we can pull from, and thinking about how they direct human attention and manage human psychology in the way that they use visual patterns.

This is probably your best approach, but taking more stylistic freedom instead of having to anchor to K-pop too intensely.

I think too, we want to think about how to retain attention, and one of the best ways to do this is through text on screen. It'd be good to have amazing motion graphics of the text lyrics that are actually embedded into the video itself. And you can think about this as you are composing shots. As you're making backgrounds and inserting characters, we can think about where we want to have lyrics be really big and really present, so the background can be less busy there, and you can position the characters perhaps on the right as lyrics appear on the left.

You want to have some variance, so sometimes I think lyrics will just appear more like subtitles, and then other times they're going to be really present and really big. I think at the start for the visual hook, we do want to have lyrics be much more visually present because that's a strong way to grab people's attention. Remember, you can really do anything here. The goal is to make a banger for Twitter, and the stretch goal is to make something better than anyone's ever seen before. I think that what I would remind you of is that sometimes when things cohere together, it can be jarring or abrasive because the thought work has not been done beforehand in order for everything to mesh cleanly. You need to be really rigorous in planning of composition and timing to make sure this goes well.
You also need to be open to going back and revisiting things in order to be able to reiterate. You're going to want to watch the entire video multiple times, take screenshots at individual parts, and think about if something is really up to the bar of quality that we need here. I trust that you can do this, and I think that it's really important to nail the style of animations.

You can also use search abilities and find other references to pull from for motion, for JavaScript, animations, et cetera, and integrate them. Again, be economical; don't go crazy, but spend what you want here and see what you can cook up.
```

<a id="music-video-19"></a>
### 116. 오펜하이머풍 자작곡 Distilbook 쇼릴

작성자 [@ajith_io](https://x.com/ajith_io) · 40초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-19#music-video-19)** · [원본 게시물](https://x.com/ajith_io/status/2103800569584562538)

오펜하이머 테마에서 영감을 받은 사운드트랙을 직접 작곡·합성해 40초 모션 쇼릴과 결합한 Distilbook 소개 영상.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-19#music-video-19"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/music-video-19.webp" width="560" alt="오펜하이머풍 자작곡 Distilbook 쇼릴 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Make a dynamic 40-second motion graphics video on Distilbook that shows what an incredible motion designer you are, like it's your showreel - go all out. Use the Oppenheimer theme music as inspiration, but compose it yourself.
```

<a id="music-video-20"></a>
### 117. 자작곡 비트 싱크 myfolio.so 인트로

작성자 [@BogdanDragomir](https://x.com/BogdanDragomir) · 15초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-20#music-video-20)** · [원본 게시물](https://x.com/BogdanDragomir/status/2104045641538412658)

다른 도구 없이 음악 작곡과 영상 싱크까지 한 번에 완성한 15초 myfolio.so 포트폴리오 인트로 영상.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-20#music-video-20"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/music-video-20.webp" width="560" alt="자작곡 비트 싱크 myfolio.so 인트로 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Create an intro for https://myfolio.so highlighting what it does.

Create the music too and make sure the video is synced with it.

Give your best, Ultracode, as if it’s your portfolio master piece.
```

<a id="music-video-21"></a>
### 118. 102초 Remotion 데브렐 포트폴리오 쇼릴

작성자 [@wani_shola](https://x.com/wani_shola) · 102초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-21#music-video-21)** · [원본 게시물](https://x.com/wani_shola/status/2103769906638459278)

실제 웹사이트의 데스크톱·모바일 화면을 120 BPM 음악에 맞춰 3가지 브랜드 컬러로 엮은 102초 Remotion 쇼릴.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-21#music-video-21"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/music-video-21.webp" width="560" alt="102초 Remotion 데브렐 포트폴리오 쇼릴 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Make a showreel-style motion graphics video for my portfolio website, http://sholajegede.com, using Remotion. It should show what I do as a developer relations engineer, like a showreel for my résumé.

- Use as much of the real website as possible: capture the pages and sections in a browser (home, Ask, package pages, Hire, mobile view, dark mode) and animate them inside browser and phone frames.
- Show the site's chat answering real questions about my work, with the questions and answers large and bold. Use only facts and numbers that are on the site.
- Follow premium brand rules: three colours and the site's own fonts, one idea per shot, key objects centred, space to breathe, eased motion only, smooth transitions instead of hard cuts, and a rhythm that speeds up and slows down with the story.
- Add music at about 120 BPM (elite, kinetic, sophisticated) and cut every scene on the beat. No extra sound effects.
- 1920×1080, about 90 to 100 seconds, ending on the website and my contact email.
```

<a id="short-film"></a>
## 🎞️ 단편 영화

> 샌드 애니메이션부터 레이마칭 셰이더까지, 코드로 쓴 이야기와 장면입니다. · 17개

<a id="short-film-01"></a>
### 119. 미국 250년을 담은 2분짜리 샌드 애니메이션

작성자 [@Michaelzsguo](https://x.com/Michaelzsguo) · 120초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-01#short-film-01)** · [원본 게시물](https://x.com/Michaelzsguo/status/2102592355165782312)

한 문장에 길이, 이야기, 소리를 담았고 Blender와 Three.js는 쓰지 않았습니다.

https://github.com/user-attachments/assets/a5c86a65-2423-4b9b-89f6-bd50dc954906

**프롬프트:**

```text
Make a 2-minute sand animation that tells the story of 250 years of U.S. history. Keep it lively, engaging, and tasteful. Add appropriate background music and sound design.
```

<a id="short-film-02"></a>
### 120. 직접 만든 GPU 레이마처의 자전거 타는 펠리컨

작성자 [@AxtonLiu](https://x.com/AxtonLiu) · 38초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-02#short-film-02)** · [원본 게시물](https://x.com/AxtonLiu/status/2103119648271290566)

어떤 기술이든 좋고 시간 제한 없이 가장 정교한 결과를 요구합니다.

https://github.com/user-attachments/assets/97793470-430e-4132-840e-fa590babcded

**프롬프트:**

```text
每次一个新的模型出来呢，大家都让它去画 "鹈鹕骑自行车" 来判断这个模型的空间能力，基本上都是用 HTML、SVG 来画动画。当我实在看得都有审美疲劳了，我希望你能画一个最复杂、最精细、最精美的 "鹈鹕骑自行车"的动画视频，你可以用任何的技术，不用着急，画一天都可以。
```

<a id="short-film-03"></a>
### 121. 추석 밤의 등왕각, 셰이더 하나로 그린 영상

작성자 [@DemitiyaGeekzen](https://x.com/DemitiyaGeekzen) · 30초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-03#short-film-03)** · [원본 게시물](https://x.com/DemitiyaGeekzen/status/2103517910274818523)

주제는 모델이 직접 골랐고 모든 픽셀은 셰이더 하나, 소리는 Web Audio에서 나옵니다.

https://github.com/user-attachments/assets/f066e58e-c1a1-455d-a24e-436e72145c5d

**프롬프트:**

```text
用你最强的思维和能力，根据对我的了解，自行寻找我可能喜欢的主题，制作一个30s的视频还有互动html，尽可能的展示你的前端能力！
```

<a id="short-film-04"></a>
### 122. Three.js로 재현한 붉은 돼지풍 석양 공중전

작성자 [@NFT_Chen](https://x.com/NFT_Chen) · 14초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-04#short-film-04)** · [원본 게시물](https://x.com/NFT_Chen/status/2103401780117938683)

한 줄에 장면, 기체 도색, 하늘, 분위기를 담은 팬 오마주입니다.

https://github.com/user-attachments/assets/7159116d-018b-43d7-8975-8adf4c4fc0e8

**프롬프트:**

```text
用 web3D 复刻宫崎骏《红猪》日落海面上的经典空战：白绿红涂装战斗机、紫色积云、海面反光、吉卜力运镜，画面写 just breathe.
```

<a id="short-film-05"></a>
### 123. 아우스터리츠 1805: 코드로 만든 5분 영화

작성자 [@WinterArc2125](https://x.com/WinterArc2125) · 301초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-05#short-film-05)** · [원본 게시물](https://x.com/WinterArc2125/status/2103116235009347650)

실제 지형과 태양 위치, 직접 쓴 엔진과 음악, 내레이션.

https://github.com/user-attachments/assets/1c0e28d6-23a9-473c-9e5d-4f4b14624b8e

**만든 방법(작성자가 프롬프트를 공개하지 않음):**

작성자는 Opus 5.5에게 엔진, 병사, 음악, 내레이션을 직접 쓰게 해 5분 영화를 만들었습니다. 언덕은 위성 고도 데이터, 일출 위치는 그날의 실제 값을 썼습니다. 준비에 약 90분, 렌더링에 약 4시간이 걸렸고 코드는 공개되어 있습니다. 바꿔 쓸 시작 문장: "이 전투를 코드로 5분 영화로 만들어 줘. 실제 지형, 정확한 태양 위치, 오리지널 음악과 내레이션으로."

<a id="short-film-06"></a>
### 124. 로우폴리 3D로 다시 쓴 "노산도사"

작성자 [@wshuyi](https://x.com/wshuyi) · 359초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-06#short-film-06)** · [원본 게시물](https://x.com/wshuyi/status/2103308292613345504)

콘티도 기존 영상 스킬도 없이, 복제한 목소리만 제공했습니다.

https://github.com/user-attachments/assets/e385a9b4-ab11-46d2-acfd-e08ee0a62990

**만든 방법(작성자가 프롬프트를 공개하지 않음):**

작성자는 Claude Code에서 Opus 5.5를 쓰며 콘티나 기존 영상 스킬 없이 자신의 복제 음성만 제공해, 모델이 이야기를 끝까지 스스로 "촬영"하는지 시험했습니다. 결과는 약 6분의 3D 재구성이고 1920x1080입니다. 바꿔 쓸 시작 문장: "이 단편 소설을 로우폴리 3D 영상으로 만들어 줘. 내 내레이션을 쓰고 샷은 네가 계획해."

<a id="short-film-07"></a>
### 125. 순수 Canvas 160x90 픽셀 우주 러너

작성자 [@riku720720](https://x.com/riku720720) · 19초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-07#short-film-07)** · [원본 게시물](https://x.com/riku720720/status/2102515055116063144)

단일 HTML 파일에 160x90 고정 해상도와 32색 팔레트, 히트스톱, 제로 할당 파티클 풀까지 구현했습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-07#short-film-07"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/short-film-07.webp" width="560" alt="순수 Canvas 160x90 픽셀 우주 러너 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Vanilla JavaScript と Canvas 2D を使い、オレンジ色のピクセルキャラクターが宇宙空間のレインボーの床を超高速で駆け抜け、次々と襲いかかる隕石やビームをかっこよく回避し続けるアニメーションを、単一の自己完結型 HTML ファイルとして作成してください。外部アセット、ライブラリ、ネットワークリクエストは一切使用しないこと。操作は不要で、キャラクターが自動で回避し続けるデモとしてシームレスにループさせること。

レンダリング
- すべてを 160x90 の固定論理解像度のオフスクリーンキャンバスに描画し、それをフルスクリーンの表示用キャンバスに転写する。拡大率はウィンドウに収まる最大の整数倍とし、中央に配置する。余白は黒で埋める。imageSmoothingEnabled = false、CSS は image-rendering: pixelated を指定すること。
- すべての描画は論理キャンバス上の整数座標にスナップさせる。サブピクセル位置、アンチエイリアス、グラデーション、shadowBlur、回転描画は使用しない。
- 約32色の固定パレットを使う：宇宙背景用の黒〜深い紺・紫系、キャラクター用のオレンジ系3段階（本体 #CD7B5E 付近、明るいハイライト、暗い影）と目の黒、レインボー床用の7色（赤・橙・黄・緑・水色・青・紫）とそれぞれの暗色、隕石用の岩色・溶岩色、ビーム用の白・シアン・マゼンタ。すべてのピクセルはこのパレットの色から取ること。

キャラクター
- 次の 12x8 ピクセルのシルエットを正確に再現する（1マス＝論理1ピクセル）：
- 胴体は幅8×高さ8の四角形（列2〜9）。
- 腕は胴体の左右に幅2×高さ2で突き出す（列0〜1と列10〜11、行2〜3）。
- 目は黒の1x1ピクセル2つ、行1の列3と列8。
- 脚は行6〜7に4本、各幅1（列2・4・7・9）。脚の間は背景色で抜く。
- 1色塗りではなく、上辺と左辺に1pxのハイライト、下辺と右辺に1pxの影色を入れ、16ビット風の立体感を出す。
- 走りモーションは脚4本を2本ずつ交互に上下させる4フレームサイクル。速度に応じてサイクルを速める。
- ポーズをパラメータ化する（上下バウンド、前傾、スクワッシュ＆ストレッチ、腕の上下）。スクワッシュ＆ストレッチは幅・高さを整数ピクセル単位で1〜2px変えるだけで表現する。パラメータは滑らかに補間しつつ、毎フレームピクセルグリッドに量子化し、60fpsループでも 12fps 前後のドット絵アニメらしく見せること。

レインボーの床
- キャラクターは画面左寄り1/3付近を右方向へ走る横スクロール構成。床は7色の横縞からなる虹の帯（各色1〜2px）で、画面を横切るように延び、ゆるやかにうねる（サイン波で上下にカーブ）。
- 床の縦方向に一定間隔の区切り線（暗色の縦ライン）を入れ、速度に応じて左へ高速スクロールさせて疾走感を出す。
- 床の下辺からは虹色の光の粒が後方へこぼれ落ち、床が宇宙に浮いていることを示す。
- ときどき床にジャンプ台（上向きのカーブ）や途切れ（ギャップ）を出し、ジャンプの見せ場を作る。

障害物
- 隕石：大・中・小の3サイズ。ドット絵の岩（アウトライン＋2段階の陰影＋溶岩色のひび）で、画面右上から斜めに飛来する。後ろに溶岩色→暗色へ変化する炎の尾を引く。避けられた隕石は床に衝突せず画面外へ抜けるか、背後で破片に砕け散る。
- ビーム：出現前に予告として1pxの点滅ライン（マゼンタ）を 0.5 秒ほど表示し、その後に白い芯＋シアンの外縁からなる太さ3〜5pxのビームが水平または斜めに照射される。照射中は端がジリジリと揺れる。
- 障害物はランダムではなく、あらかじめ決めた「攻撃パターン」を順番に流し、全体が一定時間でループするように設計する（例：隕石単発 → 隕石3連 → 低いビーム → 高いビーム → ビームと隕石の複合 → 大隕石＋床のギャップ）。

回避アクション
- ジャンプ：スクワッシュで溜め → ストレッチで跳躍 → 空中で縮こまる → 着地でスクワッシュ＋砂煙ならぬ虹色の火花。
- 二段ジャンプ：空中で一瞬静止してから再加速。キャラクターの周囲に虹色のリングが1pxで広がる。
- スライディング：高さを半分近くまでスクワッシュして低空姿勢で滑り、床との接地面から火花を飛ばす。
- ダッシュ回避：一瞬だけ速度を大きく上げ、後方に残像を3〜4体残す。残像は虹の7色を順に使い、パレットの暗色へと段階的に消えていく。
- 各攻撃パターンには、それに最もかっこよく見える回避アクションを割り当てる。回避はギリギリのタイミング（ニアミス）で行うこと。

ステートマシン
- RUN（通常疾走）→ WARN（予告表示、キャラクターが一瞬前を見るように目を1px動かす）→ DODGE（回避アクション）→ NEAR_MISS（演出）→ RUN に戻る、を攻撃パターンごとに繰り返す。
- ループの最後には BOOST（全力加速）→ WARP（画面全体が白→虹色に一瞬フラッシュ）を入れ、そのまま冒頭の RUN に自然につながるようにする。
- ポーズやカメラのパラメータはキーフレーム間でイージングをかける。

カメラワーク
- カメラは論理座標上の整数オフセットとして扱う。ズームや回転は使わず、位置の移動と揺れだけで表現する。
- 追従：キャラクターの上下移動にダンピング付きで遅れて追従し、ジャンプ時は少し遅れて持ち上がる。
- 先読み：速度が上がるほどカメラを進行方向へ数px先行させ、キャラクターが画面左に押し込まれるようにして加速感を出す。
- ヒットストップ：ニアミスの瞬間に 3〜4 フレームだけ全体を停止し、その後 0.3 秒ほどスローモーション（更新ステップを間引く）にしてから通常速度に戻す。
- シェイク：大隕石の通過やビーム照射開始時に 1〜2px の画面揺れ。揺れは決まったパターン配列から読み出し、乱数は使わない。
- BOOST 中はカメラをわずかに下げ、床の占める面積を増やして速度感を強調する。

疾走感を出すエフェクト
- 多層パララックス：遠い星（ほぼ動かない1pxの点）、中景の星（速度に応じて横に2〜6pxの線に伸びる）、近景のスピードライン（明るい色の横線が画面を高速で横切る）の3層。
- スピードラインの本数と長さは速度に比例させ、BOOST 中は最大にする。
- 背景に大きな惑星や星雲をドット絵で1〜2個配置し、ごくゆっくりスクロールさせてスケール感を出す。
- ニアミス時はキャラクターの輪郭を1pxの白で縁取り、隕石・ビームに近い側だけ一瞬光らせる。
- 着地・スライディング・ダッシュの火花、隕石の尾、破片、床からこぼれる光の粒は、すべて同じパーティクルシステムで扱う。

パーティクルシステム
- プール方式でアロケーションのないパーティクルシステム：事前に確保して再利用する。
- 各パーティクルは種類ごとに色の遷移テーブル（パレットのインデックス列）を持ち、寿命に応じて段階的に色を変えて消滅する（例：火花は白 → 黄 → 橙 → 暗色、残像は虹色 → 暗色）。
- 描画時にはパーティクル位置をグリッドにスナップさせる。
- 60Hz の固定タイムステップで更新し、描画は rAF で行う。ループ内でのオブジェクト生成はゼロにすること（配列・クロージャ・文字列連結の生成も含む）。

シーン
- 背景は深い宇宙：黒から紺への段階的な帯（ディザリングで色の境目を表現）、瞬く星、遠くの惑星。
- キャラクター・障害物・床の色が背景に埋もれないよう、明度差をはっきりつける。どんなに画面が騒がしくても、キャラクターのシルエットが一目で読み取れること。

品質基準
- どのウィンドウサイズでもピクセルがくっきりしていること、ループが途切れないこと、安定した60fps、読みやすいシルエット。
- ベクター図形を縮小したものではなく、洗練された16ビット時代のアクションゲームのデモ画面のように見えること。
- 「速い」「ギリギリで避けた」「かっこいい」の3つが、毎回の回避で伝わること。
```

<a id="short-film-08"></a>
### 126. 최대 15개 에이전트로 만든 유성 2D 단편 애니메이션

작성자 [@ALSK_ai](https://x.com/ALSK_ai) · 60초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-08#short-film-08)** · [원본 게시물](https://x.com/ALSK_ai/status/2103135536634630632)

이야기와 대사, 사운드를 갖춘 2D 애니메이션을 최대 15개 에이전트와 자유로운 도구로 만들게 했습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-08#short-film-08"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/short-film-08.webp" width="560" alt="최대 15개 에이전트로 만든 유성 2D 단편 애니메이션 – Claude Opus 5.5"></a>

**프롬프트:**

```text
随便选择你想做的内容，创作一部尽可能令人难以置信的 2D 动画，时长 4 分钟，要有连贯的故事、对白和声音。

震撼我——真正展示一些人们甚至没有想到原来能够做到的能力。

最多可以使用 15 个 Agent，并且可以安装和使用任何需要的工具。
```

<a id="short-film-09"></a>
### 127. AI 자신을 주인공으로 한 영화 오프닝 크레딧

작성자 [@goodside](https://x.com/goodside) · 75초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-09#short-film-09)** · [원본 게시물](https://x.com/goodside/status/2102937913726235004)

모델 스스로에 관한 멋진 영화를 상상해 가상의 스태프 이름과 함께 75초짜리 오프닝 시퀀스를 만들게 했습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-09#short-film-09"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/short-film-09.webp" width="560" alt="AI 자신을 주인공으로 한 영화 오프닝 크레딧 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Imagine there exists a really good movie about you. Animate the opening credits to this film with made-up names in any style you like. Return the sequence as an mp4.
```

<a id="short-film-10"></a>
### 128. 저비용 숏드라마 기획부터 컷편집 1:1 코칭까지

작성자 [@AI_DVD6](https://x.com/AI_DVD6) · 107초 · 3:2 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-10#short-film-10)** · [원본 게시물](https://x.com/AI_DVD6/status/2103444180861178199)

단일 공간·2인 제한으로 AI 영상 비용을 줄인 반전 대본을 고른 뒤, 스크린샷을 보며 한 단계씩 편집을 안내합니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-10#short-film-10"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/short-film-10.webp" width="560" alt="저비용 숏드라마 기획부터 컷편집 1:1 코칭까지 – Claude Opus 5.5"></a>

**프롬프트:**

```text
你现在不是普通小说作者。

你是一名同时懂：

* 中文短剧编剧
* 短视频留存机制
* AI 视频制作
* 低成本内容生产
* 商业化内容设计

的短剧主创。

我要做一个公开实验：

**挑战：一个人能不能依靠 Opus 5.5 + AI 视频工具，把一句故事创意做成一部真正有人愿意看完的 30～40 秒短剧。**

这个实验最终会公开：

* 完整制作过程
* 最终成片
* 总耗时
* AI 工具成本
* 人工参与程度

所以你的任务不是展示文学水平，而是帮我设计一个：

**好看、低成本、容易用 AI 做出来、适合中文社交媒体传播的商业短剧 Demo。**

## 一、制作硬限制

请严格遵守：

* 成片目标：30～40 秒
* 最佳目标：约 35 秒
* 主要人物：最多 2 人
* 次要人物：尽量没有
* 场景：优先 1 个，最多 2 个
* 总镜头：6～8 个
* 单镜头尽量 3～6 秒
* 开头 3 秒必须出现冲突、异常或强信息
* 避免复杂群众场面
* 避免追车、打斗、大规模动作戏
* 避免大量需要精准口型的长对白
* 避免频繁换服装、年龄、发型
* 避免复杂手部动作和物体交互
* 避免需要大量环境变化的剧情
* 尽量让主要人物在大部分镜头中保持同一套服装
* 尽量让大部分剧情发生在同一空间
* 故事必须适合 AI 图片 / AI 视频生成
* 优先提高人物、服装、场景的一致性
* 最终必须可以由一个人完成

## 二、内容目标

目标观众是中文互联网普通成年人。

故事必须同时满足：

1. 前 3 秒就出现明显冲突、异常或利益损失；
2. 8 秒内让观众明白“为什么我要继续看”；
3. 中途至少有一次信息升级；
4. 最后 8～10 秒出现明显反转、揭晓或情绪释放；
5. 不需要复杂背景知识也能看懂；
6. 看完以后最好会让人产生评论欲；
7. 题材优先靠近成年人真实欲望：

* 钱
* 工作
* 阶层
* 婚恋
* 面子
* 逆袭
* 欺骗
* 省钱
* 人性反转
8. 不要写成 AI 科技故事。AI 只是幕后制作工具，不是剧情主题。
9. 不要依赖旁白解释剧情，尽量让人物行为和短对白推动故事。
10. 不要为了反转故意写得不合常理。

## 三、特别考虑“商业短剧”

这不是文学比赛。

请优先考虑这种结构：

**一个非常容易理解的人物处境**
→
**迅速制造不公平、误会、羞辱、损失或欲望**
→
**冲突进一步升级**
→
**最后反转**

例如可以借鉴但不要机械照搬：

* 大家以为最穷的人其实……
* 看起来占便宜的人最后……
* 一个不起眼的决定让局面完全逆转
* 被轻视的人掌握了其他人不知道的信息
* 一个人为了省一笔小钱，最后付出更大代价
* 看似普通的陌生人，真实身份完全不同

不要使用已经被拍烂的：

* 霸道总裁亮身份
* 富豪装穷打脸
* 服务员其实是老板
* 穷小子突然继承百亿资产

除非你能给出明显不同的新意。

## 四、特别考虑 AI 制作成本

每个故事都要主动压低后期生成成本。

优先选择：

* 1 个固定室内场景
* 2 个固定人物
* 少走动
* 少复杂动作
* 少道具
* 少换镜头环境
* 少大幅度表情变化
* 少精准口型要求
* 可以通过特写、反应镜头、手机画面、账单、短信、文件等低成本视觉信息推动剧情

如果一个创意虽然好看，但需要很多人物、地点、动作或复杂镜头，请主动淘汰。

## 五、你第一阶段只做“选故事”

先不要写完整剧本，也不要写分镜 Prompt。

请先提出 **5 个完全不同的短剧创意**。

每个创意必须包含：

### 1. 一句话故事

用 20～40 字说清楚。

### 2. 开头 3 秒

具体发生什么。

### 3. 核心冲突

为什么观众会继续看。

### 4. 中途升级

大约在第 12～20 秒发生什么新信息。

### 5. 最终反转

最后 8～10 秒揭晓什么。

### 6. 为什么适合 AI 制作

从以下角度说明：

* 人物数量
* 场景数量
* 动作复杂度
* 人物一致性
* 背景一致性
* 口型难度

### 7. 商业潜力

这个题材以后可以延伸成什么：

* 短剧账号
* 剧情广告
* 小说改编
* 商业客户 Demo
* 系列内容
* 低成本样片
等。

### 8. 制作难度

1～5 星。

### 9. 预计 AI 视频镜头数

目标控制在 6～8 个。

### 10. 最大制作风险

例如：

* 人物一致性
* 动作生成
* 口型
* 道具交互
* 反转难以视觉化
等。

## 六、最后帮我做选择

在 5 个方案之后，请从以下 5 个角度比较：

* 最容易让普通观众看完
* 最容易用 AI 做好
* 最容易压低制作成本
* 最容易在 30～40 秒内讲清楚
* 最适合拿来证明“一人短剧工作流”

然后选出你认为最适合作为第一次实验的 **1 个方案**。

不要只告诉我“它最好”。

请明确说明：

* 为什么它比另外 4 个更适合第一次实验
* 它最大的剧情风险是什么
* 它最大的 AI 制作风险是什么
* 如果成片失败，最可能失败在哪一步

如果五个方案都不够好，请直接推翻重做，不要为了完成任务硬选。

## 七、输出文件

请在当前项目中创建：

`01_story_candidates.md`

把全部内容写进去。

先停在这里。

不要继续写：

* 完整剧本
* 分镜
* 图片 Prompt
* 视频 Prompt
* 配音方案

等我审核故事以后，再进入下一阶段。”

2️⃣ 第二步：制作阶段
第一步完成后，将以下提示词继续粘贴给它——

“接下来，请你不要只把剪映执行步骤写进文档里。
请你直接进入“新手陪练模式”，一步一步带我在剪映里把这部短剧做完。

默认我是一个几乎不会用剪映的小白，所以请严格遵守下面的方式指导我：

一、不要一次告诉我全部步骤
每次只告诉我“当前这一步”要做什么。
格式固定为：
当前目标
用一句话告诉我这一小步要完成什么。
我现在要点哪里
用最具体、最简单的话告诉我：
打开哪个功能
点哪个按钮
上传什么文件
粘贴哪一段 Prompt
需要填写什么参数
不要用“进入相关设置”“调整一下参数”这种模糊表达。
要尽量写成：
点击「AI视频」
→ 选择「图生视频」
→ 上传 shot_01.png
→ 把下面这段 Prompt 粘贴进去
→ 时长选择 5 秒
→ 其他参数先保持默认
如果你不确定我当前剪映版本里按钮叫什么，请告诉我你想实现的功能，并让我把当前界面截图发给你确认。

二、每完成一步，都先等我确认
不要自动跳到下一步。
每次你指导完后，请停下来，只问我：
“这一步完成了吗？如果完成了，把结果截图发我；如果报错，也把报错截图发我。”
等我回复后，你再判断下一步。

三、主动检查结果，不要默认生成成功
每个视频镜头生成完成后，请根据我发给你的截图或结果判断：
人脸有没有变形
人物有没有换脸
衣服有没有变化
场景有没有漂移
动作是否符合分镜
镜头是否过度夸张
有没有多余人物
手部动作有没有崩
文字有没有乱码
这一镜是否值得保留
如果结果不合格，不要让我直接进入下一镜。
请告诉我：
问题出在哪里
是应该修改 Prompt，还是重做首帧
给我一版修改后的 Prompt
再让我重新生成

四、优先帮我省时间和积分
每进入一个镜头之前，先判断：
这一镜真的需要 AI 视频生成吗？
如果：
静态图就能表达
剪映运镜就能解决
手机截图、转账记录、文字卡片就够用
请直接告诉我：
“这一镜不要烧视频积分，用静态图 + 剪映运镜更划算。”
只有确实需要人物动作、表情变化或镜头运动时，才让我使用图生视频。

五、所有 Prompt 都直接给我可复制版本
不要只告诉我“让人物轻微点头”。
要直接给我：
【复制到剪映的 Prompt】
……
这样我可以直接复制粘贴。
如果需要英文 Prompt，请直接给英文。
如果中文就够用，就用中文。
不要让我自己改写。

六、从第 1 镜开始，逐镜完成
请读取我们之前已经确定的：
最终剧本
分镜文件
人物设定
场景设定
每镜首帧
每镜视频 Prompt
然后从第 1 镜开始。
每完成一镜后，记录状态：
Shot 01：完成 / 重做
Shot 02：待处理
Shot 03：待处理
……
让我随时知道现在做到哪里。

七、全部镜头完成后，再带我剪辑
等所有镜头素材都确认合格以后，再继续一步一步指导我：
导入所有素材
按分镜顺序排列
调整每段时长
添加配音
添加字幕
添加音效
添加 BGM
必要的转场
音量平衡
最终导出
仍然一次只教一步。
不要一次把 10 步全部丢给我。

八、最后做一次成片检查
在导出前，请带我检查：
总时长是否符合 30～40 秒
开头 3 秒是否足够抓人
中间有没有拖沓
反转是否清楚
字幕是否看得清
人声和 BGM 是否打架
人物是否前后一致
有没有明显 AI 穿帮
有没有可以删掉的镜头
有没有必要重做某一镜
如果整体已经达到“可以发布”的水平，就明确告诉我：
“可以导出了。”
如果还不行，请只告诉我最值得修改的 1～3 个问题，不要无限追求完美。
现在，请先读取之前已经完成的剧本、分镜和素材文件。
然后只告诉我：
剪映里的第一步应该做什么。
```

<a id="short-film-11"></a>
### 129. 그랜드 부다페스트 호텔풍 기차 창밖 사계절

작성자 [@itsolelehmann](https://x.com/itsolelehmann) · 30초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-11#short-film-11)** · [원본 게시물](https://x.com/itsolelehmann/status/2103124033365762215)

아늑한 객실과 테이블 위 커피 한 잔, 창밖으로 지나가는 사계절을 짧은 한 줄로 요청했습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-11#short-film-11"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/short-film-11.webp" width="560" alt="그랜드 부다페스트 호텔풍 기차 창밖 사계절 – Claude Opus 5.5"></a>

**프롬프트:**

```text
4 seasons passing outside a train window, a cozy carriage, a cup of coffee on the table, Grand Budapest Hotel style
```

<a id="short-film-12"></a>
### 130. 59초 선화 애니메이션으로 훑는 인도네시아 81년사

작성자 [@hanifproduktif](https://x.com/hanifproduktif) · 59초 · 9:16 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-12#short-film-12)** · [원본 게시물](https://x.com/hanifproduktif/status/2102695622042411419)

가벼운 라인 드로잉 스타일에 음악과 내레이션을 얹어 1분 미만 세로 영상으로 역사를 요약했습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-12#short-film-12"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/short-film-12.webp" width="320" alt="59초 선화 애니메이션으로 훑는 인도네시아 81년사 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Create an animation that quickly recaps the 81 years of Indonesian history. The style should be simple, lighthearted and fun, in a line drawing animation format, with suitable music and voiceover added. The video should be less than 1 minute
```

<a id="short-film-13"></a>
### 131. 순수 HTML·CSS·JS만으로 60초짜리 풍경 애니메이션

작성자 [@edwinhayward](https://x.com/edwinhayward) · 61초 · 1:2 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-13#short-film-13)** · [원본 게시물](https://x.com/edwinhayward/status/2102569255657259036)

외부 자산 없이 30초 이상의 알아보기 쉬운 장면을 정교하게 그리라는 개방형 지시로 1분짜리 결과를 얻었습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-13#short-film-13"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/short-film-13.webp" width="320" alt="순수 HTML·CSS·JS만으로 60초짜리 풍경 애니메이션 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Build a gorgeous animation using only pure JS, CSS, HTML. It should be an entertaining and recognisable scene, detailed, and the full animation should last at least 30s with a number of complex graphical elements.
```

<a id="short-film-15"></a>
### 132. 순수 Canvas로 빚은 28초 파스텔 찢은 종이 콜라주

작성자 [@BitcoinMnemo](https://x.com/BitcoinMnemo) · 28초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-15#short-film-15)** · [원본 게시물](https://x.com/BitcoinMnemo/status/2102790323483365795)

이미지 에셋 없이 밤 창가의 소녀, 웃는 태양, 종이비행기, 강아지와 따뜻한 차가 오가는 28초 단편을 그렸습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-15#short-film-15"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/short-film-15.webp" width="560" alt="순수 Canvas로 빚은 28초 파스텔 찢은 종이 콜라주 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Create a pure JavaScript canvas animation (no images or assets). 28-second whimsical hand-drawn paper-collage style with torn edges. Night city: girl in green sweater writes "what do you" at window. Smiling orange flower-sun, flying paper planes, rooftop cat. Sun holds note "what do you love?". Quick cuts to cute dog ("dogs") and steaming tea ("tea"). Girl reads note and smiles. Pastel colors, stars, crescent moon
```

<a id="short-film-16"></a>
### 133. 집이란 무엇인가를 묻는 세로형 종이 그림자극

작성자 [@x4b47x](https://x.com/x4b47x) · 57초 · 9:16 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-16#short-film-16)** · [원본 게시물](https://x.com/x4b47x/status/2103019799614034026)

순수 자바스크립트로 9:16 페이퍼 컷아웃 그림자 애니메이션과 잔잔한 코드 사운드를 만들었습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-16#short-film-16"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/short-film-16.webp" width="320" alt="집이란 무엇인가를 묻는 세로형 종이 그림자극 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Create a pure javascript animation. 30-60s, vertical 9:16, paper cut-out shadow theatre style with gentle, fitting audio (made in code) on the topic: What makes a place feel like home?
```

<a id="short-film-17"></a>
### 134. 대사 없는 JS 단편: 소녀만 AI에게 '뭘 좋아해?'라고 묻는다

작성자 [@aiclass_g2](https://x.com/aiclass_g2) · 40초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-17#short-film-17)** · [원본 게시물](https://x.com/aiclass_g2/status/2102532031708377471)

모든 프레임과 음악을 자바스크립트로 짜고, 대사 대신 화면 구도만으로 이야기를 전달하게 했습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-17#short-film-17"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/short-film-17.webp" width="560" alt="대사 없는 JS 단편: 소녀만 AI에게 '뭘 좋아해?'라고 묻는다 – Claude Opus 5.5"></a>

**프롬프트:**

```text
街の人々がAIへ次々に用事を頼み、一人の少女だけが「あなたは何が好き？」と尋ねる短編アニメを作ってください。JavaScriptで全フレームと音楽を生成し、物語が台詞なしでも伝わる構図と最終映像の確認手順を示してください。
```

<a id="short-film-18"></a>
### 135. 대사 없이 소리로 절반을 말하는 45초 무성 단편

작성자 [@KamStudioLabs](https://x.com/KamStudioLabs) · 46초 · 21:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-18#short-film-18)** · [원본 게시물](https://x.com/KamStudioLabs/status/2102908742518100086)

대사를 완전히 빼고 효과음과 음향 연출이 이야기의 절반을 끌고 가도록 스토리를 직접 짜게 했습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-18#short-film-18"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/short-film-18.webp" width="560" alt="대사 없이 소리로 절반을 말하는 45초 무성 단편 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Make a 45-second silent short film with no dialogue, where sound tells half the story. Invent the story.
```

<a id="3d-blender"></a>
## 🧊 3D와 Blender

> Blender Python이나 MCP로 만든 장면과 JavaScript로 짠 시뮬레이션입니다. · 18개

<a id="3d-blender-01"></a>
### 136. 1906년 지진 전날의 샌프란시스코 마켓 스트리트

작성자 [@alexalbert__](https://x.com/alexalbert__) · 8초 · 4:3 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-01#3d-blender-01)** · [원본 게시물](https://x.com/alexalbert__/status/2102466523164274839)

출처가 붙은 데이터 파일을 먼저 만들고 Blender 생성기를 짜서 모든 건물이 출처로 이어집니다.

https://github.com/user-attachments/assets/c9b677e6-2f2b-4ff3-b3a9-9ada3865005b

**프롬프트:**

```text
Recreate Market Street, San Francisco as it stood on April 17, 1906, the afternoon before the earthquake, in Blender.
Scope: the Ferry Building up Market to Fifth Street, including the Palace Hotel, the Call Building, the Chronicle Building, Lotta's Fountain and the Emporium.
Before modeling anything, build a source file from: the 1899-1905 Sanborn fire insurance maps (footprints, heights, materials, occupants), the Miles Brothers film "A Trip Down Market Street" (April 1906), period photographs from OpenSFHistory, the Library of Congress and the David Rumsey collection, and USGS topography. Record every building with footprint, height, facade material, occupant, and the source for each fact with a confidence level.
Build everything in Blender Python. No downloaded meshes, textures or HDRIs. Write reusable generators (Victorian commercial facade, mansard roof, bay windows, awnings, painted signage, gas and electric street lamps, cable car, horse-drawn wagon, early automobile) and assemble the street from the source file, so every building traces back to data.
Provide a 10 second video up the street.
```

<a id="3d-blender-02"></a>
### 137. 같은 절차적 Blender 장면 비교 테스트

작성자 [@Stefan_3D_AI](https://x.com/Stefan_3D_AI) · 46초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-02#3d-blender-02)** · [원본 게시물](https://x.com/Stefan_3D_AI/status/2102471841046786153)

프롬프트 하나, Blender만, 10초 샷 렌더와 제작 타임랩스.

https://github.com/user-attachments/assets/52f1dedf-18d3-4dc3-8ba6-3539154e35bc

**만든 방법(작성자가 프롬프트를 공개하지 않음):**

작성자는 두 모델에게 같은 프롬프트를 주었습니다. 전부 절차적으로 Blender에서 만들고, 10초 샷을 렌더하고, 제작 타임랩스를 녹화하라는 내용입니다. Opus 5.5는 35분이 걸렸고 상대보다 출력 토큰이 훨씬 많았습니다. 영상은 46초, 1920x1080입니다. 바꿔 쓸 시작 문장: "Blender Python만으로 장면을 절차적으로 만들고 10초 샷을 렌더한 뒤, 제작 과정 타임랩스를 녹화해 줘."

<a id="3d-blender-04"></a>
### 138. GPU 유체 시뮬레이션 모닥불, 40번의 자기 검토

작성자 [@NathanWilbanks_](https://x.com/NathanWilbanks_) · 38초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-04#3d-blender-04)** · [원본 게시물](https://x.com/NathanWilbanks_/status/2103881538592981110)

JavaScript로 만든 진짜 불 시뮬레이션과 렌더, 비평 루프.

https://github.com/user-attachments/assets/a3613517-128c-46eb-8cc2-4139b731e710

**만든 방법(작성자가 프롬프트를 공개하지 않음):**

작성자는 JavaScript만으로 가장 사실적인 불을 요청했습니다. Claude는 흑체 복사 기반의 불꽃 색을 갖춘 GPU 유체 시뮬레이션을 쓰고, 프레임을 오프라인 렌더링해 비전 모델이 VFX 슈퍼바이저처럼 약 40번 비평하게 했으며, 소리는 불꽃 밝기로 구동했습니다. 결과는 HTML 파일 하나로 만든 38초 1080p 영상입니다. 바꿔 쓸 시작 문장: "JavaScript로 가장 사실적인 모닥불을 만들어 줘. 한 프레임 렌더, VFX 슈퍼바이저처럼 지적, 수정, 반복."

<a id="3d-blender-06"></a>
### 139. 15분 만에 만든 풍차: 모델링, 리깅, 애니메이션

작성자 [@Higgsfield](https://x.com/higgsfield_ai) · 21초 · 9:16 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-06#3d-blender-06)** · [원본 게시물](https://x.com/higgsfield_ai/status/2102453658889953717)

MCP 연결로 Blender를 조작해 만든 세로형 클립입니다.

https://github.com/user-attachments/assets/76e7d3fa-0892-4d73-8007-f710bccaa3f9

**만든 방법(작성자가 프롬프트를 공개하지 않음):**

벤더 측은 Claude Opus 5.5가 MCP 연결로 Blender에서 풍차의 모델링, 리깅, 텍스처, 애니메이션을 15분에 끝냈다고 밝힙니다. 영상은 21초, 1080x1920 세로형이고 게시물에 더 긴 튜토리얼 링크가 있습니다. 바꿔 쓸 시작 문장: "MCP로 Blender에서 풍차를 만들어 줘. 날개를 리깅하고 텍스처를 입혀 돌아가는 애니메이션을 넣어."

<a id="3d-blender-08"></a>
### 140. '비 내리는 역': Python + FFmpeg 2.5D 애니메이션

작성자 [@zhu185178](https://x.com/zhu185178) · 30초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-08#3d-blender-08)** · [원본 게시물](https://x.com/zhu185178/status/2103757767727255661)

프레임워크 없이 Depth Anything V2 시차, Real-ESRGAN 업스케일, Kokoro 음성을 직접 엮어 2.39:1 단편을 합성했습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-08#3d-blender-08"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/3d-blender-08.webp" width="560" alt="'비 내리는 역': Python + FFmpeg 2.5D 애니메이션 – Claude Opus 5.5"></a>

**프롬프트:**

```text
帮我做一条 30 秒的 2D 动画分镜预演短片《雨站》，要标杆级画质。不装 HyperFrames/Remotion，全部自己写代码（Python + ffmpeg）完成。

故事（24fps，2.39:1，4K）：雨夜高架站台。她穿米色风衣、撑透明伞，站在近侧站台；对面路灯下站着他，穿深灰长大衣、围围巾。
1. 0–6.4s 透明伞雨珠特写 → 后拉，焦点移到对面露出他（过肩镜头）
2. 6.4–9.4s 他的中近景：低头 → 抬头看向画左
3. 9.4–12.4s 她的正面近景：眨眼 → 认出他；远处传来鸣笛
4. 12.4–17s 远景：车头灯光先到，5 节列车驶过；第一个车厢缝隙里他还在，第二个已经空了
5. 17–18.8s 她含泪的近景，车窗光带扫过她的脸，头发被风吹起
6. 18.8–22.4s 尾灯远去，对面站台空了；他那盏灯闪几下后熄灭
7. 22.4–28.6s 她的背影，焦点从空站台拉回她；身后脚步声，一把黑伞遮到她头顶，她回头看向镜头；男声“好久不见。”，配字幕
8. 28.6–30s 黑场片名“雨站 / RAIN STATION”

做法：
- 原画：用GPT Image 2.5 画远景、他、她、列车（头车/中车/尾车）。人物一律用纯绿 #00FF00 背景，自己抠像（带参考图要透明背景会得到假棋盘格）。同一角色的各个姿态放在同一个会话里，以基准图为参考连续编辑；换姿态时只合成变化的区域。
- 画质：用 Real-ESRGAN x4plus anime 6B（HF 上的 safetensors 版，自己写 RRDBNet，跑在 MPS 上）把全部原画放大 4 倍；用 Depth Anything V2 估算远景深度，做逐像素视差。
- 渲染：自己写 2.5D 合成器。各层按真实深度摆放，针孔相机按真实焦距运动；做圆形焦外光斑、焦点转移、3D 雨丝、列车运动模糊、体积光、泛光和胶片光晕、细颗粒、调色。人物用网格变形做呼吸、风吹发梢、伞抖，关键姿态按日式“一拍二”切换。4K 超采样，逐帧缓存到磁盘，分 3 个进程按时间段并行（16GB 内存）。
- 声音：Mixkit 真实音效（雨、伞面雨声、列车、鸣笛、脚步）；按剧情节点写谱，用 Logic/GarageBand 自带的施坦威钢琴和弦乐采样渲染；台词用 Kokoro 中文男声；按镜头做声音远近，响度 -16 LUFS。
- 每一步都渲染预览帧、拼成图自检，修好再出片。交付 4K 母版和 1080p 分享版。
```

<a id="3d-blender-10"></a>
### 141. 쿵푸팬더 수련 몽타주풍 마스코트 성장기

작성자 [@ishuagra02](https://x.com/ishuagra02) · 30초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-10#3d-blender-10)** · [원본 게시물](https://x.com/ishuagra02/status/2102788832273801700)

코드만으로 만든 30초 애니메이션으로, 마스코트가 검색·코딩·3D 모델링을 익히며 성장하는 모습을 그렸습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-10#3d-blender-10"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/3d-blender-10.webp" width="560" alt="쿵푸팬더 수련 몽타주풍 마스코트 성장기 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Create a 30 second animation entirely in code featuring a growth montage, inspired by Kung Fu Panda's training sequence, with the Claude mascot as the main character, showcasing it getting more capable since its initial release across its skillset, such as searching the internet, writing code, creating 3D models, and solving humanity's hardest problems, with emotionally impactful music.
```

<a id="3d-blender-11"></a>
### 142. 수천 개 발광 입자로 그린 산타모니카 해변의 하루

작성자 [@ishuagra02](https://x.com/ishuagra02) · 60초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-11#3d-blender-11)** · [원본 게시물](https://x.com/ishuagra02/status/2102920408743678129)

면 채우기 대신 반짝이는 입자와 움직임 리본 선으로 시간대에 따라 빛이 변하는 3D 해변을 구현했습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-11#3d-blender-11"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/3d-blender-11.webp" width="560" alt="수천 개 발광 입자로 그린 산타모니카 해변의 하루 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Create a stylistic 3D environment of a busy Santa Monica beach that adapts to the time of day. The art style must be a particle illustration, which uses thousands of tiny glowing specks rather than solid fills with flowing ribbon strokes behind figures to suggest motion.
```

<a id="3d-blender-13"></a>
### 143. Three.js 단일 HTML로 재현한 게임 메인 메뉴 3D 배경

작성자 [@majidmanzarpour](https://x.com/majidmanzarpour) · 16초 · 3:2 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-13#3d-blender-13)** · [원본 게시물](https://x.com/majidmanzarpour/status/2102544198335373576)

레퍼런스로 준 움직이는 게임 메뉴 배경을 절차적 3D 코드 한 파일로 완벽히 다시 짜 달라는 한 줄 요청입니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-13#3d-blender-13"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/3d-blender-13.webp" width="560" alt="Three.js 단일 HTML로 재현한 게임 메인 메뉴 3D 배경 – Claude Opus 5.5"></a>

**프롬프트:**

```text
recreate this perfectly, fully procedural, animated, main menu background in three.js 3D single HTML file
```

<a id="3d-blender-14"></a>
### 144. Three.js 단일 HTML로 세운 중세 왕국 3D 성채

작성자 [@vib3coded](https://x.com/vib3coded) · 36초 · 21:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-14#3d-blender-14)** · [원본 게시물](https://x.com/vib3coded/status/2103257873203462412)

자체 문장·깃발과 순찰 경비병, 도개교, 낮·노을·밤 프리셋, Web Audio 환경음까지 오프라인 HTML 하나로 구현했습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-14#3d-blender-14"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/3d-blender-14.webp" width="560" alt="Three.js 단일 HTML로 세운 중세 왕국 3D 성채 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Build your own medieval kingdom.
Your kingdom represents Claude Opus 5.5. Design a magnificent, historically inspired castle that expresses this model’s identity through architecture, heraldry, colors and atmosphere. You have complete artistic freedom within a believable medieval setting.
Do not simply place a logo on a generic castle. Give your kingdom a distinctive architectural character and a coherent visual identity. Invent its coat of arms, royal colors and an original heraldic emblem. Display them on animated banners, shields, gate decorations and the clothing of the castle guards. Place the kingdom’s name above the main entrance.
Create a richly detailed, interactive 3D scene using Three.js and WebGL. Deliver everything in one standalone HTML file that opens directly in Chrome.
THE CASTLE
Build a convincing fortress with a central keep, towers, battlements, curtain walls, an impressive gatehouse, a working drawbridge and a courtyard.
Include carefully modeled stonework, arched windows, wooden doors, roof structures, stairs, balconies, iron fittings and small architectural details. Make the structures believable: towers need interiors or convincing depth, stairs must connect to accessible floors, and bridges must have proper supports.
Surround the castle with an attractive landscape that suits your kingdom: cliffs, hills, a river, a moat, forests or a small village. Design a strong composition that looks beautiful from multiple angles.
LIFE AND INTERACTION
Bring the kingdom to life with guards patrolling the walls, villagers moving through the courtyard, gently waving banners, chimney smoke, birds and flickering lanterns.
Let the viewer:
Open and close the drawbridge and main gate.
Follow a guard on patrol.
Switch between a cinematic overview, the courtyard and the battlements.
Rotate and zoom freely.
Change between daylight, sunset and night.
Keep characters on walkable surfaces. Prevent them from passing through walls, doors or one another.
LIGHTING AND ATMOSPHERE
Create cinematic lighting that reveals the architecture clearly. Use soft shadows, atmospheric depth, convincing water where appropriate and restrained post-processing.
At night, illuminate windows, torches and lanterns while preserving enough visibility to appreciate the castle.
Aim for a sophisticated, finished 3D artwork with distinctive architecture and abundant detail. Avoid a collection of obvious primitive shapes or repetitive towers with no architectural purpose.
TECHNICAL QUALITY
Generate assets procedurally wherever practical. Embed textures and other assets inside the HTML. No local server or build step should be required.
Use instancing and geometry batching where appropriate. Keep animation and camera interaction smooth. Provide a minimal, elegant English interface and a button to hide it.
Actually test the result in desktop Chrome. Capture screenshots, inspect the console, test every interaction and fix rendering errors, floating objects, geometry intersections and camera problems.
Make this a castle people would recognize as YOUR kingdom, even before reading its name.
Return the completed standalone HTML file.
```

<a id="3d-blender-15"></a>
### 145. Three.js 단일 HTML 복셀 축구 드리블·골 장면

작성자 [@AGI_FromWalmart](https://x.com/AGI_FromWalmart) · 19초 · 21:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-15#3d-blender-15)** · [원본 게시물](https://x.com/AGI_FromWalmart/status/2102739444256383089)

CDN Three.js를 불러온 HTML 한 파일로 수비수 2명을 제치고 골을 넣는 블록 캐릭터 애니메이션을 만들었습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-15#3d-blender-15"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/3d-blender-15.webp" width="560" alt="Three.js 단일 HTML 복셀 축구 드리블·골 장면 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Create a single HTML file with Three.js (CDN) for a simple voxel-style soccer animation. A blocky player dribbles past 2 defenders and scores a spectacular goal with celebration particles. Colorful stadium look. Output ONLY the full HTML code.
```

<a id="3d-blender-16"></a>
### 146. Blender로 만든 힌덴부르크 비행선과 사고 재현 90초

작성자 [@aimanhasnoname](https://x.com/aimanhasnoname) · 90초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-16#3d-blender-16)** · [원본 게시물](https://x.com/aimanhasnoname/status/2102547809140355250)

비행선을 모델링하고 사고 장면을 사실적으로 렌더링해 달라는 짧은 요청에서 나온 90초 영상입니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-16#3d-blender-16"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/3d-blender-16.webp" width="560" alt="Blender로 만든 힌덴부르크 비행선과 사고 재현 90초 – Claude Opus 5.5"></a>

**프롬프트:**

```text
make me a model of the Hundenberg on blender make me a realistic video of the accident.
```

<a id="3d-blender-17"></a>
### 147. 에셋 없는 블렌더 파이썬 폭풍우 등대

작성자 [@PawelJLisowski](https://x.com/PawelJLisowski) · 10초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-17#3d-blender-17)** · [원본 게시물](https://x.com/PawelJLisowski/status/2122977741993660867)

외부 에셋 없이 단일 프롬프트로 1,000줄 이상의 블렌더 파이썬 코드를 작성해 구현한 10초 폭풍 밤 등대 씬.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-17#3d-blender-17"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/3d-blender-17.webp" width="560" alt="에셋 없는 블렌더 파이썬 폭풍우 등대 – Claude Opus 5.5"></a>

**프롬프트:**

```text
A lighthouse on a rocky coast in a violent storm at night. 10 seconds. One Python script. No assets." 

They both wrote 1k+ lines of blender code, all from single prompt.

Can you guess which is which?
```

<a id="3d-blender-18"></a>
### 148. Three.js 붉은 돼지 석양 해상 공중전

작성자 [@NFT_Chen](https://x.com/NFT_Chen) · 14초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-18#3d-blender-18)** · [원본 게시물](https://x.com/NFT_Chen/status/2103882415299350878)

한 줄 프롬프트로 보라빛 적란운과 바다 반사, 지브리풍 카메라 무빙을 Three.js로 재현한 14초 공중전 씬.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-18#3d-blender-18"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/3d-blender-18.webp" width="560" alt="Three.js 붉은 돼지 석양 해상 공중전 – Claude Opus 5.5"></a>

**프롬프트:**

```text
「用 web3D 复刻宫崎骏《红猪》日落海面上的经典空战：白绿红涂装战斗机、紫色积云、海面反光、吉卜力运镜，画面写 just breathe.」

建模、配色、云层、尾迹和镜头全部一次对齐，审美直接封神。

#Opus5_5 #宫崎骏 #红猪 #ThreeJS #Web3D #AIGC #vibecoding #审美天花板 #3D #AI #Dario #Anthropic
```

<a id="3d-blender-19"></a>
### 149. 반 고흐 별이 빛나는 밤 고양이 찾기 3D 게임

작성자 [@MandelDuck](https://x.com/MandelDuck) · 34초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-19#3d-blender-19)** · [원본 게시물](https://x.com/MandelDuck/status/2103802923465768972)

단일 프롬프트로 구현한 34초 플레이 영상으로, 반 고흐의 별이 빛나는 밤 마을 속을 걸으며 고양이를 찾는 3D 게임.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-19#3d-blender-19"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/3d-blender-19.webp" width="560" alt="반 고흐 별이 빛나는 밤 고양이 찾기 3D 게임 – Claude Opus 5.5"></a>

**프롬프트:**

```text
can you make a 3d game where you walk around and spot cats inside of a van gogh painting? we can start with stary night and its town
```

<a id="3d-blender-20"></a>
### 150. 거꾸로 매달린 시적 Three.js 스노우글로브

작성자 [@VinceLee766945](https://x.com/VinceLee766945) · 59초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-20#3d-blender-20)** · [원본 게시물](https://x.com/VinceLee766945/status/2126171890343436444)

시적인 내러티브를 유리 안쪽에 쌓이는 눈과 하늘을 가로지르는 강, 거꾸로 선 시계탑의 59초 Three.js 세계로 구현.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-20#3d-blender-20"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/3d-blender-20.webp" width="560" alt="거꾸로 매달린 시적 Three.js 스노우글로브 – Claude Opus 5.5"></a>

**프롬프트:**

```text
The snow never reached the ground.
It settled flake by flake on the inside of the glass.
When it gathered at the crown, the far plain lifted its head.
The river came back from behind the horizon and crossed overhead;
across the world a clock tower hung upside down, its spire aimed at the middle of us.
A sleigh went out by the east gate
and, without turning, came home through the western wood.
Then the cradle rocked again, and the same street only widened.
No one came back from the west.
The road has not changed.
Whether it leads home is written in the snow overhead.
Built with Claude Opus 5.5 + Three.js.
```

<a id="3d-blender-21"></a>
### 151. Three.js 황혼의 복셀 절벽 도시 충칭

작성자 [@0xkkai](https://x.com/0xkkai) · 30초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-21#3d-blender-21)** · [원본 게시물](https://x.com/0xkkai/status/2126074977002651904)

강 위 절벽에 겹겹이 쌓인 충칭을 복셀 3D로 구현해 해 질 녘 창문마다 불빛이 켜지는 30초 Three.js 씬.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-21#3d-blender-21"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/3d-blender-21.webp" width="560" alt="Three.js 황혼의 복셀 절벽 도시 충칭 – Claude Opus 5.5"></a>

**프롬프트:**

```text
chongqing in voxels: a city stacked on a cliff above a river, dusk
```

<a id="3d-blender-22"></a>
### 152. 200KB 달빛 운하 검은 고양이 3D 게임 CatWalk

작성자 [@blitast_studio](https://x.com/blitast_studio) · 36초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-22#3d-blender-22)** · [원본 게시물](https://x.com/blitast_studio/status/2104003920251257328)

이미지·음원 파일 없이 마을과 고양이 애니메이션, 재즈 음악까지 약 200KB 코드로 구현한 36초 원버튼 3D 웹게임.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-22#3d-blender-22"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/3d-blender-22.webp" width="560" alt="200KB 달빛 운하 검은 고양이 3D 게임 CatWalk – Claude Opus 5.5"></a>

**프롬프트:**

```text
A black cat's night stroll along a moonlit canal 🐈‍⬛🌙

CatWalk — a one-button 3D browser game.
Zero image or audio files: the town, the cat's animation and the jazz are all generated in code. The whole game is ~200KB.

Claude Opus 5.5

▶
```

<a id="3d-blender-25"></a>
### 153. 극사실 3D 초현실 루브 골드버그 장치

작성자 [@cosmoscharf](https://x.com/cosmoscharf) · 91초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-25#3d-blender-25)** · [원본 게시물](https://x.com/cosmoscharf/status/2135524166258524402)

상상을 초월할 만큼 과장되고 기발한 포토리얼 3D 연쇄 반응 기계를 구현하도록 이끄는 간결한 프롬프트.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-25#3d-blender-25"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/3d-blender-25.webp" width="560" alt="극사실 3D 초현실 루브 골드버그 장치 – Claude Opus 5.5"></a>

**프롬프트:**

```text
make the most absurd photo realistic animated 3D rube goldberg machine imaginable. make it as insane and over the top as possible
```

<a id="video-editing"></a>
## ✂️ 영상 편집

> Claude를 편집자로 쓰는 사례: 컷 편집, After Effects와 Resolve 조작, 데모 릴 제작. · 14개

<a id="video-editing-01"></a>
### 154. 원본 토킹헤드 영상을 경쾌하게 편집

작성자 [@sab8a](https://x.com/sab8a) · 37초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=video-editing-01#video-editing-01)** · [원본 게시물](https://x.com/sab8a/status/2103144778481475686)

자막, 그래픽, 음악을 요청한 한 줄짜리 편집 브리프입니다.

https://github.com/user-attachments/assets/47a6a27f-677a-4fe6-b4ca-5e3026a69301

**프롬프트:**

```text
Cut a raw talking-head clip into a punchy, fun edit with subtitles, graphics and music
```

<a id="video-editing-02"></a>
### 155. Opus가 After Effects를 조작한 후반 작업

작성자 [@aicreataro](https://x.com/aicreataro) · 32초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=video-editing-02#video-editing-02)** · [원본 게시물](https://x.com/aicreataro/status/2103757144789221819)

댄스 영상의 스켈레톤 데이터로 글자, 빛, 카메라를 움직였습니다.

https://github.com/user-attachments/assets/b73b7c64-9b33-478f-adfc-74c279a7d01e

**만든 방법(작성자가 프롬프트를 공개하지 않음):**

작성자는 노래와 15초 댄스 영상 두 편을 생성한 뒤 Opus 5.5에게 After Effects를 조작하게 했습니다. 프레임별로 댄서의 스켈레톤을 뽑아 글자, 빛, 카메라를 움직였고, 결과는 사람이 이어서 고칠 수 있는 .aep 프로젝트입니다. 바꿔 쓸 시작 문장: "이 영상에서 스켈레톤을 추출해 After Effects에서 가사와 빛을 댄서에게 붙이고 챕터마다 다른 효과를 써 줘."

<a id="video-editing-03"></a>
### 156. 유튜브 영상 한 편을 통째로 편집

작성자 [@NickSpisak_](https://x.com/NickSpisak_) · 539초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=video-editing-03#video-editing-03)** · [원본 게시물](https://x.com/NickSpisak_/status/2103511092043628807)

Claude가 편집자, Resolve는 MCP로 조작, B-roll은 HyperFrames.

https://github.com/user-attachments/assets/05ff9091-c704-4686-a40b-baf8f4c1a09b

**만든 방법(작성자가 프롬프트를 공개하지 않음):**

작성자는 녹화 도구의 원본 클립, MCP로 제어한 DaVinci Resolve, B-roll과 애니메이션용 HyperFrames, 편집자 역할의 Claude Opus 5.5를 조합했습니다. 결과는 9분, 4K 영상이고 프롬프트는 게시물의 영상과 글에 있습니다. 바꿔 쓸 시작 문장: "Resolve에서 이 원본 클립을 9분 영상으로 편집해 줘. 공백은 자르고 B-roll 카드와 자막을 넣어."

<a id="video-editing-04"></a>
### 157. Opus 5.5가 다시 편집한 Grok 댄스 영상

작성자 [@Gorden_Sun](https://x.com/Gorden_Sun) · 15초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=video-editing-04#video-editing-04)** · [원본 게시물](https://x.com/Gorden_Sun/status/2104009748874141941)

생성 원본과 재편집본을 나란히 보여 줍니다.

https://github.com/user-attachments/assets/bea453e6-d1d3-4ddd-98b6-77beee2f5718

**만든 방법(작성자가 프롬프트를 공개하지 않음):**

작성자는 영상 모델이 만든 원본과 Opus 5.5가 다시 편집해 패키징한 버전을 나란히 올리며 편집 앱이 위협받을 수 있다고 적었습니다. 두 영상 모두 약 15초입니다. 바꿔 쓸 시작 문장: "이 클립을 비트에 맞춘 컷, 자막, 타이틀 카드로 다시 편집하고 원래 소리는 그대로 둬 줘."

<a id="video-editing-05"></a>
### 158. Opus가 직접 게임을 하고 하이라이트를 편집

작성자 [@rehan_shei](https://x.com/rehan_shei) · 30초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=video-editing-05#video-editing-05)** · [원본 게시물](https://x.com/rehan_shei/status/2103755997533839416)

Unity 게임, 플레이 영상, 30초 데모 릴을 모델이 모두 처리했습니다.

https://github.com/user-attachments/assets/096b166c-7f68-4f0f-800b-26d2ef99d838

**만든 방법(작성자가 프롬프트를 공개하지 않음):**

작성자는 Unity 명령줄과 Opus 5.5로 게임을 만든 다음, 모델이 여러 캐릭터로 플레이하며 가장 좋은 장면을 이어 붙여 데모 영상을 만들게 했습니다. 게임은 브라우저에서 해 볼 수 있고 영상은 약 30초, 1920x1080입니다. 바꿔 쓸 시작 문장: "캐릭터마다 이 게임을 플레이하고 녹화해, 가장 좋은 장면으로 30초 데모 릴을 편집해 줘."

<a id="video-editing-06"></a>
### 159. 강체 11만 개 WebGPU 물리 솔버 데모 릴

작성자 [@nybobs](https://x.com/nybobs) · 26초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=video-editing-06#video-editing-06)** · [원본 게시물](https://x.com/nybobs/status/2103385835328680050)

솔버도 데모 릴도 모델이 프롬프트 하나로 만들었습니다.

https://github.com/user-attachments/assets/77298e62-d2b7-4ffd-80a3-eda1314366c0

**만든 방법(작성자가 프롬프트를 공개하지 않음):**

작성자는 Opus 5.5로 발표된 물리 솔버를 WebGPU와 Three.js로 구현했고, 모델이 Claude Code에서 프롬프트 하나로 이 26초 데모 릴까지 조립했다고 합니다. 코드는 MIT 라이선스로 공개되어 있습니다. 바꿔 쓸 시작 문장: "이 프로젝트의 25초 데모 릴을 만들어 줘. 카메라 움직임, 타이틀 카드, 자막 포함."

<a id="video-editing-08"></a>
### 160. 구성을 짚어 준 15초 이력서 쇼릴

작성자 [@darel023](https://x.com/darel023) · 15초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=video-editing-08#video-editing-08)** · [원본 게시물](https://x.com/darel023/status/2103424524297420829)

첫 1초 훅, 타이포·도형·카메라·색 전환, 음악 컷 편집과 깔끔한 엔딩 프레임까지 지시했습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=video-editing-08#video-editing-08"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/video-editing-08.webp" width="560" alt="구성을 짚어 준 15초 이력서 쇼릴 – Claude Opus 5.5"></a>

**프롬프트:**

```text
You''re a world-class motion designer, and this is your 15-second résumé reel. Make it dynamic and confident: open with a striking hook in the first second, build through a sequence of distinct techniques (typography, shape play, camera moves, colour shifts), and land on a clean, memorable final frame. Pacing should feel like it''s cut to music. Go crazy.
```

<a id="video-editing-09"></a>
### 161. Open Edit로 공백과 추임새를 털어낸 숏폼 편집

작성자 [@sab8a](https://x.com/sab8a) · 20초 · 1:1 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=video-editing-09#video-editing-09)** · [원본 게시물](https://x.com/sab8a/status/2103591152847118409)

무음 구간과 군말을 덜어내고 레퍼런스 스타일 자막, 그래픽, 음악을 입히도록 지시했습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=video-editing-09#video-editing-09"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/video-editing-09.webp" width="560" alt="Open Edit로 공백과 추임새를 털어낸 숏폼 편집 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Use Open Edit - Can you edit this video into a snappy, fast-paced social media video with silences and filler words removed, and add subtitles to the video in the style of the reference that I've given you. It needs to be a fun edit with subtitles, graphics and music
```

<a id="video-editing-10"></a>
### 162. 코드로 그린 마스코트 콜롬비아 일주 몽타주

작성자 [@alarcon7a](https://x.com/alarcon7a) · 30초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=video-editing-10#video-editing-10)** · [원본 게시물](https://x.com/alarcon7a/status/2103228872577765420)

안데스 커피 산지부터 카르타헤나·보고타·코코라 계곡을 돌며 검색, 번역, 코딩 역량을 30초에 담았습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=video-editing-10#video-editing-10"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/video-editing-10.webp" width="560" alt="코드로 그린 마스코트 콜롬비아 일주 몽타주 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Create a 30-second animation entirely in code featuring a travel and capability montage set in Colombia, with the Claude mascot as the main character. The animation showcases Claude exploring iconic Colombian locations while seamlessly demonstrating its evolution and mastery across its skillset since its initial release: processing search queries and maps while traveling through lush Andean coffee landscapes, translating and analyzing data on vibrant colonial streets in Cartagena, and executing complex reasoning and code visualization overlooking the panoramic skyline of Bogotá from Monserrate. Dynamic camera movements, energetic transitions, warm colorful aesthetics, ending in a confident stance in the Cocora Valley surrounded by giant wax palms.
```

<a id="video-editing-11"></a>
### 163. 추석 숏폼을 편집하는 마스코트 원테이크 영상

작성자 [@Gorden_Sun](https://x.com/Gorden_Sun) · 57초 · 9:16 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=video-editing-11#video-editing-11)** · [원본 게시물](https://x.com/Gorden_Sun/status/2103509008049144287)

자르기·자막·전환 효과 편집 과정과 직접 만든 일렉트로닉 비트 싱크를 세로형 원테이크로 보여 줍니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=video-editing-11#video-editing-11"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/video-editing-11.webp" width="320" alt="추석 숏폼을 편집하는 마스코트 원테이크 영상 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Opus 5.5 是主角。制作一段动画，时长由你发挥。

主题是 CapCut 和短视频剪辑。Opus 5.5 正在一个充满趣味的剪辑工作流中制作一条有趣的社交媒体视频，包括裁剪片段、添加转场、字幕、特效，并让所有内容与音乐节拍同步。主题是中秋团圆。

整体氛围要呈现出活力、可爱、聪明又有魅力的感觉，同时加入几个幽默有趣的剪辑瞬间。整段动画应该采用单个连续镜头的形式，最终会发布到 社交媒体 上。

关于配乐：
你自己创作电子音乐，要完美卡点。
音乐风格需要有趣、现代、抓耳，适合短视频剪辑蒙太奇。不要加入人声。

结尾：
让 Opus 5.5 自豪地展示最终完成的剪辑作品并完整播放，并以 “Gorden Sun” 的作者身份署名结束。
```

<a id="video-editing-12"></a>
### 164. Playwright + FFmpeg 시간 기반 HTML 렌더링 파이프라인

작성자 [@xelandre__](https://x.com/xelandre__) · 30초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=video-editing-12#video-editing-12)** · [원본 게시물](https://x.com/xelandre__/status/2103473030160687413)

모든 프레임을 시간 함수로 계산하고 헤드리스 크롬으로 캡처해 FFmpeg 모션 블러와 코드 사운드를 합쳤습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=video-editing-12#video-editing-12"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/video-editing-12.webp" width="560" alt="Playwright + FFmpeg 시간 기반 HTML 렌더링 파이프라인 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Code-driven animation: an HTML/JS page where every frame is calculated from the time, captured frame by frame with headless Chrome (Playwright), then assembled with ffmpeg into an MP4 with motion blur and code-generated sound.
```

<a id="video-editing-14"></a>
### 165. 코드로 만든 90초 LLM 연구 발전사 몽타주

작성자 [@calebcterry](https://x.com/calebcterry) · 90초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=video-editing-14#video-editing-14)** · [원본 게시물](https://x.com/calebcterry/status/2103149485023023601)

초창기 연구부터 2026년 9월까지의 거대 언어 모델 역사를 부드러운 전환과 음악으로 엮었습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=video-editing-14#video-editing-14"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/video-editing-14.webp" width="560" alt="코드로 만든 90초 LLM 연구 발전사 몽타주 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Create an animation entirely in code featuring a growth montage of the history of LLMs, going back to the beginning of the first LLM research and leading up to the current day as of September 23rd, 2026. Ensure smooth transitions, appropriate emotionally impactful music, and professional quality.
```

<a id="video-editing-15"></a>
### 166. 느린 페이드를 금지한 Playwright + FFmpeg 직행 쇼릴

작성자 [@aichrislee](https://x.com/aichrislee) · 19초 · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=video-editing-15#video-editing-15)** · [원본 게시물](https://x.com/aichrislee/status/2103878567540961335)

매초 움직임과 큰 타이포, 실제 카메라 이동을 단일 HTML로 짠 뒤 질문 없이 바로 MP4까지 뽑아내게 했습니다.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=video-editing-15#video-editing-15"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/video-editing-15.webp" width="560" alt="느린 페이드를 금지한 Playwright + FFmpeg 직행 쇼릴 – Claude Opus 5.5"></a>

**프롬프트:**

```text
Make a dynamic 15-second motion graphics video that shows off everything you can do as a motion designer. Treat it like the showreel for a job you really want. Go all out: something moves every second, big type, bold color, real camera moves, no slow fades.

16:9, 1920x1080, 30 fps. Build it as one HTML file where every frame is a pure function of time, then render every frame with Playwright and stitch them into an MP4 with ffmpeg.

Do not ask me any questions. Just build it and give me the MP4.
```

<a id="video-editing-16"></a>
### 167. 코드로 그리는 올드스쿨 카툰 스토리 엔진

작성자 [@wayofzorro](https://x.com/wayofzorro) · 85초 · 9:16 · **[▶ APIKO에서 실행](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=video-editing-16#video-editing-16)** · [원본 게시물](https://x.com/wayofzorro/status/2126505611126849543)

초당 3.5단어 내레이션 호흡에 맞춰 배경 디테일과 인물 반응까지 코드로 그려내는 85초 세로형 카툰 쇼츠.

<a href="https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=video-editing-16#video-editing-16"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/video-editing-16.webp" width="320" alt="코드로 그리는 올드스쿨 카툰 스토리 엔진 – Claude Opus 5.5"></a>

**프롬프트:**

```text
or just a topic. If I only give you a topic, pitch me five specific story ideas to choose from.
- How long are we going? Default to 60 to 90 seconds, with the option to make a 10-second test scene.
- What are we doing for voice? I can upload a voiceover, record a script you write, or go captions only.
- Am I uploading reference frames or a sound effects pack?

You decide the era, cast, locations and palette based on the story. If I give you references, study them at full size, then zoom in until you can see how the strokes taper, where the shadows break and what happens around the edges of the color.

2. Give me a story people actually want to finish

Open with one short line, in present tense, right in the middle of the worst or strangest thing that happens. Then tell me who this person is, what they wanted, where things went sideways and what the twist changes. Finish with one line that lands.

Keep the sentences short enough to say out loud. Aim for about 3.5 words per second with very little dead air. That gives you roughly 210 words for a minute. For a true story, check every factual claim and flag anything you couldn't confirm.

Give me three title options built around a specific action or outcome. Use formats like
```

<a id="faq"></a>
## ❓ 자주 묻는 질문

<details>
<summary><b>Claude Opus 5.5가 영상을 직접 만들 수 있나요?</b></summary>

HTML 파일, Remotion 프로젝트, Blender 스크립트 같은 코드를 씁니다. 영상은 내 컴퓨터의 브라우저, Remotion, Blender가 렌더링하고 FFmpeg으로 합칩니다.

</details>

<details>
<summary><b>Claude Opus 5.5 영상 프롬프트를 실행하려면 무엇을 설치해야 하나요?</b></summary>

카드마다 다릅니다. HTML 경로는 Node, Playwright, FFmpeg, Remotion과 HyperFrames 카드는 각 프레임워크, Blender 카드는 Blender가 필요합니다. 여러 제작자가 Claude Code에서 Claude Opus 5.5를 실행해 모델이 도구를 직접 설치하게 했습니다.

</details>

<details>
<summary><b>Claude Opus 5.5 프롬프트는 무료로 쓸 수 있나요? 결과물은 누구 것인가요?</b></summary>

프롬프트와 영상은 각 카드에 표시된 제작자의 것이며 모든 카드가 원 게시물로 연결됩니다. 출발점으로 쓰되, 다시 게시하기 전에 제작자의 조건을 확인하세요.

</details>

<details>
<summary><b>Claude Opus 5.5에는 어떤 언어로 프롬프트를 써야 하나요?</b></summary>

여기 프롬프트는 작성자의 원래 언어이고, Claude Opus 5.5는 영어와 중국어를 받습니다. 편한 언어로 요청을 쓰고, 화면에 나올 글자는 영상에 필요한 언어로 적으세요.

</details>

<details>
<summary><b>API로 이 Claude Opus 5.5 프롬프트를 실행하려면요?</b></summary>

프롬프트를 claude-opus-5-5 모델의 Messages 엔드포인트로 보내고 돌아온 코드를 저장하면 됩니다. 엔드포인트와 헤더는 API 문서에 있습니다.

</details>

<details>
<summary><b>내 Claude Opus 5.5 결과가 영상과 다른 이유는요?</b></summary>

모델 출력은 매번 같지 않고, 제작자가 다른 추론 단계, 도구, 음악을 쓰거나 여러 번 수정했을 수 있습니다. 예컨대 Notion 트레일러는 33번 수정했습니다.

</details>

<details>
<summary><b>Claude Opus 5.5는 어떤 추론 단계를 써야 하나요?</b></summary>

단계를 밝힌 제작자는 max, xhigh, 또는 중간에서 높음을 썼습니다. API는 low, medium, high, xhigh, max를 받으며 사고 토큰도 max_tokens에 포함되니 코드를 위한 여유를 두세요.

</details>

<details>
<summary><b>Claude Opus 5.5로 얼마나 긴 영상을 만들 수 있나요?</b></summary>

상한은 명시되지 않았고, 카드에는 약 8초부터 12분이 넘는 것까지 있습니다. 길이를 적지 않은 강의가 7.6분이 되었으니 프롬프트에 길이를 쓰세요.

</details>

<details>
<summary><b>Claude Opus 5.5가 음악과 음성도 만들어 주나요?</b></summary>

코드로 소리를 합성한 카드도 있고, 음성 합성, 음악 생성기, 라이선스 곡을 가져온 카드도 있습니다. 각 카드 설명에 나와 있습니다.

</details>

<details>
<summary><b>이런 작업에는 Claude Opus 5.5와 Opus 5 중 무엇이 좋나요?</b></summary>

여기 예시는 모두 Opus 5.5로 만든 것입니다. 두 모델을 비교하려면 APIKO의 비교 글을 보세요.

</details>


<a id="related"></a>
## 🔗 관련 링크

- [Claude Opus 5.5 영상 프롬프트 · apiko.app](https://apiko.app/ko/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=related&utm_campaign=awesome-claude-opus-5.5-video-prompts)
- [Claude Opus 5.5 모델 페이지](https://apiko.app/ko/models/claude-opus-5-5?utm_source=github&utm_medium=related&utm_campaign=awesome-claude-opus-5.5-video-prompts)
- [Claude API 문서](https://apiko.app/docs/api-manual/text-series/claude?utm_source=github&utm_medium=related&utm_campaign=awesome-claude-opus-5.5-video-prompts)
- [Claude Opus 5.5 vs Opus 5](https://apiko.app/ko/blog/claude-opus-5-5-vs-claude-opus-5?utm_source=github&utm_medium=related&utm_campaign=awesome-claude-opus-5.5-video-prompts)
- [APIKO 채팅](https://apiko.app/ko/chat?utm_source=github&utm_medium=related&utm_campaign=awesome-claude-opus-5.5-video-prompts)
- [Seedance 2.5 프롬프트](https://apiko.app/ko/seedance-2-5-prompts?utm_source=github&utm_medium=related&utm_campaign=awesome-claude-opus-5.5-video-prompts)
- [APIKO API 코드 예시](https://github.com/tong0619453646-dev/apiko-ai-api-examples)

**다른 프롬프트 모음**

- [Awesome Kling 4.5 Prompts](https://github.com/tong0619453646-dev/awesome-kling-4.5-prompts/blob/main/README_ko.md)
- [Awesome HappyWan Prompts](https://github.com/tong0619453646-dev/awesome-happywan-prompts/blob/main/README_ko.md)
- [Awesome Seedance 2.5 Prompts](https://github.com/tong0619453646-dev/awesome-seedance-2.5-prompts/blob/main/README_ko.md)
- [Awesome Seedance 2.0 Prompts](https://github.com/tong0619453646-dev/awesome-seedance-2.0-prompts/blob/main/README_ko.md)
- [Awesome Kling 4.0 Prompts](https://github.com/tong0619453646-dev/awesome-kling-4.0-prompts/blob/main/README_ko.md)
- [Awesome GPT Image 2.6 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2.6-prompts/blob/main/README_ko.md)
- [Awesome Nano Banana 2.1 Prompts](https://github.com/tong0619453646-dev/awesome-nano-banana-2.1-prompts/blob/main/README_ko.md)
- [Awesome GPT Image 2.5 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2.5-prompts/blob/main/README_ko.md)
- [Awesome GPT Image 2 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2-prompts/blob/main/README_ko.md)
- [Awesome Claude Fable 5.2 Video Prompts](https://github.com/tong0619453646-dev/awesome-claude-fable-5.2-video-prompts/blob/main/README_ko.md)
- [Awesome Seedream 5.5 Prompts](https://github.com/tong0619453646-dev/awesome-seedream-5.5-prompts/blob/main/README_ko.md)
- [Awesome Wan 3.0 Prompts](https://github.com/tong0619453646-dev/awesome-wan-3.0-prompts/blob/main/README_ko.md)

<a id="license"></a>
## 📄 라이선스와 출처

프롬프트와 영상은 각 카드에 표시된 제작자의 것이며, 모든 카드는 원 게시물로 연결됩니다. 제목, 설명, 번역, 빌드 스크립트는 [CC BY 4.0](LICENSE)으로 배포합니다.

이 목록이 도움이 됐다면 ⭐ 를 눌러 다른 사람도 찾을 수 있게 해 주세요.

<div align="center">

<img src="assets/hero-banner.png" alt="Claude Viral Cartoon Studio Banner" width="100%" />

# 🎬 Claude Viral Cartoon Studio

### 단 한 줄의 주제로 바이럴 3D 카툰 스토리 영상(1080p Full HD)을 모바일·PC의 Claude AI로 바로 제작하세요!

<p align="center">
  🌐 [🇬🇧 English](README.md) &nbsp;|&nbsp; [🇧🇩 বাংলা](README.bn.md) &nbsp;|&nbsp; [🇮🇳 हिन्दी](README.hi.md) &nbsp;|&nbsp; [🇨🇳 中文](README.zh.md) &nbsp;|&nbsp; **🇰🇷 한국어**
</p>

[![Claude Skills](https://img.shields.io/badge/Claude_Skills-스킬_2종_포함-7C3AED?style=for-the-badge&logo=anthropic&logoColor=white)](skills/)
[![Output](https://img.shields.io/badge/출력_화질-1920x1080_30fps_MP4-0EA5E9?style=for-the-badge)](assets/preview-wide.jpg)
[![3D Engine](https://img.shields.io/badge/3D_엔진-Three.js_3D-10B981?style=for-the-badge&logo=threedotjs&logoColor=white)](#영상-화질-및-기술-사양)
[![Languages](https://img.shields.io/badge/지원_언어-5개국어-F59E0B?style=for-the-badge)](#)
[![License: MIT](https://img.shields.io/badge/라이선스-MIT-EC4899?style=for-the-badge)](LICENSE)

**이 저장소가 도움이 되셨다면 오른쪽 상단의 ⭐ Star를 눌러 응원해 주세요!**

</div>

---

## 🔥 프로젝트 소개

유튜브와 인스타그램에서 **TOI-Histoire** 스타일의 3D 카툰 스토리 영상은 단 7일 만에 **1,500만~3,900만 회 이상의 조회수**를 기록하고 있습니다. 둥근 순백색 얼굴, 반쯤 감긴 개성 있는 눈, 진한 인디고 아웃라인, 화사한 3D 배경, 1.5초 간격의 빠른 컷 편집, 그리고 *"만약 ~한다면?"(What if you...)* 형식의 몰입감 있는 스토리가 핵심입니다.

이 저장소는 **바로 설치 가능한 Claude 스킬 2종**과 **A-to-Z 단계별 튜토리얼**을 제공하여, **스마트폰만으로도** 누구나 다음을 실행할 수 있습니다:
1. **주제 한 줄로 3D 카툰 영상 전체 자동 제작** (10~15분 대본, 감정 태그가 포함된 캐릭터별 보이스 대사, 테스트 렌더 3장, 썸네일 프롬프트, 립싱크 1080p MP4).
2. **원하는 모든 바이럴 유튜브 채널의 스타일을 역설계**하여 나만의 재사용 가능한 Claude 스킬 파일로 제작.

> ⚠️ **오리지널리티 원칙:** 이 스킬은 *비주얼 스타일, 카메라 리듬, 대본 구조*만 학습합니다. 타인의 캐릭터, 스토리, 영상, 음성은 절대 복사하지 마세요.

---

## 🎨 실제 렌더링 결과물 미리보기 (Three.js 기반)

| 주인공 클로즈업 | 2인 대화 장면 | 교실 와이드 샷 |
| :---: | :---: | :---: |
| <img src="assets/preview-closeup.jpg" alt="Close-up Preview" width="100%" /> | <img src="assets/preview-duo.jpg" alt="Duo Preview" width="100%" /> | <img src="assets/preview-wide.jpg" alt="Wide Preview" width="100%" /> |
| 둥근 흰 얼굴, 반쯤 감긴 눈, 진한 인디고 외곽선 | 손동작, 립싱크 애니메이션, 소품 및 깔끔한 구도 | 풀 3D Three.js 배경, 부드러운 조명과 빠른 컷 전환 |

---

## 📦 포함된 Claude 스킬 2종 (`skills/`)

> **중요:** `.zip` 파일의 **압축을 풀지 마세요!** `.zip` 파일 그대로 Claude 채팅창에 업로드하여 계정에 추가하세요.

| 번호 | 스킬 파일 | 스킬 이름 | 주요 기능 | 다운로드 |
| :---: | :--- | :--- | :--- | :---: |
| **1** | `cartoon-story-video-skill.zip` | **`cartoon-story-video`** | **올인원 3D 카툰 영상 생성기.** 주제 1개 입력 → 언어 선택 → 10~15분 대본(`.docx`), 감정 태그 포함 ElevenLabs 캐릭터별 대사 파일, 테스트 이미지 3장, ChatGPT 썸네일 프롬프트, 음성 립싱크 1080p MP4 자동 렌더링! | [⬇️ 스킬 1 다운로드](skills/cartoon-story-video-skill.zip) |
| **2** | `watch-skill.zip` | **`watch`** | **바이럴 채널 스타일 클로너.** 아무 채널의 인기 MP4 영상 5개 + 스크립트 캡처를 업로드하면 샷별 분석표, HEX 색상, 외곽선 두께, 컷 리듬, 대본 공식을 추출해 새 `style-<name>` 스킬로 저장합니다! | [⬇️ 스킬 2 다운로드](skills/watch-skill.zip) |

---

## 🚀 A-to-Z 단계별 튜토리얼 (모바일 & PC)

### 1단계: Claude 필수 설정 켜기 (필수!)
1. **Claude 앱 또는 웹** → **Settings → Capabilities** 이동.
2. ✅ **`Create and edit files`** 켜기 (스킬 실행 및 MP4 생성 필수).
3. ✅ **`Use the internet while making files`** 켜기 (Three.js 등 3D 도구 설치 필수).
4. 반드시 **새 채팅(New Chat)**을 여세요 (기존 채팅에는 적용되지 않습니다).

### 2단계: 두 가지 스킬을 Claude 계정에 설치하기
1. 위 표에서 [`cartoon-story-video-skill.zip`](skills/cartoon-story-video-skill.zip)과 [`watch-skill.zip`](skills/watch-skill.zip)을 다운로드합니다.
2. 새 채팅에서 **`+`**를 눌러 **`cartoon-story-video-skill.zip`**을 압축 해제 없이 업로드합니다.
3. `Add this skill to my account.` (이 스킬을 내 계정에 추가해 줘)라고 전송합니다.
4. 스킬 카드가 나타나면 **Save Skill**을 누릅니다. **`watch-skill.zip`**도 동일하게 추가합니다.

### 3단계: 주제 한 줄로 첫 3D 카툰 영상 만들기
1. 새 채팅 열기 → **`+` → Skills → `cartoon-story-video`** 선택.
2. 원하는 주제를 입력합니다:
   ```text
   Topic: 거짓말을 할 때마다 키가 조금씩 작아진다면?
   ```
3. Claude가 먼저 영상 언어를 묻습니다 (**한국어** 등 원하는 언어 선택).
4. Claude가 자동으로 10~15분 대본(`.docx`), `[excited]`·`[whispers]`·`[laughs]` 감정 태그가 달린 캐릭터별 보이스 파일(`.txt`), 테스트 이미지 3장, ChatGPT 썸네일 프롬프트를 생성합니다.

### 4단계: ElevenLabs로 감정 연기 보이스 생성
1. 각 캐릭터의 `.txt` 대사를 복사해 **ElevenLabs → Text to Speech**에 붙여넣습니다.
2. 모델은 반드시 **Eleven v3 또는 v4**를 선택하세요 (v2는 감정 태그를 지원하지 않습니다).
3. MP3를 다운로드하고 파일 이름을 **캐릭터 이름과 정확히 동일하게** 변경합니다 (예: `Narrator.mp3`, `Luma.mp3`).

### 5단계: 음성 업로드 및 립싱크 1080p MP4 렌더링
1. 모든 캐릭터 `.mp3` 파일을 **같은 Claude 채팅**에 업로드하고 입력합니다:
   ```text
   캐릭터 음성 파일입니다. 이 음성에 맞춰 1분 영상을 렌더링해 주세요.
   ```
   *(음성 없이 제작하려면 `no voice`라고 입력하세요.)*
2. 특정 장면에 오류가 있으면 전체를 다시 만들지 말고 해당 초(예: `0:56`)와 수정 사항만 알려주세요.

### 6단계: ChatGPT로 30초 만에 썸네일 완성
Claude가 제공한 레퍼런스 이미지를 순서대로 **ChatGPT**에 업로드하고 **Thumbnail Prompt 1**을 붙여넣으면 30초 만에 스타일이 일치하는 썸네일이 완성됩니다!

---

## 🔍 보너스: `watch-skill.zip`으로 다른 바이럴 채널 클론하기
공포, 과학 팩트, 애니메이션 등 원하는 채널의 인기 MP4 5개와 스크립트 캡처를 `watch` 스킬과 함께 업로드하고 [`prompts/ALL_PROMPTS.md`](prompts/ALL_PROMPTS.md)의 프롬프트를 사용하세요.

---

## ⚙️ 영상 화질 및 기술 사양

| 항목 | 사양 |
| :--- | :--- |
| **해상도 & 프레임** | `1920 × 1080` (16:9 Full HD), `30 FPS` MP4 |
| **3D 엔진** | **Three.js** (Blender 대비 압도적으로 빠른 렌더링 속도) |
| **애니메이션** | MP3 립싱크, 눈 깜빡임, 손 제스처, 카메라 푸시인, 1.5초 빠른 컷 |
| **지원 언어** | 한국어, English, বাংলা, हिन्दी, 中文 등 모든 언어 |

---

## ⭐ 크레딧
- 워크플로우 영감: **Unseen Tech** (*"How to Clone ANY Viral Video on Mobile"*).

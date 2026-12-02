# Desk Tools

[English](README.md) · 한국어

[![최신 버전](https://img.shields.io/github/v/release/Dalso13/desk-tools?label=release)](https://github.com/Dalso13/desk-tools/releases/latest)
[![다운로드](https://img.shields.io/github/downloads/Dalso13/desk-tools/total)](https://github.com/Dalso13/desk-tools/releases)
![플랫폼](https://img.shields.io/badge/platform-macOS%2014%2B%20%7C%20Windows%2010%2B-lightgrey)

**메뉴 막대에 두고 쓰는 작은 도구 상자.**
화면 캡처, 클립보드 기록, 화면에 붙이는 메모, 매일 여는 작은 변환기들을 가벼운 앱 하나에 모았습니다. 맥과 Windows 에서 똑같이 동작합니다.

![Desk Tools](docs/screenshot.ko.png)

## 목차

- [왜 Desk Tools 인가요](#왜-desk-tools-인가요)
- [주요 기능](#주요-기능)
- [다운로드](#다운로드)
- [자주 묻는 질문](#자주-묻는-질문)
- [라이선스](#라이선스)

## 왜 Desk Tools 인가요

- **앱 다섯 개 대신 하나** — 캡처, 클립보드, 메모, 스포이드, 변환기까지 단축키 하나면 됩니다.
- **쉴 때는 조용히** — 메뉴 막대에서 CPU 를 거의 쓰지 않고 기다립니다. 창은 필요할 때만 열립니다.
- **내 컴퓨터 안에서만** — 계정이 필요 없고, 어디로도 아무것도 보내지 않습니다. 인터넷 없이도 됩니다.
- **맥과 Windows 에서 똑같이** — 같은 도구, 같은 단축키.

## 주요 기능

**캡처**
- **화면 캡처** — 영역 · 창 · 화면 전체를 찍고 바로 그리기
- **화면 녹화** — 동영상 녹화, GIF 로 이어 만들기
- **보드** — 캡처 여러 장을 한 장에 모아 내보내기
- **화면 자** — 화면 위 크기와 간격 재기

**클립보드**
- **클립보드 기록** — 복사한 글 · 색 · 이미지를 모아 두고 단축키로 다시 붙여넣기
- **스니펫** — 자주 쓰는 글을 저장해 두고 어디서든 붙여넣기
- **기호** — 화살표, 문장부호, 수학 기호

**메모**
- **붙이는 메모** — 화면에 붙여 두는 마크다운 메모. `/` 를 치면 제목 · 체크리스트 같은 양식을 바로 넣을 수 있어요. 메모 한 장은 `.md` 파일 하나입니다.

**색 · 이미지 · 영상**
- **스포이드** — 화면에서 색을 집어 여러 표기로 복사
- **이미지 변환** — WebP · AVIF · JPEG · PNG 로 한꺼번에 변환 · 압축 · 리사이즈
- **동영상 → GIF** — 구간 · 크기 · 프레임 수를 골라 GIF 로

**글**
- JSON 정리 · JWT 풀기 · Base64 · 시간 변환 · UUID

안 쓰는 도구는 설정에서 꺼 두세요. 메뉴와 단축키에서도 함께 사라집니다.

## 다운로드

| 운영체제 | 받기 |
|---|---|
| macOS 14 이상 (Apple Silicon) | [**DeskTools_aarch64.dmg**](https://github.com/Dalso13/desk-tools/releases/latest/download/DeskTools_aarch64.dmg) |
| Windows 10 · 11 (64비트) | [**DeskTools_x64-setup.exe**](https://github.com/Dalso13/desk-tools/releases/latest/download/DeskTools_x64-setup.exe) |

위 링크는 늘 최신 버전을 받습니다. 지난 버전과 바뀐 점은 [Releases](https://github.com/Dalso13/desk-tools/releases) 에서 볼 수 있어요.

## 자주 묻는 질문

### 맥에서 화면 기록 · 손쉬운 사용 권한을 물어봐요

화면 기록은 화면 캡처 · 녹화 · 스포이드 · 화면 자가 씁니다. 손쉬운 사용은 클립보드 · 스니펫 · 기호에서 고른 것을 쓰던 앱에 바로 붙여넣을 때 필요합니다.
나중에 시스템 설정 › 개인정보 보호 및 보안에서 바꿀 수 있어요.

### Windows 에서 "Windows의 PC 보호" 창이 떠요

설치 파일에 아직 코드 서명이 없어서 처음 한 번 경고가 뜹니다. **추가 정보 → 실행** 을 누르면 설치됩니다.

### 언어를 바꿀 수 있나요?

시스템 언어를 따라 영어나 한국어로 보입니다. 설정 › 일반 › 언어에서 바꿀 수 있어요.

### 업데이트는 어떻게 하나요?

새 버전이 나오면 창을 열 때 한 번 알려 줍니다. 설정 › 정보 › 버전에서 언제든 직접 확인할 수도 있어요.

### 메모는 어디에 저장되나요?

문서 폴더 안의 `Desk Tools Notes` 폴더에 메모마다 `.md` 파일로 저장됩니다. 폴더는 메모 설정에서 바꿀 수 있어요.

### 버그를 찾았거나 제안이 있어요

[Issues](https://github.com/Dalso13/desk-tools/issues) 에 남겨 주세요. 운영체제와 앱 버전(설정 › 버전)을 같이 적어 주시면 빨리 찾을 수 있습니다.

## 라이선스

Desk Tools 는 무료로 쓸 수 있고, 소스 코드는 공개하지 않습니다. 자세한 조건은 [LICENSE](LICENSE) 를 봐 주세요.

[Tauri](https://tauri.app), [Svelte](https://svelte.dev), [CodeMirror](https://codemirror.net), [FFmpeg](https://ffmpeg.org)(LGPL-2.1) 같은 오픈 소스로 만들었습니다.
전체 목록은 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) 에 있습니다.

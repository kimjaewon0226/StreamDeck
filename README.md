# Tapviro (탭비로)

**Windows용 데스크톱 스트림덱** — 화면 한쪽에 버튼 패널을 띄워 프로그램 실행, 웹사이트, 게임, 매크로, 미디어 제어를 한 번의 클릭으로 실행합니다. Python + PySide6로 만든 가볍고 설정이 자유로운 오픈 프로젝트입니다.

> 이 프로젝트는 Elgato Stream Deck 하드웨어나 Steam의 Steam Deck과 무관한, 개인이 만든 독립 프로그램입니다. (구 이름: MyStreamDeck)

<!-- TODO(공개 전): 스크린샷/GIF 1~2장 추가 -->

## 주요 기능

| 기능 | 설명 |
| --- | --- |
| 버튼 그리드 | 3×2 / 3×3 / 4×2 / 4×3 (6~12버튼) 레이아웃, `+ / -` 버튼으로 즉시 확대·축소 |
| 다중 페이지 | 페이지를 나눠 버튼을 배치하고 `◀ 이전 / 다음 ▶`로 전환, 페이지 제목은 클릭해서 변경 |
| 실행 대상 | 실행 파일·바로가기(.exe/.bat/.cmd/.lnk/.url), 바탕화면 게임 아이콘, 웹사이트 URL, 텍스트 자동 입력 매크로 |
| 키보드 단축키 | 버튼마다 단축키를 녹화해 지정, 버튼 클릭 없이 단축키로 실행 |
| 멀티 액션 | 여러 파일을 골라 두고 0.5초 간격으로 순차 실행 |
| 아이콘 | PNG/JPG/GIF(움직이는 아이콘) 지원, 파일을 버튼 위로 드래그 앤 드롭하면 자동 등록 |
| 편집 모드 | 버튼을 드래그해 위치 교환 후 한 번에 저장 |
| 다중 삭제 | 지울 버튼을 여러 개 선택해 한 번에 삭제 |
| 미디어 제어 | 이전/재생·일시정지/다음 곡, 음소거·볼륨 조절 내장 패널 |
| 디스플레이 | 버튼 패널 옆에 GIF/이미지를 표시하는 디스플레이 영역 |
| 꾸미기 | 컬러 테마 5종, 사용자 배경 이미지, 창 불투명도 조절 |
| 창 관리 | 테두리 없는 창, 드래그로 이동, 📌 고정(항상 위), 트레이 상주 |
| 전역 단축키 | `Ctrl + Shift + Space` 로 창을 숨기거나 다시 표시 |
| 설정 백업 | 모든 설정을 JSON으로 내보내기/불러오기 |

## 요구 사항

- **Windows 10 / 11** (Windows 전용 기능인 레지스트리 자동 시작, `winreg`, `ctypes.windll` 사용)
- **Python 3.10 이상** (소스에서 실행할 때)

## 설치

### 1) 실행 파일로 설치 (권장)

[Releases](../../releases) 에서 최신 실행 파일을 내려받아 원하는 폴더에 두고 실행합니다. 별도 설치 과정은 없습니다. (현재 공개된 v1.0.0 자산은 구 이름 `StreamDeck.exe`이며, 다음 릴리스에서 `Tapviro.exe`로 교체됩니다.)

### 2) 소스에서 실행

```bash
git clone https://github.com/kimjaewon0226/Tapviro.git
cd Tapviro
pip install -r requirements.txt
python main.py
```

## 첫 실행 시 알아둘 점

- 실행하면 같은 폴더에 **`settings.json`이 자동 생성**되어 설정이 저장됩니다. 이 파일을 지우면 초기 상태로 돌아갑니다.
- 앱은 시작할 때 **Windows 시작 프로그램(레지스트리 `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`)에 자신을 등록**합니다. 자동 시작을 끄려면 트레이 아이콘 우클릭 → **완전히 종료**를 누르세요. (종료 시 등록이 해제됩니다.)
- 구 이름 시절에 등록된 자동 시작 항목(`MyCustomStreamDeck`, `MyStreamDeck`)은 실행할 때 자동으로 정리되어, 부팅 시 프로그램이 두 번 실행되지 않습니다.
- 창의 **X를 눌러도 프로그램은 종료되지 않고 트레이로 숨겨집니다.** 완전히 끄려면 트레이 아이콘 우클릭 → **완전히 종료** 또는 패널의 **❌** 버튼을 사용하세요.
- 전역 단축키(`keyboard` 라이브러리)는 백신·보안 설정이나 관리자 권한 환경에 따라 동작이 제한될 수 있습니다.

## 사용법

### 버튼 추가 · 편집 · 삭제

- **➕ 추가** — 현재 페이지에 빈 버튼을 추가합니다. 페이지가 가득 차면 다음 페이지에 만들어집니다.
- **편집** — 편집 모드로 들어가 버튼을 드래그해 위치를 바꾸고, **💾 저장** / **❌ 취소**로 마칩니다.
- **➖ 삭제** — 삭제 모드에서 버튼을 눌러 선택하면 **🗑️ N개 삭제** 버튼이 활성화됩니다. 한 번 더 누르면 선택이 해제됩니다.

### 버튼 우클릭 메뉴

| 메뉴 | 하는 일 |
| --- | --- |
| ✏️ 이름 변경 | 버튼에 표시할 이름 |
| ⌨️ 키보드 단축키 지정 (녹화 방식) | 원하는 키 조합을 누른 뒤 저장 → 그 단축키로 버튼 실행 |
| 🔄 단축키 초기화 | 지정한 단축키 해제 |
| 📂 실행 파일/프로그램 연결 | 파일 선택 대화상자로 실행 대상 지정 |
| 🎮 바탕화면 게임 아이콘으로 연결 | `.url`/`.lnk` 게임 바로가기 연결 |
| 🌐 웹사이트 주소 연결 (URL) | 기본 브라우저로 열 주소 지정 |
| 💬 텍스트 매크로 (자동 타이핑) | 정해 둔 문장을 현재 창에 붙여 넣기 |
| ⚡ 멀티 액션 (순차 실행) 설정 / 취소 | 여러 파일을 순서대로 실행 |
| 🖼️ 아이콘 이미지/GIF 변경 | 버튼 배경 이미지 지정 |

아이콘은 버튼 위로 끌어다 놓거나 메뉴에서 고르면 `icons/` 폴더로, 배경 이미지는 **⚙️ → 창 배경 이미지 설정**에서 고르면 `backgrounds/` 폴더로 복사되어 함께 관리됩니다.

### 화면 구성

- 오른쪽 위 **디스플레이**: GIF/이미지를 끌어다 놓으면 표시됩니다.
- 오른쪽 **🎛️ 미디어 제어**: 이전 곡 / 재생·일시정지 / 다음 곡, 음소거 / 볼륨 -, 볼륨 +
- **✨ 창 불투명도** 슬라이더: 15% ~ 100%
- **⚙️** 메뉴: 설정 백업·복원, UI 컬러 테마 변경, 창 배경 이미지 설정·초기화
- **📌** 버튼: 창을 항상 위에 고정 / 해제
- 창의 빈 부분을 드래그하면 창을 옮길 수 있습니다.

### 테마

다크 네이비(기본) · 시크한 블랙 · 네온 블루 · 에메랄드 그린 · 로열 퍼플

## 설정 파일 (`settings.json`)

```jsonc
{
  "pages_data": [["dyn_...", "dyn_..."]],   // 페이지별 버튼 배치
  "dynamic_buttons": ["dyn_..."],           // 버튼 목록(평탄화)
  "page_titles": { "0": "1페이지" },         // 페이지 제목
  "theme_name": "다크 네이비 (기본)",
  "bg_image": "",
  "display_icon": "",
  "dyn_..._name": "빈 버튼",                 // 버튼별 이름
  "dyn_..._path": "C:\\...\\game.exe",       // 버튼별 실행 대상
  "dyn_..._icon": "icons\\...png",           // 버튼별 아이콘
  "dyn_..._hotkey": "ctrl+shift+m"           // 버튼별 단축키
}
```

## 빌드 (실행 파일 만들기)

```bash
pip install -r requirements.txt pyinstaller
pyinstaller Tapviro.spec
```

결과물은 `dist/Tapviro.exe` 단일 실행 파일로 생성됩니다. (`icon.ico`가 exe 아이콘으로 들어가고, `icon.png`·`icon.ico`는 프로그램이 런타임에 쓰도록 함께 포함됩니다.)

## 로드맵

- [ ] Tapviro 이름으로 실행 파일·설치 파일 배포 (Steam 출시 준비 중)
- [ ] 레이아웃 선택 상태 저장
- [ ] 다국어(영어) 인터페이스
- [ ] 프로필 전환

## 라이선스

<!-- TODO(공개 전): MIT / Apache-2.0 / 사용 안 함 중 선택 후 LICENSE 파일 추가 -->

아직 정해지지 않았습니다. 배포 전에 결정할 예정입니다.

---

## English summary

**Tapviro** is a lightweight desktop stream deck for Windows, written in Python with PySide6. It puts a customizable button panel on your screen so you can launch programs, games and websites, fire off text macros and hotkeys, or control media playback with a single click.

- Grid layouts from 3×2 to 4×3 (6–12 buttons), multiple pages with renameable titles
- Bind a button to a program/shortcut, a URL, a typed text macro, a recorded keyboard shortcut, or a sequential multi-action
- PNG/JPG/GIF icons (drag and drop onto a button), live display area for GIFs
- 5 color themes, custom background image, window opacity, always-on-top pin, tray support
- Global hotkey `Ctrl + Shift + Space` to show or hide the panel
- Import/export all settings as JSON

**Requirements:** Windows 10/11, Python 3.10+ (when running from source). Run `pip install -r requirements.txt` and then `python main.py`.

**Note:** On launch the app registers itself to start with Windows and closing the window minimizes it to the tray — use *Quit* in the tray menu to exit and remove the autostart entry. A `settings.json` file is created next to the program on first run.

**License:** not decided yet (before public release).

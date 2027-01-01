# Claude Usage Tray (비공식)

[English](#english)

Claude 사용량(5시간 세션, 주간 한도)을 윈도우 작업 표시줄과 트레이에 보여주는 작은 앱입니다.
**Anthropic이 만들거나 보증하는 앱이 아닙니다.**

## 설치

[최신 버전 받기](https://github.com/Jinyoung-King/claude-usage-tray/releases/latest)에서 `ClaudeUsageTray-Setup-<버전>.exe`를 받아 실행하세요.

- 64비트 윈도우용이며 Windows 11에서만 시험했습니다. 관리자 권한은 필요 없습니다.
- 로그인하려면 Claude Code가 설치되어 있어야 합니다.
- 코드 서명 인증서가 없어 "Windows의 PC 보호" 경고가 뜰 수 있습니다.
- 제거는 윈도우 **설정 > 앱 > 설치된 앱**에서 합니다.

## 문제가 생기면

오른쪽 클릭 메뉴의 **설정 > 진단 정보 복사**를 누른 뒤 [Issues](https://github.com/Jinyoung-King/claude-usage-tray/issues)에 붙여 넣어 주세요.
버전, 윈도우와 작업 표시줄 정보, 최근 오류만 복사하며 로그인 토큰과 계정 정보는 들어가지 않습니다.

## 앱이 하는 일

- `%USERPROFILE%\.claude\.credentials.json`에 저장된 Claude Code 로그인 토큰을 읽어 `api.anthropic.com`에서 사용량을 조회합니다.
- 토큰이 만료되면 `platform.claude.com`에서 갱신하고 같은 파일에 저장합니다. 토큰은 이 두 곳으로만 보냅니다.
- 최근 7일의 시각과 사용률, 최근 4주의 날짜별 사용량을 `%LOCALAPPDATA%\ClaudeUsageTray`에 저장합니다. 이 PC 밖으로 보내지 않으며 앱을 제거하면 지워집니다.
- 하루에 한 번 이 저장소에서 새 버전을 확인합니다. 제작자의 서명이 맞는 파일만 설치하며, 설치는 직접 눌러야 시작됩니다.

사용량 조회와 토큰 갱신은 Anthropic이 공식 지원하는 방식이 아닙니다. 예고 없이 동작하지 않을 수 있으며,
사용 전에 Anthropic 약관을 직접 확인하세요. 이 앱은 아무런 보증 없이 제공됩니다.

Claude는 Anthropic의 상표입니다.

---

## English

A small Windows app that shows your Claude usage (5-hour session and weekly limits) on the taskbar and in the tray.
**This app is not made or endorsed by Anthropic.**

### Install

Download `ClaudeUsageTray-Setup-<version>.exe` from the [latest release](https://github.com/Jinyoung-King/claude-usage-tray/releases/latest) and run it.

- For 64-bit Windows, tested on Windows 11 only. No administrator rights needed.
- Claude Code must be installed to sign in.
- The app has no code-signing certificate, so Windows may show a "Windows protected your PC" warning.
- The app follows your Windows display language (Korean or English). Change it in **Settings > Language** from the right-click menu.
- To remove it, go to **Settings > Apps > Installed apps** in Windows.

### What it does

- Reads the Claude Code sign-in token in `%USERPROFILE%\.claude\.credentials.json` to check your usage at `api.anthropic.com`.
- Refreshes an expired token at `platform.claude.com` and saves it to the same file. The token is sent only to these two places.
- Keeps times and usage for the last 7 days and daily usage for the last 4 weeks in `%LOCALAPPDATA%\ClaudeUsageTray`. This never leaves your PC and is deleted when you remove the app.
- Checks this repository for a new version once a day. Only files signed by the developer are installed, and only when you click to install.

Checking usage and refreshing tokens this way is not officially supported by Anthropic. It may stop working without notice,
so please check Anthropic's terms before using it. The app comes with no warranty.

### Problems

Choose **Settings > Copy diagnostics** from the right-click menu and paste the result into an [issue](https://github.com/Jinyoung-King/claude-usage-tray/issues).
It contains version details, Windows and taskbar information and recent errors, but no sign-in tokens or account details.

Claude is a trademark of Anthropic.

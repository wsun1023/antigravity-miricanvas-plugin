# MiriCanvas Plugin for Antigravity

미리캔버스(MiriCanvas)의 공식 Streamable HTTP MCP 서버(`https://mcp.miricanvas.com/mcp`)와 전용 스킬을 묶은 Antigravity 플러그인입니다.

## 포함된 구성요소

- **`plugin.json`** — 플러그인 매니페스트, 로고, 추천 프롬프트
- **`mcp_config.json`** — 공식 Streamable HTTP MCP 서버(`miricanvas_mcp` → `https://mcp.miricanvas.com/mcp`) 연결 설정
- **`skills/miricanvas/SKILL.md`** — 프레젠테이션, 카드뉴스, 포스터, 썸네일 등 디자인 초안 기획·생성 워크플로우 및 인증/브라우저 폴백 안내
- **`assets/logo.png`** — 플러그인 아이콘 (512×512 투명 배경 PNG)

## 설치 방법

### 1. 플러그인 디렉터리로 클론

**Windows (PowerShell):**
```powershell
git clone https://github.com/wsun1023/antigravity-miricanvas-plugin.git "$env:USERPROFILE\.gemini\config\plugins\miricanvas"
```

**macOS / Linux:**
```bash
git clone https://github.com/wsun1023/antigravity-miricanvas-plugin.git ~/.gemini/config/plugins/miricanvas
```

### 2. OAuth 로그인 및 워크스페이스 연결

미리캔버스 MCP 서버는 OAuth 2.0 인증을 사용합니다.

1. Antigravity에서 **Plugins** 페이지(또는 **추가 옵션(...) > MCP Servers**)로 이동합니다.
2. `MiriCanvas` 플러그인 / `miricanvas_mcp` 서버의 로그인(인증)을 진행하고, 디자인을 저장할 미리캔버스 워크스페이스를 선택해 권한을 허용합니다.
3. 인증이 완료되면 대화창에서 바로 미리캔버스 디자인 생성·편집을 요청할 수 있습니다.

## 사용 예시

- `"미리캔버스에서 신제품 출시 홍보 카드뉴스 5장 초안 만들어줘"`
- `"미리캔버스 프레젠테이션으로 분기 실적 보고서 슬라이드 구성해줘"`
- `"예쁜 전시회 포스터 1장 만들어줘"`

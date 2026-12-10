# 멀티 AI 협업 자료실 목차 — 10편을 어떤 순서로 읽을까요 (2026-12-11 최신판)

Claude·GPT 같은 여러 AI를 **헤르메스(Hermes Agent)** 라는 프로그램 위에서 함께 일하게 만들고, 운영하고, 백업한 기록 10편의 안내판입니다. 모두 2026년 10~11월 개인이 실제로 운영한 기록을 바탕으로, 비전문가가 따라 할 수 있게 썼습니다.

> 번호나 제목을 누르면 그 글로 갑니다.

## 하고 싶은 일로 고르기

- **집 PC에서 처음 해 보고 싶다** → [① WSL에서 Hermes Agent 시작하기](/board/multi-ai/2026-11-16-wsl-getting-started.html)
- **서버 한 대에 AI 팀을 만들고 지키고 싶다** → [② 일반협업팀 구축·운영·백업 매뉴얼](/board/multi-ai/2026-11-16-general-team-setup.html)
- **안 쓰는 안드로이드 폰을 AI 서버로 쓰고 싶다** → [③ 갤럭시 노트9 독립 서버](/board/multi-ai/2026-11-16-note9-hermes-manual.html) → [④ 매뉴얼 A](/board/multi-ai/2026-12-11-note9-hermes-3team-a-proot.html) → [⑤ 매뉴얼 B](/board/multi-ai/2026-12-11-note9-hermes-3team-b-termux.html)
- **두 AI가 서로 검사하게 하는 규칙이 궁금하다** → [⑥ AI 협업 운영 매뉴얼](/board/multi-ai/2026-11-16-ai-collaboration.html)
- **AI 성격·규칙 파일(SOUL·스킬)을 다루고 싶다** → [⑦ SOUL·스킬·지침 관리법](/board/multi-ai/2026-11-25-agent-soul-skills-rules.html)
- **여러 AI에게 일을 나눠 주는 방식을 고르고 싶다** → [⑧ 칸반 보드 협업 9가지](/board/multi-ai/2026-11-25-kanban-collaboration-patterns.html)
- **Discord에 AI 연구 방을 만들고 싶다** → [⑨ Discord 연구 협업 방](/board/multi-ai/2026-11-25-discord-research-room.html)
- **백업을 만들고 제대로 됐는지 확인하고 싶다** → [⑩ 백업·복원 매뉴얼](/board/multi-ai/2026-11-16-backup-restore.html) (어느 환경이든 공통)

처음이라면 **[①](/board/multi-ai/2026-11-16-wsl-getting-started.html) → [②](/board/multi-ai/2026-11-16-general-team-setup.html) → [⑥](/board/multi-ai/2026-11-16-ai-collaboration.html) → [⑩](/board/multi-ai/2026-11-16-backup-restore.html)** 순서를 권합니다. 폰을 쓰려면 ② 대신 **③ → ⑤** 를 읽으세요.

## 1부. 시작하고 만들기

### ① WSL에서 Hermes Agent 시작하기 — Docker 격리, Claude·GPT 연결, 첫 협업 시험

→ [글 열기](/board/multi-ai/2026-11-16-wsl-getting-started.html)

Windows PC 안의 리눅스(WSL)에 헤르메스를 Docker 상자 안에 설치하고, Claude와 GPT를 연결해 첫 협업까지 해 봅니다. 처음이면 2~3시간.

- 알아 둘 한계: 재부팅 뒤 Docker 자동 시작은 확인하지 못했습니다.

### ② 일반협업팀 구축·운영·백업 매뉴얼 — 기존 Hermes를 건드리지 않고 새 협업 환경 만들기

→ [글 열기](/board/multi-ai/2026-11-16-general-team-setup.html)

리눅스 서버 한 대에서 이미 돌던 환경은 그대로 두고, 새 AI 팀(Claude 팀장 + GPT 검증)을 따로 만든 방법입니다.

- 알아 둘 한계: 장애 자동 복구와 백업으로 실제 복원은 시험하지 않았습니다.

## 2부. 낡은 폰을 AI 서버로 (갤럭시 노트9)

### ③ 갤럭시 노트9로 만드는 독립 Hermes Agent 서버 — 초보자용 설치·운영·복구 매뉴얼

→ [글 열기](/board/multi-ai/2026-11-16-note9-hermes-manual.html)

안드로이드 폰(Termux + PRoot Ubuntu)에 헤르메스를 두고, PC에서 USB·역방향 통로로 접속해 점검·복구하는 방법입니다. ④·⑤의 앞 이야기입니다.

### ④ 노트9 헤르메스 3인 구성 (매뉴얼 A) — 번역기(PRoot Ubuntu) 방식으로 원본과 독립된 새 공간에 만들기

→ [글 열기](/board/multi-ai/2026-12-11-note9-hermes-3team-a-proot.html)

③의 환경을 건드리지 않고 복사본을 만들어 AI 3인 구성(지휘 1 + 일꾼 2)을 세운 기록입니다(11-21~22).

### ⑤ 노트9 헤르메스 3인 구성 (매뉴얼 B) — 번역기 없이 Termux에 직접 설치하기

→ [글 열기](/board/multi-ai/2026-12-11-note9-hermes-3team-b-termux.html)

④와 같은 구성을 번역기 층 없이 더 가볍게 만든 방법입니다. 실제 운영은 이 방식으로 옮겼습니다.

- 이후 이 폰은 안드로이드를 지우고 리눅스만 올리는 방식으로 바뀌었습니다. 그 이야기는 **지식창고** 자료실의 노트9 글들에 있습니다.

## 3부. 여러 AI를 함께 일하게 하기

### ⑥ AI 협업 운영 매뉴얼 — 바코·지코 독립 분석과 교차 검증

→ [글 열기](/board/multi-ai/2026-11-16-ai-collaboration.html)

두 AI(바코=Claude, 지코=GPT)가 따로 분석하고 서로 검사하게 운영한 규칙입니다. 환경과 상관없이 읽을 수 있습니다.

### ⑦ AI 에이전트의 성격·규칙(SOUL)·스킬·지침을 정하고 관리하는 법

→ [글 열기](/board/multi-ai/2026-11-25-agent-soul-skills-rules.html)

AI마다 주는 지침 파일의 구조, 길이, 바꾸기 전후 기록 남기는 법을 정리했습니다.

### ⑧ 여러 AI가 칸반 보드로 협업하는 9가지 방법과, 두 AI 토론 시스템 설계

→ [글 열기](/board/multi-ai/2026-11-25-kanban-collaboration-patterns.html)

일을 카드로 나눠 여러 AI에게 맡기는 방식 9가지와, 두 AI가 토론하게 하는 설계안입니다. 9가지는 설명서를 읽고 정리한 것이고, 토론 시스템은 설계 단계입니다.

### ⑨ 서버에 AI 연구 협업 방을 Discord로 만들고 운영한 방법 (비전문가용)

→ [글 열기](/board/multi-ai/2026-11-25-discord-research-room.html)

Discord 방 하나에 여러 AI 봇을 두고 연구를 나눠 맡긴 운영 방법입니다(투자 조언 아님).

## 4부. 지키기

### ⑩ Hermes 백업·복원 매뉴얼 — 만들고, 검증하고, 안전하게 되돌리는 법

→ [글 열기](/board/multi-ai/2026-11-16-backup-restore.html)

서버와 폰의 헤르메스 환경을 백업하고, 압축·목록·지문(해시)으로 확인하고, PC에 이중 보관하는 방법입니다.

- 알아 둘 한계: 백업 검증까지 했고, 실제 복원은 계획 단계입니다.

## 함께 보면 좋은 다른 자료실 글

- [AI 협업팀 매일 점검 매뉴얼](/board/multi-ai/2026-11-25-daily-check-checklist.html)
- [AI 에이전트(Hermes Agent) 설치 후 보안 점검·설정 매뉴얼](/board/multi-ai/2026-11-25-ai-agent-security-check.html)
- [서버의 AI 에이전트를 구글 캘린더·구글 도구·텔레그램과 연결하기](/board/multi-ai/2026-11-25-google-telegram-connection.html)
- 인터넷 없이 폰·서버에서 돌리는 작은 AI 글들: [로컬 경량 AI 자료실](/board/ai/)
- 낡은 폰에 리눅스를 올려 서버로 쓰는 글들: [지식창고 자료실](/board/kb/)

## 모든 글에 공통인 약속

- 확인한 것과 확인하지 못한 것을 나눠 적었습니다.
- 비밀번호·API 키·봇 토큰·서버 주소는 싣지 않았습니다. 여러분도 채팅·캡처·공개 저장소에 올리지 마세요.
- 명령은 한 번에 하나씩, 어느 장비(PC / 서버 / 폰)에서 치는지 확인하고 결과를 본 뒤 다음으로 넘어갑니다.
- 프로그램 버전·화면 문구는 기록 당시 기준입니다. 화면이 다르면 다음 단계로 가지 말고 각 글의 오류 대응 부분을 먼저 보세요.

> 이 목차는 2026-11-18에 만든 5편짜리 목차를 10편으로 늘려 다시 쓴 것입니다.

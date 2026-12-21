# 홍직구AI 삼총사 — AI 팀 규칙

## 팀 구성

| 역할 | AI | CLI 명령어 | 담당 업무 |
|------|-----|-----------|----------|
| **팀장** | Claude (Anthropic) | `claude` | 일을 나누고 결과물을 검사 |
| **팀원** | 코덱스 / Codex (OpenAI ChatGPT) | `codex` | 이미지 생성·편집 담당 |
| **팀원** | 안티그래비티 / Antigravity (Google Gemini) | `agy` | 자료 조사 담당 |

## CLI 호출 방법

### Claude (팀장)
이 세션에서 직접 대화하면 됩니다.

### 코덱스 (이미지 담당)
```powershell
codex "프롬프트 내용"
```

### 안티그래비티 (자료 조사 담당)
```powershell
agy "프롬프트 내용"
```

## 작업 흐름
1. Claude(팀장)가 작업을 분석하고 각 팀원에게 할당
2. 코덱스 → 이미지 관련 작업 수행
3. 안티그래비티 → 자료 조사 수행
4. Claude(팀장)가 결과물을 취합·검토

## 터미널 PATH 설정 (새 터미널 열 때마다 필요할 수 있음)
```powershell
$env:Path = $env:Path + ";C:\Users\홍금표\AppData\Local\agy\bin"
```

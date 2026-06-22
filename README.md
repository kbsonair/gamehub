# Game Hub

오프라인 멀티플레이어 게임 허브 — 같은 기기에서 여러 사람이 즐길 수 있는 정적 HTML 게임 모음입니다.

## 게임 목록

| 게임 | 폴더 | 설명 |
|------|------|------|
| 틱텍토 | `/ttt` | 3×3 격자, 먼저 3줄 완성하면 승리 |
| 오목 | `/5m` | 15×15 바둑판, 먼저 5개 연속하면 승리 |
| 체스 | `/ch` | 국제 체스, 체크메이트/스테일메이트 판정 |
| 장기 | `/jg` | 한국 전통 장기, 궁을 잡으면 승리 |
| 임포스터 | `/imp` | 비밀 역할 배분, 단어 카테고리 선택 가능 |
| 마피아 | `/mpa` | 마피아/경찰/의사/시민 역할 배분 |

## 기술 스택

- 순수 HTML + CSS + Vanilla JS
- 외부 의존성 없음 (Google Fonts CDN만 사용)
- 완전 오프라인 작동 (폰트 제외)

## GitHub Pages 배포

```bash
git init
git add .
git commit -m "init"
git remote add origin https://github.com/<user>/<repo>.git
git push -u origin main
```

Settings → Pages → Source: `main` branch, root(`/`) 선택 후 Save.

## 로컬 실행

```bash
# Python 3
python3 -m http.server 8000
# 또는 Node.js
npx serve .
```

`http://localhost:8000` 접속

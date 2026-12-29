# 야부엉 등불탑 — LANTERN TOWER

**한 번의 탭. 겹친 만큼만 남는다.** 좌우로 흔들리는 등불을 탭해서 떨어뜨리고, 겹친 폭만 남겨 40층 밤하늘 탑을 쌓는 무료 브라우저 게임. (스튜디오 림 · Studio Lim)

- 라이브: https://ystg22-max.github.io/lantern-tower/
- 조작: 화면 탭 / 클릭 / Space(Enter)
- 외부 라이브러리·폰트·CDN 0 — 단일 `index.html` (약 56KB)

## 규칙

| 판정 | 조건 | 점수 배수 |
|---|---|---|
| PERFECT | 블록 중심이 아래 블록 중심과 `0.028 × 화면폭` 이내 | ×3 |
| GOOD | 남은 폭 ≥ 이전 폭의 75% | ×1.5 |
| OK | 남은 폭 ≥ 이전 폭의 40% | ×1 |
| DANGER | 남은 폭 < 이전 폭의 40% | ×0.5 |
| 붕괴 | 남은 폭 < 기준 폭의 11% | 게임 종료 |

- **완벽 5연속 → 등불 회복 +7%** (기준 폭까지)
- **40층 완성 = 승천** (+1,000점)
- 층 속도: `(0.33 + 0.030 × (층−1)) × 화면폭 / 초` (상한 2.2)
- 연속 완벽 스트릭 보너스: `×(1 + 0.1 × min(streak, 15))`
- 등급 컷: **S 40,000 · A 17,000 · B 10,000 · C 7,000 · D** 미만

> 위 상수는 `sim/balance_sim.py`(4계층 × 400판 = 1,600판) 밸런스 시뮬레이션과 동일합니다.

## 바이럴 · 리텐션

- 🎲 **오늘의 도전**: `?daily=2026-12-30` — 모두 같은 시드
- 🎯 **도전장**: `?seed=CODE` — 같은 판으로 겨루기 (결과 화면에서 링크 복사 · 공유)
- 🖼️ **성적표 카드**: 1080×1080 PNG 저장
- 🔥 연속 출석 스트릭 · 개인 최고 기록 (localStorage)

## 스튜디오 림 둘러보기

- 🎬 쇼릴 https://ystg22-max.github.io/showreel.html
- 🧲 무료 ROI 진단 https://ystg22-max.github.io/roi.html
- 🔮 2027 무료 사주 https://ystg22-max.github.io/saju/ko/
- 🎮 회귀 2000 https://ystg22-max.github.io/hoegwi2000/
- 🏪 쌀먹 타이쿤 https://ystg22-max.github.io/ssalmeok-tycoon/

# 철학의 별 — 「방어기제에 관하여」 (2026.12.27)

빌드 없는 정적 웹 발제문. `on-love/`(사랑의 이중성)를 복사해 만들었다.

- 내용: `round.json` (표지 · 여는 말 · 6문항 · 방어기제 유형 · 오브젝트 획 · 인증샷 문구), 문항 뒤 자료는 `materials/q1~q6.txt` + 같은 이름의 그림
- 참고 책: 조지프 버고 『마음의 문을 닫고 숨어버린 나에게』. 여섯 질문과 유형 열 가지는 책의 차례를 따랐다(1부 → 질문 1·2, 2부 → 유형 고르기와 질문 3, 3부 → 질문 4·5·6)
- 참고 페이지 「저자의 생각」: 저자 사이트에 공개된 [서문과 1장](https://www.afterpsychotherapy.com/wp-content/uploads/Why-Do-I-Do-That-Intro-and-Chapter-One.pdf), [장별 소개](https://www.afterpsychotherapy.com/wp-content/uploads/Why-Do-I-Do-That-synopsis.pdf)(영문)를 우리말로 요약한 글이다. 한국어판 문장을 옮긴 것이 아니다
- 유형 설명 · 모습 · 다루는 법: `round.json`의 `typeSources`에 적은 자료를 직접 읽고 우리말로 풀어 쓴 글. 문장 끝 `{키}`가 출처이고 화면 맨 아래에 번호와 목록으로 나온다. 문장을 고치면 출처와 맞는지도 다시 본다
- 흐름: 표지 → 목차 → 질문 1 → 저자의 생각 → 질문 2 → 저자의 생각 → **유형 고르기 → 내 유형의 모습** → 질문 3 → … → 질문 5 → **다루는 법** → 저자의 생각 → 질문 6 → 저자의 생각 → 인증샷 → 이름 → 봉인 → 카드 덱
- 유형 화면은 이 회차에만 있다: `app.js`의 `renderTypes` · `renderTraits` · `renderWays`, `round.json`의 `types`. 유형은 여러 개 고를 수 있고, 모습 · 다루는 법 화면 맨 위의 이름을 누르면 어떤 유형이든 볼 수 있다(`typeBrowser`). 카드 덱에는 고른 유형마다 카드가 한 장씩 더 들어간다
- 오브젝트: 바다소라 껍데기에서 눈을 내민 소라게 — 여섯 획(뾰족한 껍데기 · 나선 · 입구 · 다리 · 집게발 · 눈). 마지막 획만 주황
- 색: 모든 화면이 위 하늘 `#9ed9ec` → 크림 `#fbe6d2` → 아래 주황 `#f7a877` 그라데이션 하나 (`style.css`의 `--shore`, 카드는 `round.json` `colors.sky`). 질문을 넘길수록 주황이 차오른다. 바탕이 늘 밝아 글자색은 짙은 잉크 한 벌
- 참고 그림: 여섯 장 모두 바다 그림으로 통일, 메트로폴리탄 미술관 CC0 (`materials/CREDITS.md`)
- 답 · 고른 유형 · 필체 측정값은 이 기기의 localStorage에만 남는다 (`planet-of-philosophy-on-defense-3`)
- 운영자 화면: 주소 끝에 `?admin=1`, 답 없이 둘러보기: `?view=1`
- OG: `og.png` 1200×630, 같은 그라데이션 + 소라게

## 로컬에서 보기

```
python -m http.server 5178
```

→ http://localhost:5178/on-defense/

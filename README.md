# feecostudio-code.github.io

feeco.studio 게임이 읽는 작은 설정 파일 (GitHub Pages).

| 파일 | 주소 | 무엇 |
|---|---|---|
| `bb/update.json` | https://feecostudio-code.github.io/bb/update.json | 봉봉물산 권장 · 강제 업데이트 값 (앱 `Classes/app/UpdateCheck`) |

- 값 뜻 · 언제 올리는지는 BBCompany 저장소 `HANDOFF.md` '업데이트 확인 값'.
- 고친 뒤 `python3 -m json.tool bb/update.json` 으로 확인하고 푸시. 깨진 JSON 이면 아무에게도 창이 안 뜬다.
- 반영까지 GitHub 캐시 10분 + 앱이 받아 둔 값 최대 6시간.
- 법적 고지(개인정보 처리방침 · app-ads.txt)는 여기 두지 않는다 - Firebase Hosting `feeco-legal`.

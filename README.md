# feecostudio-code.github.io

feeco.studio 게임이 읽는 작은 설정 파일과 스토어 링크 (GitHub Pages).

| 파일 | 주소 | 무엇 |
|---|---|---|
| `bb/index.html` | https://feecostudio-code.github.io/bb/ | 봉봉물산 스마트 링크 - 기기에 맞는 스토어로 바로 보냄 (아래) |
| `bb/update.json` | https://feecostudio-code.github.io/bb/update.json | 봉봉물산 권장 · 강제 업데이트 값 (앱 `Classes/app/UpdateCheck`) |

- 값 뜻 · 언제 올리는지는 BBCompany 저장소 `HANDOFF.md` '업데이트 확인 값'.
- 고친 뒤 `python3 -m json.tool bb/update.json` 으로 확인하고 푸시. 깨진 JSON 이면 아무에게도 창이 안 뜬다.
- 반영까지 GitHub 캐시 10분 + 앱이 받아 둔 값 최대 6시간.
- 법적 고지(개인정보 처리방침 · app-ads.txt)는 여기 두지 않는다 - Firebase Hosting `feeco-legal`.

## 스마트 링크 `/bb/`

광고 · 커뮤니티 글에 거는 링크 하나. 열면 기기에 맞는 스토어로 바로 간다.
energypotion-site 의 `/cc/` · `/pd/` 와 같은 페이지다 - 고칠 일이 생기면 그쪽과 함께 고친다.

- **Android**: Play 스토어 앱을 연다(`intent://`). X · 인스타그램 같은 앱 안 브라우저는 `market://`.
  웹 Play 페이지로 보내면 구글 로그인을 먼저 요구해서 설치가 끊긴다.
- **iPhone · iPad**: `apps.apple.com/app/id6840604378` - 보는 사람 나라의 App Store 로 넘어간다.
  **한국 · 일본에만 올라가 있어서** 다른 나라 iPhone 에서는 '이 지역에서 사용할 수 없음' 이 뜬다.
- **데스크톱**: 두 버튼을 다 보여 준다.
- 문구는 기기 언어(한 · 일, 그 밖은 영어). 이름은 일본어면 上々物産, 그 밖은 봉봉물산.
- **어디서 온 클릭인지**: 링크 끝에 `?c=<채널>` (`/bb/?c=youtube_shorts`). Play 쪽은
  install referrer 로 넘어가 Play Console › 획득 보고서에 보인다. 채널 이름은 `CHANNELS` 표.
  페이지에는 추적기가 없다.

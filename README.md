# feecostudio-code.github.io

feeco.studio 게임이 읽는 작은 설정 파일과 스토어 링크 (GitHub Pages).

| 파일 | 주소 | 무엇 |
|---|---|---|
| `bb/index.html` | https://feecostudio-code.github.io/bb/ | 봉봉물산 스마트 링크 - 기기에 맞는 스토어로 바로 보냄 (아래) |
| `bb/update.json` | https://feecostudio-code.github.io/bb/update.json | 봉봉물산 권장 · 강제 업데이트 값 (앱 `Classes/app/UpdateCheck`) |
| `bb/notice.json` · `bb/notice/*.png` | https://feecostudio-code.github.io/bb/notice.json | 봉봉물산 공지창 (앱 `Classes/app/Notice`, 1.3.1 부터). 원본은 BBCompany `store/notice/bb/` - 거기서 고쳐 복사. 그림 이름을 바꾸면 새로 받는다 |
| `index.html` | https://feecostudio-code.github.io/ | 첫 화면 - 스토어 등록의 '웹사이트' |
| `privacy.html` · `ja/privacy.html` | /privacy · /ja/privacy | 개인정보처리방침 한 · 일 (같은 내용, 한쪽을 고치면 같은 날 다른 쪽도) |
| `support.html` | /support | 고객 지원 (한 · 일 한 페이지) - App Store 지원 URL |
| `zh-tw/support.html` | /zh-tw/support | 고객 지원 대만 (App Store 번체 지원 URL) |
| `gacha.html` · `ja/gacha.html` · `zh-tw/gacha.html` | /gacha · /ja/gacha · /zh-tw/gacha | 봉봉물산 꾸미기 뽑기 확률 (한 · 일 · 대만) - BBCompany `tools/odds_page/make_odds_page.py` 로 만든다. 손으로 고치지 않는다 |
| `app-ads.txt` | /app-ads.txt | **지우지 않는다.** AdMob 이 스토어 등록 웹사이트의 루트에서 읽는다 |

- 값 뜻 · 언제 올리는지는 BBCompany 저장소 `HANDOFF.md` '업데이트 확인 값'.
- 고친 뒤 `python3 -m json.tool bb/update.json` 으로 확인하고 푸시. 깨진 JSON 이면 아무에게도 창이 안 뜬다.
- 반영까지 GitHub 캐시 10분 + 앱이 받아 둔 값 최대 6시간.
- 법적 고지 · 뽑기 확률도 여기 둔다 (2026-12-19 사용자: Firebase 무료 전송량이 넘으면 사이트가 꺼지므로 GitHub 로).
  예전 주소 feeco-legal.web.app (Firebase, `../feeco-legal`) 은 1.2.x 앱 · 스토어가 가리키므로 그대로 둔다. 두 곳 글은 같게 고친다.
- 주소에 `.html` 을 붙이지 않아도 열린다. 끝에 `/` 를 붙이면 404 - 스토어에는 끝 슬래시 없이 적는다.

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

# MOTTA FM27 훈련 기초 자동화

![훈련 기초 자동화 창과 스카우트 추천 자동 폐기 설정 화면](docs/preview.png)

Football Manager 27 BepInEx 모드. 매번 손으로 눌러야 하는 **반복 작업 세 가지**를 대신 해 줍니다.

- **개인 훈련** — 주 훈련 전술의 그 선수 자리에 맞춰 역할 훈련(공 소유 · 미소유)을 정해 두고, 20세 이하 선수는 추가 집중 '신속함'을 골라 둡니다.
- **멘토링** — 같은 포지션 줄끼리 21세 이하 2명 + 27세 이상 멘토 1명으로 그룹을 만듭니다.
- **스카우트 추천 자동 폐기** — 고른 등급보다 낮은 추천을 **날마다, 스카우트 센터를 열지 않아도** 알아서 폐기합니다.

> **베타 버전**입니다. 문제가 생기면 [버그 제보](https://github.com/wakoop/fm27-chore-butler-kr/issues/new/choose)에 진단 ZIP과 함께 알려 주세요.

## 다운로드

[Releases](https://github.com/wakoop/fm27-chore-butler-kr/releases/latest)에서 `MOTTA-FM27-ChoreButler-v….zip`을 받으세요. GitHub가 자동으로 붙이는 *Source code* 파일은 설치 파일이 아닙니다.

## 필요한 것

- Windows, Football Manager 27 — **Steam판**(27.1.1에서 확인) 또는 **PC 게임패스(Xbox 앱)판**, **게임 언어 한국어**
  - 게임패스판: 설치 스크립트가 `XboxGames\Football Manager 27\Content`를 찾아 설치합니다. 모드에는 Steam 전용 부분이 없고 게임 명령도 실행 중에 이름으로 찾지만, 아직 게임패스판에서 직접 확인하지는 못했습니다. 문제가 있으면 알려 주세요.
  - 게임패스판에서 BepInEx를 넣은 뒤 *Sorry, something went wrong* 창이 뜨면: `winhttp.dll`·`doorstop_config.ini`·`.doorstop_version`·`BepInEx` 폴더를 지우고 Xbox 앱 → 관리 → 파일 → 확인 및 복구 → 다시 설치(다른 FM27 모드 사용자들이 알려 준 방법).
- BepInEx 6 IL2CPP (**be.791 이상**). 설치한 뒤 게임을 한 번 켰다 꺼야 준비됩니다. 더 오래된 BepInEx(예: be.755)에서는 게임 값을 읽지 못해 창이 '읽는 중'에서 멈춥니다 — 창과 설치 스크립트가 알려 줍니다.

## 설치

1. ZIP을 **모두 압축 풀기** 합니다.
2. FM27을 끄고 `Install_FM27.cmd`를 실행합니다. Steam·게임패스 게임 폴더를 스스로 찾고(둘 다 있으면 번호로 고름), 이전 버전은 백업한 뒤 바꿉니다.

직접 설치하려면 ZIP의 `files\BepInEx` 폴더를 게임 폴더(`fm.exe`가 있는 곳)에 덮어 넣으면 됩니다.

### 맥 (시험 지원)

v0.6.4부터 맥에서도 돌아가도록 고쳤지만, 제작자가 맥에서 직접 확인하지는 못했습니다. 되는 것·안 되는 것을 알려 주시면 고치겠습니다.

- 필요한 것: **애플 실리콘 맥(M1 이상) + Steam판**, 그리고 커뮤니티의 [FM27용 맥 BepInEx](https://sortitoutsi.net/content/78080/fm27-bepinex-6-il2cpp-for-macos-apple-silicon-latest-macos-no-game-files-modified). 인텔 맥과 Epic판은 그 BepInEx가 지원하지 않습니다.
- 설치: ZIP을 풀고 FM27을 끈 뒤 `Install_Mac.command`를 더블클릭합니다(게임 폴더와 FM27-BepInEx를 찾아 플러그인 파일만 복사, 이전 버전은 보관). macOS가 열기를 막으면 터미널에 `/bin/bash `를 입력하고 그 파일을 끌어다 놓은 뒤 Return. 직접 하려면 ZIP의 `files/BepInEx/plugins/FM27ChoreButler` 폴더를 `(게임 폴더)/FM27-BepInEx/BepInEx/plugins/`에 복사합니다. `.cmd` 스크립트는 윈도우용입니다.
- 창 열기: `control + shift + F8` (F8이 기능 키로 동작하면 `fn`도 함께). 자세한 것은 ZIP의 `맥에서 설치하기.txt`.
- 문제 제보에는 `FM27-BepInEx/BepInEx/LogOutput.log`와 `FM27-BepInEx/BepInEx/FM27ChoreButler/logs`의 그날 파일을 붙여 주세요.

**자동 업데이트**: 게임을 켜고 30초 뒤 새 버전을 한 번 확인해 받아 두고, 다음 실행 때 적용합니다. 보내는 정보는 없습니다. 끄려면 cfg의 `AutoUpdate = false`.

## 쓰는 법

세이브를 불러온 뒤 `Ctrl+Shift+F8`로 창을 엽니다(다시 누르거나 Esc로 닫기). 창은 **개인 훈련 · 멘토링 · 설정** 세 장이고, 제목 줄을 끌어 옮기거나 '접기'로 작은 막대로 줄일 수 있습니다.

### 개인 훈련 · 멘토링
- 할 일이 선수별로 나옵니다. 선수마다 칸이 셋입니다: **추가 집중 · 공 소유 시 역할 · 공 미소유 시 역할**. 칸을 눌러 바꿀 수 있고, '그대로'는 건드리지 않습니다.
- 여러 포지션을 뛰는 선수는 '멀티 포지션'으로 표시되니 자리를 골라 주세요. 공 소유 칸에서 전술 자리(★)를 고르면 미소유 칸도 그 자리 역할로 따라갑니다.
- **[자동화 하기]** — 전술에 맞춘 원래 설정을 전부 게임에 보냅니다. 누르면 공 미소유 역할도 바꿀지 묻습니다: **[포함]**은 전술 자리의 미소유 역할로, **[미소유 없음으로]**는 '없음'으로(직접 [적용]한 선수는 그대로).
- **[적용]** — 창에서 직접 바꾼 칸만 게임에 보냅니다.
- 둘 중 하나를 눌러야 게임에 적용합니다. 새 선수가 오면 창을 다시 열어 같은 방법으로 정리하면 됩니다.
- 추가 집중 목록에서 항목에 마우스를 올리면 **오르는 능력치와 그 선수의 지금 값**이 보입니다.
- 선수 **이름을 우클릭**하면 게임의 선수 메뉴가 그대로 뜹니다(창은 그대로 있고, 창을 좌클릭하면 메뉴가 닫힙니다).
- 창 단축키는 **설정** 탭의 '창 단축키'에서 [바꾸기]를 누르고 원하는 키를 누르면 바뀝니다.

### 스카우트 추천 자동 폐기
- **설정** 탭에서 스위치를 켜고, 게임과 같은 색의 **등급 원**을 눌러 기준 등급을 고릅니다. 그보다 낮은 추천을 폐기합니다. 기본은 꺼져 있습니다.
- 켜 두면 날마다 스카우트 센터를 열지 않아도 알아서 폐기하고, 폐기한 선수는 기록에 남깁니다. 창을 닫아도 계속 돕니다.
- **안전장치**: 등급(A, B+ …)이 보이는 추천 선수 표(스카우트 센터나 받은편지함의 '스카우트 업데이트' 메시지)가 화면에 뜨면, 모드가 화면의 등급과 자기 등급 읽는 법을 한 번 맞춰 봅니다. 어긋나면 폐기를 멈추고 그 화면에서 다시 배운 뒤에만 이어 갑니다.
- 폐기는 되돌릴 수 없습니다. 처음 켤 때는 기준 등급을 확인해 주세요.

### 고를 수 있는 것 (cfg)
`BepInEx\config\local.fm27.chorebutler.cfg`

| 항목 | 기본 | 설명 |
|---|---|---|
| `CheckHotkey` | Ctrl+Shift+F8 | 창 여는 키(끄려면 Off, 창의 설정 탭에서도 바꿀 수 있음) |
| `AutoCheck` | true | 날짜가 바뀔 때마다 점검 |
| `AutoDiscard` | false | 스카우트 추천 자동 폐기(창에서도 바꿀 수 있음) |
| `MinimumGrade` | 게임 설정 따름 | 폐기 기준 등급('게임 설정 따름' = 스카우트 센터의 강력 추천 최소 등급) |
| `ClickBlocker` | true | 창 위 클릭이 뒤의 게임 화면으로 새지 않게 막기 |
| `AutoUpdate` | true | 자동 업데이트 |

## 호환성 · 성능

- 스킨: Nero 스킨에서 확인했습니다. 창은 Nero 스킨에 맞춘 색과 **페이퍼로지**(SIL OFL) 글꼴을 씁니다. 페이퍼로지가 PC나 스킨에 없으면 모드에 든 것을 풀어 씁니다.
- 다른 모드: MOTTA 출전시간 알림 & 단톡방, MOTTA 유럽 대항전 추첨 보기, ELEVENFORM, FaceDrop, FM Media Desk Bridge 등 플러그인 30여 개와 함께 켜서 확인했습니다.
- 렉: 게임 값은 **게임이 멈춰 있을 때만** 읽고, 진행(처리) 중·경기 중에는 읽지 않습니다. 스카우트 확인은 하루에 한 번이고, 기록은 게임과 별도로 뒤에서 씁니다.
- 세이브 파일은 건드리지 않습니다. 게임에 보내는 것은 [자동화 하기]·[적용]을 눌렀을 때의 훈련·멘토링 설정과, 자동 폐기를 켰을 때의 스카우트 추천 폐기뿐입니다.

## 모드가 저장하는 것

- `BepInEx\FM27ChoreButler\logs` — 날짜별 기록(30일 뒤 자동 삭제)
- `BepInEx\FM27ChoreButler\scout-grade-table.txt` — 화면과 맞춰 본 스카우트 등급 읽는 법
- `BepInEx\FM27ChoreButler\scout-grade-colours.txt` — 화면에서 읽은 게임 등급 색
- `BepInEx\FM27ChoreButler\careers` — 커리어별로 본 선수단(새 선수 구분용), [적용]으로 직접 넣은 공 미소유 역할
- `BepInEx\FM27ChoreButler\fonts` — 페이퍼로지가 PC에 없을 때만 풀어 두는 글꼴
- `BepInEx\config\local.fm27.chorebutler.cfg` — 설정

## 버그 제보

1. 문제 화면을 스크린샷으로 찍습니다.
2. 게임을 끄고 ZIP의 `Collect_Diagnostics.cmd`를 실행 → 바탕화면에 진단 ZIP이 생깁니다(모드 기록·로그·설정·등급표, 사용자 이름·PC 이름·경로·Steam ID·메일은 가림, 자동 전송 없음).
3. [버그 제보](https://github.com/wakoop/fm27-chore-butler-kr/issues/new/choose)에 스크린샷과 ZIP을 첨부해 주세요. 게임 안 날짜와 어떤 기능이었는지 같이 적어 주시면 기록에서 찾기 쉽습니다.

## 지우기

게임을 끄고 `BepInEx\plugins\FM27ChoreButler` 폴더를 지웁니다. 기록까지 지우려면 `BepInEx\FM27ChoreButler`와 설정 파일도 지웁니다.

## 고지

일부 게임 읽기 코드는 Season Recap KR(MIT)에서 가져왔습니다. 창 글꼴은 페이퍼로지(SIL Open Font License 1.1)입니다. 자세한 내용은 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

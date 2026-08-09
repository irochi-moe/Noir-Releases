# Noir

A RoinWar-like core capture plugin by Yellim and Irochi (https://irochi.moe)

## 어떤 플러그인인가요?

관리자가 맵 곳곳에 **코어**를 세워 둡니다.
플레이어는 **국가**를 만들어 함께 활동하고, 관리자가 전쟁을 열면 다른 국가의 코어를 공격해 빼앗을 수 있습니다.

코어를 가진 국가는 그 코어로 순간이동할 수 있고, 버프가 걸린 특수 코어를 차지하면 국가원 전원이 버프를 받습니다.

- 필요 환경: **Paper 1.21 이상**, **Java 21 이상**
- 선택 연동: dynmap(지도에 코어 표시), [PlaceholderAPI](#placeholderapi)(`%noir_*%`)

## 빠르게 시작하기

1. `Noir-<version>.jar` 를 서버의 `plugins/` 폴더에 넣고 서버를 켭니다.
2. `plugins/Noir/` 안에 설정 파일이 자동으로 만들어집니다.
3. 코어를 세울 자리에 서서 `/noiradmin create mycore` 를 칩니다. (이름은 영문·숫자만)
4. `/noiradmin setowner mycore <국가이름>` 으로 주인을 정하거나, 비워 둔 채로 두어도 됩니다.
5. `/noiradmin war start` 로 전쟁을 시작하면 플레이어들이 코어를 때릴 수 있습니다.
6. 끝낼 때는 `/noiradmin war stop` 입니다.

> 전쟁 중이 아니면 코어는 공격받지 않습니다. 평소에는 꺼 두어도 괜찮습니다.

## 설정 파일

`plugins/Noir/` 안에 있습니다. 각 파일에 무엇을 적는지 설명이 함께 들어 있습니다.

| 파일 | 무엇을 정하나요 |
|---|---|
| `config.yml` | 코어 체력·전쟁 규칙·쿨타임·창고·전투 제한 등 대부분의 설정 |
| `config.yml` 의 `advanced` | 검사 주기, 판정 상자, 체력 바 색, 외부 메뉴 연동 같은 잔손질. 평소에는 건드릴 필요가 없습니다 |
| `lang/ko.yml`, `en.yml`, `ja.yml` | 플레이어에게 보이는 모든 문구 |
| `main_menu.yml` | 메인 메뉴 GUI의 배치와 아이템 |
| `core_menu.yml` | 코어 현황 GUI의 배치와 아이템 |

문구는 플레이어의 게임 언어에 맞춰 자동으로 골라집니다.
다만 서버 전체에 한 번만 정해지는 문구(명령어 설명, dynmap 마커 이름, PlaceholderAPI 결과)는 항상 `ko.yml` 을 씁니다.

설정을 바꾼 뒤에는 `/noiradmin reload` 를 치면 됩니다.
단, 창고(`nationchest`) 관련 설정은 서버를 재시작해야 반영됩니다.

## 주요 기능

- **코어 점령전** — 전쟁 시간에 코어를 공격해 빼앗습니다. 특수 코어를 가지면 국가원 전체에 버프가 붙습니다.
- **막판 러시 방지** — 요새화(전쟁이 진행될수록 오래 지킨 코어가 단단해집니다)와 연장전이 기본으로 켜져 있습니다.
  코어에는 무적 시간이 없어 연타가 그대로 쌓이므로 초당 타격 횟수도 제한합니다. (`config.yml` 의 `anti-rush`)
- **국가** — 만들기, 초대, 역할(국가장·부국가장·국가원), 국가 색상, 텔레포트 지점
  (정원, 이름 규칙, 텔레포트 지점 개수는 `config.yml` 의 `nation` 에서 정합니다)
- **국가 채팅** — 국가원끼리만 보이는 채널입니다. 관리자는 `chatspy` 로 들여다볼 수 있습니다.
- **아군 보호** — 같은 국가원끼리는 피해가 들어가지 않습니다.
  (근접, 화살, 유해 포션, 잔류 구름, 불, TNT, 삼지창 번개, 길들인 동물까지 모두 막습니다)
  `combat.friendly-fire: true` 로 두면 국가원끼리도 때릴 수 있습니다.
- **전투 태그** — 싸우는 동안 액션바에 남은 시간이 뜹니다. 도망치듯 접속을 끊으면 그 자리에서 사망 처리됩니다.
- **국가 공용 창고** — 국가원이 함께 쓰는 창고입니다. 관리자는 다른 국가의 창고도 열어 볼 수 있습니다.
- **GUI** — 메인 메뉴(Shift+F 로도 열립니다)와 코어 보유 현황 메뉴

## 명령어

### 플레이어용

| 명령어 | 설명 |
|---|---|
| `/국가 생성 <이름>` | 국가를 만듭니다 |
| `/국가 초대 <플레이어>` · `초대취소 <플레이어>` | 초대를 보내거나 되돌립니다 |
| `/국가 수락 [국가이름]` | 받은 초대를 수락합니다. 여러 국가의 초대를 받았다면 국가 이름을 지정합니다 |
| `/국가 탈퇴` · `추방 <국가원>` | 국가에서 나가거나 국가원을 내보냅니다 |
| `/국가 승급 <국가원>` · `강등 <국가원>` | 부국가장으로 올리거나 국가원으로 내립니다 |
| `/국가 텔레포트 <번호>` · `텔레포트설정 <번호>` | 텔레포트 지점으로 이동하거나 지금 자리를 지점으로 저장합니다 |
| `/국가 채팅 [메시지]` | 국가 채팅을 켜고 끕니다. 메시지를 붙이면 그 한 번만 보냅니다 |
| `/국가 해체` | 국가를 없앱니다 (국가장만) |
| `/국가창고 <번호>` · `/국가 창고 <번호>` | 국가 공용 창고를 엽니다 |
| `/코어이동 <코어>` | 우리 국가 코어의 이동 지점으로 순간이동합니다 |
| `/코어메뉴` | 코어 보유 현황을 GUI로 봅니다 |
| `/메뉴` | 메인 메뉴를 엽니다 (Shift+F 로도 열립니다) |

영어 별칭도 씁니다. `/국가` → `/nation`, `/국가창고` → `/nationchest`,
`/코어이동` → `/coretp`, `/코어메뉴` → `/coremenu`, `/메뉴` → `/menu`, `/mainmenu`

하위 명령도 마찬가지입니다.
`create`, `invite`, `uninvite`, `accept`, `leave`, `kick`, `promote`, `demote`, `teleport`, `setteleport`, `chat`, `disband`, `chest`

### 관리자용 (`/noiradmin`)

| 하위 명령 | 설명 |
|---|---|
| `create <이름>` · `remove <코어>` | 서 있는 자리에 코어를 세우거나 없앱니다 |
| `list` · `info <코어>` | 코어 목록과 상세 정보를 봅니다 |
| `displayname <코어> <이름>` | 화면에 보이는 코어 이름을 바꿉니다 |
| `setowner <코어> <국가>` | 주인 국가를 정합니다. `none` 을 넣으면 주인 없음이 됩니다 |
| `settp <코어>` · `tp <코어>` | 코어의 이동 지점을 지금 자리로 저장하거나, 그 지점으로 바로 이동합니다 |
| `addbuff <코어> <버프>` · `removebuff <코어> <버프>` | 특수 코어 버프를 붙이거나 뗍니다 |
| `war start` · `stop` · `forcestop` | 전쟁을 시작하고 끝냅니다 |
| `cooldown set` · `clear` · `info` | 플레이어의 쿨타임을 보거나 조정합니다 |
| `combat tag` · `untag` · `info` | 전투 태그를 걸거나 풉니다 |
| `nation join` · `kick` | 플레이어를 국가에 강제로 넣거나 뺍니다 |
| `chestlog <국가> <번호> <페이지>` | 국가창고에 누가 무엇을 넣고 뺐는지 창고별로 봅니다 |
| `chatspy` | 국가 채팅 감시를 켜고 끕니다 |
| `reload` | 설정 파일을 다시 읽습니다 |

연장전(`overtime`)은 기본으로 켜져 있어, 최근에 공격받은 코어가 있으면 `war stop` 이 종료를 미룹니다.
연장전이 도는 동안에는 `war stop` 이 통하지 않으니, 당장 끝내야 하면 `war forcestop` 을 쓰세요.
`config.yml` 에서 연장전을 꺼 두면 `war stop` 이 전쟁을 바로 끝냅니다.

다른 국가의 창고를 열어 보려면 `/국가창고 <번호> <국가이름>` (또는 `/국가 창고 <번호> <국가이름>`) 입니다.

## 권한

권한 이름은 모두 `irochi.noir.` 로 시작합니다.

| 권한 | 설명 | 기본값 |
|---|---|---|
| `irochi.noir.nation.use` | `/국가` 명령어 사용 | 모두 |
| `irochi.noir.nationchest.use` | 국가 공용 창고 사용 | 모두 |
| `irochi.noir.teleport` | `/코어이동` 사용 | 모두 |
| `irochi.noir.coremenu.use` | 코어 현황 GUI 사용 | 모두 |
| `irochi.noir.mainmenu.use` | 메인 메뉴 GUI · Shift+F 사용 | 모두 |
| `irochi.noir.admin` | `/noiradmin` 전체 사용 | OP |
| `irochi.noir.nationchest.admin` | 다른 국가의 창고 열람 | OP |
| `irochi.noir.cooldown.bypass` | 텔레포트·국가 명령어 쿨타임을 기다리지 않음 | OP |
| `irochi.noir.cooldown.bypass.<종류>` | 한 종류의 쿨타임만 기다리지 않음 | 없음 |
| `irochi.noir.combat.bypass` | 전투 태그는 그대로 붙지만, 전투 중 제한을 받지 않고 접속을 끊어도 죽지 않음 | OP |

`<종류>` 에는 `core-teleport`, `nation-teleport`, `nation-create`, `set-teleport`, `invite`, `rejoin` 이 들어갑니다.

코어 구역 침입 알림과 인원수 집계에서는 `irochi.noir.admin` 권한이 있는 사람, OP, 관전 모드 플레이어를 세지 않습니다.

## 플레이스홀더

PlaceholderAPI 가 깔려 있으면 아래 플레이스홀더를 쓸 수 있습니다. 식별자는 `noir` 입니다.

| 플레이스홀더 | 값 | 국가가 없을 때 |
|---|---|---|
| `%noir_nation_name%` | 소속 국가 이름 | 빈 문자열 |
| `%noir_nation_name_label%` | 소속 국가 이름 | `무소속` (`lang` 의 `main-menu.labels.no-nation`) |
| `%noir_nation_color%` | 국가 색상의 `§` 색 코드 (예: `§b`) | 빈 문자열 |
| `%noir_nation_color_mini%` | 국가 색상의 MiniMessage 태그 (예: `<aqua>`) | 빈 문자열 |
| `%noir_nation_role%` | `국가장` · `부국가장` · `국가원` | 빈 문자열 |
| `%noir_nation_members%` | 국가원 수 | `0` |
| `%noir_nation_members_online%` | 접속 중인 국가원 수 | `0` |
| `%noir_nation_cores%` | 국가가 가진 코어 수 | `0` |
| `%noir_cores_total%` | 서버 전체 코어 수 | — |
| `%noir_war_active%` | 전쟁 중이면 `true`, 아니면 `false` | — |
| `%noir_war_status%` | `● 진행 중` · `● 대기 중` (`§` 색 코드 포함) | — |
| `%noir_war_status_mini%` | `● 진행 중` · `● 대기 중` (MiniMessage 태그 포함) | — |
| `%noir_combat_tagged%` | 전투 태그가 걸려 있으면 `true`, 아니면 `false` | — |
| `%noir_combat_remaining%` | 전투 태그 남은 시간(초) | — |

`nation_role`, `war_status`, `nation_name_label` 의 문구는 서버 전체에 한 번만 정해지므로 항상 `ko.yml` 을 씁니다.

색이 들어가는 플레이스홀더는 `_mini` 가 붙은 짝이 하나씩 더 있습니다. 넣을 플러그인이 어떤 색 표기를 읽는지에 맞춰 고르세요.
`§` 색 코드를 읽는 곳(스코어보드·홀로그램 등)에는 `%noir_nation_color%` · `%noir_war_status%`,
MiniMessage 를 읽는 곳(채팅·탭 플러그인 등)에는 `%noir_nation_color_mini%` · `%noir_war_status_mini%` 를 씁니다.
Noir 설정 파일 안에서는 `<papi:noir_nation_color>` 처럼 `_mini` 가 없는 쪽을 그대로 쓰면 됩니다.

설정 파일(`main_menu.yml`, `core_menu.yml`, `lang/*.yml`)의 문구 안에는 `<papi:플레이스홀더>` 태그로 다른 플러그인의 플레이스홀더도 넣을 수 있습니다.
`%` 없이 이름만 적습니다.

```yaml
display-name: "<papi:noir_nation_name> · <papi:player_name>"
```

PlaceholderAPI 가 없으면 `<papi:...>` 는 빈 문자열이 됩니다.

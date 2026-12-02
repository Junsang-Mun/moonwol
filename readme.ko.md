# moonwol — 34키·42키 키보드를 위한 심플한 키맵

[English](./readme.md) | **한국어**

기존 키맵 중 하나에 정착하려고 정말 열심히 노력했는데, 써보는 것마다 하나씩 거슬리는 게 있었어요.

그래서 생각했죠. 그냥 내가 만들면 되잖아?

> ...억겁의 시간 동안 만지작거린 끝에...

짠. **moonwol**입니다.

## moonwol v2

moonwol의 두 번째 버전입니다. v1을 한동안 쓰면서 계속 거슬리던 부분들을 [Miryoku](https://github.com/manna-harbour/miryoku)를 참고해서 고쳤어요.

- **모든 레이어에 모디파이어.** 베이스가 아닌 레이어에는 놀고 있는 손의 홈 로우에 Shift/Alt/Ctrl/Cmd가 있어서, 레이어를 누른 채로 손을 옮기지 않고 모디파이어를 더할 수 있어요.
- **숫자패드 모양의 숫자와 F키.** 숫자를 윗줄에서 빼서 3×3 격자로 옮겼고, F1–F12도 같은 모양을 따라요.
- **NAV 레이어에서 편집.** 방향키는 `HJKL`에, 반대쪽 손에는 실행 취소/잘라내기/복사/붙여넣기/다시 실행이 있어요. 반대쪽 엄지 키로는 탭을 전환해요(Ctrl+Shift+Tab / Ctrl+Tab). 크롬, 사파리, VS Code 등 탭이 있는 앱 대부분에서 동작해요.
- **레이어는 엄지가 담당.** 엄지 키는 탭하면 키, 누르고 있으면 레이어예요.

Miryoku에서 가져오지 *않은* 건 베이스 레이어의 홈 로우 모드예요. 이유는 아래에 있어요.

moonwol v2는 레이어, 콤보, QMK 설정을 공유하는 두 가지 버전이 있어요.

| 키보드 | 키 수 | QMK 키보드 | 레이아웃 매크로 |
|---|---|---|---|
| Corne (crkbd) | 42 | `crkbd/rev1` | `LAYOUT_split_3x6_3` |
| Ferris Sweep | 34 | `ferris/sweep` | `LAYOUT_split_3x5_2` |

## 설계 원칙

1. 적응하기 쉬울 것
2. 홈 로우 모드 없음
3. UNIX 친화적

### 1. 적응하기 쉬울 것

저는 컴팩트한 배열([ErgoDash](https://github.com/omkbd/ergodash), [Logi K380](https://www.logitech.com/en-us/products/keyboards/k380-multi-device.920-011135.html))에서 넘어왔기 때문에, 빠르고 편하게 갈아탈 수 있도록 최대한 익숙한 배치를 유지했어요.

### 2. 홈 로우 모드 없음

솔직히 저는 타자가 빠른 편이 아니에요. 영어 85타(WPM), 한글 500타 정도예요. 그래서 생각했죠.

> 이 정도로 느리면 홈 로우 모드도 감당할 수 있겠지!

아니었어요.

홈 로우 모드 때문에 타자가 기어가는 수준이 됐고 치는 게 괴로워져서 버렸어요.

대신 모디파이어는 콤보(`S`+`D` = Cmd, `X`+`C` = Alt, ...)와 베이스가 아닌 모든 레이어의 홈 로우에 있어요. 예외는 34키 버전 하나예요. 바깥 열이 없어서 새끼손가락 바깥 키(`A`, `Z`, `;`, `/`)가 Ctrl과 Shift를 겸해요.

Sweep에서는 오른쪽 Shift(`/`)를 누른 채로 다른 키를 누르는 순간 바로 Shift로 확정돼요(`HOLD_ON_OTHER_KEY_PRESS`). 이게 없으면 Shift에서 한글 쌍자음(ㅆ, ㄲ, ...)으로 빠르게 롤링할 때 `/`와 그냥 자음이 따로 입력됐어요. 왼쪽 Shift(`Z`)는 기본 동작 그대로예요. `Z`는 한글로 ㅋ이라서 다음 모음과 겹쳐서 칠 일이 아주 많거든요.

### 3. UNIX 친화적

네, 시장은 윈도우가 꽉 잡고 있죠. 하지만 상관없어요. 저는 맥을 주력으로, 리눅스를 보조로 써요.

레이어는 macOS 단축키(Cmd+Z/X/C/V, 스크린샷, 화면 잠금, 데스크탑 전환)를 중심으로 짜여 있어요. 한/영 전환은 Ctrl+Space로 하기 때문에 전용 한/영 키는 없어요.

## 레이어

아래쪽 배지는 탭-홀드 키, 키 사이에 걸친 배지는 콤보를 뜻해요.

### crkbd (Corne, 42키) 버전
![crkbd moonwol 키맵](./_image/crkbd.png)

### Sweep (34키) 버전
![sweep moonwol 키맵](./_image/sweep.png)

## 빌드

두 버전은 `config.h`와 `rules.mk`가 거의 같아요.

- `TAPPING_TERM 200`, `PERMISSIVE_HOLD`
- `COMBO_TERM 40`
- `EE_HANDS` (각 반쪽이 자기가 왼쪽인지 오른쪽인지 기억함)
- `LTO_ENABLE` (펌웨어 크기 축소)

다른 점은 이래요.

| | Corne | Sweep |
|---|---|---|
| 컨트롤러 | RP2040 (`CONVERT_TO = rp2040_ce`) | Pro Micro (ATmega32U4) |
| `HOLD_ON_OTHER_KEY_PRESS_PER_KEY` | — | 오른쪽 Shift에만 켬 |

### 1. `qmk_firmware`에 키맵 연결하기

| 키보드 | 이 저장소에서 | 연결할 위치 |
|---|---|---|
| Corne | `crkbd/` | `keyboards/crkbd/keymaps/moonwol` |
| Sweep | `sweep/` | `keyboards/ferris/keymaps/moonwol` |

복사하지 말고 심볼릭 링크를 쓰세요. 그래야 이 저장소에서 고친 내용이 실제로 빌드돼요.

```sh
ln -s "$PWD/crkbd" ~/qmk_firmware/keyboards/crkbd/keymaps/moonwol
ln -s "$PWD/sweep" ~/qmk_firmware/keyboards/ferris/keymaps/moonwol
```

그 위치에 `moonwol` 폴더가 이미 있다면 먼저 다른 곳으로 옮기세요. 안 그러면 `ln -s`가 그 폴더 *안에* 링크를 만들고, QMK는 계속 예전 복사본으로 빌드해요.

### 2. 빌드하고 굽기

#### RP2040

바꿀 건 없어요. `rules.mk`에 이미 `CONVERT_TO = rp2040_ce`가 들어 있어서, Pro Micro 핀 배치를 쓰는 RP2040 보드용으로 빌드돼요.

```sh
qmk compile -kb crkbd/rev1 -km moonwol
qmk compile -kb ferris/sweep -km moonwol
```

`EE_HANDS`를 쓰기 때문에 반쪽마다 좌우를 지정해서 구워야 해요.

```sh
# 왼쪽 반
qmk flash -kb crkbd/rev1 -km moonwol -bl uf2-split-left
# 오른쪽 반
qmk flash -kb crkbd/rev1 -km moonwol -bl uf2-split-right
```

Sweep은 `-kb ferris/sweep`으로 바꿔서 쓰면 돼요.

부트로더에 들어가려면 리셋 버튼을 두 번 빠르게 누르거나(`RP2040_BOOTLOADER_DOUBLE_TAP_RESET`) FN 레이어의 `BOOT`를 누르세요. 해당 반쪽이 `RPI-RP2`라는 드라이브로 잡히고, `qmk flash`가 펌웨어를 거기에 복사해요.

#### Pro Micro (ATmega32U4)

먼저 RP2040 관련 줄을 지우세요.

```diff
 # rules.mk
-CONVERT_TO = rp2040_ce
```

```diff
 // config.h
-#define RP2040_BOOTLOADER_DOUBLE_TAP_RESET
```

그다음 똑같이 빌드해요.

```sh
qmk compile -kb crkbd/rev1 -km moonwol
qmk compile -kb ferris/sweep -km moonwol
```

반쪽마다 좌우를 지정해서 구워요.

```sh
# 왼쪽 반
qmk flash -kb crkbd/rev1 -km moonwol -bl avrdude-split-left
# 오른쪽 반
qmk flash -kb crkbd/rev1 -km moonwol -bl avrdude-split-right
```

Sweep은 `-kb ferris/sweep`으로 바꿔서 쓰면 돼요.

`qmk flash`가 보드를 기다리기 시작하면 FN 레이어의 `BOOT`를 누르거나 리셋 버튼을 두 번 누르세요(또는 `RST`와 `GND`를 두 번 쇼트). 부트로더는 8초 정도만 열려 있으니까 `qmk flash`를 먼저 실행하고 리셋은 나중에 하세요.

32U4는 콤보랑 매크로 때문에 펌웨어가 용량 한도(약 28KB)를 넘을 수 있어요. 빌드할 때 펌웨어가 너무 크다고 나오면 `LTO_ENABLE = yes`는 유지하고, `rules.mk`에서 안 쓰는 기능을 꺼 보세요.

## 라이선스

이 프로젝트는 GNU GPL v3 이상으로 배포돼요. 아래 원문이 효력을 가져요.

    A Simple Keyboard Layout For 34-key and 42-key Keyboards
    Copyright (C) 2023  Mun Junsang

    This program is free software: you can redistribute it and/or modify
    it under the terms of the GNU General Public License as published by
    the Free Software Foundation, either version 3 of the License, or
    (at your option) any later version.

    This program is distributed in the hope that it will be useful,
    but WITHOUT ANY WARRANTY; without even the implied warranty of
    MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
    GNU General Public License for more details.

    You should have received a copy of the GNU General Public License
    along with this program.  If not, see <https://www.gnu.org/licenses/>.

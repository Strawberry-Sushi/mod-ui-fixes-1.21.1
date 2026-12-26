# ModUiFixes (Neoforge)

## Overview

Mod UI Fixes is a small client-side mod for NeoForge 1.21.1 modpacks. It takes effect when a pack uses the mods it patches.

Several mods draw parts of their screens from fixed English text instead of translation keys. A resource pack cannot change that text, so those parts stay in English even when the rest of the game is translated. This mod switches those spots to translation keys and fixes some related display problems. It adds no blocks, items or recipes.

## Features

**McJtyLib mods (RFTools, XNet and others)**
* GUI labels, buttons, toggle buttons, window tooltips and item tooltip lines can be translated. Each piece of text is looked up as a `moduifixes.mcjty.<original text>` key.
* The `<Press F1 for help>` line in item tooltips can be translated.
* Item icons in filter tooltips no longer overlap the tooltip text, and the empty space left at the bottom of those tooltips is removed.

**Custom Machinery**
* Requirement ranges in JEI, such as a recipe's temperature ("Greater than 450.0", "Between 1 and 5", "Any"), can be translated through `moduifixes.custommachinery.range.*` keys.
* Blocks in a machine's structure list show the mod that adds them, for example `Casing (Mekanism)`, so blocks with the same name can be told apart.

**Refined Types**
* Resource type names such as Soul and Source now use Refined Types' own translation keys, in JEI and in storage screens. Types without a key, such as FE, keep their original name.

**Mekanism + JEI**
* Fluid and chemical gauges in Mekanism's JEI recipes respond to clicks again. Left-click shows recipes and right-click shows uses, like any other JEI ingredient. Before, only the R and U keys worked on gauges.

### Languages
* A full **Korean** translation is included.
* For any other language, add the keys to a resource pack. When a key is missing, the original English text is shown, so nothing breaks. See [Adding a language](#adding-a-language).

### Safe to use
* **Client only.** Servers do not need it, and players without it can still join.
* **Optional targets.** Every fix is applied only when its mod is installed. If a mod is missing, or a new version no longer matches, that fix is skipped and the game loads normally.

## Screenshots

In every picture, the left column is without the mod and the right column is the same screen with Mod UI Fixes 1.3.1. The game language is Korean, so text that is still in English on the left is text a resource pack could not translate.

### Custom Machinery: structure list

![Custom Machinery structure list](art/compare/side/01_cm_structure.png)

The tooltip lists the blocks needed to build the machine.

* **Left (without the mod):** only the amount and the block name are shown. If several mods add a block with the same name, you cannot tell which one is needed.
* **Right (with the mod):** the mod that adds each block follows its name, here Immersive Engineering and Applied Energistics 2.

### Mekanism: clicking gauges in JEI

![Mekanism gauge click](art/compare/side/02_mek_jei_gauge_click.png)

Each row shows the same action.

**Top row: before the click**

* Both sides show Mekanism's Chemical Oxidizer recipes open in JEI.
* The mouse is over the gold gauge in the third recipe (10 mB of gold), so its tooltip is showing.
* Both sides behave the same at this point. This row is the starting state for the comparison below.

**Bottom row: after right-clicking that gauge**

* **Left (without the mod):** nothing happens, and JEI stays on page 1/9 of the Chemical Oxidizer recipes. In Mekanism's JEI recipes, gauges ignore mouse clicks. You can only see recipes or uses by hovering over the gauge and pressing R or U.
* **Right (with the mod):** right-click works as "show uses", as it does for any other JEI ingredient. JEI opens the Metallurgic Infuser recipes, where gold is an input. Left-click works as "show recipes" and shows how the chemical is made.

### RFTools: filter screen

![RFTools filter screen](art/compare/side/03_filter_gui.png)

* **Left (without the mod):** the "Remove", "Expand" and "Add tag" buttons and the "Ignore damage" tooltip stay in English.
* **Right (with the mod):** the buttons and the tooltip are translated.

### RFTools: filter tooltip

![Filter tooltip](art/compare/side/04_filter_tooltip.png)

* **Left (without the mod):** the `<Press F1 for help>` line is in English, and the icons of the filtered items are drawn over the last lines, so the text is hard to read.
* **Right (with the mod):** the line is translated, and the icons have their own row below the text.

### RFTools: filter tooltip with Shift held

![Filter tooltip with Shift held](art/compare/side/05_filter_tooltip_shift.png)

* **Left (without the mod):** the filter mode is shown as "Mode whitelist" in English, and the filtered items are drawn over another row of icons.
* **Right (with the mod):** the mode is translated, and the two rows of icons no longer overlap.

### Custom Machinery: requirement range

![Custom Machinery range](art/compare/side/06_cm_range.png)

* **Left (without the mod):** the required temperature reads "Greater than 450.0", even though the rest of the tooltip is translated.
* **Right (with the mod):** the range is translated too.

### Refined Types: resource type name

![Refined Types name](art/compare/side/07_refinedtypes.png)

* **Left (without the mod):** the resource type is shown as "Source" in English in the JEI item list.
* **Right (with the mod):** the translated name is shown.

## Adding a language

Put a `<language>.json` file (for example `ja_jp.json`) in `assets/moduifixes/lang/`, either in a resource pack or in the mod itself. The easiest way is to copy `ko_kr.json` and change only the values.

* McJtyLib keys are `moduifixes.mcjty.<original English text>`. The key must match the original text exactly, including spaces, letter case and `§` color codes.
* Custom Machinery ranges use `moduifixes.custommachinery.range.*`.
* Refined Types names use Refined Types' own `misc.refinedtypes.resource_type.<name>` keys, which can go in the same file.

Any key you leave out shows the original English text.

## Compatibility

* Minecraft 1.21.1, NeoForge 21.1
* Client only. Servers do not need it, and players without it can still join.
* No required dependencies. Each fix applies only when its mod is installed.
* Tested with McJtyLib 1.21-9.0.21, Custom Machinery 0.10.74, Refined Types 1.21.1-0.3.2, Mekanism 1.21.1-10.7.19.85 and JEI 19.69.0.456

## Building

Run `./gradlew build` (on Windows, `gradlew.bat build`) with JDK 21. The jar is written to `build/libs/moduifixes-<version>-neoforge-1.21.1.jar`. The target mods are fetched from Modrinth's Maven as compile-only dependencies; their versions are set in `gradle.properties`.

`./gradlew runClient` starts a development client.

## License

Copyright (c) 2026 StrawberrySushi_

[LGPL-3.0-only](https://www.gnu.org/licenses/lgpl-3.0.html). You may include this mod in any modpack. If you distribute a modified version, you must publish its source under the same license. Versions up to 1.3.2 were released under MIT.

---

## 한국어

Mod UI Fixes는 NeoForge 1.21.1 모드팩용 작은 클라이언트 전용 모드입니다. 패치 대상 모드를 쓰는 팩이라면 어디서든 적용됩니다.

일부 모드는 화면 문구 일부를 번역 키가 아닌 영어 문자열로 직접 그립니다. 리소스팩으로는 이런 문구를 바꿀 수 없어서, 게임의 나머지가 번역돼 있어도 이 부분은 영어로 남습니다. 이 모드는 그런 곳이 번역 키를 읽도록 바꾸고, 관련된 표시 문제도 몇 가지 고칩니다. 블록, 아이템, 레시피는 추가하지 않습니다.

### 기능

**McJtyLib 기반 모드 (RFTools, XNet 등)**
* GUI 라벨, 버튼, 토글 버튼, 창 툴팁, 아이템 툴팁 줄을 번역할 수 있습니다. 각 문구는 `moduifixes.mcjty.<원문>` 키로 찾습니다.
* 아이템 툴팁의 `<Press F1 for help>` 줄을 번역할 수 있습니다.
* 필터 툴팁에서 아이템 아이콘이 글자 위에 겹치지 않고, 툴팁 아래쪽에 생기던 빈칸도 없어집니다.

**Custom Machinery**
* JEI에 나오는 레시피 조건 범위(예: 온도 "Greater than 450.0", "Between 1 and 5", "Any")를 `moduifixes.custommachinery.range.*` 키로 번역할 수 있습니다.
* 기계의 구조물 목록에 블록마다 그 블록을 추가한 모드 이름이 함께 나옵니다(예: `Casing (Mekanism)`). 이름이 같은 블록도 구별할 수 있습니다.

**Refined Types**
* Soul, Source 같은 자원 종류 이름이 JEI와 저장 장치 화면에서 Refined Types의 번역 키를 사용합니다. FE처럼 키가 없는 종류는 원래 이름이 그대로 나옵니다.

**Mekanism + JEI**
* Mekanism JEI 레시피의 유체·화학물질 게이지를 다시 클릭할 수 있습니다. 다른 JEI 재료처럼 왼쪽 클릭은 레시피, 오른쪽 클릭은 용도를 보여 줍니다. 전에는 게이지에서 R, U 키만 통했습니다.

### 스크린샷 설명

모든 그림에서 왼쪽은 모드가 없을 때, 오른쪽은 Mod UI Fixes 1.3.1을 넣었을 때의 같은 화면입니다. 그림은 위의 [Screenshots](#screenshots)에 있습니다.

**Custom Machinery 구조물 목록**
* 왼쪽: 개수와 블록 이름만 나옵니다. 여러 모드에 같은 이름의 블록이 있으면 어느 것이 필요한지 알 수 없습니다.
* 오른쪽: 이름 뒤에 블록을 추가한 모드(Immersive Engineering, Applied Energistics 2)가 나옵니다.

**Mekanism JEI 게이지 클릭**
* 윗줄(클릭 전): 양쪽 모두 화학적 산화 장치 레시피를 열고 세 번째 레시피의 금 게이지(10 mB)에 마우스를 올린 상태입니다. 여기까지는 차이가 없습니다.
* 아랫줄 왼쪽(우클릭 후, 모드 없음): 아무 일도 일어나지 않고 1/9 페이지에 그대로 있습니다. 게이지가 마우스 클릭을 무시하므로, 게이지에 마우스를 올리고 R이나 U 키를 눌러야만 레시피나 용도를 볼 수 있습니다.
* 아랫줄 오른쪽(우클릭 후, 모드 있음): 다른 JEI 재료처럼 우클릭이 "용도 보기"로 작동해, 금을 재료로 쓰는 금속공학 주입기 레시피가 열립니다. 왼쪽 클릭은 "레시피 보기"로 작동해 그 화학물질을 만드는 방법을 보여 줍니다.

**RFTools 필터 화면**
* 왼쪽: "Remove", "Expand", "Add tag" 버튼과 "Ignore damage" 툴팁이 영어로 남아 있습니다.
* 오른쪽: 버튼과 툴팁이 모두 번역됩니다.

**RFTools 필터 툴팁**
* 왼쪽: `<Press F1 for help>` 줄이 영어로 나오고, 아이템 아이콘이 글자 위에 겹쳐 읽기 어렵습니다.
* 오른쪽: 문구가 번역되고, 아이콘은 글자 아래에 따로 나옵니다.

**RFTools 필터 툴팁 (Shift를 누른 상태)**
* 왼쪽: 필터 모드가 "Mode whitelist"로 나오고, 필터 아이템이 다른 아이콘 줄과 겹칩니다.
* 오른쪽: 모드가 "화이트리스트"로 번역되고, 두 아이콘 줄이 겹치지 않습니다.

**Custom Machinery 조건 범위**
* 왼쪽: 필요한 온도가 "Greater than 450.0"으로 나옵니다.
* 오른쪽: "450.0 초과"로 번역됩니다.

**Refined Types 자원 이름**
* 왼쪽: JEI 아이템 목록에 "Source"로 나옵니다.
* 오른쪽: "마나"로 번역됩니다.

### 언어
* **한국어** 번역이 모두 들어 있습니다.
* 다른 언어는 리소스팩에 키를 추가하면 됩니다. 키가 없으면 원래 영어 문구가 나오므로 문제가 생기지 않습니다.

### 안전성
* **클라이언트 전용입니다.** 서버에는 설치하지 않아도 되고, 이 모드가 없는 플레이어도 서버에 접속할 수 있습니다.
* **대상 모드는 선택 사항입니다.** 각 수정은 해당 모드가 설치돼 있을 때만 적용됩니다. 모드가 없거나 새 버전과 맞지 않으면 그 수정만 건너뛰고 게임은 정상적으로 켜집니다.

### 요구 사항
* Minecraft 1.21.1
* NeoForge 21.1 이상
* 꼭 필요한 선행 모드는 없습니다. 아래 모드 중 설치된 것에만 수정이 적용됩니다.
  * McJtyLib 1.21-9.0.21 (RFTools, XNet 등)
  * Custom Machinery 0.10.74
  * Refined Types 1.21.1-0.3.2
  * Mekanism 1.21.1-10.7.19.85 + JEI 19.69.0.456

  위 버전으로 테스트했으며, 더 새 버전에서도 대부분 동작할 것입니다.

### 라이선스
Copyright (c) 2026 StrawberrySushi_

[LGPL-3.0-only](https://www.gnu.org/licenses/lgpl-3.0.html). 모드팩에 자유롭게 넣을 수 있습니다. 수정한 버전을 배포할 때는 같은 라이선스로 소스를 공개해야 합니다. 1.3.2까지는 MIT로 배포했습니다.

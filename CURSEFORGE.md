# ModUiFixes (Neoforge)

**Summary (EN):** Makes hardcoded English UI text in RFTools, XNet, Custom Machinery and Refined Types translatable, and fixes a few tooltip and JEI display issues.

**요약 (KO):** RFTools, XNet, Custom Machinery, Refined Types에서 영어로 고정된 UI 문구를 번역할 수 있게 하고, 툴팁과 JEI 표시 문제 몇 가지를 고칩니다.

---

## English

Mod UI Fixes is a small client-side mod for NeoForge 1.21.1 modpacks. It works in any 1.21.1 pack that has the mods it patches.

Several mods draw text from fixed English strings instead of translation keys, so a resource pack cannot translate it. This mod switches those spots to translation keys and fixes a few related display issues. It adds no blocks, items or recipes.

### Features

**McJtyLib mods (RFTools, XNet and others)**
* GUI labels, buttons and tooltips can be translated.
* Item icons in filter tooltips no longer cover the text.

**Custom Machinery**
* Requirement ranges in JEI (e.g. "Greater than 450.0") can be translated.
* Structure lists show which mod each block comes from, e.g. `Casing (Mekanism)`.

**Refined Types**
* Resource type names (Soul, Source) can be translated.

**Mekanism + JEI**
* Fluid and chemical gauges in JEI recipes can be clicked: left-click for recipes, right-click for uses. Before, only the R and U keys worked.

### Languages
* A **Korean** translation is included.
* For another language, add the keys to a resource pack. Without a translation the original English text is shown. The key format is explained on [GitHub](https://github.com/Strawberry-Sushi/mod-ui-fixes-1.21.1#adding-a-language).

### Client and server
* **Client:** required.
* **Server:** not needed. Players without the mod can still join.

### Requirements
* Minecraft 1.21.1, NeoForge 21.1 or newer
* No required dependencies. Each fix applies only when its mod is installed; if a mod is missing or has changed, that fix is skipped.
* Tested with: McJtyLib 1.21-9.0.21, Custom Machinery 0.10.74, Refined Types 1.21.1-0.3.2, Mekanism 1.21.1-10.7.19.85, JEI 19.69.0.456

Newer versions will probably work too.

### License
Copyright (c) 2026 StrawberrySushi_

[LGPL-3.0-only](https://www.gnu.org/licenses/lgpl-3.0.html). You may include this mod in any modpack. If you distribute a modified version, you must publish its source under the same license. Versions up to 1.3.2 were released under MIT.

---

## 한국어

Mod UI Fixes는 NeoForge 1.21.1 모드팩용 작은 클라이언트 모드입니다. 대상 모드를 쓰는 1.21.1 팩이면 어디서든 적용됩니다.

일부 모드는 문구를 번역 키가 아닌 영어 문자열로 직접 표시해서 리소스팩으로는 바꿀 수 없습니다. 이 모드는 그런 곳이 번역 키를 읽도록 바꾸고, 관련된 표시 문제도 몇 가지 고칩니다. 블록, 아이템, 레시피는 추가하지 않습니다.

### 기능

**McJtyLib 기반 모드 (RFTools, XNet 등)**
* GUI 라벨, 버튼, 툴팁을 번역할 수 있습니다.
* 필터 툴팁에서 아이템 아이콘이 글자를 가리지 않습니다.

**Custom Machinery**
* JEI의 레시피 조건 범위(예: "Greater than 450.0")를 번역할 수 있습니다.
* 구조물 목록에 블록마다 추가한 모드 이름이 나옵니다. 예: `Casing (Mekanism)`

**Refined Types**
* 자원 종류 이름(Soul, Source)을 번역할 수 있습니다.

**Mekanism + JEI**
* JEI 레시피의 유체·화학물질 게이지를 클릭할 수 있습니다. 왼쪽 클릭은 레시피, 오른쪽 클릭은 용도입니다. 전에는 R, U 키만 통했습니다.

### 언어
* **한국어** 번역이 들어 있습니다.
* 다른 언어는 리소스팩에 키를 추가하면 됩니다. 번역이 없으면 원래 영어가 나옵니다. 키 형식은 [GitHub](https://github.com/Strawberry-Sushi/mod-ui-fixes-1.21.1#adding-a-language)에 있습니다.

### 클라이언트와 서버
* **클라이언트:** 필수입니다.
* **서버:** 필요 없습니다. 모드가 없는 플레이어도 접속할 수 있습니다.

### 요구 사항
* Minecraft 1.21.1, NeoForge 21.1 이상
* 꼭 필요한 선행 모드는 없습니다. 설치된 대상 모드에만 적용되며, 모드가 없거나 바뀌었으면 그 수정만 건너뜁니다.
* 테스트한 버전: McJtyLib 1.21-9.0.21, Custom Machinery 0.10.74, Refined Types 1.21.1-0.3.2, Mekanism 1.21.1-10.7.19.85, JEI 19.69.0.456

더 새 버전에서도 대부분 동작할 것입니다.

### 라이선스
Copyright (c) 2026 StrawberrySushi_

[LGPL-3.0-only](https://www.gnu.org/licenses/lgpl-3.0.html). 모드팩에 자유롭게 넣을 수 있습니다. 수정한 버전을 배포할 때는 같은 라이선스로 소스를 공개해야 합니다. 1.3.2까지는 MIT로 배포했습니다.

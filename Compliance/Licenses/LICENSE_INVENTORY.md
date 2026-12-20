# Rejestr zależności i obowiązków licencyjnych

Last reviewed: 2026-10-06  
Project version: v2026.10.05_06_v01_2a372d7 (bundleVersion: 1.0; Android versionCode: 11)  
Unity version: 6000.3.25f1 (e1dba0a9aba4)  
Document status: Requires Review

Zakres: **65 wpisów UPM + 61 wystąpień third-party w pakietach + 179 wystąpień w Player notices + 1 dodatkowa zależność Gradle + 7 pozycji toolchain/runtime**. Nie sumować jako liczby unikalnych bibliotek: np. Clipper występuje w kilku źródłach i platformach.

`OK` = rozstrzygnięte dla wskazanego zakresu; `REQUIRES_NOTICE` = znane obowiązki notices; `REQUIRES_REVIEW` = nierozstrzygnięta licencja, wersja, zakres lub runtime; `BLOCKING` = zakaz uznania wydania za gotowe. Przyznanie komercyjnego użycia w tabeli nie potwierdza posiadania praw przez wydawcę. Nie stwierdzono GPL/AGPL/LGPL w przejrzanych UPM notices/Player zestawieniach; GPL JDK z wyjątkiem dotyczy narzędzia budowania. Nie jest to dowód braku takich licencji w każdym future buildzie.

Dokument nie jest licencją kodu gry. UCL/UPL nie oznaczają MIT. Odrębne kontrakty, source provenance i prawa autora pozostają do rozstrzygnięcia.

### Uzupełnienie 22.10.2026 — szablon Universal 2D

To dodatkowe ustalenie pochodzenia istniejących plików, nie dodanie nowego pakietu do manifestu ani ponowne przeliczenie inventory z 6.10. `com.unity.template.universal-2d` 6.1.6, copyright © 2021 Unity Technologies, pochodzi z archiwum ProjectTemplates w instalacji Unity 6000.3.25f1. Cztery pliki są identyczne bajtowo, w tym miniatura osadzona w scenetemplate. [Porównanie i SHA-256](../Evidence/asset-provenance-20261022.json), [dokładna deklaracja licencyjna dostawcy](Other/Unity_2D_template_LICENSE.txt).

Licencja: Unity Companion License dla projektów zależnych od Unity. Użycie/modyfikacja/dystrybucja w tym zakresie warunkowo dozwolone; zachować copyright/UCL i odrębne third-party notices, jeśli występują. Ważna licencja i właściwy plan Unity nadal do potwierdzenia przez właściciela. **REQUIRES_NOTICE / REQUIRES_REVIEW** dla finalnego zakresu i planu. Nie przypisano właścicielowi gry autorstwa plików Unity. Pozostałe zmodyfikowane pliki nie są objęte twierdzeniem o identyczności.

### UPM-01 — com.unity.2d.animation

- Wersja: `13.0.6`. Autor/właściciel: com.unity.2d.animation copyright © 2023 Unity Technologies ApS; .
- Lokalizacja: `Library/PackageCache/com.unity.2d.animation@cd6c3841e39a`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Companion License; SPDX: `LicenseRef-Unity-Companion`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source registry. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Własny LICENSE sprawdzony lokalnie. Osobne wpisy third-party: 3. Eigen/libigl: MPL, ustalić dystrybucję źródeł lub udokumentować brak w playerze; Eigen notice nie wskazuje właściciela.

### UPM-02 — com.unity.2d.aseprite

- Wersja: `3.0.2`. Autor/właściciel: com.unity.2d.aseprite copyright © 2025 Unity Technologies ApS; .
- Lokalizacja: `Library/PackageCache/com.unity.2d.aseprite@20edb5643ab5`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Companion License; SPDX: `LicenseRef-Unity-Companion`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source registry. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Własny LICENSE sprawdzony lokalnie. Osobne wpisy third-party: 0. 

### UPM-03 — com.unity.2d.common

- Wersja: `12.0.4`. Autor/właściciel: com.unity.2d.common copyright © 2020 Unity Technologies ApS; .
- Lokalizacja: `Library/PackageCache/com.unity.2d.common@3e42aeccb30d`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Companion License; SPDX: `LicenseRef-Unity-Companion`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 1, source registry. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Własny LICENSE sprawdzony lokalnie. Osobne wpisy third-party: 1. 

### UPM-04 — com.unity.2d.psdimporter

- Wersja: `12.0.2`. Autor/właściciel: com.unity.2d.psdimporter copyright © 2020 Unity Technologies ApS; .
- Lokalizacja: `Library/PackageCache/com.unity.2d.psdimporter@f207d91d598d`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Companion License; SPDX: `LicenseRef-Unity-Companion`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source registry. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Własny LICENSE sprawdzony lokalnie. Osobne wpisy third-party: 2. 

### UPM-05 — com.unity.2d.sprite

- Wersja: `1.0.0`. Autor/właściciel: com.unity.2d.sprite copyright © 2019 Unity Technologies; .
- Lokalizacja: `Library/PackageCache/com.unity.2d.sprite@5b922524bd83`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Package Distribution License; SPDX: `LicenseRef-Unity-Package-Distribution`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source builtin. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Własny LICENSE sprawdzony lokalnie. Osobne wpisy third-party: 0. 

### UPM-06 — com.unity.2d.spriteshape

- Wersja: `13.0.0`. Autor/właściciel: com.unity.2d.spriteshape copyright © 2020 Unity Technologies ApS; .
- Lokalizacja: `Library/PackageCache/com.unity.2d.spriteshape@0738bab11647`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Companion License; SPDX: `LicenseRef-Unity-Companion`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source registry. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Własny LICENSE sprawdzony lokalnie. Osobne wpisy third-party: 1. 

### UPM-07 — com.unity.2d.tilemap.extras

- Wersja: `6.0.3`. Autor/właściciel: 2D Tilemap Extras copyright © 2020 Unity Technologies ApS; .
- Lokalizacja: `Library/PackageCache/com.unity.2d.tilemap.extras@58739e072909`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Companion License; SPDX: `LicenseRef-Unity-Companion`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source registry. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Własny LICENSE sprawdzony lokalnie. Osobne wpisy third-party: 15. 

### UPM-08 — com.unity.2d.tilemap

- Wersja: `1.0.0`. Autor/właściciel: com.unity.2d.tilemap copyright © 2019 Unity Technologies ApS; .
- Lokalizacja: `Library/PackageCache/com.unity.2d.tilemap@f666889fd587`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Package Distribution License; SPDX: `LicenseRef-Unity-Package-Distribution`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source builtin. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Własny LICENSE sprawdzony lokalnie. Osobne wpisy third-party: 1. 

### UPM-09 — com.unity.2d.tooling

- Wersja: `1.0.4`. Autor/właściciel: com.unity.2d.tooling copyright © 2025 Unity Technologies SF; .
- Lokalizacja: `Library/PackageCache/com.unity.2d.tooling@04422e023209`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Terms of Service; SPDX: `LicenseRef-Unity-Terms`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: N/D — narzędzie Editor/test; Windows: N/D — narzędzie Editor/test; WebGL: N/D — narzędzie Editor/test. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source registry. Narzędzie edytora/testów; nie deklarowano obecności w playerze. Własny LICENSE sprawdzony lokalnie. Osobne wpisy third-party: 0. 

### UPM-10 — com.unity.burst

- Wersja: `1.8.30`. Autor/właściciel: Burst copyright © 2022 Unity Technologies; Source code of the package is licensed under the Unity Companion License (see https://unity3d.com/legal/licenses/unity_companion_license); otherwise licensed under the Unity Package Distribution License (see https://unity3d.com/legal/licenses/Unity_Package_Distribution_License )..
- Lokalizacja: `Library/PackageCache/com.unity.burst@2f3d916873ea`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Companion License; SPDX: `LicenseRef-Unity-Companion`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 2, source registry. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Własny LICENSE sprawdzony lokalnie. Osobne wpisy third-party: 10. 

### UPM-11 — com.unity.collab-proxy

- Wersja: `2.13.6`. Autor/właściciel: Unity Version Control copyright © 2025 Unity Technologies; .
- Lokalizacja: `Library/PackageCache/com.unity.collab-proxy@4628d2ba6ea4`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Package Distribution License; SPDX: `LicenseRef-Unity-Package-Distribution`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: N/D — narzędzie Editor/test; Windows: N/D — narzędzie Editor/test; WebGL: N/D — narzędzie Editor/test. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source registry. Narzędzie edytora/testów; nie deklarowano obecności w playerze. Własny LICENSE sprawdzony lokalnie. Osobne wpisy third-party: 5. 

### UPM-12 — com.unity.collections

- Wersja: `2.6.8`. Autor/właściciel: com.unity.collections copyright © 2024 Unity Technologies; .
- Lokalizacja: `Library/PackageCache/com.unity.collections@84e8eb3fc12e`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Companion License; SPDX: `LicenseRef-Unity-Companion`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 1, source registry. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Własny LICENSE sprawdzony lokalnie. Osobne wpisy third-party: 0. 

### UPM-13 — com.unity.ext.nunit

- Wersja: `2.0.5`. Autor/właściciel: Custom Nunit copyright © 2019 Unity Technologies; .
- Lokalizacja: `Library/PackageCache/com.unity.ext.nunit@d8c07649098d`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Package Distribution License; SPDX: `LicenseRef-Unity-Package-Distribution`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: N/D — narzędzie Editor/test; Windows: N/D — narzędzie Editor/test; WebGL: N/D — narzędzie Editor/test. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 1, source builtin. Narzędzie edytora/testów; nie deklarowano obecności w playerze. Własny LICENSE sprawdzony lokalnie. Osobne wpisy third-party: 1. 

### UPM-14 — com.unity.ide.rider

- Wersja: `3.0.40`. Autor/właściciel: JetBrains Rider Editor copyright © 2025 Unity Technologies; .
- Lokalizacja: `Library/PackageCache/com.unity.ide.rider@e4950c6d131b`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: N/D — narzędzie Editor/test; Windows: N/D — narzędzie Editor/test; WebGL: N/D — narzędzie Editor/test. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Lock depth 0, source registry. Narzędzie edytora/testów; nie deklarowano obecności w playerze. Własny LICENSE sprawdzony lokalnie. Osobne wpisy third-party: 0. 

### UPM-15 — com.unity.ide.visualstudio

- Wersja: `2.0.26`. Autor/właściciel: Visual Studio Editor copyright © 2019 Unity Technologies; Visual Studio Editor copyright © 2019 Microsoft Corporation. All rights reserved..
- Lokalizacja: `Library/PackageCache/com.unity.ide.visualstudio@a99d56dec63f`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: N/D — narzędzie Editor/test; Windows: N/D — narzędzie Editor/test; WebGL: N/D — narzędzie Editor/test. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Lock depth 0, source registry. Narzędzie edytora/testów; nie deklarowano obecności w playerze. Własny LICENSE sprawdzony lokalnie. Osobne wpisy third-party: 2. 

### UPM-16 — com.unity.inputsystem

- Wersja: `1.20.0`. Autor/właściciel: com.unity.inputsystem copyright © 2024 Unity Technologies; .
- Lokalizacja: `Library/PackageCache/com.unity.inputsystem@7a4e1a2a8194`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Companion License; SPDX: `LicenseRef-Unity-Companion`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source registry. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Własny LICENSE sprawdzony lokalnie. Osobne wpisy third-party: 0. 

### UPM-17 — com.unity.mathematics

- Wersja: `1.3.3`. Autor/właściciel: com.unity.mathematics copyright © 2023 Unity Technologies ApS; .
- Lokalizacja: `Library/PackageCache/com.unity.mathematics@19a9377c4ffa`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Companion License; SPDX: `LicenseRef-Unity-Companion`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 1, source registry. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Własny LICENSE sprawdzony lokalnie. Osobne wpisy third-party: 0. 

### UPM-18 — com.unity.modules.accessibility

- Wersja: `1.0.0`. Autor/właściciel: Unity Technologies (wbudowany moduł).
- Lokalizacja: `Library/PackageCache/com.unity.modules.accessibility`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Editor Software Terms (moduł silnika; brak odrębnego LICENSE); SPDX: `LicenseRef-Unity-Engine`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source builtin. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Terms silnika do potwierdzenia przez właściciela. Osobne wpisy third-party: 0. 

### UPM-19 — com.unity.modules.adaptiveperformance

- Wersja: `1.0.0`. Autor/właściciel: Unity Technologies (wbudowany moduł).
- Lokalizacja: `Library/PackageCache/com.unity.modules.adaptiveperformance`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Editor Software Terms (moduł silnika; brak odrębnego LICENSE); SPDX: `LicenseRef-Unity-Engine`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source builtin. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Terms silnika do potwierdzenia przez właściciela. Osobne wpisy third-party: 0. 

### UPM-20 — com.unity.modules.ai

- Wersja: `1.0.0`. Autor/właściciel: Unity Technologies (wbudowany moduł).
- Lokalizacja: `Library/PackageCache/com.unity.modules.ai`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Editor Software Terms (moduł silnika; brak odrębnego LICENSE); SPDX: `LicenseRef-Unity-Engine`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source builtin. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Terms silnika do potwierdzenia przez właściciela. Osobne wpisy third-party: 0. 

### UPM-21 — com.unity.modules.androidjni

- Wersja: `1.0.0`. Autor/właściciel: Unity Technologies (wbudowany moduł).
- Lokalizacja: `Library/PackageCache/com.unity.modules.androidjni`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Editor Software Terms (moduł silnika; brak odrębnego LICENSE); SPDX: `LicenseRef-Unity-Engine`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source builtin. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Terms silnika do potwierdzenia przez właściciela. Osobne wpisy third-party: 0. 

### UPM-22 — com.unity.modules.animation

- Wersja: `1.0.0`. Autor/właściciel: Unity Technologies (wbudowany moduł).
- Lokalizacja: `Library/PackageCache/com.unity.modules.animation`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Editor Software Terms (moduł silnika; brak odrębnego LICENSE); SPDX: `LicenseRef-Unity-Engine`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source builtin. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Terms silnika do potwierdzenia przez właściciela. Osobne wpisy third-party: 0. 

### UPM-23 — com.unity.modules.assetbundle

- Wersja: `1.0.0`. Autor/właściciel: Unity Technologies (wbudowany moduł).
- Lokalizacja: `Library/PackageCache/com.unity.modules.assetbundle`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Editor Software Terms (moduł silnika; brak odrębnego LICENSE); SPDX: `LicenseRef-Unity-Engine`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source builtin. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Terms silnika do potwierdzenia przez właściciela. Osobne wpisy third-party: 0. 

### UPM-24 — com.unity.modules.audio

- Wersja: `1.0.0`. Autor/właściciel: Unity Technologies (wbudowany moduł).
- Lokalizacja: `Library/PackageCache/com.unity.modules.audio`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Editor Software Terms (moduł silnika; brak odrębnego LICENSE); SPDX: `LicenseRef-Unity-Engine`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source builtin. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Terms silnika do potwierdzenia przez właściciela. Osobne wpisy third-party: 0. 

### UPM-25 — com.unity.modules.cloth

- Wersja: `1.0.0`. Autor/właściciel: Unity Technologies (wbudowany moduł).
- Lokalizacja: `Library/PackageCache/com.unity.modules.cloth`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Editor Software Terms (moduł silnika; brak odrębnego LICENSE); SPDX: `LicenseRef-Unity-Engine`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source builtin. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Terms silnika do potwierdzenia przez właściciela. Osobne wpisy third-party: 0. 

### UPM-26 — com.unity.modules.director

- Wersja: `1.0.0`. Autor/właściciel: Unity Technologies (wbudowany moduł).
- Lokalizacja: `Library/PackageCache/com.unity.modules.director`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Editor Software Terms (moduł silnika; brak odrębnego LICENSE); SPDX: `LicenseRef-Unity-Engine`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source builtin. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Terms silnika do potwierdzenia przez właściciela. Osobne wpisy third-party: 0. 

### UPM-27 — com.unity.modules.hierarchycore

- Wersja: `1.0.0`. Autor/właściciel: Unity Technologies (wbudowany moduł).
- Lokalizacja: `Library/PackageCache/com.unity.modules.hierarchycore`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Editor Software Terms (moduł silnika; brak odrębnego LICENSE); SPDX: `LicenseRef-Unity-Engine`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 1, source builtin. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Terms silnika do potwierdzenia przez właściciela. Osobne wpisy third-party: 0. 

### UPM-28 — com.unity.modules.imageconversion

- Wersja: `1.0.0`. Autor/właściciel: Unity Technologies (wbudowany moduł).
- Lokalizacja: `Library/PackageCache/com.unity.modules.imageconversion`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Editor Software Terms (moduł silnika; brak odrębnego LICENSE); SPDX: `LicenseRef-Unity-Engine`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source builtin. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Terms silnika do potwierdzenia przez właściciela. Osobne wpisy third-party: 0. 

### UPM-29 — com.unity.modules.imgui

- Wersja: `1.0.0`. Autor/właściciel: Unity Technologies (wbudowany moduł).
- Lokalizacja: `Library/PackageCache/com.unity.modules.imgui`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Editor Software Terms (moduł silnika; brak odrębnego LICENSE); SPDX: `LicenseRef-Unity-Engine`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source builtin. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Terms silnika do potwierdzenia przez właściciela. Osobne wpisy third-party: 0. 

### UPM-30 — com.unity.modules.jsonserialize

- Wersja: `1.0.0`. Autor/właściciel: Unity Technologies (wbudowany moduł).
- Lokalizacja: `Library/PackageCache/com.unity.modules.jsonserialize`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Editor Software Terms (moduł silnika; brak odrębnego LICENSE); SPDX: `LicenseRef-Unity-Engine`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source builtin. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Terms silnika do potwierdzenia przez właściciela. Osobne wpisy third-party: 0. 

### UPM-31 — com.unity.modules.particlesystem

- Wersja: `1.0.0`. Autor/właściciel: Unity Technologies (wbudowany moduł).
- Lokalizacja: `Library/PackageCache/com.unity.modules.particlesystem`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Editor Software Terms (moduł silnika; brak odrębnego LICENSE); SPDX: `LicenseRef-Unity-Engine`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source builtin. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Terms silnika do potwierdzenia przez właściciela. Osobne wpisy third-party: 0. 

### UPM-32 — com.unity.modules.physics

- Wersja: `1.0.0`. Autor/właściciel: Unity Technologies (wbudowany moduł).
- Lokalizacja: `Library/PackageCache/com.unity.modules.physics`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Editor Software Terms (moduł silnika; brak odrębnego LICENSE); SPDX: `LicenseRef-Unity-Engine`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source builtin. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Terms silnika do potwierdzenia przez właściciela. Osobne wpisy third-party: 0. 

### UPM-33 — com.unity.modules.physics2d

- Wersja: `1.0.0`. Autor/właściciel: Unity Technologies (wbudowany moduł).
- Lokalizacja: `Library/PackageCache/com.unity.modules.physics2d`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Editor Software Terms (moduł silnika; brak odrębnego LICENSE); SPDX: `LicenseRef-Unity-Engine`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source builtin. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Terms silnika do potwierdzenia przez właściciela. Osobne wpisy third-party: 0. 

### UPM-34 — com.unity.modules.screencapture

- Wersja: `1.0.0`. Autor/właściciel: Unity Technologies (wbudowany moduł).
- Lokalizacja: `Library/PackageCache/com.unity.modules.screencapture`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Editor Software Terms (moduł silnika; brak odrębnego LICENSE); SPDX: `LicenseRef-Unity-Engine`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source builtin. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Terms silnika do potwierdzenia przez właściciela. Osobne wpisy third-party: 0. 

### UPM-35 — com.unity.modules.subsystems

- Wersja: `1.0.0`. Autor/właściciel: Unity Technologies (wbudowany moduł).
- Lokalizacja: `Library/PackageCache/com.unity.modules.subsystems`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Editor Software Terms (moduł silnika; brak odrębnego LICENSE); SPDX: `LicenseRef-Unity-Engine`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 1, source builtin. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Terms silnika do potwierdzenia przez właściciela. Osobne wpisy third-party: 0. 

### UPM-36 — com.unity.modules.terrain

- Wersja: `1.0.0`. Autor/właściciel: Unity Technologies (wbudowany moduł).
- Lokalizacja: `Library/PackageCache/com.unity.modules.terrain`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Editor Software Terms (moduł silnika; brak odrębnego LICENSE); SPDX: `LicenseRef-Unity-Engine`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source builtin. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Terms silnika do potwierdzenia przez właściciela. Osobne wpisy third-party: 0. 

### UPM-37 — com.unity.modules.terrainphysics

- Wersja: `1.0.0`. Autor/właściciel: Unity Technologies (wbudowany moduł).
- Lokalizacja: `Library/PackageCache/com.unity.modules.terrainphysics`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Editor Software Terms (moduł silnika; brak odrębnego LICENSE); SPDX: `LicenseRef-Unity-Engine`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source builtin. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Terms silnika do potwierdzenia przez właściciela. Osobne wpisy third-party: 0. 

### UPM-38 — com.unity.modules.tilemap

- Wersja: `1.0.0`. Autor/właściciel: Unity Technologies (wbudowany moduł).
- Lokalizacja: `Library/PackageCache/com.unity.modules.tilemap`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Editor Software Terms (moduł silnika; brak odrębnego LICENSE); SPDX: `LicenseRef-Unity-Engine`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source builtin. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Terms silnika do potwierdzenia przez właściciela. Osobne wpisy third-party: 0. 

### UPM-39 — com.unity.modules.ui

- Wersja: `1.0.0`. Autor/właściciel: Unity Technologies (wbudowany moduł).
- Lokalizacja: `Library/PackageCache/com.unity.modules.ui`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Editor Software Terms (moduł silnika; brak odrębnego LICENSE); SPDX: `LicenseRef-Unity-Engine`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source builtin. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Terms silnika do potwierdzenia przez właściciela. Osobne wpisy third-party: 0. 

### UPM-40 — com.unity.modules.uielements

- Wersja: `1.0.0`. Autor/właściciel: Unity Technologies (wbudowany moduł).
- Lokalizacja: `Library/PackageCache/com.unity.modules.uielements`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Editor Software Terms (moduł silnika; brak odrębnego LICENSE); SPDX: `LicenseRef-Unity-Engine`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source builtin. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Terms silnika do potwierdzenia przez właściciela. Osobne wpisy third-party: 0. 

### UPM-41 — com.unity.modules.umbra

- Wersja: `1.0.0`. Autor/właściciel: Unity Technologies (wbudowany moduł).
- Lokalizacja: `Library/PackageCache/com.unity.modules.umbra`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Editor Software Terms (moduł silnika; brak odrębnego LICENSE); SPDX: `LicenseRef-Unity-Engine`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source builtin. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Terms silnika do potwierdzenia przez właściciela. Osobne wpisy third-party: 0. 

### UPM-42 — com.unity.modules.unityanalytics

- Wersja: `1.0.0`. Autor/właściciel: Unity Technologies (wbudowany moduł).
- Lokalizacja: `Library/PackageCache/com.unity.modules.unityanalytics`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Editor Software Terms (moduł silnika; brak odrębnego LICENSE); SPDX: `LicenseRef-Unity-Engine`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source builtin. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Terms silnika do potwierdzenia przez właściciela. Osobne wpisy third-party: 0. 

### UPM-43 — com.unity.modules.unitywebrequest

- Wersja: `1.0.0`. Autor/właściciel: Unity Technologies (wbudowany moduł).
- Lokalizacja: `Library/PackageCache/com.unity.modules.unitywebrequest`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Editor Software Terms (moduł silnika; brak odrębnego LICENSE); SPDX: `LicenseRef-Unity-Engine`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source builtin. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Terms silnika do potwierdzenia przez właściciela. Osobne wpisy third-party: 0. 

### UPM-44 — com.unity.modules.unitywebrequestassetbundle

- Wersja: `1.0.0`. Autor/właściciel: Unity Technologies (wbudowany moduł).
- Lokalizacja: `Library/PackageCache/com.unity.modules.unitywebrequestassetbundle`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Editor Software Terms (moduł silnika; brak odrębnego LICENSE); SPDX: `LicenseRef-Unity-Engine`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source builtin. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Terms silnika do potwierdzenia przez właściciela. Osobne wpisy third-party: 0. 

### UPM-45 — com.unity.modules.unitywebrequestaudio

- Wersja: `1.0.0`. Autor/właściciel: Unity Technologies (wbudowany moduł).
- Lokalizacja: `Library/PackageCache/com.unity.modules.unitywebrequestaudio`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Editor Software Terms (moduł silnika; brak odrębnego LICENSE); SPDX: `LicenseRef-Unity-Engine`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source builtin. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Terms silnika do potwierdzenia przez właściciela. Osobne wpisy third-party: 0. 

### UPM-46 — com.unity.modules.unitywebrequesttexture

- Wersja: `1.0.0`. Autor/właściciel: Unity Technologies (wbudowany moduł).
- Lokalizacja: `Library/PackageCache/com.unity.modules.unitywebrequesttexture`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Editor Software Terms (moduł silnika; brak odrębnego LICENSE); SPDX: `LicenseRef-Unity-Engine`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source builtin. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Terms silnika do potwierdzenia przez właściciela. Osobne wpisy third-party: 0. 

### UPM-47 — com.unity.modules.unitywebrequestwww

- Wersja: `1.0.0`. Autor/właściciel: Unity Technologies (wbudowany moduł).
- Lokalizacja: `Library/PackageCache/com.unity.modules.unitywebrequestwww`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Editor Software Terms (moduł silnika; brak odrębnego LICENSE); SPDX: `LicenseRef-Unity-Engine`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source builtin. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Terms silnika do potwierdzenia przez właściciela. Osobne wpisy third-party: 0. 

### UPM-48 — com.unity.modules.vectorgraphics

- Wersja: `1.0.0`. Autor/właściciel: Unity Technologies (wbudowany moduł).
- Lokalizacja: `Library/PackageCache/com.unity.modules.vectorgraphics`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Editor Software Terms (moduł silnika; brak odrębnego LICENSE); SPDX: `LicenseRef-Unity-Engine`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source builtin. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Terms silnika do potwierdzenia przez właściciela. Osobne wpisy third-party: 0. 

### UPM-49 — com.unity.modules.vehicles

- Wersja: `1.0.0`. Autor/właściciel: Unity Technologies (wbudowany moduł).
- Lokalizacja: `Library/PackageCache/com.unity.modules.vehicles`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Editor Software Terms (moduł silnika; brak odrębnego LICENSE); SPDX: `LicenseRef-Unity-Engine`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source builtin. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Terms silnika do potwierdzenia przez właściciela. Osobne wpisy third-party: 0. 

### UPM-50 — com.unity.modules.video

- Wersja: `1.0.0`. Autor/właściciel: Unity Technologies (wbudowany moduł).
- Lokalizacja: `Library/PackageCache/com.unity.modules.video`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Editor Software Terms (moduł silnika; brak odrębnego LICENSE); SPDX: `LicenseRef-Unity-Engine`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source builtin. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Terms silnika do potwierdzenia przez właściciela. Osobne wpisy third-party: 0. 

### UPM-51 — com.unity.modules.vr

- Wersja: `1.0.0`. Autor/właściciel: Unity Technologies (wbudowany moduł).
- Lokalizacja: `Library/PackageCache/com.unity.modules.vr`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Editor Software Terms (moduł silnika; brak odrębnego LICENSE); SPDX: `LicenseRef-Unity-Engine`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source builtin. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Terms silnika do potwierdzenia przez właściciela. Osobne wpisy third-party: 0. 

### UPM-52 — com.unity.modules.wind

- Wersja: `1.0.0`. Autor/właściciel: Unity Technologies (wbudowany moduł).
- Lokalizacja: `Library/PackageCache/com.unity.modules.wind`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Editor Software Terms (moduł silnika; brak odrębnego LICENSE); SPDX: `LicenseRef-Unity-Engine`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source builtin. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Terms silnika do potwierdzenia przez właściciela. Osobne wpisy third-party: 0. 

### UPM-53 — com.unity.modules.xr

- Wersja: `1.0.0`. Autor/właściciel: Unity Technologies (wbudowany moduł).
- Lokalizacja: `Library/PackageCache/com.unity.modules.xr`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Editor Software Terms (moduł silnika; brak odrębnego LICENSE); SPDX: `LicenseRef-Unity-Engine`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source builtin. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Terms silnika do potwierdzenia przez właściciela. Osobne wpisy third-party: 0. 

### UPM-54 — com.unity.multiplayer.center

- Wersja: `1.0.1`. Autor/właściciel: com.unity.multiplayer.center copyright © 2023 Unity Technologies; .
- Lokalizacja: `Library/PackageCache/com.unity.multiplayer.center@f01f4ba8d00a`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Package Distribution License; SPDX: `LicenseRef-Unity-Package-Distribution`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: N/D — narzędzie Editor/test; Windows: N/D — narzędzie Editor/test; WebGL: N/D — narzędzie Editor/test. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source builtin. Narzędzie edytora/testów; nie deklarowano obecności w playerze. Własny LICENSE sprawdzony lokalnie. Osobne wpisy third-party: 0. 

### UPM-55 — com.unity.nuget.mono-cecil

- Wersja: `1.11.6`. Autor/właściciel: com.unity.nuget.mono-cecil copyright © 2020 Unity Technologies ApS; .
- Lokalizacja: `Library/PackageCache/com.unity.nuget.mono-cecil@ecb9724e46ff`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Companion License; SPDX: `LicenseRef-Unity-Companion`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 2, source registry. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Własny LICENSE sprawdzony lokalnie. Osobne wpisy third-party: 1. 

### UPM-56 — com.unity.render-pipelines.core

- Wersja: `17.3.0`. Autor/właściciel: com.unity.render-pipelines.core copyright © 2020 Unity Technologies ApS; .
- Lokalizacja: `Library/PackageCache/com.unity.render-pipelines.core@3f80e92e91c2`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Companion License; SPDX: `LicenseRef-Unity-Companion`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 1, source builtin. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Własny LICENSE sprawdzony lokalnie. Osobne wpisy third-party: 3. 

### UPM-57 — com.unity.render-pipelines.universal-config

- Wersja: `17.0.3`. Autor/właściciel: com.unity.render-pipelines.universal-config copyright © 2020 Unity Technologies ApS; .
- Lokalizacja: `Library/PackageCache/com.unity.render-pipelines.universal-config@8dc1aab4af1d`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Companion License; SPDX: `LicenseRef-Unity-Companion`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 1, source builtin. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Własny LICENSE sprawdzony lokalnie. Osobne wpisy third-party: 0. 

### UPM-58 — com.unity.render-pipelines.universal

- Wersja: `17.3.0`. Autor/właściciel: com.unity.render-pipelines.universal copyright © 2020 Unity Technologies ApS; .
- Lokalizacja: `Library/PackageCache/com.unity.render-pipelines.universal@a0dd9d2bd983`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Companion License; SPDX: `LicenseRef-Unity-Companion`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source builtin. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Własny LICENSE sprawdzony lokalnie. Osobne wpisy third-party: 1. 

### UPM-59 — com.unity.searcher

- Wersja: `4.9.5`. Autor/właściciel: **Unity Companion Package License v1.0 ("_License_")**; .
- Lokalizacja: `Library/PackageCache/com.unity.searcher@a463122f2c00`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Terms of Service; SPDX: `LicenseRef-Unity-Terms`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 2, source registry. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Własny LICENSE sprawdzony lokalnie. Osobne wpisy third-party: 0. 

### UPM-60 — com.unity.shadergraph

- Wersja: `17.3.0`. Autor/właściciel: com.unity.shadergraph copyright © 2020 Unity Technologies ApS; .
- Lokalizacja: `Library/PackageCache/com.unity.shadergraph@2fa139ee8b62`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Companion License; SPDX: `LicenseRef-Unity-Companion`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 1, source builtin. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Własny LICENSE sprawdzony lokalnie. Osobne wpisy third-party: 0. 

### UPM-61 — com.unity.test-framework.performance

- Wersja: `3.5.0`. Autor/właściciel: com.unity.test-framework.performance copyright © 2020 Unity Technologies ApS; .
- Lokalizacja: `Library/PackageCache/com.unity.test-framework.performance@8b56083ec0f0`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Companion License; SPDX: `LicenseRef-Unity-Companion`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: N/D — narzędzie Editor/test; Windows: N/D — narzędzie Editor/test; WebGL: N/D — narzędzie Editor/test. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 2, source registry. Narzędzie edytora/testów; nie deklarowano obecności w playerze. Własny LICENSE sprawdzony lokalnie. Osobne wpisy third-party: 1. 

### UPM-62 — com.unity.test-framework

- Wersja: `1.6.0`. Autor/właściciel: Test Framework copyright © 2024 Unity Technologies ApS; .
- Lokalizacja: `Library/PackageCache/com.unity.test-framework@bd7f943e9647`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Companion License; SPDX: `LicenseRef-Unity-Companion`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: N/D — narzędzie Editor/test; Windows: N/D — narzędzie Editor/test; WebGL: N/D — narzędzie Editor/test. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source builtin. Narzędzie edytora/testów; nie deklarowano obecności w playerze. Własny LICENSE sprawdzony lokalnie. Osobne wpisy third-party: 0. 

### UPM-63 — com.unity.timeline

- Wersja: `1.8.13`. Autor/właściciel: Timeline copyright © 2023 Unity Technologies; .
- Lokalizacja: `Library/PackageCache/com.unity.timeline@3a22918286f5`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Companion License; SPDX: `LicenseRef-Unity-Companion`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source registry. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Własny LICENSE sprawdzony lokalnie. Osobne wpisy third-party: 0. 

### UPM-64 — com.unity.ugui

- Wersja: `2.0.0`. Autor/właściciel: uGUI Copyright © 2015-2020 Unity Technologies ApS ("**_Unity_**"); .
- Lokalizacja: `Library/PackageCache/com.unity.ugui@f3ea87521141`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Companion License; SPDX: `LicenseRef-Unity-Companion`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source builtin. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Własny LICENSE sprawdzony lokalnie. Osobne wpisy third-party: 0. 

### UPM-65 — com.unity.visualscripting

- Wersja: `1.9.12`. Autor/właściciel: com.unity.visualscripting copyright © 2020 Unity Technologies; .
- Lokalizacja: `Library/PackageCache/com.unity.visualscripting@4edfcc09512f`. Źródło: [Unity Package Manager](https://packages.unity.com); `Packages/packages-lock.json`.
- Licencja: Unity Package Distribution License; SPDX: `LicenseRef-Unity-Package-Distribution`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: TAK warunkowo w grze Unity; Windows: TAK warunkowo w grze Unity; WebGL: TAK warunkowo w grze Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Lock depth 0, source registry. Obecność w finalnym buildzie wymaga Build Report; pakiet nie oznacza automatycznie transmisji. Własny LICENSE sprawdzony lokalnie. Osobne wpisy third-party: 14. Iconmonstr bespoke i FatCow CC-BY: nie przenosić ikon edytora do gry bez osobnej oceny.

### NESTED-01 — Clipper

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright (c) 2010-2014 Angus Johnson.
- Lokalizacja: `Library/PackageCache/com.unity.2d.animation@cd6c3841e39a/Third Party Notices.md`. Źródło: [http://www.angusj.com/delphi/clipper.php](http://www.angusj.com/delphi/clipper.php).
- Licencja: Boost Software License - Version 1.0 - August 17th, 2003; SPDX: `BSL-1.0`. Komercyjna dystrybucja: TAK.
- Attribution: dla source TAK; binary według wyjątków. Pełny tekst: dla source TAK; binary według wyjątków. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: zachować oryginalne notices; oznaczyć zmienione źródła gdy wymagane.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.2d.animation-1-Clipper.txt)

### NESTED-02 — Eigen

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright owner unknown.
- Lokalizacja: `Library/PackageCache/com.unity.2d.animation@cd6c3841e39a/Third Party Notices.md`. Źródło: [http://eigen.tuxfamily.org/](http://eigen.tuxfamily.org/); [https://www.mozilla.org/en-US/MPL/2.0/](https://www.mozilla.org/en-US/MPL/2.0/).
- Licencja: Mozilla Public License Version 2.0; SPDX: `MPL-2.0`. Komercyjna dystrybucja: TAK.
- Attribution: TAK. Pełny tekst: TAK. Źródła: TAK: covered files, także zmodyfikowane; podać dostęp do źródeł przy dystrybucji executable. Copyleft: TAK: plikowy.
- Ograniczenia redystrybucji: źródła objęte MPL udostępnić na MPL; nie oznacza licencjonowania całej gry MPL.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.2d.animation-2-Eigen.txt)

### NESTED-03 — libigl

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright (c) 2019 Alec Jacobson, Daniele Panozzo, Christian Schüller, Olga Diamanti, Qingnan Zhou, Sebastian Koch, Jeremie Dumas, Amir Vaxman, Nico Pietroni, Stefan Brugger, Kenshi Takayama, Wenzel Jakob, Nikolas De Giorgis, Luigi Rocca, Leonardo Sacht, Kevin Walliman, Olga Sorkine-Hornung, Teseo Schneider, and others..
- Lokalizacja: `Library/PackageCache/com.unity.2d.animation@cd6c3841e39a/Third Party Notices.md`. Źródło: [https://libigl.github.io/](https://libigl.github.io/); [https://www.mozilla.org/en-US/MPL/2.0/](https://www.mozilla.org/en-US/MPL/2.0/).
- Licencja: Mozilla Public License Version 2.0; SPDX: `MPL-2.0`. Komercyjna dystrybucja: TAK.
- Attribution: TAK. Pełny tekst: TAK. Źródła: TAK: covered files, także zmodyfikowane; podać dostęp do źródeł przy dystrybucji executable. Copyleft: TAK: plikowy.
- Ograniczenia redystrybucji: źródła objęte MPL udostępnić na MPL; nie oznacza licencjonowania całej gry MPL.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.2d.animation-3-libigl.txt)

### NESTED-04 — cdt2d

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright (c) 2015 Mikola Lysenko.
- Lokalizacja: `Library/PackageCache/com.unity.2d.common@3e42aeccb30d/Third Party Notices.md`. Źródło: [https://github.com/mikolalysenko/cdt2d](https://github.com/mikolalysenko/cdt2d).
- Licencja: The MIT License; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.2d.common-1-cdt2d.txt)

### NESTED-05 — Photoshop PSD FileType Plugin for Paint.NET

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright (c) 2006-2007 Frank Blumenberg; Copyright (c) 2010-2016 Tao Yue.
- Lokalizacja: `Library/PackageCache/com.unity.2d.psdimporter@f207d91d598d/Third Party Notices.md`. Źródło: [https://www.psdplugin.com/](https://www.psdplugin.com/).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.2d.psdimporter-1-Photoshop-PSD-FileType-Plugin-for-Paint.NET.txt)

### NESTED-06 — Yet Another PSD Parser

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright (c) 2006, Jonas Beckeman.
- Lokalizacja: `Library/PackageCache/com.unity.2d.psdimporter@f207d91d598d/Third Party Notices.md`. Źródło: [http://www.codeproject.com/KB/graphics/PSDParser.aspx](http://www.codeproject.com/KB/graphics/PSDParser.aspx).
- Licencja: BSD; SPDX: `LicenseRef-BSD-See-Notice`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.2d.psdimporter-2-Yet-Another-PSD-Parser.txt)

### NESTED-07 — LibTessDotNet

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright (C) 2011 Silicon Graphics, Inc..
- Lokalizacja: `Library/PackageCache/com.unity.2d.spriteshape@0738bab11647/Third Party Notices.md`. Źródło: [https://github.com/speps/LibTessDotNet](https://github.com/speps/LibTessDotNet); [http://oss.sgi.com/projects/FreeB/](http://oss.sgi.com/projects/FreeB/).
- Licencja: SGI FREE SOFTWARE LICENSE B (Version 2.0, Sept. 18, 2008); SPDX: `SGI-B-2.0`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.2d.spriteshape-1-LibTessDotNet.txt)

### NESTED-08 — Line Brush public static IEnumerable GetPointsOnLine(Vector2Int p1, Vector2Int p2)

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright (c) 2020 Eric Woroshow; COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR.
- Lokalizacja: `Library/PackageCache/com.unity.2d.tilemap.extras@58739e072909/Third Party Notices.md`. Źródło: [http://ericw.ca/notes/bresenhams-line-algorithm-in-csharp.html](http://ericw.ca/notes/bresenhams-line-algorithm-in-csharp.html).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.2d.tilemap.extras-1-Line-Brush-public-static-IEnumerable-GetPointsOnLine-Vector2Int-p1-Vector2Int-p2.txt)

### NESTED-09 — Line Brush

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright © 2017 CraigGraff (https://github.com/CraigGraff); COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR.
- Lokalizacja: `Library/PackageCache/com.unity.2d.tilemap.extras@58739e072909/Third Party Notices.md`. Źródło: [https://github.com/CraigGraff](https://github.com/CraigGraff); [https://github.com/Unity-Technologies/2d-extras/pull/6](https://github.com/Unity-Technologies/2d-extras/pull/6).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.2d.tilemap.extras-2-Line-Brush.txt)

### NESTED-10 — Animation Tile

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright © 2017 MahdiMahzouni (https://github.com/MahdiMahzouni); COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR.
- Lokalizacja: `Library/PackageCache/com.unity.2d.tilemap.extras@58739e072909/Third Party Notices.md`. Źródło: [https://github.com/MahdiMahzouni](https://github.com/MahdiMahzouni); [https://github.com/Unity-Technologies/2d-extras/pull/12](https://github.com/Unity-Technologies/2d-extras/pull/12).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.2d.tilemap.extras-3-Animation-Tile.txt)

### NESTED-11 — Coordinate Brush

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright © 2018 nicovain (https://github.com/nicovain); COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR.
- Lokalizacja: `Library/PackageCache/com.unity.2d.tilemap.extras@58739e072909/Third Party Notices.md`. Źródło: [https://github.com/nicovain](https://github.com/nicovain); [https://github.com/Unity-Technologies/2d-extras/pull/20](https://github.com/Unity-Technologies/2d-extras/pull/20).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.2d.tilemap.extras-4-Coordinate-Brush.txt)

### NESTED-12 — Weighted Random Tile

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright © 2018 nicovain (https://github.com/nicovain); COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR.
- Lokalizacja: `Library/PackageCache/com.unity.2d.tilemap.extras@58739e072909/Third Party Notices.md`. Źródło: [https://github.com/nicovain](https://github.com/nicovain); [https://github.com/Unity-Technologies/2d-extras/pull/20](https://github.com/Unity-Technologies/2d-extras/pull/20).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.2d.tilemap.extras-5-Weighted-Random-Tile.txt)

### NESTED-13 — Rule Tile Editor

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright © 2018 DreadBoy (https://github.com/DreadBoy); COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR.
- Lokalizacja: `Library/PackageCache/com.unity.2d.tilemap.extras@58739e072909/Third Party Notices.md`. Źródło: [https://github.com/DreadBoy](https://github.com/DreadBoy); [https://github.com/Unity-Technologies/2d-extras/pull/22](https://github.com/Unity-Technologies/2d-extras/pull/22).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.2d.tilemap.extras-6-Rule-Tile-Editor.txt)

### NESTED-14 — Weighted Random Tile

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright © 2018 distantcam (https://github.com/distantcam); COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR.
- Lokalizacja: `Library/PackageCache/com.unity.2d.tilemap.extras@58739e072909/Third Party Notices.md`. Źródło: [https://github.com/distantcam](https://github.com/distantcam); [https://github.com/Unity-Technologies/2d-extras/pull/26](https://github.com/Unity-Technologies/2d-extras/pull/26).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.2d.tilemap.extras-7-Weighted-Random-Tile.txt)

### NESTED-15 — Rule Override Tile

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright © 2018 johnsoncodehk (https://github.com/johnsoncodehk); COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR.
- Lokalizacja: `Library/PackageCache/com.unity.2d.tilemap.extras@58739e072909/Third Party Notices.md`. Źródło: [https://github.com/johnsoncodehk](https://github.com/johnsoncodehk); [https://github.com/Unity-Technologies/2d-extras/pull/29](https://github.com/Unity-Technologies/2d-extras/pull/29).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.2d.tilemap.extras-8-Rule-Override-Tile.txt)

### NESTED-16 — Rule Override Tile Editor

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright © 2018 johnsoncodehk (https://github.com/johnsoncodehk); COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR.
- Lokalizacja: `Library/PackageCache/com.unity.2d.tilemap.extras@58739e072909/Third Party Notices.md`. Źródło: [https://github.com/johnsoncodehk](https://github.com/johnsoncodehk); [https://github.com/Unity-Technologies/2d-extras/pull/29](https://github.com/Unity-Technologies/2d-extras/pull/29).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.2d.tilemap.extras-9-Rule-Override-Tile-Editor.txt)

### NESTED-17 — Rule Tile

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright © 2018 johnsoncodehk (https://github.com/johnsoncodehk); COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR.
- Lokalizacja: `Library/PackageCache/com.unity.2d.tilemap.extras@58739e072909/Third Party Notices.md`. Źródło: [https://github.com/johnsoncodehk](https://github.com/johnsoncodehk); [https://github.com/Unity-Technologies/2d-extras/pull/36](https://github.com/Unity-Technologies/2d-extras/pull/36).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.2d.tilemap.extras-10-Rule-Tile.txt)

### NESTED-18 — Rule Tile Editor

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright © 2018 johnsoncodehk (https://github.com/johnsoncodehk); COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR.
- Lokalizacja: `Library/PackageCache/com.unity.2d.tilemap.extras@58739e072909/Third Party Notices.md`. Źródło: [https://github.com/johnsoncodehk](https://github.com/johnsoncodehk); [https://github.com/Unity-Technologies/2d-extras/pull/36](https://github.com/Unity-Technologies/2d-extras/pull/36).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.2d.tilemap.extras-11-Rule-Tile-Editor.txt)

### NESTED-19 — Custom Rule Tile

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright © 2018 johnsoncodehk (https://github.com/johnsoncodehk); COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR.
- Lokalizacja: `Library/PackageCache/com.unity.2d.tilemap.extras@58739e072909/Third Party Notices.md`. Źródło: [https://github.com/johnsoncodehk](https://github.com/johnsoncodehk); [https://github.com/Unity-Technologies/2d-extras/pull/38](https://github.com/Unity-Technologies/2d-extras/pull/38).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.2d.tilemap.extras-12-Custom-Rule-Tile.txt)

### NESTED-20 — Create Asset Menus

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright © 2018 janissimsons (https://github.com/janissimsons); COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR.
- Lokalizacja: `Library/PackageCache/com.unity.2d.tilemap.extras@58739e072909/Third Party Notices.md`. Źródło: [https://github.com/janissimsons](https://github.com/janissimsons); [https://github.com/Unity-Technologies/2d-extras/pull/49](https://github.com/Unity-Technologies/2d-extras/pull/49).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.2d.tilemap.extras-13-Create-Asset-Menus.txt)

### NESTED-21 — Rule Tile

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright © 2018 DoctorShinobi (https://github.com/DoctorShinobi); COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR.
- Lokalizacja: `Library/PackageCache/com.unity.2d.tilemap.extras@58739e072909/Third Party Notices.md`. Źródło: [https://github.com/DoctorShinobi](https://github.com/DoctorShinobi); [https://github.com/Unity-Technologies/2d-extras/pull/51](https://github.com/Unity-Technologies/2d-extras/pull/51).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.2d.tilemap.extras-14-Rule-Tile.txt)

### NESTED-22 — Rule Tile Editor

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright © 2018 DoctorShinobi (https://github.com/DoctorShinobi); COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR.
- Lokalizacja: `Library/PackageCache/com.unity.2d.tilemap.extras@58739e072909/Third Party Notices.md`. Źródło: [https://github.com/DoctorShinobi](https://github.com/DoctorShinobi); [https://github.com/Unity-Technologies/2d-extras/pull/51](https://github.com/Unity-Technologies/2d-extras/pull/51).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.2d.tilemap.extras-15-Rule-Tile-Editor.txt)

### NESTED-23 — Bresenham's Line Algorithm in C#

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright © 2009-2020 Eric Woroshow.
- Lokalizacja: `Library/PackageCache/com.unity.2d.tilemap@f666889fd587/Third Party Notices.md`. Źródło: [http://ericw.ca/notes/bresenhams-line-algorithm-in-csharp.html_](http://ericw.ca/notes/bresenhams-line-algorithm-in-csharp.html_).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.2d.tilemap-1-Bresenham-s-Line-Algorithm-in-C.txt)

### NESTED-24 — LLVM

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright: The LLVM project does not collect copyright assignments, which means that the copyright for the code in the project is held by the respective contributors. Because you (or your company) retain ownership of the code you contribute, you know it may only be used under the terms of the open source license you contributed it under: the license for your contributions cannot be changed in the future without your approval..
- Lokalizacja: `Library/PackageCache/com.unity.burst@2f3d916873ea/Third Party Notices.md`. Źródło: [https://github.com/llvm/llvm-project/tree/main/llvm](https://github.com/llvm/llvm-project/tree/main/llvm); [http://www.apache.org/licenses/LICENSE-2.0](http://www.apache.org/licenses/LICENSE-2.0).
- Licencja: Apache 2.0 with LLVM Exceptions; SPDX: `Apache-2.0 WITH LLVM-exception`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.burst-1-LLVM.txt)

### NESTED-25 — Legacy LLVM License

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright (c) 2007-2019 University of Illinois at Urbana-Champaign. All rights reserved..
- Lokalizacja: `Library/PackageCache/com.unity.burst@2f3d916873ea/Third Party Notices.md`. Źródło: [https://llvm.org/docs/DeveloperPolicy.html#legacy](https://llvm.org/docs/DeveloperPolicy.html#legacy).
- Licencja: The University of Illinois/NCSA Open Source License (NCSA); SPDX: `LicenseRef-See-Original-Notice`. Komercyjna dystrybucja: REQUIRES_REVIEW.
- Attribution: REQUIRES_REVIEW. Pełny tekst: REQUIRES_REVIEW. Źródła: REQUIRES_REVIEW. Copyleft: REQUIRES_REVIEW.
- Ograniczenia redystrybucji: niestandardowa licencja: indywidualna ocena przed dystrybucją; nie nadawać GPL Tetgen z publicznej strony.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.burst-2-Legacy-LLVM-License.txt)

### NESTED-26 — Mono.Cecil

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright (c) 2008 - 2015 Jb Evain All rights reserved.; Copyright (c) 2008 - 2011 Novell, Inc. All rights reserved..
- Lokalizacja: `Library/PackageCache/com.unity.burst@2f3d916873ea/Third Party Notices.md`. Źródło: [https://github.com/jbevain/cecil](https://github.com/jbevain/cecil](https://github.com/jbevain/cecil](https://github.com/jbevain/cecil).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.burst-3-Mono.Cecil.txt)

### NESTED-27 — Smash

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright (c) 2021, Alexandre Mutel All rights reserved..
- Lokalizacja: `Library/PackageCache/com.unity.burst@2f3d916873ea/Third Party Notices.md`. Źródło: [https://github.com/xoofx/smash](https://github.com/xoofx/smash](https://github.com/xoofx/smash](https://github.com/xoofx/smash).
- Licencja: BSD 2-Clause; SPDX: `BSD-2-Clause`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.burst-4-Smash.txt)

### NESTED-28 — xxHash Library

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright (c) 2012-2021, Yann Collet All rights reserved..
- Lokalizacja: `Library/PackageCache/com.unity.burst@2f3d916873ea/Third Party Notices.md`. Źródło: [https://github.com/Cyan4973/xxHash](https://github.com/Cyan4973/xxHash](https://github.com/Cyan4973/xxHash](https://github.com/Cyan4973/xxHash).
- Licencja: BSD 2-Clause; SPDX: `BSD-2-Clause`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.burst-5-xxHash-Library.txt)

### NESTED-29 — musl

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright © 2005-2019 Rich Felker, et al..
- Lokalizacja: `Library/PackageCache/com.unity.burst@2f3d916873ea/Third Party Notices.md`. Źródło: lokalna nota pakietu; odrębny URL nie podany.
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.burst-6-musl.txt)

### NESTED-30 — SLEEF

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: REQUIRES_REVIEW — brak w dowodzie.
- Lokalizacja: `Library/PackageCache/com.unity.burst@2f3d916873ea/Third Party Notices.md`. Źródło: lokalna nota pakietu; odrębny URL nie podany.
- Licencja: Boost Software License 1.0; SPDX: `BSL-1.0`. Komercyjna dystrybucja: TAK.
- Attribution: dla source TAK; binary według wyjątków. Pełny tekst: dla source TAK; binary według wyjątków. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: zachować oryginalne notices; oznaczyć zmienione źródła gdy wymagane.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.burst-7-SLEEF.txt)

### NESTED-31 — gRPC for .NET

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: copyright notice that is included in or attached to the work; copyright license to reproduce, prepare Derivative Works of,; Copyright [yyyy] [name of copyright owner].
- Lokalizacja: `Library/PackageCache/com.unity.burst@2f3d916873ea/Third Party Notices.md`. Źródło: [http://www.apache.org/licenses/](http://www.apache.org/licenses/); [http://www.apache.org/licenses/LICENSE-2.0](http://www.apache.org/licenses/LICENSE-2.0).
- Licencja: Apache 2.0; SPDX: `Apache-2.0`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.burst-8-gRPC-for-.NET.txt)

### NESTED-32 — Google.Protobuf

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright 2008 Google Inc.  All rights reserved.; copyright notice, this list of conditions and the following disclaimer.
- Lokalizacja: `Library/PackageCache/com.unity.burst@2f3d916873ea/Third Party Notices.md`. Źródło: lokalna nota pakietu; odrębny URL nie podany.
- Licencja: BSD-3-Clause; SPDX: `BSD-3-Clause`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.burst-9-Google.Protobuf.txt)

### NESTED-33 — mimalloc

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright (c) 2018-2021 Microsoft Corporation, Daan Leijen.
- Lokalizacja: `Library/PackageCache/com.unity.burst@2f3d916873ea/Third Party Notices.md`. Źródło: lokalna nota pakietu; odrębny URL nie podany.
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.burst-10-mimalloc.txt)

### NESTED-34 — File System Watcher

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright (c) Microsoft Corporation.
- Lokalizacja: `Library/PackageCache/com.unity.collab-proxy@4628d2ba6ea4/Third Party Notices.md`. Źródło: [https://docs.microsoft.com/en-us/dotnet/api/system.io.filesystemwatcher?view=net-5.0](https://docs.microsoft.com/en-us/dotnet/api/system.io.filesystemwatcher?view=net-5.0).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.collab-proxy-1-File-System-Watcher.txt)

### NESTED-35 — Zlib64

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright (C) 1995-2017 Jean-loup Gailly and Mark Adler.
- Lokalizacja: `Library/PackageCache/com.unity.collab-proxy@4628d2ba6ea4/Third Party Notices.md`. Źródło: [https://zlib.net/](https://zlib.net/).
- Licencja: zlib/libpng License (Zlib); SPDX: `Zlib`. Komercyjna dystrybucja: TAK.
- Attribution: dla source TAK; binary według wyjątków. Pełny tekst: dla source TAK; binary według wyjątków. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: zachować oryginalne notices; oznaczyć zmienione źródła gdy wymagane.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.collab-proxy-2-Zlib64.txt)

### NESTED-36 — LZ4 Library/LZ4x64

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright (c) 2011-2020, Yann Collet.
- Lokalizacja: `Library/PackageCache/com.unity.collab-proxy@4628d2ba6ea4/Third Party Notices.md`. Źródło: [https://github.com/lz4](https://github.com/lz4).
- Licencja: BSD; SPDX: `LicenseRef-BSD-See-Notice`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.collab-proxy-3-LZ4-Library-LZ4x64.txt)

### NESTED-37 — Antlr3/Antlr

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright (c) 2010 Terence Parr.
- Lokalizacja: `Library/PackageCache/com.unity.collab-proxy@4628d2ba6ea4/Third Party Notices.md`. Źródło: [https://www.antlr3.org/](https://www.antlr3.org/).
- Licencja: BSD; SPDX: `LicenseRef-BSD-See-Notice`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.collab-proxy-4-Antlr3-Antlr.txt)

### NESTED-38 — Log4Net

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright (c) 2004-2017 The Apache Software Foundation; copyright notice that is included in or attached to the work; copyright license to reproduce, prepare Derivative Works of,; Copyright [yyyy] [name of copyright owner].
- Lokalizacja: `Library/PackageCache/com.unity.collab-proxy@4628d2ba6ea4/Third Party Notices.md`. Źródło: [https://logging.apache.org/log4net/](https://logging.apache.org/log4net/); [http://www.apache.org/licenses/](http://www.apache.org/licenses/).
- Licencja: Apache 2.0; SPDX: `Apache-2.0`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.collab-proxy-5-Log4Net.txt)

### NESTED-39 — Nunit 3.5

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright © 2018 Charlie Poole, Rob Prouse.
- Lokalizacja: `Library/PackageCache/com.unity.ext.nunit@d8c07649098d/Third Party Notices.md`. Źródło: [https://nunit.org/](https://nunit.org/).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.ext.nunit-1-Nunit-3.5.txt)

### NESTED-40 — VSWhere

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright (C) Microsoft Corporation. All rights reserved..
- Lokalizacja: `Library/PackageCache/com.unity.ide.visualstudio@a99d56dec63f/ThirdPartyNotices.md`. Źródło: lokalna nota pakietu; odrębny URL nie podany.
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.ide.visualstudio-1-VSWhere.txt)

### NESTED-41 — benbuck/EnvDTE

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: REQUIRES_REVIEW — brak w dowodzie.
- Lokalizacja: `Library/PackageCache/com.unity.ide.visualstudio@a99d56dec63f/ThirdPartyNotices.md`. Źródło: lokalna nota pakietu; odrębny URL nie podany.
- Licencja: Zero-Clause BSD; SPDX: `0BSD`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.ide.visualstudio-2-benbuck-EnvDTE.txt)

### NESTED-42 — Mono.Cecil

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright (c) 2008 - 2015 Jb Evain; Copyright (c) 2008 - 2011 Novell, Inc..
- Lokalizacja: `Library/PackageCache/com.unity.nuget.mono-cecil@ecb9724e46ff/Third Party Notices.md`. Źródło: lokalna nota pakietu; odrębny URL nie podany.
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.nuget.mono-cecil-1-Mono.Cecil.txt)

### NESTED-43 — RadeonRays 4.1

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright (c) 2021 Advanced Micro Devices, Inc. All rights reserved..
- Lokalizacja: `Library/PackageCache/com.unity.render-pipelines.core@3f80e92e91c2/THIRD PARTY NOTICES.md`. Źródło: [https://github.com/GPUOpen-LibrariesAndSDKs/RadeonRays_SDK](https://github.com/GPUOpen-LibrariesAndSDKs/RadeonRays_SDK).
- Licencja: MIT License; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.render-pipelines.core-1-RadeonRays-4.1.txt)

### NESTED-44 — Bullet Physics SDK

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: REQUIRES_REVIEW — brak w dowodzie.
- Lokalizacja: `Library/PackageCache/com.unity.render-pipelines.core@3f80e92e91c2/THIRD PARTY NOTICES.md`. Źródło: [http://bulletphysics.org](http://bulletphysics.org).
- Licencja: zlib License; SPDX: `Zlib`. Komercyjna dystrybucja: TAK.
- Attribution: dla source TAK; binary według wyjątków. Pełny tekst: dla source TAK; binary według wyjątków. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: zachować oryginalne notices; oznaczyć zmienione źródła gdy wymagane.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.render-pipelines.core-2-Bullet-Physics-SDK.txt)

### NESTED-45 — Sobol sampler

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright (c) 2023 Leonhard Gruenschloss.
- Lokalizacja: `Library/PackageCache/com.unity.render-pipelines.core@3f80e92e91c2/THIRD PARTY NOTICES.md`. Źródło: [https://github.com/lgruen/sobol](https://github.com/lgruen/sobol).
- Licencja: MIT License; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.render-pipelines.core-3-Sobol-sampler.txt)

### NESTED-46 — FXAA3_11.h (renamed to FXAA3_11.hlsl)

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright (c) 2014-2015, NVIDIA CORPORATION. All rights reserved..
- Lokalizacja: `Library/PackageCache/com.unity.render-pipelines.universal@a0dd9d2bd983/Third Party Notices.md`. Źródło: [https://github.com/hghdev/NVIDIAGameWorks-GraphicsSamples/blob/master/samples/es3-kepler/FXAA/FXAA3_11.h](https://github.com/hghdev/NVIDIAGameWorks-GraphicsSamples/blob/master/samples/es3-kepler/FXAA/FXAA3_11.h).
- Licencja: FXAA3_11.h License; SPDX: `LicenseRef-NVIDIA-FXAA`. Komercyjna dystrybucja: REQUIRES_REVIEW.
- Attribution: REQUIRES_REVIEW. Pełny tekst: REQUIRES_REVIEW. Źródła: REQUIRES_REVIEW. Copyleft: REQUIRES_REVIEW.
- Ograniczenia redystrybucji: niestandardowa licencja: indywidualna ocena przed dystrybucją; nie nadawać GPL Tetgen z publicznej strony.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. Pełny kontrakt nie kopiowany; patrz Other/Unity_TERMS.md.

### NESTED-47 — Perfolizer

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright © 2020 Andrey Akinshin; Copyright © 2013-2020. NET Foundation and contributors; COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR.
- Lokalizacja: `Library/PackageCache/com.unity.test-framework.performance@8b56083ec0f0/Third Party Notices.md`. Źródło: [https://github.com/AndreyAkinshin/perfolizer](https://github.com/AndreyAkinshin/perfolizer).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.test-framework.performance-1-Perfolizer.txt)

### NESTED-48 — AQN Parser

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright © 2013 Christophe Bertrand.
- Lokalizacja: `Library/PackageCache/com.unity.visualscripting@4edfcc09512f/Third Party Notices.md`. Źródło: [https://www.codeproject.com/Tips/624300/AssemblyQualifiedName-Parser](https://www.codeproject.com/Tips/624300/AssemblyQualifiedName-Parser).
- Licencja: Microsoft Public License; SPDX: `MS-PL`. Komercyjna dystrybucja: TAK.
- Attribution: TAK. Pełny tekst: TAK. Źródła: NIE tylko z powodu binary; przy dystrybucji source zachować MS-PL. Copyleft: ograniczone obowiązki dla dystrybuowanych źródeł.
- Ograniczenia redystrybucji: zachować notices i warunki patentowe; binary na zgodnych warunkach.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.visualscripting-1-AQN-Parser.txt)

### NESTED-49 — Deep Copy

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright © 2014 Alexey Burtsev.
- Lokalizacja: `Library/PackageCache/com.unity.visualscripting@4edfcc09512f/Third Party Notices.md`. Źródło: [https://github.com/Burtsev-Alexey/net-object-deep-copy](https://github.com/Burtsev-Alexey/net-object-deep-copy).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.visualscripting-2-Deep-Copy.txt)

### NESTED-50 — DotNetZip

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright © 2017 Ionic.
- Lokalizacja: `Library/PackageCache/com.unity.visualscripting@4edfcc09512f/Third Party Notices.md`. Źródło: [https://dotnetzip.codeplex.com/](https://dotnetzip.codeplex.com/).
- Licencja: Microsoft Public License; SPDX: `MS-PL`. Komercyjna dystrybucja: TAK.
- Attribution: TAK. Pełny tekst: TAK. Źródła: NIE tylko z powodu binary; przy dystrybucji source zachować MS-PL. Copyleft: ograniczone obowiązki dla dystrybuowanych źródeł.
- Ograniczenia redystrybucji: zachować notices i warunki patentowe; binary na zgodnych warunkach.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.visualscripting-3-DotNetZip.txt)

### NESTED-51 — FatCow Icons

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright © 2017 FatCow Web Hosting.
- Lokalizacja: `Library/PackageCache/com.unity.visualscripting@4edfcc09512f/Third Party Notices.md`. Źródło: [https://www.fatcow.com/free-icons](https://www.fatcow.com/free-icons).
- Licencja: Creative Commons Attribution 3.0; SPDX: `CC-BY-3.0`. Komercyjna dystrybucja: TAK.
- Attribution: TAK: autor, źródło, tytuł jeśli podany, licencja, modyfikacje. Pełny tekst: tekst LUB URI. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: bez sugerowania poparcia, bez ograniczania praw do utworu.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.visualscripting-4-FatCow-Icons.txt)

### NESTED-52 — Full Serializer

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright © 2017 Jacob Dufault.
- Lokalizacja: `Library/PackageCache/com.unity.visualscripting@4edfcc09512f/Third Party Notices.md`. Źródło: [https://github.com/jacobdufault/fullserializer](https://github.com/jacobdufault/fullserializer).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.visualscripting-5-Full-Serializer.txt)

### NESTED-53 — Iconmonstr Icons

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright (c) 2020 iconmonstr Alexander Kahlkopf.
- Lokalizacja: `Library/PackageCache/com.unity.visualscripting@4edfcc09512f/Third Party Notices.md`. Źródło: [https://iconmonstr.com](https://iconmonstr.com).
- Licencja: Bespoke; SPDX: `LicenseRef-Iconmonstr`. Komercyjna dystrybucja: REQUIRES_REVIEW.
- Attribution: REQUIRES_REVIEW. Pełny tekst: REQUIRES_REVIEW. Źródła: REQUIRES_REVIEW. Copyleft: REQUIRES_REVIEW.
- Ograniczenia redystrybucji: niestandardowa licencja: indywidualna ocena przed dystrybucją; nie nadawać GPL Tetgen z publicznej strony.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. Pełny kontrakt nie kopiowany; patrz Other/Unity_TERMS.md.

### NESTED-54 — MD4 Managed Implementation

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright (C) 2003 Motus Technologies Inc. (http://www.motus.com) Copyright (C) 2004-2005,2010 Novell, Inc (http://www.novell.com) Author: Sebastien Pouliot (sebastien@ximian.com).
- Lokalizacja: `Library/PackageCache/com.unity.visualscripting@4edfcc09512f/Third Party Notices.md`. Źródło: [http://www.motus.com](http://www.motus.com); [http://www.novell.com](http://www.novell.com).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.visualscripting-7-MD4-Managed-Implementation.txt)

### NESTED-55 — Reorderable List

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright (c) 2013-2015 Rotorz Limited  Author: Rotorz Limited.
- Lokalizacja: `Library/PackageCache/com.unity.visualscripting@4edfcc09512f/Third Party Notices.md`. Źródło: [https://bitbucket.org/rotorz/reorderable-list-editor-field-for-unity](https://bitbucket.org/rotorz/reorderable-list-editor-field-for-unity).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.visualscripting-8-Reorderable-List.txt)

### NESTED-56 — SQLite

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright owner not applicable.
- Lokalizacja: `Library/PackageCache/com.unity.visualscripting@4edfcc09512f/Third Party Notices.md`. Źródło: [https://www.sqlite.org/index.html](https://www.sqlite.org/index.html).
- Licencja: Public Domain; SPDX: `LicenseRef-Public-Domain`. Komercyjna dystrybucja: w deklaracji źródła TAK; ocena terytorialna.
- Attribution: brak wymogu w deklaracji. Pełny tekst: zachować dowód deklaracji. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: nie utożsamiać automatycznie z CC0; potwierdzić zakres.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.visualscripting-9-SQLite.txt)

### NESTED-57 — SQLite .NET

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright (c) Krueger Systems Inc.
- Lokalizacja: `Library/PackageCache/com.unity.visualscripting@4edfcc09512f/Third Party Notices.md`. Źródło: [https://github.com/praeclarum/sqlite-net](https://github.com/praeclarum/sqlite-net).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.visualscripting-10-SQLite-.NET.txt)

### NESTED-58 — YamlDotNet

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright (c) 2008, 2009, 2010, 2011, 2012, 2013, 2014 Antoine Aubry and contributors.
- Lokalizacja: `Library/PackageCache/com.unity.visualscripting@4edfcc09512f/Third Party Notices.md`. Źródło: [http://aaubry.net/pages/yamldotnet.html](http://aaubry.net/pages/yamldotnet.html).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.visualscripting-11-YamlDotNet.txt)

### NESTED-59 — Ensure.That

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright (c) 2015 Daniel Wertheim.
- Lokalizacja: `Library/PackageCache/com.unity.visualscripting@4edfcc09512f/Third Party Notices.md`. Źródło: [https://github.com/danielwertheim/Ensure.That](https://github.com/danielwertheim/Ensure.That).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.visualscripting-12-Ensure.That.txt)

### NESTED-60 — NCalc

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright (c) 2011 Sebastien Ros.
- Lokalizacja: `Library/PackageCache/com.unity.visualscripting@4edfcc09512f/Third Party Notices.md`. Źródło: [https://github.com/ncalc/ncalc](https://github.com/ncalc/ncalc).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.visualscripting-13-NCalc.txt)

### NESTED-61 — Antlr 3 Runtime

- Wersja: `REQUIRES_REVIEW — not stated in notice`. Autor/właściciel: Copyright (c) 2011 The ANTLR Project All rights reserved..
- Lokalizacja: `Library/PackageCache/com.unity.visualscripting@4edfcc09512f/Third Party Notices.md`. Źródło: [https://github.com/antlr/antlrcs](https://github.com/antlr/antlrcs).
- Licencja: BSD License; SPDX: `BSD-3-Clause`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: warunkowo jeśli w playerze; Windows: warunkowo jeśli w playerze; WebGL: warunkowo jeśli w playerze. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Wersja upstream nie podana; nie używać wersji pakietu Unity jako wersji biblioteki. [nota i tekst](../Licenses/OpenSource/com.unity.visualscripting-14-Antlr-3-Runtime.txt)

### ENGINE-001 — Tetgen

- Wersja: `1.4`. Autor/właściciel: Copyright (c) WEIERSTRASS INSTITUTE FOR APPLIED ANALYSIS AND STOCHASTICS.
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 2](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [http://wias-berlin.de/software/index.jsp?id=TetGen&lang=1](http://wias-berlin.de/software/index.jsp?id=TetGen&lang=1).
- Licencja: Tetgen Proprietary License; SPDX: `LicenseRef-Tetgen-Proprietary`. Komercyjna dystrybucja: REQUIRES_REVIEW.
- Attribution: REQUIRES_REVIEW. Pełny tekst: REQUIRES_REVIEW. Źródła: REQUIRES_REVIEW. Copyleft: REQUIRES_REVIEW.
- Ograniczenia redystrybucji: niestandardowa licencja: indywidualna ocena przed dystrybucją; nie nadawać GPL Tetgen z publicznej strony.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-002 — Activity

- Wersja: `1.8.0`. Autor/właściciel: Copyright 2018 The Android Open Source Project.
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 2](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://mvnrepository.com/artifact/androidx.activity/activity](https://mvnrepository.com/artifact/androidx.activity/activity).
- Licencja: Apache-2.0; SPDX: `Apache-2.0`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-003 — Android

- Wersja: `android-12.0.0_r27`. Autor/właściciel: Copyright (C) 2016 The Android Open Source Project.
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 2](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://android.googlesource.com/platform/prebuilts/sdk/+refs](https://android.googlesource.com/platform/prebuilts/sdk/+refs).
- Licencja: Apache-2.0; SPDX: `Apache-2.0`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-004 — astc-encoder 

- Wersja: `4.3.0`. Autor/właściciel: Copyright © 2013-2022, Arm Limited and contributors. All rights reserved..
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 2](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://github.com/ARM-software/astc-encoder](https://github.com/ARM-software/astc-encoder).
- Licencja: Apache-2.0; SPDX: `Apache-2.0`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-005 — Boehm-Demers-Weiser Garbage Collector 

- Wersja: `326b5c5fb3b8b5023edc93da07e98e4bfda492df`. Autor/właściciel: Copyright (c) 1988, 1989 Hans-J. Boehm, Alan J. Demers Copyright (c) 1991-1996 by Xerox Corporation. All rights
reserved. Copyright (c) 1996-1999 by Silicon Graphics. All rights reserved. Copyright (c) 1999-2011 by Hewlett-
Packard Development Company. The files pthread_stop_world.c and pthread_support.c are also Copyright (c)
1998 by Fergus Henderson. All rights reserved. The files Makefile.am, and configure.in are Copyright (c) 2001 by
Red Hat Inc. All rights reserved..
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 2](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://github.com/Unity-Technologies/bdwgc/blob/unity-master/README.md#copyright](https://github.com/Unity-Technologies/bdwgc/blob/unity-master/README.md#copyright).
- Licencja: Boehm-GC; SPDX: `Boehm-GC`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-006 — Boost C++ Libraries - boost

- Wersja: `1.64.0`. Autor/właściciel: (C) Copyright Chuck Allison and Jeremy Siek 2001, 2002. (C) Copyright Rani Sharoni 2003..
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 2](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://www.boost.org/](https://www.boost.org/).
- Licencja: BSL-1.0; SPDX: `BSL-1.0`. Komercyjna dystrybucja: TAK.
- Attribution: dla source TAK; binary według wyjątków. Pełny tekst: dla source TAK; binary według wyjątków. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: zachować oryginalne notices; oznaczyć zmienione źródła gdy wymagane.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-007 — Bouncy Castle

- Wersja: `1.70`. Autor/właściciel: Copyright © 2013 Legion of the Bouncy Castle Inc..
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 3](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://repo1.maven.org/maven2/org/bouncycastle/](https://repo1.maven.org/maven2/org/bouncycastle/).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-008 — Box2D

- Wersja: `v2.4.0`. Autor/właściciel: Copyright (c) 2019 Erin Catto.
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 3](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://code.google.com/archive/p/box2d/downloads](https://code.google.com/archive/p/box2d/downloads).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-009 — Box2D

- Wersja: `v3.1.1`. Autor/właściciel: Copyright (c) 2022 Erin Catto.
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 3](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://code.google.com/archive/p/box2d/downloads](https://code.google.com/archive/p/box2d/downloads).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-010 — brotli

- Wersja: `1.0.9`. Autor/właściciel: Copyright (c) 2009, 2010, 2013-2016 by the Brotli Authors..
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 3](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://github.com/google/brotli](https://github.com/google/brotli).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-011 — cityhash

- Wersja: `1.0.3`. Autor/właściciel: NEWS
Copyright (c) 2011 Google, Inc..
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 3](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://github.com/google/cityhash/blob/00b9287e8c1255b5922ef90e304d5287361b2c2a/](https://github.com/google/cityhash/blob/00b9287e8c1255b5922ef90e304d5287361b2c2a/).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-012 — Clipper 

- Wersja: `6.2.1`. Autor/właściciel: Copyright © 2010-2014 Angus Johnson.
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 3](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://www.nuget.org/packages/Clipper/](https://www.nuget.org/packages/Clipper/).
- Licencja: BSL-1.0; SPDX: `BSL-1.0`. Komercyjna dystrybucja: TAK.
- Attribution: dla source TAK; binary według wyjątków. Pełny tekst: dla source TAK; binary według wyjątków. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: zachować oryginalne notices; oznaczyć zmienione źródła gdy wymagane.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-013 — CoreCore

- Wersja: `1.9.0`. Autor/właściciel: Copyright (C) 2014 The Android Open Source Project.
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 3](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://mvnrepository.com/artifact/androidx.core/core](https://mvnrepository.com/artifact/androidx.core/core).
- Licencja: Apache-2.0; SPDX: `Apache-2.0`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-014 — Creating efficient triangle strips

- Wersja: `2.0`. Autor/właściciel: (C) 2000, Pierre Terdiman (p.terdiman@wanadoo.fr).
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 4](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://github.com/Pierre-Terdiman/CoderCorner/tree/main/Code/Strips](https://github.com/Pierre-Terdiman/CoderCorner/tree/main/Code/Strips).
- Licencja: License for Creating efficient triangle strips; SPDX: `LicenseRef-See-Original-Notice`. Komercyjna dystrybucja: REQUIRES_REVIEW.
- Attribution: REQUIRES_REVIEW. Pełny tekst: REQUIRES_REVIEW. Źródła: REQUIRES_REVIEW. Copyleft: REQUIRES_REVIEW.
- Ograniczenia redystrybucji: niestandardowa licencja: indywidualna ocena przed dystrybucją; nie nadawać GPL Tetgen z publicznej strony.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-015 — Crunch

- Wersja: `104`. Autor/właściciel: Copyright (C) 2010-2012 Rich Geldreich and Tenacious Software LLC.
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 4](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://github.com/cedricpinson/crunch](https://github.com/cedricpinson/crunch).
- Licencja: Zlib; SPDX: `Zlib`. Komercyjna dystrybucja: TAK.
- Attribution: dla source TAK; binary według wyjątków. Pełny tekst: dla source TAK; binary według wyjątków. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: zachować oryginalne notices; oznaczyć zmienione źródła gdy wymagane.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-016 — CubeMapGen AMD

- Wersja: `1.66`. Autor/właściciel: (C) 2005 ATI Research, Inc., All rights reserved..
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 4](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://code.google.com/archive/p/cubemapgen/](https://code.google.com/archive/p/cubemapgen/).
- Licencja: BSD-3-Clause; SPDX: `BSD-3-Clause`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-017 — curl

- Wersja: `8.10.1`. Autor/właściciel: Copyright (c) 1996 - 2024, Daniel Stenberg.
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 4](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://curl.se/](https://curl.se/).
- Licencja: curl; SPDX: `curl`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-018 — Cyan4973/xxHash

- Wersja: `0.8.0`. Autor/właściciel: Copyright (c) 2012-2020 Yann Collet.
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 4](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://cyan4973.github.io/xxHash](https://cyan4973.github.io/xxHash).
- Licencja: BSD-2-Clause; SPDX: `BSD-2-Clause`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-019 — DirectXTex texture processing library

- Wersja: `feb2020`. Autor/właściciel: Copyright (c) Microsoft Corporation..
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 4](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://github.com/microsoft/DirectXTex](https://github.com/microsoft/DirectXTex).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-020 — double-conversion

- Wersja: `2.0.1`. Autor/właściciel: Copyright 2006-2012, the V8 project authors. All rights reserved.
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 4](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://github.com/google/double-conversion](https://github.com/google/double-conversion).
- Licencja: BSD-3-Clause; SPDX: `BSD-3-Clause`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-021 — erich666/jgt-code

- Wersja: `20201105-snapshot-b4e004b9`. Autor/właściciel: Copyright (c) 2015 Eric Haines.
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 5](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://github.com/erich666/jgt-code](https://github.com/erich666/jgt-code).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-022 — FLAC - Free Lossless Audio Codec

- Wersja: `1.3.4`. Autor/właściciel: Copyright (C) 2001-2009 Josh Coalson Copyright (C) 2011-2016 Xiph.Org Foundation.
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 5](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [http://flac.sourceforge.net](http://flac.sourceforge.net).
- Licencja: XIPH License (BSD); SPDX: `BSD-3-Clause`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-023 — google-sparsehash

- Wersja: `1.2`. Autor/właściciel: Copyright (c) 1998 - 2007, Google Inc. * All rights reserved.
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 5](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://github.com/sparsehash/sparsehash](https://github.com/sparsehash/sparsehash).
- Licencja: BSD-3-Clause; SPDX: `BSD-3-Clause`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-024 — google/bundletool

- Wersja: `1.17.2`. Autor/właściciel: Copyright (c) 2005-2022, The Android Open Source Project.
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 5](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://github.com/google/bundletool](https://github.com/google/bundletool).
- Licencja: Apache-2.0; SPDX: `Apache-2.0`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-025 — google/emoji-segmenter 

- Wersja: `0.4.0`. Autor/właściciel: Copyright 2019 Google LLC.
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 5](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://github.com/google/emoji-segmenter](https://github.com/google/emoji-segmenter).
- Licencja: Apache-2.0; SPDX: `Apache-2.0`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-026 — HarfBuzz

- Wersja: `8.0.1`. Autor/właściciel: Copyright © 2010-2022 Google, Inc. Copyright © 2015-2020 Ebrahim Byagowi Copyright © 2019,2020
Facebook, Inc. Copyright © 2012,2015 Mozilla Foundation Copyright © 2011 Codethink Limited Copyright ©
2008,2010 Nokia Corporation and/or its subsidiary(-ies) Copyright © 2009 Keith Stribley Copyright © 2011
Martin Hosken and SIL International Copyright © 2007 Chris Wilson Copyright ©
2005,2006,2020,2021,2022,2023 Behdad Esfahbod Copyright ©
2004,2007,2008,2009,2010,2013,2021,2022,2023 Red Hat, Inc. Copyright © 1998-2005 David Turner and Werner
Lemberg Copyright © 2016 Igalia S.L. Copyright © 2022 Matthias Clasen Copyright © 2018,2021 Khaled Hosny
Copyright © 2018,2019,2020 Adobe, Inc Copyright © 2013-2015 Alexei Podtelezhnikov.
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 5](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [http://harfbuzz.org/](http://harfbuzz.org/).
- Licencja: HarfBuzz Old-MIT License; SPDX: `LicenseRef-HarfBuzz-Old-MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-027 — ICU for C/C++ (ICU4C)

- Wersja: `73.2`. Autor/właściciel: Copyright © 1991-2023 Unicode, Inc. All rights reserved..
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 6](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://github.com/unicode-org/icu/](https://github.com/unicode-org/icu/).
- Licencja: ICU4C License; SPDX: `LicenseRef-ICU4C-See-Notice`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-028 — JCash/voronoi

- Wersja: `v0.9.0`. Autor/właściciel: Copyright (c) 2015 Mathias Westerdahl.
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 6](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://github.com/JCash/voronoi#readme](https://github.com/JCash/voronoi#readme).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-029 — libatomic_ops

- Wersja: `7e44a3b8dcf457207d6394e4e52e327189155e4f`. Autor/właściciel: Copyright (c) 1991-1994 by Xerox Corporation. All rights reserved. Copyright (c) 1996-1999 by Silicon Graphics.
All rights reserved. Copyright (c) 1999-2011 Hewlett-Packard Development Company, L.P . Copyright (c) 2005,
2007 Thiemo Seufer Copyright (c) 2007 by NEC LE-IT. All rights reserved. Copyright (c) 2008-2022 Ivan Maidanski
Copyright (c) 2009 Bradley Smith Copyright (c) 2009 by Takashi Yoshii. All rights reserved..
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 6](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://github.com/ivmai/libatomic_ops/](https://github.com/ivmai/libatomic_ops/).
- Licencja: MIT AND Boehm-GC; SPDX: `MIT AND Boehm-GC`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-030 — libjpeg-turbo

- Wersja: `2.1.2`. Autor/właściciel: Copyright (C) 2010, Thomas G. Lane, Guido Vollbeding Copyright (C) 2009-2024 D. R. Commander . All Rights
Reserved. Copyright (C) 2015 Viktor Szathmáry. All Rights Reserved..
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 6](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [http://libjpeg-turbo.virtualgl.org/](http://libjpeg-turbo.virtualgl.org/).
- Licencja: Zlib AND IJG AND BSD-3-Clause; SPDX: `Zlib AND IJG AND BSD-3-Clause`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-031 — libpng

- Wersja: `v1.6.58`. Autor/właściciel: Copyright (c) 1995-2026 The PNG Reference Library Authors. Copyright (c) 2018-2026 Cosmin Truta. Copyright
(c) 2000-2002, 2004, 2006-2018 Glenn Randers-Pehrson. Copyright (c) 1996-1997 Andreas Dilger . Copyright (c)
1995-1996 Guy Eric Schalnat, Group 42, Inc..
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 6](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [http://www.libpng.org/pub/png/libpng.html](http://www.libpng.org/pub/png/libpng.html).
- Licencja: libpng-2.0; SPDX: `libpng-2.0`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-032 — lz4

- Wersja: `1.9.4`. Autor/właściciel: Copyright (C) 2011-2020, Yann Collet..
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 6](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [http://www.lz4.org](http://www.lz4.org).
- Licencja: BSD-2-Clause; SPDX: `BSD-2-Clause`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-033 — LZMA SDK

- Wersja: `19.00`. Autor/właściciel: Author 2015-04-12 : Igor Pavlov.
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 6](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://www.7-zip.org/sdk.html](https://www.7-zip.org/sdk.html).
- Licencja: Public Domain; SPDX: `LicenseRef-Public-Domain`. Komercyjna dystrybucja: w deklaracji źródła TAK; ocena terytorialna.
- Attribution: brak wymogu w deklaracji. Pełny tekst: zachować dowód deklaracji. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: nie utożsamiać automatycznie z CC0; potwierdzić zakres.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-034 — mbed TLS

- Wersja: `3.6.6`. Autor/właściciel: Copyright The Mbed TLS Contributors.
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 7](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://github.com/Mbed-TLS/mbedtls](https://github.com/Mbed-TLS/mbedtls).
- Licencja: Apache-2.0; SPDX: `Apache-2.0`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-035 — memononen/libtess2

- Wersja: `v1.0.2`. Autor/właściciel: Copyright (C) [dates of first publication] Silicon Graphics, Inc..
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 7](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://github.com/memononen/libtess2](https://github.com/memononen/libtess2).
- Licencja: SGI-B-2.0; SPDX: `SGI-B-2.0`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-036 — meshoptimizer 

- Wersja: `v0.9`. Autor/właściciel: Copyright (c) 2016-2018 Arseny Kapoulkine.
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 7](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://github.com/zeux/meshoptimizer](https://github.com/zeux/meshoptimizer).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-037 — Microsoft/DirectX-Graphics-Samples

- Wersja: `v1.5-dxr`. Autor/właściciel: Copyright (c) 2015 Microsoft.
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 7](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://github.com/Microsoft/DirectX-Graphics-Samples](https://github.com/Microsoft/DirectX-Graphics-Samples).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-038 — Mono (Unity Fork)

- Wersja: `6000.3.25f1`. Autor/właściciel: Copyright © 2001-2003 Ximian, Inc. Copyright © 2003-2010 Novell, Inc. Copyright © 2012 Xamarin Inc.
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 7](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://github.com/Unity-Technologies/mono](https://github.com/Unity-Technologies/mono).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-039 — musl

- Wersja: `1.1.22`. Autor/właściciel: Copyright © 2005-2014 Rich Felker , et al..
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 7](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://musl.libc.org/](https://musl.libc.org/).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-040 — nemtrif/utfcpp

- Wersja: `v3.2.3`. Autor/właściciel: Copyright 2006 Nemanja Trifunovic.
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 7](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://github.com/nemtrif/utfcpp](https://github.com/nemtrif/utfcpp).
- Licencja: BSL-1.0; SPDX: `BSL-1.0`. Komercyjna dystrybucja: TAK.
- Attribution: dla source TAK; binary według wyjątków. Pełny tekst: dla source TAK; binary według wyjątków. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: zachować oryginalne notices; oznaczyć zmienione źródła gdy wymagane.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-041 — nghttp2

- Wersja: `1.65.0`. Autor/właściciel: Copyright (c) 2012, 2014, 2015, 2016 Tatsuhiro Tsujikawa Copyright (c) 2012, 2014, 2015, 2016 nghttp2
contributors.
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 8](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://nghttp2.org](https://nghttp2.org).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-042 — nothings / stb 

- Wersja: `b42009b3b9d4ca35bc703f5310eedc74f584be58`. Autor/właściciel: Copyright (c) 2017 Sean Barrett.
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 8](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://github.com/nothings/stb](https://github.com/nothings/stb).
- Licencja: Public Domain; SPDX: `LicenseRef-Public-Domain`. Komercyjna dystrybucja: w deklaracji źródła TAK; ocena terytorialna.
- Attribution: brak wymogu w deklaracji. Pełny tekst: zachować dowód deklaracji. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: nie utożsamiać automatycznie z CC0; potwierdzić zakres.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-043 — RadixRedux

- Wersja: `3806219d03fb6abc4f6c99744b55b0d1d161fc73`. Autor/właściciel: Copyright (c) 2018 Pierre Terdiman - http://www.codercorner .com/blog.
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 8](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://github.com/Pierre-Terdiman/RadixRedux](https://github.com/Pierre-Terdiman/RadixRedux).
- Licencja: Zlib; SPDX: `Zlib`. Komercyjna dystrybucja: TAK.
- Attribution: dla source TAK; binary według wyjątków. Pełny tekst: dla source TAK; binary według wyjątków. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: zachować oryginalne notices; oznaczyć zmienione źródła gdy wymagane.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-044 — rapidjson

- Wersja: `version0.1`. Autor/właściciel: Copyright (C) 2015 THL A29 Limited, a Tencent company, and Milo Yip.
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 8](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://code.google.com/archive/p/rapidjson/downloads](https://code.google.com/archive/p/rapidjson/downloads).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-045 — recastnavigation

- Wersja: `1.4`. Autor/właściciel: Copyright (c) 2009 Mikko Mononen memon@inside.org.
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 8](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://code.google.com/archive/p/recastnavigation/downloads](https://code.google.com/archive/p/recastnavigation/downloads).
- Licencja: Zlib; SPDX: `Zlib`. Komercyjna dystrybucja: TAK.
- Attribution: dla source TAK; binary według wyjątków. Pełny tekst: dla source TAK; binary według wyjątków. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: zachować oryginalne notices; oznaczyć zmienione źródła gdy wymagane.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-046 — renderdoc

- Wersja: `v0.26`. Autor/właściciel: Copyright (c) 2015 Baldur Karlsson.
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 8](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://github.com/baldurk/renderdoc](https://github.com/baldurk/renderdoc).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-047 — SHA-1 in C

- Wersja: `1`. Autor/właściciel: Authors Steve Reid. James H. Brown. Public domain..
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 8](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://www.funet.fi/pub/crypt/hash/sha/](https://www.funet.fi/pub/crypt/hash/sha/).
- Licencja: Public Domain; SPDX: `LicenseRef-Public-Domain`. Komercyjna dystrybucja: w deklaracji źródła TAK; ocena terytorialna.
- Attribution: brak wymogu w deklaracji. Pełny tekst: zachować dowód deklaracji. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: nie utożsamiać automatycznie z CC0; potwierdzić zakres.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-048 — smhasher 

- Wersja: `20160109-snapshot-61a0530f`. Autor/właściciel: Author Austin Appleby.
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 9](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://github.com/aappleby/smhasher](https://github.com/aappleby/smhasher).
- Licencja: Public Domain; SPDX: `LicenseRef-Public-Domain`. Komercyjna dystrybucja: w deklaracji źródła TAK; ocena terytorialna.
- Attribution: brak wymogu w deklaracji. Pełny tekst: zachować dowód deklaracji. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: nie utożsamiać automatycznie z CC0; potwierdzić zakres.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-049 — smol-v

- Wersja: `4b52c165c13763051a18e80ffbc2ee436314ceb2`. Autor/właściciel: Authored 2016-2020 by Aras Pranckevicius.
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 9](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://github.com/aras-p/smol-v](https://github.com/aras-p/smol-v).
- Licencja: Public Domain; SPDX: `LicenseRef-Public-Domain`. Komercyjna dystrybucja: w deklaracji źródła TAK; ocena terytorialna.
- Attribution: brak wymogu w deklaracji. Pełny tekst: zachować dowód deklaracji. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: nie utożsamiać automatycznie z CC0; potwierdzić zakres.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-050 — SpookyHash

- Wersja: `August 5th 2012`. Autor/właściciel: Author Bob Jenkins.
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 9](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [http://burtleburtle.net/bob/hash/spooky.html](http://burtleburtle.net/bob/hash/spooky.html).
- Licencja: Public Domain; SPDX: `LicenseRef-Public-Domain`. Komercyjna dystrybucja: w deklaracji źródła TAK; ocena terytorialna.
- Attribution: brak wymogu w deklaracji. Pełny tekst: zachować dowód deklaracji. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: nie utożsamiać automatycznie z CC0; potwierdzić zakres.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-051 — The FreeType Project

- Wersja: `2.13.3`. Autor/właściciel: Copyright 1996-2002, 2006 by David Turner , Robert Wilhelm, and Werner Lemberg.
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 9](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://download.savannah.gnu.org/releases/freetype/](https://download.savannah.gnu.org/releases/freetype/).
- Licencja: FTL; SPDX: `FTL`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-052 — tinyexr 

- Wersja: `v1.0.0`. Autor/właściciel: Copyright (c) 2014 - 2016, Syoyo Fujita Copyright (c) 2002, Industrial Light & Magic, a division of Lucas Digital
Ltd. LLC.
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 9](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://github.com/syoyo/tinyexr](https://github.com/syoyo/tinyexr).
- Licencja: BSD-3-Clause; SPDX: `BSD-3-Clause`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-053 — TinyXML2

- Wersja: `11.0.0`. Autor/właściciel: Original code by Lee Thomason (www.grinninglizard.com).
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 9](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://github.com/leethomason/tinyxml2](https://github.com/leethomason/tinyxml2).
- Licencja: Zlib; SPDX: `Zlib`. Komercyjna dystrybucja: TAK.
- Attribution: dla source TAK; binary według wyjątków. Pełny tekst: dla source TAK; binary według wyjątków. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: zachować oryginalne notices; oznaczyć zmienione źródła gdy wymagane.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-054 — TLSF

- Wersja: `3.1`. Autor/właściciel: Copyright (c) 2006-2016, Matthew Conte.
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 9](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://github.com/mattconte/tlsf/blob/master/tlsf.h](https://github.com/mattconte/tlsf/blob/master/tlsf.h).
- Licencja: BSD-3-Clause; SPDX: `BSD-3-Clause`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-055 — UnitTest++

- Wersja: `1.4`. Autor/właściciel: Copyright (c) 2006 Noel Llopis and Charles Nicholson.
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 10](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://github.com/unittest-cpp/unittest-cpp](https://github.com/unittest-cpp/unittest-cpp).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-056 — Unity-Technologies/android-jni-bridge

- Wersja: `d822333e0c74`. Autor/właściciel: Copyright (c) 2015, Martin Sternevald - Unity Technologies.
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 10](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://github.com/Unity-Technologies/android-jni-bridge](https://github.com/Unity-Technologies/android-jni-bridge).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-057 — Unity-Technologies/HLSLcc

- Wersja: `20200923-snapshot-3ea1fcd6`. Autor/właściciel: Copyright (c) 2012 James Jones Copyright (c) 2014-2016 Unity Technologies, All Rights Reserved Copyright (c)
2002-2008 Paul Hsieh, All rights reserved.
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 10](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://github.com/Unity-Technologies/HLSLcc](https://github.com/Unity-Technologies/HLSLcc).
- Licencja: MIT AND BSD-3-Clause; SPDX: `MIT AND BSD-3-Clause`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-058 — Vulkan-Headers

- Wersja: `v1.3.268`. Autor/właściciel: Copyright (c) 2015-2023 The Khronos Group Inc..
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 10](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://github.com/KhronosGroup/vulkan-headers.git](https://github.com/KhronosGroup/vulkan-headers.git).
- Licencja: Apache-2.0; SPDX: `Apache-2.0`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-059 — wolfpld/etcpak

- Wersja: `0.7`. Autor/właściciel: Copyright (c) 2011-2021, Bartosz Taudul <wolf@nereid.pl> All rights reserved..
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 10](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://github.com/wolfpld/etcpak](https://github.com/wolfpld/etcpak).
- Licencja: BSD-3-Clause; SPDX: `BSD-3-Clause`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-060 — yoga-layout

- Wersja: `1.7.0`. Autor/właściciel: Copyright (c) 2014-present, Facebook, Inc..
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 10](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [https://github.com/facebook/yoga](https://github.com/facebook/yoga).
- Licencja: BSD-3-Clause; SPDX: `BSD-3-Clause`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-061 — zlib

- Wersja: `1.3`. Autor/właściciel: (C) 1995-2022 Jean-loup Gailly and Mark Adler.
- Lokalizacja: `UnityPlayer/runtime Android; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 10](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13/Player_Android_IL_2_CPP_6000_3_25f1_09fc262b13.pdf); component URL: [http://www.zlib.net/](http://www.zlib.net/).
- Licencja: Zlib; SPDX: `Zlib`. Komercyjna dystrybucja: TAK.
- Attribution: dla source TAK; binary według wyjątków. Pełny tekst: dla source TAK; binary według wyjątków. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: zachować oryginalne notices; oznaczyć zmienione źródła gdy wymagane.
- Android: TAK warunkowo w runtime Unity; Windows: patrz osobne zestawienie platformy; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-062 — Tetgen

- Wersja: `1.4`. Autor/właściciel: Copyright (c) WEIERSTRASS INSTITUTE FOR APPLIED ANALYSIS AND STOCHASTICS.
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 2](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [http://wias-berlin.de/software/index.jsp?id=TetGen&lang=1](http://wias-berlin.de/software/index.jsp?id=TetGen&lang=1).
- Licencja: Tetgen Proprietary License; SPDX: `LicenseRef-Tetgen-Proprietary`. Komercyjna dystrybucja: REQUIRES_REVIEW.
- Attribution: REQUIRES_REVIEW. Pełny tekst: REQUIRES_REVIEW. Źródła: REQUIRES_REVIEW. Copyleft: REQUIRES_REVIEW.
- Ograniczenia redystrybucji: niestandardowa licencja: indywidualna ocena przed dystrybucją; nie nadawać GPL Tetgen z publicznej strony.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-063 — A portable, fast, and free implementation of the MD5 Message-Digest Algorithm (RFC 1321)

- Wersja: `master`. Autor/właściciel: Copyright (C) 1991-2, RSA Data Security, Inc. Created 1991. All rights reserved..
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 2](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://openwall.info/wiki/people/solar/software/public-domain-source-code/md5](https://openwall.info/wiki/people/solar/software/public-domain-source-code/md5).
- Licencja: Public Domain; SPDX: `LicenseRef-Public-Domain`. Komercyjna dystrybucja: w deklaracji źródła TAK; ocena terytorialna.
- Attribution: brak wymogu w deklaracji. Pełny tekst: zachować dowód deklaracji. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: nie utożsamiać automatycznie z CC0; potwierdzić zakres.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-064 — Boehm-Demers-Weiser Garbage Collector 

- Wersja: `326b5c5fb3b8b5023edc93da07e98e4bfda492df`. Autor/właściciel: Copyright (c) 1988, 1989 Hans-J. Boehm, Alan J. Demers Copyright (c) 1991-1996 by Xerox Corporation. All rights
reserved. Copyright (c) 1996-1999 by Silicon Graphics. All rights reserved. Copyright (c) 1999-2011 by Hewlett-
Packard Development Company. The files pthread_stop_world.c and pthread_support.c are also Copyright (c)
1998 by Fergus Henderson. All rights reserved. The files Makefile.am, and configure.in are Copyright (c) 2001 by
Red Hat Inc. All rights reserved..
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 2](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://github.com/Unity-Technologies/bdwgc/blob/unity-master/README.md#copyright](https://github.com/Unity-Technologies/bdwgc/blob/unity-master/README.md#copyright).
- Licencja: Boehm-GC; SPDX: `Boehm-GC`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-065 — Boost C++ Libraries - boost

- Wersja: `1.64.0`. Autor/właściciel: (C) Copyright Chuck Allison and Jeremy Siek 2001, 2002. (C) Copyright Rani Sharoni 2003..
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 2](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://www.boost.org/](https://www.boost.org/).
- Licencja: BSL-1.0; SPDX: `BSL-1.0`. Komercyjna dystrybucja: TAK.
- Attribution: dla source TAK; binary według wyjątków. Pełny tekst: dla source TAK; binary według wyjątków. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: zachować oryginalne notices; oznaczyć zmienione źródła gdy wymagane.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-066 — Box2D

- Wersja: `v2.4.0`. Autor/właściciel: Copyright (c) 2019 Erin Catto.
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 2](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://code.google.com/archive/p/box2d/downloads](https://code.google.com/archive/p/box2d/downloads).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-067 — Box2D

- Wersja: `v3.1.1`. Autor/właściciel: Copyright (c) 2022 Erin Catto.
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 2](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://code.google.com/archive/p/box2d/downloads](https://code.google.com/archive/p/box2d/downloads).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-068 — brotli

- Wersja: `1.0.9`. Autor/właściciel: Copyright (c) 2009, 2010, 2013-2016 by the Brotli Authors..
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 3](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://github.com/google/brotli](https://github.com/google/brotli).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-069 — cityhash

- Wersja: `1.0.3`. Autor/właściciel: NEWS
Copyright (c) 2011 Google, Inc..
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 3](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://github.com/google/cityhash/blob/00b9287e8c1255b5922ef90e304d5287361b2c2a/](https://github.com/google/cityhash/blob/00b9287e8c1255b5922ef90e304d5287361b2c2a/).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-070 — Clipper 

- Wersja: `6.2.1`. Autor/właściciel: Copyright © 2010-2014 Angus Johnson.
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 3](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://www.nuget.org/packages/Clipper/](https://www.nuget.org/packages/Clipper/).
- Licencja: BSL-1.0; SPDX: `BSL-1.0`. Komercyjna dystrybucja: TAK.
- Attribution: dla source TAK; binary według wyjątków. Pełny tekst: dla source TAK; binary według wyjątków. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: zachować oryginalne notices; oznaczyć zmienione źródła gdy wymagane.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-071 — Code Project - Win32 process suspend/resume tool

- Wersja: `1.0`. Autor/właściciel: Copyright © CodeProject, 1999-2022.
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 3](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [http://www.codeproject.com/KB/threads/pausep.aspx](http://www.codeproject.com/KB/threads/pausep.aspx).
- Licencja: CPOL-1.02; SPDX: `CPOL-1.02`. Komercyjna dystrybucja: REQUIRES_REVIEW.
- Attribution: REQUIRES_REVIEW. Pełny tekst: REQUIRES_REVIEW. Źródła: REQUIRES_REVIEW. Copyleft: REQUIRES_REVIEW.
- Ograniczenia redystrybucji: niestandardowa licencja: indywidualna ocena przed dystrybucją; nie nadawać GPL Tetgen z publicznej strony.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-072 — Creating efficient triangle strips

- Wersja: `2.0`. Autor/właściciel: (C) 2000, Pierre Terdiman (p.terdiman@wanadoo.fr).
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 3](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://github.com/Pierre-Terdiman/CoderCorner/tree/main/Code/Strips](https://github.com/Pierre-Terdiman/CoderCorner/tree/main/Code/Strips).
- Licencja: License for Creating efficient triangle strips; SPDX: `LicenseRef-See-Original-Notice`. Komercyjna dystrybucja: REQUIRES_REVIEW.
- Attribution: REQUIRES_REVIEW. Pełny tekst: REQUIRES_REVIEW. Źródła: REQUIRES_REVIEW. Copyleft: REQUIRES_REVIEW.
- Ograniczenia redystrybucji: niestandardowa licencja: indywidualna ocena przed dystrybucją; nie nadawać GPL Tetgen z publicznej strony.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-073 — Crunch

- Wersja: `104`. Autor/właściciel: Copyright (C) 2010-2012 Rich Geldreich and Tenacious Software LLC.
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 3](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://github.com/cedricpinson/crunch](https://github.com/cedricpinson/crunch).
- Licencja: Zlib; SPDX: `Zlib`. Komercyjna dystrybucja: TAK.
- Attribution: dla source TAK; binary według wyjątków. Pełny tekst: dla source TAK; binary według wyjątków. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: zachować oryginalne notices; oznaczyć zmienione źródła gdy wymagane.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-074 — CubeMapGen AMD

- Wersja: `1.66`. Autor/właściciel: (C) 2005 ATI Research, Inc., All rights reserved..
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 3](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://code.google.com/archive/p/cubemapgen/](https://code.google.com/archive/p/cubemapgen/).
- Licencja: BSD-3-Clause; SPDX: `BSD-3-Clause`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-075 — curl

- Wersja: `8.10.1`. Autor/właściciel: Copyright (c) 1996 - 2024, Daniel Stenberg.
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 4](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://curl.se/](https://curl.se/).
- Licencja: curl; SPDX: `curl`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-076 — Cyan4973/xxHash

- Wersja: `0.8.0`. Autor/właściciel: Copyright (c) 2012-2020 Yann Collet.
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 4](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://cyan4973.github.io/xxHash](https://cyan4973.github.io/xxHash).
- Licencja: BSD-2-Clause; SPDX: `BSD-2-Clause`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-077 — DirectXTex texture processing library

- Wersja: `feb2020`. Autor/właściciel: Copyright (c) Microsoft Corporation..
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 4](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://github.com/microsoft/DirectXTex](https://github.com/microsoft/DirectXTex).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-078 — double-conversion

- Wersja: `2.0.1`. Autor/właściciel: Copyright 2006-2012, the V8 project authors. All rights reserved.
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 4](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://github.com/google/double-conversion](https://github.com/google/double-conversion).
- Licencja: BSD-3-Clause; SPDX: `BSD-3-Clause`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-079 — erich666/jgt-code

- Wersja: `20201105-snapshot-b4e004b9`. Autor/właściciel: Copyright (c) 2015 Eric Haines.
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 4](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://github.com/erich666/jgt-code](https://github.com/erich666/jgt-code).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-080 — FLAC - Free Lossless Audio Codec

- Wersja: `1.3.4`. Autor/właściciel: Copyright (C) 2001-2009 Josh Coalson Copyright (C) 2011-2016 Xiph.Org Foundation.
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 4](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [http://flac.sourceforge.net](http://flac.sourceforge.net).
- Licencja: XIPH License (BSD); SPDX: `BSD-3-Clause`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-081 — gitlab.xiph.org/xiph/ogg

- Wersja: `v1.1.1`. Autor/właściciel: THE OggVorbis SOURCE CODE IS COPYRIGHT (C) 1994-2019 by the Xiph.Org Foundation https://www.xiph.org/.
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 4](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://gitlab.xiph.org/xiph/ogg.git](https://gitlab.xiph.org/xiph/ogg.git).
- Licencja: BSD-3-Clause; SPDX: `BSD-3-Clause`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-082 — google-sparsehash

- Wersja: `1.2`. Autor/właściciel: Copyright (c) 1998 - 2007, Google Inc. * All rights reserved.
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 5](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://github.com/sparsehash/sparsehash](https://github.com/sparsehash/sparsehash).
- Licencja: BSD-3-Clause; SPDX: `BSD-3-Clause`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-083 — google/emoji-segmenter 

- Wersja: `0.4.0`. Autor/właściciel: Copyright 2019 Google LLC.
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 5](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://github.com/google/emoji-segmenter](https://github.com/google/emoji-segmenter).
- Licencja: Apache-2.0; SPDX: `Apache-2.0`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-084 — google/UIforETW

- Wersja: `v1.05`. Autor/właściciel: easier/
Copyright 2015 Google Inc. All Rights Reserved.
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 5](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://randomascii.wordpress.com/2015/04/14/uiforetw-windows-performance-made-](https://randomascii.wordpress.com/2015/04/14/uiforetw-windows-performance-made-).
- Licencja: Apache-2.0; SPDX: `Apache-2.0`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-085 — HarfBuzz

- Wersja: `8.0.1`. Autor/właściciel: Copyright © 2010-2022 Google, Inc. Copyright © 2015-2020 Ebrahim Byagowi Copyright © 2019,2020
Facebook, Inc. Copyright © 2012,2015 Mozilla Foundation Copyright © 2011 Codethink Limited Copyright ©
2008,2010 Nokia Corporation and/or its subsidiary(-ies) Copyright © 2009 Keith Stribley Copyright © 2011
Martin Hosken and SIL International Copyright © 2007 Chris Wilson Copyright ©
2005,2006,2020,2021,2022,2023 Behdad Esfahbod Copyright ©
2004,2007,2008,2009,2010,2013,2021,2022,2023 Red Hat, Inc. Copyright © 1998-2005 David Turner and Werner
Lemberg Copyright © 2016 Igalia S.L. Copyright © 2022 Matthias Clasen Copyright © 2018,2021 Khaled Hosny
Copyright © 2018,2019,2020 Adobe, Inc Copyright © 2013-2015 Alexei Podtelezhnikov.
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 5](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [http://harfbuzz.org/](http://harfbuzz.org/).
- Licencja: HarfBuzz Old-MIT License; SPDX: `LicenseRef-HarfBuzz-Old-MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-086 — ICU for C/C++ (ICU4C)

- Wersja: `73.2`. Autor/właściciel: Copyright © 1991-2023 Unicode, Inc. All rights reserved..
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 5](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://github.com/unicode-org/icu/](https://github.com/unicode-org/icu/).
- Licencja: ICU4C License; SPDX: `LicenseRef-ICU4C-See-Notice`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-087 — intel:vtune_profiler 

- Wersja: `2019-update_5`. Autor/właściciel: Copyright (c) 2005-2014 Intel Corporation. All rights reserved.
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 5](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://www.intel.com/content/www/us/en/developer/tools/oneapi/vtune-profiler](https://www.intel.com/content/www/us/en/developer/tools/oneapi/vtune-profiler).
- Licencja: BSD-3-Clause; SPDX: `BSD-3-Clause`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-088 — JCash/voronoi

- Wersja: `v0.9.0`. Autor/właściciel: Copyright (c) 2015 Mathias Westerdahl.
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 6](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://github.com/JCash/voronoi#readme](https://github.com/JCash/voronoi#readme).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-089 — JochenKalmbach/StackWalker 

- Wersja: `1.20`. Autor/właściciel: .git
Copyright (c) 2005 - 2017, Jochen Kalmbach All rights reserved..
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 6](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://github.com/JochenKalmbach/StackWalker](https://github.com/JochenKalmbach/StackWalker).
- Licencja: BSD-3-Clause; SPDX: `BSD-3-Clause`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-090 — libatomic_ops

- Wersja: `7e44a3b8dcf457207d6394e4e52e327189155e4f`. Autor/właściciel: Copyright (c) 1991-1994 by Xerox Corporation. All rights reserved. Copyright (c) 1996-1999 by Silicon Graphics.
All rights reserved. Copyright (c) 1999-2011 Hewlett-Packard Development Company, L.P . Copyright (c) 2005,
2007 Thiemo Seufer Copyright (c) 2007 by NEC LE-IT. All rights reserved. Copyright (c) 2008-2022 Ivan Maidanski
Copyright (c) 2009 Bradley Smith Copyright (c) 2009 by Takashi Yoshii. All rights reserved..
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 6](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://github.com/ivmai/libatomic_ops/](https://github.com/ivmai/libatomic_ops/).
- Licencja: MIT AND Boehm-GC; SPDX: `MIT AND Boehm-GC`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-091 — libjpeg-turbo

- Wersja: `2.1.2`. Autor/właściciel: Copyright (C) 2010, Thomas G. Lane, Guido Vollbeding Copyright (C) 2009-2024 D. R. Commander . All Rights
Reserved. Copyright (C) 2015 Viktor Szathmáry. All Rights Reserved..
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 6](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [http://libjpeg-turbo.virtualgl.org/](http://libjpeg-turbo.virtualgl.org/).
- Licencja: Zlib AND IJG AND BSD-3-Clause; SPDX: `Zlib AND IJG AND BSD-3-Clause`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-092 — libpng

- Wersja: `v1.6.58`. Autor/właściciel: Copyright (c) 1995-2026 The PNG Reference Library Authors. Copyright (c) 2018-2026 Cosmin Truta. Copyright
(c) 2000-2002, 2004, 2006-2018 Glenn Randers-Pehrson. Copyright (c) 1996-1997 Andreas Dilger . Copyright (c)
1995-1996 Guy Eric Schalnat, Group 42, Inc..
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 6](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [http://www.libpng.org/pub/png/libpng.html](http://www.libpng.org/pub/png/libpng.html).
- Licencja: libpng-2.0; SPDX: `libpng-2.0`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-093 — libvpx

- Wersja: `1.3.0`. Autor/właściciel: Copyright (c) 2010, The WebM Project authors. All rights reserved..
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 6](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://github.com/webmproject/libvpx](https://github.com/webmproject/libvpx).
- Licencja: libvpx BSD-3-Clause License with Additional IP Rights Grant (Patents); SPDX: `LicenseRef-See-Original-Notice`. Komercyjna dystrybucja: REQUIRES_REVIEW.
- Attribution: REQUIRES_REVIEW. Pełny tekst: REQUIRES_REVIEW. Źródła: REQUIRES_REVIEW. Copyleft: REQUIRES_REVIEW.
- Ograniczenia redystrybucji: niestandardowa licencja: indywidualna ocena przed dystrybucją; nie nadawać GPL Tetgen z publicznej strony.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-094 — libwebm

- Wersja: `libwebm-1.0.0.26`. Autor/właściciel: Copyright (c) 2010, Google Inc. All rights reserved..
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 7](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://github.com/webmproject/libwebm](https://github.com/webmproject/libwebm).
- Licencja: libwebm BSD-3-Clause License with Additional IP Rights Grant (Patents); SPDX: `LicenseRef-See-Original-Notice`. Komercyjna dystrybucja: REQUIRES_REVIEW.
- Attribution: REQUIRES_REVIEW. Pełny tekst: REQUIRES_REVIEW. Źródła: REQUIRES_REVIEW. Copyleft: REQUIRES_REVIEW.
- Ograniczenia redystrybucji: niestandardowa licencja: indywidualna ocena przed dystrybucją; nie nadawać GPL Tetgen z publicznej strony.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-095 — lz4

- Wersja: `1.9.4`. Autor/właściciel: Copyright (C) 2011-2020, Yann Collet..
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 7](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [http://www.lz4.org](http://www.lz4.org).
- Licencja: BSD-2-Clause; SPDX: `BSD-2-Clause`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-096 — LZMA SDK

- Wersja: `19.00`. Autor/właściciel: Author 2015-04-12 : Igor Pavlov.
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 7](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://www.7-zip.org/sdk.html](https://www.7-zip.org/sdk.html).
- Licencja: Public Domain; SPDX: `LicenseRef-Public-Domain`. Komercyjna dystrybucja: w deklaracji źródła TAK; ocena terytorialna.
- Attribution: brak wymogu w deklaracji. Pełny tekst: zachować dowód deklaracji. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: nie utożsamiać automatycznie z CC0; potwierdzić zakres.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-097 — mbed TLS

- Wersja: `3.6.6`. Autor/właściciel: Copyright The Mbed TLS Contributors.
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 7](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://github.com/Mbed-TLS/mbedtls](https://github.com/Mbed-TLS/mbedtls).
- Licencja: Apache-2.0; SPDX: `Apache-2.0`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-098 — memononen/libtess2

- Wersja: `v1.0.2`. Autor/właściciel: Copyright (C) [dates of first publication] Silicon Graphics, Inc..
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 7](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://github.com/memononen/libtess2](https://github.com/memononen/libtess2).
- Licencja: SGI-B-2.0; SPDX: `SGI-B-2.0`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-099 — meshoptimizer 

- Wersja: `v0.9`. Autor/właściciel: Copyright (c) 2016-2018 Arseny Kapoulkine.
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 7](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://github.com/zeux/meshoptimizer](https://github.com/zeux/meshoptimizer).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-100 — Microsoft.AI.DirectML

- Wersja: `1.13.1`. Autor/właściciel: Copyright (c) Microsoft Corporation..
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 7](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://learn.microsoft.com/en-us/windows/ai/directml/dml-version-history#version-table](https://learn.microsoft.com/en-us/windows/ai/directml/dml-version-history#version-table).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-101 — Microsoft.Direct3D.D3D12

- Wersja: `1.618.1`. Autor/właściciel: Copyright (c) Microsoft Corporation..
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 8](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://www.nuget.org/packages/Microsoft.Direct3D.D3D12/](https://www.nuget.org/packages/Microsoft.Direct3D.D3D12/).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-102 — Microsoft/DirectX-Graphics-Samples

- Wersja: `v1.5-dxr`. Autor/właściciel: Copyright (c) 2015 Microsoft.
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 8](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://github.com/Microsoft/DirectX-Graphics-Samples](https://github.com/Microsoft/DirectX-Graphics-Samples).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-103 — Mono (Unity Fork)

- Wersja: `6000.3.25f1`. Autor/właściciel: Copyright © 2001-2003 Ximian, Inc. Copyright © 2003-2010 Novell, Inc. Copyright © 2012 Xamarin Inc.
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 8](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://github.com/Unity-Technologies/mono](https://github.com/Unity-Technologies/mono).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-104 — musl

- Wersja: `1.1.22`. Autor/właściciel: Copyright © 2005-2014 Rich Felker , et al..
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 8](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://musl.libc.org/](https://musl.libc.org/).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-105 — nemtrif/utfcpp

- Wersja: `v3.2.3`. Autor/właściciel: Copyright 2006 Nemanja Trifunovic.
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 8](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://github.com/nemtrif/utfcpp](https://github.com/nemtrif/utfcpp).
- Licencja: BSL-1.0; SPDX: `BSL-1.0`. Komercyjna dystrybucja: TAK.
- Attribution: dla source TAK; binary według wyjątków. Pełny tekst: dla source TAK; binary według wyjątków. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: zachować oryginalne notices; oznaczyć zmienione źródła gdy wymagane.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-106 — nghttp2

- Wersja: `1.65.0`. Autor/właściciel: Copyright (c) 2012, 2014, 2015, 2016 Tatsuhiro Tsujikawa Copyright (c) 2012, 2014, 2015, 2016 nghttp2
contributors.
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 8](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://nghttp2.org](https://nghttp2.org).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-107 — nothings / stb 

- Wersja: `b42009b3b9d4ca35bc703f5310eedc74f584be58`. Autor/właściciel: Copyright (c) 2017 Sean Barrett.
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 8](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://github.com/nothings/stb](https://github.com/nothings/stb).
- Licencja: Public Domain; SPDX: `LicenseRef-Public-Domain`. Komercyjna dystrybucja: w deklaracji źródła TAK; ocena terytorialna.
- Attribution: brak wymogu w deklaracji. Pełny tekst: zachować dowód deklaracji. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: nie utożsamiać automatycznie z CC0; potwierdzić zakres.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-108 — RadixRedux

- Wersja: `3806219d03fb6abc4f6c99744b55b0d1d161fc73`. Autor/właściciel: Copyright (c) 2018 Pierre Terdiman - http://www.codercorner .com/blog.
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 9](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://github.com/Pierre-Terdiman/RadixRedux](https://github.com/Pierre-Terdiman/RadixRedux).
- Licencja: Zlib; SPDX: `Zlib`. Komercyjna dystrybucja: TAK.
- Attribution: dla source TAK; binary według wyjątków. Pełny tekst: dla source TAK; binary według wyjątków. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: zachować oryginalne notices; oznaczyć zmienione źródła gdy wymagane.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-109 — rapidjson

- Wersja: `version0.1`. Autor/właściciel: Copyright (C) 2015 THL A29 Limited, a Tencent company, and Milo Yip.
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 9](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://code.google.com/archive/p/rapidjson/downloads](https://code.google.com/archive/p/rapidjson/downloads).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-110 — recastnavigation

- Wersja: `1.4`. Autor/właściciel: Copyright (c) 2009 Mikko Mononen memon@inside.org.
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 9](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://code.google.com/archive/p/recastnavigation/downloads](https://code.google.com/archive/p/recastnavigation/downloads).
- Licencja: Zlib; SPDX: `Zlib`. Komercyjna dystrybucja: TAK.
- Attribution: dla source TAK; binary według wyjątków. Pełny tekst: dla source TAK; binary według wyjątków. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: zachować oryginalne notices; oznaczyć zmienione źródła gdy wymagane.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-111 — renderdoc

- Wersja: `v0.26`. Autor/właściciel: Copyright (c) 2015 Baldur Karlsson.
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 9](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://github.com/baldurk/renderdoc](https://github.com/baldurk/renderdoc).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-112 — smhasher 

- Wersja: `20160109-snapshot-61a0530f`. Autor/właściciel: Author Austin Appleby.
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 9](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://github.com/aappleby/smhasher](https://github.com/aappleby/smhasher).
- Licencja: Public Domain; SPDX: `LicenseRef-Public-Domain`. Komercyjna dystrybucja: w deklaracji źródła TAK; ocena terytorialna.
- Attribution: brak wymogu w deklaracji. Pełny tekst: zachować dowód deklaracji. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: nie utożsamiać automatycznie z CC0; potwierdzić zakres.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-113 — smol-v

- Wersja: `4b52c165c13763051a18e80ffbc2ee436314ceb2`. Autor/właściciel: Authored 2016-2020 by Aras Pranckevicius.
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 9](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://github.com/aras-p/smol-v](https://github.com/aras-p/smol-v).
- Licencja: Public Domain; SPDX: `LicenseRef-Public-Domain`. Komercyjna dystrybucja: w deklaracji źródła TAK; ocena terytorialna.
- Attribution: brak wymogu w deklaracji. Pełny tekst: zachować dowód deklaracji. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: nie utożsamiać automatycznie z CC0; potwierdzić zakres.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-114 — SpookyHash

- Wersja: `August 5th 2012`. Autor/właściciel: Author Bob Jenkins.
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 9](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [http://burtleburtle.net/bob/hash/spooky.html](http://burtleburtle.net/bob/hash/spooky.html).
- Licencja: Public Domain; SPDX: `LicenseRef-Public-Domain`. Komercyjna dystrybucja: w deklaracji źródła TAK; ocena terytorialna.
- Attribution: brak wymogu w deklaracji. Pełny tekst: zachować dowód deklaracji. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: nie utożsamiać automatycznie z CC0; potwierdzić zakres.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-115 — SQLite

- Wersja: `3.50.0`. Autor/właściciel: SQLite code authors.
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 10](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [http://sqlite.org/](http://sqlite.org/).
- Licencja: blessing; SPDX: `blessing`. Komercyjna dystrybucja: w deklaracji źródła TAK; ocena terytorialna.
- Attribution: brak wymogu w deklaracji. Pełny tekst: zachować dowód deklaracji. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: nie utożsamiać automatycznie z CC0; potwierdzić zakres.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-116 — stbrumme/crc32

- Wersja: `crc32_v5`. Autor/właściciel: Copyright (c) 2011-2015 Stephan Brumme. All rights reserved..
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 10](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://github.com/stbrumme/crc32](https://github.com/stbrumme/crc32).
- Licencja: Zlib; SPDX: `Zlib`. Komercyjna dystrybucja: TAK.
- Attribution: dla source TAK; binary według wyjątków. Pełny tekst: dla source TAK; binary według wyjątków. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: zachować oryginalne notices; oznaczyć zmienione źródła gdy wymagane.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-117 — The FreeType Project

- Wersja: `2.13.3`. Autor/właściciel: Copyright 1996-2002, 2006 by David Turner , Robert Wilhelm, and Werner Lemberg.
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 10](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://download.savannah.gnu.org/releases/freetype/](https://download.savannah.gnu.org/releases/freetype/).
- Licencja: FTL; SPDX: `FTL`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-118 — tinyexr 

- Wersja: `v1.0.0`. Autor/właściciel: Copyright (c) 2014 - 2016, Syoyo Fujita Copyright (c) 2002, Industrial Light & Magic, a division of Lucas Digital
Ltd. LLC.
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 10](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://github.com/syoyo/tinyexr](https://github.com/syoyo/tinyexr).
- Licencja: BSD-3-Clause; SPDX: `BSD-3-Clause`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-119 — TLSF

- Wersja: `3.1`. Autor/właściciel: Copyright (c) 2006-2016, Matthew Conte.
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 10](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://github.com/mattconte/tlsf/blob/master/tlsf.h](https://github.com/mattconte/tlsf/blob/master/tlsf.h).
- Licencja: BSD-3-Clause; SPDX: `BSD-3-Clause`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-120 — udis86

- Wersja: `v1.7.2`. Autor/właściciel: Copyright (c) 2002-2012, Vivek Thampi <vivek.mt@gmail.com>.
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 10](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [http://sourceforge.net/projects/udis86](http://sourceforge.net/projects/udis86).
- Licencja: BSD-2-Clause; SPDX: `BSD-2-Clause`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-121 — UnitTest++

- Wersja: `1.4`. Autor/właściciel: Copyright (c) 2006 Noel Llopis and Charles Nicholson.
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 10](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://github.com/unittest-cpp/unittest-cpp](https://github.com/unittest-cpp/unittest-cpp).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-122 — Unity-Technologies/HLSLcc

- Wersja: `20200923-snapshot-3ea1fcd6`. Autor/właściciel: Copyright (c) 2012 James Jones Copyright (c) 2014-2016 Unity Technologies, All Rights Reserved Copyright (c)
2002-2008 Paul Hsieh, All rights reserved.
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 11](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://github.com/Unity-Technologies/HLSLcc](https://github.com/Unity-Technologies/HLSLcc).
- Licencja: MIT AND BSD-3-Clause; SPDX: `MIT AND BSD-3-Clause`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-123 — videoInput

- Wersja: `Legacy-0.1995`. Autor/właściciel: Author Theodore Watson theo.watson@gmail.com.
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 11](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://github.com/ofTheo/videoInput](https://github.com/ofTheo/videoInput).
- Licencja: Public Domain; SPDX: `LicenseRef-Public-Domain`. Komercyjna dystrybucja: w deklaracji źródła TAK; ocena terytorialna.
- Attribution: brak wymogu w deklaracji. Pełny tekst: zachować dowód deklaracji. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: nie utożsamiać automatycznie z CC0; potwierdzić zakres.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-124 — VRPN

- Wersja: `version_07.31`. Autor/właściciel: Copyright Iowa State University 2013. Copyright University of North Carolina at Chapel Hill 2011.
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 11](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://github.com/vrpn/vrpn](https://github.com/vrpn/vrpn).
- Licencja: BSL-1.0; SPDX: `BSL-1.0`. Komercyjna dystrybucja: TAK.
- Attribution: dla source TAK; binary według wyjątków. Pełny tekst: dla source TAK; binary według wyjątków. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: zachować oryginalne notices; oznaczyć zmienione źródła gdy wymagane.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-125 — Vulkan-Headers

- Wersja: `v1.3.268`. Autor/właściciel: Copyright (c) 2015-2023 The Khronos Group Inc..
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 11](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://github.com/KhronosGroup/vulkan-headers.git](https://github.com/KhronosGroup/vulkan-headers.git).
- Licencja: Apache-2.0; SPDX: `Apache-2.0`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-126 — yoga-layout

- Wersja: `1.7.0`. Autor/właściciel: Copyright (c) 2014-present, Facebook, Inc..
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 11](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [https://github.com/facebook/yoga](https://github.com/facebook/yoga).
- Licencja: BSD-3-Clause; SPDX: `BSD-3-Clause`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-127 — zlib

- Wersja: `1.3`. Autor/właściciel: (C) 1995-2022 Jean-loup Gailly and Mark Adler.
- Lokalizacja: `UnityPlayer/runtime Windows; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 11](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Mono_6000_3_25f1_09f465ccac/Player_Windows_Mono_6000_3_25f1_09f465ccac.pdf); component URL: [http://www.zlib.net/](http://www.zlib.net/).
- Licencja: Zlib; SPDX: `Zlib`. Komercyjna dystrybucja: TAK.
- Attribution: dla source TAK; binary według wyjątków. Pełny tekst: dla source TAK; binary według wyjątków. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: zachować oryginalne notices; oznaczyć zmienione źródła gdy wymagane.
- Android: patrz osobne zestawienie platformy; Windows: TAK warunkowo w runtime Unity; WebGL: patrz osobne zestawienie platformy. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-128 — Tetgen

- Wersja: `1.4`. Autor/właściciel: Copyright (c) WEIERSTRASS INSTITUTE FOR APPLIED ANALYSIS AND STOCHASTICS.
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 2](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [http://wias-berlin.de/software/index.jsp?id=TetGen&lang=1](http://wias-berlin.de/software/index.jsp?id=TetGen&lang=1).
- Licencja: Tetgen Proprietary License; SPDX: `LicenseRef-Tetgen-Proprietary`. Komercyjna dystrybucja: REQUIRES_REVIEW.
- Attribution: REQUIRES_REVIEW. Pełny tekst: REQUIRES_REVIEW. Źródła: REQUIRES_REVIEW. Copyleft: REQUIRES_REVIEW.
- Ograniczenia redystrybucji: niestandardowa licencja: indywidualna ocena przed dystrybucją; nie nadawać GPL Tetgen z publicznej strony.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-129 — astc-encoder 

- Wersja: `4.3.0`. Autor/właściciel: Copyright © 2013-2022, Arm Limited and contributors. All rights reserved..
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 2](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [https://github.com/ARM-software/astc-encoder](https://github.com/ARM-software/astc-encoder).
- Licencja: Apache-2.0; SPDX: `Apache-2.0`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-130 — Boehm-Demers-Weiser Garbage Collector 

- Wersja: `326b5c5fb3b8b5023edc93da07e98e4bfda492df`. Autor/właściciel: Copyright (c) 1988, 1989 Hans-J. Boehm, Alan J. Demers Copyright (c) 1991-1996 by Xerox Corporation. All rights
reserved. Copyright (c) 1996-1999 by Silicon Graphics. All rights reserved. Copyright (c) 1999-2011 by Hewlett-
Packard Development Company. The files pthread_stop_world.c and pthread_support.c are also Copyright (c)
1998 by Fergus Henderson. All rights reserved. The files Makefile.am, and configure.in are Copyright (c) 2001 by
Red Hat Inc. All rights reserved..
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 2](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [https://github.com/Unity-Technologies/bdwgc/blob/unity-master/README.md#copyright](https://github.com/Unity-Technologies/bdwgc/blob/unity-master/README.md#copyright).
- Licencja: Boehm-GC; SPDX: `Boehm-GC`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-131 — Boost C++ Libraries - boost

- Wersja: `1.64.0`. Autor/właściciel: (C) Copyright Chuck Allison and Jeremy Siek 2001, 2002. (C) Copyright Rani Sharoni 2003..
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 2](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [https://www.boost.org/](https://www.boost.org/).
- Licencja: BSL-1.0; SPDX: `BSL-1.0`. Komercyjna dystrybucja: TAK.
- Attribution: dla source TAK; binary według wyjątków. Pełny tekst: dla source TAK; binary według wyjątków. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: zachować oryginalne notices; oznaczyć zmienione źródła gdy wymagane.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-132 — Box2D

- Wersja: `v2.4.0`. Autor/właściciel: Copyright (c) 2019 Erin Catto.
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 2](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [https://code.google.com/archive/p/box2d/downloads](https://code.google.com/archive/p/box2d/downloads).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-133 — Box2D

- Wersja: `v3.1.1`. Autor/właściciel: Copyright (c) 2022 Erin Catto.
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 2](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [https://code.google.com/archive/p/box2d/downloads](https://code.google.com/archive/p/box2d/downloads).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-134 — brotli

- Wersja: `1.0.9`. Autor/właściciel: Copyright (c) 2009, 2010, 2013-2016 by the Brotli Authors..
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 3](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [https://github.com/google/brotli](https://github.com/google/brotli).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-135 — cityhash

- Wersja: `1.0.3`. Autor/właściciel: NEWS
Copyright (c) 2011 Google, Inc..
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 3](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [https://github.com/google/cityhash/blob/00b9287e8c1255b5922ef90e304d5287361b2c2a/](https://github.com/google/cityhash/blob/00b9287e8c1255b5922ef90e304d5287361b2c2a/).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-136 — Clipper 

- Wersja: `6.2.1`. Autor/właściciel: Copyright © 2010-2014 Angus Johnson.
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 3](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [https://www.nuget.org/packages/Clipper/](https://www.nuget.org/packages/Clipper/).
- Licencja: BSL-1.0; SPDX: `BSL-1.0`. Komercyjna dystrybucja: TAK.
- Attribution: dla source TAK; binary według wyjątków. Pełny tekst: dla source TAK; binary według wyjątków. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: zachować oryginalne notices; oznaczyć zmienione źródła gdy wymagane.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-137 — Creating efficient triangle strips

- Wersja: `2.0`. Autor/właściciel: (C) 2000, Pierre Terdiman (p.terdiman@wanadoo.fr).
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 3](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [https://github.com/Pierre-Terdiman/CoderCorner/tree/main/Code/Strips](https://github.com/Pierre-Terdiman/CoderCorner/tree/main/Code/Strips).
- Licencja: License for Creating efficient triangle strips; SPDX: `LicenseRef-See-Original-Notice`. Komercyjna dystrybucja: REQUIRES_REVIEW.
- Attribution: REQUIRES_REVIEW. Pełny tekst: REQUIRES_REVIEW. Źródła: REQUIRES_REVIEW. Copyleft: REQUIRES_REVIEW.
- Ograniczenia redystrybucji: niestandardowa licencja: indywidualna ocena przed dystrybucją; nie nadawać GPL Tetgen z publicznej strony.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-138 — Crunch

- Wersja: `104`. Autor/właściciel: Copyright (C) 2010-2012 Rich Geldreich and Tenacious Software LLC.
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 3](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [https://github.com/cedricpinson/crunch](https://github.com/cedricpinson/crunch).
- Licencja: Zlib; SPDX: `Zlib`. Komercyjna dystrybucja: TAK.
- Attribution: dla source TAK; binary według wyjątków. Pełny tekst: dla source TAK; binary według wyjątków. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: zachować oryginalne notices; oznaczyć zmienione źródła gdy wymagane.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-139 — CubeMapGen AMD

- Wersja: `1.66`. Autor/właściciel: (C) 2005 ATI Research, Inc., All rights reserved..
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 3](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [https://code.google.com/archive/p/cubemapgen/](https://code.google.com/archive/p/cubemapgen/).
- Licencja: BSD-3-Clause; SPDX: `BSD-3-Clause`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-140 — Cyan4973/xxHash

- Wersja: `0.8.0`. Autor/właściciel: Copyright (c) 2012-2020 Yann Collet.
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 3](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [https://cyan4973.github.io/xxHash](https://cyan4973.github.io/xxHash).
- Licencja: BSD-2-Clause; SPDX: `BSD-2-Clause`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-141 — dawn/dawn

- Wersja: `1`. Autor/właściciel: Copyright 2017-2024 The Dawn & Tint Authors.
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 4](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [https://github.com/google/dawn](https://github.com/google/dawn).
- Licencja: BSD-3-Clause; SPDX: `BSD-3-Clause`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-142 — DirectXTex texture processing library

- Wersja: `feb2020`. Autor/właściciel: Copyright (c) Microsoft Corporation..
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 4](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [https://github.com/microsoft/DirectXTex](https://github.com/microsoft/DirectXTex).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-143 — double-conversion

- Wersja: `2.0.1`. Autor/właściciel: Copyright 2006-2012, the V8 project authors. All rights reserved.
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 4](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [https://github.com/google/double-conversion](https://github.com/google/double-conversion).
- Licencja: BSD-3-Clause; SPDX: `BSD-3-Clause`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-144 — emscripten-core/emscripten

- Wersja: `3.1.38`. Autor/właściciel: Copyright (c) 2010-2014 Emscripten authors.
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 4](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [https://github.com/emscripten-core/emscripten](https://github.com/emscripten-core/emscripten).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-145 — erich666/jgt-code

- Wersja: `20201105-snapshot-b4e004b9`. Autor/właściciel: Copyright (c) 2015 Eric Haines.
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 4](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [https://github.com/erich666/jgt-code](https://github.com/erich666/jgt-code).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-146 — FLAC - Free Lossless Audio Codec

- Wersja: `1.3.4`. Autor/właściciel: Copyright (C) 2001-2009 Josh Coalson Copyright (C) 2011-2016 Xiph.Org Foundation.
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 4](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [http://flac.sourceforge.net](http://flac.sourceforge.net).
- Licencja: XIPH License (BSD); SPDX: `BSD-3-Clause`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-147 — google-sparsehash

- Wersja: `1.2`. Autor/właściciel: Copyright (c) 1998 - 2007, Google Inc. * All rights reserved.
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 4](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [https://github.com/sparsehash/sparsehash](https://github.com/sparsehash/sparsehash).
- Licencja: BSD-3-Clause; SPDX: `BSD-3-Clause`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-148 — google/emoji-segmenter 

- Wersja: `0.4.0`. Autor/właściciel: Copyright 2019 Google LLC.
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 5](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [https://github.com/google/emoji-segmenter](https://github.com/google/emoji-segmenter).
- Licencja: Apache-2.0; SPDX: `Apache-2.0`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-149 — google/UIforETW

- Wersja: `v1.05`. Autor/właściciel: easier/
Copyright 2015 Google Inc. All Rights Reserved.
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 5](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [https://randomascii.wordpress.com/2015/04/14/uiforetw-windows-performance-made-](https://randomascii.wordpress.com/2015/04/14/uiforetw-windows-performance-made-).
- Licencja: Apache-2.0; SPDX: `Apache-2.0`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-150 — HarfBuzz

- Wersja: `8.0.1`. Autor/właściciel: Copyright © 2010-2022 Google, Inc. Copyright © 2015-2020 Ebrahim Byagowi Copyright © 2019,2020
Facebook, Inc. Copyright © 2012,2015 Mozilla Foundation Copyright © 2011 Codethink Limited Copyright ©
2008,2010 Nokia Corporation and/or its subsidiary(-ies) Copyright © 2009 Keith Stribley Copyright © 2011
Martin Hosken and SIL International Copyright © 2007 Chris Wilson Copyright ©
2005,2006,2020,2021,2022,2023 Behdad Esfahbod Copyright ©
2004,2007,2008,2009,2010,2013,2021,2022,2023 Red Hat, Inc. Copyright © 1998-2005 David Turner and Werner
Lemberg Copyright © 2016 Igalia S.L. Copyright © 2022 Matthias Clasen Copyright © 2018,2021 Khaled Hosny
Copyright © 2018,2019,2020 Adobe, Inc Copyright © 2013-2015 Alexei Podtelezhnikov.
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 5](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [http://harfbuzz.org/](http://harfbuzz.org/).
- Licencja: HarfBuzz Old-MIT License; SPDX: `LicenseRef-HarfBuzz-Old-MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-151 — ICU for C/C++ (ICU4C)

- Wersja: `73.2`. Autor/właściciel: Copyright © 1991-2023 Unicode, Inc. All rights reserved..
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 5](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [https://github.com/unicode-org/icu/](https://github.com/unicode-org/icu/).
- Licencja: ICU4C License; SPDX: `LicenseRef-ICU4C-See-Notice`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-152 — JCash/voronoi

- Wersja: `v0.9.0`. Autor/właściciel: Copyright (c) 2015 Mathias Westerdahl.
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 5](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [https://github.com/JCash/voronoi#readme](https://github.com/JCash/voronoi#readme).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-153 — libatomic_ops

- Wersja: `7e44a3b8dcf457207d6394e4e52e327189155e4f`. Autor/właściciel: Copyright (c) 1991-1994 by Xerox Corporation. All rights reserved. Copyright (c) 1996-1999 by Silicon Graphics.
All rights reserved. Copyright (c) 1999-2011 Hewlett-Packard Development Company, L.P . Copyright (c) 2005,
2007 Thiemo Seufer Copyright (c) 2007 by NEC LE-IT. All rights reserved. Copyright (c) 2008-2022 Ivan Maidanski
Copyright (c) 2009 Bradley Smith Copyright (c) 2009 by Takashi Yoshii. All rights reserved..
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 5](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [https://github.com/ivmai/libatomic_ops/](https://github.com/ivmai/libatomic_ops/).
- Licencja: MIT AND Boehm-GC; SPDX: `MIT AND Boehm-GC`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-154 — libjpeg-turbo

- Wersja: `2.1.2`. Autor/właściciel: Copyright (C) 2010, Thomas G. Lane, Guido Vollbeding Copyright (C) 2009-2024 D. R. Commander . All Rights
Reserved. Copyright (C) 2015 Viktor Szathmáry. All Rights Reserved..
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 6](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [http://libjpeg-turbo.virtualgl.org/](http://libjpeg-turbo.virtualgl.org/).
- Licencja: Zlib AND IJG AND BSD-3-Clause; SPDX: `Zlib AND IJG AND BSD-3-Clause`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-155 — libpng

- Wersja: `v1.6.58`. Autor/właściciel: Copyright (c) 1995-2026 The PNG Reference Library Authors. Copyright (c) 2018-2026 Cosmin Truta. Copyright
(c) 2000-2002, 2004, 2006-2018 Glenn Randers-Pehrson. Copyright (c) 1996-1997 Andreas Dilger . Copyright (c)
1995-1996 Guy Eric Schalnat, Group 42, Inc..
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 6](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [http://www.libpng.org/pub/png/libpng.html](http://www.libpng.org/pub/png/libpng.html).
- Licencja: libpng-2.0; SPDX: `libpng-2.0`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-156 — lz4

- Wersja: `1.9.4`. Autor/właściciel: Copyright (C) 2011-2020, Yann Collet..
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 6](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [http://www.lz4.org](http://www.lz4.org).
- Licencja: BSD-2-Clause; SPDX: `BSD-2-Clause`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-157 — LZMA SDK

- Wersja: `19.00`. Autor/właściciel: Author 2015-04-12 : Igor Pavlov.
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 6](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [https://www.7-zip.org/sdk.html](https://www.7-zip.org/sdk.html).
- Licencja: Public Domain; SPDX: `LicenseRef-Public-Domain`. Komercyjna dystrybucja: w deklaracji źródła TAK; ocena terytorialna.
- Attribution: brak wymogu w deklaracji. Pełny tekst: zachować dowód deklaracji. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: nie utożsamiać automatycznie z CC0; potwierdzić zakres.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-158 — memononen/libtess2

- Wersja: `v1.0.2`. Autor/właściciel: Copyright (C) [dates of first publication] Silicon Graphics, Inc..
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 6](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [https://github.com/memononen/libtess2](https://github.com/memononen/libtess2).
- Licencja: SGI-B-2.0; SPDX: `SGI-B-2.0`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-159 — meshoptimizer 

- Wersja: `v0.9`. Autor/właściciel: Copyright (c) 2016-2018 Arseny Kapoulkine.
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 6](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [https://github.com/zeux/meshoptimizer](https://github.com/zeux/meshoptimizer).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-160 — Microsoft/DirectX-Graphics-Samples

- Wersja: `v1.5-dxr`. Autor/właściciel: Copyright (c) 2015 Microsoft.
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 6](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [https://github.com/Microsoft/DirectX-Graphics-Samples](https://github.com/Microsoft/DirectX-Graphics-Samples).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-161 — Mono (Unity Fork)

- Wersja: `6000.3.25f1`. Autor/właściciel: Copyright © 2001-2003 Ximian, Inc. Copyright © 2003-2010 Novell, Inc. Copyright © 2012 Xamarin Inc.
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 7](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [https://github.com/Unity-Technologies/mono](https://github.com/Unity-Technologies/mono).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-162 — musl

- Wersja: `1.1.22`. Autor/właściciel: Copyright © 2005-2014 Rich Felker , et al..
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 7](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [https://musl.libc.org/](https://musl.libc.org/).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-163 — nemtrif/utfcpp

- Wersja: `v3.2.3`. Autor/właściciel: Copyright 2006 Nemanja Trifunovic.
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 7](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [https://github.com/nemtrif/utfcpp](https://github.com/nemtrif/utfcpp).
- Licencja: BSL-1.0; SPDX: `BSL-1.0`. Komercyjna dystrybucja: TAK.
- Attribution: dla source TAK; binary według wyjątków. Pełny tekst: dla source TAK; binary według wyjątków. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: zachować oryginalne notices; oznaczyć zmienione źródła gdy wymagane.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-164 — nothings / stb 

- Wersja: `b42009b3b9d4ca35bc703f5310eedc74f584be58`. Autor/właściciel: Copyright (c) 2017 Sean Barrett.
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 7](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [https://github.com/nothings/stb](https://github.com/nothings/stb).
- Licencja: Public Domain; SPDX: `LicenseRef-Public-Domain`. Komercyjna dystrybucja: w deklaracji źródła TAK; ocena terytorialna.
- Attribution: brak wymogu w deklaracji. Pełny tekst: zachować dowód deklaracji. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: nie utożsamiać automatycznie z CC0; potwierdzić zakres.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-165 — RadixRedux

- Wersja: `3806219d03fb6abc4f6c99744b55b0d1d161fc73`. Autor/właściciel: Copyright (c) 2018 Pierre Terdiman - http://www.codercorner .com/blog.
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 7](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [https://github.com/Pierre-Terdiman/RadixRedux](https://github.com/Pierre-Terdiman/RadixRedux).
- Licencja: Zlib; SPDX: `Zlib`. Komercyjna dystrybucja: TAK.
- Attribution: dla source TAK; binary według wyjątków. Pełny tekst: dla source TAK; binary według wyjątków. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: zachować oryginalne notices; oznaczyć zmienione źródła gdy wymagane.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-166 — rapidjson

- Wersja: `version0.1`. Autor/właściciel: Copyright (C) 2015 THL A29 Limited, a Tencent company, and Milo Yip.
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 7](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [https://code.google.com/archive/p/rapidjson/downloads](https://code.google.com/archive/p/rapidjson/downloads).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-167 — recastnavigation

- Wersja: `1.4`. Autor/właściciel: Copyright (c) 2009 Mikko Mononen memon@inside.org.
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 7](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [https://code.google.com/archive/p/recastnavigation/downloads](https://code.google.com/archive/p/recastnavigation/downloads).
- Licencja: Zlib; SPDX: `Zlib`. Komercyjna dystrybucja: TAK.
- Attribution: dla source TAK; binary według wyjątków. Pełny tekst: dla source TAK; binary według wyjątków. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: zachować oryginalne notices; oznaczyć zmienione źródła gdy wymagane.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-168 — renderdoc

- Wersja: `v0.26`. Autor/właściciel: Copyright (c) 2015 Baldur Karlsson.
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 8](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [https://github.com/baldurk/renderdoc](https://github.com/baldurk/renderdoc).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-169 — SHA-1 in C

- Wersja: `1`. Autor/właściciel: Authors Steve Reid. James H. Brown. Public domain..
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 8](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [https://www.funet.fi/pub/crypt/hash/sha/](https://www.funet.fi/pub/crypt/hash/sha/).
- Licencja: Public Domain; SPDX: `LicenseRef-Public-Domain`. Komercyjna dystrybucja: w deklaracji źródła TAK; ocena terytorialna.
- Attribution: brak wymogu w deklaracji. Pełny tekst: zachować dowód deklaracji. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: nie utożsamiać automatycznie z CC0; potwierdzić zakres.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-170 — smhasher 

- Wersja: `20160109-snapshot-61a0530f`. Autor/właściciel: Author Austin Appleby.
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 8](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [https://github.com/aappleby/smhasher](https://github.com/aappleby/smhasher).
- Licencja: Public Domain; SPDX: `LicenseRef-Public-Domain`. Komercyjna dystrybucja: w deklaracji źródła TAK; ocena terytorialna.
- Attribution: brak wymogu w deklaracji. Pełny tekst: zachować dowód deklaracji. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: nie utożsamiać automatycznie z CC0; potwierdzić zakres.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-171 — SpookyHash

- Wersja: `August 5th 2012`. Autor/właściciel: Author Bob Jenkins.
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 8](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [http://burtleburtle.net/bob/hash/spooky.html](http://burtleburtle.net/bob/hash/spooky.html).
- Licencja: Public Domain; SPDX: `LicenseRef-Public-Domain`. Komercyjna dystrybucja: w deklaracji źródła TAK; ocena terytorialna.
- Attribution: brak wymogu w deklaracji. Pełny tekst: zachować dowód deklaracji. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: nie utożsamiać automatycznie z CC0; potwierdzić zakres.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-172 — The FreeType Project

- Wersja: `2.13.3`. Autor/właściciel: Copyright 1996-2002, 2006 by David Turner , Robert Wilhelm, and Werner Lemberg.
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 8](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [https://download.savannah.gnu.org/releases/freetype/](https://download.savannah.gnu.org/releases/freetype/).
- Licencja: FTL; SPDX: `FTL`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-173 — tinyexr 

- Wersja: `v1.0.0`. Autor/właściciel: Copyright (c) 2014 - 2016, Syoyo Fujita Copyright (c) 2002, Industrial Light & Magic, a division of Lucas Digital
Ltd. LLC.
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 8](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [https://github.com/syoyo/tinyexr](https://github.com/syoyo/tinyexr).
- Licencja: BSD-3-Clause; SPDX: `BSD-3-Clause`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-174 — TLSF

- Wersja: `3.1`. Autor/właściciel: Copyright (c) 2006-2016, Matthew Conte.
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 8](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [https://github.com/mattconte/tlsf/blob/master/tlsf.h](https://github.com/mattconte/tlsf/blob/master/tlsf.h).
- Licencja: BSD-3-Clause; SPDX: `BSD-3-Clause`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-175 — UglifyJS

- Wersja: `3.17.0`. Autor/właściciel: .net/uglifyjs/
Copyright 2012-2019 (c) Mihai Bazon <mihai.bazon@gmail.com>.
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 9](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [http://lisperator](http://lisperator).
- Licencja: BSD-2-Clause; SPDX: `BSD-2-Clause`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-176 — UnitTest++

- Wersja: `1.4`. Autor/właściciel: Copyright (c) 2006 Noel Llopis and Charles Nicholson.
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 9](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [https://github.com/unittest-cpp/unittest-cpp](https://github.com/unittest-cpp/unittest-cpp).
- Licencja: MIT; SPDX: `MIT`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-177 — Unity-Technologies/HLSLcc

- Wersja: `20200923-snapshot-3ea1fcd6`. Autor/właściciel: Copyright (c) 2012 James Jones Copyright (c) 2014-2016 Unity Technologies, All Rights Reserved Copyright (c)
2002-2008 Paul Hsieh, All rights reserved.
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 9](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [https://github.com/Unity-Technologies/HLSLcc](https://github.com/Unity-Technologies/HLSLcc).
- Licencja: MIT AND BSD-3-Clause; SPDX: `MIT AND BSD-3-Clause`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-178 — yoga-layout

- Wersja: `1.7.0`. Autor/właściciel: Copyright (c) 2014-present, Facebook, Inc..
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 9](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [https://github.com/facebook/yoga](https://github.com/facebook/yoga).
- Licencja: BSD-3-Clause; SPDX: `BSD-3-Clause`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ENGINE-179 — zlib

- Wersja: `1.3`. Autor/właściciel: (C) 1995-2022 Jean-loup Gailly and Mark Adler.
- Lokalizacja: `UnityPlayer/runtime WebGL; poza Assets, w buildzie silnika`. Źródło: [oficjalny Player notice, str. 9](https://storage.googleapis.com/live-platform-resources-prd/templates/assets/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e/Player_Windows_Web_GL_IL_2_CPP_6000_3_25f1_989b80ee8e.pdf); component URL: [http://www.zlib.net/](http://www.zlib.net/).
- Licencja: Zlib; SPDX: `Zlib`. Komercyjna dystrybucja: TAK.
- Attribution: dla source TAK; binary według wyjątków. Pełny tekst: dla source TAK; binary według wyjątków. Źródła: NIE. Copyleft: NIE.
- Ograniczenia redystrybucji: zachować oryginalne notices; oznaczyć zmienione źródła gdy wymagane.
- Android: patrz osobne zestawienie platformy; Windows: patrz osobne zestawienie platformy; WebGL: TAK warunkowo w runtime Unity. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. Nie ustalono indywidualnego udziału po strippingu. Teksty open source: [OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt). Tetgen ma licencję negocjowaną Unity, nie ustaloną dla niezależnej redystrybucji.

### ANDROID-01 — androidx.games:games-frame-pacing

- Wersja: `2.1.2`. Autor/właściciel: Android Open Source Project (licencja w POM).
- Lokalizacja: `Library/Bee/Android/Prj/IL2CPP/Gradle/unityLibrary/build.gradle; Library/GradleCache`. Źródło: lokalny POM i AAR; Google Maven.
- Licencja: Apache 2.0; SPDX: `Apache-2.0`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: TAK; Windows: N/D; WebGL: N/D. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_NOTICE**. POM bez dependencies; sprawdzić finalny graf Gradle, META-INF notices i natywne .so. Apache: OpenSource/Apache-2.0.txt. Pozostałe AndroidX z silnika w ENGINE; cache sam nie dowodzi aktywnej zależności.

### TOOL-01 — Temurin OpenJDK

- Wersja: `17.0.18+8`. Autor/właściciel: Eclipse Adoptium.
- Lokalizacja: `AndroidPlayer/OpenJDK/release; legal/java.base/LICENSE`. Źródło: instalacja Unity Editor i generated Gradle; Other/TOOLCHAIN.md.
- Licencja: GPL-2.0-only WITH Classpath-exception-2.0; SPDX: `GPL-2.0-only WITH Classpath-exception-2.0`. Komercyjna dystrybucja: TAK na warunkach GPLv2 i Classpath Exception; nie dystrybuowano JDK z grą.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: wymagany przy niezależnej redystrybucji JDK; tutaj nie dołączono, ponieważ JDK jest build-only. Źródła: przy dystrybucji JDK wymagane odpowiednie źródła/GPL obowiązki; samo użycie kompilatora nie wymaga udostępnienia kodu gry. Copyleft: TAK dla JDK, z Classpath Exception dla określonego łączenia.
- Ograniczenia redystrybucji: GPLv2, Classpath Exception i dodatkowe third-party terms w OpenJDK/legal; zachować notices oraz pełne teksty/źródła przy niezależnej dystrybucji JDK. Do gry nie dołączać JDK.
- Android: narzędzie build-only, niewysyłane graczowi; Windows: N/D w paczce gry; WebGL: N/D w paczce gry. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Dystrybucja gry nie jest dystrybucją całego toolchain. TAK; narzędzie budowania, nie bundlowane u gracza. Nie kopiować JDK/SDK/NDK/Gradle do publicznego instalatora.

### TOOL-02 — Gradle

- Wersja: `9.3.1`. Autor/właściciel: Gradle authors.
- Lokalizacja: `AndroidPlayer/Tools/gradle/lib/gradle-launcher-9.3.1.jar`. Źródło: instalacja Unity Editor i generated Gradle; Other/TOOLCHAIN.md.
- Licencja: Apache-2.0; SPDX: `Apache-2.0`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: build/runtime według zakresu; Windows: build/runtime według zakresu; WebGL: build/runtime według zakresu. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Dystrybucja gry nie jest dystrybucją całego toolchain. TAK; narzędzie budowania. Nie kopiować JDK/SDK/NDK/Gradle do publicznego instalatora.

### TOOL-03 — Android Gradle Plugin

- Wersja: `9.0.0`. Autor/właściciel: Android Open Source Project.
- Lokalizacja: `Library/Bee/Android/Prj/IL2CPP/Gradle/build.gradle`. Źródło: instalacja Unity Editor i generated Gradle; Other/TOOLCHAIN.md.
- Licencja: Apache-2.0; SPDX: `Apache-2.0`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: build/runtime według zakresu; Windows: build/runtime według zakresu; WebGL: build/runtime według zakresu. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Dystrybucja gry nie jest dystrybucją całego toolchain. TAK; narzędzie budowania. Nie kopiować JDK/SDK/NDK/Gradle do publicznego instalatora.

### TOOL-04 — Android SDK Build Tools

- Wersja: `36.0.0`. Autor/właściciel: Google.
- Lokalizacja: `AndroidPlayer/SDK/build-tools/36.0.0`. Źródło: instalacja Unity Editor i generated Gradle; Other/TOOLCHAIN.md.
- Licencja: LicenseRef-Android-SDK-Terms; SPDX: `LicenseRef-Android-SDK-Terms`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: build/runtime według zakresu; Windows: build/runtime według zakresu; WebGL: build/runtime według zakresu. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Dystrybucja gry nie jest dystrybucją całego toolchain. REQUIRES_REVIEW — komplet narzędzi i notices. Nie kopiować JDK/SDK/NDK/Gradle do publicznego instalatora.

### TOOL-05 — Android NDK

- Wersja: `27.2.12479018 (r27c)`. Autor/właściciel: Google i autorzy OSS.
- Lokalizacja: `AndroidPlayer/NDK`. Źródło: instalacja Unity Editor i generated Gradle; Other/TOOLCHAIN.md.
- Licencja: LicenseRef-Android-NDK-Mixed; SPDX: `LicenseRef-Android-NDK-Mixed`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: build/runtime według zakresu; Windows: build/runtime według zakresu; WebGL: build/runtime według zakresu. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Dystrybucja gry nie jest dystrybucją całego toolchain. REQUIRES_REVIEW — runtime libc++ również objęty zestawieniami silnika. Nie kopiować JDK/SDK/NDK/Gradle do publicznego instalatora.

### TOOL-06 — Emscripten

- Wersja: `3.1.39-git`. Autor/właściciel: Emscripten contributors.
- Lokalizacja: `WebGLSupport/BuildTools/Emscripten`. Źródło: instalacja Unity Editor i generated Gradle; Other/TOOLCHAIN.md.
- Licencja: MIT AND NCSA; SPDX: `MIT AND NCSA`. Komercyjna dystrybucja: TAK na warunkach tekstu.
- Attribution: TAK / według oryginalnej noty. Pełny tekst: TAK (konserwatywnie dołączono). Źródła: NIE dla licencji permissive. Copyleft: NIE.
- Ograniczenia redystrybucji: preserve notices; BSD: brak endorsement; Apache: NOTICE jeśli istnieje, oznaczyć modyfikacje; FTL: credit w dokumentacji.
- Android: build/runtime według zakresu; Windows: build/runtime według zakresu; WebGL: build/runtime według zakresu. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Dystrybucja gry nie jest dystrybucją całego toolchain. REQUIRES_REVIEW — compiler/runtime exceptions i libc. Nie kopiować JDK/SDK/NDK/Gradle do publicznego instalatora.

### TOOL-07 — Unity runtime

- Wersja: `6000.3.25f1`. Autor/właściciel: Unity Technologies.
- Lokalizacja: `UnityPlayer.dll; Unity runtime APK/WebGL`. Źródło: instalacja Unity Editor i generated Gradle; Other/TOOLCHAIN.md.
- Licencja: LicenseRef-Unity-Engine; SPDX: `LicenseRef-Unity-Engine`. Komercyjna dystrybucja: TAK warunkowo: ważna licencja Unity.
- Attribution: zachować notices. Pełny tekst: własna licencja: odnośnik; third-party: pełne teksty. Źródła: NIE dla własnej licencji; patrz składniki. Copyleft: NIE dla własnej licencji.
- Ograniczenia redystrybucji: tylko w zakresie licencji Unity; UPL: zintegrowany binary; bez samodzielnego asset/package.
- Android: build/runtime według zakresu; Windows: build/runtime według zakresu; WebGL: build/runtime według zakresu. To ocena licencyjna, nie gwarancja kompatybilności.
- Status: **REQUIRES_REVIEW**. Dystrybucja gry nie jest dystrybucją całego toolchain. TAK warunkowo: właściwy plan i terms Unity. Nie kopiować JDK/SDK/NDK/Gradle do publicznego instalatora.

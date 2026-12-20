# Grafiki — źródła i ograniczenia

Last reviewed: 2026-10-22  
Project version: v2026.10.22_v08.03_7814aab (Android versionCode: 19)  
Unity version: 6000.3.25f1 (e1dba0a9aba4)  
Document status: Requires Review

Baseline: **2026-10-06**, wersja v2026.10.05_06_v01_2a372d7 (bundleVersion: 1.0; Android versionCode: 11). Poniższa delta dotyczy sprawdzenia źródeł 22.10; nie zastępuje pełnego przeglądu licencji runtime i finalnego builda.

## Delta 2026-10-22

Karty, symbole, rewersy, tło, panele i ikona obrotu powstają w `Assets/Scripts/UI/GameArt.cs`: karta/panel :21–22, rewersy :24–25/:54, symbole :30/:93, sukno :40, ikona obrotu :23/:107. `Assets/Scripts/UI/CardView.cs:46` (`Bind`) ustawia wygląd karty, litery J/Q/K i symbole; `PipPosition:89` określa rozmieszczenie oczek. Nie ma zewnętrznych obrazów figur ani wczytywanej talii. Historia autorstwa kodu, geometrii, wkładów współautorów i ewentualnych referencji lub AI nadal wymaga potwierdzenia właściciela. Sam kod proceduralny ustala sposób powstania obrazu, nie rozstrzyga wszystkich praw do wkładów.

Ikona aplikacji A02 ma dwa lokalne źródła: `Assets/Art/AppIcon.svg` opisuje geometrię wektorową, a `Assets/Art/GenerateAppIcon.ps1` **niezależnie** rysuje prostokąty, romby i krzywe przez System.Drawing oraz zapisuje `AppIcon.png` (:90). Skrypt nie czyta SVG ani innej grafiki wejściowej i nie pobiera materiałów z sieci. SVG i generator są w początkowym commicie c94a6df (28.09.2026; autor commita Paweł Kaczmarczyk). Nie jest to pełne potwierdzenie historii twórczej. Dla oryginalnej pracy własnej brak faktury zakupu nie jest problemem; należy potwierdzić twórcę, zakres cudzych wkładów i warunki użycia ewentualnych referencji. A02 pozostaje `BLOCKING — RIGHTS UNCONFIRMED`; nie ma już podstaw do opisywania lokalnego generatora jako nierozpoznanego źródła technicznego.

Pochodzenie miniatury A05 ustalono przez porównanie surowych bajtów z archiwum Universal 2D 6.1.6 dostarczonym z Unity 6000.3.25f1. `Lit2DSceneTemplate.scenetemplate` wraz z osadzoną miniaturą, `URP2DSceneTemplate.unity`, `InputSystem_Actions.inputactions` i `Renderer2D.asset` są bajtowo identyczne. [Dowód i hashe](../../Evidence/asset-provenance-20261022.json) obejmują też trzy pliki różniące się od szablonu — ich modyfikacjom nie przypisano automatycznie autora ani identyczności. [Deklaracja dostawcy](../Other/Unity_2D_template_LICENSE.txt) wskazuje Unity Companion License dla Unity-dependent projects, © 2021 Unity Technologies. **Zamknięto tylko brak identyfikacji źródła miniatury/szablonu.** Nadal obowiązuje `REQUIRES_REVIEW` dla planu Unity, notices, praw do zmian i zakresu finalnego builda. Nie potwierdzono wyłączenia template z playera. Użytkownik korzysta z uprawnienia licencyjnego do tych plików Unity; nie musi dowodzić, że sam stworzył miniaturę.

Font wyświetlający litery na kartach jest standardowym zasobem Unity/UGUI `LegacyRuntime.ttf`, ładowanym w `PasjansApp.cs:129`, także domyślnym w pakiecie UGUI `Text.cs:594,600`. Pochodzenie dostawcy jest znane, lecz rodzina, wersja i font-specific licencja konkretnego wariantu Unity 6000.3.25f1/platform nadal nie są potwierdzone. Nie przypisano domyślnej rodziny ani OFL. To przegląd warunków/notices dostawcy, bez obowiązku wykazywania autorstwa użytkownika.

Ikony FatCow i Iconmonstr należą do pakietu edytora Visual Scripting; nie stwierdzono ich przeniesienia do Assets. Screenshoty są wynikami renderowania gry i dziedziczą prawa do przedstawionych elementów. **LEGAL/COMPLIANCE REVIEW REQUIRED** dla nierozstrzygniętych wkładów i licencji. Szczegółowe statusy: [ASSET_INVENTORY](../ASSET_INVENTORY.md) i [SOURCE_PROVENANCE](../SOURCE_PROVENANCE.md).

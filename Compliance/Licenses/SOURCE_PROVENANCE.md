# Rejestr pochodzenia i jakości dowodów

Last reviewed: 2026-10-22  
Project version: v2026.10.22_v08.03_7814aab (Android versionCode: 19)  
Unity version: 6000.3.25f1 (e1dba0a9aba4)  
Document status: Requires Review

Baseline: **2026-10-06**, wersja v2026.10.05_06_v01_2a372d7 (bundleVersion: 1.0; Android versionCode: 11). Dawne liczby pakietów, bibliotek i wystąpień platformowych oraz stare evidence dotyczą baseline; nie są deklaracją nowego pełnego SBOM wydania z 22.10.

## Delta 2026-10-22

- **Proceduralne grafiki i ikona:** odczytano lokalny kod i geometrię. GameArt.cs tworzy tekstury w pamięci. GenerateAppIcon.ps1 rysuje PNG przez System.Drawing, bez czytania SVG, obrazu wejściowego ani sieci; AppIcon.svg jest osobną reprezentacją wektorową. Historia repo zawiera ikonę i generator w c94a6df (28.09.2026, autor commita Paweł Kaczmarczyk). To dowody źródła technicznego i historii repo; nadal brak potwierdzenia pełnej historii wkładów, referencji lub AI. Dla oryginalnej pracy własnej nie wymaga się fikcyjnej faktury zakupu.
- **Szablon i miniatura:** [asset-provenance-20261022.json](../Evidence/asset-provenance-20261022.json) identyfikuje archiwum Universal 2D 6.1.6 w zainstalowanym Unity 6000.3.25f1, jego SHA-256, package.json i surowe hashe siedmiu porównanych plików. Lit2DSceneTemplate.scenetemplate wraz z miniaturą, URP2DSceneTemplate.unity, InputSystem_Actions.inputactions i Renderer2D.asset są bajtowo identyczne z dostarczonymi plikami Unity. [Deklaracja licencji dostawcy](Other/Unity_2D_template_LICENSE.txt) wskazuje UCL, © 2021 Unity Technologies; kopia odpowiada dokładnym bajtom package/LICENSE.md. **Zamknięto brak identyfikacji źródła miniatury/szablonu A05**, w tym wskazanym zakresie. SampleScene.unity, UniversalRP.asset i DefaultVolumeProfile.asset różnią się od szablonu; porównanie nie dowodzi autorstwa wszystkich zmian. Plan Unity, notices i finalny buildscope nadal wymagają przeglądu; nie potwierdzono wyłączenia template z playera.
- **Font:** pochodzenie techniczne LegacyRuntime.ttf jest znane: zasób wbudowany Unity, używany także jako domyślny przez UGUI. Nie znaleziono importowanego fontu w Assets. Nie ustalono rodziny, wersji i font-specific licencji faktycznego wariantu Unity 6000.3.25f1 na wszystkich platformach. Wymagane jest potwierdzenie warunków/notices od dostawcy; użytkownik nie musi wykazywać autorstwa fontu Unity. Nie przypisano domyślnej rodziny/licencji ani nie zamknięto tego przeglądu.

## Rejestr dowodów — baseline z powyższymi aktualizacjami

| Ustalenie | Dowód / lokalizacja | Siła i ograniczenie |
|---|---|---|
| Autor wskazany w grze: Paweł Kaczmarczyk | Assets/Scripts/UI/PasjansApp.cs:702 oraz README | deklaracja autora; nie rozstrzyga firmy wydawcy, umów ani autorstwa wszystkich plików |
| Wersja gry / Unity / package id | DisplayVersion; ProjectSettings/ProjectVersion.txt; ProjectSettings.asset; gotowy APK badging | odczytano faktyczne pola i artefakt; repo było dirty, build nie utożsamiony automatycznie z HEAD |
| 65 resolved UPM dependencies — baseline 06.10 | Packages/packages-lock.json + 65 lokalnych package.json | ustalenie baseline; źródło registry/builtin z lock; hash cache katalogu nie jest Git SHA wersji upstream |
| Licencje pakietów | ich LICENSE.md i Third Party Notices; ścieżki i SHA-256 w Evidence/packages.json | odczytano oryginalne noty; UCL, UPL, MIT i Unity Terms rozróżnione; nie potwierdzono planu Unity |
| Wewnętrzne biblioteki i ich autorzy | Evidence/package-components.json; licencje OpenSource | 61 wpisów w baseline 06.10. „Copyright owner unknown” Eigen pozostaje nieznane; wersji nie odgadywano |
| Składniki silnika | oficjalne Player PDFs dla revision e1dba0a9aba4; SOURCES U08 | 179 platform occurrences w baseline 06.10; wersje/copyright dostawcy, nie wynik binarnego SCA i strippingu |
| Dodatkowe Android frame pacing | generated unityLibrary/build.gradle + cache POM/AAR 2.1.2 | POM Apache-2.0; nie utożsamiać wszystkich plików cache z finalnym grafem |
| Karty i UI | GameArt.cs, CardView.cs, README | proceduralny kod dostępny; prawa i historia autorstwa wymagają oświadczenia właściciela |
| Ikona — delta 22.10 | Assets/Art/AppIcon.svg; GenerateAppIcon.ps1:3,65,90; AppIcon.png; git c94a6df | lokalne techniczne źródło ustalone, SVG i generator PNG niezależne; historia praw/wkładów nadal do potwierdzenia. Brak faktury nie jest sam w sobie przeszkodą dla własnej oryginalnej pracy |
| Font — delta 22.10 | Assets/Scripts/UI/PasjansApp.cs:129; Library/PackageCache/com.unity.ugui@f3ea87521141/Runtime/UGUI/UI/Core/Text.cs:594,600 | standardowy zasób Unity/UGUI; konkretna rodzina, wersja i font-specific warunki dla obecnego wariantu/platform niepotwierdzone. Weryfikować licencję dostawcy, nie autorstwo użytkownika |
| Starter templates i miniatura — delta 22.10 | Evidence/asset-provenance-20261022.json; Other/Unity_2D_template_LICENSE.txt; archiwum Universal 2D 6.1.6 | 4 identyczne pliki, w tym miniatura; źródło ustalone i deklaracja UCL zachowana. 3 inne porównane pliki różnią się. Pozostał plan/notices/buildscope review; brak dowodu wyłączenia z playera |
| Brak własnej komunikacji sieciowej | przeszukanie C#, HTML, konfiguracji i ASMDEF | statyczny wynik kodu własnego; Engine Diagnostics pozostaje odrębnym zagadnieniem |

## Utrzymywanie dowodów

Dla każdego nowego materiału zapisać datę, źródło/generator, wersję, autora lub dostawcę, właściwą licencję i jej wersję, snapshot licencji dopuszczony do zachowania oraz hash pliku. URL/product ID i dowód nabycia zachować, gdy występują; dla oryginalnej pracy własnej odpowiednimi dowodami są źródła, historia twórcza i potwierdzenie wkładów, a nie nieistniejąca faktura. Dla materiałów dostawcy wykazuje się podstawę użycia, nie własne autorstwo. Dowody finansowe lub dane osobowe przechowywać w ograniczonym archiwum; w repo podać identyfikator i osobę odpowiedzialną, bez danych karty, konta lub kluczy. Nie uznawać publicznego GitHuba, .meta, „free” ani wygenerowania przez AI za dowód wszystkich praw. Oświadczenia człowieka dopisywać z datą; nie nadpisywać bez wyjaśnienia. **LEGAL/COMPLIANCE REVIEW REQUIRED** dla nierozstrzygniętych praw do wkładów lub zakresu licencji.

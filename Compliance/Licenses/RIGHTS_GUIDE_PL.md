# Prawa do materiałów — co potwierdzić i skąd pochodzi zawartość

Last reviewed: 2026-10-22  
Project version: v2026.10.22_v08.03_7814aab (bundleVersion: 1.0; Android versionCode: 19)  
Unity version: 6000.3.25f1 (e1dba0a9aba4)  
Document status: Requires Review

To jest mapa aktualnych plików i potrzebnych dowodów, nie potwierdzenie pełnej zgodności wydania. Powstała po sprawdzeniu kodu, plików Assets, wcześniejszych rejestrów i archiwum szablonu w instalacji Unity. Nie ustala, kto faktycznie napisał kod lub dostarczył materiały w historii projektu. Poprzedni audyt z 6.10 pozostaje historycznym punktem odniesienia; jego wpis o nieznanym źródle miniatury został wyjaśniony nowym dowodem.

## Czy wygenerowana grafika wymaga „udowodnienia copyright”?

Nie ma ogólnego obowiązku rejestrowania własnego utworu ani zdobywania certyfikatu do każdej wygenerowanej karty. Ochrona utworu powstaje bez formalności; ważny jest twórczy, indywidualny wkład. Reguły gry, idee i same metody działania nie są chronione tak jak konkretny kod lub rysunek. Podstawa: art. 1 i 8 [ustawy o prawie autorskim](https://api.sejm.gov.pl/eli/acts/DU/2025/24/text.pdf).

Do publikacji potrzebujesz podstawy do wykorzystania materiału. Może nią być własna praca, nabyte prawa, odpowiednia licencja albo brak ochrony danego elementu. Nie musisz posiadać praw autorskich do Unity, żeby używać Unity na jego warunkach. Posiadanie generatora nie rozstrzyga natomiast praw do skopiowanej fotografii, fontu lub rysunku użytego jako wejście.

| Sposób powstania | Co zachować / sprawdzić |
|---|---|
| Własny kod rysuje od podstaw geometrię i piksele | Kod generatora, historię zmian, krótki zgodny z prawdą opis autora/wkładu i wejść. Nie jest potrzebna faktura zakupu własnej grafiki ani osobna licencja do każdej karty. Nie przesądzamy ochrony bardzo prostych kształtów. |
| Program przetwarza cudzą grafikę, font lub szablon | Źródło i licencję wejścia, w tym prawo do modyfikacji oraz dystrybucji wyniku. Eksport do PNG nie usuwa wcześniejszych praw. |
| Materiał wykonał współpracownik / wykonawca | Umowę lub licencję obejmującą potrzebne wykorzystanie, zmiany i kanały dystrybucji. Sama zapłata nie dowodzi zakresu praw. Przeniesienie praw majątkowych wymaga formy pisemnej (art. 53); dla programu pracowniczego istnieje odrębna reguła art. 74 ust. 3. |
| Materiał lub kod powstał z pomocą generatywnej AI | Nazwę narzędzia, datę i warunki usługi/planu, dostępne zapisy procesu, użyte referencje/wejścia i własne twórcze zmiany. Nie przypisuj automatycznie autorstwa sobie tylko z powodu wpisania promptu. |

Rezultat wytworzony całkowicie automatycznie przez AI bez twórczego wkładu człowieka co do zasady nie korzysta w Polsce z ochrony jak ludzki utwór; zakres ochrony wkładu człowieka wymaga oceny konkretnego przypadku. Nie wyklucza to cudzych praw zawartych w wyniku ani warunków usługi. Materiały urzędowe: [NCBR — prawa autorskie a SI](https://www.gov.pl/web/ncbr/jak-chronic-swoja-wlasnosc-intelektualna), [NASK/OSE — generatywna SI](https://ose.gov.pl/aktualnosci/wpis/bezpieczni-w-sieci-z-ose-generatywna-sztuczna-inteligencja). Sam fakt proceduralnego rysowania w tym projekcie nie oznacza użycia generatywnej AI; historia napisania generatorów nie została ustalona.

Wymóg rejestru dowodów wynika także z projektu `AGENTS.md`. To ostrożny proces wydawcy, a nie ustawowy obowiązek kupowania lub rejestrowania każdego obrazka. Historia Git i oświadczenie pomagają udokumentować pochodzenie; nie zastąpią brakującej licencji do faktycznie użytego cudzego materiału.

## Wszystkie rozpoznane grupy i miejsca tworzenia / pobierania

Ścieżki w tej tabeli są względem katalogu głównego projektu. Nazwy funkcji są stabilniejszym punktem odniesienia niż przesuwające się numery linii.

| Element | Gdzie jest tworzony / skąd jest brany | Co trzeba potwierdzić |
|---|---|---|
| Powierzchnie kart i panele menu | `Assets/Scripts/UI/GameArt.cs`, konstruktor, `Rounded`, `MakeSprite`: obliczenia pikseli w pamięci | Autorstwo/podstawa użycia kodu i projektu graficznego; brak zewnętrznej tekstury wejściowej w tym kodzie. A01. |
| Granatowy i czerwony rewers | ten sam plik, konstruktor i `MakeBack`: kolory i geometryczna kratka | Jak A01. Brak pliku kupionej talii lub pobierania obrazów. |
| Trefl, karo, kier, pik | ten sam plik, `InsideSuit`, `Heart`, `Circle` | Jak A01. Tradycyjne oznaczenia kart nie oznaczają przejęcia konkretnej cudzej talii; sprawdzeniu podlega faktyczny sposób narysowania. |
| Tło stołu | ten sam plik, `Felt`: zielone piksele z `System.Random(2026)` | Jak A01; nie jest to zdjęcie sukna. |
| Ikona obrotu ekranu | ten sam plik, `RotateScreenPixel`: ramka telefonu i strzałka | Jak A01; brak zewnętrznej biblioteki ikon w tej funkcji. |
| Rangi i figury kart, układ oczek | `Assets/Scripts/UI/CardView.cs`, `Bind`, `PipPosition`; cyfry i litery A/J/Q/K oraz symbole z GameArt | Prawa do własnego kodu/układu i warunki fontu poniżej. Brak obrazków postaci waleta/damy/króla. |
| Ikona aplikacji PNG i SVG | `Assets/Art/GenerateAppIcon.ps1` rysuje przez `System.Drawing` i zapisuje `AppIcon.png`; `Assets/Art/AppIcon.svg` jest osobną reprezentacją geometrii. Skrypt nie wczytuje SVG ani obrazów z internetu. PNG pobiera `Assets/Editor/BuildGame.cs`, `Build` | Potwierdzić, kto stworzył kod i geometrię obu reprezentacji, czy były cudze wejścia lub AI oraz podstawę użycia. Generator jest dowodem technicznego źródła, nie samą umową praw. Faktura nie jest wymagana dla oryginalnej własnej pracy. A02/IP01. |
| Font tekstów gry i liter na kartach | `Assets/Scripts/UI/PasjansApp.cs`, `Awake`: `Resources.GetBuiltinResource<Font>("LegacyRuntime.ttf")`; domyślne UGUI ładuje ten sam zasób | Font dostarcza Unity. Nie trzeba dowodzić własnego autorstwa fontu. Do wyjaśnienia pozostaje konkretny wariant i wymagane notices w Unity 6000.3.25f1; nie ustalono rodziny/wersji/licencji samego pliku. Nie zakładamy OFL/Arial. A03/IP02. |
| Font ekranu ładowania WWW | `Assets/WebGLTemplates/Pasjans/index.html`: CSS `system-ui, sans-serif` | Font jest z urządzenia/przeglądarki gracza; template nie pobiera ani nie dystrybuuje własnego pliku fontu. A04. |
| Miniatura i starter Universal 2D | `Assets/Settings/Lit2DSceneTemplate.scenetemplate`, `Settings/Scenes/URP2DSceneTemplate.unity`, `Settings/InputSystem_Actions.inputactions`, `Settings/Renderer2D.asset` | Potwierdzona zgodność bajtów z szablonem Unity `com.unity.template.universal-2d` 6.1.6 z instalacji edytora. Licencja UCL, copyright Unity 2021; dowody poniżej. Zachować noty i mieć ważną licencję Unity. Nie potrzebujesz dowodzić własnego autorstwa miniatury. A05/IP03. |
| Scena gry i zmodyfikowane ustawienia renderowania | `Assets/Scenes/SampleScene.unity`, `Assets/Settings/UniversalRP.asset`, `DefaultVolumeProfile.asset`, `UniversalRenderPipelineGlobalSettings.asset`; pakiety URP/ShaderGraph | Zmiany własne objąć historią projektu. Nie wszystkie pliki są identyczne z szablonem. Shadery i materiały domyślne pochodzą z Unity/pakietów, mają ich licencje i osobne noty. Sprawdzić finalny zakres dystrybucji, zwłaszcza FXAA. A06. |
| Ikony FatCow i Iconmonstr | `Library/PackageCache/com.unity.visualscripting@4edfcc09512f`, `Third Party Notices.md` | Materiały pakietu edytora: CC-BY-3.0 i odrębna licencja Iconmonstr. Nie stwierdzono ich skopiowania do własnej gry. Nie potrzebujesz dowodzić autorstwa; jeśli są dystrybuowane, obowiązują właściwe licencje, attribution i ograniczenia. A07/A08. |
| Zrzuty ekranu | `Assets/Editor/SmokeCapture.cs` zapisuje do `Logs/Screenshots/`; wcześniejsze pliki także w `TestResults/` | Nie kupuje się osobnych praw do każdego zrzutu własnej gry. Nadal liczą się prawa do pokazanej zawartości i brak cudzych/danych osobowych w publikowanym obrazie. A09. |
| Własny kod, teksty interfejsu, HTML/CSS/JS, narzędzia i testy | `Assets/Scripts/`, `Assets/Editor/`, `Assets/Tests/`, `Assets/WebGLTemplates/Pasjans/index.html`, `Tools/` | Ustalić wkład ludzi, ewentualne zewnętrzne fragmenty/AI i podstawę ich użycia. Nie trzeba wybierać licencji open source, aby wydawać własną zamkniętą grę. Nie przypisywać licencji Unity własnemu kodowi automatycznie. L01. |
| Pakiety i zagnieżdżone biblioteki | `Packages/manifest.json`, `Packages/packages-lock.json`; UPM pobiera registry packages do `Library/PackageCache/`, builtin modules są z instalacji Unity | Dla cudzych bibliotek potrzebujesz licencji do użycia/redystrybucji, nie własnego autorstwa. Wszystkie rozpoznane pozycje, ścieżki, licencje i ograniczenia są w [LICENSE_INVENTORY](LICENSE_INVENTORY.md) oraz [DEPENDENCY_INVENTORY](../Security/DEPENDENCY_INVENTORY.md). Sam cache nie oznacza obecności w grze. |
| Silnik i pliki wygenerowanych buildów | Unity 6000.3.25f1 i moduły Windows/Android/WebGL; generowane loader/framework/wasm/data, UnityPlayer i biblioteki Androida | Podstawą jest właściwa licencja Unity i licencje komponentów, nie oświadczenie, że napisałeś silnik. UCL pozwala używać utworzonych przy jego pomocy własnych treści, zachowując ich odrębność; wymagane notices nadal obowiązują. Patrz [Unity Terms](Other/Unity_TERMS.md), inventory i noty. |
| Dodatkowa biblioteka Androida i narzędzia | `androidx.games:games-frame-pacing:2.1.2` w wygenerowanym `unityLibrary/build.gradle`; Maven/Gradle cache. JDK/SDK/NDK/Gradle/Emscripten z toolchain Unity | Frame pacing: Apache-2.0, zachować wymagane noty w dystrybucji. Dla narzędzi obowiązują ich licencje; użycie narzędzia budowania nie oznacza automatycznie dystrybucji jego kodu w grze. Szczegóły: [TOOLCHAIN](Other/TOOLCHAIN.md) i inventory. |

Nie znaleziono w Assets luźnych plików fontów, muzyki, efektów dźwiękowych, modeli, animacji, własnych `.shader`/`.mat` ani dodatkowego SDK/DLL/AAR/JAR. Nie znaleziono jednoznacznego receipt/product ID Asset Store. Ten wynik opisuje aktualne pliki i odczytany kod, nie dowodzi całej historii powstania ani kompletnego składu binariów po strippingu.

## Konkretne rzeczy do uzupełnienia przez właściciela

1. **Własny wkład: kod, teksty, GameArt, CardView, ikona SVG i generator PNG.** Zapisać zgodnie z prawdą autorów, zakres ich pracy, daty, użyte referencje i narzędzia. Jeśli samodzielne — wystarczy rzeczowy opis pochodzenia z zachowaniem kodu/historii jako dokumentacji roboczej. Jeśli wykonawca, pracodawca, cudzy fragment lub AI — wskazać odpowiednią podstawę użycia; oświadczenie nie naprawia braku praw.
2. **Unity:** potwierdzić faktyczny plan/uprawnienie do korzystania i dystrybucji oraz zachować właściwe licencje/noty. Nie potrzebuję od Ciebie faktury lub dowodu autorstwa każdego składnika bezpłatnego oficjalnego szablonu. Szablon/miniatura ma już ustalone źródło i licencję.
3. **Font wbudowany:** doprecyzować z Unity wariant i obowiązki notices dla tej wersji silnika albo w osobnej zmianie wybrać font o ustalonym pochodzeniu. Dokumentacja Unity 2022.3 [Default font asset](https://docs.unity3d.com/2022.3/Documentation/Manual/class-Font.html) opisuje font domyślny i możliwość bundlowania fallbacku, lecz nie jest dowodem wersji konkretnego fontu w buildach 6000.3.25f1. To pytanie o licencję dostawcy, nie o Twoje autorstwo.
4. **Finalne paczki:** dopasować notices/source availability do faktycznej zawartości. Otwarte pozycje L02/L03: MPL Eigen/libigl, FXAA, Iconmonstr, Tetgen, CPOL i ostateczny graf Androida. Lista to zadania weryfikacji zakresu/licencji; nie stwierdzenie, że wszystkie te komponenty są dystrybuowane lub wymagają zakupu.

Praktyczny wpis dla własnej grupy może zawierać: „Pliki: …; data/autor/wkład: …; sposób stworzenia: …; cudze wejścia: brak / lista z licencjami; narzędzia/AI: …; podstawa praw wydawcy: …; powiązana historia/umowa: …”. Nie wypełniać automatycznie w imieniu właściciela. Umowy i dowody z danymi prywatnymi przechowywać poza publicznym repo, a tutaj podać bezpieczny identyfikator.

**LEGAL/COMPLIANCE REVIEW REQUIRED:** niepotwierdzona historia/podstawa praw własnych materiałów (szczególnie A02), wariant/noty fontu A03 oraz zakres i obowiązki zależności L02/L03. Pozostałe przeszkody publikacji, m.in. diagnostyka/prywatność i podpisy, są opisane w [ACTION_REQUIRED](../ACTION_REQUIRED.md); poprawne zbudowanie gry ich nie zamyka.

## Zachowane dowody i oficjalne źródła

- [Porównanie z archiwum szablonu i SHA-256](../Evidence/asset-provenance-20261022.json), [dokładna kopia jego deklaracji licencyjnej](Other/Unity_2D_template_LICENSE.txt). Archiwum w `C:/Program Files/Unity/Hub/Editor/6000.3.25f1/Editor/Data/Resources/PackageManager/ProjectTemplates/com.unity.template.2d-cross-platform-2d-6.1.6.tgz`; nazwa pliku archiwum różni się od identyfikatora w jego `package.json`.
- [SOURCE_PROVENANCE](SOURCE_PROVENANCE.md), [ASSET_INVENTORY](ASSET_INVENTORY.md), [THIRD_PARTY_NOTICES](../Legal/THIRD_PARTY_NOTICES.md). Stare snapshoty Evidence z 6.10 nie są nowym SBOM wersji z 22.10.
- [Ustawa, tekst jednolity Dz.U. 2025 poz. 24](https://api.sejm.gov.pl/eli/acts/DU/2025/24/text.pdf), art. 1, 2, 8, 53, 74 — sprawdzono 22.10.2026; [urzędowy wykaz aktu i zmian](https://isap.sejm.gov.pl/isap.nsf/DocDetails.xsp?id=WDU19940240083).
- [Unity Companion License v1.4](https://unity.com/legal/licenses/unity-companion-license), pkt 1, 3 i 5; [Unity Editor Software Terms](https://unity.com/legal/editor-terms-of-service/software), pkt 1, 2.2 i 2.12, aktualizacja 30.06.2026 — odczyt 22.10.2026. Prawo do dystrybucji runtime i warunki planu są odrębne od autorstwa własnych grafik.

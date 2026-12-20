# Działania wymagane od właściciela

Last reviewed: 2026-10-06  
Project version: v2026.10.05_06_v01_2a372d7 (bundleVersion: 1.0; Android versionCode: 11)  
Unity version: 6000.3.25f1 (e1dba0a9aba4)  
Document status: Requires Review

## BLOCKING

- **IP01 / A02:** prawa do AppIcon.svg/png niepotwierdzone. Delta 22.10.2026: źródło techniczne jest znane — lokalna geometria SVG i osobny skrypt System.Drawing, bez pobierania wejściowych obrazów. Potwierdzić historię autorstwa/wejść i podstawę użycia obu reprezentacji oraz marketingu. Dla własnej oryginalnej pracy nie jest potrzebna faktura zakupu; sam generator nie rozstrzyga praw do ewentualnych cudzych wejść.
- **IP02 / A03:** LegacyRuntime.ttf — znane pochodzenie z Unity i standardowego UGUI, ale rodzina/wersja/licencja konkretnego wariantu 6000.3.25f1 oraz wymagane notices pozostają nieustalone. Uzupełnić potwierdzenie dostawcy/identyfikację; nie wymaga to dowodzenia autorstwa fontu przez właściciela gry. Nie zgadywać OFL/Arial. Starszy Manual 2022.3 opisuje dopuszczony do bundlowania fallback; nie identyfikuje konkretnego pliku w obecnym buildzie.
- **P01:** rozstrzygnąć Engine Diagnostics=1 i effective build/profile/Cloud config, zbadać transmisję Android/Windows/WebGL. Wyłączyć w osobnej zmianie lub uzupełnić pełny privacy/Data Safety/DPA/rights proces. Nie deklarować teraz „no collected data”.
- **P02:** uzupełnić wydawcę/administratora/kontakt i finalne publiczne polityki. Delta 21.10.2026: menu gry otwiera podany przez właściciela URL `https://pawelkaczmarczyk.pl/polityka-prywatnosci/`; nie potwierdzono treści, kompletności ani zgodności witryny. Drafts w repo i brak dokumentów w template przed startem nadal wymagają przeglądu. Sam link nie zamyka P02. Nie przedstawiać projektu jako gotowego do publikacji.

Delta P01/P02 **20.12.2026**: [sprawdzono publiczną politykę i HTML](Privacy/PUBLIC_POLICY_REVIEW_PL.md). Dokument dotyczy witryny, formularzy i statystyk; nie opisuje gry/lokalnego save/Unity. Podaje Pawła Kaczmarczyka i `kontakt@pawelkaczmarczyk.pl` dla witryny — potwierdzić te dane jako administratora gry zamiast ponownie twierdzić, że kontaktu nie ma. Zalecana osobna podstrona gry; P02 pozostaje otwarty. GA/GTM/reCAPTCHA i baner typu info na stronie wymagają kontroli zgód. Korekta P01: [aktualne prerequisites Unity](https://docs.unity.com/en-us/cloud/developer-data/prerequisites) wymagają powiązania Cloud, którego repo nie wskazuje (`cloudProjectId` puste, `cloudEnabled=0`); WebGL nie jest na liście wspieranych platform tej usługi. Nie potwierdzono faktycznej wysyłki przez samą flagę=1. Pozostaje decyzja o diagnostyce, effective Build Profile/Dashboard i weryfikacja finalnych buildów; nie zamknięto P01 deklaracją ani nie zmieniono ustawień gry.

## REQUIRED BEFORE GOOGLE PLAY

- **G01:** Release AAB i właściwy upload key/Play App Signing; obecny APK ma Android Debug certificate. Sprawdzić finalny manifest, API36, ARM64, ELF/16KB i split APK; zwiększyć versionCode przy nowym release.
- **G02:** konto/identity/trader verification, actual target audience i IARC; closed test 12/14 jeżeli dotyczy nowego personal account. Ads=No i App access draft potwierdzić finalnym buildem.
- **G03:** publiczny prawidłowy Privacy URL i dostęp w aplikacji, finalny Data Safety całej aktywnej dystrybucji, nierozstrzygnięte Diagnostics/dzieci.

## REQUIRED BEFORE WINDOWS / WEB PRODUCTION

- **W01:** podpis EXE/instalatora SHA-256 + RFC3161 i download verify; realne metadata, usunąć DoNotShip tylko z paczki publicznej, dystrybuować cały runtime folder; malware/SCA i uninstall/portable instructions.
- **WEB01:** hosting/CDN/poczta, HTTPS/TLS, legal links przed grą, access log retention, DPA/transfery, CSP/headers, cache/update i ocena PKE dla save/cache/ewentualnych trackerów.

## REQUIRES_REVIEW — PRZED FINALNYM ZATWIERDZENIEM

- **L01:** potwierdzić autorstwo/prawa własnych kodów/grafik, root source licence decyzja oraz Unity plan/eligibility. CompanyName i autor w About nie rozstrzygają prawa wydawcy.
- **L02:** MPL Eigen/libigl — ustalić udział w binary, rzeczywiste wersje/copyright, źródła covered files i sposób ich udostępnienia; tekst licencji nie zastępuje źródeł. Domknąć bespoke Iconmonstr/NVIDIA i negotiated Tetgen oraz CPOL w silniku Windows.
- **L03:** sporządzić finalny platformowy SBOM/Build Report i runtime Gradle graph; nie utożsamiać Editor/cache z playerem. Uzupełnić POM/AAR copyright/NOTICE tam, gdzie finalny artefakt je zawiera.
- **A05 — dalszy zakres:** zachować notę UCL/copyright szablonu i potwierdzić plan Unity. Zmodyfikowane sceny/ustawienia oraz obecność materiałów w playerze pozostają w L01/L03; nie trzeba udowadniać własnego autorstwa miniatury Unity.
- **S01:** właściciel/security kontakt, support end, dependency/CVE scan, log/backup review, chronione klucze i ćwiczenie incident reporting.
- **CRA01:** indywidualna ocena CRA dla darmowej gry i trzech kanałów. Jeśli dotyczy, art.14 obowiązuje już od 2026-09-11; przygotować SRP24h/72h, support/technical file i plan wymagań 2027.
- **C01:** formalny status usługodawcy, consumer scope i rzeczywiste minimalne wymagania; zatwierdzić PL/EN ToS/EULA bez wyłączania ustawowych praw. Sprawdzić TestResults/logcat pod kątem danych urządzenia przed publicznym ujawnianiem.

## Zamknięte ustalenia ze wskazaniem zakresu

- **IP03 / A05 — nieznane źródło miniatury/template: CLOSED 2026-10-22.** Cztery pliki (miniatura w Lit2DSceneTemplate.scenetemplate, URP2DSceneTemplate.unity, InputSystem_Actions.inputactions, Renderer2D.asset) są identyczne bajtowo z oficjalnym szablonem Universal 2D 6.1.6 z instalacji Unity. SHA-256, metadane i dokładna licencja: [dowód](Evidence/asset-provenance-20261022.json), [UCL statement](Licenses/Other/Unity_2D_template_LICENSE.txt). Zamknięto brak źródła/licencji tych plików; nie potwierdzono uprawnienia do planu, całej historii zmodyfikowanych plików ani wykluczenia szablonu z playera. To korekta na podstawie nowego dowodu, nie ogólne zatwierdzenie release.

Mapa wszystkich rozpoznanych materiałów i praktycznych dowodów: [RIGHTS_GUIDE_PL](Licenses/RIGHTS_GUIDE_PL.md), przegląd 22.10.2026 dla `v2026.10.22_v08.03_7814aab`, Android 19. Metadane nagłówka wyżej oznaczają baseline pełnego audytu z 6.10; pozostałych obszarów nie audytowano ponownie w całości.

## RECOMMENDED

- Osobny chroniony magazyn keys i dowodów finansowych, MFA host/CI/Play, powtarzalne archiwum release i porównanie lock/asset hash. Te praktyki nie zastępują mandatory blockers.

## Pola wymagające uzupełnienia

Lista obejmuje wszystkie pola w dokumentacji. Wspólne dane w tekstach PL i EN muszą być spójne. Uzupełnić z decyzji właściciela, a nie z nazwy użytkownika Windows lub konta GitHub:

- `[UZUPEŁNIĆ: adres wydawcy]`
- `[UZUPEŁNIĆ: dane rejestrowe/NIP i pozostałe dane przedsiębiorcy, jeżeli dotyczą]`
- `[UZUPEŁNIĆ: decyzja o niezbędności zapisu/cache i mechanizm informacji lub zgody]`
- `[UZUPEŁNIĆ: docelowe grupy wiekowe i decyzja o Families / danych dzieci]`
- `[UZUPEŁNIĆ: domena i publiczny URL polityki prywatności]`
- `[UZUPEŁNIĆ: dostawca hostingu/CDN, zakres logów, lokalizacja i transfery poza EOG]`
- `[UZUPEŁNIĆ: dostawca poczty, odbiorcy, lokalizacja i transfery poza EOG]`
- `[UZUPEŁNIĆ: e-mail kontaktowy]`
- `[UZUPEŁNIĆ: kontakt bezpieczeństwa i osoba odpowiedzialna]`
- `[UZUPEŁNIĆ: ocena zakresu CRA i status działalności wydawcy]`
- `[UZUPEŁNIĆ: okres retencji logów WWW i uzasadnienie]`
- `[UZUPEŁNIĆ: okres retencji zgłoszeń i uzasadnienie]`
- `[UZUPEŁNIĆ: pełna nazwa wydawcy / administratora]`
- `[UZUPEŁNIĆ: potwierdzone minimalne wymagania Windows/Web i okres wsparcia]`
- `[UZUPEŁNIĆ: rok lub zakres lat powstania utworów]`
- `[UZUPEŁNIĆ: wspierane wersje oraz okres wsparcia bezpieczeństwa]`
- `[UZUPEŁNIĆ: wynik audytu Diagnostics, retencja, podstawa, odbiorcy i transfery]`
- `[UZUPEŁNIĆ: właściciel praw autorskich do własnych elementów gry]`

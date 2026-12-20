COMPLIANCE STATUS: RED

Delta P01/P02 2026-12-20: [przegląd publicznej polityki i konfiguracji Unity](Privacy/PUBLIC_POLICY_REVIEW_PL.md). Polityka witryny nie opisuje gry; dane administratora/kontakt są podane dla witryny i wymagają potwierdzenia dla gry. Sama flaga Diagnostics=1 nie dowodzi zbierania — aktualne prerequisites wymagają linkowania Unity Cloud, którego nie widać w repo. Finalne profile/ruch, polityka gry i mechanizm zgód witryny nadal do weryfikacji. Nie wykonano ponownego pełnego audytu pozostałych obszarów; ogólny status RED pozostaje.

# Stan audytu

Last reviewed: 2026-10-06  
Project version: v2026.10.05_06_v01_2a372d7 (bundleVersion: 1.0; Android versionCode: 11)  
Unity version: 6000.3.25f1 (e1dba0a9aba4)  
Document status: Requires Review

Nie potwierdzono gotowości do publicznego wydania. RED oznacza nierozwiązane przeszkody w wykazaniu praw/publikacji i rzetelnym privacy disclosure, nie twierdzenie, że wykazano naruszenie prawa. Dane właściciela, prawa i runtime tests są niezamknięte.

| Obszar | Status | Wyjaśnienie |
|---|---|---|
| Intellectual Property | RED | Delta 22.10.2026: A05 źródło/licencja miniatury i 3 plików szablonu ustalone porównaniem SHA-256. A02 ma lokalny generator, lecz historia praw niepotwierdzona; A03 jest fontem Unity, wariant/noty nadal do ustalenia. Autor gry wskazany, prawa własnych materiałów niepotwierdzone |
| Open Source | YELLOW | ustalono wiele permissive licences; MPL Eigen/libigl source availability i niektóre wersje/copyright wymagają domknięcia; notices zachowano |
| Unity Assets | YELLOW | UCL/UPL/Terms rozróżnione; brak dowodu planu Unity i receipts; bespoke icons/FXAA/Tetgen wymagają scope review |
| Privacy | RED | kod własny lokalny, lecz Engine Diagnostics=1 i brak runtime capture; brak administratora i host logs facts; Data Safety niegotowe |
| Google Play | RED | tylko APK z Android Debug signer; brak AAB/production declaration/URL/in-app policy. API36 i ARM64 potwierdzone w APK |
| Windows | RED | EXE unsigned, metadata publisher/product puste, DoNotShip symbols w build folder; production packaging/signing niezrobione |
| Web | RED | brak host config/legal links i danych dostawców; strict necessity IndexedDB/cache niezatwierdzona |
| Security | YELLOW | zapis walidowany, Unity version po znanej poprawce CVE; brak pełnego malware/SCA/secret history/network tests i wdrożonego procesu podpisu |
| CRA | YELLOW | aktualne terminy ustalone; art.14 już stosowany od 2026-09-11 dla produktów w zakresie; kwalifikacja i owner procesu nieustalone |
| Consumer Law | YELLOW | darmowość ustalona, PL/EN drafts zachowują prawa konsumentów; status usługodawcy i ewentualna diagnostyka wpływają na zakres |

GREEN: brak znanych blockers po domknięciu dowodów, nadal odpowiedzialność wydawcy. YELLOW: ręczna weryfikacja. RED: prawdopodobna przeszkoda w bezpiecznym/legalnym wydaniu lub niekompletne warunki jego potwierdzenia.

## Fakty i granice

Przejrzano wszystkie źródłowe katalogi Assets/Packages/ProjectSettings/Tools/Documentation oraz README/AGENTS/.gitignore, 65 UPM metadata/licences, 61 nested notices, 179 platform records producenta silnika i istniejące APK/EXE/Web. Nie stwierdzono custom DLL/SDK w Assets, dźwięku, płatności, reklam lub kont. Ranking nie został włączony.

Nie wykonano: production Console/host inspection, runtime network capture, malware/kompletnego CVE/SCA/pentest ani prawnej kwalifikacji praw właściciela/CRA. Nie instalowano narzędzi Unity ani nie zmieniano kodu gry. [ACTION_REQUIRED](ACTION_REQUIRED.md), [SOURCES](SOURCES.md), [AUDIT_REPORT](AUDIT_REPORT.md).

## Uzupełnienie 22.10.2026

Powyższe liczby i wersja w nagłówku opisują pełny audyt z 6.10. Przegląd praw z 22.10 dla `v2026.10.22_v08.03_7814aab` (Android 19) opisuje [RIGHTS_GUIDE_PL](Licenses/RIGHTS_GUIDE_PL.md). IP03 zamknięto w wąskim zakresie nieznanego źródła/licencji miniatury/template na podstawie [porównania z dystrybucją Unity](Evidence/asset-provenance-20261022.json); pozostały zakres plan/notices/build review jest jawny w ACTION_REQUIRED. Nie potwierdzono produkcyjnej gotowości ani nie wykonano ponownie pełnego audytu prywatności i bezpieczeństwa.

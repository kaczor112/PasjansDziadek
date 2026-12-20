# Google Play — checklista publikacji

Last reviewed: 2026-10-06  
Project version: v2026.10.05_06_v01_2a372d7 (bundleVersion: 1.0; Android versionCode: 11)  
Unity version: 6000.3.25f1 (e1dba0a9aba4)  
Document status: Requires Review

Last verified: 2026-10-06

**Status: RED — nie wysyłać próbnego APK jako gotowego wydania.** Weryfikacja źródeł nie oznacza sprawdzenia konta Play Console.

| Obszar | Stan projektu / wymaganie | Działanie przed produkcją |
|---|---|---|
| Konto i identity | nie znany typ/data konta ani status weryfikacji | potwierdzić personal/organization, identity/address/contact, D-U-N-S jeżeli wymagany, dostęp Console, status trader UE i dane publiczne. Nie tworzyć fikcyjnej firmy |
| Android developer verification | aktualny rollout regionalny: 2026-09-30 Brazylia, Indonezja, Singapur, Tajlandia; rozszerzanie globalne w 2027 | zweryfikować aplikację i wydawcę według Console i docelowych krajów; nie przenosić daty rollout jako deadline polskiego konta |
| Package | pl.pawelkaczmarczyk.pasjans potwierdzone w APK | potwierdzić prawo i rejestrację; po publikacji nie zmieniać jako zwykłej aktualizacji |
| Format | BuildGame.Android ustawia buildAppBundle=false, APK debug certificate | **BLOCKING G01:** przygotować AAB Release, właściwy upload key i Play App Signing. Nie publikować kluczy ani haseł |
| Target API | wymagane API 36 dla nowych app/updates od 2026-08-31; źródło G01; próbnym APK potwierdzono 36 | current Unity setting Auto (0); zamrozić finalny manifest AAB i sprawdzić upload. Nie polegać na samym Auto ani ewentualnej extension |
| Min SDK / 64-bit | min25; ARM64 w APK, IL2CPP | przetestować min supported i współczesne urządzenia, finalne splits i 64-bit native libs |
| 16 KB | zipalign -c -P 16 -v 4 obecnego APK: successful | to sprawdza ZIP alignment, nie wszystkie ELF ani działanie. Przetestować emulator/device 16 KB, AAB splits i .so. Obecna dokumentacja G10 wskazuje blokadę aktualizacji od 2027-02-01; weryfikować warning Console przy upload |
| Wersja | bundleVersion1.0/versionCode11; DisplayVersion odrębny | nowe Android release: zwiększyć AndroidBundleVersionCode zgodnie z AGENTS. Ustalić store version i release metadata |
| Privacy Policy | istnieje tylko projekt w Compliance; brak publicznego URL i dostępu w UI | **BLOCKING P01/P02:** domknąć diagnostykę; uzupełnić administratora, politykę na publicznym, aktywnym, niegeoblokowanym URL bez loginu, dostępnym również z aplikacji; nie publikować draftu/PDF zamiast wymaganej strony |
| Data Safety | projekt odpowiedzi, brak pomiaru silnika | uzupełnić finalne SDK i wszystkie aktywne wersje/tracks w zakresie formularza; nie zatwierdzać „no data” z tego audytu |
| Audience / IARC | brak kont, płatności, UGC, cash gambling; senior-oriented name nie ustala wieku | uczciwe odpowiedzi IARC; nie wymyślać ratingu. Osobno decyzja wieku i Families |
| Ads | brak reklam w kodzie/SDK | deklaracja „No” dla obecnej funkcji, potwierdzić finalną wersję i store content |
| App access | brak loginu i ograniczeń kontem | all functionality available; brak test credentials; podać instrukcję menu/trybów, ranking wyłączony |
| Permissions / SDK | APK tylko INTERNET; Diagnostics unresolved | zbadać finalne manifests/splits, SDK Index/policy warnings. Nie dodawać AD_ID, contacts, camera bez uzasadnienia |
| Account deletion | kont nie ma | N/D teraz; po dodaniu kont wymagany nowy audyt ścieżki w aplikacji i web deletion oraz retencji |
| Payments | brak zakupów i reklam; gra darmowa wg README | billing/IAP N/D; reaudyt przed monetisation, nie wdrażać jako ubocznej części audytu |
| Test production access | typ konta nieustalony | dla kont personal utworzonych po 2023-11-13: min. 12 testerów opted in nieprzerwanie 14 dni w closed test, następnie wniosek production access; potwierdzić obowiązek w Console |
| Listing / release package | prawa A02/A03/A05, notices i podpis niezamknięte | ikona/screenshots/legal contact, prawa marketingowe, crash/ANR/pre-launch report, testy, notices/source offers, finalna zgoda właściciela |

- [ ] Wszystkie wymagane oświadczenia uzupełniono na podstawie zamrożonego builda, bez nierozstrzygniętych założeń.
- [ ] Zachowano datowany eksport/screenshot ustawień i formularzy, z redakcją prywatnych danych.
- [ ] Status i ACTION_REQUIRED sprawdzono ponownie bezpośrednio przed upload.

Nie wykonano upload, logowania ani zmian w Play Console.

Źródła oficjalne: [G01: Target API — nowe aplikacje i aktualizacje: API 36 od 2026-08-31](https://support.google.com/googleplay/android-developer/answer/11926878), [G02: Google Play User data — polityka także bez zbierania danych, link w aplikacji i listing](https://support.google.com/googleplay/android-developer/answer/10144311), [G03: Data Safety — obejmuje SDK i wszystkie aktywne wersje](https://support.google.com/googleplay/android-developer/answer/10787469), [G04: Nowe konta osobiste — 12 testerów, 14 kolejnych dni](https://support.google.com/googleplay/android-developer/answer/14151465), [G05: Android App Bundle](https://developer.android.com/guide/app-bundle), [G06: Play App Signing](https://support.google.com/googleplay/android-developer/answer/9842756), [G07: Target audience](https://support.google.com/googleplay/android-developer/answer/9867159), [G08: Content rating / IARC](https://support.google.com/googleplay/android-developer/answer/9859655), [G09: Android developer verification — regionalnie od 2026-09-30, dalszy rollout 2027](https://developer.android.com/developer-verification), [G10: 16 KB — obecna dokumentacja wskazuje blokadę aktualizacji od 2027-02-01](https://developer.android.com/guide/practices/page-sizes).

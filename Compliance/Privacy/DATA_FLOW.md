# Przepływy danych

**Delta 2026-12-20:** [przegląd publicznej polityki](PUBLIC_POLICY_REVIEW_PL.md) potwierdził, że opisuje ona witrynę, nie Pasjansa ani Unity. W jej HTML są GA/GTM/reCAPTCHA; to nie dowód użycia tych usług przez natywną grę. Nowe prerequisites Unity wymagają powiązania Cloud (w repo `cloudProjectId` puste i `cloudEnabled=0`) i nie wymieniają WebGL jako wspieranej platformy tej usługi Diagnostics. Sama flaga `EngineDiagnostics=1` nie dowodzi transmisji; finalny runtime/profil pozostaje do weryfikacji. Poniższe dane z wcześniejszego audytu należy czytać z tą korektą, bez deklarowania faktycznego zbierania przez niepowiązany projekt.

Last reviewed: 2026-10-21 (zakres aktualizacji: link w menu)  
Project version: v2026.10.21_v07.03_5a0de33 (bundleVersion: 1.0; Android versionCode: 16)  
Unity version: 6000.3.25f1 (e1dba0a9aba4)  
Document status: Requires Review

| Przepływ | Dane | Cel / granica | Dowód i status |
|---|---|---|---|
| Gracz → lokalna logika → lokalny JSON | układ 52/104 kart, gameId UUID, tryb, ruchy, rezultat, completedUtcTicks i savedUtcTicks, checksum | wznowienie i integralność zapisu; brak mapowania na konto | GameState.cs, GameSaveStore.cs, PasjansApp.cs; statycznie potwierdzone |
| Windows → persistentDataPath | klondike-save.json, backup, tmp | LocalLow/PawelKaczmarczyk/Pasjans Dziadka; brak własnego cloud save | pełny zapis do zwykłych plików, bez szyfrowania |
| Android → persistentDataPath | te same dane | app-specific files (typowo Android/data/pl.pawelkaczmarczyk.pasjans/files); kopie OS zależą od OS/backup settings | finalny APK nie deklaruje szczegółowych backup rules; sprawdzić OS backup i shared access |
| WebGL wirtualny filesystem ↔ IndexedDB (IDBFS) | pliki zapisu, kopia, tryb, UUID i daty | lokalna pamięć origin/ścieżki; autoSyncPersistentDataPath=true | template:38–39; bez własnego POST zapisu; quota/eviction nie gwarantują trwałości |
| Przeglądarka → host/CDN | IP, żądany URL, czas, user-agent i ewentualnie referrer — zależne od hostingu | dostarczenie strony/.js/.wasm/.data; logi techniczne mogą być danymi osobowymi | hosting poza repo: REQUIRES_REVIEW; nie wybrano dostawcy |
| Gracz → menu Polityka prywatności → zewnętrzna przeglądarka | stały URL https://pawelkaczmarczyk.pl/polityka-prywatnosci/; zwykłe żądanie przeglądarki do witryny, potencjalnie IP, nagłówki, referrer i istniejące cookies według jej ustawień | wyświetlenie polityki na żądanie gracza; nowa karta WebGL lub domyślna przeglądarka systemu | PasjansApp.OpenPrivacyPolicy: Application.OpenURL; adres nie zawiera układu, gameId ani wyniku; witryna, jej logi/cookies i treść polityki pozostają REQUIRES_REVIEW |
| Runtime Unity → Unity (potencjalnie) | diagnostyka, identyfikator instalacji i dane opisane przez producenta | Engine Diagnostics ustawione 1 mimo disabled legacy services | **P01: BLOCKING deklarację „brak zbierania”** do sprawdzenia finalnego profilu i ruchu |
| Gracz → wydawca przez kontakt | e-mail i treść dobrowolnego zgłoszenia, ewentualny załącznik/log | wsparcie/reklamacja, poza samą grą | kontakt wydawcy nie ustalony; proces/retencja wymagają decyzji |

Aktualizacja 21.10.2026 obejmuje wyłącznie otwieranie zewnętrznego linku i jego przepływ danych. Nie dodano SDK, telemetry, uprawnień, embedded webview ani automatycznego pobierania polityki przez grę. Nie przeprowadzono ponownego audytu całego runtime, hostingu ani treści publicznej polityki; dostępność linku w menu nie zamyka P01/P02 ani pozostałych punktów audytu z 06.10.2026.

Test wersji WWW 21.10.2026 potwierdził otwarcie publicznej strony w osobnej karcie. Widoczna polityka opisuje witrynę pawelkaczmarczyk.pl, cookies i usługi witryny; nie potwierdzono, że obejmuje Pasjansa i diagnostykę Unity. LEGAL/COMPLIANCE REVIEW REQUIRED: właściciel powinien potwierdzić zakres dokumentu dla gry i zewnętrznej witryny przed publikacją.

Nie wykryto w kodzie własnym: reklam, Analytics SDK, IAP, płatności, kont, social login, API, backend, multiplayer gameplay, cloud save, push, lokalizacji, kamery, mikrofonu, kontaktów, Advertising ID ani embedded webview. Multiplayer Center jest narzędziem Editor. Istniejące ranking.json/backup pozostają nietknięte: symbol PASJANS_RANKING nie zdefiniowany. Ich zachowanie nie jest nowym gromadzeniem danych.

Unity Editor/Hub, Git, Gradle i narzędzia dewelopera mogą łączyć się podczas pracy; nie mylić tego z ruchem playera. Nie wykonano przechwycenia sieci Android/Windows/WebGL ani crash trigger. Źródła transmisji systemowej (backup/Store/Defender/przeglądarka) wymagają odróżnienia od transmisji gry.

## Test wymagany przed deklaracją

Zamrozić hashes finalnych AAB/EXE/Web, uruchomić czysty profil urządzenia i przeglądarki, obserwować start, min. 15 minut gry, pauzę, restart, offline i kontrolowany błąd. Rozdzielić żądania zasobów strony od telemetrii; zapisać domeny, inicjatora, zakres danych, odbiorcę, retry po ponownym online i efekt ustawienia Diagnostics. Nie zachowywać payloadów zawierających cudze dane w publicznym repo. Sama cisza w pojedynczym starcie nie dowodzi braku crash transmission.

Źródła oficjalne: [U05: Developer Data — zbieranie powiązane z Diagnostics](https://docs.unity.com/en-us/cloud/developer-data/get-started), [U06: Diagnostics privacy overview — installation ID, role, domyślnie 90 dni](https://docs.unity.com/en-us/cloud/developer-data/privacy-overview).

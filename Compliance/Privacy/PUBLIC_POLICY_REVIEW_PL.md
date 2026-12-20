# Przegląd publicznej polityki prywatności a „Pasjans Dziadka”

Last reviewed: 2026-12-20 (Europe/Warsaw)  
Project version inspected: v2026.10.22_v08.03_7814aab; Android versionCode: 19  
Unity version: 6000.3.25f1  
Document status: Requires Review — analiza i zalecenia, nie gotowa polityka do publikacji

## Wniosek

Zalecana jest **osobna podstrona polityki dla gry**, w tej samej domenie, np. `https://pawelkaczmarczyk.pl/pasjans-dziadka/polityka-prywatnosci/`. To proponowany adres, nie istniejąca/potwierdzona publikacja. Wspólna polityka witryny i gry także jest możliwa, jeśli zakresy są wyraźnie opisane; osobny adres jest tutaj czytelniejszy i łatwiejszy do utrzymania dla Androida, Windows i WebGL. Nie ma wymogu zakładania nowej domeny ani osobnej polityki dla każdego systemu.

Aktualna [polityka witryny](https://pawelkaczmarczyk.pl/polityka-prywatnosci/) definiuje zakres jako serwis internetowy. Omawia formularze, komentarze, logi i statystyki. Nie opisuje gry, lokalnych plików/IndexedDB ani Unity. Imię i nazwisko Paweł Kaczmarczyk oraz kontakt `kontakt@pawelkaczmarczyk.pl` są już podane; można posłużyć się nimi dla gry dopiero po potwierdzeniu, że jest to również rzeczywisty administrator/wydawca gry. Nie zakładamy, że dane kontaktowe są nieznane tylko dlatego, że dawny draft repo miał placeholdery.

Odczyt publicznego HTML zakończył się HTTP 200. Wstępny fetch wyszukiwarki nie udostępnił strony, dlatego treść pobrano bezpośrednio przez HTTPS. Kopia robocza w `Temp/privacy-review/policy.html` (nieprzeznaczona do dystrybucji), SHA-256: `a5db751e80916a019f857c4b2ac4f46f896725c68c306f35b1d7155c117a9bb6`. To hash odczytanej treści HTML zapisanej w UTF-8, nie trwały identyfikator dokumentu WordPress ani hash strony po wykonaniu JS.

## Co uwzględnić w polityce gry

| Obszar | Co dopisać / ustalić | Podstawa w projekcie lub brakująca decyzja |
|---|---|---|
| Zakres i administrator | Nazwa „Pasjans Dziadka”, Android/Windows/WebGL, rzeczywisty wydawca/administrator i kontakt. Wskazać datę aktualizacji. | `PasjansApp.DisplayVersion`, identyfikator Android `pl.pawelkaczmarczyk.pasjans`; dane administratora witryny wymagają potwierdzenia dla gry. |
| Funkcje gry | Brak kont, reklam, zakupów i własnej analityki zachowania w sprawdzonym kodzie; ranking jest wyłączony. Oddzielić te fakty od diagnostyki silnika i statystyk strony. | `Assets/Scripts/`, `Packages/`, brak symbolu `PASJANS_RANKING`. Nie wyciągać z tego automatycznie wniosku „żadne dane nigdy nie są zbierane”. |
| Zapis lokalny | Stan kart, wybrany tryb, licznik ruchów/rezultat i metadane (losowy ID rozdania, daty). Pliki na Androidzie/Windows; IndexedDB w WWW. Kod własny nie wysyła zapisu do wydawcy. | `GameState.cs`, `GameSaveStore.cs`, `PasjansApp.cs` i `autoSyncPersistentDataPath` w template WWW. ID rozdania nie jest ID reklamowym. |
| Retencja i usuwanie | Zapis oraz poprzednia kopia bez automatycznego terminu usunięcia; instrukcja usunięcia danych aplikacji/pliku lub danych witryny. Nowe rozdanie nie gwarantuje usunięcia starej kopii. Oddzielić kopie systemowe i cache przeglądarki. | Lokalny zapis/backup; OS backup i finalne ustawienia platformy do sprawdzenia. Nie obiecywać usunięcia wszystkich kopii po odinstalowaniu. |
| Diagnostyka | Ostatecznie wskazać, czy wysyłanie do Unity jest włączone. Jeśli tak: rzeczywiste kategorie, cele, podstawa prawna, role/odbiorcy, okresy, transfery i procedura praw użytkownika. | Stan nierozstrzygnięty dla finalnego builda; szczegóły poniżej. Samo wymienienie Unity lub link do jego polityki nie zastępuje informacji wydawcy. |
| WWW / pobieranie / kontakt | IP i logi hostingu, rzeczywisty dostawca/odbiorcy oraz retencja; e-mail i załączniki zgłoszeń, cel/podstawa i retencja korespondencji. | Nie znamy hostingu/regionu/ustawień logów ani procesu wsparcia gry. Obecny okres 2 lat dla formularza witryny nie staje się automatycznie okresem dla diagnostyki lub save. |
| Pamięć i trackery WWW | Wyjaśnić IndexedDB i cache. Oddzielić niezbędny zapis usługi od opcjonalnej analityki/marketingu. Opisać faktycznie używane narzędzia i mechanizm wyboru. | Własny template nie ładuje zewnętrznych trackerów; WordPress, w którym będzie osadzona gra lub polityka, może je dodawać. Sam brak cookies w C# nie rozstrzyga całej strony. |
| Prawa i odbiorcy | Prawa wynikające z rzeczywistych podstaw przetwarzania, kontakt do ich realizacji, skarga do Prezesa UODO, odbiorcy, zabezpieczenia ewentualnych transferów poza EOG. | Nie wymyślać DPO, konkretnego regionu hostingu, SCC ani terminów usuwania. Administrator nie ma zdalnego dostępu do lokalnego save tylko przez sam fakt wydania gry. |
| Odbiorcy wiekowi | Ustalić rzeczywistą grupę docelową i ewentualne zasady dotyczące dzieci; dostosować SDK i deklaracje sklepu. | Brak kont nie przesądza, że przetwarzanie danych dzieci nie występuje. Nie zgadywać wieku/IARC/Families. |

Właściwe podstawy należy przypisać do konkretnych celów. Nie wpisywać jednej ogólnej zgody na całą grę, logi, korespondencję i diagnostykę. Zakres obowiązku informacyjnego: [RODO art. 13](https://eur-lex.europa.eu/eli/reg/2016/679/oj?locale=pl).

## Unity — co wiemy, a czego nie

Potwierdzony odczyt repo:

- `ProjectSettings/UnityConnectSettings.asset`: `InsightsSettings.m_EngineDiagnosticsEnabled: 1`; legacy Unity Analytics, Ads i Cloud Diagnostics reporting są wyłączone.
- `ProjectSettings/ProjectSettings.asset`: `cloudProjectId` i `organizationId` puste, `cloudEnabled: 0`; `submitAnalytics: 1`, `usePlayerLog: 1`.
- Lokalny log lub obecność crash handlera nie dowodzą wysyłki do Unity. Ustawienie `submitAnalytics` bez kontekstu usług również nie identyfikuje faktycznej transmisji.
- Pliki `Library/BuildProfiles/SharedProfile.asset` i lokalne `PlatformProfile.*.asset` mają surowe pole `m_BuildProfileEngineDiagnosticsState: 2`; bez zweryfikowanego mapowania tej wartości nie nazwano jej włączoną, wyłączoną ani domyślną.

**Korekta względem skrótowego odczytu wcześniejszego audytu:** obecna dokumentacja Unity wymaga również powiązania projektu z Unity Cloud. Repo wskazuje niespełniony warunek. Nie ma podstaw twierdzić, że gra już wysyła dane do nowego Diagnostics wyłącznie dlatego, że flaga ma wartość 1. Dokumentowana lista wspieranych platform tej usługi zawiera Android/iOS/macOS/Windows, bez WebGL. Nie dowodzi to braku innych połączeń w silniku lub stronie WWW. [Unity — prerequisites](https://docs.unity.com/en-us/cloud/developer-data/prerequisites).

Dla Unity 6.2–6.6 ustawienie projektu może zostać nadpisane w Build Profile. Przed finalnym zdaniem polityki należy sprawdzić właściwe profile, powiązanie Cloud/Dashboard i gotowe pliki; jeśli usługa ma być wyłączona, jawnie ustawić wyłączenie w osobnej zmianie i zweryfikować nowy build. Sam dopisek do polityki nie wyłącza transmisji. [Konfiguracja Unity](https://docs.unity.com/en-us/cloud/developer-data/configure-diagnostics-editor).

Jeżeli Diagnostics będzie faktycznie używane: dokumentacja wymienia installation ID, wskazuje dewelopera jako administratora i Unity jako procesora, podaje domyślną retencję 90 dni oraz brak własnego mechanizmu opt-in/opt-out. DPA dotyczy tej usługi. Są to fakty dostawcy, nie potwierdzone ustawienia tej gry. [Privacy overview](https://docs.unity.com/en-us/cloud/developer-data/privacy-overview).

Zakres danych technicznych trzeba dopasować do rzeczywiście włączonych opcji: [Collection Settings](https://docs.unity.com/en-us/cloud/developer-data/collection-settings) wymienia logi awarii, telemetrię i metadane konfiguracji. Nie przepisywać całego katalogu danych z ogólnej polityki Unity jako danych zbieranych przez tę grę.

Dodatkowe opcje wykorzystania danych w Dashboard mogą zmienić role: dla Customer facing features and functionality lub Modeling contributions aggregated insights Unity wskazuje rolę odrębnego administratora. Nie znamy ustawień Dashboard i nie przypisujemy tych celów grze. Region/transfery i rzeczywiste okresy należy potwierdzić w konfiguracji i właściwych umowach. [Usage Settings](https://docs.unity.com/en-us/cloud/developer-data/data-usage-settings), [Unity DPA](https://unity.com/legal/unity-data-processing-addendum-dpa).

## Osobny problem strony WordPress

W odczytanym HTML samej strony polityki są: Google Analytics (`gtag.js` i wywołanie konfiguracji), Google Tag Manager oraz Google reCAPTCHA/Contact Form 7. Banner cookieconsent jest konfigurowany jako `type: info`; HTML nie zawiera ustawień `analytics_storage`/`ad_storage`. To konkretny sygnał do sprawdzenia mechanizmu zgód. Nie wykonano JS ani pomiaru żądań/cookies przed zgodą, po odmowie i po akceptacji; nie uznano samego HTML za kompletny dowód zachowania wszystkich tagów GTM lub naruszenia prawa.

W polityce witryny należy zweryfikować:

1. Rzeczywiste mechanizmy analityki/reCAPTCHA i role Google, odbiorców, okresy oraz transfery. Wymienienie STAT4U nie dowodzi jego aktywności, a GTM może uruchamiać dodatkowe tagi niewidoczne w statycznym HTML.
2. Kategoryczne zapewnienia o anonimowości. Brak przypisania do nazwiska nie oznacza sam w sobie anonimizacji; używanie identyfikatorów i IP wymaga faktycznej oceny konfiguracji.
3. Opis zgody przez ustawienia przeglądarki i działanie informacyjnego banera. W zakresie wymagającym zgody musi ona być uprzednia i ważna; niezbędne operacje mają odrębny wyjątek. Sam komunikat lub instrukcja wyłączenia cookies nie wykazują skutecznej zgody na uruchomioną analitykę. [Art. 399 PKE](https://eli.gov.pl/api/acts/DU/2024/1221/text.html), [UODO — cookies](https://nowybiuletyn.uodo.gov.pl/problematyka-ochrony-danych-osobowych-a-pliki-cookies/).
4. Spójność podstaw: ogólna wzmianka o zgodzie nie powinna kolidować ze wskazaną dalej podstawą uzasadnionego interesu dla kontaktu/komentarzy. Cele, podstawy i retencję opisać osobno.

Dla polityki gry zalecana jest prosta publiczna strona bez zbędnych skryptów analitycznych i reCAPTCHA. Sam nowy slug WordPress nie zapewnia tego — wspólne wtyczki mogą dołączyć te same skrypty do każdej podstrony. Jeżeli gra WebGL będzie osadzona w tym WordPressie, obejmuje ją także faktyczne zachowanie strony osadzającej.

## Proponowany początek nowej polityki

Poniższy tekst ma potwierdzony zakres techniczny kodu własnego, ale **nie jest kompletną polityką** i nie rozstrzyga diagnostyki ani danych administratora:

> Niniejsza polityka dotyczy gry „Pasjans Dziadka” w wersji na Androida, Windows oraz w przeglądarce internetowej. Gra nie wymaga założenia konta. Stan rozgrywki i wybrany tryb są zapisywane lokalnie: w plikach aplikacji na Androidzie i Windows, a w wersji przeglądarkowej w pamięci IndexedDB. Kod własny gry nie przesyła zapisów rozgrywki do wydawcy. Usunięcie danych aplikacji lub danych witryny może spowodować utratę zapisu.

Następnie dodać ustalonego administratora/kontakt, pełny zakres danych i usuwania, wybrany zgodny z finalnym buildem wariant diagnostyki, hosting/wsparcie, odbiorców/transfery i prawa. Nie publikować zamiast tego ogólnego zdania „Unity może zbierać różne dane” ani kopiować całej polityki Unity jako polityki gry.

## Kroki do publikacji

1. Ustalić finalną konfigurację diagnostyki dla wydania i zweryfikować ją na gotowych artefaktach. P01 nadal otwarty w tym zakresie.
2. Potwierdzić administratora gry, hosting/pocztę, retencję, odbiorców/transfery i grupę docelową; dokończyć osobną politykę dla gry. Istniejący `Compliance/Legal/PrivacyPolicy_PL.md` jest roboczą bazą, nie gotowym tekstem.
3. Udostępnić publiczny HTML bez logowania/geoblokady, z jasnym tytułem/nazwą gry; zapewnić dostęp z gry i wpisać zgodny URL w Play Console. Osobna podstrona jest zaleceniem organizacyjnym, nie wymogiem platformy. [Google Play — User Data](https://support.google.com/googleplay/android-developer/answer/10144311?hl=pl).
4. Przy nowej stronie polityki zmienić URL w grze w osobnym poleceniu zmieniającym kod, z aktualizacją DisplayVersion i nowymi buildami. Obecna analiza nie zmienia kodu, linku ani wersji.
5. Zsynchronizować Data Safety z faktycznym zachowaniem Androida i aktywnymi wersjami aplikacji; nie utożsamiać każdej operacji strony WWW z automatycznym zbieraniem danych w aplikacji Android.

**LEGAL/COMPLIANCE REVIEW REQUIRED:** publikacja polityki gry wymaga rozstrzygnięcia P01 i powyższych danych wydawcy/dostawców oraz kontroli mechanizmu zgód strony. Analiza obejmuje treść polityki, statyczny HTML i repo, a nie test sieciowy gotowej aplikacji, konfigurację prywatnego Dashboard, całego kontenera GTM czy prawne zatwierdzenie wdrożenia.

# Kategorie danych i odpowiedzialność

Last reviewed: 2026-10-06  
Project version: v2026.10.05_06_v01_2a372d7 (bundleVersion: 1.0; Android versionCode: 11)  
Unity version: 6000.3.25f1 (e1dba0a9aba4)  
Document status: Requires Review

| ID | Dane | Miejsce / odbiorca | Cel | Podstawa / retencja | Ocena |
|---|---|---|---|---|---|
| D01 | stan kart, liczba talii, wybór następnej gry, ruchy, wynik | tylko lokalny save kodu własnego | wznowienie | nie przypisano automatycznie RODO; jeśli powiązane z osobą, ocenić art. 6 ust. 1 lit. b | kod zweryfikowany; brak TTL |
| D02 | losowy gameId UUID, savedUtcTicks, completedUtcTicks | lokalny save i backup | integralność/rozróżnienie rozdań/kompatybilność | UUID rozdania nie jest Advertising ID ani ID konta; może być danymi osobowymi po powiązaniu | lokalnie, nie przesyłane przez kod własny |
| D03 | dawne ranking entries: gameId, czas, moves, grandpaWin | stare ranking.json/backup | obecnie żaden odczyt/zapis | bez TTL, zachowanie starego pliku | PASJANS_RANKING off; nie deklarować aktywnego rankingu |
| D04 | Player.log, wyjątki, ścieżki/OS dane runtime | lokalny Windows/Android logs; UnityCrashHandler64.exe | diagnostyka lokalna | usePlayerLog=1; dokładny zakres/rotation silnika do sprawdzenia | nie utożsamiać pliku crash handler z dowodem wysyłania |
| D05 | Unity Diagnostics installation ID i diagnostyka | możliwy Unity service | stabilność | właściwa podstawa, DPA, transfer i retencja do potwierdzenia. U06 podaje default 90 dni, nie potwierdzono konkretnego deploymentu | P01 REQUIRES_REVIEW/BLOCKING disclosure |
| D06 | IP, URL, czas, user-agent, referrer | planowany host/CDN | dostarczenie i ochrona WWW | proponowana art. 6 ust. 1 lit. f po ocenie interesu; rzeczywista retencja/dostawca nieznane | nie stwierdzono wdrożonego hostingu |
| D07 | kontakt e-mail/treść i załącznik zgłoszenia | wybrana skrzynka wydawcy | odpowiedź, reklamacja | lit. b/f lub lit. c według przypadku; nie stosować automatycznie zgody do każdej reklamacji | administrator/proces/retencja nieznane |

Nie odnaleziono pól nazwiska, e-maila, adresu, płatności ani kont graczy w save. Nie wyciągać z tego wniosku, że wszystkie UUID/logi/IP są anonimowe. Dane lokalne mogą być skopiowane przez mechanizmy systemu albo użytkownika; gra nie implementuje własnej chmury.

Źródła oficjalne: [L01: RODO / GDPR](https://eur-lex.europa.eu/eli/reg/2016/679/oj), [U06: Diagnostics privacy overview — installation ID, role, domyślnie 90 dni](https://docs.unity.com/en-us/cloud/developer-data/privacy-overview).

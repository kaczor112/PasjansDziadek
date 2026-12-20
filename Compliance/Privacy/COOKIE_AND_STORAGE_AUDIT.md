# Cookies, IndexedDB i lokalny zapis

**Delta 2026-12-20:** odczyt HTML publicznej strony polityki `pawelkaczmarczyk.pl/polityka-prywatnosci/` ujawnił GA/GTM, reCAPTCHA i baner cookieconsent typu `info`. Nie wykonano testu dynamicznego zgód/cookies; brak trackerów we własnym template gry nie oznacza ich braku w WordPressie osadzającym grę/politykę. Szczegóły, brakujące zapisy i proponowana osobna podstrona: [PUBLIC_POLICY_REVIEW_PL](PUBLIC_POLICY_REVIEW_PL.md). Poniższe wiersze z 6.10 opisują własny kod/template; nie wykluczają skryptów dostarczonych przez witrynę.

Last reviewed: 2026-10-06  
Project version: v2026.10.05_06_v01_2a372d7 (bundleVersion: 1.0; Android versionCode: 11)  
Unity version: 6000.3.25f1 (e1dba0a9aba4)  
Document status: Requires Review

| Platforma / storage | Własny kod / konfiguracja | Trwałość / kontrola |
|---|---|---|
| Windows/Android filesystem | klondike-save.json, backup.json, tmp; JSON stan kart/tryb/UUID/datowanie; checksum SHA-256 | bez TTL; usunięcie plików/app data; uninstall może usuwać dane, OS backup może zachować kopię |
| Web IDBFS IndexedDB | Application.persistentDataPath; autoSyncPersistentDataPath=true w template | domena/origin i ścieżka; usunięcie site data, quota/eviction, private mode; zapis po refresh wymaga udanej synchronizacji |
| Web Unity cache | ProjectSettings.webGLDataCaching=1 | osobny możliwy UnityCache zasobów .data, zależny od loader/config; sprawdzić finalną stronę; nie utożsamiać z zapisami gry |
| Cookies/localStorage/PlayerPrefs | brak bezpośrednich wywołań w kodzie własnym/template | nie stwierdzono ich użycia; Unity runtime/hosting lub browser nie zostały wykluczone testem dynamicznym |
| Trackery/ads/CDN | brak własnych zewnętrznych skryptów w template | hosting i Diagnostics P01 pozostają nieznane |

Art. 399 PKE dotyczy informacji w terminalu, także IndexedDB i localStorage oraz informacji niebędących danymi osobowymi. Brak cookie nie oznacza automatycznie braku obowiązku zgody. Ocena niezbędności zapisu automatycznego i cache wymaga decyzji dla żądanej usługi. Nie przesądzono, że wszystko „techniczne” jest zwolnione. Niezbędna pamięć służąca wyraźnie żądanemu wznowieniu może podlegać wyjątkowi; zachować uzasadnienie i jasną informację. Wszystkie nietechniczne trackery uruchamiać dopiero po ważnej zgodzie, z równie łatwą odmową/wycofaniem. Nie dodawać banera wyłącznie na podstawie nazwy IndexedDB — najpierw rzeczywista ocena storage.

Źródła oficjalne: [L05: Prawo komunikacji elektronicznej — art. 399 obejmuje pamięć urządzenia, nie tylko cookies](https://eli.gov.pl/api/acts/DU/2024/1221/text.html), [L01: RODO / GDPR](https://eur-lex.europa.eu/eli/reg/2016/679/oj).

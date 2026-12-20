# WebGL — publikacja strony

Last reviewed: 2026-10-06  
Project version: v2026.10.05_06_v01_2a372d7 (bundleVersion: 1.0; Android versionCode: 11)  
Unity version: 6000.3.25f1 (e1dba0a9aba4)  
Document status: Requires Review

**Status: RED — hosting i dokumenty publiczne nie są wdrożone.** README `mojastrona.pl` to przykład, nie potwierdzona domena.

- [ ] Zamknąć IP/licencje i P01; potwierdzić [UZUPEŁNIĆ: domena i publiczny URL polityki prywatności] oraz realnego wydawcę.
- [ ] HTTPS z poprawnym certyfikatem i współczesnym TLS dla strony/downloadów, bez mixed content; HSTS po sprawdzeniu domeny i subdomen. Przetestować docelowy host/CDN.
- [ ] Przed grą widoczne dane usługodawcy, polityka, regulamin/EULA i notices. Obecny template ma tylko canvas/loading — nie ma tych linków. Udostępnić dokumenty w formie możliwej do zapisania.
- [ ] Określić hosting/CDN/pocztę, DPA gdy potrzebne, access logs, retencję, uprawnienia, regiony i transfery poza EOG. Repo nie obejmuje hostingu.
- [ ] Zbadać Cookies/IndexedDB/cache/localStorage i żądania w czystej przeglądarce. IDBFS autosync jest włączone; webGLDataCaching=1. Uzasadnić strict necessity albo uzyskać wymaganą zgodę przed storage/trackers. Nie dodawać trackera pod etykietą „techniczny”.
- [ ] Analytics/reklamy nie występują w template; hosting/injection/Diagnostics zweryfikować osobno. Nietechniczne trackery wymagają właściwych zgód i aktualizacji dokumentów przed startem.
- [ ] Wgrać cały index.html + Build i potrzebne zasoby ze względnymi URL. Compression Disabled w BuildGame.Web. Ustawić .wasm application/wasm, typy JS/data i MIME nosniff; nie używać file://.
- [ ] CSP testować najpierw Report-Only: script-src z hash/nonce inline script i własnych plików, style-src z hash/nonce, object-src none, base-uri self, ograniczone connect-src i frame-ancestors. Unity/Wasm może wymagać wasm-unsafe-eval i innych wyjątków: dopuścić tylko potwierdzone potrzeby. Nie wkleić uniwersalnej CSP blokującej grę lub zezwalającej na dowolne skrypty.
- [ ] Permissions-Policy ograniczająca camera/microphone/geolocation, jeśli host wspiera; nie wymuszać COOP/COEP bez potrzeby. webGLThreadsSupport=0, więc nie wnioskowano wymogu cross-origin isolation dla obecnej gry.
- [ ] Przeskanować finalne JS/Wasm/config pod kątem secrets. Wszystko klientowe może zostać odczytane. Publiczny identyfikator usługi nie musi być secret; rozróżnić uprawnienia i klucze prywatne.
- [ ] Cache/update: index i loader bez długiego immutable, wersjonowane pliki Build z kontrolowanym cache, atomowy upload, uniknąć mieszania starych JS/data/wasm. webGLNameFilesAsHashes=0. Stała domena/ścieżka dla save; zmiana path może odciąć poprzedni save. Test restartu/refresh/nowej wersji/quota/private mode.
- [ ] Zabezpieczyć hosting least privilege, MFA, patching, backups, brak directory listing i publikowania .git/kluczy/source/logów. TLS/HTTP headers i rollback przetestować, nie zakładać na podstawie buildera.
- [ ] Powiadomienia o poprawkach i wsparciu; finalny hash manifest i akceptacja właściciela w Releases.

Brak kodu własnego przesyłającego save nie oznacza braku logów IP lub diagnostyki całej witryny.

Źródła oficjalne: [L01: RODO / GDPR](https://eur-lex.europa.eu/eli/reg/2016/679/oj), [L05: Prawo komunikacji elektronicznej — art. 399 obejmuje pamięć urządzenia, nie tylko cookies](https://eli.gov.pl/api/acts/DU/2024/1221/text.html), [L06: Ustawa o świadczeniu usług drogą elektroniczną — tekst jednolity](https://eli.gov.pl/eli/DU/2024/1513/ogl), [U05: Developer Data — zbieranie powiązane z Diagnostics](https://docs.unity.com/en-us/cloud/developer-data/get-started).

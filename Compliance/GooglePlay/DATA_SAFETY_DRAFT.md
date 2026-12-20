# Data Safety — robocze odpowiedzi

**Delta 2026-12-20:** flaga Diagnostics=1 nie stanowi dowodu zbierania danych. Aktualne prerequisites Unity wymagają linkowania Cloud; w repo `cloudProjectId` jest puste i `cloudEnabled=0`. Draft nadal nie jest gotowy do wysłania, bo nie zweryfikowano finalnego profilu/artefaktu i jego ruchu. Publiczna polityka opisuje dziś witrynę, nie całą grę; [przegląd i aktualne źródła](../Privacy/PUBLIC_POLICY_REVIEW_PL.md). Nie przypisywać Androidowi automatycznie wszystkich trackerów WordPressa, ale uwzględnić faktyczne przepływy aplikacji i aktywnych wydań.

Last reviewed: 2026-10-06  
Project version: v2026.10.05_06_v01_2a372d7 (bundleVersion: 1.0; Android versionCode: 11)  
Unity version: 6000.3.25f1 (e1dba0a9aba4)  
Document status: Draft

**Draft — NOT READY FOR SUBMISSION. P01 blokuje odpowiedź o całej aplikacji.**

| Pytanie / kategoria | Robocza odpowiedź | Dowód / co domknąć |
|---|---|---|
| Does your app collect or share required user data types? | **REQUIRES_REVIEW — nie zaznaczać „No” jeszcze** | własny kod nie przesyła save, ale Engine Diagnostics=1; U06 podaje installation ID i diagnostykę |
| Personal info / financial / health / contacts / location / photos / audio | brak takich funkcji/pól w kodzie własnym | potwierdzić cały silnik/runtime i finalną wersję; brak uprawnienia nie dowodzi pełnego braku wszystkich kategorii danych |
| App activity (game saves / moves) | tylko lokalnie, bez transmisji własnego kodu | samo local processing nie jest „collected” w definicji Play. gameId jest UUID rozdania, nie ad identifier |
| App info and performance (diagnostics/crash) | **REQUIRES_REVIEW** | ustalić actual Diagnostics; zaklasyfikować crash logs/diagnostics i cele według Unity data-safety doc, nie ze samej nazwy SDK |
| Device or other identifiers | **REQUIRES_REVIEW** | installation-specific ID według U06, jeśli service aktywny; gameId lokalny nie ma tego samego znaczenia |
| Shared data | **REQUIRES_REVIEW** | outsourcing processor może podlegać definicyjnemu wyjątku „sharing”, ale nie usuwa „collection”; ocenić actual DPA/use |
| Encrypted in transit? | N/D dla tylko lokalnego save; inne transmisje wymagają sprawdzenia | nie wpisywać „Yes” wyłącznie dlatego, że hosting będzie HTTPS; finalna diagnostyka i wszystkie transfery muszą spełniać deklarację |
| Deletion requests | brak kont i zdalnego dostępu do lokalnych save; Diagnostics unresolved | lokalne app/site-data deletion nie dowodzi obsługi zebranej diagnostyki. Jeżeli zbierana, ustalić procedurę i URL zgłoszeń |
| Accounts / account deletion | brak możliwości utworzenia konta | N/D do czasu zmiany funkcji; nie wymyślać credentials |
| Security badges / independent review | brak dowodu certyfikacji/review | nie deklarować badge |

Osobna strona WebGL/hosting i kontakt e-mail nie są automatycznie kategoriami Androidowego formularza, jeśli Android ich nie integruje lub nie otwiera. Wszystkie rzeczywiste SDK transfery Android muszą być jednak objęte odpowiedzią. Po wyłączeniu Diagnostics i dynamicznym potwierdzeniu braku innych transferów można przygotować „No data collected/shared”; obecny audyt nie nadaje takiego statusu. Zachować wersję i hash AAB, finalny raport permissions, domeny i evidence. Formularz obejmuje sumę zachowania aktywnie dystrybuowanych wersji według G03.

Źródła oficjalne: [G03: Data Safety — obejmuje SDK i wszystkie aktywne wersje](https://support.google.com/googleplay/android-developer/answer/10787469), [G02: Google Play User data — polityka także bez zbierania danych, link w aplikacji i listing](https://support.google.com/googleplay/android-developer/answer/10144311), [U05: Developer Data — zbieranie powiązane z Diagnostics](https://docs.unity.com/en-us/cloud/developer-data/get-started), [U06: Diagnostics privacy overview — installation ID, role, domyślnie 90 dni](https://docs.unity.com/en-us/cloud/developer-data/privacy-overview).

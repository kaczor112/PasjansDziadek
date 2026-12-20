# Retencja i usuwanie danych

Last reviewed: 2026-10-06  
Project version: v2026.10.05_06_v01_2a372d7 (bundleVersion: 1.0; Android versionCode: 11)  
Unity version: 6000.3.25f1 (e1dba0a9aba4)  
Document status: Requires Review

| Zbiór | Rzeczywisty stan | Decyzja / mechanizm |
|---|---|---|
| Save i backup | brak TTL, poprzedni poprawny stan pozostaje kopią; tmp usuwany best-effort | gracz usuwa app/site data lub pliki. „Nowa gra” zastępuje bieżący stan, backup może zawierać poprzednią grę; nie nazywać tego pełnym usunięciem |
| Ranking history | brak bieżącego odczytu/zapisu/usuwania | zachować zgodnie z regułą projektu; poinformować o starych plikach. Reaudyt po PASJANS_RANKING |
| Lokalne Player.log/crash | logging włączony; rotation/zakres zależy od silnika | ustalić przy release; log zawierający paths/device info może wymagać ograniczenia dostępu |
| Host/CDN access logs | brak wdrożonego hosta w repo | [UZUPEŁNIĆ: okres retencji logów WWW i uzasadnienie]; potwierdzić backup/rotację/dostęp |
| Kontakt/reklamacje | kanał jeszcze nie podany | [UZUPEŁNIĆ: okres retencji zgłoszeń i uzasadnienie]; rozdzielić zwykłe wsparcie i dokumenty konieczne do roszczeń/obowiązków |
| Unity Diagnostics | nie potwierdzono transmisji ani ustawień usługi | U06 deklaruje default 90 dni; to informacja dostawcy, nie ustalony okres gry. [UZUPEŁNIĆ: wynik audytu Diagnostics, retencja, podstawa, odbiorcy i transfery] |
| Artefakty release / SBOM / incydenty | procedura dopiero utworzona | nie zawierać pełnych PII payloadów; okres dokumentów compliance ustalić zgodnie z CRA i właściwymi obowiązkami, jeśli mają zastosowanie |

Usuwanie site data kasuje save i cache na tym origin; domena/przeniesienie ścieżki może tworzyć nową przestrzeń. Wydawca nie ma API do zdalnego kasowania lokalnego zapisu gracza. W zgłoszeniu praw nie żądać dodatkowych identyfikatorów tylko po to, żeby zidentyfikować anonimowy lokalny save. Kopie systemowe zarządza się według systemu gracza.

Źródła oficjalne: [U06: Diagnostics privacy overview — installation ID, role, domyślnie 90 dni](https://docs.unity.com/en-us/cloud/developer-data/privacy-overview), [L01: RODO / GDPR](https://eur-lex.europa.eu/eli/reg/2016/679/oj).

# Kontrola wykonanej dokumentacji

Last reviewed: 2026-10-06  
Project version: v2026.10.05_06_v01_2a372d7 (bundleVersion 1.0; Android versionCode 11)  
Unity version: 6000.3.25f1  
Document status: Verified

Verified odnosi się wyłącznie do kontroli technicznych poniżej. **Nie oznacza potwierdzenia zgodności prawnej, praw do assetów, prywatności runtime ani gotowości release.**

- Wszystkie 38 wymaganych głównych ścieżek z polecenia istnieją i zawierają treść (nie puste atrapy).
- Wersje wszystkich 65 lokalnych package.json odpowiadają resolved packages-lock.json; 313 rekordów licencyjnych jest obecnych, bez utożsamiania liczby z unikalnymi SDK.
- Odczytano i zachowano 66 plików tekstów licencji/notices OSS. Pełne Apache-2.0 i MPL-2.0 nie są skrótem. Nie skopiowano pełnych proprietary Iconmonstr/Tetgen contracts.
- Wszystkie dokumenty Markdown mają datę, wersję projektu/Unity i status; żaden publiczny tekst z otwartymi decyzjami nie jest Verified. PL/EN pozostają Draft.
- Wszystkie lokalne Markdown linki rozstrzygają się do istniejących plików; wszystkie szczegółowe pola do uzupełnienia są zebrane w ACTION_REQUIRED.
- Nie ma znaków replacement U+FFFD ani ujawnionych values sekretów w danych audytu. Ograniczony bieżący check literals nie znalazł kandydatów: secret-pattern-check.json; nie wykonano pełnego secret scan historii.
- Reguły ignore przetestowano dla .keystore/.jks/.pfx/.p12/.key/.env.production i Signing/Private; .cer/.crt/.pub, public.key/*.public.key, public.pem i .env.example pozostają nieignorowane.
- Baseline hash potwierdza brak zmian w BuildGame.cs, SmokeCapture.cs, PasjansApp.cs, ProjectSettings.asset, README, Documentation/Testowanie.md i Web template w tym audycie. Poprzednie dirty changes zachowano; dopisano tylko AGENTS, .gitignore i Compliance.
- STATUS zaczyna się od COMPLIANCE STATUS: RED. Błędy praw/Diagnostics/AAB/signing/hosting nie zostały „zamknięte” samym stworzeniem dokumentacji.
- Zweryfikowano aapt2 finalny APK manifest/badging, apksigner, Authenticode i Windows metadata, hashes oraz ZIP alignment16KB. Ograniczenia są w artifact-verification.json. Nie wykonano dynamic network capture, malware/pełnego CVE/SCA ani deployment/Play Console audit.
- Git diff --check dla zmian śledzonych przeszedł; nie uruchamiano nowych testów gameplay/Unity build przy samych Markdown/ignore rules.

Pełna lista plików i wynik audytu: [AUDIT_REPORT](../AUDIT_REPORT.md). Powtórzyć kontrole po zmianach; hashes artefaktów nie potwierdzają automatycznie finalnego source revision.

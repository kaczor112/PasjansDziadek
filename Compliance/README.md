# Compliance — system dokumentacji

Last reviewed: 2026-10-06  
Project version: v2026.10.05_06_v01_2a372d7 (bundleVersion: 1.0; Android versionCode: 11)  
Unity version: 6000.3.25f1 (e1dba0a9aba4)  
Document status: Requires Review

Punkt wejścia: [STATUS](STATUS.md), następnie [ACTION_REQUIRED](ACTION_REQUIRED.md). Audyt z 2026-10-06 dotyczy istniejącego **dirty working tree**, nie wyłącznie Git HEAD ani przyszłej publikacji. Dokumentacja nie jest opinią kancelarii i nie potwierdza pełnej zgodności. Nie zastępuje decyzji właściciela lub wymaganej oceny prawnej.

Uzupełnienie 22.10.2026: [co potwierdzić w sprawie praw, gdzie powstają grafiki i co oznacza generowanie](Licenses/RIGHTS_GUIDE_PL.md). Nowy dowód wiąże miniaturę/szablon z oficjalną dystrybucją Unity; nie wymaga od właściciela wykazywania autorstwa cudzych składników.

| Katalog | Funkcja |
|---|---|
| Legal | projekty publicznych tekstów PL/EN, copyright i rzeczywiste ustalone notices |
| Licenses | software/asset inventory, source provenance, pełne teksty OSS, rejestry font/audio/grafik/Asset Store/proprietary |
| Privacy | przepływy, dane, SDK/engine, permissions, storage i retencja |
| GooglePlay | aktualna checklista, robocze formularze i nierozstrzygnięte decyzje wieku/diagnostyki |
| Windows / Web | checklists, signing i wymagania strony/hostingu |
| Security | zależności, proces bezpieczeństwa, podatności/incydenty i CRA |
| Releases | sposób archiwizacji każdego finalnego wydania, bez fikcyjnych approvals |
| Evidence | odczytane metadane/sha256/indexes, wersje pakietów, notices i manifest gotowego próbnego APK; dane audytu, nie standardowy finalny SBOM |

## Utrzymanie

1. Przy dependency/asset change: zestawić `Packages/manifest.json`, `packages-lock.json`, package.json, wszystkie nested LICENSE/NOTICE, POM/AAR/JAR META-INF i .asmdef/native plugin importer settings. `rg --files --hidden --no-ignore Assets Packages ProjectSettings` służy inwentaryzacji; licencję trzeba odczytać, nie wykrywać tylko po nazwie.
2. Przy zmianie SDK/permissions/storage/network: ponowić DATA_FLOW, DATA_INVENTORY, SDK/PERMISSIONS/COOKIE audits, retencję, publiczne Privacy PL/EN i Data Safety. Nie zakładać, że disable Analytics wyłącza Engine Diagnostics.
3. Utrzymać [SOURCE_PROVENANCE](Licenses/SOURCE_PROVENANCE.md): źródło, autor, wersja, licencja, potwierdzenie rights, hash i receipt identifier. Własność repo nie jest dowodem własności materiałów.
4. Przed pierwszym/dużym release lub nowym kanałem/ads/payment/account/telemetry: na nowo sprawdzić oficjalne SOURCES. Daty audytu nie są wieczną gwarancją. Status dokumentu `Verified` dotyczy wyłącznie faktycznie zamkniętej kontroli; nie używać dla draftu z placeholderami.
5. Zamrozić finalny build i dowody według Releases/README. Evidence source-file-index pochodzi z końcowego skanu źródeł po dopisaniu AGENTS i .gitignore; baseline użyty do kontroli zachowania kodu pochodzi sprzed zmian compliance. Próbnym APK/EXE nie przypisano automatycznie aktualnego kodu, dlatego istnieje osobna lista artefaktów.
6. Ręczne dane firmy, prawne decyzje, potwierdzone licencje i wyjątki zachować z datą/osobą; nowy sprzeczny dowód zgłosić, nie nadpisywać po cichu. Zmianę statusu blocker zapisać z dowodem i zakresem.

## Publiczne dokumenty

Legal drafts wymagają uzupełnienia i zamknięcia P01/IP blockers; nie publikować ich z polami [UZUPEŁNIĆ]. Przed dystrybucją zapewnić realny dostęp z gry/strony, pełne teksty wymaganych licencji i covered source, jeśli potrzebne. Sam katalog Compliance nie dodaje menu ani linków do playera. W audycie dokumentacji nie zmieniono DisplayVersion ani AndroidBundleVersionCode, ponieważ nie zmieniano kodu gry i nie tworzono wydania Androida.

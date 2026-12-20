# Dokumentacja każdego wydania

Last reviewed: 2026-10-06  
Project version: v2026.10.05_06_v01_2a372d7 (bundleVersion: 1.0; Android versionCode: 11)  
Unity version: 6000.3.25f1 (e1dba0a9aba4)  
Document status: Requires Review

Nie utworzono fikcyjnego zatwierdzonego release. Aktualny audyt i próbne artefakty nie są publicznym wydaniem. Dla następnego release dodać katalog `YYYY-MM-DD_<wersja>` z poniższymi informacjami (bez sekretów i danych graczy):

| Rekord | Co zachować |
|---|---|
| RELEASE_RECORD.md | data, autor approval, kanały/kraje, DisplayVersion, store bundleVersion/versionCode, Unity revision, upstream commit i stan dirty, build flags/profile |
| ARTIFACTS.sha256 | hashes finalnych podpisanych/pakowanych i pobranych plików; signer identity/public fingerprint; NIE keys/PIN |
| SBOM i BUILD_PROVENANCE | resolved UPM i Maven, runtime native libraries, wersje/hash/licencje, compiler tools i Build Report; notices/source packages snapshot |
| LEGAL_SNAPSHOT | finalne Privacy/ToS/EULA/Copyright/Notices bez placeholderów, języki, publiczne URL, decisions/approvals i privacy storage assessment |
| PLAY_DECLARATIONS | Data Safety, IARC, audience, ads, access, permissions/target/API/64bit/16KB i testing outcome; redact account PII |
| SECURITY_VALIDATION | signature verify, malware/SCA reports, Unity advisories, network capture summary, support end, CRA scope/notification plan, tests i issues |
| DISTRIBUTION_VERIFICATION | hosting HTTPS/headers/storage, final downloaded hash, Windows uninstall/install i Android update/save compatibility |

Wynik `REQUIRES_REVIEW` domykać konkretnym dowodem, datą i osobą. Właściciel nie może samym checkboxem nadać sobie praw do cudzej grafiki. `BLOCKING` wymaga rozwiązania problemu lub dowodu jego nieobecności w release. Nie kasować historii ręcznych decyzji. Wersję gry zmieniać tylko w poleceniach zmieniających kod, zgodnie z AGENTS; ten audyt dokumentacji nie tworzy nowej wersji gry.

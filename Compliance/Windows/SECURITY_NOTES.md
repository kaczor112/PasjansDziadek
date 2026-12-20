# Windows — powierzchnia ataku

Last reviewed: 2026-10-06  
Project version: v2026.10.05_06_v01_2a372d7 (bundleVersion: 1.0; Android versionCode: 11)  
Unity version: 6000.3.25f1 (e1dba0a9aba4)  
Document status: Requires Review

Zapis ma limit 256 KiB, walidację wszystkich kart, schema/version, atomowe zastąpienie i recovery backup. SHA-256 sprawdza uszkodzenie, **nie autentyczność lub szyfrowanie**: osoba mająca dostęp może zmienić payload i checksum. Brak importu z backendu, logowania, autoupdatera lub płatności w kodzie własnym.

Argument --pasjans-save-dir działa tylko pod UNITY_EDITOR/DEVELOPMENT_BUILD. Sprawdzić jego brak w production, uprawnienia katalogu save i niepotrzebne wyjątki pełnych paths. Runtime DLL loading zależy od Unity: version6000.3.25f1 jest po poprawce CVE-2025-59489 (6000.3.0b4); trzeba osobno kontrolować bieżące advisories i konkretne DLL po pakowaniu. Nie stwierdzono exploitation ani pełnego braku CVE. Engine Diagnostics i UnityCrashHandler64.exe wymagają pomiaru i decyzji P01. Zachować symbols prywatnie, nie pakować DoNotShip folder. Brak updatera oznacza konieczność poinformowania o poprawce przez stronę/sklep i udostępnienia nowego podpisanego pakietu.

Źródła oficjalne: [U07: Unity advisory CVE-2025-59489 — poprawka 6000.3.0b4](https://unity.com/security/sept-2025-01), [W03: Microsoft — status dystrybucji i SmartScreen](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/distribution-feature-status).

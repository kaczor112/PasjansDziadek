# Fonty — blokada identyfikacji

Last reviewed: 2026-10-06  
Project version: v2026.10.05_06_v01_2a372d7 (bundleVersion: 1.0; Android versionCode: 11)  
Unity version: 6000.3.25f1 (e1dba0a9aba4)  
Document status: Requires Review

Font gry to wbudowany `LegacyRuntime.ttf` z Unity; nie odnaleziono osobnego .ttf/.otf/.woff w Assets. A03 pozostaje BLOCKING — SOURCE/RIGHTS UNKNOWN. Ustalić rodzinę, autora i licencję oraz zachować pełną licencję, jeśli wymagana. OFL nie jest założeniem domyślnym. Strona używa system-ui, sans-serif z urządzenia gracza, bez pobierania fontów. FTL opisuje silnik FreeType, nie udziela praw do każdego fontu.

Delta 22.10.2026: pochodzenie techniczne jest znane — Unity, `PasjansApp.cs:129` oraz standardowe UGUI `Text.cs` pobierają ten sam zasób. Otwarte pytanie A03/IP02 dotyczy dokładnego wariantu/notices w Unity 6000.3.25f1; właściciel gry nie ma dowodzić własnego autorstwa tego fontu. [Starszy oficjalny Manual 2022.3](https://docs.unity3d.com/2022.3/Documentation/Manual/class-Font.html#default-font-asset) opisuje font systemowy i fallback dopuszczony do player builds, lecz nie identyfikuje rodziny/wersji konkretnego obecnego pliku. Nie przypisano mu OFL z domysłu. Szczegóły i dalsze działanie: [RIGHTS_GUIDE_PL](../RIGHTS_GUIDE_PL.md).

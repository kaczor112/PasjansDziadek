# Windows — profesjonalna publikacja

Last reviewed: 2026-10-06  
Project version: v2026.10.05_06_v01_2a372d7 (bundleVersion: 1.0; Android versionCode: 11)  
Unity version: 6000.3.25f1 (e1dba0a9aba4)  
Document status: Requires Review

**Status: RED — obecny folder builda wymaga przygotowania paczki.**

- [ ] Zamknąć blokady praw A02/A03/A05, diagnostyki P01 i danych wydawcy P02; domknąć third-party source/notice obowiązki.
- [x] BuildGame.Windows wybiera StandaloneWindows64 i BuildOptions.None (Release w kodzie buildera). To nie jest niezależny test wszystkich flag gotowego EXE.
- [ ] Sprawdzić brak development/profiler/script debugging i zachować symbole prywatnie. W Builds/Windows istnieje `Pasjans Dziadka_BurstDebugInformation_DoNotShip`: **wyłączyć z publicznej paczki**, nie kasować źródeł/symboli potrzebnych do wsparcia.
- [ ] Dystrybuować cały runtime folder: EXE, UnityPlayer.dll, *_Data, MonoBleedingEdge i potrzebne pliki. Sam Pasjans.exe nie jest kompletną grą. Instalator jeśli wybrany wymaga osobnego przeglądu.
- [ ] Ustalić Publisher/Product/Version i consistent version. Odczyt EXE: CompanyName/ProductName puste, ProductVersion wskazuje 6000.3.25f1; nie potwierdza wersji gry ani wydawcy.
- [ ] **W01: wdrożyć Authenticode dla własnego EXE i instalatora przed profesjonalną publikacją produkcyjną.** Pasjans.exe: NotSigned; UnityPlayer.dll: Valid. Podpis Unity nie podpisuje gry ani archiwum. To wymaganie procesu projektu, nie ogólny przepis nakazujący podpis każdego darmowego EXE.
- [ ] Użyć SHA-256 i RFC3161 timestamp; sprawdzić chain, EKU code signing, publisher, revocation, poprawność timestamp po pobraniu. Nie umieszczać kluczy w repo.
- [ ] Wykonać aktualny malware scan całej paczki i SCA/dependency scan, zachować datę i raport. Audyt dokumentacji nie wykonał skanowania Defender ani SCA wszystkich DLL.
- [ ] Przetestować SmartScreen/Smart App Control na czystym urządzeniu po pobraniu z docelowego HTTPS URL. Podpis nie gwarantuje reputacji lub braku ostrzeżeń; nie instruować graczy wyłączenia Defendera.
- [ ] Paczka/instalator przez HTTPS, opublikowany SHA-256 po podpisaniu i pakowaniu; pobrany plik porównać z oryginałem. Hash nie zastępuje podpisu.
- [ ] Brak niepotrzebnego administrator elevation, autostartu, zmian firewall/Defender, reklamowego bundle. Kod gry tego nie dodaje; instalator jeszcze nie audytowany.
- [ ] Jeśli instalator: normalny uninstall, jawny wybór zachowania/usunięcia save, brak kasowania innych katalogów. Portable: wyjaśnić usunięcie plików gry i opcjonalnie save; nie obiecywać istniejącego deinstalatora.
- [ ] Dołączyć EULA, politykę, copyright, komplet notices/licencji, źródła/offer gdy potrzebne; umożliwić ich przeczytanie bez Internetu.
- [ ] Smoke test nowego użytkownika, brak admina, offline, corrupted save/backup, update i rollback; prawdziwe minimalne wymagania Windows do potwierdzenia.
- [ ] Ustalić security update channel i support period; wypełnić Releases record z hashami i osobą zatwierdzającą.

Obecne hashes i podpisy są dowodem jedynie dla odczytanych plików; przebudowanie zmienia stan.

Źródła oficjalne: [W01: Microsoft SignTool](https://learn.microsoft.com/en-us/windows/win32/seccrypto/signtool), [W02: Authenticode timestamp](https://learn.microsoft.com/en-us/windows/win32/seccrypto/time-stamping-authenticode-signatures), [W03: Microsoft — status dystrybucji i SmartScreen](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/distribution-feature-status), [W04: Smart App Control — code signing](https://learn.microsoft.com/en-us/windows/apps/develop/smart-app-control/code-signing-for-smart-app-control).

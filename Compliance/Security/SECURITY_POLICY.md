# Polityka bezpieczeństwa projektu

Last reviewed: 2026-10-06  
Project version: v2026.10.05_06_v01_2a372d7 (bundleVersion: 1.0; Android versionCode: 11)  
Unity version: 6000.3.25f1 (e1dba0a9aba4)  
Document status: Requires Review

Procedura proponowana do przyjęcia przez właściciela, nie dowód istniejącego zespołu lub SLA.

Kontakt: [UZUPEŁNIĆ: kontakt bezpieczeństwa i osoba odpowiedzialna]. Wspierane wersje i koniec wsparcia: [UZUPEŁNIĆ: wspierane wersje oraz okres wsparcia bezpieczeństwa]. Nie obiecywać bezterminowego wsparcia. Nie ma własnego backendu/autoupdatera w kodzie; poprawki dostarczać przez Play i nowe pliki Windows/Web.

1. Zgłoszenie podatności: przyjąć prywatnie platformę, wersję/hash, opis, minimalne odtworzenie i wpływ. Nie żądać exploitów na cudzych urządzeniach, sekretów lub danych innych użytkowników. Nie gwarantować nagrody ani prawnego safe harbour, których właściciel nie zatwierdził.
2. Dependency tracking: kontrola lockfiles, notices, Maven/native libs i Unity advisories przy każdym release; proponowany przegląd co miesiąc i natychmiast po istotnym advisory. Trzymać rzeczywisty SBOM i build provenance.
3. Secure build: chronione keys, właściwy signer, ograniczenia CI, MFA, niezależna weryfikacja finalnej paczki i hash po podpisaniu. Publiczny certyfikat można udokumentować; prywatny klucz nie może trafić do repo/logów/artefaktów.
4. Minimalizacja: nie dodawać danych/permissions/trackers bez uzasadnienia, privacy audit i aktualnych deklaracji. Kontrolować Diagnostics niezależnie od legacy Analytics.
5. Surface/risk register: malicious save, DLL loading, hosting/script injection, compromised signing/build chain, data leakage in logs, local storage loss i dependencies. Zapis ma walidację/limit/checksum, ale nie authentication ani encryption. HTTPS/CSP/signing i klucze stanowią osobne mechanizmy.
6. Vulnerability handling: procedura VULNERABILITY_RESPONSE; nie czekać na planowany release przy aktywnej eksploatacji. Obowiązki CRA/GDPR ocenić odrębnie i zachować zegary zgłoszeń.
7. Aktualizacje: security fixes bez dodatkowej opłaty w zakresie wymaganym prawem; zapisać wersje, wpływ na saves, dostępność download i komunikat. Rollback nie może ponownie udostępniać znanej podatnej wersji bez oceny ryzyka.

Brak wykrytego sekretu nie jest certyfikatem bezpieczeństwa. W audycie odczytano puste fields cert/keystore w ProjectSettings i brak własnych token/API calls. Nie wykonano kompletnego history secret scan, malware scan, pentest ani SCA.

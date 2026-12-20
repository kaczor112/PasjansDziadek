# Reagowanie na incydent

Last reviewed: 2026-10-06  
Project version: v2026.10.05_06_v01_2a372d7 (bundleVersion: 1.0; Android versionCode: 11)  
Unity version: 6000.3.25f1 (e1dba0a9aba4)  
Document status: Requires Review

1. Wykrycie: zanotować czas wiedzy, wersję/hash i źródło; wyznaczyć owner i zastępcę. Incydent może dotyczyć malware w paczce, klucza podpisu, hostingu, Diagnostics/PII lub exploited dependency. Nie uruchamiać podejrzanej paczki na normalnym profilu gracza.
2. Ograniczenie: zatrzymać dystrybucję wadliwej paczki, odizolować build/hosting, unieważnić/rotować skompromitowane credentials właściwą procedurą. Zachować dowody; nie usuwać historii lub cudzych danych „dla porządku”. Nie zmieniać Defendera graczom.
3. Ocena: zakres dotkniętych plików/użytkowników/danych, triage severity, exploitability, prawa i wpływ na urządzenie. Ustalić osobno czy podlega CRA art.14, RODO art.33/34 i wymaganiom Google Play; **LEGAL/COMPLIANCE REVIEW REQUIRED** przy wątpliwości.
4. Zegary: CRA (jeśli dotyczy) 24h/72h i właściwy final report. RODO: organ w ciągu 72h od wiedzy, chyba że naruszenie prawdopodobnie nie powoduje ryzyka dla praw/wolności; przy wysokim ryzyku poinformować osoby bez nieuzasadnionej zwłoki, z właściwymi wyjątkami. Dokumentować każde naruszenie i motyw decyzji, także bez zgłoszenia. Nie zakładać wspólnego formularza ani przesłanek dla CRA/RODO.
5. Naprawa: clean rebuild, właściwe keys, update dependencies/config, tests, podpis, final hash; zachować patch i poprawne rollback. Udostępnić aktualizację i konkretne instrukcje affected users.
6. Komunikacja: kto/co/które wersje/co zrobić/jak uzyskać pomoc; publikować zgodnie z obowiązkami i coordinated disclosure, bez sekretów i PII. Niniejsza procedura nie upoważnia agenta do samodzielnego wysyłania wiadomości lub zgłoszeń do urzędów bez zlecenia właściciela.
7. Zamknięcie: timeline, root cause, update proof, zgłoszenia, dostępność fix, zaległe działania, poprawa procesu i data review. Wrażliwe materiały w ograniczonym archiwum, publiczny rejestr bez payloadów ofiar.

Kontakt i osoba: [UZUPEŁNIĆ: kontakt bezpieczeństwa i osoba odpowiedzialna]. Nie zidentyfikowano obecnego incydentu w tym audycie; nie przeprowadzono live incident response.

Źródła oficjalne: [L01: RODO / GDPR](https://eur-lex.europa.eu/eli/reg/2016/679/oj), [L02: CRA — rozporządzenie (UE) 2024/2847, art. 2, 13, 14, 69, 71 i załączniki](https://eur-lex.europa.eu/eli/reg/2024/2847/oj), [L03: Komisja Europejska — raportowanie CRA od 2026-09-11](https://digital-strategy.ec.europa.eu/en/policies/cra-reporting), [L04: ENISA — Single Reporting Platform](https://www.enisa.europa.eu/topics/product-security/vulnerability-services/eu-incident-response-and-cyber-crisis-management/single-reporting-platform-srp).

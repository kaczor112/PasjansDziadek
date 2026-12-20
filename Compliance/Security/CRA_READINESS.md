# CRA — gotowość i obowiązki

Last reviewed: 2026-10-06  
Project version: v2026.10.05_06_v01_2a372d7 (bundleVersion: 1.0; Android versionCode: 11)  
Unity version: 6000.3.25f1 (e1dba0a9aba4)  
Document status: Requires Review

Last verified: 2026-10-06

**Status YELLOW: zakres zastosowania wymaga indywidualnej decyzji; gotowość organizacyjna niepotwierdzona. LEGAL/COMPLIANCE REVIEW REQUIRED.** CRA to rozporządzenie (UE) 2024/2847. Nie uznano automatycznie, że każda darmowa gra podlega CRA ani że darmowość wyłącza CRA.

## Ocena zakresu

Sprawdzić dla każdego kanału: produkt z elementami cyfrowymi, zamierzone lub racjonalnie przewidywalne połączenie z innym urządzeniem/siecią (również pośrednie), udostępnienie na rynku UE w ramach działalności komercyjnej, role manufacturer/distributor i ewentualne wyłączenia. EXE/Android oraz WebGL z przetwarzaniem na urządzeniu różnią się od samego hostingowego SaaS. Dla lokalnej gry nie rozstrzygnięto kryterium połączenia ani rynku; nie ma własnego backendu, ale są pliki/OS i możliwe Diagnostics.

README przewiduje darmową dystrybucję bez reklam/płatności. Nie znany formalny status operatora ani powiązanie z działalnością zarobkową. Bezpłatne udostępnienie w działalności komercyjnej może nadal być udostępnieniem na rynku. Wyłączenie niekomercyjnego free and open-source software nie oznacza automatycznie wyłączenia darmowego proprietary binary. Nie znaleziono root open-source licence dla gry. Wymagana decyzja: [UZUPEŁNIĆ: ocena zakresu CRA i status działalności wydawcy]. Uzasadnić osobno Android, EXE i WebGL; zachować datę i źródła. Nie domniemywać kategorii „important/critical product” dla zwykłego pasjansa.

## Terminy obowiązujące w dniu audytu

| Data | Znaczenie |
|---|---|
| 2024-12-10 | wejście CRA w życie |
| 2026-06-11 | stosowanie rozdziału IV o notyfikacji conformity assessment bodies; nie oznacza pełnego CE obowiązku gry już w czerwcu |
| **2026-09-11** | art.14: obowiązki manufacturer reporting aktywnie wykorzystywanych podatności i poważnych incydentów wpływających na bezpieczeństwo produktu już się stosują, jeśli produkt jest w zakresie |
| **2027-12-11** | ogólne stosowanie większości obowiązków CRA; przepisy przejściowe art.69 wymagają osobnej oceny daty udostępnienia i substantial modification. Art.14 obejmuje również odpowiednie wcześniejsze produkty |

## Raportowanie — nie odkładać do 2027

W zakresie art.14 rozdzielić dwa zdarzenia i moment uzyskania wiedzy:

- Aktywnie wykorzystywana podatność: wczesne ostrzeżenie bez nieuzasadnionej zwłoki, najpóźniej 24h; notification najpóźniej 72h; final report najpóźniej 14 dni po dostępności środka naprawczego/mitigation.
- Poważny incydent mający wpływ na bezpieczeństwo produktu: early warning 24h, incident notification 72h, final report w ciągu miesiąca od 72h notification. Sprawdzić szczególne reguły dla trwającego incydentu i supplementary reports.
- Raportować przez ENISA Single Reporting Platform do właściwego CSIRT coordinator i ENISA zgodnie z art.16; w Polsce ustalić właściwą jednostkę, nie zgadywać adresu. Osobno informować affected users zgodnie z wymaganiami. SRP jest operacyjny od 2026-09-11 według Komisji/ENISA.
- Zwykła nieeksploatowana podatność nie jest automatycznie obligatoryjnym „actively exploited” zgłoszeniem; nadal wymaga obsługi i oceny. Nie utożsamiać severity CVSS z kwalifikacją incydentu. RODO 72h dotyczy innych przesłanek i może obowiązywać równolegle.

## Przygotowanie pod pełne stosowanie

- [ ] Zidentyfikować producenta i wsparcie zastępcze; dokumentacja ryzyka cybersecurity, architektura i DATA_FLOW; zależności i realny SBOM w powszechnym machine-readable formacie.
- [ ] Ocenić essential requirements z Annex I, bez known exploitable vulnerabilities przy udostępnieniu, security by design/default, minimalizację danych, zabezpieczenia aktualizacji i surface; dokumentować przyczyny N/D.
- [ ] Formalny vulnerability handling, private reporting contact, coordinated disclosure, patch testing i traceability, notification clocks i ćwiczenie incydentu; no evidence of exploitation nie zastępuje procesu.
- [ ] Ustalić support period adekwatny do przewidywanego użycia: co do zasady co najmniej 5 lat, chyba że oczekiwany okres używania jest krótszy; wyjątek udokumentować. Okres wsparcia ujawnić przed nabyciem/korzystaniem zgodnie z mającymi zastosowanie wymaganiami. Nie zastosować krótszego terminu tylko dlatego, że produkt jest darmowy.
- [ ] Security updates dostępne bez opłaty w zakresie CRA, osobno od feature releases gdy technicznie wykonalne; zapewnić wymagany okres dostępności wydanych poprawek. Obecna gra nie ma auto-updatera, więc zaplanować Play i stronę/download z komunikatami.
- [ ] Wybrać właściwą procedurę conformity assessment, technical file, EU declaration of conformity i CE, jeśli dotyczy; nie nanosić CE ani nie deklarować certyfikacji przed spełnieniem warunków. Brak kategorii important może pozwalać na inną procedurę, ale wymaga oceny.
- [ ] Dokumentacja producenta, contact/support/end-of-support, instructions i risks w odpowiednich językach; archiwizacja technical documentation/declaration przez wymagany okres (co najmniej 10 lat lub support period, jeśli dłuższy, zgodnie z właściwym przepisem).

Nie wykonano conformity assessment ani nie zatwierdzono kwalifikacji CRA. Te działania są planem i rejestrem luk. Aktualne guidance, akty wykonawcze/delegowane i zasady krajowe sprawdzić ponownie przed release.

Źródła oficjalne: [L02: CRA — rozporządzenie (UE) 2024/2847, art. 2, 13, 14, 69, 71 i załączniki](https://eur-lex.europa.eu/eli/reg/2024/2847/oj), [L03: Komisja Europejska — raportowanie CRA od 2026-09-11](https://digital-strategy.ec.europa.eu/en/policies/cra-reporting), [L04: ENISA — Single Reporting Platform](https://www.enisa.europa.eu/topics/product-security/vulnerability-services/eu-incident-response-and-cyber-crisis-management/single-reporting-platform-srp).

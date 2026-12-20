# Wymagania pamięci i zgód WWW

Last reviewed: 2026-10-06  
Project version: v2026.10.05_06_v01_2a372d7 (bundleVersion: 1.0; Android versionCode: 11)  
Unity version: 6000.3.25f1 (e1dba0a9aba4)  
Document status: Requires Review

Art. 399 PKE obejmuje przechowywanie/odczyt informacji w urządzeniu niezależnie od techniki i od kwalifikacji danych osobowych. Zgoda i uprzednia jasna informacja obowiązują z zastrzeżeniem wyjątków, m.in. przechowywania koniecznego do dostarczenia usługi wyraźnie żądanej przez użytkownika. RODO jest odrębną analizą podstawy przetwarzania.

Obecna gra: autosave z backup w IndexedDB/IDBFS i możliwy Unity resource cache. Brak własnych cookies, localStorage, analityki i reklam w template. **REQUIRES_REVIEW:** ustalić dokładne bazy/klucze, cel, rozmiar, TTL, skutki odmowy i strict necessity osobno dla save i cache. Autosave nie staje się automatycznie niezbędny przez nazwanie go technicznym. Lokalny UUID/granice origin opisać; nie traktować cache jako telemetry.

Jeżeli wszystkie mechanizmy spełniają wyjątek, udokumentować ocenę i podać informację o zapisie/usuwaniu; nie wdrażać pozornego consent banner. Jeżeli którykolwiek wymaga zgody, blokować go do pozytywnej decyzji, zapewnić równorzędną odmowę, łatwe wycofanie i zapis dowodu zgody, bez preselected opcji i bez ukrytego wymuszenia nietechnicznych celów. Testować brak żądań i storage przed decyzją. Hosting może dokładać cookie/analytics — wykonać test produkcyjnej domeny po deployment i każdej integracji.

Źródła oficjalne: [L05: Prawo komunikacji elektronicznej — art. 399 obejmuje pamięć urządzenia, nie tylko cookies](https://eli.gov.pl/api/acts/DU/2024/1221/text.html), [L01: RODO / GDPR](https://eur-lex.europa.eu/eli/reg/2016/679/oj).

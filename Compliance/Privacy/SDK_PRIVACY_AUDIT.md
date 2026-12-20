# SDK, silnik i prywatność

**Delta 2026-12-20 — aktualizacja odczytu P01:** [Prerequisites Unity](https://docs.unity.com/en-us/cloud/developer-data/prerequisites) wymagają połączenia projektu z Unity Cloud; lokalnie `cloudProjectId` puste, `cloudEnabled=0`. Lista platform nowej usługi Diagnostics nie zawiera WebGL. Nie stwierdzono transmisji tylko na podstawie flagi `m_EngineDiagnosticsEnabled=1`. Zbadać effective Build Profile i finalny runtime. Dla aktywnej usługi rola Unity jako procesora zależy także od dodatkowych Usage Settings (dwa wskazane przez dostawcę cele mogą oznaczać Unity jako odrębnego administratora). Pełny zakres, źródła i ograniczenia: [PUBLIC_POLICY_REVIEW_PL](PUBLIC_POLICY_REVIEW_PL.md). Nagłówek/liczby poniżej opisują baseline pełnego audytu, nie nowe potwierdzenie wszystkich usług.

Last reviewed: 2026-10-06  
Project version: v2026.10.05_06_v01_2a372d7 (bundleVersion: 1.0; Android versionCode: 11)  
Unity version: 6000.3.25f1 (e1dba0a9aba4)  
Document status: Requires Review

| Element | Fakty | Ocena przed publikacją |
|---|---|---|
| Unity Services legacy | UnityConnectSettings.m_Enabled=0, Analytics/Ads/Purchasing/Performance m_Enabled=0; crash cloud=0; cloudProjectId puste | legacy config wskazuje wyłączenie; nie wystarcza do oceny nowego Developer Data |
| Engine Diagnostics (Unity 6.3) | InsightsSettings.m_EngineDiagnosticsEnabled=1; m_Enabled=0; ProjectSettings submitAnalytics=1; usePlayerLog=1 | **P01 BLOCKING:** potwierdzić effective setting w build profile i finalnym runtime. Dokumentacja U05/U06 opisuje odrębne zbieranie diagnostyki i installation ID. Nie ma projektu/połączenia Cloud, więc nie potwierdzono rzeczywistego odbioru danych |
| Unity modules.unityanalytics/unitywebrequest | obecne w lock, brak wywołań w kodzie gry | obecność modułu jest możliwością; wykonać pomiar runtime. Nie nazywać każdego modułu SDK zbierającym dane |
| Input System 1.20.0, uGUI 2.0.0, URP 17.3.0 | input lokalny, UI/rendering; runtime asmdef odwołuje Unity.InputSystem i Unity.ugui | brak własnego przesyłania; zależności i notices nadal obowiązują |
| Burst/Collections/2D/Timeline/Visual Scripting | pakiety lokalne i/lub narzędzia kompilacji/edytora | nie znaleziono ich network init w kodzie gry; Build Report musi rozstrzygnąć obecność każdego runtime fragmentu |
| collab-proxy, Rider, Visual Studio, Test Framework, Multiplayer Center | editor/test tools; com.unity.multiplayer.center nie implementuje gry online | nie wpisywać automatycznie do Data Safety jako komunikacji gracza; dane dewelopera są odrębnym procesem |
| Android frame pacing 2.1.2 i runtime silnika | wygenerowana zależność Apache-2.0; biblioteki AndroidX w oficjalnym silnikowym zestawieniu | nie są dowodem reklam/Analytics; audyt finalnego manifestu i ruchu |
| Web template / generated loader | zasoby względne, brak zewnętrznych skryptów CDN w template, IDBFS autosync | hosting może niezależnie dokładać trackery/cookies; runtime Diagnostics i storage sprawdzić w przeglądarce |
| Ads, Firebase, AppsFlyer, IAP, login/cloud SDK | nie zidentyfikowano w Assets ani UPM lock | brak funkcji własnych; powtórzyć po jakimkolwiek dodaniu |

P01 zamknąć jedną decyzją: wyłączyć Diagnostics w przyszłej zmianie i przebudować/zweryfikować albo zachować i opisać faktyczne dane, odbiorców, podstawę, umowę/DPA, transfer, retencję, obsługę praw i dzieci. Ten audyt nie modyfikuje ustawień ani nie wyłącza kodu. Wyłączenie starego Analytics nie zastępuje decyzji o Diagnostics.

Źródła oficjalne: [U05: Developer Data — zbieranie powiązane z Diagnostics](https://docs.unity.com/en-us/cloud/developer-data/get-started), [U06: Diagnostics privacy overview — installation ID, role, domyślnie 90 dni](https://docs.unity.com/en-us/cloud/developer-data/privacy-overview).

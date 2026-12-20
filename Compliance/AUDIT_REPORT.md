# Raport audytu i komplet plików

Last reviewed: 2026-10-06  
Project version: v2026.10.05_06_v01_2a372d7 (bundleVersion: 1.0; Android versionCode: 11)  
Unity version: 6000.3.25f1 (e1dba0a9aba4)  
Document status: Requires Review

**Delta 22.10.2026:** poniższy raport to baseline audytu z 6.10. [Nowa mapa praw i generatorów](Licenses/RIGHTS_GUIDE_PL.md) wyjaśnia, że ikona ma lokalny generator, font jest dostarczany przez Unity, a miniaturę i trzy pliki szablonu powiązano bajtowo z oficjalnym Universal 2D 6.1.6 i UCL. IP03 (brak źródła/licencji miniatury) zamknięto nowym dowodem w ACTION_REQUIRED; dawne stwierdzenia o tym braku nie opisują aktualnego stanu. Prawa własnych wkładów, wariant/noty fontu, plan Unity i finalne obowiązki zależności pozostają do przeglądu. Nie trzeba udowadniać autorstwa cudzych składników, lecz podstawę ich wykorzystania.

## Compliance audit result

**COMPLIANCE STATUS: RED.** Utworzono system audytu i dokumenty; nie potwierdzono legalnej gotowości publicznego release. Nie zmieniono kodu gry ani rankingu. Istniejące lokalne zmiany użytkownika zachowano.

### Wykryte dependencies

65 resolved UPM packages, 61 nested third-party wystąpień z ich notices, 179 platform records producenta silnika (61 Android, 66 Windows Mono, 52 WebGL), 1 dodatkowa deklaracja Gradle i 7 pozycji toolchain/runtime. To **313 rekordów różnych poziomów**, nie 313 unikalnych bibliotek i nie 313 aktywnych SDK. Rejestry zawierają wersje znane i jawne braki wersji/copyright. Pełny finalny SBOM pozostaje release action.

### Wykryte assety wymagające licencji

9 logicznych grup, z czego A07/A08 należą do Editor packages, A09 do screenshotów. Assets: 36 plików bez .meta, nie 36 zewnętrznych grafik. Nie znaleziono luźnych audio/font/model/animation/custom shader files. Rzeczywiste assety proceduralne, ikona, wbudowany font i miniatura template są ujęte.

### Problemy BLOCKING

IP01/A02 ikona, IP02/A03 rzeczywisty font i IP03/A05 miniatura/template nie mają wystarczającego file-specific dowodu praw. P01 diagnostyka Unity blokuje wiarygodną deklarację braku danych. P02 brak danych wydawcy/publicznych dokumentów. Google Play: debug APK bez produkcyjnego AAB/odpowiedniego podpisu. Windows: brak podpisu własnego EXE i przygotowanej paczki. Web: brak wdrożonego host/legal information/storage assessment. Nie stwierdzono, że każdy blocker jest dowiedzionym naruszeniem prawa; stwierdzono brak podstaw do oznaczenia release jako gotowego.

### Problemy REQUIRES_REVIEW

Wersje części wewnętrznych bibliotek, Eigen copyright/source availability MPL, scope proprietary Iconmonstr/NVIDIA/Tetgen/CPOL, Unity entitlement, finalna obecność zależności, host logs/storage/transfery, Android backup, minimalne wymagania, target audience/IARC i personal account testing, status usługodawcy/consumer scope, support i CRA applicability oraz pełne runtime/security tests. Szczegóły: ACTION_REQUIRED i odpowiednie inventories.

### Dane właściciela

Administrator/wydawca, adres, e-mail, domena/URL, rejestr przedsiębiorcy jeżeli dotyczy, copyright owner/lata, hosting/CDN/poczta/transfery/retencja, decyzja Diagnostics/storage/wiek, security contact/support i kwalifikacja CRA. Komplet identycznych placeholderów PL/EN jest w ACTION_REQUIRED.

### Kanały i privacy/security

| Kanał / dziedzina | Status | Dowód |
|---|---|---|
| Google Play | RED | API36 i ARM64 potwierdzone w APK; Android Debug signer, brak release AAB i finalnych deklaracji |
| Windows | RED | Pasjans.exe NotSigned, UnityPlayer.dll Valid; Company/Product fields puste; DoNotShip symbols w build |
| WebGL | RED | lokalny template IDBFS i cache znane; hosting i publiczne legal links niegotowe |
| Privacy | RED | local save kodu własnego; Engine Diagnostics unresolved, nie wykonano dynamic network capture |
| Security / CRA | YELLOW | wersja Unity po znanej poprawce CVE; brak pełnego security scan/kwalifikacji CRA, procedury są propozycją do przyjęcia |

### Przeprowadzona weryfikacja

Inwentaryzacja wszystkich źródłowych plików, odczyt manifest/lock/65 package.json/licencji/notices i ukierunkowana analiza Assets/Tools/ProjectSettings/Documentation, wyszukiwanie network/storage/personal-data SDK, binariów i licencji, oficjalne aktualne źródła prawa i platform, ekstrakcja kompletnych Player PDF (28/35/26 stron) z wizualnym sprawdzeniem przykładowych stron, aapt2 badging/finalny manifest APK, apksigner verify i publiczny certificate info, Authenticode dwóch plików, metadata EXE, hashes oraz zipalign16KB (successful — nie ELF/runtime test). Kontrole kompletności i linków dokumentacji są zapisane w Evidence/VALIDATION.md. Kod niezmieniony: nie uruchamiano nowych testów gameplay ani kompilacji Unity dla samych Markdown/ignore rules.

### Najważniejsze działania przed publicznym wydaniem:

1. Potwierdzić prawa do ikony, rzeczywistego fontu i starter miniatury/template.
2. Rozstrzygnąć Diagnostics i zmierzyć transmisję wszystkich finalnych platform.
3. Uzupełnić realnego wydawcę i zatwierdzić publiczne dokumenty PL/EN.
4. Domknąć MPL source/notices i niestandardowe licences; potwierdzić Unity plan.
5. Przygotować prawidłowo podpisany AAB i komplet aktualnych Play declarations/testów.
6. Podpisać Windows, poprawić metadata/paczkę i wykluczyć DoNotShip z dystrybucji.
7. Wdrożyć HTTPS hosting/legal links i ustalić logs/storage/zgody/cache.
8. Przeprowadzić malware/SCA/runtime permission/network testy, finalny SBOM i download verify.
9. Ustalić owner bezpieczeństwa, okres wsparcia i indywidualną ocenę CRA z bieżącymi reporting obligations.
10. Zachować finalny release record, źródła/licencje, formularze i datowaną decyzję o zamknięciu blockers.

### Utworzone pliki

Pełna lista poniżej. Dodatkowo dopisano reguły do AGENTS.md i .gitignore; oryginalne instrukcje/poprzednie zmiany zachowano. Tymczasowe pliki audytora pod Temp nie są częścią repozytorium.

- [ACTION_REQUIRED.md](ACTION_REQUIRED.md)
- [AUDIT_REPORT.md](AUDIT_REPORT.md)
- [Evidence/Android-badging.txt](Evidence/Android-badging.txt)
- [Evidence/AndroidManifest-apk.txt](Evidence/AndroidManifest-apk.txt)
- [Evidence/VALIDATION.md](Evidence/VALIDATION.md)
- [Evidence/artifact-verification.json](Evidence/artifact-verification.json)
- [Evidence/artifacts.json](Evidence/artifacts.json)
- [Evidence/assets.json](Evidence/assets.json)
- [Evidence/engine-components.json](Evidence/engine-components.json)
- [Evidence/package-components.json](Evidence/package-components.json)
- [Evidence/packages.json](Evidence/packages.json)
- [Evidence/scope.json](Evidence/scope.json)
- [Evidence/secret-pattern-check.json](Evidence/secret-pattern-check.json)
- [Evidence/source-file-index.json](Evidence/source-file-index.json)
- [GooglePlay/ADS_DECLARATION.md](GooglePlay/ADS_DECLARATION.md)
- [GooglePlay/APP_ACCESS_NOTES.md](GooglePlay/APP_ACCESS_NOTES.md)
- [GooglePlay/CONTENT_RATING_NOTES.md](GooglePlay/CONTENT_RATING_NOTES.md)
- [GooglePlay/DATA_SAFETY_DRAFT.md](GooglePlay/DATA_SAFETY_DRAFT.md)
- [GooglePlay/GOOGLE_PLAY_CHECKLIST.md](GooglePlay/GOOGLE_PLAY_CHECKLIST.md)
- [GooglePlay/TARGET_AUDIENCE_NOTES.md](GooglePlay/TARGET_AUDIENCE_NOTES.md)
- [Legal/CopyrightNotice.md](Legal/CopyrightNotice.md)
- [Legal/EULA_EN.md](Legal/EULA_EN.md)
- [Legal/EULA_PL.md](Legal/EULA_PL.md)
- [Legal/PrivacyPolicy_EN.md](Legal/PrivacyPolicy_EN.md)
- [Legal/PrivacyPolicy_PL.md](Legal/PrivacyPolicy_PL.md)
- [Legal/THIRD_PARTY_NOTICES.md](Legal/THIRD_PARTY_NOTICES.md)
- [Legal/TermsOfService_EN.md](Legal/TermsOfService_EN.md)
- [Legal/TermsOfService_PL.md](Legal/TermsOfService_PL.md)
- [Licenses/ASSET_INVENTORY.md](Licenses/ASSET_INVENTORY.md)
- [Licenses/Audio/README.md](Licenses/Audio/README.md)
- [Licenses/Fonts/README.md](Licenses/Fonts/README.md)
- [Licenses/Graphics/README.md](Licenses/Graphics/README.md)
- [Licenses/LICENSE_INVENTORY.md](Licenses/LICENSE_INVENTORY.md)
- [Licenses/OpenSource/Apache-2.0.txt](Licenses/OpenSource/Apache-2.0.txt)
- [Licenses/OpenSource/MPL-2.0.txt](Licenses/OpenSource/MPL-2.0.txt)
- [Licenses/OpenSource/README.md](Licenses/OpenSource/README.md)
- [Licenses/OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt](Licenses/OpenSource/Unity-6000.3.25f1-Android-OSS-LICENSES.txt)
- [Licenses/OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt](Licenses/OpenSource/Unity-6000.3.25f1-WebGL-OSS-LICENSES.txt)
- [Licenses/OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt](Licenses/OpenSource/Unity-6000.3.25f1-Windows-OSS-LICENSES.txt)
- [Licenses/OpenSource/com.unity.2d.animation-1-Clipper.txt](Licenses/OpenSource/com.unity.2d.animation-1-Clipper.txt)
- [Licenses/OpenSource/com.unity.2d.animation-2-Eigen.txt](Licenses/OpenSource/com.unity.2d.animation-2-Eigen.txt)
- [Licenses/OpenSource/com.unity.2d.animation-3-libigl.txt](Licenses/OpenSource/com.unity.2d.animation-3-libigl.txt)
- [Licenses/OpenSource/com.unity.2d.common-1-cdt2d.txt](Licenses/OpenSource/com.unity.2d.common-1-cdt2d.txt)
- [Licenses/OpenSource/com.unity.2d.psdimporter-1-Photoshop-PSD-FileType-Plugin-for-Paint.NET.txt](Licenses/OpenSource/com.unity.2d.psdimporter-1-Photoshop-PSD-FileType-Plugin-for-Paint.NET.txt)
- [Licenses/OpenSource/com.unity.2d.psdimporter-2-Yet-Another-PSD-Parser.txt](Licenses/OpenSource/com.unity.2d.psdimporter-2-Yet-Another-PSD-Parser.txt)
- [Licenses/OpenSource/com.unity.2d.spriteshape-1-LibTessDotNet.txt](Licenses/OpenSource/com.unity.2d.spriteshape-1-LibTessDotNet.txt)
- [Licenses/OpenSource/com.unity.2d.tilemap-1-Bresenham-s-Line-Algorithm-in-C.txt](Licenses/OpenSource/com.unity.2d.tilemap-1-Bresenham-s-Line-Algorithm-in-C.txt)
- [Licenses/OpenSource/com.unity.2d.tilemap.extras-1-Line-Brush-public-static-IEnumerable-GetPointsOnLine-Vector2Int-p1-Vector2Int-p2.txt](Licenses/OpenSource/com.unity.2d.tilemap.extras-1-Line-Brush-public-static-IEnumerable-GetPointsOnLine-Vector2Int-p1-Vector2Int-p2.txt)
- [Licenses/OpenSource/com.unity.2d.tilemap.extras-10-Rule-Tile.txt](Licenses/OpenSource/com.unity.2d.tilemap.extras-10-Rule-Tile.txt)
- [Licenses/OpenSource/com.unity.2d.tilemap.extras-11-Rule-Tile-Editor.txt](Licenses/OpenSource/com.unity.2d.tilemap.extras-11-Rule-Tile-Editor.txt)
- [Licenses/OpenSource/com.unity.2d.tilemap.extras-12-Custom-Rule-Tile.txt](Licenses/OpenSource/com.unity.2d.tilemap.extras-12-Custom-Rule-Tile.txt)
- [Licenses/OpenSource/com.unity.2d.tilemap.extras-13-Create-Asset-Menus.txt](Licenses/OpenSource/com.unity.2d.tilemap.extras-13-Create-Asset-Menus.txt)
- [Licenses/OpenSource/com.unity.2d.tilemap.extras-14-Rule-Tile.txt](Licenses/OpenSource/com.unity.2d.tilemap.extras-14-Rule-Tile.txt)
- [Licenses/OpenSource/com.unity.2d.tilemap.extras-15-Rule-Tile-Editor.txt](Licenses/OpenSource/com.unity.2d.tilemap.extras-15-Rule-Tile-Editor.txt)
- [Licenses/OpenSource/com.unity.2d.tilemap.extras-2-Line-Brush.txt](Licenses/OpenSource/com.unity.2d.tilemap.extras-2-Line-Brush.txt)
- [Licenses/OpenSource/com.unity.2d.tilemap.extras-3-Animation-Tile.txt](Licenses/OpenSource/com.unity.2d.tilemap.extras-3-Animation-Tile.txt)
- [Licenses/OpenSource/com.unity.2d.tilemap.extras-4-Coordinate-Brush.txt](Licenses/OpenSource/com.unity.2d.tilemap.extras-4-Coordinate-Brush.txt)
- [Licenses/OpenSource/com.unity.2d.tilemap.extras-5-Weighted-Random-Tile.txt](Licenses/OpenSource/com.unity.2d.tilemap.extras-5-Weighted-Random-Tile.txt)
- [Licenses/OpenSource/com.unity.2d.tilemap.extras-6-Rule-Tile-Editor.txt](Licenses/OpenSource/com.unity.2d.tilemap.extras-6-Rule-Tile-Editor.txt)
- [Licenses/OpenSource/com.unity.2d.tilemap.extras-7-Weighted-Random-Tile.txt](Licenses/OpenSource/com.unity.2d.tilemap.extras-7-Weighted-Random-Tile.txt)
- [Licenses/OpenSource/com.unity.2d.tilemap.extras-8-Rule-Override-Tile.txt](Licenses/OpenSource/com.unity.2d.tilemap.extras-8-Rule-Override-Tile.txt)
- [Licenses/OpenSource/com.unity.2d.tilemap.extras-9-Rule-Override-Tile-Editor.txt](Licenses/OpenSource/com.unity.2d.tilemap.extras-9-Rule-Override-Tile-Editor.txt)
- [Licenses/OpenSource/com.unity.burst-1-LLVM.txt](Licenses/OpenSource/com.unity.burst-1-LLVM.txt)
- [Licenses/OpenSource/com.unity.burst-10-mimalloc.txt](Licenses/OpenSource/com.unity.burst-10-mimalloc.txt)
- [Licenses/OpenSource/com.unity.burst-2-Legacy-LLVM-License.txt](Licenses/OpenSource/com.unity.burst-2-Legacy-LLVM-License.txt)
- [Licenses/OpenSource/com.unity.burst-3-Mono.Cecil.txt](Licenses/OpenSource/com.unity.burst-3-Mono.Cecil.txt)
- [Licenses/OpenSource/com.unity.burst-4-Smash.txt](Licenses/OpenSource/com.unity.burst-4-Smash.txt)
- [Licenses/OpenSource/com.unity.burst-5-xxHash-Library.txt](Licenses/OpenSource/com.unity.burst-5-xxHash-Library.txt)
- [Licenses/OpenSource/com.unity.burst-6-musl.txt](Licenses/OpenSource/com.unity.burst-6-musl.txt)
- [Licenses/OpenSource/com.unity.burst-7-SLEEF.txt](Licenses/OpenSource/com.unity.burst-7-SLEEF.txt)
- [Licenses/OpenSource/com.unity.burst-8-gRPC-for-.NET.txt](Licenses/OpenSource/com.unity.burst-8-gRPC-for-.NET.txt)
- [Licenses/OpenSource/com.unity.burst-9-Google.Protobuf.txt](Licenses/OpenSource/com.unity.burst-9-Google.Protobuf.txt)
- [Licenses/OpenSource/com.unity.collab-proxy-1-File-System-Watcher.txt](Licenses/OpenSource/com.unity.collab-proxy-1-File-System-Watcher.txt)
- [Licenses/OpenSource/com.unity.collab-proxy-2-Zlib64.txt](Licenses/OpenSource/com.unity.collab-proxy-2-Zlib64.txt)
- [Licenses/OpenSource/com.unity.collab-proxy-3-LZ4-Library-LZ4x64.txt](Licenses/OpenSource/com.unity.collab-proxy-3-LZ4-Library-LZ4x64.txt)
- [Licenses/OpenSource/com.unity.collab-proxy-4-Antlr3-Antlr.txt](Licenses/OpenSource/com.unity.collab-proxy-4-Antlr3-Antlr.txt)
- [Licenses/OpenSource/com.unity.collab-proxy-5-Log4Net.txt](Licenses/OpenSource/com.unity.collab-proxy-5-Log4Net.txt)
- [Licenses/OpenSource/com.unity.ext.nunit-1-Nunit-3.5.txt](Licenses/OpenSource/com.unity.ext.nunit-1-Nunit-3.5.txt)
- [Licenses/OpenSource/com.unity.ide.rider-3.0.40-MIT.txt](Licenses/OpenSource/com.unity.ide.rider-3.0.40-MIT.txt)
- [Licenses/OpenSource/com.unity.ide.visualstudio-1-VSWhere.txt](Licenses/OpenSource/com.unity.ide.visualstudio-1-VSWhere.txt)
- [Licenses/OpenSource/com.unity.ide.visualstudio-2-benbuck-EnvDTE.txt](Licenses/OpenSource/com.unity.ide.visualstudio-2-benbuck-EnvDTE.txt)
- [Licenses/OpenSource/com.unity.ide.visualstudio-2.0.26-MIT.txt](Licenses/OpenSource/com.unity.ide.visualstudio-2.0.26-MIT.txt)
- [Licenses/OpenSource/com.unity.nuget.mono-cecil-1-Mono.Cecil.txt](Licenses/OpenSource/com.unity.nuget.mono-cecil-1-Mono.Cecil.txt)
- [Licenses/OpenSource/com.unity.render-pipelines.core-1-RadeonRays-4.1.txt](Licenses/OpenSource/com.unity.render-pipelines.core-1-RadeonRays-4.1.txt)
- [Licenses/OpenSource/com.unity.render-pipelines.core-2-Bullet-Physics-SDK.txt](Licenses/OpenSource/com.unity.render-pipelines.core-2-Bullet-Physics-SDK.txt)
- [Licenses/OpenSource/com.unity.render-pipelines.core-3-Sobol-sampler.txt](Licenses/OpenSource/com.unity.render-pipelines.core-3-Sobol-sampler.txt)
- [Licenses/OpenSource/com.unity.test-framework.performance-1-Perfolizer.txt](Licenses/OpenSource/com.unity.test-framework.performance-1-Perfolizer.txt)
- [Licenses/OpenSource/com.unity.visualscripting-1-AQN-Parser.txt](Licenses/OpenSource/com.unity.visualscripting-1-AQN-Parser.txt)
- [Licenses/OpenSource/com.unity.visualscripting-10-SQLite-.NET.txt](Licenses/OpenSource/com.unity.visualscripting-10-SQLite-.NET.txt)
- [Licenses/OpenSource/com.unity.visualscripting-11-YamlDotNet.txt](Licenses/OpenSource/com.unity.visualscripting-11-YamlDotNet.txt)
- [Licenses/OpenSource/com.unity.visualscripting-12-Ensure.That.txt](Licenses/OpenSource/com.unity.visualscripting-12-Ensure.That.txt)
- [Licenses/OpenSource/com.unity.visualscripting-13-NCalc.txt](Licenses/OpenSource/com.unity.visualscripting-13-NCalc.txt)
- [Licenses/OpenSource/com.unity.visualscripting-14-Antlr-3-Runtime.txt](Licenses/OpenSource/com.unity.visualscripting-14-Antlr-3-Runtime.txt)
- [Licenses/OpenSource/com.unity.visualscripting-2-Deep-Copy.txt](Licenses/OpenSource/com.unity.visualscripting-2-Deep-Copy.txt)
- [Licenses/OpenSource/com.unity.visualscripting-3-DotNetZip.txt](Licenses/OpenSource/com.unity.visualscripting-3-DotNetZip.txt)
- [Licenses/OpenSource/com.unity.visualscripting-4-FatCow-Icons.txt](Licenses/OpenSource/com.unity.visualscripting-4-FatCow-Icons.txt)
- [Licenses/OpenSource/com.unity.visualscripting-5-Full-Serializer.txt](Licenses/OpenSource/com.unity.visualscripting-5-Full-Serializer.txt)
- [Licenses/OpenSource/com.unity.visualscripting-7-MD4-Managed-Implementation.txt](Licenses/OpenSource/com.unity.visualscripting-7-MD4-Managed-Implementation.txt)
- [Licenses/OpenSource/com.unity.visualscripting-8-Reorderable-List.txt](Licenses/OpenSource/com.unity.visualscripting-8-Reorderable-List.txt)
- [Licenses/OpenSource/com.unity.visualscripting-9-SQLite.txt](Licenses/OpenSource/com.unity.visualscripting-9-SQLite.txt)
- [Licenses/Other/TOOLCHAIN.md](Licenses/Other/TOOLCHAIN.md)
- [Licenses/Other/Unity_TERMS.md](Licenses/Other/Unity_TERMS.md)
- [Licenses/SOURCE_PROVENANCE.md](Licenses/SOURCE_PROVENANCE.md)
- [Licenses/UnityAssetStore/README.md](Licenses/UnityAssetStore/README.md)
- [Privacy/COOKIE_AND_STORAGE_AUDIT.md](Privacy/COOKIE_AND_STORAGE_AUDIT.md)
- [Privacy/DATA_FLOW.md](Privacy/DATA_FLOW.md)
- [Privacy/DATA_INVENTORY.md](Privacy/DATA_INVENTORY.md)
- [Privacy/DATA_RETENTION.md](Privacy/DATA_RETENTION.md)
- [Privacy/PERMISSIONS_AUDIT.md](Privacy/PERMISSIONS_AUDIT.md)
- [Privacy/SDK_PRIVACY_AUDIT.md](Privacy/SDK_PRIVACY_AUDIT.md)
- [README.md](README.md)
- [Releases/README.md](Releases/README.md)
- [SOURCES.md](SOURCES.md)
- [STATUS.md](STATUS.md)
- [Security/CRA_READINESS.md](Security/CRA_READINESS.md)
- [Security/DEPENDENCY_INVENTORY.md](Security/DEPENDENCY_INVENTORY.md)
- [Security/INCIDENT_RESPONSE.md](Security/INCIDENT_RESPONSE.md)
- [Security/SECURITY_POLICY.md](Security/SECURITY_POLICY.md)
- [Security/VULNERABILITY_RESPONSE.md](Security/VULNERABILITY_RESPONSE.md)
- [Web/COOKIE_REQUIREMENTS.md](Web/COOKIE_REQUIREMENTS.md)
- [Web/WEBSITE_LEGAL_REQUIREMENTS.md](Web/WEBSITE_LEGAL_REQUIREMENTS.md)
- [Web/WEB_RELEASE_CHECKLIST.md](Web/WEB_RELEASE_CHECKLIST.md)
- [Windows/CODE_SIGNING.md](Windows/CODE_SIGNING.md)
- [Windows/SECURITY_NOTES.md](Windows/SECURITY_NOTES.md)
- [Windows/WINDOWS_RELEASE_CHECKLIST.md](Windows/WINDOWS_RELEASE_CHECKLIST.md)

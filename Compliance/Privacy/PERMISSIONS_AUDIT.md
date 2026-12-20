# Uprawnienia i możliwości urządzenia

Last reviewed: 2026-10-06  
Project version: v2026.10.05_06_v01_2a372d7 (bundleVersion: 1.0; Android versionCode: 11)  
Unity version: 6000.3.25f1 (e1dba0a9aba4)  
Document status: Requires Review

Gotowy APK `Builds/Android/Pasjans.apk`: package `pl.pawelkaczmarczyk.pasjans`, versionCode 11, target/compile API 36, min API 25, tylko arm64-v8a. Dowody: [badging](../Evidence/Android-badging.txt), [finalny manifest](../Evidence/AndroidManifest-apk.txt), hashes w artifacts.json.

| Uprawnienie/możliwość | Fakty | Działanie |
|---|---|---|
| Android INTERNET | jedyne uses-permission w gotowym APK | nie jest dowodem transmisji. Ustalić potrzebę Diagnostics i usunąć dopiero w świadomej zmianie po analizie silnika; przeanalizować finalny AAB manifest osobno |
| CAMERA, RECORD_AUDIO, CONTACTS, LOCATION, AD_ID, POST_NOTIFICATIONS | brak w finalnym APK i brak wywołań własnych | obecnie brak uzasadnienia dla dodania |
| Storage | zapis do Application.persistentDataPath, brak broad READ/WRITE_EXTERNAL_STORAGE w APK | testować app-specific storage na min i nowych Android; nie obiecywać niemożliwości kopii OS lub dostępu właściciela urządzenia |
| Backup | brak allowBackup/dataExtractionRules w odczytanym APK | zachowanie zależy od defaults/platformy, wymaga kontroli Android backup; własny cloud save nie występuje |
| Exported activity | UnityPlayerActivity exported=true jako launcher | oczekiwany entry point; nie używa własnego intent backend; przejrzeć exported components finalnego AAB |
| Debuggable | brak android:debuggable w finalnym APK | osobno potwierdzono podpis Android Debug; release signing jest blokadą niezależną od flagi debug |
| Windows | zwykłe pliki LocalLow, brak własnego elevation/autostart/Defender/firewall kodu | instalator jeszcze nie istnieje; nie uznawać tych zachowań za sprawdzone dla przyszłego instalatora |
| WebGL | canvas/input, filesystem IDBFS, browser HTTP resource loading | brak kamery/mikrofonu/geolokalizacji w template; domena/hosting do sprawdzenia |

Generated manifests w Library mają także wpis DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION z AndroidX i starsze versionCode; gotowy APK ma tylko INTERNET. Nie mylić pozostałości kompilacji z finalnym manifestem. Uprawnienia AAB, split APK i usług Play ocenić dla release, nie kopiować w ciemno z próbnego APK.

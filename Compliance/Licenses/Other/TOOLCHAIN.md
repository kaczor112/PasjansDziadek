# Narzędzia budowania i granice audytu

Last reviewed: 2026-10-06  
Project version: v2026.10.05_06_v01_2a372d7 (bundleVersion: 1.0; Android versionCode: 11)  
Unity version: 6000.3.25f1 (e1dba0a9aba4)  
Document status: Requires Review

Zainstalowany Editor: `C:/Program Files/Unity/Hub/Editor/6000.3.25f1/Editor`.

- JDK `Data/PlaybackEngines/AndroidPlayer/OpenJDK/release`: Eclipse Adoptium, Temurin 17.0.18+8; licencje w `legal/`. GPLv2 + Classpath Exception nie nadaje całej grze GPL wskutek samego uruchamiania kompilatora. JDK nie jest potrzebny graczowi i nie jest dołączany do release.
- Gradle 9.3.1 (plik launcher JAR), AGP 9.0.0 (generated build.gradle), SDK Build Tools 36.0.0: dowody odczytano.
- NDK source.properties: 27.2.12479018 (r27c); Emscripten emscripten-version.txt: 3.1.39-git. Revision i wszystkie compiler/runtime notices wymagają zamrożenia przy release.
- Microsoft System.Drawing/.NET w skrypcie GenerateAppIcon: narzędzie systemowe; nie dodano jego binariów do gry.
- Nie audytowano każdej zależności samego Unity Editor, Unity Hub, systemu Windows i środowiska audytora. Są poza dystrybucją gry; właściciel nadal musi posiadać właściwe uprawnienia do narzędzi. Runtime części toolchain, które trafiają do plików gry, uwzględnić w finalnym SBOM.

Nie dodawać całych katalogów narzędzi do instalatora. Przy ich niezależnej redystrybucji przeprowadzić osobny audyt GPL, wyjątków, źródeł i NOTICE.

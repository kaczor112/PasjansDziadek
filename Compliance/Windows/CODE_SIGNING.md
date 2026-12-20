# Podpisywanie Windows

Last reviewed: 2026-10-06  
Project version: v2026.10.05_06_v01_2a372d7 (bundleVersion: 1.0; Android versionCode: 11)  
Unity version: 6000.3.25f1 (e1dba0a9aba4)  
Document status: Requires Review

Nie znaleziono skonfigurowanego procesu podpisywania własnego EXE ani instalatora. Odczytano NotSigned dla Pasjans.exe i Valid dla UnityPlayer.dll. Wydawca musi wybrać właściwy certyfikat/usługę i rzeczywistą nazwę prawną. Nie kupowano certyfikatu i nie tworzono klucza.

Preferować chroniony klucz/token/HSM/usługę podpisu; publiczny certyfikat i publiczny fingerprint mogą być dokumentowane, klucz prywatny i PIN/hasło nie. Przykład po skonfigurowaniu certyfikatu w magazynie użytkownika:

```powershell
signtool sign /fd SHA256 /sha1 <FINGERPRINT_CERTYFIKATU> /tr <URL_RFC3161_DOSTAWCY> /td SHA256 Pasjans.exe
signtool verify /pa /all /v Pasjans.exe
Get-FileHash -Algorithm SHA256 -LiteralPath Pasjans.exe
```

`/sha1` wybiera certyfikat według thumbprint, nie wybiera SHA-1 jako hashu podpisu; hash podpisu określa `/fd SHA256`. Wstawić realny RFC3161 URL wybranego dostawcy, nie przykładową domenę. Nie przekazywać haseł w historii shell/CI logs. Podpisać również własny installer i pozostały własny wykonywalny kod wymagany procesem. Nie usuwać/zmieniać ważnego podpisu producenta Unity DLL. Hash archiwum obliczać po finalnym podpisie i pakowaniu; verify powtórzyć dla pobranego release. Reputacja SmartScreen nie jest gwarantowana, również przy EV.

Źródła oficjalne: [W01: Microsoft SignTool](https://learn.microsoft.com/en-us/windows/win32/seccrypto/signtool), [W02: Authenticode timestamp](https://learn.microsoft.com/en-us/windows/win32/seccrypto/time-stamping-authenticode-signatures), [W03: Microsoft — status dystrybucji i SmartScreen](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/distribution-feature-status).

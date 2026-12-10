# Tether – Downloads

Fertige Versionen von Tether (SSH-, RDP- und Konsolen-Client mit KI-Anbindung, für Windows und Linux). Der Quellcode liegt in einem privaten Repository; hier stehen nur die Downloads und die Update-Angaben, die Tether selbst abfragt.

**Neueste Version:** [Releases](https://github.com/darksoon/Tether-releases/releases/latest)

| Datei | Für |
|---|---|
| `Tether-windows-amd64.zip` | Windows, Daten im Benutzerprofil |
| `Tether-windows-amd64-portable.zip` | Windows portabel, Daten im Ordner `data` neben dem Programm |
| `Tether-linux-amd64.tar.gz` / `-portable.tar.gz` | Linux |

Jedes Paket hat eine `.sha256`-Datei. `latest.json` beschreibt die neueste Version und ist mit einem Ed25519-Schlüssel signiert (`latest.json.sig`); Tether installiert Updates nur mit gültiger Signatur.

## Download selbst prüfen

Tether prüft Updates selbst. Wer einen Download von Hand prüfen will (z. B. die erste Installation), braucht OpenSSL 3:

1. `latest.json`, `latest.json.sig` und das Paket aus demselben Release laden, dazu [`update-public.pem`](update-public.pem) (derselbe Schlüssel ist in Tether eingebaut: `HBFUKSj4xcCBxoBplWjgQhdJUfUJrJJlacMne5W/wJs=`).
2. Signatur prüfen:
   ```
   base64 -d latest.json.sig > latest.json.sig.bin
   openssl pkeyutl -verify -pubin -inkey update-public.pem -rawin -in latest.json -sigfile latest.json.sig.bin
   ```
   Erwartet: `Signature Verified Successfully`.
3. Die SHA-256 des Pakets (`sha256sum`, unter Windows `Get-FileHash`) muss mit dem Wert in `latest.json` übereinstimmen. Die `.sha256`-Dateien allein beweisen nichts – sie liegen neben dem Paket.

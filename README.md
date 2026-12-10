# Tether – Downloads

Fertige Versionen von Tether (SSH-, RDP- und Konsolen-Client mit KI-Anbindung). Der Quellcode liegt in einem privaten Repository; hier stehen nur die Downloads und die Update-Angaben, die Tether selbst abfragt.

**Neueste Version:** [Releases](https://github.com/darksoon/Tether-releases/releases/latest)

| Datei | Für |
|---|---|
| `Tether-windows-amd64.zip` | Windows, Daten im Benutzerprofil |
| `Tether-windows-amd64-portable.zip` | Windows portabel, Daten im Ordner `data` neben dem Programm |
| `Tether-linux-amd64.tar.gz` / `-portable.tar.gz` | Linux |
| `Tether-macos-universal.zip` | macOS |

Jedes Paket hat eine `.sha256`-Datei. `latest.json` beschreibt die neueste Version und ist mit einem Ed25519-Schlüssel signiert (`latest.json.sig`); Tether installiert Updates nur mit gültiger Signatur.

# FKS Lernen

Lern-App für die Klausur Flugzeug-Kabinensysteme. Die Fragen liegen nur verschlüsselt im Repo
(`data.enc.json`, AES-256-GCM, Schlüssel aus der PIN per PBKDF2 mit 310.000 Runden).
Der Lernfortschritt bleibt im Browser des jeweiligen Geräts.

## Einrichtung (einmalig)
1. Diese Dateien ins Repo hochladen, unter Settings → Pages den Branch `main` / Ordner `/` aktivieren.
2. Die Seite öffnen → Einrichtung: `questions.json` wählen, PIN festlegen → `data.enc.json` wird heruntergeladen.
3. `data.enc.json` ins Repo hochladen. **`questions.json` nie hochladen.**
4. Am Handy: Seite öffnen → „Zum Home-Bildschirm“.

## Neue Vorlesungen
Einstellungen → „Neue Vorlesungen hinzufügen“ → Fragendatei wählen → neue `data.enc.json` im Repo ersetzen.

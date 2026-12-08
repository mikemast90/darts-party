# Darts Party

Dart-Zähler mit 10 Partyspielen (Killer, Elimination, Shanghai, Highscore, Splitscore, Shooter, Scram, Tic Tac Toe, Round the Clock, 1 To 20) sowie X01 und Cricket – als Android-App.

## App installieren
1. Rechts unter **Releases** die neueste Version öffnen.
2. `DartsParty.apk` auf dem Android-Handy herunterladen und antippen.
3. Beim ersten Mal „Aus dieser Quelle zulassen“ erlauben, dann installieren.

Updates werden genauso installiert – gespeicherte Spieler und Spiele bleiben erhalten.

## Aufbau
- `www/index.html` – die komplette App (HTML/CSS/JS, läuft offline)
- `android/` – Android-Hülle (Capacitor)
- `.github/workflows/build-apk.yml` – baut bei jeder Änderung automatisch eine neue APK

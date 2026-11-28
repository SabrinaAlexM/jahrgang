# Jahrgang – Einrichtung

## 1. Auf Vercel bringen
1. Neues GitHub-Repo anlegen, z. B. `jahrgang`, und alle Dateien aus diesem Ordner hochladen (index.html, manifest.webmanifest, die drei PNG-Icons).
2. Auf vercel.com: «Add New → Project», das Repo importieren, ohne Einstellungen zu ändern auf «Deploy» klicken.
3. Die Adresse notieren, z. B. `https://jahrgang.vercel.app/`.

## 2. Spotify-Entwickler-App anlegen
1. Auf developer.spotify.com mit deinem Premium-Konto einloggen → Dashboard → «Create app».
2. Name und Beschreibung frei wählen, z. B. «Jahrgang» / «Privates Musikspiel».
3. **Redirect URI:** die Vercel-Adresse **mit Schrägstrich am Ende** eintragen, z. B. `https://jahrgang.vercel.app/`. Die App zeigt dir unter «Spotify verbinden» die exakte Adresse zum Kopieren.
4. Bei «Which API/SDKs are you planning to use?» **Web API** ankreuzen, Bedingungen akzeptieren, speichern.
5. In den Settings die **Client ID** kopieren.
6. Unter «User Management» deine Spotify-E-Mail eintragen (sicherheitshalber, max. 5 Personen).

## 3. In der App verbinden
1. Die Vercel-Adresse auf dem Handy öffnen → «Spotify verbinden».
2. Client ID einfügen → «Mit Spotify anmelden» → bei Spotify zustimmen.
3. Tipp: Über «Teilen → Zum Home-Bildschirm» wird Jahrgang zur App mit eigenem Icon. Danach die Anmeldung einmal in der Home-Bildschirm-App wiederholen (sie hat einen eigenen Speicher).

## Wenn etwas nicht läuft
- **«Spotify ist nicht bereit»:** Spotify-App kurz öffnen und zurück wechseln, dann «Nochmals».
- **«INVALID_CLIENT: Invalid redirect URI»:** Die Adresse im Spotify-Dashboard stimmt nicht exakt (Schrägstrich, https).
- **Falscher Song (z. B. Live- oder Coverversion):** Den Song in der Songliste als eigenen Song mit direktem Spotify-Link erfassen.

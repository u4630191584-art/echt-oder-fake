ECHT ODER FAKE? – INSTALLIERBARE WEB-APP (PWA)

DATEIEN
- index.html: deine App
- manifest.webmanifest: Name, Symbol und Installationsanzeige
- service-worker.js: speichert die App-Oberfläche für einen späteren Offline-Aufruf
- icons/: App-Symbole

KOSTENLOS ONLINE STELLEN MIT GITHUB PAGES
1. Öffne https://github.com und melde dich an.
2. Erstelle ein neues Repository, z. B. "echt-oder-fake". Stelle es auf "Public".
3. Öffne das Repository und wähle "Add file" > "Upload files".
4. Lade ALLE Dateien und den Ordner "icons" aus diesem Paket hoch. Wichtig: index.html muss direkt im Hauptverzeichnis liegen.
5. Scrolle nach unten und klicke auf "Commit changes".
6. Öffne im Repository "Settings" > "Pages".
7. Bei "Build and deployment" wähle "Deploy from a branch".
8. Wähle Branch "main" und Ordner "/ (root)", dann "Save".
9. Warte, bis GitHub Pages veröffentlicht ist. Die Adresse wird auf derselben Pages-Seite angezeigt und sieht ungefähr so aus: https://DEIN-BENUTZERNAME.github.io/echt-oder-fake/
10. Öffne die Adresse auf deinem Handy und teile sie mit Freunden.

INSTALLIEREN
- Android (Chrome/Edge): Website öffnen > Browser-Menü > "Installieren" oder "Zum Startbildschirm hinzufügen".
- iPhone/iPad (Safari): Website öffnen > Teilen > "Zum Home-Bildschirm".
- Computer (Chrome/Edge): Installationssymbol in der Adressleiste oder Browser-Menü > "Installieren".

WICHTIGE EINSCHRÄNKUNGEN
- Die App-Oberfläche kann nach dem ersten Laden teilweise offline verfügbar sein. KI-Prüfungen und externe Preis-/Shop-Seiten benötigen weiterhin Internet.
- Foto-Echtheitsprüfung, Nachrichten-Check, KI-Preischeck und Übersetzung verwenden im vorhandenen Code claude.use('sample'). Das funktioniert nicht automatisch auf normalem Webhosting. Diese KI-Funktionen brauchen eine sichere Server-Anbindung. Niemals einen geheimen API-Schlüssel in index.html hochladen.
- Merkliste, Verlauf und Fortschritt bleiben lokal auf dem jeweiligen Gerät und werden nicht zwischen Freunden synchronisiert.
- Preis-/Deal-Karten sind fest eingetragene Beispiel-/Momentaufnahmedaten, keine Live-Preise.
- Vor öffentlicher Nutzung Datenschutzinformationen und ggf. Impressum ergänzen. Das ist keine Rechtsberatung.

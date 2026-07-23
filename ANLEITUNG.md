# Tagebuch — als App aufs Handy

Diese fünf Dateien sind eine vollständige Web-App (PWA). Sie läuft offline,
speichert alles nur auf deinem Gerät und lässt sich wie eine normale App
auf den Startbildschirm legen.

    index.html
    manifest.webmanifest
    sw.js
    icon-192.png
    icon-512.png

## Warum sie ins Netz muss

Der Service Worker (`sw.js`) — er macht die App offline-fähig und
installierbar — funktioniert nur über HTTPS. Eine Datei, die einfach im
Download-Ordner liegt, reicht dafür nicht.

## Weg 1: GitHub Pages (kostenlos, dauerhaft)

1. Auf github.com ein kostenloses Konto anlegen.
2. Neues Repository anlegen, Sichtbarkeit **Public**.
3. Alle fünf Dateien hochladen (*Add file → Upload files*), commit.
4. *Settings → Pages*: unter *Branch* `main` und `/ (root)` wählen, speichern.
5. Nach ein bis zwei Minuten erscheint dort die Adresse, etwa
   `https://deinname.github.io/tagebuch/`.

## Weg 2: Cloudflare Pages, Netlify oder Vercel

Konto anlegen, den Ordner in den Bereich für Direkt-Uploads ziehen, fertig.
Ebenfalls kostenlos, geht meist schneller als GitHub.

## Auf den Startbildschirm legen

**Android / Chrome:** Adresse öffnen → Menü (drei Punkte) → *App installieren*
bzw. *Zum Startbildschirm hinzufügen*.

**iPhone / Safari:** Adresse öffnen → Teilen-Symbol → *Zum Home-Bildschirm*.

Danach startet sie im Vollbild, ohne Adressleiste, mit eigenem Icon.

## Wetter

Beim ersten Start unter ≡ einen Ort festlegen — entweder suchen oder den
Handystandort verwenden. Die App holt dann von Open-Meteo (kostenlos, ohne
Anmeldung) Temperatur, Niederschlag, Wind und stündlichen Luftdruck für die
letzten 92 Tage und rechnet daraus Tageswerte, Druckänderung zum Vortag und
Druckschwankung innerhalb des Tages. Ohne Netz zeigt sie die zuletzt
geladenen Werte.

## Sicherung

Unter ≡ → *Backup speichern* legst du eine JSON-Datei ab. Der Browser-Speicher
wird gelöscht, wenn du die Browserdaten löschst. Also gelegentlich sichern.

## Wichtig

Die App ersetzt keine ärztliche Abklärung. Sie bereitet nur die Angaben auf,
nach denen in einer neurologischen Sprechstunde ohnehin gefragt wird.

## Hinweis zu GitHub Pages

Die leere Datei `.nojekyll` muss mit hochgeladen werden. Sie schaltet die
automatische Jekyll-Verarbeitung ab, damit alle Dateien unverändert
ausgeliefert werden. Auf anderen Hostern stört sie nicht.

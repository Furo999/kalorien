# Kalorientracker – Installation auf dem iPhone

Die App besteht aus 6 Dateien: `index.html`, `manifest.json`, `sw.js`, `icon-180.png`, `icon-192.png`, `icon-512.png`.
Sie muss einmal ins Internet gestellt werden (kostenlos über GitHub Pages), danach legst du sie auf deinen Home-Bildschirm.

## Schritt 1 – KI-Schlüssel besorgen (für Foto-Erkennung)

1. Auf **console.anthropic.com** ein Konto anlegen.
2. Unter *Billing* Guthaben aufladen (Prepaid, z. B. 5–10 €). Ein Foto kostet nur Bruchteile eines Cents bis wenige Cent.
3. Unter *Limits* ein monatliches Ausgabenlimit setzen – dann kann nie mehr abgebucht werden.
4. Unter *API Keys* einen Schlüssel erstellen und kopieren (beginnt mit `sk-ant-`).

Barcode-Scan und Produktsuche funktionieren auch ohne Schlüssel.

## Schritt 2 – App ins Netz stellen (GitHub Pages)

1. Auf **github.com** ein kostenloses Konto anlegen.
2. Oben rechts **+ → New repository**. Name z. B. `kalorien`, Sichtbarkeit **Public**, dann **Create repository**.
3. Auf der neuen Seite **uploading an existing file** anklicken, die 6 Dateien hineinziehen, unten **Commit changes**.
4. Im Repository **Settings → Pages**. Bei *Source* „Deploy from a branch“, Branch **main**, Ordner **/ (root)**, **Save**.
5. Nach 1–2 Minuten steht oben die Adresse, z. B. `https://DEINNAME.github.io/kalorien/`.

Hinweis: Der Programmcode ist dadurch öffentlich sichtbar – deine Einträge und dein KI-Schlüssel aber nicht, die liegen nur auf deinem iPhone.

## Schritt 3 – Auf dem iPhone installieren

1. Die Adresse in **Safari** öffnen (nicht in einer anderen App).
2. Unten auf **Teilen** (Quadrat mit Pfeil) → **Zum Home-Bildschirm** → **Hinzufügen**.
3. Die App über das neue Symbol öffnen → **Zahnrad** → Ziele und KI-Schlüssel eintragen → Speichern.
4. Beim ersten Barcode-Scan den Kamerazugriff erlauben.

## Gut zu wissen

- **Daten liegen nur auf dem iPhone.** Unter Einstellungen → *Sicherung speichern* ab und zu eine Sicherung anlegen (z. B. in der Dateien-App). Wenn du die App vom Home-Bildschirm löschst, sind die Daten weg.
- **Produktdaten** kommen von Open Food Facts (freie Datenbank, sehr viele deutsche Produkte). Fehlt ein Produkt, Nährwerttabelle fotografieren – es wird dann in deiner eigenen Liste gespeichert.
- **KI-Werte sind Schätzungen.** Werte von der Nährwerttabelle sind genauer als die aus einem Tellerfoto.
- **Updates:** Geänderte Dateien einfach erneut im Repository hochladen und in `sw.js` die Versionsnummer (`kalorien-v1` → `kalorien-v2`) erhöhen.
- Kamera geht nicht? iPhone-Einstellungen → Apps → Safari → Kamera → „Fragen“ oder „Erlauben“.

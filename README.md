# ruefenacht.net

Persönliche Webseite von Simon Rüfenacht aus Langenthal (CH) mit Schwerpunkten an der Schnittstelle von **Informatik**, **IT-Security** und **Politik/Gesellschaft**.

**Live:** https://ruefenacht.net

## Aufbau & Sektionen

Die Webseite ist als fokussierte, schnelle Single-Page-Plattform (`index.html`) aufgebaut und gliedert sich in folgende Bereiche:

- **Hero & Profil:** Kernbotschaft (*«Technik verstehen. Verantwortung übernehmen.»*), berufliche Einordnung, Porträt sowie OpenPGP-Fingerprint zur direkten Verifikation.
- **Themenfelder (`#themenfelder`):** Interaktives 3-Säulen-Raster zu *Informatik*, *IT-Security* und *Politik & Gesellschaft* mit umschaltbaren Leitgedanken.
- **Über mich (`#ueber-mich`):** Werdegang, Haltung sowie Ausgleich durch die Fotografie.
- **Einblicke & Interessenfelder:** Übersicht laufender Themenfelder (*Lernen durch Machen*).
- **Kontakt & OpenPGP (`#kontakt`):** Direkter E-Mail-Kontakt, Profile auf LinkedIn und GitHub sowie Kopier- und Download-Funktionen (`.asc`) für den öffentlichen OpenPGP-Schlüssel.
- **Rechtliches & Fehlerseite:** Integrierter Dialog für Impressum & Datenschutz sowie ergänzende statische Seiten (`impressum.html`, `404.html`).

## Projektstruktur

```text
ruefenacht.net/
├── index.html          # Hauptseite (HTML5, Tailwind CSS & Vanilla JS)
├── impressum.html      # Eigenständige Impressums- & Datenschutzseite
├── 404.html            # Benutzerdefinierte Fehlerseite
├── CNAME               # Custom Domain Konfiguration für GitHub Pages
├── README.md           # Projektdokumentation
└── assets/
    └── images/
        ├── IMG_0602.JPG
        ├── social-preview.jpg
        ├── favicon.ico
        ├── favicon-16x16.png
        ├── favicon-32x32.png
        ├── favicon-192x192.png
        ├── favicon-512x512.png
        └── apple-touch-icon.png
```

## Technik & Design

Die Plattform folgt dem Ansatz **Privacy-by-Design** und verzichtet vollständig auf Tracking-Cookies, Analyse-Skripte oder komplexe Build-Pipelines:

- **HTML5 & Tailwind CSS:** Editorial-Layout mit klarem Fokus auf Typografie (*Source Serif 4*, *Inter*, *JetBrains Mono*), Weissraum und Mobile-First-Umsetzung.
- **Dark & Light Mode:** Automatische Erkennung der Systemeinstellung (`prefers-color-scheme`) sowie manueller Umschalter mit Speicherung im `localStorage`.
- **Vanilla JavaScript:** Interaktive Säulen-Auswahl, Zwischenablage-Funktionen, dynamischer `.asc`-Schlüssel-Download und modale Dialoge ohne externe JS-Bibliotheken.
- **Hosting & Infrastruktur:** Versionsverwaltung via Git/GitHub, Auslieferung über **GitHub Pages** sowie DNS/TLS-Schutz über **Cloudflare**.

> **Hinweis für den Produktivbetrieb:** Um externe Verbindungen zu Google Fonts vollständig zu vermeiden, können die drei Schriftarten (`Source Serif 4`, `Inter`, `JetBrains Mono`) bei Bedarf lokal als `.woff2`-Dateien unter `assets/fonts/` abgelegt und per `@font-face` eingebunden werden.

## OpenPGP-Verifikation

Für verschlüsselte E-Mails oder zur Prüfung von Signaturen ist mein öffentlicher OpenPGP-Schlüssel direkt auf der Webseite eingebunden:

- **User-ID:** `Simon Ruefenacht <simon@ruefenacht.net>`
- **Key-ID:** `0x186CBAB8BD26987C`
- **Algorithmus:** Ed25519 / Cv25519
- **Fingerprint:** `BFEE D80B 1282 26AE B1A2 DE06 186C BAB8 BD26 987C`

## Lokale Entwicklung

Repository klonen:

```bash
git clone https://github.com/simonrue/ruefenacht.net.git
cd ruefenacht.net
```

Lokalen Webserver starten:

```bash
python3 -m http.server 8000
```

Danach ist die Webseite unter `http://localhost:8000` erreichbar.

## Arbeiten auf mehreren Geräten

Vor Beginn der Arbeit den aktuellen Stand holen:

```bash
git pull
```

Nach Änderungen:

```bash
git status
git add .
git commit -m "Beschreibung der Änderungen"
git push
```

## Deployment

Änderungen am veröffentlichten Branch (`main`) werden automatisch über GitHub Pages bereitgestellt. Die produktive Domain lautet:

https://ruefenacht.net

## Kontakt & Profile

- **Simon Rüfenacht** · Langenthal, Schweiz
- **E-Mail:** [simon@ruefenacht.net](mailto:simon@ruefenacht.net)
- **LinkedIn:** https://www.linkedin.com/in/simon-ruefenacht
- **GitHub:** https://github.com/simonrue

---

© Simon Rüfenacht
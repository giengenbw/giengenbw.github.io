<p align="center">
  <img src="assets/logo.png" alt="ZIEGLER LAB V9" width="128" />
</p>

<h1 align="center">ZIEGLER LAB V9</h1>

<p align="center">Interner Browser-Demonstrator für Verhandlungstraining und lokale Bestellprüfung, Version 0.9.0.</p>

<p align="center">
  <a href="./README.en.md"><img alt="English" src="https://img.shields.io/badge/English-EN-334155?style=for-the-badge" /></a>
  <a href="./README.de.md"><img alt="Deutsch" src="https://img.shields.io/badge/Deutsch-DE-0F766E?style=for-the-badge" /></a>
  <a href="./README.zh.md"><img alt="中文" src="https://img.shields.io/badge/%E4%B8%AD%E6%96%87-ZH-334155?style=for-the-badge" /></a>
</p>

<p align="center">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-React_19-F7DF1E?style=flat-square&logo=javascript&logoColor=black" />
  <img alt="version" src="https://img.shields.io/badge/version-0.9.0-0F172A?style=flat-square" />
  <img alt="status" src="https://img.shields.io/badge/status-internal-B45309?style=flat-square" />
</p>

<a id="readme-de"></a>

## Deutsch

### Überblick

ZIEGLER LAB V9 (`package.json`: Name `ziegler-lab`, Version `0.9.0`) ist eine interne Trainings- und Prüfansicht für einen Beschaffungsablauf. Die Oberfläche ist Deutsch, Englisch und Chinesisch. Dieses Repository ist das statische GitHub-Pages-Paket: React 19, Vite, eine gemeinsame Aktionsplanung und eine lokale Sandbox. Mandant, Zugangsdaten, echte SAP-Daten und ein Gateway-Server sind nicht enthalten.

### Funktionsumfang

Die Produkttexte in `src/catalog.js` definieren sechs Agents:

- Negotiation Training Agent: fiktive Lieferantengespräche, Modi Guided / Practice / Assessment, regelbasierte Coach-Hinweise, manuelle Ereignisse und eine Auswertung anhand der Gesprächsbelege. Es ist kein Live-Modell angebunden.
- BANF, Bestellung anlegen, Auftragsbestätigung, Liefertermin und Rechnung auf lokalen Fällen. „Bestellung anlegen“ erzeugt hier nur einen lokalen Entwurf. Der lokale Hinweis sagt ausdrücklich: kein SAP-Buchen, kein E-Mail-Versand, keine Zahlung, kein Live-Modell.
- Demofälle aus der Agent-Zentrale: sauberer Ablauf, Preis- und Mengenabweichung, verspätete Lieferung. Demodaten sind als fiktiv gekennzeichnet. Die lokale Engine erwartet eine Bestellnummer aus `4500` plus sechs Ziffern. Das ist eine Demonstrator-Konvention, keine allgemeine SAP-Regel.
- Ein Arbeitsbereich SAP / Microsoft 365 (`src/Enterprise.jsx`, `src/enterprise-client.mjs`). Standard ist die lokale Sandbox in `shared/actions.mjs` mit fiktiven Bestellungen, Nachrichten und Dateien. Der Client kann zusätzlich ein getrennt betriebenes HTTP(S)-Gateway für `/api/v1/capabilities`, Bestellungen, Graph-Nachrichten und -Dateien sowie Aktionsvorschau, Genehmigung und Ausführung aufrufen. Unter `file://` ist ein echtes Gateway gesperrt. Dieses Repository liefert das Gateway nicht: kein Verzeichnis `server/`, kein Gateway-Skript in `package.json`.
- Gemeinsame Aktionen: `sap.createRequisition`, `sap.createPurchaseOrder`, `graph.createDraft`. In der Sandbox schreiben sie nicht nach SAP und senden keine E-Mail. Die Oberflächentexte sagen, dass diese Version weder Mail versendet noch Rechnungen bucht oder Zahlungen ausführt.

### Verzeichnisstruktur

- `src/` — Oberfläche, Katalogtexte, Beschaffungsengine, Enterprise-Client.
- `shared/actions.mjs` — Aktionsprüfung und Sandbox-Planer im Browser.
- `tests/engine.test.mjs`, `tests/actions.test.mjs` — Tests von `npm test`.
- `scripts/pack-html.mjs` — packt den Produktionsbuild in eine HTML-Datei.
- `index.html` — Vite-Entwicklungseinstieg, nicht die vorgebaute Site.
- `dist/` — Ausgabe von `npm run build`. GitHub Actions veröffentlicht nur dieses Verzeichnis.
- `site/` — vorgebaute statische Kopie für eine Veröffentlichung ohne Build.
- `.github/workflows/pages.yml` — `npm ci`, `npm test`, `npm run build`, Deployment von `dist/`.
- `docs/` — `INTEGRATION.md`, `openapi.json`, `TEST_REPORT.md`, `PRODUCTION_CHECKLIST.md`, `CHANGELOG.md` und ein JSON-Bericht zum Browserlauf.
- `DISTRIBUTION.md`, `THIRD_PARTY_NOTICES.txt`, `SHA256_MANIFEST.json`.

### Voraussetzungen

- Für Entwicklung und Neubau: Node.js `^20.19.0 || >=22.12.0` und npm, siehe `engines` in `package.json`.
- Abhängigkeiten: `react` und `react-dom`. Dev-Abhängigkeit: `vite`.
- `npm ci` braucht Netzzugriff. `node_modules` liegt nicht im Repository.
- Die Einzeldatei-HTML braucht nur einen Browser mit JavaScript. Node.js ist dafür nicht nötig.

### Schnellstart

```bash
npm ci
npm test
npm run dev
npm run build
npm run preview
npm run html
```

`npm run dev` und `npm run preview` binden den Host `127.0.0.1`. `npm run html` baut `dist/` und schreibt `ZIEGLER_LAB_V9_DE_EN_ZH.html` ins Repository-Stammverzeichnis. `vite.config.js` setzt `base` auf `./`; gebaute Assets verwenden relative Pfade.

GitHub Pages gemäß `.github/workflows/pages.yml`: auf `main` pushen oder den Workflow manuell starten, als Pages-Quelle GitHub Actions wählen und prüfen, dass nur `dist/` veröffentlicht wird. Die Entwicklungs-`index.html` nicht allein veröffentlichen. Ohne Build den Inhalt von `site/` im Stamm eines Veröffentlichungs-Repositories bereitstellen. Pages kann öffentlich sein. Keine echten Bestellungen, personenbezogenen Daten oder Geheimnisse auf diese Site legen.

### Hinweise

- Jeden Demo-Datensatz als fiktiv behandeln. Eine übernommene Enterprise-Bestellung wird ein lokaler Fall, Prüfmarken werden zurückgesetzt und können bei aktiviertem Browser-Gedächtnis gespeichert werden.
- Der Import lokaler Fälle akzeptiert laut Oberflächentext JSON bis 2 MB und höchstens 100 Fälle und ersetzt die lokale Fallliste. Der Liefereditor stoppt bei 500 Zugängen. Der Sandbox-Planer hält Pläne fünf Minuten (`ttlMs` 300000), höchstens 300 Pläne und 500 Ereignisse im Speicher. Die Idempotenz gilt nur in diesem Prozessspeicher.
- Die Enterprise-Oberfläche nennt höchstens 20 Listeneinträge und keine automatische Vollsynchronisierung. Die Sandbox liefert einen festen fiktiven Satz, keine Live-Abfrage von Postfach oder SAP.
- Seitenleisten: `Alt+[` links, `Alt+]` rechts. Einklappen löscht die Trainingssitzung nicht.
- `docs/INTEGRATION.md` beschreibt eine Gateway-Konfiguration, die in diesem Repository nicht implementiert ist. Nur verwenden, wenn die IT ein getrenntes Gateway bereitstellt. Tokens und `.env` nicht committen.
- Eine `LICENSE`-Datei ist nicht vorhanden.
- Das Gesamtdokument ist `README.md`. Diese Datei enthält nur den deutschen Abschnitt.

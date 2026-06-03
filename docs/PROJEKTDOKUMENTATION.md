# Projektdokumentation: pAV Vergleichsrechner Rise

Stand: 3. Juni 2026

## Inhaltsverzeichnis

1. [Ziel und Ergebnis](#ziel-und-ergebnis)
2. [Repository und Deployment-URLs](#repository-und-deployment-urls)
3. [Projektstruktur](#projektstruktur)
4. [Durchgeführte Änderungen](#durchgeführte-änderungen)
5. [Validierung der Rechenlogik](#validierung-der-rechenlogik)
6. [Lokaler Funktionstest](#lokaler-funktionstest)
7. [GitHub-Deployment](#github-deployment)
8. [Railway-Deployment](#railway-deployment)
9. [Besonderheiten und bekannte Anschlussstellen](#besonderheiten-und-bekannte-anschlussstellen)
10. [Wichtige Befehle für spätere Pflege](#wichtige-befehle-für-spätere-pflege)
11. [Verwendete Quellen](#verwendete-quellen)

## Ziel und Ergebnis

Ziel war, die Datei `pAV_Vergleichsrechner_Rise.html` fachlich anhand öffentlich auffindbarer Beispielrechnungen und offizieller Grundlagen zu prüfen, bei Bedarf zu korrigieren und anschließend online bereitzustellen.

Ergebnis:

- Die Kernlogik für Riester (Altsystem) und die geförderte private Altersvorsorge ab 2027 wurde gegen offizielle bzw. fachnahe Quellen geprüft.
- Eine Abweichung im optionalen Ehepartner-/Haushaltsmodul wurde korrigiert.
- Die App wurde als deploybare Node-Static-App vorbereitet.
- Der Stand wurde auf GitHub veröffentlicht.
- Der Stand wurde auf Railway deployed und über eine öffentliche URL erreichbar gemacht.

## Repository und Deployment-URLs

GitHub:

https://github.com/elmarhaus1/pav-vergleichsrechner-rise

Railway Live-URL:

https://pav-vergleichsrechner-rise-production.up.railway.app

Lokaler Projektpfad:

`/Users/elmarhaus/pAV_rechner`

Initialer Commit:

`c21f4fb Add pAV comparison calculator`

## Projektstruktur

Die für Deployment und Pflege relevanten Dateien:

```text
.
├── index.html
├── pAV_Vergleichsrechner_Rise.html
├── package.json
├── server.js
├── README.md
├── .gitignore
└── docs/
    ├── PROJEKTDOKUMENTATION.md
    ├── PROJEKTDOKUMENTATION.html
    ├── PROJEKTDOKUMENTATION.docx
    ├── BERECHNUNGSGRUNDLAGEN.md
    ├── BERECHNUNGSGRUNDLAGEN.html
    └── BERECHNUNGSGRUNDLAGEN.docx
```

Nicht deployrelevante lokale Dateien wurden ignoriert:

- `.DS_Store`
- `Anmerkungen Claude.rtf`
- `Basisdatei.html`
- `pav-vergleichsrechner/`
- `node_modules/`
- `.env`
- `.railway/`

## Durchgeführte Änderungen

### 1. Prüfung der vorhandenen Rechnerdatei

Geprüft wurde vor allem der JavaScript-Block in `pAV_Vergleichsrechner_Rise.html`, insbesondere:

- `calcNeu(...)`
- `calcAlt(...)`
- `spouse(...)`
- `tax(...)`
- `compute(...)`
- Renderlogik für Basis- und Expertenansicht

Die Basisformeln für Hauptperson und Kernvergleich entsprachen den recherchierten Regeln.

### 2. Korrektur im Ehepartner-/Haushaltsmodul

In `spouse(...)` wurde die neue Grundzulage für mittelbar zulageberechtigte Ehegatten korrigiert.

Vorher wurde die neue Partner-Grundzulage aus der eigenen Partnerzahlung berechnet und zusätzlich mit der Hauptzulage skaliert. Das war zu niedrig bzw. methodisch nicht passend.

Korrigierte Logik:

- Voraussetzung: zweiter Vertrag aktiv und Partner zahlt mindestens `120 EUR` pro Jahr.
- Neue Grundzulage des mittelbar Berechtigten richtet sich nach den Beiträgen der unmittelbar berechtigten Hauptperson.
- Sie ist auf `175 EUR` begrenzt.

Umgesetzte Formel:

```js
valid ? Math.min(175, N.g) : 0
```

Die Kinderzulage im Partnervertrag bleibt als Modellvereinfachung abhängig vom Partner-Eigenbeitrag:

```js
(inp.spouseKAb + inp.spouseKVor) * Math.min(sJ, 300)
```

### 3. Deploybare Serverhülle

Da Railway einen Webprozess benötigt, wurde eine minimale Node-Serverhülle ergänzt:

- `package.json`
- `server.js`
- `index.html` als Kopie der Rechnerdatei

`server.js` liefert statische Dateien aus und nutzt den von Railway gesetzten Port:

```js
const port = Number(process.env.PORT) || 3000;
```

Startbefehl:

```bash
npm start
```

## Validierung der Rechenlogik

Die Validierung erfolgte anhand recherchierter Regeln und Beispielrechnungen aus offiziellen bzw. fachnahen Quellen:

- BMF FAQ zur Reform der geförderten privaten Altersvorsorge
- BMAS Riester-Überblick
- Deutsche Rentenversicherung: Riester-Beispielrechnungen
- Verbraucherzentrale Hamburg: öffentliches Beispiel zur neuen Kinderzulage

### Getestete Fälle

Die folgenden Fälle wurden per Node-Skript direkt gegen die im Rechner verwendeten Formeln geprüft.

| Fall | Eingabe | Erwartung | Ergebnis |
|---|---:|---:|---|
| Neue pAV Mindestbeitrag | `120 EUR/Jahr`, keine Kinder | `60 EUR` Grundzulage | bestanden |
| Neue pAV Mutter mit 2 Kindern | `300 EUR/Jahr`, 2 Kinder | `150 EUR + 600 EUR = 750 EUR` | bestanden |
| Neue pAV maximale Grundzulage | `1.800 EUR/Jahr`, keine Kinder | `540 EUR` Grundzulage | bestanden |
| Neue pAV unter Mindestbeitrag | `119 EUR/Jahr` | keine Zulage | bestanden |
| Riester ledig, keine Kinder | `50.000 EUR` Vorjahreseinkommen, `1.825 EUR` Beitrag | voller Anspruch, `175 EUR` | bestanden |
| Riester mit Kindern | `30.000 EUR`, 1 Kind vor 2008, 1 Kind ab 2008, `540 EUR` Beitrag | `660 EUR` Zulage | bestanden |
| Riester anteilige Kürzung | 50 Prozent des Mindesteigenbeitrags | 50 Prozent der Zulage | bestanden |
| Riester ohne unmittelbaren Zugang | Förderberechtigung deaktiviert | `0 EUR` Altsystem | bestanden |

### Ausgeführtes Testskript

Das Testskript wurde als einmaliger Node-Check ausgeführt. Kernfunktionen:

```js
function calcNeu(bJ, kinder, u25) {
  if (bJ < 120) return { valid: false, g: 0, k: 0, b: 0, annual: 0, first: 0 };
  var g = Math.min(
    .5 * Math.min(bJ, 360) +
    .25 * Math.max(0, Math.min(bJ, 1800) - 360),
    540
  );
  var k = kinder * Math.min(bJ, 300);
  var b = u25 ? 200 : 0;
  return { valid: true, g: g, k: k, b: b, annual: g + k, first: g + k + b };
}

function calcAlt(bJ, brutto, kAb, kVor, u25, ok) {
  if (!ok) return { ok: false, g: 0, k: 0, b: 0, annual: 0, first: 0, mEB: 0, q: 0, gekuerzt: false };
  var g0 = 175;
  var k0 = kAb * 300 + kVor * 185;
  var b0 = u25 ? 200 : 0;
  var soll = g0 + k0;
  var basis = Math.min(.04 * brutto, 2100);
  var mEB = Math.max(basis - soll, 60);
  var q = Math.min(bJ >= mEB ? 1 : (mEB > 0 ? bJ / mEB : 1), 1);
  return { ok: true, g: g0 * q, k: k0 * q, b: b0 * q, annual: soll * q, first: (soll + b0) * q, mEB: mEB, q: q, gekuerzt: q < .999 };
}
```

Alle Prüffälle wurden mit `PASS` abgeschlossen.

## Lokaler Funktionstest

Der lokale Start wurde getestet mit:

```bash
npm start
```

In der Sandbox war der Port-Bind zunächst mit `EPERM` blockiert. Außerhalb der Sandbox startete der Server korrekt:

```text
pAV Vergleichsrechner läuft auf Port 3000
```

Danach wurde die Seite per HTTP geprüft:

```bash
curl -sS -I http://127.0.0.1:3000/
```

Ergebnis:

```text
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8
```

Ein Inhaltsabruf lieferte die HTML-Seite mit dem Titel `Förder-Vergleichsrechner`.

## GitHub-Deployment

### Vorbereitung

Das lokale Verzeichnis war zunächst kein Git-Repository. Git wurde initialisiert:

```bash
git init
git branch -M main
```

Der Branch-Schreibzugriff musste wegen Sandbox-Beschränkungen außerhalb der Sandbox ausgeführt werden.

### GitHub-Authentifizierung

Das vorhandene GitHub-CLI-Token war ungültig:

```text
The token in default is invalid.
```

Die GitHub CLI wurde per Device-Login neu authentifiziert:

```bash
gh auth login -h github.com
```

GitHub meldete anschließend:

```text
Logged in as elmarhaus1
```

### Commit

Der initiale Commit:

```bash
git add -A
git commit -m "Add pAV comparison calculator"
```

Ergebnis:

```text
[main (root-commit) c21f4fb] Add pAV comparison calculator
6 files changed, 429 insertions(+)
```

### Repository-Erstellung und Push

Das GitHub-Repository wurde erstellt und der Branch `main` gepusht:

```bash
gh repo create elmarhaus1/pav-vergleichsrechner-rise --public --source=. --remote=origin --push
```

Ergebnis:

```text
https://github.com/elmarhaus1/pav-vergleichsrechner-rise
branch 'main' set up to track 'origin/main'
```

## Railway-Deployment

### Ausgangszustand

Der lokale Ordner war zunächst noch mit einem alten Railway-Projekt verknüpft:

```text
Project: rare-vision
Service: eurep-tool
```

Diese Verknüpfung wurde entfernt:

```bash
railway unlink -y
```

Danach:

```text
No linked project found.
```

### Neues Railway-Projekt

Das neue Projekt wurde angelegt:

```bash
railway init -n pav-vergleichsrechner-rise
```

Der erste Lauf endete mit einem API-Timeout, aber `railway list` zeigte anschließend, dass das Projekt erstellt worden war:

```text
pav-vergleichsrechner-rise
```

Danach wurde der lokale Ordner mit dem Projekt verknüpft:

```bash
railway link -p pav-vergleichsrechner-rise
```

Ergebnis:

```text
Project pav-vergleichsrechner-rise linked successfully
```

### Service-Erstellung

Ein Service wurde angelegt:

```bash
railway add --service pav-vergleichsrechner-rise
```

Status danach:

```text
Project: pav-vergleichsrechner-rise
Environment: production
Service: pav-vergleichsrechner-rise
```

### Hinweis zur GitHub-Integration

Es wurde versucht, den Railway-Service direkt mit dem GitHub-Repository zu verknüpfen:

```bash
railway add --service pav-vergleichsrechner-rise --repo elmarhaus1/pav-vergleichsrechner-rise
```

Railway antwortete:

```text
repo not found
```

Deshalb wurde der auf GitHub gepushte lokale Stand per `railway up` deployed. GitHub enthält denselben Commit und bleibt die Codequelle; Railway ist in diesem Stand aber nicht automatisch über die GitHub-Integration verbunden. Für automatische Deployments bei künftigen Pushes sollte die GitHub-Integration im Railway-Dashboard nachträglich verbunden werden.

### Upload und Build

Deployment:

```bash
railway up --service pav-vergleichsrechner-rise
```

Railway Build-URL wurde ausgegeben. Der Build lief mit Railpack:

```text
Railpack 0.26.0
Detected Node
Using npm package manager
node 20.20.2
npm install
npm run start
found 0 vulnerabilities
```

Deployment-Status:

```bash
railway deployment list --service pav-vergleichsrechner-rise
```

Ergebnis:

```text
48190e6d-3610-4f96-80e9-dea8a2740d14 | SUCCESS | 2026-06-03 14:22:56 +02:00
```

### Domain

Die öffentliche Railway-Domain wurde erzeugt:

```bash
railway domain --service pav-vergleichsrechner-rise
```

Ergebnis:

```text
https://pav-vergleichsrechner-rise-production.up.railway.app
```

### Live-Check

HTTP-Check:

```bash
curl -sS -I https://pav-vergleichsrechner-rise-production.up.railway.app
```

Ergebnis:

```text
HTTP/2 200
content-type: text/html; charset=utf-8
server: railway-hikari
```

Zusätzlich wurde die Live-Seite per `curl` abgerufen; sie enthielt die erwartete Rechner-HTML.

## Besonderheiten und bekannte Anschlussstellen

### GitHub/Railway-Automatisierung

Der aktuelle Railway-Deploy erfolgte per CLI-Upload (`railway up`). Das ist stabil und reproduzierbar, aber nicht dasselbe wie ein automatisches GitHub-Push-Deployment.

Für spätere automatische Deployments:

1. Railway Dashboard öffnen.
2. Projekt `pav-vergleichsrechner-rise` wählen.
3. Service `pav-vergleichsrechner-rise` wählen.
4. GitHub-Repo `elmarhaus1/pav-vergleichsrechner-rise` verbinden.
5. Branch `main` als Deploy-Branch setzen.

### Doppelte HTML-Dateien

Es gibt zwei HTML-Dateien:

- `pAV_Vergleichsrechner_Rise.html`: ursprünglicher benannter Rechnerstand
- `index.html`: Railway-Einstiegsdatei

Beide Dateien enthalten aktuell denselben Inhalt. Bei künftigen Änderungen muss entweder:

- zuerst `pAV_Vergleichsrechner_Rise.html` geändert und anschließend nach `index.html` synchronisiert werden, oder
- nur noch `index.html` als produktive Quelle gepflegt werden.

Empfehlung: `index.html` als deployte Quelle verwenden und `pAV_Vergleichsrechner_Rise.html` als benannte Sicherung behalten, sofern der Name weiterhin wichtig ist.

### Keine verbindliche Beratung

Der Rechner ist ein Modell- und Vergleichstool, kein verbindlicher Steuer- oder Beratungsrechner. Das ist im UI bereits als Hinweis enthalten. Vor allem Expertenmodule sind bewusst vereinfachte Modellrechnungen.

## Wichtige Befehle für spätere Pflege

Lokaler Start:

```bash
npm start
```

Status:

```bash
git status --short --branch
railway status
railway deployment list --service pav-vergleichsrechner-rise
```

Änderungen committen:

```bash
git add -A
git commit -m "Beschreibung der Änderung"
git push
```

Manuelles Railway-Deployment:

```bash
railway up --service pav-vergleichsrechner-rise
```

Live-Check:

```bash
curl -sS -I https://pav-vergleichsrechner-rise-production.up.railway.app
```

Logs:

```bash
railway logs --service pav-vergleichsrechner-rise --lines 200
railway logs --build --service pav-vergleichsrechner-rise --lines 300
```

## Verwendete Quellen

BMF FAQ zur Reform der geförderten privaten Altersvorsorge:

https://www.bundesfinanzministerium.de/Content/DE/FAQ/reform-der-privaten-altersvorsorge.html

BMAS Überblick zur bisherigen Riester-Förderung:

https://bmas.bund.de/DE/Soziales/Rente-und-Altersvorsorge/Zusaetzliche-Altersvorsorge/private-altersvorsorge-staatliche-foerderung.html

Deutsche Rentenversicherung, Broschüre "Altersvorsorge - heute die Zukunft planen":

https://www.deutsche-rentenversicherung.de/SharedDocs/Downloads/DE/Broschueren/national/altersvorsorge_heute_die_zukunft_planen.pdf?__blob=publicationFile&v=5

Verbraucherzentrale Hamburg, neue private Altersvorsorge:

https://www.vzhh.de/themen/finanzen/altersvorsorge-riester-ruerup-betriebsrente/wie-soll-die-neue-private-altersvorsorge-funktionieren

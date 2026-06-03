# Berechnungsgrundlagen: pAV Vergleichsrechner Rise

Stand: 3. Juni 2026

## Inhaltsverzeichnis

1. [Zweck des Rechners](#zweck-des-rechners)
2. [Eingaben und Grundbegriffe](#eingaben-und-grundbegriffe)
3. [Basisvergleich: Riester alt](#basisvergleich-riester-alt)
4. [Basisvergleich: neue geförderte Altersvorsorge ab 2027](#basisvergleich-neue-geförderte-altersvorsorge-ab-2027)
5. [Vergleichslogik und Ergebnisanzeige](#vergleichslogik-und-ergebnisanzeige)
6. [Berufseinsteigerbonus](#berufseinsteigerbonus)
7. [Ehepartner- und Haushaltsmodul](#ehepartner--und-haushaltsmodul)
8. [Steuern und Günstigerprüfung](#steuern-und-günstigerprüfung)
9. [Rendite- und Kostenprojektion](#rendite--und-kostenprojektion)
10. [Bestand und Wechsel](#bestand-und-wechsel)
11. [Auszahlungsmodul](#auszahlungsmodul)
12. [Presets im Rechner](#presets-im-rechner)
13. [Validierungsfälle](#validierungsfälle)
14. [Grenzen der Modellrechnung](#grenzen-der-modellrechnung)
15. [Quellen](#quellen)

## Zweck des Rechners

Der Rechner vergleicht in der Basisansicht die jährliche staatliche Zulage im bisherigen Riester-System mit der neuen geförderten privaten Altersvorsorge ab 2027.

Die Basisansicht beantwortet bewusst nur eine eng definierte Frage:

> Wie hoch ist die laufende staatliche Zulage pro Jahr im Altsystem gegenüber dem neuen System?

Der Rechner ist kein vollständiger Steuer-, Produkt- oder Rentenrechner. Die Vertiefungsmodule ergänzen Modellrechnungen, sind aber ebenfalls bewusst vereinfacht.

## Eingaben und Grundbegriffe

### Monatlicher Eigenbeitrag

UI-Feld:

`Monatlicher Eigenbeitrag`

Im Code:

```js
bM = +$("beitrag").value || 0
bJ = bM * 12
```

Der Monatsbeitrag wird in einen Jahresbeitrag umgerechnet. Dieser Jahresbeitrag ist in beiden Systemen die zentrale Rechengröße.

### Relevantes Vorjahreseinkommen

UI-Feld:

`Relevantes Vorjahreseinkommen`

Im Code:

```js
brutto = moneyVal("brutto")
```

Das Vorjahreseinkommen ist nur für die Riester-Altlogik relevant, weil dort der Mindesteigenbeitrag aus 4 Prozent der relevanten Vorjahres-Bemessungsgrundlage abgeleitet wird.

Für die neue Förderung ab 2027 spielt das Einkommen in der Zulagenlogik des Rechners keine Rolle.

### Kinder

Der Rechner unterscheidet:

- Kinder geboren ab 2008
- Kinder geboren vor 2008

Diese Unterscheidung ist nur im Altsystem relevant:

- ab 2008 geboren: `300 EUR` Kinderzulage pro Jahr
- vor 2008 geboren: `185 EUR` Kinderzulage pro Jahr

Im neuen System wird nicht nach Geburtsjahr unterschieden. Dort rechnet der Rechner je kindergeldberechtigtem Kind mit maximal `300 EUR` Kinderzulage.

### Abschluss vor dem 25. Lebensjahr

UI-Feld:

`Abschluss vor dem 25. Lebensjahr`

Im Code:

```js
u25 = $("u25").checked
```

Aktiviert den einmaligen Berufseinsteigerbonus von `200 EUR`.

### Unmittelbar förderberechtigt im Altsystem

UI-Feld:

`Unmittelbar förderberechtigt (Altsystem)`

Im Code:

```js
ok = $("ok").checked
```

Ist diese Option deaktiviert, setzt der Rechner die Riester-Zulage der Hauptperson auf `0 EUR`. Das bildet Fälle ab, in denen kein eigenständiger Riester-Zugang besteht.

## Basisvergleich: Riester alt

Die Riester-Altlogik wird in `calcAlt(...)` berechnet.

```js
function calcAlt(bJ, brutto, kAb, kVor, u25, ok) {
  if (!ok) return { ok:false, ... };
  var g0 = 175;
  var k0 = kAb * 300 + kVor * 185;
  var b0 = u25 ? 200 : 0;
  var soll = g0 + k0;
  var basis = Math.min(.04 * brutto, 2100);
  var mEB = Math.max(basis - soll, 60);
  var q = Math.min(bJ >= mEB ? 1 : (mEB > 0 ? bJ / mEB : 1), 1);
  return {
    g: g0 * q,
    k: k0 * q,
    b: b0 * q,
    annual: soll * q,
    first: (soll + b0) * q,
    mEB: mEB,
    q: q,
    gekuerzt: q < .999
  };
}
```

### Schritt 1: Zugang prüfen

Wenn `ok === false`, wird keine Riester-Zulage berechnet:

```js
if (!ok) return { ok:false, annual:0, ... }
```

Das ist eine bewusste Vereinfachung für die Hauptperson. Mittelbare Ehegattenfälle werden nur im optionalen Haushaltsmodul modelliert.

### Schritt 2: Volle Zulage bestimmen

Grundzulage:

```js
g0 = 175
```

Kinderzulage:

```js
k0 = kAb * 300 + kVor * 185
```

Volle laufende Zulage ohne Berufseinsteigerbonus:

```js
soll = g0 + k0
```

### Schritt 3: Mindesteigenbeitrag bestimmen

Ausgangspunkt:

```js
basis = Math.min(0.04 * brutto, 2100)
```

Der Rechner nimmt 4 Prozent des relevanten Vorjahreseinkommens, deckelt diesen Wert aber bei `2.100 EUR`.

Dann wird der Zulagenanspruch abgezogen:

```js
mEB = Math.max(basis - soll, 60)
```

Der Sockelbeitrag beträgt mindestens `60 EUR`.

Beispiel:

- Vorjahreseinkommen: `50.000 EUR`
- 4 Prozent: `2.000 EUR`
- Grundzulage: `175 EUR`
- Mindesteigenbeitrag: `2.000 - 175 = 1.825 EUR`

### Schritt 4: Kürzungsquote bestimmen

Wenn der tatsächlich geleistete Jahresbeitrag `bJ` mindestens dem Mindesteigenbeitrag entspricht, beträgt die Quote `1`.

Andernfalls:

```js
q = bJ / mEB
```

Die Quote wird auf maximal `1` begrenzt:

```js
Math.min(..., 1)
```

### Schritt 5: Zulage anteilig kürzen

Grundzulage:

```js
g = 175 * q
```

Kinderzulage:

```js
k = k0 * q
```

Jährliche laufende Zulage:

```js
annual = (175 + Kinderzulagen) * q
```

Berufseinsteigerbonus im ersten Jahr:

```js
first = (soll + b0) * q
```

Der Rechner kürzt den Bonus im Altsystem mit derselben Quote. Das ist konsistent mit der Logik, dass die Zulage bei zu niedrigem Eigenbeitrag anteilig gekürzt wird.

## Basisvergleich: neue geförderte Altersvorsorge ab 2027

Die neue Förderung wird in `calcNeu(...)` berechnet.

```js
function calcNeu(bJ, kinder, u25) {
  if (bJ < 120) return { valid:false, g:0, k:0, b:0, annual:0, first:0 };
  var g = Math.min(
    .5 * Math.min(bJ, 360) +
    .25 * Math.max(0, Math.min(bJ, 1800) - 360),
    540
  );
  var k = kinder * Math.min(bJ, 300);
  var b = u25 ? 200 : 0;
  return { valid:true, g:g, k:k, b:b, annual:g+k, first:g+k+b };
}
```

### Schritt 1: Mindestbeitrag prüfen

Für Grundzulage und Berufseinsteigerbonus setzt der Rechner einen Mindestbeitrag von `120 EUR` pro Jahr voraus:

```js
if (bJ < 120) return { valid:false, annual:0 }
```

### Schritt 2: Grundzulage berechnen

Die Grundzulage ist beitragsproportional.

Für die ersten `360 EUR` Eigenbeitrag:

```js
0.5 * Math.min(bJ, 360)
```

Für weitere Eigenbeiträge bis `1.800 EUR`:

```js
0.25 * Math.max(0, Math.min(bJ, 1800) - 360)
```

Deckel:

```js
Math.min(..., 540)
```

Beispiele:

| Jahresbeitrag | Rechnung | Grundzulage |
|---:|---:|---:|
| `120 EUR` | 50 Prozent von 120 | `60 EUR` |
| `300 EUR` | 50 Prozent von 300 | `150 EUR` |
| `360 EUR` | 50 Prozent von 360 | `180 EUR` |
| `1.800 EUR` | 180 + 25 Prozent von 1.440 | `540 EUR` |

### Schritt 3: Kinderzulage berechnen

Im neuen System:

```js
k = kinder * Math.min(bJ, 300)
```

Das bedeutet:

- je Kind gibt es `1 EUR` Kinderzulage pro `1 EUR` Eigenbeitrag
- maximal `300 EUR` je Kind und Jahr
- keine Unterscheidung nach Geburtsjahr

Beispiel:

- Jahresbeitrag: `300 EUR`
- 2 Kinder
- Grundzulage: `150 EUR`
- Kinderzulage: `2 * 300 = 600 EUR`
- Gesamt: `750 EUR`

### Schritt 4: Berufseinsteigerbonus

```js
b = u25 ? 200 : 0
```

Der Bonus wird als einmalige Zulage im ersten Jahr ausgewiesen, aber nicht in die dauerhafte Jahresdifferenz eingerechnet.

## Vergleichslogik und Ergebnisanzeige

Die zentrale Berechnung erfolgt in `compute()`.

Für die Hauptperson:

```js
A = calcAlt(...)
N = calcNeu(...)
```

Die Basiswerte:

```js
oldAnnual = A.ok ? A.annual : 0
newAnnual = N.valid ? N.annual : 0
diff = newAnnual - oldAnnual
```

### Gewinnerkarte

Wenn `diff > 0`, markiert der Rechner die neue Förderung als vorteilhaft.

Wenn `diff < 0`, markiert er Riester als vorteilhaft.

Wenn kein Riester-Zugang besteht, aber die neue Förderung gültig ist, zeigt der Rechner `Neuer Zugang`.

### Balkendiagramm

Die Balken werden relativ zum größeren Wert skaliert:

```js
m = Math.max(a, n, 300)
```

Dadurch bleiben auch kleine Werte sichtbar, ohne dass die Darstellung bei `0 EUR` unbrauchbar wird.

### Prozentdifferenz

Wenn im Altsystem eine Zulage existiert:

```js
p = Math.round(diff / a * 100)
```

Bei keinem Altsystem-Zugang wird kein Prozentwert gegen `0` gebildet.

## Berufseinsteigerbonus

Der Berufseinsteigerbonus wird in beiden Systemen als einmaliger Bonus von `200 EUR` abgebildet.

Wichtig:

- Er wird in den Ergebnisdetails angezeigt.
- Er wird in `first` eingerechnet.
- Er wird nicht in `annual` eingerechnet.
- Der Jahresvergleich basiert auf dauerhaften Zulagen, nicht auf einem einmaligen Erstjahreseffekt.

UI-Hinweis:

> Im ersten Jahr inklusive Bonus: ... Für die Jahresdifferenz wird der Bonus nicht dauerhaft fortgeschrieben.

## Ehepartner- und Haushaltsmodul

Das Ehepartner-/Haushaltsmodul ist optional und wird nur in der Expertenansicht aktiv.

Aktivierungsbedingungen:

```js
inp.modSpouse && $("spouseStatus").value === "indirect"
```

### Kinderzuordnung

Der Nutzer kann wählen, ob Kinder bei der Hauptperson oder beim zweiten Partner gezählt werden.

Wenn Kinder dem Partner zugeordnet werden:

```js
mainKAb = 0
mainKVor = 0
spouseKAb = state.kAb
spouseKVor = state.kVor
```

Wenn Kinder der Hauptperson zugeordnet bleiben:

```js
mainKAb = state.kAb
mainKVor = state.kVor
spouseKAb = 0
spouseKVor = 0
```

### Altsystem im Partnervertrag

Im Altsystem erhält der Partner im Modul eine Zulage, wenn:

- Hauptperson unmittelbar förderberechtigt ist,
- Partner mindestens `60 EUR` pro Jahr einzahlt.

Die Quote wird bei aktivem Partnervertrag als Haushaltsquote berechnet. Dafür werden die Zulagen der Hauptperson, die Partner-Grundzulage und die zugeordneten Kinderzulagen gemeinsam berücksichtigt.

```js
basis = Math.min(0.04 * brutto, 2100)
mEB = Math.max(basis - (175 + 175 + alleKinderzulagenAlt), 60)
oldQ = Math.min(bJ >= mEB ? 1 : bJ / mEB, 1)
```

Damit folgt das Modul der Riester-Logik für unmittelbar und mittelbar berechtigte Ehegatten: Für die volle Haushaltszulage kommt es auf die Beiträge der unmittelbar begünstigten Person an; der mittelbar berechtigte Partner muss zusätzlich den Sockelbeitrag leisten.

Partner-Zulage im Altsystem:

```js
oldAnnual = (175 + spouseKinderAlt) * oldQ
```

Hauptpersonen-Zulage im Haushaltsmodul:

```js
oldMainAnnual = (175 + mainKinderAlt) * oldQ
```

### Neues System im Partnervertrag

Im neuen System setzt der Rechner für den mittelbar berechtigten Partner mindestens `120 EUR` Eigenbeitrag pro Jahr voraus. Außerdem muss die Hauptperson im Modell selbst einen gültigen geförderten Beitrag leisten, weil die Zulagenhöhe der mittelbar berechtigten Person von deren geförderten Beiträgen abgeleitet wird.

```js
valid = sJ >= 120 && N.valid
```

Die neue Grundzulage:

```js
valid ? Math.min(175, N.g) : 0
```

Diese Logik wurde nachträglich korrigiert. Sie folgt der BMF-Aussage, dass sich die Zulagenhöhe mittelbar Berechtigter nach den Beitragszahlungen der unmittelbar berechtigten Person richtet, aber maximal `175 EUR` beträgt.

Kinderzulage im Partnervertrag:

```js
(spouseKAb + spouseKVor) * Math.min(bJ, 300)
```

Auch die Kinderzulage eines mittelbar zulageberechtigten Ehegatten wird im Modell anhand der Beiträge der unmittelbar förderberechtigten Hauptperson berechnet. Das folgt der BMF-Entwurfsformulierung, dass bei Kinderzulagen eines mittelbar zulageberechtigten Ehegatten die geförderten Altersvorsorgebeiträge des anderen Ehegatten zu Grunde zu legen sind.

Das Modul bleibt trotzdem eine Modellvereinfachung, weil echte Kinderzuordnung, Vertragsinhaberschaft, Bestandsschutz und Förderberechtigung im Einzelfall geprüft werden müssen.

## Steuern und Günstigerprüfung

Das Steuermodul ist eine Näherung, keine Einkommensteuerberechnung.

Funktion:

```js
function tax(aid, own, maxS, rate) {
  var S = Math.min(maxS, own + aid);
  var tb = S * rate;
  return { S:S, taxBenefit:tb, add:Math.max(0, tb - aid) };
}
```

Begriffe:

- `aid`: Zulage
- `own`: Eigenbeitrag
- `maxS`: maximal angesetzte Sonderausgabenbasis
- `rate`: angenommener Grenzsteuersatz
- `S`: angesetzte Basis
- `taxBenefit`: rechnerische Steuerwirkung
- `add`: zusätzliche Erstattung über die Zulage hinaus

### Altsystem

```js
tOld = tax(oldHouse, oldOwn, 2100, rate)
```

Der Rechner nutzt `2.100 EUR` als Höchstbetrag.

### Neues System

```js
tNew = tax(newHouse, newOwn, 1800 + newHouse, rate)
```

Der Rechner setzt als vereinfachte Basis `1.800 EUR` Eigenbeitrag zuzüglich Zulage an.

### Warum nur Näherung?

Die echte Günstigerprüfung ist eine Einkommensteuerberechnung. Sie hängt u. a. ab von:

- zu versteuerndem Einkommen,
- Familienstand,
- weiteren Sonderausgaben,
- Solidaritätszuschlag,
- Kirchensteuer,
- Tarifverlauf,
- konkreter Veranlagung.

Der Rechner nutzt deshalb nur einen frei wählbaren Grenzsteuersatz und weist die Vereinfachung im UI aus.

## Rendite- und Kostenprojektion

Die Projektion ist eine Kapitalmodellrechnung.

Zentrale Funktion:

```js
function fv(pmt, rate, n) {
  if (n <= 0) return 0;
  if (Math.abs(rate) < 1e-7) return pmt * n;
  return pmt * ((Math.pow(1 + rate, n) - 1) / rate);
}
```

### Eingaben

- Alter heute
- Rentenbeginn alt
- Rentenbeginn neu
- Rendite vor Kosten alt
- Effektivkosten alt
- Rendite vor Kosten neu
- Effektivkosten neu

### Netto-Rendite

```js
rOld = (retOld - costOld) / 100
rNew = (retNew - costNew) / 100
```

### Laufzeit

```js
nOld = retAgeOld - age
nNew = retAgeNew - age
```

Die Laufzeit wird auf mindestens `0` begrenzt.

### Jährlicher Zufluss

Alt:

```js
oldOwn + oldHouse + optionalSteuererstattung
```

Neu:

```js
newOwn + newHouse + optionalSteuererstattung
```

Wenn das Steuermodul aktiv ist und `In Projektion reinvestieren` gewählt wurde, wird die zusätzliche Steuererstattung in die Projektion eingerechnet.

## Bestand und Wechsel

Das Modul modelliert:

- aktuelles Riester-Guthaben,
- Garantiewert,
- Wechselkosten,
- Fortführung im Altsystem,
- Übertrag ins neue Modell.

### Altvertrag fortführen

```js
oldWithStock = stock * Math.pow(1 + rOld, nOld) + fvOld
```

### Übertrag ins neue Modell

```js
transferWithStock = Math.max(0, stock - switchCost) * Math.pow(1 + rNew, nNew) + fvNew
```

### Garantiewert

Der Garantiewert wird nicht mathematisch in die Entscheidung eingerechnet. Er wird als Warnhinweis angezeigt:

> Ein Wechsel kann Garantien verändern oder entfallen lassen.

Das ist bewusst so, weil Garantiebedingungen produktabhängig sind und nicht pauschal modelliert werden können.

## Auszahlungsmodul

Das Auszahlungsmodul ist stark vereinfacht.

Eingaben:

- Steuersatz im Alter
- Betrachtungsalter, mindestens `85`
- Darstellung: monatliche Modellrate oder kumulierte Netto-Zahlungen bis zum Betrachtungsalter
- Alt / Riester Auszahlung: lebenslanges 85er-Modell
- Neu / ab 2027 Auszahlung: Auszahlplan bis 85, Auszahlplan bis Betrachtungsalter oder lebenslange Leibrente

### Kapitalbasis

Wenn das Bestandsmodul aktiv ist:

```js
gOld = oldWithStock
gNew = transferWithStock
```

Sonst:

```js
gOld = fvOld
gNew = fvNew
```

### Netto nach Steuer

```js
nOld = gOld * (1 - taxRetire)
nNew = gNew * (1 - taxRetire)
```

### Alt / Riester

Das Altsystem wird im Modul als lebenslange Auszahlung modelliert. Weil der Rechner keine echten Rentenfaktoren berechnet, verwendet er eine vereinfachte 85er Modellrate:

```js
oldMonthly = nOld / ((85 - retAgeOld) * 12)
```

Für die Darstellung `Netto-Zahlungen bis Alter` läuft diese Modellrate bis zum gewählten Betrachtungsalter weiter:

```js
payEndAge = Math.max(85, payEndAge)
oldCum = oldMonthly * Math.max(monthsTo85, monthsToView)
```

Dadurch wird nie ein Betrachtungsalter unter 85 gerechnet. Der ausgewiesene kumulierte Altwert steigt erst, wenn das Betrachtungsalter über 85 liegt. Das soll den Langlebigkeitseffekt einer lebenslangen Zahlung sichtbar machen. Es ist aber keine echte versicherungsmathematische Leibrentenberechnung.

### Neu / ab 2027

Für das neue System gibt es drei auswählbare Modellvarianten.

#### Auszahlplan bis 85

Die Modellrate wird bis Alter 85 berechnet:

```js
newMonthly = nNew / ((85 - retAgeNew) * 12)
```

Die kumulierten Zahlungen steigen nur bis Alter 85. Danach bleibt der Wert konstant:

```js
newCum = nNew
```

Diese Variante bildet den befristeten Auszahlungsplan bis zum vollendeten 85. Lebensjahr ab.

#### Auszahlplan bis Betrachtungsalter

Das Kapital wird über den gewählten Betrachtungszeitraum verteilt:

```js
newMonthly = nNew / ((payEndAge - retAgeNew) * 12)
newCum = nNew
```

Diese Variante bildet einen längeren Auszahlungsplan ab. Weil das Betrachtungsalter mindestens 85 ist, wird diese Option nie auf einen kürzeren Auszahlungsplan unter 85 verkürzt.

#### Lebenslange Leibrente

Die Leibrentenoption wird im Rechner analog zum Altsystem als 85er Modellrate dargestellt:

```js
newMonthly = nNew / ((85 - retAgeNew) * 12)
newCum = newMonthly * ((payEndAge - retAgeNew) * 12)
```

### Nicht enthalten

Nicht modelliert werden:

- Rentenfaktoren,
- biometrische Verrentung,
- Garantierenten,
- Kapitalwahlrechte und 30-Prozent-Teilkapitalauszahlung,
- Rentengarantiezeiten,
- Kranken- und Pflegeversicherungsbeiträge,
- reale Steuerprogression im Alter.

## Presets im Rechner

Der Rechner enthält vier Beispielprofile:

```js
markus: {
  bM: 150,
  brutto: 60000,
  kAb: 1,
  kVor: 0,
  u25: false,
  ok: false,
  age: 38,
  spouse: 0
}
```

Markus modelliert eine selbstständige Person ohne Riester-Zugang.

```js
silke: {
  bM: 100,
  brutto: 48000,
  kAb: 2,
  kVor: 0,
  u25: false,
  ok: true,
  age: 43,
  spouse: 0
}
```

Silke modelliert einen aktiven Riester-Bestand mit zwei Kindern.

```js
leon: {
  bM: 150,
  brutto: 30000,
  kAb: 0,
  kVor: 0,
  u25: true,
  ok: true,
  age: 24,
  spouse: 0
}
```

Leon modelliert einen Berufseinsteiger mit Bonus.

```js
gutverdiener: {
  bM: 250,
  brutto: 95000,
  kAb: 1,
  kVor: 1,
  u25: false,
  ok: true,
  age: 52,
  spouse: 0
}
```

Das Gutverdiener-Profil modelliert hohes Einkommen mit zwei Kindern verschiedener Geburtsjahrgänge.

## Validierungsfälle

### Neue Förderung: Mindestbeitrag

Eingabe:

- Jahresbeitrag `120 EUR`
- keine Kinder

Rechnung:

- Grundzulage: `50 % * 120 = 60 EUR`
- Kinderzulage: `0 EUR`
- Gesamt: `60 EUR`

### Neue Förderung: Mutter mit zwei Kindern

Eingabe:

- Jahresbeitrag `300 EUR`
- zwei Kinder

Rechnung:

- Grundzulage: `50 % * 300 = 150 EUR`
- Kinderzulage: `2 * 300 = 600 EUR`
- Gesamt: `750 EUR`

### Neue Förderung: maximale Grundzulage

Eingabe:

- Jahresbeitrag `1.800 EUR`
- keine Kinder

Rechnung:

- erste `360 EUR`: `180 EUR`
- weitere `1.440 EUR`: `360 EUR`
- Gesamt: `540 EUR`

### Riester: ledig ohne Kinder

Eingabe:

- Vorjahreseinkommen `50.000 EUR`
- keine Kinder
- Jahresbeitrag `1.825 EUR`

Rechnung:

- 4 Prozent von `50.000 EUR`: `2.000 EUR`
- abzüglich Grundzulage `175 EUR`
- Mindesteigenbeitrag `1.825 EUR`
- volle Zulage `175 EUR`

### Riester: anteilige Kürzung

Eingabe:

- erforderlicher Mindesteigenbeitrag `1.825 EUR`
- tatsächlicher Beitrag `912,50 EUR`

Rechnung:

- Quote: `912,50 / 1.825 = 0,5`
- Grundzulage: `175 * 0,5 = 87,50 EUR`

## Grenzen der Modellrechnung

Der Rechner ist bewusst pragmatisch und verständlich gehalten. Daraus ergeben sich Grenzen:

1. Die Basisansicht vergleicht Zulagen, nicht endgültige Netto-Renditen.
2. Die Steuerberechnung ist keine echte Einkommensteuerveranlagung.
3. Die Expertenmodule sind Szenario- und Sensitivitätsrechnungen.
4. Produktkosten, Garantien, Anbieterbedingungen und Vertragsdetails können stark abweichen.
5. Ehepartner- und Kinderzuordnung ist vereinfacht.
6. Die neue pAV-Regelung kann durch spätere Verwaltungspraxis, Anbieterumsetzung oder gesetzliche Anpassungen präzisiert werden.
7. Förderberechtigung wird im Rechner nur vereinfacht als Schalter abgebildet.

## Quellen

BMF FAQ zur Reform der geförderten privaten Altersvorsorge:

https://www.bundesfinanzministerium.de/Content/DE/FAQ/reform-der-privaten-altersvorsorge.html

BMAS Überblick zur bisherigen Riester-Förderung:

https://bmas.bund.de/DE/Soziales/Rente-und-Altersvorsorge/Zusaetzliche-Altersvorsorge/private-altersvorsorge-staatliche-foerderung.html

Deutsche Rentenversicherung, Broschüre "Altersvorsorge - heute die Zukunft planen":

https://www.deutsche-rentenversicherung.de/SharedDocs/Downloads/DE/Broschueren/national/altersvorsorge_heute_die_zukunft_planen.pdf?__blob=publicationFile&v=5

Verbraucherzentrale Hamburg, Beispiel zur neuen privaten Altersvorsorge:

https://www.vzhh.de/themen/finanzen/altersvorsorge-riester-ruerup-betriebsrente/wie-soll-die-neue-private-altersvorsorge-funktionieren

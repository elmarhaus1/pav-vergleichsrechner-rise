# Zusatzmodule: Plausibilitätsprüfung

Stand: 3. Juni 2026

## Kurzfazit

Die Zusatzmodule sind als Modell- und Szenariorechnung plausibel. Sie sollten aber nicht als verbindliche Vertrags-, Steuer- oder Auszahlungsberechnung verstanden werden.

Eine fachliche Korrektur wurde im Modul `Ehepartner / Haushalt` umgesetzt:

- Im neuen System richtet sich die Kinderzulage eines mittelbar zulageberechtigten Ehegatten nach den Beiträgen der unmittelbar förderberechtigten Hauptperson, nicht nach dem Partnerbeitrag.
- Im alten Riester-Haushaltsfall wird bei aktivem Partnervertrag eine Haushaltsquote verwendet, die Hauptperson, Partner-Grundzulage und Kinderzulagen gemeinsam berücksichtigt.

## Modulbewertung

| Modul | Bewertung | Begründung |
|---|---|---|
| Ehepartner / Haushalt | plausibel nach Korrektur | Mittelbare Berechtigung, Sockelbeiträge und Kinderzuordnung werden als Haushaltsmodell abgebildet. Echte Vertrags- und Bestandsschutzfragen bleiben Einzelfallprüfung. |
| Steuern / Günstigerprüfung | plausibel als Näherung | Rechnet Sonderausgabenbasis mal Grenzsteuersatz minus Zulage. Keine echte Einkommensteuerberechnung. |
| Rendite & Kosten | plausibel als Kapitalprojektion | Rechnet jährliche Zuflüsse mit Netto-Rendite aus Rendite minus Kosten. Annahme: jährliche Einzahlung am Periodenende. |
| Bestand & Wechsel | plausibel als Kapitalpfadvergleich | Vergleicht Altvertrag fortführen, Neuansparen ohne Übertrag und Übertrag des Bestands abzüglich Wechselkosten. Garantien werden bewusst nur als Warnhinweis gezeigt. |
| Auszahlung | plausibel als grobes Netto-Modell nach Anpassung | Unterscheidet Alt/Riester als lebenslanges 85er-Modell und Neu als Auszahlplan bis 85, längeren Auszahlplan oder Leibrentenmodell. Keine echten Rentenfaktoren oder Produktdetails. |

## Getestete technische Fälle

Die folgenden Fälle wurden per Node-Skript gegen die verwendeten Formeln geprüft:

- Ehepartner alt: Haushaltsquote bei Hauptperson `48.000 EUR` Einkommen, zwei Kindern beim mittelbaren Partner und `1.000 EUR` Hauptbeitrag ergibt volle Haushaltszulage.
- Ehepartner neu: Partner zahlt `120 EUR`, Kinder beim Partner, Hauptperson zahlt `1.000 EUR`; Kinderzulage wird anhand des Hauptbeitrags berechnet.
- Ehepartner neu: Partner zahlt `120 EUR`, Hauptperson liegt unter Mindestbeitrag; im Modell keine abgeleitete neue Partnerzulage.
- Steuer: `1.200 EUR` Eigenbeitrag plus `175 EUR` Zulage bei `35 %` Grenzsteuersatz ergibt `306,25 EUR` zusätzliche Steuerwirkung.
- Rendite: `1.000 EUR` jährlicher Zufluss, `5 %`, drei Jahre ergibt `3.152,50 EUR`.
- Auszahlung: `120.000 EUR` Kapital, `25 %` Steuer, 85er Modellrate ab 65 ergibt `375 EUR` netto pro Monat; ein manuell eingegebenes Betrachtungsalter unter 85 wird auf 85 korrigiert. Bei Betrachtungsalter 90 steigt die kumulierte Alt-/Leibrentenmodellzahlung weiter, während der neue Auszahlplan bis 85 im Modell bei der 85er-Summe stehen bleibt.

## Grenzen

Die Module sind bewusst transparent und grob gehalten. Nicht abgebildet werden unter anderem:

- echte Einkommensteuertarife,
- Kirchensteuer, Solidaritätszuschlag und Veranlagungsdetails,
- konkrete Produktkosten und Kostenverläufe,
- Garantien, Rentenfaktoren, Schlussüberschüsse,
- Storno-/Übertragungsvorgaben einzelner Anbieter,
- lebenslange Verrentung und biometrische Effekte,
- schädliche Verwendung oder förderrechtliche Einzelfälle.

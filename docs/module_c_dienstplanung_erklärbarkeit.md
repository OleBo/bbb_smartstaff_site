## Modul C – CP-SAT-Dienstplanung & Erklärbarkeit

Modul C erzeugt aus Personalbedarf und Regelwerk einen konkreten Dienstplan. Die zentrale Implementierung ist `scheduler.py`, die Erklärungskomponente `explainability.py`.

Google OR-Tools CP-SAT entscheidet dabei, welcher Mitarbeitende für welche Schicht, Rolle und Regionalgruppe eingesetzt wird.

---

## 1. Entscheidungsvariable

Die Hauptvariable lautet:

```text
x(e, b, s, r) ∈ {0,1}
```

Dabei bedeutet:

- `e`: Mitarbeitende/r,
- `b`: Bad,
- `s`: Schicht,
- `r`: Rolle.

Sie ist 1, wenn Mitarbeitende `e` Schicht `s` am Bad `b` in Rolle `r` übernimmt.

Zusätzlich gibt es:

```text
y(e, region, datum) ∈ {0,1}
```

für die regionale Badleitungs-Rufbereitschaft.

Die Variablen werden für qualifizierte, aktive und nicht gesperrte Mitarbeitende angelegt. Unzulässige Rollen werden gar nicht erst als Variable erzeugt.

---

## 2. Qualifikationskaskade

Eine Zuteilung ist nur zulässig, wenn Qualifikation und Beschäftigungsverhältnis zusammenpassen:

| Rolle | Qualifikation | Zulässige Kräfte |
|---|---|---|
| Badleitung | Management | BBB |
| Fachkraft | Fachkraft | BBB |
| Rettungsschwimmer | Rettungsschwimmer | BBB oder Leiharbeit |
| Kassenkraft | Kassenschulung | BBB oder Leiharbeit |
| Sicherheitskraft | Sicherheitsqualifikation | ausschließlich extern |

Die Zuordnung ist in `employee_can_fill_role` implementiert.

BBB-Mitarbeitende können zusätzlich über eine Qualifikationskaskade in eine andere qualifizierte Rolle eingesetzt werden:

```text
Management
  → Fachkraft
  → Rettungsschwimmer
  → Kassenkraft
```

Dies erlaubt flexible Vertretung und reduziert teure Fremdpersonal-Einsätze. Die erklärende Ausgabe kennzeichnet solche Fälle ausdrücklich als Qualifikationskaskade.

---

## 3. Harte Arbeitszeitregeln

Die wichtigsten Hard-Constraints sind:

### Nicht gleichzeitig am selben Tag

Jede Person kann maximal eine Schicht pro Tag übernehmen.

### 11-Stunden-Ruhezeit

Für aufeinanderfolgende Tage darf die nächste Schicht erst beginnen, wenn mindestens 11 Stunden Ruhezeit nach Schichtende vergangen sind:

```text
Schichtbeginn(nächster Tag) - Schichtende(Vortag) >= 11h
```

Die Prüfung erfolgt intern als Konfliktclique: Ein Teil von Konfliktschichten darf nicht gemeinsam einer Person zugewiesen werden.

### Tageshöchstarbeitszeit

Die Nettoarbeitszeit darf den konfigurierten Tageshöchstwert von 10 Stunden nicht überschreiten.

### Schichtspanne

Eine Schicht darf die konfigurierte maximale Schichtspanne von 12 Stunden nicht überschreiten.

### ISO-Wochenhöchstzeit

Die Wochenarbeit darf 48 Stunden nicht überschreiten. Diese Grenze wird über die jeweilige ISO-Kalenderwoche geprüft und über Rolling-Chunks hinweg fortgeschrieben.

### Arbeitszeitkonten

Für jedes interne BBB-Mitglied wird das Soll-Ist-Verhältnis berücksichtigt:

```text
Sollstunden = Vertragliche Wochenstunden × Planungsfaktor
Saldo = Iststunden - Sollstunden
```

Interne Verträge liegen typischerweise zwischen 16 und 39 Wochenstunden:

- 16 Stunden,
- 20 Stunden,
- 24 Stunden,
- 30 Stunden,
- 35 Stunden,
- 39 Stunden.

Das Arbeitszeitkonto wird als Teil der gewichteten Zielfunktion ausgeglichen.

---

## 4. Sperrfrist vom 15. des Vormonats

Die Funktion `is_past_publication_cutoff` prüft die Veröffentlichungssperre.

Für einen Planungsmonat gilt:

- vor dem 15. des Vormonats: Entwurf,
- am oder nach dem 15. des Vormonats: veröffentlichter Plan.

Am 15. Juni 2026 wird beispielsweise der Juli-Plan verbindlich.

Der Solver erhält nach Veröffentlichung eine separate Sperrenkennung. Zuteilungsänderungen erhalten dann ein sehr hohes Gewicht $\delta$, sodass der veröffentlichte Plan möglichst stabil bleibt.

---

## 5. Pausen

Für jede Schicht werden gesetzliche Pausen berechnet:

- bis 6 Stunden: keine gesetzliche Zusatzpause,
- über 6 Stunden: 30 Minuten,
- über 9 Stunden: 45 Minuten.

Die Modul-B-Anforderung stellt bereits Pausenreserve bereit. Modul C verteilt die tatsächlichen Pausen zeitlich gestaffelt innerhalb der Schicht.

Die Pausenstartzeit wird in der mittleren Schichthälfte verteilt, sodass mehrere Personen derselben Rolle nicht gleichzeitig pausieren.

---

## 6. Zielvariable

Der Solver minimiert eine gewichtete Summe:

$$
Z =
\alpha E
+ \beta B
+ \gamma P
+ \delta V
+ \epsilon W
+ 5{.}000{.}000 \cdot S
$$

Dabei gilt:

| Gewicht | Bedeutung |
|---|---|
| $\alpha$ | Kosten externen/temporären Personals |
| $\beta$ | Abweichung vom individuellen Arbeitszeitkonto |
| $\gamma$ | Verletzung gewünschter Schichtpräferenzen |
| $\delta$ | Änderung gegenüber veröffentlichten Zuteilungen |
| $\epsilon$ | Ungleichheit beziehungsweise Häufung von Wochenenddiensten |
| $S$ | nicht gedeckte Personalanforderung |

Die Fremdpersonal-, Stundenkonto-, Präferenz- und Veröffentlichungswerte sind in der Zielauswertung als separate Komponenten dokumentiert.

Nicht gedeckter Personalbedarf erhält eine extrem hohe Strafe, damit harter Personalbedarf nur im Ausnahmefall offenbleibt.

---

## 7. Rolling Optimization

Für längere Zeiträume wird das Modell in sieben Tage umfassende Fenster aufgeteilt:

- jede Region wird separat optimiert,
- ISO-Wochenstunden werden in Folgewindows übernommen,
- Arbeitszeitkonten werden fortgeschrieben,
- Wochenenddienste werden fortgeschrieben,
- die Ruhezeit wird über Fenstergrenzen hinweg geprüft,
- nach dem Monatsende werden die Summen erneut ausgewertet.

Im schnellen Monatsmodus werden einzelne Tage statt sieben Tage verarbeitet. Das reduziert Laufzeit bei größeren Netzen.

---

## 8. Zuteilungs-Erklärungen

Die Erklärungsengine beantwortet:

1. Warum wurde eine Person zugeteilt?
2. Warum durfte eine Person nicht eingesetzt werden?
3. Warum wurde Fremdpersonal angefordert?

Die Zuteilungsbegründung nennt typischerweise:

- erfüllte Qualifikation,
- korrekten Beschäftigungstyp,
- passende Regionalgruppe,
- eingehaltene 11-Stunden-Ruhezeit,
- eingeplante Pause,
- Arbeitszeitkonto-Saldo,
- Kostenvorteil gegenüber Fremdpersonal,
- Qualifikationskaskade,
- Schichtpräferenz oder deren bewusste Übersteuerung.

Implementiert durch `explain_assignment`.

---

## 9. Ablehnungs-Erklärungen

Für eine mögliche Zuteilung prüft die `Explainability-Engine` exakt:

- Abwesenheit oder Sperrtermin,
- deaktivierten Mitarbeitendenstatus,
- Regionalgruppen-Konflikt,
- fehlende Qualifikation,
- falschen Beschäftigungstyp,
- unterschrittene externe Vorlaufzeit,
- Doppelbelegung,
- weniger als 11 Stunden Ruhezeit,
- Überschreitung der Wochenhöchstarbeitszeit,
- Überschreitung des Arbeitszeitkontos beziehungsweise Budget-Solls.

Die Ausgabe unterscheidet harte Regelverletzungen von weichen Optimierungsabwägungen:

```text
Nicht einsetzbar: Ruhezeitverletzung (§ 5 ArbZG)
```

oder:

```text
Rechtlich einsetzbar, aber Optimierungsabwägung:
Arbeitszeitkonto, Kosten oder Schichtpräferenz
```

---

## 10. Fremdpersonal-Erklärungen

Sicherheitskräfte werden grundsätzlich extern eingeplant. Die Erklärung nennt hierbei die konfigurierte Vorlaufzeit.

Für temporäre Rettungs- und Kassenkräfte zählt die Engine:

- qualifizierte interne BBB-Kräfte,
- bereits am selben Tag eingeteilte Kräfte,
- abwesende Kräfte,
- durch Ruhezeit gesperrte Kräfte,
- durch Wochenhöchstzeit gesperrte Kräfte,
- verfügbare aber objektiv ungünstigere Alternativen.

Das ist in `explain_external_assignments` umgesetzt.

---

## 11. Verifizierter Sollzustand

Die Scheduler-Tests prüfen unter anderem:

- 0 Personalengpässe für Wochen- und Monatspläne,
- Doppelbelegung eines Mitarbeitenden am gleichen Tag,
- Qualifikation und Regionalzuordnung,
- 11-Stunden-Ruhezeit,
- Pausenfenster,
- stabile Pläne nach Veröffentlichung,
- 16–39 Stunden Arbeitsverträge,
- deutsche Zuteilungs-, Ablehnungs- und Fremdpersonalbegründungen.

Das Zielbild lautet daher:

- alle harten Arbeitszeit- und Qualifikationsregeln eingehalten,
- keine unkontrollierte Personalunterdeckung,
- veröffentlichte Dienstpläne stabil,
- jede Zuteilung und Ablehnung präzise begründbar.
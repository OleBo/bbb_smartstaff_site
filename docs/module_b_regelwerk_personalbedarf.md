## Modul B – Regelwerk & Personalbedarf

Modul B übersetzt Besucherprognosen in eine konkrete, prüfbare Personalplanung. Die zentrale Implementierung liegt in `engine.py` und `calculator.py`.

### Ergebnis pro Pool und Tag

Für jedes Bad werden für P50, P80 oder P95 berechnet:

- erforderliche Kassenkräfte,
- Rettungsschwimmer,
- Fachkräfte,
- Sicherungskräfte,
- konkrete Schichtfenster,
- gesetzliche oder operative Pausenreserve,
- Begründungen für jede Personalanforderung.

Regional kommen zusätzlich Badleitungen in Rufbereitschaft hinzu.

---

## 1. Versioniertes Regelwerk

`StaffingRuleConfig` ist die konfigurierbare Gesamtkonfiguration. Sie enthält unter anderem:

- Mindestbesetzungen,
- Besucher-Schwellenwerte,
- ArbZG-Arbeitszeitparameter,
- TVöD-/Personalparameter,
- Vorlaufzeiten,
- Schichtfenster,
- Optimierungsgewichte.

Neue Regelstände werden als `RuleVersion` gespeichert und enthalten:

- Versionsnummer,
- Gültigkeitsdatum,
- Ersteller,
- Änderungstext,
- Vorgängerversion,
- vollständige Konfiguration.

Der `RuleEngineRepository` verwaltet diese Fassungen als unveränderliche, append-only Historie.

| Version | Bedeutung |
|---|---|
| `v1.0.0` | Initiales Standardregelwerk |
| `v1.1.0` | Neue Schwellenwerte oder Vorlaufzeiten |
| `v1.2.0` | Weitere Änderung auf `v1.1.0` |

Für einen Berechnungstag wird automatisch die zuletzt gültige Fassung gewählt. Eine bestehende Version kann nicht nachträglich verändert werden.

Die wichtigsten ArbZG-Einstellungen sind:

- mindestens 11 Stunden Ruhezeit zwischen Schichten,
- maximal 10 Arbeitsstunden pro Tag,
- maximal 12 Stunden Schichtspanne,
- maximal 48 Wochenstunden,
- mindestens 16 Wochenstunden für Teilzeit,
- 30 Minuten Pause ab 6 Stunden,
- 45 Minuten Pause ab 9 Stunden.

TVöD-konkrete Tarifdetails werden hier nicht vollständig abgebildet. Die Modellparameter repräsentieren tarifnahes Personal- und Arbeitszeitmanagement, etwa Teilzeitgrenzen, Monatsstunden und Veröffentlichungstermine.

---

## 2. Mindestbesetzung

Für jedes geöffnete und nicht geschlossene Bad gelten standardmäßig:

| Rolle | Mindestanforderung |
|---|---:|
| Kasse | 1 |
| Rettungsschwimmer | 2 |
| Fachkraft | 1 |
| Sicherheit | variabel |
| Badleitung | regional in Rufbereitschaft |

Die `Harte-Mindestbesetzung` wird bei der Berechnung nie unterschritten.

Zusätzlich skaliert das Regelwerk dynamisch:

- **Rettungsschwimmer:**  
  bis 300 Besucher 2, bis 600 Besucher 3, bis 1.000 Besucher 4, bis 1.500 Besucher 5, darüber 6.

- **Fachkräfte:**  
  mindestens 1; ab mehr als 1.100 gleichzeitigen Besuchern 2.

- **Kassenkräfte:**  
  1 pro 450 gleichzeitige Besucher, begrenzt auf maximal 4 Kassenkräfte.

- **Sicherheitsdienst:**  
  abhängig von der Risikostufe des Bades.

Die Besucherzahl wird stundenweise aus P50, P80 oder P95 skaliert. P80 ist der Standard.

---

## 3. Die drei Schichtmodelle

Die Schichtmodell-Typen sind in `domain/models.py` definiert.

### `single`

Eine zusammenhängende Tagschicht.

Standardfenster:

```text
08:00–20:00
```

Bei Öffnungszeiten unter 9 Stunden wird das Fenster auf die tatsächliche Öffnungszeit angepasst.

### `two_shift`

Zwei sich nicht überlappende Schichten:

```text
Früh: 08:00–14:00
Spät: 14:00–20:00
```

### `two_shift_middle`

Drei Schichten zur Abdeckung der Mittags- und Nachmittagsspitze:

```text
Früh:  08:00–14:00
Mitte: 11:00–17:00
Spät:  14:00–20:00
```

Die Mittelschicht wird bei der `TWO_SHIFT_MIDDLE-Berechnung` sowohl für Besucherzusatzbedarf als auch für Pausenreserve berücksichtigt.

Die tatsächlichen Schichtzeiten werden zudem dynamisch aus der Öffnungszeit des Bades abgeleitet. Ein Bad mit verkürzten Öffnungszeiten erhält beispielsweise keine Schichtfenster außerhalb des Betriebs.

---

## 4. Pausenreserve

Eine Arbeitszeitspanne von:

- maximal 6 Stunden benötigt keine separate gesetzliche Pause,
- mehr als 6 Stunden benötigt 30 Minuten Pause,
- mehr als 9 Stunden benötigt 45 Minuten Pause.

Die Personalberechnung berücksichtigt eine Pause immer als aktive Personalabdeckung:

- **Schichtüberlappung:** Mitarbeitende der Nachbarschicht übernehmen den Betrieb.
- **Pausenreserve:** eine zusätzliche Person wird eingeplant.
- **Gestaffelte Pause:** einzelne Personen gehen zu unterschiedlichen Zeiten in die Pause.
- **Mittelschicht:** bei `two_shift_middle` deckt sie die Mittagspause und gleichzeitig die Mittagsspitze ab.

Die Berechnung ergänzt daher nicht nur eine „Pause“ als Zeitfenster, sondern zusätzliche Personalstunden, wenn eine Person ausfällt.

---

## 5. Lückenlose Pausenabdeckung

Nach der Berechnung prüft `verify_break_coverage()` jede Rolle stundenweise:

```text
aktive Mitarbeiter = eingeplante Mitarbeiter − Mitarbeiter in Pause
```

Für `verify_break_coverage` gilt:

- 1 aktive Kassenkraft,
- 2 aktive Rettungsschwimmer,
- 1 aktive Fachkraft,

müssen jederzeit im Dienst sein.

Der Audit:

- wertet jede Betriebsstunde aus,
- modelliert eine Person gleichzeitig in der Pause,
- prüft Kasse, Rettung und Fachkraft,
- liefert `passed=True`, wenn keine Stunde die Mindestbesetzung verletzt,
- benennt jede einzelne Unterbesetzung mit Stunde und Rolle.

`break_buffer_included=True` kennzeichnet die so erzeugten Anforderungen als explizit pausenabgedeckt.

---

## 6. Rufbereitschaft der Badleitung je Region

Für jede Region wird bei mindestens einem geöffneten Bad eine Badleitung in Rufbereitschaft eingeplant.

Die Standardregel lautet:

```text
Leitungen = ceil(geöffnete Bäder je Region / 4)
```

Mindestens eine Leitung wird gestellt.

Die `regionale Rufbereitschaft` gilt:

- zeitlich über den kleinsten bis größten Öffnungszeitraum der Region,
- als Rufbereitschaft und nicht als stationärer Badmitarbeiter,
- unabhängig von Pausen als eigene regionale Kapazität.

Die Rufbereitschaft deckt beispielsweise bis zu vier gleichzeitig geöffnete Bäder einer Region ab.

---

## 7. Das Ergebnis

Modul B erzeugt damit eine zweistufige Personalplanung:

1. **Vor-Ort-Besetzung je Bad:** Kasse, Rettung, Fachkraft und optional Sicherheit.
2. **Regionale Rufbereitschaft:** Badleitung je Regionalgruppe.

Für einen Hot-Summer-Samstag können dadurch beispielsweise entstehen:

- P80-Besetzung am Morgen,
- zusätzliche Mittelschicht am Mittag,
- Pausenreserve trotz hoher Besucherzahl,
- Sicherheitskräfte bei Risikohochlage,
- eine Badleitung in Rufbereitschaft für alle geöffneten Bäder der Region.

Der gesamte Personalbedarf ist dabei versioniert, quantilbasiert, opening-hours-aware und durch einen separaten Pausenabdeckungstest überprüfbar.
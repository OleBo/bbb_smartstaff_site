## Modul D – Operative Steuerung & Simulation

Modul D verbindet den veröffentlichten Dienstplan mit kurzfristiger Betriebskontrolle. Die Hauptimplementierungen liegen in `control.py` und `scenarios.py`.

---

## 1. Schichttausch-Workflow

Ein Schichttausch wird über `ShiftSwapRequest` beantragt und durch `ShiftSwapService` geprüft.

### Geprüfte Regeln

- Verfügbarkeit und Aktivstatus,
- Regionalgruppen-Zugehörigkeit,
- Rollenqualifikation,
- keine Doppelbelegung,
- mindestens 11 Stunden Ruhezeit,
- Wochenhöchstarbeitszeit,
- Arbeitszeitkonto,
- unveränderte Mindestbesetzung,
- Pausenabdeckung.

Die sechs Prüfergebnisse sind als `RuleCheckItem` strukturiert.

Ein Tausch ist nur ausführbar, wenn:

```text
alle Fachchecks erfolgreich
UND Mitarbeitende A zustimmt
UND Mitarbeitende B zustimmt
UND Dienstplanung zustimmt
```

Fehlt eine Zustimmung, bleibt der fachlich gültige Tausch im Status `pending`. Rufbereitschaften können nicht wie normale Stationsschichten getauscht werden.

### Ausführung

`execute_swap` aktualisiert die Zuteilung erst dann, wenn `can_execute_now=True` ist.

Bei einem einseitigen Dienstübernahme-Tausch übernimmt eine Ersatzkraft die bestehende Schicht. Bei einem bilateralen Tausch tauschen beide Mitarbeitenden ihre Schichtzuordnung.

---

## 2. Krankheitsausfall und Zusatzarbeit

Bei einem Ausfall berechnet `OperationalDispatchService` geeignete Ersatzoptionen.

Die Priorisierung ist:

1. interne freie Kapazität,
2. vereinbarte interne Zusatzschicht,
3. interne Schichtverlängerung,
4. externe temporäre Kraft,
5. externe Sicherheitskraft.

### Intern vor extern

Dabei werden zuerst Mitarbeitende geprüft, die:

- aktiv und nicht abwesend sind,
- zur richtigen Regionalgruppe gehören,
- die erforderliche Qualifikation besitzen,
- am Ausfalltag nicht bereits arbeiten,
- die 11-Stunden-Ruhezeit einhalten,
- die Wochenhöchstzeit nicht überschreiten,
- ihre Schicht rechtzeitig übernehmen können.

Bestehende negative Arbeitszeitkonten werden bevorzugt. Eine freie Kernkraft kann auf diese Weise Überstunden oder Sollstundendefizite ausgleichen.

### Zusatzarbeitsformen

| Option | Bedeutung |
|---|---|
| `internal_free_capacity` | Interne Kraft mit freien Sollstunden |
| `internal_extra_shift` | Zusätzliche reguläre Schicht |
| `internal_shift_extension` | Bestehende Schicht am selben Bad verlängern |
| `external_temporary` | Temporäre Rettungs- oder Kassenkraft |
| `external_security` | Externe Sicherheitskraft |

Die Kandidaten werden nach Kosten und Vorlauffähigkeit gerankt. Die höchste Empfehlung ist stets die günstigste sofort verfügbare interne Lösung.

---

## 3. Dreitägige Security-Vorlaufzeit

Externe Sicherheitskräfte benötigen standardmäßig mindestens drei Tage Vorlauf:

```text
Sicherheitsvorlauf >= 3 Tage
```

Bei weniger als drei Tagen entsteht ein `Lead-Time-Warnhinweis`:

```text
Externe Sicherheitskräfte benötigen mindestens 3 Tage Vorlauf.
```

Alle externen Sicherheitsoptionen erhalten dann:

```text
lead_time_ok = False
```

Bei mindestens drei Tagen Vorlauf sind sie buchbar. Temporäre Rettungs- und Kassenkräfte haben eigene, konfigurierte Vorlaufparameter.

---

## 4. Was-wäre-wenn-Simulator

Der `WhatIfSimulator` führt einen vollständigen Vergleich zwischen einem Basisszenario und einem Störfall durch.

Der End-to-End-Szenariolauf umfasst:

1. Baseline-Wetterprognose,
2. Besucherströme und räumliche Umleitungen,
3. dynamische Personalanforderungen,
4. Krankheitsausfälle,
5. Badeschließungen,
6. CP-SAT-Neuoptimierung,
7. Kostenvergleich,
8. Engpassanalyse,
9. Vorlaufzeitwarnungen.

---

## 5. Preset: 35 °C und zwei geschlossene Nachbarbäder

Das Preset `heatwave_closed_neighbors` enthält:

- 35 °C,
- kein Niederschlag,
- geringer Bewölkungsgrad,
- geschlossene Bäder `P006` und `P009`,
- Hitzewellenrisiko,
- Planung über P80.

Die geschlossenen Bäder erhalten:

- keine Besucher,
- keine Personalanforderungen,
- keinen eigenen Personalbedarf.

Die anderen Bäder erhalten Mehrbesuch durch:

- höhere Hitzewetter-Nachfrage,
- Nachbarschaftsübergänge,
- mehrstufige räumliche Umleitung,
- mögliche Kapazitätsgrenzen.

Der Simulator liefert pro Bad:

- Baseline-Besucher,
- Szenario-Besucher,
- Besucher-Differenz,
- Ausweichbesucher,
- Auslastung,
- Baseline-Personal,
- Szenario-Personal,
- Personaländerung.

---

## 6. Kurzfristiges Hitzeszenario

Das Preset `short_notice_heat_sick_leave` kombiniert:

- 34 °C,
- nur zwei Tage Vorlauf,
- sechs Krankmeldungen,
- Schließung eines Bades,
- hohe Sicherheitsrisikostufe.

Dies prüft insbesondere:

- interne Zusatzarbeit,
- regionale Einsatzkapazität,
- temporäre Rettungskräfte,
- externe Sicherheitskräfte,
- die Dreitagesfrist,
- Arbeitszeitkonten,
- 11-Stunden-Ruhezeit.

---

## 7. Kosten-, Engpass- und Vorlaufzeit-Auswertung

Das Ergebnis enthält:

- Gesamtbesucher und Besucheränderung,
- umgeleitete Nachbarbesucher,
- Personalpositionen pro Rolle,
- externe Personalpositionen,
- Kosten des Basisszenarios,
- Kosten des Störfalls,
- Kostenänderung,
- geänderte interne Zuteilungen,
- Personalengpässe,
- Vorlaufwarnungen.

Nicht gedeckte Personalpositionen werden als `StaffingShortage` ausgewiesen. Ein Engpass enthält:

- Pool,
- Region,
- Datum,
- Schicht,
- Rolle,
- geforderte Anzahl,
- zugewiesene Anzahl,
- fehlende Anzahl,
- Ursache.

Wenn keine Engpässe entstehen, bestätigt der Lauf:

```text
Alle geöffneten Bäder einschließlich Pausenabdeckung
und regionaler Rufbereitschaft sind zu 100 % besetzt.
```

---

## 8. Vollständiger Szenariolauf

Der gesamte Ablauf lautet:

```text
Wetter + Kalender
        ↓
Besucherprognose P50/P80/P95
        ↓
räumliche Umleitung und Kapazitätsgrenzen
        ↓
Personalbedarf pro Rolle und Schicht
        ↓
Krankmeldungen und Schließungen
        ↓
CP-SAT-Ro­plan erneut lösen
        ↓
interne Zusatzarbeit / externe Kräfte priorisieren
        ↓
Kosten und Engpässe auswerten
        ↓
Vorlaufzeitwarnungen erzeugen
```

Damit bildet Modul D den operativen Kreislauf vom Baseline-Dienstplan bis zur Entscheidung über Schichttausch, Krankheitsvertretung und kostenbewusste Was-wäre-wenn-Maßnahmen ab.
# BBB SmartStaff – Projektübersicht

BBB SmartStaff ist ein prototypisches, datenbasiertes Personalplanungs-System für Berliner Schwimmbäder. Es verbindet Besucherprognosen, Berliner Kalender- und Wetterdaten, Personalbedarfsregeln, mathematische Dienstplanoptimierung und operative Steuerung zu einem durchgängigen Entscheidungsmodell.

[Dokumentation als PDF herunterladen](pdf/BBB_SmartStaff_Dokumentation.pdf)

Das System berücksichtigt insbesondere:

- saisonale und schulferienabhängige Öffnungszeiten,
- P50/P80/P95-Besucherprognosen,
- räumliche Besucherumleitung bei Schließungen oder Kapazitätsgrenzen,
- ArbZG- und TVöD-nahe Arbeitszeitregeln,
- Qualifikationen, Schichtmodelle und Arbeitszeitkonten,
- veröffentlichte Monatsdienstpläne,
- Krankheitsausfälle, Schichttausch und externe Einsatzkräfte,
- Kosten-, Engpass- und Was-wäre-wenn-Auswertungen.

## Modulübersicht

### Modul A – Besucherprognose & räumlicher Überlauf

Modul A prognostiziert stündliche und tägliche Besucherzahlen mit LightGBM-Quantilmodellen und bildet bei Schließungen oder Kapazitätsengpässen die Umleitung auf Nachbarbäder über ein SimPy-Netzmodell ab.

- P50/P80/P95-Prognosen
- Wetter- und Kalenderfeatures
- Berliner Feiertage und Schulferien
- räumlicher Besucherüberlauf
- chronologisches Backtesting

[Modul A dokumentieren](./module_a_visitor_forecasting.md)

### Modul B – Regelwerk & Personalbedarf

Modul B übersetzt Prognosen in prüfbare Personalanforderungen. Das versionierte Regelwerk enthält Personalminimums, dynamische Besucher-Schwellenwerte, ArbZG-Pausenparameter, Schichtfenster und regionale Rufbereitschaften.

- versionierte Regelstände und Änderungshistorie
- `single`, `two_shift` und `two_shift_middle`
- Mindestbesetzung und Pausenreserve
- regionale Badleitungs-Rufbereitschaft

[Modul B dokumentieren](./module_b_regelwerk_personalbedarf.md)

### Modul C – CP-SAT-Dienstplanung & Erklärbarkeit

Modul C löst mit Google OR-Tools CP-SAT den wöchentlichen oder monatlichen Dienstplan. Die Optimierung berücksichtigt Qualifikationen, 11-Stunden-Ruhezeit, Arbeitszeitkonten, Wochenhöchstgrenzen, Pausen, Sperrfristen und Kosten.

- mathematische Zuteilungsvariable $x_{e,b,s,r}$
- Qualifikationskaskade
- Arbeitszeitkonten und 11-Stunden-Ruhezeit
- Veröffentlichungssperre am 15. des Vormonats
- deutsche Zuteilungs-, Ablehnungs- und Fremdpersonal-Erklärungen

[Modul C dokumentieren](./module_c_dienstplanung_erklärbarkeit.md)

### Modul D – Operative Steuerung & Simulation

Modul D ergänzt den Plan durch operative Steuerungsprozesse und Störfallsimulationen. Schichttausche werden regelgeprüft, Krankheitsausfälle intern oder extern disponiert und End-to-End-What-If-Szenarien aus Prognose, Personalbedarf und Neuoptimierung aufgebaut.

- Schichttausch mit Einstimmigkeitsregel
- Krankheitsausfall und Zusatzarbeit
- interne Ersatzkraft vor externer Kraft
- 3-Tage-Vorlaufprüfung für externes Security-Personal
- Was-wäre-wenn-Szenarien mit Kosten-, Engpass- und Vorlaufauswertung

[Modul D dokumentieren](./module_d_steuerung_simulation.md)

## Ergänzende Dokumentation

- [Kalender- und Wetterfeatures](./calendar_weather.md)
- [Projektpitch](./exec_sumary.md)

## Daten- und Systemkontext

Der aktuelle Prototyp unterstützt:

- ein synthetisches 12-Bad-Referenznetzwerk,
- ein skaliertes Netzwerk mit offiziellen BBB-Badstandorten,
- flexible saisonale und tagesgenaue Öffnungszeiten,
- eine FastAPI-Schnittstelle,
- eine Streamlit-Oberfläche,
- SQLite für lokale Szenarien und PostgreSQL für Container-Betrieb.

Die erzeugten Besucherzahlen, Mitarbeiterstrukturen und Szenarien sind im Standardmodus synthetisch. Die Dokumentation und Tests dienen der prototypischen Modellvalidierung und ersetzen keinen operativen Einsatz.

## Urheberrecht & Nutzung

Quellcode und Dokumentation sind urheberrechtlich geschützt, sofern nicht anders angegeben. Eine Veröffentlichung auf GitHub Pages gewährt keine zusätzliche Nutzungslizenz. Drittanbieter-Material und offizielle Daten unterliegen den Bedingungen ihrer jeweiligen Rechteinhaber.

[Copyright- und Nutzungshinweise](./COPYRIGHT.md)

## Ausführbare Experimente

Die Jupyter-Notebooks im Repository ordnen sich den Modulbereichen zu:

- `notebooks/calendar_weather_experiment.ipynb`
- `notebooks/module_a_forecasting_demo.ipynb`
- `notebooks/module_b_rules_staffing.ipynb`
- `notebooks/module_c_cpsat_erklarbarkeit.ipynb`
- `notebooks/module_d_steuerung_simulation.ipynb`

## Architekturfluss

```text
Kalender & Wetter
       ↓
Besucherprognose P50/P80/P95
       ↓
räumlicher Überlauf / Ausweichverkehr
       ↓
versioniertes Regelwerk & Personalbedarf
       ↓
CP-SAT-Dienstplan
       ↓
operative Steuerung & Was-wäre-wenn-Simulation
       ↓
Kosten, Engpässe, Vorlaufzeiten & deutsche Erklärungen
```

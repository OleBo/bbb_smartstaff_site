## Modul A – Besucherprognose & räumlicher Überlauf

Modul A beantwortet zwei Fragen: **Wie viele Besucher werden erwartet?** und **wohin weichen sie aus, wenn ein Bad geschlossen oder voll ist?** Die Implementierung besteht hauptsächlich aus dem `Forecast-Engine`, der `SimPy-Netzsimulation` und der `synthetischen Datengenerierung`.

### 1. Trainingsdaten und Features

Die Demo kann **1.095 Tage – drei Jahre – synthetische Historie** für das Poolnetz erzeugen. Das sind keine echten Besucherzählungen. Die Historie enthält tägliche Pooldaten; die räumliche Simulation verarbeitet Besucher zusätzlich stundenweise.

Der Forecast nutzt Merkmale aus mehreren Gruppen:

- **Bad:** Typ, Kapazität, Attraktivität
- **Wetter:** Temperatur, gefühlte Temperatur, Regen, Wolken und Sonnenschein
- **Kalender:** Wochentag, Wochenende, Berliner Feiertage, Schulferien und Brückentage
- **Historie:** Besucher-Lag und gleitende 7- und 28-Tage-Mittelwerte

Die historischen Features sind zeitlich kausal gebildet: Für ein Forecast-Datum werden nur frühere Beobachtungen herangezogen.

### 2. Drei Quantilmodelle

Die Engine trainiert drei LightGBM-Modelle mit Quantilverlust:

| Modell | Interpretation |
|---|---|
| P50 | Median-Schätzung |
| P80 | höheres Planungsniveau; rund 80 % Abdeckung als Kalibrierungsziel |
| P95 | konservativeres, hohes Nachfrageniveau |

P80 und P95 sind **keine garantierten Besucherzahlen**. Ob ihre tatsächliche Abdeckung nahe 80 % beziehungsweise 95 % liegt, muss das Backtesting zeigen. Die Modelle werden getrennt mit `alpha = 0.50`, `0.80` und `0.95` trainiert; siehe `QUANTILE_ALPHAS`.

### 3. Räumliches Überlaufmodell

Vereinfacht beschreibt die Formel

$$
V_i(t)=\min\left(C_i,\ D_i(t)+\sum_j T_{ji}(t)\right)
$$

die Anzahl der Gäste, die Pool \(i\) in Stunde \(t\) aufnehmen kann:

- $D_i(t)$: eigene Ankünfte,
- $T_{ji}(t)$: zugelassene Ankünfte, die von Pool \(j\) umgeleitet werden,
- $C_i$: verfügbare Kapazität.

Die Simulation berücksichtigt dabei zwei Grenzen: **gleichzeitige Belegung** und **Tageskapazität**. Sie modelliert Aufenthaltsdauern, damit ein Gast nicht nur als Ankunft gezählt wird, sondern eine Zeit lang Kapazität belegt. Bei Überlastung verteilt das Netzwerk nicht zwangsläufig alle Gäste: Ein Teil kann unterwegs „aufgegeben“ werden und als abgewiesen zählen. Die Verteilung berücksichtigt Nachbarschaftskanten, Transfergewichte, Erreichbarkeit und optional einen Verkehrsfaktor. Die Kaskade reicht bis zu drei Hops.

### 4. Schließungen und Nachweis des Überlaufs

Bei einer expliziten Schließung erhält das betreffende Bad null eigene Besucher und null Personalbedarf. Nicht aufgenommene Besucher können zu benachbarten geöffneten Bädern umgeleitet werden; falls auch diese ausgelastet sind, setzt sich die Umleitung über weitere Nachbarn fort.

Die Tests prüfen den Effekt messbar: Bei einer Badschließung müssen Nachbarbäder mehr Ausweichbesucher erhalten, und geschlossene Pools dürfen keine Besucher melden. Zusätzlich werden Kapazitätsgrenzen, Überlaufpfade und Mehrhop-Verteilung geprüft; siehe `Überlauf- und Schließungstests`.

### 5. Monotonie der Prognosen

Für jedes Bad muss gelten:

```text
0 ≤ P50 ≤ P80 ≤ P95 ≤ Tageskapazität
```

Dasselbe Prinzip gilt für simultane Besucher-Peaks im Verhältnis zur gleichzeitigen Kapazität. Die Engine erzwingt diese Reihenfolge auch nach der räumlichen Simulation. Der aktive Forecast – standardmäßig P80 – wird außerdem in stündliche Besucher und Belegungswerte aufgeteilt. Die Tests verifizieren die Monotonie für verschiedene Wetter-, Kalender- und Schließungsszenarien in `test_forecast_engine_lightgbm_models_monotonicity_and_closure_spillover`.

### 6. Backtesting und getrennte Metriken

`evaluate_backtest()` trainiert chronologisch auf früheren Daten und wertet einen späteren Holdout-Zeitraum aus. Die Tests verwenden unter anderem 90- und 180-Tage-Holdouts. So wird verhindert, dass zukünftige Besucherwerte in das Training oder die Lag-Merkmale einfließen.

Zur Bewertung werden unterschiedliche Fragen mit unterschiedlichen Metriken beantwortet:

- **MAE / RMSE:** Wie groß sind typische beziehungsweise besonders große Prognosefehler?
- **Pinball Loss:** Wie gut passt das jeweilige Quantil? Die Implementierung steht in `pinball_loss`.
- **Coverage:** Wie oft lag die tatsächliche Nachfrage unter P50, P80 oder P95?
- **Badtypen:** Wie unterscheiden sich Outdoor- und Indoor-Pools?

Die Backtesting-Tests prüfen die Kennzahlen und die erwartete Reihenfolge der Quantilabdeckung separat in `test_independent_backtest_evaluation_metrics`.

### Zusammengefasst

Modul A kombiniert also einen **probabilistischen Nachfrage-Forecast** mit einer **kapazitätsbeschränkten Besuchersimulation über ein Poolnetzwerk**. Die Monotonietests bestätigen die geordnete Ausgabe der Quantile; die Schließungstests weisen räumlichen Überlauf nach; das chronologische Backtesting bewertet die Prognosequalität unabhängig davon.

Wichtig ist die Grenze des Prototyps: Synthetische Daten und bestandene Tests belegen, dass die Modelllogik wie vorgesehen funktioniert. Sie belegen nicht automatisch eine entsprechende Genauigkeit bei realen Besucherzahlen.
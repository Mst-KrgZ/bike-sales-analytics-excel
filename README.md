# Bike Sales – Vertriebsanalyse und Datenqualität

> Excel-Abschlussprojekt · Data Science & Analytics Weiterbildung · DataSmart Point · November 2026

Analyse eines Verkaufsdatensatzes aus dem Fahrradhandel mit **113.036 Verkaufspositionen** aus sechs Ländern (2021–2026) – aufgebaut als interaktives Excel-Dashboard mit Power Query, Power Pivot und DAX.

Das Projekt beantwortet zwei Fragen: **Was sagen die Daten über den Vertrieb?** Und – mindestens genauso wichtig – **wie verlässlich sind diese Aussagen?**

Die zweite Frage hat das Projekt geprägt. Bei der Preisprüfung stellte sich heraus, dass bei **42,20 % der Verkaufspositionen** der rechnerische Stückpreis über dem Listenpreis liegt und bei **allen 130 Produkten** die Einkaufskosten über dem Verkaufspreis. Das Ergebnis ist deshalb kein Dashboard, das möglichst viel zeigt, sondern eines, das offenlegt, welche Aussagen die Datenbasis trägt – und welche nicht.

---

## Dashboards

### 1 · Sales Performance

![Dashboard Sales Performance](images/dashboard-01-sales-performance.png)

Sechs dynamische Kennzahlen auf Basis von DAX-Measures, fünf PivotCharts und drei Datenschnitte (Land, Altersgruppe, Jahr). Über Berichtsverbindungen steuern die Datenschnitte nicht nur die Diagramme, sondern auch die Kennzahlen. Ein Office Script setzt alle Filter gleichzeitig zurück.

### 2 · Datenqualität und Analysegrenzen

![Dashboard Datenqualität](images/dashboard-02-datenqualitaet.png)

Die zweite Seite beantwortet nicht „Was sagen die Daten?“, sondern „Wie weit kann man ihnen trauen?“ – mit allen dokumentierten Befunden, der Zeitabdeckung je Jahr und einer Einordnung, welche Dimensionen belastbar sind.

---

## Datenbasis

| | |
|---|---|
| Quelle | `BikeSales.xlsx` – zwei Tabellen: `BikeSales` und `BikeProducts` |
| Rohdaten | 113.038 Zeilen |
| Nach Bereinigung | **113.036 Verkaufspositionen** |
| Produkte | 130 |
| Länder | 6 (USA, Australien, UK, Deutschland, Frankreich, Kanada) |
| Zeitraum | 2021 – 2026 |
| Datenmodell | `BikeSales[Product]` → `BikeProducts[Product]`, n : 1 |

**Begriffsdefinition:** Der Datensatz enthält weder eine Bestell-ID noch eine Kunden-ID. Ob mehrere Zeilen zu einem Einkauf gehören, lässt sich nicht belegen. Gezählt wird deshalb die **Verkaufsposition**, nicht die Bestellung.

**Währungshinweis:** Der Quelldatensatz enthält keine Währungsangabe. Die Darstellung in US-Dollar ist eine dokumentierte Annahme.

---

## Fragestellungen

1. Wie verteilen sich die Umsätze auf Länder und Regionen?
2. Welche zeitlichen Muster und saisonalen Unterschiede zeigen die Verkaufsdaten?
3. Wie unterscheiden sich die Verkäufe nach Altersgruppen und Geschlecht?
4. Welche Auffälligkeiten und Qualitätsprobleme enthalten die Daten?
5. Welche Analysen sind zuverlässig und wo bestehen Einschränkungen?

---

## Vorgehen

| Schritt | Werkzeug | Warum |
|---|---|---|
| Import und Bereinigung | **Power Query** | Jeder Schritt wird protokolliert und bleibt nachvollziehbar und umkehrbar |
| Tabellen verbinden | **Power Pivot / Datenmodell** | Verknüpfung statt SVERWEIS-Kopie – bei 113.036 Zeilen schneller und sauber getrennt |
| Kennzahlen | **7 DAX-Measures** | Einmal definiert, überall gültig, korrekt im Filterkontext |
| Visualisierung | **PivotCharts** | Diagramme hängen direkt am Datenmodell |
| Interaktion | **Datenschnitte + Berichtsverbindungen** | Ein Klick filtert Diagramme und Kennzahlen gemeinsam |

Zusätzlich: Umwandlung des als Zahl gespeicherten Datums in ein echtes Datumsfeld – ohne diesen Schritt wäre keine zeitliche Analyse möglich gewesen.

---

## Datenqualität – dokumentierte Befunde

| Tabelle | Problem | Anzahl | Maßnahme |
|---|---|---|---|
| BikeSales | Unvollständiger Datensatz | 1 | Entfernt |
| BikeSales | Doppelte Sales_ID | 1 | Entfernt (427 $ doppelt gezählt) |
| BikeSales | Datum als Zahl gespeichert | 113.037 | In Datum umgewandelt |
| BikeSales | Negative Alterswerte | 4 | Mit Absolutwert korrigiert (Annahme: Vorzeichenfehler) |
| BikeProducts | Ungültige Produktzeile | 1 | Entfernt |
| BikeProducts | Unnötige Indexspalte | 1 Spalte | Entfernt |
| BikeProducts | `Unit_Cost` > `Unit_Price` | 130 | Gekennzeichnet |
| BikeProducts | Möglicher Faktor-10-Fehler | 130 | Hypothese getestet |
| BikeSales | Produktpreis-Abweichungen | 47.696 (42,20 %) | Gekennzeichnet |
| BikeSales | Unvollständige Jahresabdeckung | 2 Jahre | Gekennzeichnet |

### Umgang mit den Befunden

Die Befunde wurden bewusst in drei Gruppen getrennt:

- **Entfernt** – nur bei eindeutigen Fehlern: zwei Verkaufszeilen, eine ungültige Produktzeile, eine Indexspalte.
- **Korrigiert** – nur mit dokumentierter Annahme: vier negative Altersangaben (0,0035 % der Zeilen).
- **Gekennzeichnet** – alles Übrige. Quelle und Geschäftslogik sind unbekannt; wer unbekannte Daten glattzieht, erfindet Zahlen.

### Faktor-10-Hypothese

Bei allen 130 Produkten liegt `Unit_Cost` über `Unit_Price` – rechnerisch wäre das gesamte Sortiment ein Verlustgeschäft. Nach Division der Kosten durch zehn tritt kein einziger Verstoß mehr auf, die Margen liegen bei plausiblen 38–63 %.

**Das ist ein deutlicher Hinweis, aber kein Beweis.** Alle Margenangaben im Projekt sind deshalb als *kalkulatorische* Marge gekennzeichnet und bewusst nicht Teil des Sales-Dashboards.

### Zeitabdeckung

![Zeitabdeckung](images/zeitabdeckung.png)

| Jahr | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|---|
| Monate mit Daten | 12 | 12 | 12 | **7** | 12 | **8** |

2024 endet im Juli, 2026 im August. Im Jahresdiagramm sehen beide wie ein Rückgang aus – tatsächlich sind die Jahre nur kürzer. Pro Monat gerechnet liegt 2024 rund 61 % über 2023. Direkte Jahresvergleiche sind deshalb nur zwischen vollständigen Jahren zulässig.

---

## Ergebnisse

**Märkte und Regionen**
USA (27,98 Mio. $) und Australien (21,30 Mio. $) erzielen zusammen rund **58 %** des Gesamtumsatzes. Kalifornien allein steht für **17,67 Mio. $** bzw. **20,7 %** – eine einzige Region trägt ein Fünftel des Umsatzes. Die Marktkonzentration ist operativ bequem, bedeutet aber eine hohe Abhängigkeit von wenigen Märkten.

**Zeitliche Muster**
In den vollständigen Jahren ist der Dezember jeweils der umsatzstärkste Monat. Die Ursache lässt sich aus den Daten nicht belegen – der Datensatz enthält keine Angaben zu Aktionen, Kampagnen oder Feiertagen.

**Kundensegmente**
Die Altersgruppe 35–64 erzielt **45,92 Mio. $** und damit **53,9 %** des Umsatzes. Männer und Frauen liegen mit 41,68 zu 40,12 Mio. $ nahezu gleichauf; rund 4 % entfallen auf die Kategorie „D“.

**Kalkulatorische Marge** (unter der Annahme `Unit_Cost / 10`, ungewichteter Mittelwert über die 130 Produkte)
Accessories 62,52 % · Clothing 45,20 % · Bikes 39,88 % · gesamt 44,53 %.

---

## Analysegrenzen

| | Dimensionen | Begründung |
|---|---|---|
| **Belastbar** | Land, Region, Datum, Menge, Rechnungsbetrag | Vollständig und in sich schlüssig |
| **Eingeschränkt** | Alter, Geschlecht | Korrigierte Werte; rund 4 % in der Kategorie „D“ |
| **Nicht belastbar** | Umsatz je Produkt, Umsatz je Produktkategorie, kalkulatorische Marge | 42,20 % Preisabweichung; Kostenbasis beruht auf einer Annahme |

**Konsequenz:** Das Sales-Dashboard enthält bewusst **kein Produktdiagramm**. Bei 42 % Preisabweichung lässt sich nicht seriös sagen, welches Produkt wie viel eingebracht hat.

---

## Handlungsempfehlungen

**An die Datenquelle**

- Kostenspalte klären: andere Einheit oder tatsächlich ein Faktor-10-Fehler? Bis zur Klärung keine Margenaussagen.
- Rechnungsbeträge prüfen: enthält `Invoice_Amount` Rabatte, Zuschläge oder Versandkosten?
- Bestell-ID und Kunden-ID ergänzen – erst damit werden Warenkorb- und Wiederkaufsanalysen möglich.
- Vollständige Zeiträume liefern oder den Stichtag dokumentieren.

**An den Vertrieb** (ausschließlich auf belastbaren Dimensionen)

- Marktkonzentration bewusst steuern: 58 % aus zwei Ländern sind Chance und Klumpenrisiko zugleich.
- Zielgruppe 35–64 im Marketingbudget entsprechend gewichten.
- Jahresende in Lager- und Personalplanung einplanen.

**Nicht empfohlen:** Entscheidungen auf Produkt- oder Margenebene – dafür trägt die Datenbasis nicht.

---

## Projektstruktur

```
bike-sales-analytics/
├── 01_Rohdaten/          Unveränderte Quelldatei (BikeSales.xlsx)
├── 02_Excel_Projekt/     Analyse-Arbeitsmappe mit beiden Dashboards
├── 03_Presentation/      Abschlusspräsentation (PowerPoint)
├── images/               Screenshots der Dashboards
└── README.md
```

Die Rohdaten liegen bewusst unverändert in einem eigenen Ordner. Jeder Bereinigungsschritt ist in Power Query protokolliert und damit vom Original aus nachvollziehbar.

### Blätter der Analyse-Arbeitsmappe

| Blatt | Inhalt |
|---|---|
| `00_Info` | Projektübersicht, Fragestellungen, Kennzahlendefinitionen, Annahmen |
| `01_Datenqualität` | Vollständiger Datenqualitätsbericht mit Begründungen |
| `02_Daten` | Bereinigte Verkaufsdaten (113.036 Zeilen) |
| `03_Produkte` | Produktstamm (130 Produkte) mit Kostenprüfung |
| `04_Analyse` | PivotTables, DAX-Kennzahlen, Beziehungsprüfung |
| `05_Dashboard` | Sales Performance |
| `06_Dashboard_DQ` | Datenqualität und Analysegrenzen |

---

## Eingesetzte Technik

`Power Query (M)` · `Power Pivot / Datenmodell` · `DAX-Measures` · `PivotTables & PivotCharts` · `Datenschnitte mit Berichtsverbindungen` · `Office Script`

---

## Was ich aus dem Projekt mitgenommen habe

Ich bin mit der Absicht gestartet, Zahlen zu analysieren. Gelernt habe ich, die Zahlen zuerst zu hinterfragen. Der wertvollste Befund war am Ende kein Umsatz – es war die Erkenntnis, dass ein Teil der Daten nicht trägt.

> **Lieber eine Aussage weniger – aber jede davon belegbar.**

---

## Autor

**Mesut Karagöz** · Data Analyst · Neuwied
Abschlussprojekt der AZAV-zertifizierten Weiterbildung *Data Science & Analytics* bei DataSmart Point, November 2026.

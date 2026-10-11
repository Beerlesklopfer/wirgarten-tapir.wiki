# Roadmap Anbau-App

> **Abstract:** Die Anbau-App entsteht in sieben Meilensteinen mit zusammen rund 44
> Personentagen. Jeder Meilenstein endet mit einer gemeinsamen Abnahme auf einer installierten
> Paket-Instanz. M0 (App-Rahmen) und M1 (Stammdaten und Bedarf) sind umgesetzt und warten auf
> die Abnahme. Danach folgt die Satzplanung (M2). Den größten Block bildet M3 mit Flächen,
> Fruchtfolge und der Visualisierung aus Hearth-Screens samt Beet-Editor. Aufgaben (M4) und
> Ernte mit Waagen-API (M5) bauen darauf auf; mit dem Cockpit und dem Release (M6) ist das MVP
> fertig. Ein Bewässerungs- bzw. SPS-Meilenstein ist bewusst nicht vorgesehen.

## Überblick

```mermaid
flowchart LR
    M0["M0 Fundament<br>≈5 PT"]:::done --> M1["M1 Stammdaten & Bedarf<br>≈5 PT"]:::review
    M1 --> M2["M2 Satzplanung & Saatgut<br>≈6 PT"]:::next
    M2 --> M3["M3 Flächen, Fruchtfolge,<br>Hearth-Visualisierung<br>≈16 PT"]:::todo
    M3 --> M4["M4 Aufgaben & mobiles Feld<br>≈5 PT"]:::todo
    M3 --> M5["M5 Ernte & Waagen-API<br>≈4 PT"]:::todo
    M4 --> M6["M6 Cockpit & Release<br>≈3 PT"]:::todo
    M5 --> M6
    classDef done fill:#cfe8c9,stroke:#267c1d
    classDef review fill:#fff3c4,stroke:#b8860b
    classDef next fill:#dbe9f6,stroke:#1f5f99
    classDef todo fill:#f3f3f3,stroke:#999
```

| Farbe | Bedeutung |
|---|---|
| grün | umgesetzt |
| gelb | umgesetzt, Abnahme offen |
| blau | als Nächstes |
| grau | geplant |

## Zeitplan in Personentagen

Die Skala zählt Arbeitstage ab Projektstart, es sind keine Kalenderdaten. Der Beet-Editor
(AP3.4) kann parallel zu M4 und M5 weiterlaufen.

```mermaid
gantt
    title Anbau-App – Meilensteine (Personentage)
    dateFormat  X
    axisFormat  %s
    section Fundament
    M0 App-Rahmen, Rechte, Paletten        :done, m0, 0, 5d
    M1 Stammdaten und Bedarf               :active, m1, after m0, 5d
    section Planung
    M2 Satzplanung und Saatgut             :m2, after m1, 6d
    section Flächen
    M3 Modelle, Fruchtfolge, Hearth-Import :m3a, after m2, 5d
    M3 Anzeige und Overlay                 :m3b, after m3a, 3d
    M3 Beet-Editor                         :m3c, after m3b, 6d
    M3 Flächenplan                         :m3d, after m3b, 2d
    section Feld
    M4 Aufgaben und mobiles Feld           :m4, after m3d, 5d
    M5 Ernte und Waagen-API                :m5, after m3d, 4d
    section Abschluss
    M6 Cockpit und Release                 :m6, after m4, 3d
```

## M0 – Fundament und App-Rahmen (≈5 PT) · umgesetzt

| AP | Inhalt | Stand |
|---|---|---|
| 0.1 | App-Gerüst, Registrierung, Parameter `farming.*`, Kategorie „Anbau“ | ✔ |
| 0.2 | Rollen `farming.view`/`farming.manage`, Realm, DRF-Permissions, `FarmingTemplateView` | ✔ |
| 0.3 | App-Umschalter (generisch in `tapir/core/app_switcher.py`), eigene Sidebar, Akzentleiste, Cockpit | ✔ |
| 0.4 | Frontend-Gerüst (Entries, `mountFarmingPage`, `FarmingApi`), Test-Gerüst | ✔ |
| 0.5 | Paletten für Farbschemata (`palette.json`, `core/theme.css`), `akv` und `test` umgestellt | ✔ |

**Abnahme:**
- Mit beiden Rechten wechselt der Umschalter zwischen den Apps.
- Nur mit `farming.view` ist nur Anbau sichtbar.
- Ist der Parameter aus, liefert die App 404.
- `akv` sieht aus wie vorher und hat einen eigenen Akzent je App.

## M1 – Stammdaten und Bedarf (≈5 PT) · Abnahme offen

| AP | Inhalt | Stand |
|---|---|---|
| 1.1 | Modelle Pflanzenfamilie, Kultur, Sorte, Anteilsinhalt | ✔ |
| 1.2 | Startsatz: 12 Familien, 47 Kulturen; Befehl und Button | ✔ |
| 1.3 | `ShareDemandService`: Grundlage Verträge oder Kapazität; berücksichtigt Joker, Lieferpausen, Zyklen, Spenden | ✔ |
| 1.4 | API, Seiten „Kulturen & Familien“ und „Anteilsinhalt & Bedarf“, CSV-Export | ✔ |

**Abnahme:**
- Der Wochenbedarf je Kultur und Depot ist mit Ackervielfalt-Daten plausibel.
- Der CSV-Export funktioniert.

## M2 – Satzplanung und Saatgut (≈6 PT) · als Nächstes

| AP | Inhalt |
|---|---|
| 2.1 | Modelle Satz (`Planting`) und Saatgutposten (`SeedLot`) |
| 2.2 | `PlantingScheduler`: rechnet vom Erntebeginn zurück auf Pflanz- und Saattermin. Pflanzen = Bedarf / Ertrag × (1 + Ausfall); daraus die Beetmeter. Satzfolge-Generator für Erntefenster und Lagerkulturen |
| 2.3 | Seite „Anbauplan“: Jahreszeitleiste, Satz-Assistent mit Vorschau, Überdeckung Bedarf gegen Ernte |
| 2.4 | `SeedDemandService` (Korn bzw. Gramm über TKG und Keimrate, minus Lager) und Seite „Saatgut“ mit Bestellliste je Lieferant |
| 2.5 | Planübertrag ins Folgejahr |

**Abnahme:**
- Für drei Kulturen entstehen aus dem Bedarf automatisch Sätze.
- Die Saatgutliste ist von Hand nachgerechnet.

```mermaid
flowchart LR
    D[Bedarf je Woche<br>M1] --> W[Erntefenster]
    W --> S[Satzfolge]
    S --> P[je Satz: Saat-, Pflanz-,<br>Erntetermine, Pflanzen, Beetmeter]
    P --> SD[Saatgutbedarf<br>minus Lager]
    SD --> B[Bestellliste je Lieferant]
```

## M3 – Flächen, Fruchtfolge und Hearth-Visualisierung (≈16 PT)

| AP | Inhalt |
|---|---|
| 3.1 | Modelle Feld, Beet, Beetbelegung; `CropRotationChecker` (Anbaupause je Familie, Soll-Familien je Feld, Überschneidungen) |
| 3.2 | Import und Compiler für Hearth v2. Der Sanitizer verwirft `<script>`, `on*`-Attribute, `foreignObject` und Benutzer-Hashes. Modelle `HearthProject`, `HearthScreen`, `BedShape` |
| 3.3 | `HearthScreenView`: Grafikebene plus Beet-Overlay (Konva), Zoom und Pan, Alpha-Regler, Hinweis nach 1 s Hover bzw. Long-Press |
| 3.4a | Editor-Kern: Auswahl, Rechteck, Ellipse, Polygon, Linie, Freihand, Text, Transformieren, Undo/Redo, Kopieren und Array, Tastenkürzel, Speichern |
| 3.4b | Geometrie: Knoten-Editor, Teilen N × M, Messer, Vereinigen/Subtrahieren/Schnitt/Inset, Ausrichten, Raster, Fang, Smart Guides, Maßstab, Messwerkzeug |
| 3.4c | Daten-Werkzeuge: Vorschläge aus Symbolen, Beete zuordnen und anlegen, automatische Nummerierung, Eigenschaften-Panel |
| 3.5 | `FieldStateService` und Seite „Flächenplan“: Karte mit KW-Regler, Drag & Drop, Fruchtfolge-Ampel, Tabellen- und Druckansicht |

**Abnahme:**
- Der Screen „Manuelle Bedienung“ aus Ackersteuerung erscheint in Tapir.
- Ein Gewächshaus-Rechteck wird in sechs Beete geteilt.
- Die Beete zeigen die Kulturfarbe der gewählten KW.
- Nach 1 s erscheint der Hinweis.
- Ein Fruchtfolge-Konflikt leuchtet am Beet.

```mermaid
flowchart TB
    subgraph Darstellung
        G["Grafikebene: Hearth-SVG<br>nur Anzeige"]
        O["Overlay: BedShape je Beet<br>Farbe, Status, Ampel"]
    end
    E["Beet-Editor<br>zeichnen, teilen, zuordnen"] -->|speichert| BS[(BedShape)]
    BS --> O
    FS["FieldStateService<br>Stichtag"] --> O
    G -.->|Alpha| O
```

## M4 – Aufgaben und mobiles Feld (≈5 PT)

| AP | Inhalt |
|---|---|
| 4.1 | Aufgabentyp und Aufgabe; `TaskGenerator` erzeugt Saat-, Pflanz- und Ernteaufgaben aus den Sätzen (idempotent) |
| 4.2 | Seite „Aufgaben“: Kalender und Liste, Zuweisung |
| 4.3 | Mobile Seite „Feld“: „Heute“ abhaken, Zeit erfassen, Beet antippen im Hearth-Ausschnitt |

**Abnahme:** Auf dem Handy wird eine Aufgabe am Beet erledigt; sie ist danach im Plan und im
Cockpit sichtbar.

## M5 – Ernte und Waagen-API (≈4 PT)

| AP | Inhalt |
|---|---|
| 5.1 | Ernteeintrag und API-Schlüssel der Waage; manuelle Erfassung |
| 5.2 | Waagen-API, schnittstellengleich zum Micro Farm Planner: `GET api/public/records/inHarvest/<KW>-<Jahr>`, `POST api/public/harvests`, Header `X-API-Key` |
| 5.3 | `HarvestService` (Ist gegen Plan gegen Bedarf), Seite „Ernte“, Erntefortschritt im Hearth-Screen |

**Abnahme:** `curl` mit API-Schlüssel nach der Doku des Micro Farm Planners funktioniert
unverändert.

## M6 – Cockpit und Release (≈3 PT)

| AP | Inhalt |
|---|---|
| 6.1 | Cockpit: Feldübersicht, Aufgaben der Woche, Bedarf gegen Ernte |
| 6.2 | Debian-Paket und APT-Repo mit allen Entries und Migrationen |
| 6.3 | Doku für Einrichtung, Rollen, Hearth-Import und Waage |
| 6.4 | Pilot mit Ackervielfalt; Upstream-Beitrag an FoodCoopX vorbereiten |

## Spielregeln

- Jeder Meilenstein ist ein Commit-Block auf `feature/farming`; nach der Abnahme wird nach
  `master` gemergt.
- Unfertiges ist im Code als Stub markiert (`STUB BEGIN [Mx/APx.y]` … `STUB END`) und in der
  Oberfläche als Platzhalterseite mit Meilenstein sichtbar.
- Kern-Eingriffe bleiben generisch (App-Umschalter, Paletten), damit das Modul upstream-fähig
  bleibt.
- Clean-Room: Funktionsumfang nach der öffentlichen Feature-Liste des Micro Farm Planners;
  übernommen werden weder Code noch Texte noch Stammdaten.
- Nicht im Umfang: Ansteuerung der Bewässerung bzw. SPS.

Technische Details zum heutigen Stand: [Anbau-App](Development-Anbau-App) ·
[Datenmodell: Anbau](Development-Datenmodell-Anbau)

# GameTracker

Eine leichtgewichtige Single-File-Web-App zum Verwalten deiner PC- und Konsolen-Spielebibliothek – optimiert für Desktop und iPhone (iOS Safari & Homescreen-PWA) und direkt auf GitHub Pages hostbar. Alle Daten bleiben lokal in deinem Browser (`localStorage`, Key `gametracker_v1`) und lassen sich per JSON sichern bzw. zwischen Geräten zusammenführen.

---

## Schnellstart & Hosting (GitHub Pages)

1. Lade folgende Dateien in dein GitHub-Repository hoch:
   - `index.html` *(Haupt-App)*
   - optional `icon.png` *(App-Icon für iOS-Homescreen & Browser-Tab)*
   - optional `bg.gif` *(Hintergrundanimation für den „Hey Gamer“-Startbildschirm)*
2. Aktiviere in den Repository-Einstellungen **Pages** (Branch `main`, Ordner `/`).
3. Auf dem iPhone in Safari öffnen → **Teilen** → **Zum Home-Bildschirm**.

---

## Bereiche der App

### 1. Library (Bibliothek)
- **KPI-Übersicht oben:** Gesamtspielzeit (`Jahre` groß, darunter `Tage · Stunden`), Spieleanzahl (*Paid / Free*), Gesamtausgaben, Ø `€/h` (*kostenlose Spiele ausgeschlossen*) und Ø Bewertung (*unbewertete Spiele ausgeschlossen*). Auf dem iPhone als ruhiges `1 + 2 + 2`-Raster angeordnet.
- **Standard-Sortierung:** Startet mit **Last Played ↓** (zuletzt gespielt oben, Spiele ohne Datum unten). Weitere Sortierungen: *Hours, Rating, Price, €/h, Title, Year*. **Reset** springt zurück zu *Last Played ↓*.
- **Filter (Desktop-Sidebar & iPhone-Toggle):** Suche (Titel, Genre, Launcher, Notiz, Release-Datum/Jahr), Status, Launcher, Genre, Preis (*All / Paid / Free*), *Missing Cover / Genre / Release*, *Unrated only* und *Personal GOTY only*.
- **Kartenaufbau:**
  - **Titelzeile:** Titel → Status-Badge (*Active* = Blau, *Done* = Grün, *Dropped* = Rot, *Backlog* = Grau) → Genres (`★` markiert das Haupt-Genre) → Mehrfachkäufe / Notiz-Icon.
  - **Infozeile:** `Stunden · Rating · Preis · €/h · Launcher · 🏆 GOTY`
  - **Unterzeile:** `📅 Last Played · 📀 Release-Jahr`

### 2. Backlog (Random Picker, 3D-Würfel & Spin Wheel)
- Aufklappbares Auswahl-Modul direkt über deiner Backlog-Liste – inklusive **Web-Audio-Soundeffekten** (ohne externe Audiodateien) und lokal gespeichertem **Stummschalter (`🔊 / 🔇`)**:
  - **Quick Roll:** Fliegender 3D-Würfel (~2,5 s) mit schnellem Titel-Durchlauf, Würfelklappern und Retro-Sieges-Fanfare am Ende.
  - **Spin Wheel:** Animiertes Glücksrad (4 bis 12 Segmente) mit synchronem Segment-Klackern und Retro-Sieges-Fanfare.
  - **Lostopf (Pool):** *Backlog*, *Unplayed (0.0 h)*, *Active*, *All Games* oder *Current Library Filter*.
  - **1-Klick-Presets:** *Dust Collector (1y+)*, *Money Pit Rescue*, *Unrated*, *Favorites Re-Play (8–10)*.
  - **Gewinner-Aktionen:** *Not Today* (wirft das Spiel raus und startet erneut den zuletzt gewählten Modus), *Open Details* und *Last Played → Today*.

### 3. Game-Detailfenster
- Zeigt Cover, Status, Genres, Kennzahlen und Käufe.
- **Direkt editierbar ohne Umweg über *Edit*:**
  - `📅 Last Played` (inkl. *Today*-Button in lokaler Zeitzone)
  - `📀 Release Date` (volles Erscheinungsdatum `YYYY-MM-DD`, hält `releaseYear` automatisch synchron)
  - `🏆 Personal GOTY` (Jahr + Platz `#1–#5` direkt setzen/entfernen)
  - `Notes` (*Save Note* speichert und schließt das Fenster automatisch)

### 4. Stats (Statistiken)
- **Klickbare Rankings (volles Scroll-Fenster):** *Best Value (€/h)*, *Money Pit (€/h)*, *Most Played (Hall of Fame)*, *Most Expensive* und *Low-Rated Time Sinks (≤ 5/10)*. Ein Tipp auf einen Eintrag öffnet direkt das Detailfenster.
- **Personal GOTY / Hall of Fame:** Klickbare Übersicht öffnet die Jahres-Timeline (Top 5 je Jahr, neuestes Jahr oben).
- **Weitere Auswertungen:** *Rating Distribution (1–10)*, *Completion & Backlog Rate* (inkl. Geldwert im Backlog), *Paid vs. Free*, *Activity by Year*, *Durchschnitt & Median*, Kreisdiagramme (*Playtime by Primary Genre*, *Spending by Launcher*) sowie *Insights* (Bestes Genre, Best Value Genre, Ältestes/Neuestes Spiel).

### 5. Settings (Einstellungen)
- **Appearance & Language:** 5 Farbthemes (*Midnight Blue, OLED Black, Cyberpunk, Retro Terminal, Warm Ember*) und sofortige Sprachumschaltung (`English` / `Deutsch`, Standard: `English`).
- **API & NAS Sync:** RAWG API-Key speichern, JSON-Export (optional ohne API-Key) und zeitstempelbasierter JSON-Import/Merge (inkl. GOTY-Sync via `gotyUpdatedAt`).
- **Data Maintenance:** *Fill Missing Metadata* lädt fehlende Cover, Genres und volle Release-Daten automatisch nach (**RAWG** als Hauptquelle, **Steam / CheapShark** und **Wikidata** – im Batch strikt auf Videospiele gefiltert – als Fallbacks). Vorhandene Angaben werden nicht überschrieben.
- **Danger Zone:** *Reset Database* leert die lokale Datenbank nach doppelter Sicherheitsabfrage.

---

## Multi-Quellen-Suche im Editor

Beim Anlegen oder Bearbeiten eines Spiels steht neben dem Titel ein Quellen-Umschalter bereit (`Enter` im Titelfeld startet die Suche direkt; `Esc` schließt offene Modals):

| Quelle | Cover | Genres | Release-Datum | API-Key |
| :--- | :---: | :---: | :---: | :---: |
| **RAWG** *(Standard)* | Ja | Ja | Ja (`YYYY-MM-DD`) | Ja |
| **Steam / CheapShark** | Ja (Steam-Header) | Nein | Nein | Nein |
| **Wikidata** | Teilweise | Ja | Ja (`YYYY-MM-DD` / `YYYY`) | Nein |

Beim Anklicken eines Treffers werden **nur vorhandene Werte** übernommen – ein über Steam/CheapShark geladenes Cover bleibt also erhalten, wenn du anschließend über Wikidata Genres und Erscheinungsdatum nachziehst.

---

## Backup- & Import-Kompatibilität (JSON)

- Unterstützte Spielzeit-Felder: `hours`, `hoursPlayed`, `playtimeHours`, `playtime_hours`, `minutes` (automatisch `÷ 60`), `playtimeMinutes`, `playtime_minutes`, `playtime`.
- Unterstützte Release-Felder: `releaseDate`, `released`, `releaseYear`, `year`.
- Unterstützte RAWG-Key-Felder: `rawgKey`, `apiKey` und `settings.apiKey`.
- Automatische `(PC)`-Bereinigung bei Launchern (z. B. `Steam (PC)` → `Steam`, `Own Launcher (PC)` → `Own Launcher`) und zeitstempelbasierter GOTY-Merge (`gotyUpdatedAt`) inkl. ID-Mapping.

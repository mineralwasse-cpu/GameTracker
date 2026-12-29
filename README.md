# GameTracker

Eine leichtgewichtige Single-File-Web-App zum Verwalten deiner PC- und Konsolen-Spielebibliothek – optimiert für Desktop und iPhone (PWA / Homescreen) und direkt auf GitHub Pages hostbar. Alle Daten bleiben lokal in deinem Browser (`localStorage`, Key `gametracker_v1`) und lassen sich per JSON sichern bzw. zwischen Geräten zusammenführen.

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
- **KPI-Übersicht oben:** Gesamtspielzeit (`Jahre` groß, darunter `Tage · Stunden`), Spieleanzahl (*Paid / Free*), Gesamtausgaben, Ø `€/h` (*kostenlose Spiele ausgeschlossen*) und Ø Bewertung (*unbewertete Spiele ausgeschlossen*).
- **Standard-Sortierung:** Startet mit **Last Played ↓** (zuletzt gespielt oben, Spiele ohne Datum unten). Weitere Sortierungen: *Hours, Rating, Price, €/h, Title, Year*. **Reset** springt zurück zu *Last Played ↓*.
- **Filter (Desktop-Sidebar & iPhone-Toggle):** Suche (Titel, Genre, Launcher, Notiz, Jahr), Status, Launcher, Genre, Preis (*All / Paid / Free*), *Missing Cover / Genre*, *Unrated only* und *Personal GOTY only*.
- **Kartenaufbau:**
  - **Titelzeile:** Titel → Status-Badge (*Active* = Blau, *Done* = Grün, *Dropped* = Rot, *Backlog* = Grau) → Genres (`★` markiert das Haupt-Genre) → Mehrfachkäufe / Notiz-Icon.
  - **Infozeile:** `Stunden · Rating · Preis · €/h · Launcher · 🏆 GOTY`

### 2. Backlog (Random Picker & Spin Wheel)
- Aufklappbares Auswahl-Modul direkt über deiner Backlog-Liste:
  - **Quick Roll:** Zieht sofort 1 zufälliges Spiel.
  - **Spin Wheel:** Animiertes Glücksrad mit 4 bis 12 Segmenten.
  - **Lostopf (Pool):** *Backlog*, *Unplayed (0.0 h)*, *Active*, *All Games* oder *Current Library Filter*.
  - **1-Klick-Presets:** *Dust Collector (1y+)*, *Money Pit Rescue*, *Unrated*, *Favorites Re-Play (8–10)*.
  - **Gewinner-Aktionen:** *Not Today* (entfernt das Spiel vom Rad und dreht erneut), *Open Details* und *Last Played → Today*.

### 3. Stats (Statistiken)
- **Klickbare Rankings (volles Scroll-Fenster):** *Best Value (€/h)*, *Money Pit (€/h)*, *Most Played (Hall of Fame)*, *Most Expensive* und *Low-Rated Time Sinks (≤ 5/10)*. Ein Tipp auf einen Eintrag öffnet direkt das Spiel-Detailfenster.
- **Personal GOTY / Hall of Fame:** Klickbare Übersicht öffnet die Jahres-Timeline (Top 5 je Jahr, neuestes Jahr oben). Spiele lassen sich sowohl dort als auch direkt im Detailfenster zuweisen.
- **Weitere Auswertungen:** *Rating Distribution (1–10)*, *Completion & Backlog Rate* (inkl. Geldwert im Backlog), *Paid vs. Free*, *Activity by Year*, *Durchschnitt & Median*, Kreisdiagramme (*Playtime by Primary Genre*, *Spending by Launcher*) sowie *Insights* (Bestes Genre, Best Value Genre, Ältestes/Neuestes Spiel).

### 4. Settings (Einstellungen)
- **Appearance & Language:** 5 Farbthemes (*Midnight Blue, OLED Black, Cyberpunk, Retro Terminal, Warm Ember*) und sofortige Sprachumschaltung (`English` / `Deutsch`, Standard: `English`). Deine Inhalte (Titel, Notizen, Genres, Launcher) bleiben sprachunabhängig erhalten.
- **API & NAS Sync:** RAWG API-Key speichern, JSON-Export (optional ohne API-Key) und verlustfreier JSON-Import/Merge.
- **Data Maintenance:** *Fill Missing Metadata* lädt fehlende Cover, Genres und Release-Jahre automatisch nach (**RAWG** als Hauptquelle, **Steam / CheapShark** und **Wikidata** als Fallbacks). Bereits vorhandene Angaben werden nicht überschrieben.
- **Danger Zone:** *Reset Database* leert die lokale Datenbank nach doppelter Sicherheitsabfrage (vorher JSON-Backup ziehen).

---

## Multi-Quellen-Suche im Editor

Beim Anlegen oder Bearbeiten eines Spiels steht neben dem Titel ein Quellen-Umschalter bereit (kein Proxy nötig):

| Quelle | Cover | Genres | Release-Jahr | API-Key |
| :--- | :---: | :---: | :---: | :---: |
| **RAWG** *(Standard)* | Ja | Ja | Ja | Ja |
| **Steam / CheapShark** | Ja (Steam-Header) | Nein | Nein | Nein |
| **Wikidata** | Teilweise | Ja | Ja | Nein |

Beim Anklicken eines Treffers werden **nur vorhandene Werte** übernommen – ein über Steam/CheapShark geladenes Cover bleibt also erhalten, wenn du anschließend über Wikidata Genres und Erscheinungsjahr nachziehst.

---

## Launcher & Datenpflege

- **Standard-Launcher:** `Steam`, `Blizzard`, `EA`, `Ubisoft`, `Nintendo`, `PlayStation`, `Xbox`, `Unknown`.
- **Eigene Launcher:** Über `+ Add new launcher...` dauerhaft ergänzen (auch im JSON-Export/Merge enthalten).
- **Auto-Bereinigung:** Endungen wie `(PC)` (z. B. `Steam (PC)` → `Steam`, `Own Launcher (PC)` → `Own Launcher`) werden beim Laden und Import automatisch entfernt.

---

## Backup- & Import-Kompatibilität (JSON)

- Unterstützte Spielzeit-Felder beim Import: `hours`, `hoursPlayed`, `playtimeHours`, `playtime_hours`, `minutes` (automatisch `÷ 60`), `playtimeMinutes`, `playtime_minutes`, `playtime`.
- Unterstützte RAWG-Key-Felder beim Import: `rawgKey`, `apiKey` und `settings.apiKey`.
- Beim Export werden sowohl `hours` als auch `minutes` aktuell gehalten.
- **Sicherheitshinweis:** Lasse bei Backups, die du mit anderen teilst oder hochlädst, den Haken *„Exclude RAWG API Key from export“* aktiviert.

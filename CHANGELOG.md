# Changelog

## [1.1.2] - 2026-12-29

### Fixed
- **Zeitstempelbasierter GOTY-Merge (`gotyUpdatedAt`):**
  - Jede Änderung an den Personal-GOTY-Einträgen (Setzen, Umplatzieren, Entfernen, Jahr hinzufügen/löschen sowie Spiel löschen) aktualisiert nun einen eigenen Zeitstempel `gotyUpdatedAt`.
  - Beim **JSON-Import / Merge** übernehmen neuere Backups geänderte, vertauschte oder entfernte GOTY-Plätze sauber (inkl. ID-Mapping), statt nur leere Plätze aufzufüllen.
  - Ältere Backups oder leere Exporte (z. B. von einem frisch eingerichteten Gerät mit `gotyUpdatedAt: 0`) überschreiben keine neueren lokalen GOTY-Einträge, sondern füllen höchstens leere Plätze auf.
  - Rückwärtskompatibel zu `v1.1.1`-Backups ohne `gotyUpdatedAt` (nutzt `exportedAt`, sofern GOTY-Einträge enthalten sind).

---

## [1.1.1] - 2026-12-29

### Added
- **Volles Release-Datum (`YYYY-MM-DD`) & Disc-Icon (`📀`):**
  - **Grundansicht (Karten):** Erscheinungsjahr wird jetzt mit goldener Disc (`📀 2024`) neben *Last Played* (`📅 2026-10-18`) angezeigt – klar getrennt auf einen Blick.
  - **Game-Detailfenster:** Direkt unter *Last Played* gibt es nun eine eigene, direkt editierbare **`📀 Release Date`**-Zeile mit bequemem iPhone-Datumsfeld. Das doppelte `(Jahr)` oben im Fenstertitel wurde entfernt.
  - **Editor & Metadaten-Abruf:** Add/Edit sowie RAWG, Wikidata und *Fill Missing Metadata* speichern das volle Release-Datum (`releaseDate`) und halten `releaseYear` automatisch synchron.
- **3D-Würfelanimation (~2,5 s) & Web-Audio-Sounds im Backlog-Picker:**
  - **Quick Roll:** Fliegender, hüpfender 3D-Würfel (~2,5 s) mit schnellem Titel-Durchlauf und abklingendem Würfelklappern.
  - **Spin Wheel:** Mechanischer „Klack“-Ton bei jedem Segmentwechsel (verlangsamt sich synchron zum Ausdrehen).
  - **Sieges-Fanfare & Stummschalter (`🔊 / 🔇`):** Eigener synthetisierter Retro-Fanfaren-Jingle (ohne externe Audiodateien) beim Ergebnis von Würfel und Glücksrad, plus lokal gespeicherter Mute-Button im Picker-Kopf.
- **Erweiterter Library-Filter:** *Missing Cover / Genre / Release* erfasst jetzt auch Spiele ohne Release-Datum.
- **Desktop-Tastaturkomfort:** `Enter` im Titel-Feld startet direkt die API-Suche; `Esc` schließt jeweils das oberste offene Modal.

### Fixed
- **iPhone / iOS Safari & PWA-Optimierungen:** `font-size: 16px` gegen Auto-Zoom, `color-scheme: dark`, Body-Scroll-Lock bei offenen Modals, sichere Grid-Breiten, `1 + 2 + 2`-KPI-Raster mobil, kein doppeltes Suchfeld im mobilen Filter-Panel, größere GOTY-`×`-Touch-Ziele, verzögertes `prompt()` bei `+ Add new launcher...`, stabiler JSON-Export für die iOS-PWA.
- **Logik & Datenintegrität:** Lokale Zeitzone für `Today`, konsequentes `incomingIsNewer` beim Merge, ID-Mapping für GOTY, Erhalt ungespeicherter Notizen im Detailfenster, Live-Refresh offener Statistik-Modals, sauberer Abbruch laufender Picker-Animationen, modusgetreues *Not Today*, GOTY-Vorschau auch ohne `#1`, strikter Wikidata-Videospiel-Filter im Batch-Modus, Rating-Validierung (`1–10`) sowie vollständige EN/DE-Übersetzungen.

---

## [1.1.0] - 2026-12-29

### Fixed
- **Spielzeit-Import (`minutes` → `hours`):** Erkennt `minutes`, `hours`, `playtime` u. a. und repariert bereits importierte `localStorage`-Daten automatisch.
- **RAWG API-Key aus `settings.apiKey`:** Übernimmt auch verschachtelte API-Keys und entfernt sie beim Export ohne Key aus beiden Feldern.
- **Modal-Ebenen (`z-index`):** Detailfenster öffnet sich zuverlässig über Rankings und GOTY-Timeline.

---

## [1.0.0] - 2026-12-28

### Added
- **Settings-Tab**, **Multi-Quellen-Suche** (`RAWG`, `Steam / CheapShark`, `Wikidata`), **Launcher-Dropdown** mit `(PC)`-Bereinigung, **Personal GOTY Hall of Fame**, **Backlog Random Picker & Spin Wheel**, **klickbare Stats** sowie **Mobile-Suche & Filter**.

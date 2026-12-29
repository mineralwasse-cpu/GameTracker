# Changelog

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
- **iPhone / iOS Safari & PWA-Optimierungen:**
  - `font-size: 16px` für Formularfelder auf Mobilgeräten verhindert den ungewollten iOS-Auto-Zoom.
  - `color-scheme: dark` sowie Mindestmaße für `<input type="date">` sorgen für saubere dunkle iOS-Picker ohne kollabierende Felder.
  - Body-Scroll wird bei offenen Modals gesperrt (`overscroll-behavior: contain` im Modal).
  - `.stats-grid` und `.settings-grid` nutzen `minmax(min(..., 100%), 1fr)` gegen horizontales Wackeln auf schmalen Displays; KPI-Karten auf Smartphones als `1 + 2 + 2` angeordnet.
  - JSON-Export hängt den Download-Link kurz ins DOM und verzögert `revokeObjectURL` (1 s) für zuverlässige Downloads in der iOS-PWA.
  - Doppeltes Suchfeld im aufgeklappten mobilen Filter-Panel ausgeblendet; breitere Detail-Stat-Kacheln und größere Touch-Ziele für GOTY-`×`-Buttons; verzögertes `prompt()` bei `+ Add new launcher...` verhindert Kollisionen mit dem iOS-Auswahlrad.
- **Lokale Zeitzone für `Today`:** `todayISO()` nutzt lokale Zeit statt UTC (kein Vortags-Datum mehr zwischen 00:00 und 02:00 Uhr MEZ/MESZ).
- **Sauberer JSON-Merge & GOTY-Mapping:** `incomingIsNewer` greift nun konsequent für alle Felder (ältere Backups überschreiben keine neueren lokalen Änderungen mehr), und per Titel gematchte Spiele mappen ihre IDs sauber in den GOTY-Import.
- **Detailfenster-Notizen:** Ungespeicherte Notizen gehen bei *GOTY Set/Remove* oder Wechsel in *Edit* nicht mehr verloren.
- **Live-Aktualisierung offener Statistik-Modals:** Geöffnete Ranking- und GOTY-Modals aktualisieren sich sofort, wenn ein Spiel darin bearbeitet oder gelöscht wird.
- **Picker-Animation & *Not Today*:** Laufende Rad-/Würfel-Animationen werden bei Pool-/Preset-Wechsel sauber abgebrochen; *Not Today* wiederholt den zuletzt genutzten Modus (*Quick Roll* oder *Spin Wheel*).
- **GOTY-Vorschaukarte (Stats):** Zeigt nun den ersten belegten Rang (`#1–#5`) des neuesten Jahres, auch wenn `#1` leer ist.
- **Wikidata im Batch-Modus:** Akzeptiert im automatischen Batch-Abruf nur noch echte Videospiel-Treffer (`isGame`), damit Tippfehler keine Bücher/Filme ziehen.
- **Rating-Validierung & Bereinigung:** Ungültige Bewertungen außerhalb `1–10` werden gemeldet statt still verworfen; veraltete `genre`/`primaryGenre`-Altlasten werden bereinigt; restliche englische Texte und Platzhalter im Deutsch-Modus übersetzt.

---

## [1.1.0] - 2026-12-29

### Fixed
- **Spielzeit-Import (`minutes` → `hours`):** JSON-Backups im NAS-Format speichern die Spielzeit unter dem Feld `minutes`. `normalizeGame()` und `mergeJSONFile()` lesen nun `hours`, `hoursPlayed`, `playtimeHours`, `playtime_hours`, `minutes`, `playtimeMinutes`, `playtime_minutes` sowie `playtime` und rechnen Minuten rundungsfrei in Stunden um.
- **Automatische Reparatur bestehender Daten (`localStorage`):** `loadState()` stellt bereits mit v1.0.0 importierte Spielzeiten automatisch wieder her.
- **RAWG API-Key aus `settings.apiKey`:** Übernimmt beim Laden/Import auch den verschachtelten API-Key und entfernt ihn beim Export ohne Key aus beiden Feldern.
- **Modal-Ebenen (`z-index`):** Detailfenster öffnet sich zuverlässig über Rankings und GOTY-Timeline.

---

## [1.0.0] - 2026-12-28

### Added
- **Settings-Tab** (Theme, Sprache `English`/`Deutsch`, API & NAS Sync, Batch-Metadaten-Nachpflege, Reset Database).
- **Multi-Quellen-Suche** ohne Proxy (`RAWG`, `Steam / CheapShark`, `Wikidata`).
- **Launcher-Dropdown** mit `+ Add new launcher...` und automatischer `(PC)`-Bereinigung.
- **Personal GOTY Hall of Fame** (Top 5 pro Jahr, Timeline & Schnellauswahl im Detailfenster).
- **Backlog Random Picker & Spin Wheel** (Quick Roll, Glücksrad, Pools, 1-Klick-Presets).
- **Klickbare & erweiterte Stats** sowie **Mobile-Suche & Filter**.

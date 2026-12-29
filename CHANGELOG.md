# Changelog

## [1.1.0] - 2026-12-29

### Fixed
- **Spielzeit-Import (`minutes` → `hours`):** JSON-Backups im NAS-Format speichern die Spielzeit unter dem Feld `minutes` (statt `hours` oder `playtime`). `normalizeGame()` und `mergeJSONFile()` lesen nun `hours`, `hoursPlayed`, `playtimeHours`, `playtime_hours`, `minutes`, `playtimeMinutes`, `playtime_minutes` sowie `playtime` und rechnen Minuten automatisch und rundungsfrei in Stunden um (auf 2 Nachkommastellen).
- **Automatische Reparatur bestehender Daten (`localStorage`):** Wurde das NAS-JSON bereits mit v1.0.0 importiert (`hours: 0`, während `minutes` erhalten blieb), stellt `loadState()` die Spielzeit beim ersten Neuladen automatisch wieder her – ganz ohne Pflicht zum Neuimport.
- **RAWG API-Key aus `settings.apiKey`:** `loadState()` und `mergeJSONFile()` übernehmen nun auch den verschachtelten API-Key unter `settings.apiKey` (inkl. `apiKeyUpdatedAt`), sofern lokal noch keiner gesetzt ist.
- **Synchroner Export:** Beim Speichern, Bearbeiten und Exportieren werden `hours` und `minutes` synchron gehalten (`minutes = Math.round(hours * 60)`). Die Option *„Exclude RAWG API Key from export“* entfernt den Key nun sowohl aus `rawgKey` als auch aus `settings.apiKey`.
- **Verlustfreier Merge & `deletedAt`:** Bestehende lokale Daten (Cover, Genres, Release-Jahr, Notizen, Rating, Last Played) werden beim erneuten JSON-Import nicht mehr durch leere Felder überschrieben. Einträge mit gesetztem `deletedAt` werden beim Import übersprungen.
- **Zahlenformat (`parseNum`):** Unterstützt nun sowohl deutsche (`1.250,5`) als auch englische (`1,250.5`) Zahlenformate mit Tausendertrennzeichen.
- **Modal-Ebenen (`z-index`):** Beim Antippen eines Spiels innerhalb eines Statistik-Rankings oder der GOTY-Timeline öffnet sich das Detailfenster nun korrekt **über** dem jeweiligen Fenster statt dahinter.

### Changed
- **Sync-Hinweis in den Settings:** Aktualisiert um den Hinweis auf die automatische Unterstützung von Stunden- und Minutenfeldern.
- **Rangnummern-Breite:** `.rank-num` leicht verbreitert (`28px`), damit auch dreistellige Platzierungen (`#100`–`#356`) sauber ausgerichtet sind.

---

## [1.0.0] - 2026-12-28

### Added
- **Settings-Tab** (ersetzt `NAS`) mit Themenauswahl, Sprachumschaltung (`English` / `Deutsch`, Standard `English`), API & NAS Sync, Batch-Metadaten-Nachpflege und Reset Database (doppelte Sicherheitsabfrage).
- **Multi-Quellen-Suche im Editor** ohne Proxy: `RAWG` (Standard), `Steam / CheapShark` (inkl. scharfer Steam-Header-Cover) und `Wikidata` (Genres & Release-Jahr) mit smartem Übernehmen ohne Überschreiben vorhandener Daten.
- **Launcher-Dropdown** mit festen Standards (`Steam`, `Blizzard`, `EA`, `Ubisoft`, `Nintendo`, `PlayStation`, `Xbox`, `Unknown`) und `+ Add new launcher...` sowie automatischer Entfernung von `(PC)`-Suffixen.
- **Personal GOTY Hall of Fame:** Top 5 pro Jahr als Timeline in den Stats sowie Schnellauswahl im Game-Detailfenster und `🏆`-Tag auf Karten.
- **Backlog Random Picker & Spin Wheel:** Quick Roll und animiertes Glücksrad (4–12 Felder), wählbare Pools, 1-Klick-Presets (*Dust Collector*, *Money Pit Rescue*, *Unrated*, *Favorites Re-Play*) und Aktionen (*Not Today*, *Open Details*, *Last Played → Today*).
- **Erweiterte & klickbare Stats:** Vollständige, scrollbare Listen für *Best Value*, *Money Pit*, *Most Played*, *Most Expensive* und *Low-Rated Time Sinks*, plus *Rating Distribution (1–10)*, *Completion & Backlog Rate*, *Paid vs. Free*, *Activity by Year*, *Durchschnitt & Median*, *Genre-/Launcher-Diagramme* und *Insights*.
- **Mobile-UX:** Kompakte Suchleiste und aufklappbarer Filter-Bereich (inkl. *Missing Cover / Genre*) für Smartphones.
- **Release-Jahr**-Feld (automatisch aus RAWG/Wikidata und manuell editierbar).

### Changed
- Standard-Sortierung auf **Last Played ↓** (Spiele ohne Datum am Ende).
- Overall Playtime KPI umgestellt auf **Jahre (groß) → Tage · Stunden**.
- Kartenlayout: Titelzeile `Titel · Status (Blau/Grün/Rot/Neutral) · Genres · Duplicate/Note`; Infozeile `Stunden · Rating · Preis · €/h · Launcher · 🏆 GOTY`.
- **Save Note** im Detailfenster speichert und schließt das Modal automatisch.

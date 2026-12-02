# Changelog

Format: Datum — Änderungen (Wer: Mensch/Agent). Bei jeder Feature-Änderung ergänzen (Pflicht, siehe AGENTS.md).

## 2026-12-02 — App heißt im Text „Schlaumeise App“ statt „Schlaumeise“ (Agent)

### Geändert
- `guides/smartfinch-app` (alle acht Seiten) und der Abschnitt zur App in `guides/birdnet-live/index`: Wo die App gemeint ist, steht jetzt „Schlaumeise App“ (DE) bzw. „Smartfinch App“ (EN) statt nur „Schlaumeise“/„Smartfinch“, weil „Schlaumeise“/„Smartfinch“ das ganze Projekt bzw. die Plattform bezeichnet. Betrifft Seitentitel (`index` → „Schlaumeise App“/„Smartfinch App“, `comparison` → „Schlaumeise App oder BirdNET Live?“), Beschreibungen, Überschriften, LinkCard-Titel und Fließtext
- `index` „Hintergrund“/„Background“: „Die Schlaumeise App ist Teil des Promotionsprojekts Schlaumeise …“ statt „Schlaumeise ist ein Promotionsprojekt …“; die beiden App-Namen heißen jetzt „Schlaumeise App“ und „Smartfinch App“
- Unverändert: das Wortspiel „Werde selbst zur Schlaumeise“ und Texte über das Projekt (Startseite, `home/*.mdx`, i18n)
- Durch die neuen Überschriften ändern sich die Sprungmarken der betroffenen Abschnitte (z. B. `#schlaumeise-app-oder-birdnet-live`); interne Links darauf gab es keine

## 2026-12-02 — Sidebar: Übersichts-Link der App-Anleitung (Agent)

### Behoben
- Gruppe „Schlaumeise App“ (DE) / „Smartfinch App“ (EN): Der Übersichts-Link zeigte den Seitentitel „Schlaumeise“ bzw. „Smartfinch“, weil der Titel vom Gruppennamen abweicht und der Fallback „Übersicht“/„Overview“ deshalb nicht griff. `guides/smartfinch-app/index.mdx` (DE + EN) setzt jetzt `sidebar.label`.

## 2026-12-02 — Sidebar: „Smartfinch Pi“ mit Badge „Beta“ und an erster Stelle unter Projekte (Agent)

### Hinzugefügt
- Neue Badge-Variante `beta` („Beta“ / „Beta“, `badge-warning`) für Inhalte, die man schon nutzen kann, die aber noch nicht fertig entwickelt sind: `navBadgeVariants` in `docs-navigation.ts`, `navBadge.beta` in `de.ts`/`en.ts`, Klasse in `NavBadge.astro`

### Geändert
- Gruppe „Smartfinch Pi“: Badge „Bald“ → „Beta“, weil es inzwischen Vorabversionen zum Herunterladen gibt, aber noch keine stabile Version
- Reihenfolge unter „Projekte“: „Smartfinch Pi“ steht jetzt vor „Das lauschende Vogelhaus“. Die Blätter-Links sind nicht betroffen (beide Startseiten haben `prev: false`, beide letzten Seiten `next: false`)
- `content-handbook.md` und `features.md`: Variante „Beta“ und neue Reihenfolge dokumentiert

## 2026-12-02 — Projekt „Smartfinch Pi“ auf den aktuellen Stand gebracht (Agent)

### Geändert
- `projects/project02` (DE + EN) mit dem Smartfinch-Pi-Repository abgeglichen (Nutzer-Guide `documentation/guide/`, Changelog bis 2026-12-02, UI-Texte aus `de.json`/`en.json`, Code):
  - Repository `rajsei/smartfinch-pi` → `birdnet-team/smartfinch-pi` (GitHub-Link, Download-Seite, Installationsbefehl); Lizenz des Programmcodes Apache 2.0 → MIT
  - Adressen ohne `:8080` (`http://<name>.local`, `http://10.42.0.1`); die Station läuft jetzt auf Port 80, alte Adressen mit `:8080` funktionieren weiter (Hinweis in der Fehlerbehebung)
  - Download-Seite statt `releases/latest`, solange es nur Vorabversionen gibt; Installationsbefehl mit Versionsbeispiel `v0.1.0-rc4`
  - `index`: neuer Abschnitt „Projektstand“ (Vorabversion, auf Hardware ungeprüfte Funktionen, kein Export, kein HTTPS, BirdNET irrt sich), menschliche Stimmen, neue Karte „Smartfinch aktualisieren“
  - `components`: SD-Karte A1/A2 und 14 Tage Aufbewahrung, Netzteilwerte je Modell, USB Audio Class und nur ein Mikrofon, Abschnitt „Warum das Netzteil wichtig ist“
  - `sd-setup`: Zeitzone im Imager (in Smartfinch später nicht änderbar), SSH-Empfehlung wegen Updates, die die Einstellungen nicht installieren
  - `install-script`: 32 Bit nur mit Bookworm, auf 32-Bit-Trixie bricht der Befehl ab; Update-Teil verweist auf die neue Seite
  - `first-setup`: Anmeldefenster öffnet sich meist von selbst (Captive Portal), Hinweis „Mit dem Hotspot verbunden“, Passwort wiederholen, wann der WLAN-Schritt übersprungen werden sollte, gespeichertes WLAN nicht entfernbar, empfohlene nächste Schritte inkl. QR-Codes
  - `assembly`: Mikrofon nicht dort, wo Menschen reden; Gehäuse abschließen; mehrere Stationen; Statusanzeige `BirdNET aktiv`
  - `web-interface`: neue Seite „Arten“, Statistik mit Tagesübersicht/Kalender/Verlauf, Statusanzeige, „Anpassen“, Mülleimer-Dialog, Sicherheitsanzeige von BirdNET erklärt, sechs Einstellungsbereiche (inkl. Feedback), Schutzstufen, Preset-Namen „Vollansicht“ und Zahnrad im Beamer-Preset, Artenlisten, Aufnahmen und Speicher
  - `troubleshooting`: `.local` und Android, IP-Adresse finden, Router-Problem, Client-Isolation im gemeinsamen WLAN, viele Fehlerkennungen, Unterspannung, Passwort-Reset über die Datei `smartfinch-reset`, Station komplett löschen, Problem melden
- `docs/features.md`: Eintrag „Projektseiten“ ergänzt

### Hinzugefügt
- Neue Seite `projects/project02/updating` „Smartfinch aktualisieren“ (DE + EN): Update über die Einstellungen, Meldungen, wann der Installationsbefehl nötig ist, Stationen aus dem SD-Image ohne SSH. `troubleshooting` rückt in der Sidebar auf Position 9
- Vergleich „BirdNET-Pi oder Smartfinch Pi?“ auf beiden Projektstartseiten (`project01/index` neu, `project02/index` ersetzt den bisherigen Kurzabsatz; DE + EN): Tabelle mit elf Punkten (Installation, Einrichtung, Pi Zero 2 W, Hotspot, Sprache, Internet und Daten, Schutz der Einstellungen, Gruppen, Werkzeuge, Datensicherung, Stand) und „Was passt zu dir?“. BirdNET-Pi-Angaben aus dem README von `Nachtzuster/BirdNET-Pi` (Stand 2026-12-02) und den bestehenden `project01`-Seiten

### Bekannte Einschränkungen
- GitHub antwortet für `birdnet-team/smartfinch-pi` am 2026-12-02 mit 404 (Repository nicht öffentlich oder ohne Release). Download-Links und Installationsbefehl funktionieren erst, wenn das Repository öffentlich ist und ein Release hat; `releases/latest` erst mit einer stabilen Version
- Weiterhin keine Screenshots der Smartfinch-Weboberfläche und keine Fotos eines Smartfinch-Aufbaus
- Das BirdNET-Pi-README empfiehlt inzwischen Raspberry Pi OS Trixie; `project01/sd-setup` nennt noch „Legacy, 64-bit Lite“ (Bookworm). Nicht geändert, weil der Installationsweg von `project01` nicht neu geprüft wurde

## 2026-11-04 — Sidebar: Abstand zwischen Gruppen (Agent)

### Behoben
- `docs.css`: Stehen mehrere Gruppen untereinander (z. B. „BirdNET Live“ und „Schlaumeise App“ unter Anleitungen, „Das lauschende Vogelhaus“ und „Smartfinch Pi“ unter Projekte), klebte der Kopf der nächsten Gruppe direkt am letzten Link der aufgeklappten Gruppe darüber. Jede Gruppe, die auf einen anderen Eintrag folgt, bekommt jetzt `margin-top: var(--spacing-sm)` (gilt für Haupt- und verschachtelte Menüs, Desktop und Drawer)

## 2026-11-04 — Sidebar-Badges „Neu“/„Bald“/„Archiv“, „Bald“ für Schlaumeise App und Smartfinch Pi (Agent)

### Hinzugefügt
- Sidebar-Badges wiederhergestellt (Umsetzung aus `c691dde`, die in `15e4387` wieder entfernt worden war): optionales Feld `badge` an Topics, Gruppen und Links in `docs-navigation.ts` sowie Frontmatter-Feld `sidebar.badge` für einzelne Seiten (Zod-Schema in `content.config.ts` + `types/docs.ts`; Varianten zentral in `navBadgeVariants`). Resolver (`lib/docs-navigation.ts`) liefert `badge: { variant, label }`; Label lokalisiert über die i18n-Sektion `navBadge`. `NavBadge.astro` rendert ein daisyUI-`badge badge-sm` rechtsbündig im Eintrag (Teil des zugänglichen Namens), eingebunden in `Sidebar` und `SidebarItems`
- Neue Variante `soon` („Bald“ / „Coming soon“, `badge-accent`) neben `new` („Neu“ / „New“, `badge-secondary`) und `archive` („Archiv“ / „Archive“, `badge-ghost`)
- Gruppen „Schlaumeise App“ (Anleitungen) und „Smartfinch Pi“ (Projekte) tragen das Badge „Bald“ / „Coming soon“ — beide sind noch nicht veröffentlicht (App nicht in den Stores, Smartfinch Pi ohne stabiles Release)

### Geändert
- Gegenüber `c691dde` trägt das Topic „Workshops“ kein „Archiv“-Badge (war nicht angefragt; mit `badge: "archive"` in `docs-navigation.ts` jederzeit wieder setzbar)
- `content-handbook.md` und `features.md`: Variante „Bald“ und aktuell gesetzte Badges dokumentiert

## 2026-11-04 — Anleitung „Schlaumeise App“ (guides/smartfinch-app) (Agent)

### Hinzugefügt
- Neue Anleitung `guides/smartfinch-app` zur Schlaumeise-App (EN: „Smartfinch“), DE + EN, parallel zum BirdNET-Live-Guide aufgebaut. Inhalte aus dem App-Repository `rajsei/smartfinch-live-app` (Spezifikation, ARB-Texte, Punkteregeln in `ScoringRules`) übernommen, UI-Begriffe wie in der App („Lauschen“, „Sammlung“, „Tagebuch“, „Falsch erkannt?“ …). Seiten: `index` (Vorstellung, Spielprinzip, Bereiche der App, Kindersicherheit, Hintergrund, Download-Status, FAQ), `comparison` (Abgrenzung zu BirdNET Live: Vergleichstabelle, „Warum zwei Apps?“, Entscheidungshilfe, Übergang zu BirdNET Live, Tipp für Lehrkräfte), `listening` (Lauschen/Live, Fundkarten, Testmodus, Weiterlauschen im Hintergrund, Ansagen), `stars` (sechs Stufen 50–1.000 ⭐, einmal pro Tag und Art, Boni ×2/×3, Extra-Sterne, Frühaufsteher, Beispiele, Jahreslauf, wann es keine Sterne gibt), `collection` (Sammlung und Erkunden, Filter „Nicht gezählt“, Jahreskurve), `journal` (Tagebuch, Ortsnamen, Fund zurücknehmen, Aufnahme löschen, Tag teilen), `progress` (Punkte-Bereich, Auszeichnungen, Errungenschaften, Level vom Ei bis zur Legende, Sticker), `settings` (Tipps, Einstellungen, Sicherung, Hinweise für Eltern und Lehrkräfte)
- `docs-navigation.ts`: Gruppe „Schlaumeise App“ (EN „Smartfinch App“) unter „Anleitungen“ (`expanded: true`)
- BirdNET-Live-Übersicht (DE + EN): Abschnitt „BirdNET Live oder Schlaumeise?“ mit Link auf die Vergleichsseite

### Geändert
- `docs/features.md`: neuer Eintrag „App-Anleitungen“; Einsatzorte von `MediaSection`/`Columns` nachgetragen und deren veralteter Eintrag unter „Reservierte Komponenten“ entfernt (beide werden seit den BirdNET-Live-Guides auf Content-Seiten genutzt)

### Bekannte Einschränkungen
- Noch keine Screenshots der Schlaumeise-App; als Bild dient das Logo (`SchlaumeiseLogo.svg` bzw. `SmartfinchLogo.svg`)
- Die App ist noch nicht in den Stores; die Download-Sektion verweist auf den Quellcode auf GitHub und auf BirdNET Live. Store-Links nachtragen, sobald die App veröffentlicht ist
- Header-Menü und Startseiten-Button verlinken weiterhin nur den BirdNET-Live-Guide

## 2026-11-04 — Projekt „Smartfinch Pi“ (project02) (Agent)

### Hinzugefügt
- Neues Projekt `projects/project02` „Smartfinch Pi“ (DE + EN), neutral formuliert als Grundanleitung, auf der spätere Anleitungen für Lehrkräfte und Schüler:innen aufbauen. Gleicher Seitenaufbau wie `project01` mit Projekt-Steckbrief: `index` (Übersicht, Vergleich mit BirdNET-Pi, Datenschutz/Lizenz), `components` (Checkliste `project02-components`), `sd-setup` (SD-Image aus dem GitHub-Release mit dem Raspberry Pi Imager, Imager-Screenshots aus `project01` wiederverwendet), `install-script` (Alternative: Einzeiler per SSH, Update), `first-setup` (Hotspot und Einrichtungsassistent), `assembly` (Aufstellen, verweist für Gehäuse-Beispiele auf `project01/assembly`), `web-interface` (Übersicht, Erkennungen, Statistik, Einstellungen, Passwortschutz, Presets), `troubleshooting`
- `docs-navigation.ts`: Gruppe „Smartfinch Pi“ unter „Projekte“ (`expanded: true`)

### Bekannte Einschränkungen
- Download-Links und Installationsbefehl zeigen auf `github.com/rajsei/smartfinch-pi/releases/latest`. Sie funktionieren erst, wenn das Repository öffentlich ist und es ein stabiles Release gibt (bisher nur Vorabversionen `v0.1.0-rc1` bis `rc3`)
- Noch keine Screenshots der Smartfinch-Weboberfläche und keine Fotos eines Smartfinch-Aufbaus

## 2026-07-27 — MDX-Bausteine: Checkliste, Aufzählung, Text-Bild, Spalten (Agent)

### Hinzugefügt
- `Checklist.astro`: abhakbare Liste (Checkbox + fetter Titel + eingerückte Unterpunkte). Zustand pro Punkt in `localStorage` (`checklist:<id|pfad:index>`), abschaltbar via `persist={false}`. Beim Abhaken wird nur der Titel durchgestrichen (Inhalt vor der ersten verschachtelten Liste in `.checklist__label` gewrappt; Durchstreich-Linie 2px, gedämpfte Farbe aus `--color-text`). Ersetzt die rohen `<input type="checkbox">` in `project01/components` (DE+EN)
- `NumberedList.astro`: schlichte nummerierte Aufzählung via CSS-Counter (kein Client-JS). Beschreibung eines Punkts wahlweise als Fließtext-Absatz **oder** als Unterpunkte, beide gedämpft; Gruppierungsabstand zum Titel klein gehalten (Absatz-Margins des MDX-Interpreters neutralisiert). Eingesetzt in den vier BirdNET-Live-Guides (`aru`, `point-count`, `survey`, `live`, DE+EN)
- `MediaSection.astro`: Abschnitt mit Text + Bild nebeneinander (Standard-Slot Text, `slot="image"` Bild), stapelt per **Container-Query** (≤460px Sektionsbreite; Bild darunter). Props `side` (`left`/`right`), `ratio` (`equal`/`text`/`image`, via Flex-Basis), `caption` (optionale `<figcaption>`). Noch ohne Content-Einsatz (reserviert)
- `Columns.astro`: CSS-Grid-Wrapper (`auto-fit` + `minmax`), legt Kinder nebeneinander und bricht bei Platzmangel um. Props `min` (Spalten-Mindestbreite), `align` (`start`/`stretch`). Komponiert mit `MediaSection`: deren Container-Query reagiert auf die Spaltenbreite. Noch ohne Content-Einsatz (reserviert)
- Alle vier in beiden Catch-all-Routen registriert (in MDX ohne Import); Demo-Seiten unter `src/pages/dev/`. Nur semantische Tokens (`lint:colors` grün), `npm run build` grün

### Bekannte Einschränkung
- aria-Labels von `Checklist` sind fest deutsch (wie `Steps`) — auf EN-Seiten deutsch; Lokalisierung offen

## 2026-07-14 — Sidebar: Gruppen per Config ausklappbar (Agent)

### Hinzugefügt
- `docs-navigation.ts`: optionales Flag `expanded: true` an Gruppen — die Gruppe ist dann immer ausgeklappt, nicht nur bei aktiver Kindseite. Gesetzt für „BirdNET Live" (Anleitungen) und „Das lauschende Vogelhaus" (Projekte), solange der Content-Umfang klein ist

### Geändert
- Resolver: `ResolvedNavGroupItem` trägt jetzt getrennt `active` (Teilbaum enthält die aktive Seite → steuert Topic-Auswahl) und `expanded` (nur Aufklapp-Zustand). Vorher diente `expanded` als Aktivitäts-Signal — mit dem neuen Config-Flag wäre sonst immer das erste Topic „Anleitungen" als ausgewählt markiert worden, egal welche Seite offen ist

## 2026-07-14 — Navbar-Menü verlinkt BirdNET-Live-Guide statt Startseite (Agent)

### Geändert
- `Header.astro`: das Hauptmenü (navbar-center, ab `lg` sichtbar) führt jetzt zum BirdNET-Live-Guide (`/guides/birdnet-live/` via `buildLocalizedUrl`) statt zur Startseite — die ist über das Logo/den Markennamen ohnehin erreichbar
- i18n: neuer Key `nav.birdnetLive` („BirdNET Live App", de/en); ungenutzter Key `nav.home` entfernt

## 2026-07-14 — Header-Tooltips + lokalisierte Copy-Button-Labels (Agent)

### Hinzugefügt
- **Header:** Tooltips für Hamburger (`docs.toggleNavTooltip`), Theme- und Kontrast-Toggle (`a11y.themeToggle`/`a11y.contrastToggle`) — jeweils daisyUI-`tooltip`-Wrapper-Span um den Button; Ausrichtung zum Seiteninneren (Hamburger `tooltip-right`, Toggles `tooltip-left`), damit nichts über den Viewport-Rand ragt
- Neue i18n-Keys (de/en): `a11y.themeToggle`, `a11y.contrastToggle`, `docs.toggleNavTooltip`, `docs.copyCode`, `docs.copiedCode` — die Copy-Keys dienen als aria-Label/Statuswechsel-Label der Copy-Buttons (Tooltips an Copy-Buttons und Thema-Buttons wurden erprobt und wieder verworfen)

### Geändert
- `ThemeController.astro`: hart deutsch kodierte aria-Labels durch Props (`themeToggleLabel`/`contrastToggleLabel` aus dem Dictionary via `Header.astro`) ersetzt — EN-Seiten bekommen jetzt englische Labels
- `rehype-code-block-wrapper.mjs`: hart englisch kodierte Copy-Button-Labels („Copy"/„Copied") durch Dictionary-Werte ersetzt; Locale pro Markdown-Datei aus dem Content-Pfad (`/content/docs|home/<locale>/…`), Fallback `defaultLocale`
- `CodeBlock.astro`/`Terminal.astro`: Copy-Button-Labels über `getDictionary(getLocaleFromPathname(…))` statt inline

## 2026-07-11 — Content-Ordner kebab-case + Collections auf Loader-API (Agent)

### Geändert
- **todo #15 — Content-Ordner migriert** (de+en): `knowledge_collection` → `knowledge`, `workshop_materials` → `workshops`, `guides/birdnet_live` → `guides/birdnet-live`. Topic-ID `knowledge_collection` → `knowledge` (docs-navigation + Quiz-JSON `topicId`/`relatedDoc`). Referenzen angepasst: `docs-navigation.ts` (autogenerate-Verzeichnisse), `NotFoundCard.astro`, `HomeContent.astro`, DE→EN-Link in `workshops/springschool/index.mdx`. 31 explizite Redirects in `astro.config.mjs` für alle zum Migrationszeitpunkt existierenden alten URLs (statischer Build ⇒ Meta-Refresh); bestehender `ai+bioacoustic`-Redirect zeigt direkt auf `/knowledge/…` (keine Redirect-Kette)
- **todo #16 — Collections auf Loader-API migriert**: `docs`/`home` in `content.config.ts` auf `glob()`-Loader (`type: "content"` entfernt). Entry-IDs sind jetzt Pfade ohne Dateiendung/`/index` → `getEntryDocPath` (docs-content.ts) und `getDocPath` (docs-navigation.ts) vereinfacht; `entry.render()` → `render(entry)` in beiden Catch-all-Routen. `getCollectionUnsafe`-Cast entfernt: `DocsEntry` ist jetzt `CollectionEntry<"docs">` (aus dem Zod-Schema abgeleitet statt handgepflegt); `difficulty`/`skillLevel` im Schema als Literal-Union `1 | 2 | 3`. Neue `quizzes`-Collection (`glob()` über `src/data/quizzes/**/*.json`, `quizSchema` + `validateQuizIntegrity` via `superRefine`); `src/lib/quizzes.ts` ist nur noch dünner async-Zugriff auf `getCollection("quizzes")`
## 2026-07-10 — Inline-Glossar: `Term`-Komponente (Agent)

### Hinzugefügt
- `src/components/docs/Term.astro`: verlinkt Fachbegriffe im Fließtext mit ihrem Glossareintrag; Kurzdefinition als reiner CSS-Tooltip (Hover + Tastaturfokus, `aria-describedby`/`role="tooltip"`, sr-only-Hinweis `docs.glossaryTermHint`), Klick/Tap führt zur Glossarseite. Unbekannte `id` bricht den Build ab; fehlende Übersetzung fällt aufs Default-Locale zurück. Registriert in beiden Catch-all-Routen — in MDX ohne Import nutzbar (todo #31)
- Frontmatter-Feld `definition` (optional, für `glossary/`-Einträge) in `content.config.ts` + `types/docs.ts`; alle 4 Glossareinträge (DE+EN) mit Kurzdefinition versehen
- i18n-Key `docs.glossaryTermHint` (de/en)

### Geändert
- Erste Begriffs-Erwähnungen auf `<Term>` umgestellt: project01 `pi-setup` (Betriebssystem, Konsole), `sd-setup` (Betriebssystem), `hotspot-setup` (WLAN) — jeweils DE+EN — sowie Springschool-`pi-setup` (EN, console)
- `content-handbook.md`: Frontmatter-Referenz (`definition`) + Abschnitt „Inline-Glossar (`Term`)" unter MDX-Bausteine

## 2026-07-10 — Import-Aliase `@components/*` & Co. (Agent)

### Hinzugefügt
- `tsconfig.json`: `baseUrl` + `paths` für `@assets/*`, `@components/*`, `@config/*`, `@content/*`, `@data/*`, `@i18n`/`@i18n/*`, `@layouts/*`, `@lib/*`, `@plugins/*`, `@scripts/*`, `@styles/*`, `@types/*` (Astro löst tsconfig-Aliase nativ auf, keine Vite-Konfiguration nötig); Konvention dokumentiert in `conventions.md` „Importe & Aliase" (todo #30)

### Geändert
- Alle 206 verzeichnisübergreifenden `../`-Importe in 54 Dateien unter `src/` (`.astro`, `.ts`, `.mjs`, `.mdx`) per Codemod auf Aliase umgestellt — inkl. der `../../../../../…`-Ketten in den MDX-Inhalten; Importe innerhalb desselben Teilbaums bleiben relativ (`./`). Root-`scripts/` und `astro.config.mjs` unverändert (laufen außerhalb der Vite-Pipeline)

## 2026-07-10 — Sprachumschalter nur bei existierender Übersetzung (Agent)

### Geändert
- `MainLayout.astro`: prüft vor dem Bauen von `languageSwitchHref`, ob die aktuelle Docs-Seite im Alternativ-Locale existiert (`findDocEntryBySlug` gegen die Einträge des Alternativ-Locales); Nicht-Docs-Seiten (Home, 404) gelten als beidsprachig. Ohne Übersetzung: `languageSwitchHref = null`
- `Header.astro`: Prop `languageSwitchHref` ist jetzt `string | null`; bei `null` wird der Umschalt-Button nicht gerendert — der Umschalter führt damit nie mehr auf eine 404 (bisher z. B. EN→DE auf den EN-only Springschool-Unterseiten oder DE→EN bei fehlender Übersetzung)

## 2026-07-10 — Startseiten DE/EN vereinheitlicht, „nie inline" auf der Startseite (Agent)

### Hinzugefügt
- Dictionary-Sektion `home` neu aufgebaut (de/en): `heading`, `tagline`, `ctaProject`, `ctaBirdnet`, `logoAlt` — alle sichtbaren Startseiten-Strings über i18n, nichts mehr inline (todo #32)
- `site.config.ts`: `BrandConfig.logoFull` (Wort-Bild-Marke `SchlaumeiseFull.svg`/`SmartfinchFull.svg`) für die Hero-Sektion

### Geändert
- `HomeContent.astro` neu geschrieben als gemeinsame Startseiten-Komponente beider Locales (vorher ungenutzter Alt-Stand): Hero (Überschrift, Tagline, zwei CTA-Buttons, Logo) + MDX-Fliesstext als Slot via `MdxInterpreter`; Links via `buildLocalizedUrl`, nie hart gebaut (todo #11)
- `src/pages/index.astro` (DE) und `src/pages/en/index.astro` (EN) auf dünne Wrapper reduziert (MainLayout + HomeContent + sprachspezifisches `content/home/<locale>.mdx`); Markup und Stil leben nur noch an EINER Stelle
- EN-Startseite zeigt jetzt wie DE beide CTAs („Our First Project" + BirdNET-Live-Guide); beide Ziele existieren auf Englisch

### Entfernt
- Ungenutzte Dictionary-Keys `home.title`/`home.intro` (Platzhalter aus der Anfangsphase)

## 2026-07-10 — Projekt-Steckbrief `ProjectMeta` (Agent)

### Hinzugefügt
- `src/components/docs/ProjectMeta.astro`: Steckbrief-Karte (Kachel-Grid) mit Ampel-Punkteskala (1–3) für Schwierigkeit/Computerkenntnisse, Betreuungsgrad-Badge, Kacheln für Dauer/Kosten/Alter/Ort, optionalen Werkzeug-/Lernziel-Chips und Sicherheitshinweis; Inline-SVG-Icons (Tabler, MIT), kein Client-JS
- `content.config.ts` + `types/docs.ts`: optionales Frontmatter-Objekt `project` (`difficulty`, `skillLevel`, `duration`, `cost`, `supervision`, `ageMin`, `indoorOutdoor`, `tools`, `learningGoals`, `safetyNotes`) mit Zod-Validierung beim Build
- Dictionary-Sektion `projectMeta` (de/en) — alle sichtbaren Labels über i18n, nichts inline
- `projects/project01/index.mdx` (DE + EN): `project`-Frontmatter befüllt

### Geändert
- `DocsLayout.astro` rendert `ProjectMeta` automatisch zwischen Seitenkopf und Inhalt, sobald `entry.data.project` gesetzt ist
- `todo.md` #26 und `roadmap.md` „Mittelfristig": Steckbrief-Teil als erledigt markiert; **Projekt-Übersichtsseite bleibt offen**
- `content-handbook.md`: neues Frontmatter-Feld `project` dokumentiert

## 2026-07-06 — Roadmap-/Doku-Planung erweitert (Agent)

### Geändert
- **Nur Planungsdoku, kein Code.** Neue Vorhaben aus einer kritischen Review aufgenommen.
- `roadmap.md`: „Nie inline"-Durchsetzung, Import-Alias `@components/*`, **Heimische Vögel einbinden** (mit Artenvorschlägen: Eichelhäher, Star, Buchfink, Bunt-/Kleinspecht statt der nicht-heimischen Beispiele) und „Quellen & weiterführende Links" unter „Vor dem nächsten Release"; **Projekt-Steckbrief/Projektübersicht** und **Inline-Glossar** unter „Mittelfristig"; Quiz-UI als **noch ausstehend** markiert.
- `todo.md`: neue Aufgaben #26–#32 (ProjectMeta-Steckbrief, Quellen-Sektion, Heimische Vögel, Roh-HTML→`Callout`, Import-Alias, Inline-Glossar, „nie inline" auf DE-Startseite).
- `features.md`: Quizsystem-Status auf „UI noch ausstehend" präzisiert; neue geplante Einträge „Projekt-Steckbrief & Projektübersicht", „Wissenssammlung — Quellen & weiterführende Links", „Inline-Glossar".

## 2026-06-30 — Custom 404-Seite (zweisprachig, sauber) (Agent)

### Hinzugefügt
- `src/pages/404.astro` (DE, die ausgelieferte `404.html`) + `src/pages/en/404.astro` (EN) als **echte, server-gerenderte Seiten pro Locale** — Header, Logo, Footer, Wegweiser-Links automatisch korrekt lokalisiert
- `NotFoundCard.astro`: gemeinsames Karten-Markup beider 404-Seiten (Logo, Text, Wegweiser via `buildLocalizedUrl`)
- `MainLayout`: `name="head"`-Slot für seitenspezifische `<head>`-Einträge (noindex, Redirect-Skript)
- Dictionary-Sektion `notFound` (de/en)
- `conventions.md` → i18n: neue Regeln gegen selbstgebautes Locale-Routing und clientseitiges Sprach-„Patchen"

### Geändert
- **Fix:** vorheriger Ansatz (eine `404.html`, Inhalt clientseitig auf EN umgebaut) war fehlerhaft — Navbar-Logo blieb deutsch, und naives `"/en"+pfad` erzeugte Doppel-Locales wie `/en/de/…`. Ersetzt durch: Root-404 leitet `/en/`-Besucher per Head-Skript (nur Locale-Erkennung, fester Redirect via `buildLocalizedUrl`) auf die echte `/en/404/` um

### Hinweis
- GitHub Pages liefert nur EINE `404.html`; die EN-Seite (`/en/404/`, 200-Status) ist deren Redirect-Ziel, beide tragen `noindex`. `npm run build` grün (35 Seiten), Guard clean; DE/EN, Redirect, Sprachumschalter (beide Richtungen) und Menu-Drawer im Build geprüft

## 2026-06-23 — Spacing/Radius/Line-Height vollständig tokenisiert + AGENTS-Regel (Agent)

### Hinzugefügt
- Tokens: `--spacing-3xs` (0.125rem), `--radius-xs` (0.25rem) / `--radius-sm` (0.375rem), `--line-height-tight/-snug/-normal` (1.25 / 1.4 / 1.5)
- `AGENTS.md`: neue Sektion „Styling- & Token-Regeln" — Komponenten nutzen **ausschließlich** Tokens (Farben/Abstände/Schrift/Radien/Ränder), `global.css` ist einzige Quelle

### Geändert
- Restliche hardkodierte Werte in Komponenten + `docs.css` auf Tokens **gesnappt** (≤ ~2 px Verschiebung): ~50 Spacing-Werte (Einzel + Shorthand), 7 Radien, 6 line-heights
- 10 bewusste Ausnahmen als `/* bespoke: … */` begründet (asymmetrische Callout-Paddings, Icon-Freiräume, Zeilennummern-Gutter, TOC-Einrückung, großer Abschnittsabstand); `line-height: 1/0` bleiben Resets; `border: 1px solid color-mix(currentColor…)` bewusst komponenten-relativ

### Hinweis
- Wertneutral bis auf die bewussten Snaps (alle ≤ ~2 px); Layout im Browser geprüft, `npm run build` grün, Guard clean
- Guard (`check-hardcoded-colors.mjs`) auf Spacing/Radien/Schrift/line-height erweitert — erzwingt jetzt alle Design-Tokens (Ausnahme-Marker `color-guard-ignore`/`bespoke`)

## 2026-06-23 — High-Contrast-Themes umgesetzt (Agent)

### Hinzugefügt
- Zwei daisyUI-Themes `light-contrast`/`dark-contrast` (Ziel Text/BG ≥ 7:1, Ränder ≥ 3:1, `--depth: 0`) + Rollen-Token-Deltas (`:root[data-theme="…-contrast"]`); `dark-contrast` erbt Dark über kombinierten Selektor. Schatten in High-Contrast aus, `--border-sm-transparent` sichtbar
- Head-Skript (`MainLayout`) setzt `data-mode` + `data-contrast` + zusammengesetztes `data-theme` vor dem Paint; Präzedenz: gespeichert → `prefers-contrast: more` → `prefers-color-scheme`
- `ThemeController`: **zweiter Toggle** (Kontrast), gemeinsame `apply()`-Logik, Speicherung `{mode, contrast}`

### Geändert
- `SidebarItems` aktive-Nav-Selektoren von `data-theme` auf `data-mode` (kontrast-unabhängig)
- **Fix (wichtig):** `class="theme-controller"` vom Mode-Toggle entfernt — daisyUIs `:root:has(input.theme-controller[value="dark"]:checked)` erzwang sonst das schlichte `dark`-Theme und überstimmte die zusammengesetzten Contrast-Themes (`dark-contrast` zeigte Normal-Dark-Farben). `data-theme` (Skript) ist jetzt alleinige Theme-Quelle

### Hinweis
- Im Browser verifiziert: alle vier Themes schalten korrekt **und orthogonal** (Mode × Kontrast), Persistenz ok, `npm run build` grün, Guard clean
- **Offen:** finale Markenfarbwerte (im CSS `/* unsicher */`) — neutrale Werte (Text/Fläche/Rand) sind belastbar; Kontrast von primary/accent/secondary/Feedback noch messen/justieren → #9
- Spektrogramm-Kontrast-Verstärkung bewusst separat (K4)

## 2026-06-23 — High-Contrast-Plan aktualisiert + Entscheidungen festgelegt (Agent)

### Geändert
- `docs/theme-plan.md` auf den aktuellen Token-Stand umgeschrieben (war veraltet: beschrieb die längst erledigte Vereinheitlichung + entfernte Tokens `--color-white/black`, `--color-gray-1…7`). Jetzt fokussierter High-Contrast-Umsetzungsplan auf Basis der `--color-*`-Architektur
- **Entscheidungen für #6b festgelegt:** (1a) vier volle daisyUI-Themes `light/dark/light-contrast/dark-contrast`; Ziele ≥ 7:1 Text/BG, ≥ 3:1 Ränder; `prefers-contrast: more` als Default + zweiter Toggle; Schatten aus (`--depth:0`, `--global-shadow*`→none, sichtbares `--border-sm-transparent`); Auflösungs-Präzedenz gespeichert → prefers-contrast → prefers-color-scheme; Spektrogramm-Kontrast separat
- Konkreter Farbwert-Entwurf im Plan (neutrale Werte gesetzt, Markenfarben als `/* unsicher */` zur finalen Festlegung markiert)
- `todo.md` #6b + `architecture.md` (Styling) nachgezogen

## 2026-06-23 — Farb-Tokens auf `--color-`-Präfix vereinheitlicht (Agent)

### Geändert
- **Konvention (daisyUI):** alle eigenen Farb-Rollen-Tokens tragen jetzt das `--color-`-Präfix. Repo-weiter Rename (60 Dateien): `--text*`→`--color-text*`, `--accent-subtle/-strong`→`--color-accent-*`, `--border-base/-subtle`→`--color-border-*`, `--state-*`→`--color-state-*`, `--scrim-*`→`--color-scrim-*`, `--surface-*`→`--color-surface-*`, `--spec-*`→`--color-spec-*` (inkl. JS-Lesestellen in `scripts/spectrogram/{axes,file,mic}.ts`)
- **`--accent`-Alias entfernt** — Komponenten nutzen direkt daisyUIs `var(--color-accent)`
- **Surface-Merge:** `--color-surface-*` ist jetzt **kanonisch im `@theme`** (vorher doppelt: `--surface-*` in `:root` + Bridge); eine Definition, Utilities `bg-surface-*` bleiben
- Nicht umbenannt (bewusst): Nicht-Farben (`--spacing-*`, `--font-*`, `--radius-*`, `--border-sm/-m`, `--shadow-*`) und der Komponenten-Namespace `--docs-*`
- Guard-Meldung, `conventions.md`, `architecture.md` nachgezogen. Wertneutral, Build grün

## 2026-06-23 — Radius-Tokens (Slice 3) + Token-Cleanup (Agent)

### Hinzugefügt
- `--radius-md: 0.75rem` (mittlerer Radius). `border-radius`-Literale migriert: `999px`→`--radius-pill`, `0.5rem`→`--radius-control`, `0.75rem`→`--radius-md` (wertneutral), `0.65rem`→`--radius-md` (Snap ~1,6 px). Mini-Radien (0.15–0.45 rem, 7px) bewusst bespoke

### Entfernt
- 4 tote Tokens aus `global.css`: `--global-header-bg`, `--global-header-border` (von `--surface-header` abgelöst), `--color-fixed-black`, `--border-strong` (Ex-`--color-border-high`)

## 2026-06-23 — Spacing- & Typografie-Tokens (Slices 6/7) (Agent)

### Hinzugefügt
- **Spacing-Skala** `--spacing-2xs…2xl` (0.25/0.5/0.75/1/1.5/2/3 rem) im `@theme`-Block → nutzbar als `var(--spacing-md)` und als Utilities (`p-md`, `gap-sm`, `m-lg`)
- **Typografie-Tokens** (theme-invariant): `--font-size-xs/sm/base/md/lg/xl` + Heading-`clamp()` `--font-size-h1/h2/h3`; `--font-weight-medium/semibold/bold/extrabold`

### Geändert
- Komponenten-`<style>`-Blöcke + `docs.css`: literale `font-weight` → Tokens (wertneutral); `font-size` → Tokens (Body-Skala konsolidiert vormals 0.72–0.95-Streuung, Snaps ≤ ~0,8 px); einzelne On-Scale-Abstände (`gap`/`padding`/`margin` = 0.25/0.5/0.75/1/1.5/2/3 rem) → `var(--spacing-*)`

### Hinweis
- Bewusst **nicht** tokenisiert: bespoke Einzelwerte (0.65, 1.2, 2.7 rem …) und Shorthand-Magic-Numbers (gehören nicht in eine Skala), `font-size: 0.9em` (relativ für Inline-Code), `font-size: 0` (Reset). `npm run build` grün
- Doku: `architecture.md` (Styling-Schichten), `todo.md` #6b/#9

## 2026-06-23 — Semantische Farb-Tokens vollständig durchgezogen (Agent)

### Geändert
- **Text & Akzent:** alle Komponenten von Alt-Aliassen (`--color-base-content*`, `--color-accent*`) auf semantische Rollen-Tokens (`--text`/`--text-strong`/`--text-muted`/`--text-on-accent`, `--accent`/`--accent-subtle`/`--accent-strong`) umgestellt; tote Aliasse aus `global.css` entfernt
- **Flächen:** verbliebene rohe `--color-base-100/200/300` in Komponenten auf `--surface-panel`/`--surface-page`/`--surface-header` migriert; neue Tokens `--surface-inset` (versenkte Medienflächen) und `--text-inverted` (Schrift auf aktiver Nav)
- **Surface-Utilities:** `@theme`-Bridge in `global.css` spiegelt die Surface-Rollen in den `--color-*`-Namespace → Tailwind-Utilities `bg-surface-page/-panel/-header/-inset` (eine Quelle, theme-aware, auch als `var(--surface-*)` nutzbar)
- **Border:** `--color-border`/`--color-border-low` umbenannt zu `--border-base`/`--border-subtle` (+ `--border-strong`); kollidiert bewusst **nicht** mit daisyUIs Breiten-Token `--border: 1px`
- **Scrims/Schatten:** hardcodierte `rgb()`-Overlays tokenisiert (`--scrim-drawer`, `--scrim-modal`, `--shadow-dropdown`), `docs.css`-Dopplung aufgelöst, toter Fallback im Picker entfernt

### Hinzugefügt
- Guard `scripts/check-hardcoded-colors.mjs` (`npm run lint:colors`): scannt Komponenten + `docs.css` auf Hex/`rgb()`/`--palette-*`/`--color-base-*`; Ausnahme via Zeilen-Kommentar `color-guard-ignore`
- Pre-Commit-Hook `.githooks/pre-commit` (aktiv via `core.hooksPath`) + CI-Workflow `.github/workflows/lint-colors.yml`
- `docs/conventions.md`: CSS-Farbregel auf semantische Tokens präzisiert (+ Guard-Verweis)

### Hinweis
- Rein wertneutral (Tokens zeigen auf dieselben Werte) — kein optischer Diff; `npm run build` grün. `src` enthält außerhalb `global.css` keine hardcodierten Farben mehr (einzige erlaubte Ausnahme: JS-Fallbacks in `scripts/spectrogram/axes.ts`)

## 2026-06-16 — Spektrogramm-Visualisierung umgesetzt (Agent)

### Hinzugefügt
- Datei-Modus `AudioSpectrogram.astro` und Live-Modus `MicSpectrogram.astro` (+ gemeinsamer `SpectrogramColorPicker.astro`) in `src/components/docs/`
- Gemeinsamer Client-Kern `src/scripts/spectrogram/`: `config.ts` (SSOT), `colormap.ts` (5 Paletten), `core.ts`, `axes.ts` (lineare Frequenzachse 0–20 kHz + Zeitachse), `progress.ts` (3-Phasen-Strich 0→2/3→Ende), `settings.ts` (globale Palette via localStorage + Pub/Sub), `raster.ts`, `file.ts`, `mic.ts` (5-s-Fenster, zeitbasiertes Scrollen), `colors-ui.ts`
- Build-Vorberechnung `scripts/spectrogram/`: `spectrogram-core.mjs` (eigene Radix-2-FFT/STFT, .spec-Rasterformat) + `precompute-spectrograms.mjs` (MP3→PCM→Raster, Hash-Cache; Decoder: mpg123-decoder → ffmpeg-Fallback → sauberes Überspringen)
- `src/types/spectrogram.ts`; i18n-Section `spectrogram` in `de.ts`/`en.ts`
- `package.json`: devDependency `mpg123-decoder`, npm pre-scripts (`predev`/`prebuild` → `spectrograms`); `.gitignore`: generiertes `src/assets/audio/spectrograms/`

### Geändert
- `audiosample.mdx` (de): alle 12 `<audio>` durch `<AudioSpectrogram>` ersetzt (behebt zugleich die doppelten `id`s), Rätsel-Vögel bewusst ohne Label; neue Sektion „Sieh deine eigene Stimme“ mit `<MicSpectrogram>`

### Hinweis
- FFT per Sinus-Test verifiziert (Peak im erwarteten Bin); TypeScript der Module typgeprüft. `npm run build` muss auf dem Zielsystem laufen (im Sandbox nicht möglich: Windows-`node_modules` ohne Linux-Rollup-Binary, Registry gesperrt). Zuvor einmal `npm install` (zieht `mpg123-decoder`).

## 2026-06-16 — Planungsdokument Spektrogramm-Visualisierung (Agent)

### Hinzugefügt
- `docs/spectrogram-plan.md`: vollständiger Architektur-/Strukturplan (Live-Mikrofon + Datei-Modus). Festlegungen: zwei Komponenten + gemeinsamer TS-Kern; Datei-Modus als zur Build-Zeit vorberechnetes, farbneutrales dB-Raster (A2); JS-MP3-Decoder als Build-`devDependency`; lineare Frequenzachse 0–20 kHz (anpassbar); beschriftete Achsen; globaler Farb-Picker; Fortschrittsstrich in 3 Phasen
- Einträge in `features.md` (📋 geplant), `roadmap.md`, `todo.md`

## 2026-06-13 — Audio komprimiert, Workshops in Navigation, Pfad-Altlasten beseitigt (Agent)

### Geändert
- Alle 10 WAV-Dateien nach MP3 (160 kbps) konvertiert, alle Audiodateien auf kebab-case-ASCII-Namen (`WeißkehlammerÜbungslied.wav` → `weisskehlammer-uebungslied.mp3`): `src/assets/audio/` von 8,1 MB auf 3,7 MB; bestehende MP3s nur umbenannt (kein erneutes Enkodieren). Referenzen in `audiosample.mdx` und `voegel-basiswissen.json` angepasst
- Neues Navigations-Topic „Workshops“ (Gruppe „Spring School 2026“, `workshop_materials/springschool`) — die Seite war zuvor verwaist
- `workshop_materials/springschool/overview.mdx`: toter `hero:`-Frontmatter-Block (nicht im Schema, wurde verworfen — Seite war faktisch leer) durch echten Seiteninhalt ersetzt; hartkodierter `/schlaumeise/en/…`-Link auf nicht existierende EN-Seite entfernt

### Entfernt
- `src/plugins/rehype-base-path-assets.mjs`: war nie eingebunden; nach der astro:assets-Migration gibt es keine hartkodierten Basis-Pfade mehr, die es korrigieren könnte — damit ist src/ komplett frei von `/schlaumeise/…`-Hardcodes

## 2026-06-13 — Artefakte eines fehlerhaften Merges entfernt (Agent)

### Entfernt
- `src/pages/en/[...slug].astro` und `src/lib/docs/navigation.ts`: Reste einer anderen, inkompatiblen Architektur (anderes `DocsLayout`-Props-Schema, `resolveDocsNavigation`, Loader-API-`render`). Die Route kollidierte mit `[locale]/[...slug].astro` (bedient `/en/…` bereits) und brach den Build bei `/en/impressum/`
- Doppelte `docs`-Blöcke in `de.ts`/`en.ts` (Keys `toggleSidebar`, `closeSidebar` … gehörten zur entfernten Route; JS behält bei doppelten Keys den zweiten — die echten Labels `toggleNav`/`closeNav` wären zur Laufzeit verloren gegangen)
- Weitere unreferenzierte Dateien derselben Fremd-Architektur: `components/docs/PageToc.astro`, `components/docs/Sidebar.astro`, `components/docs/SidebarItems.astro`, `components/docs/TopicIcon.astro`, `config/navigation.ts` (Duplikate zu `ui-elements/Sidebar*`, `DocsTOC`, `config/docs-navigation.ts`)
- Totes Prop `showSidebarToggle` aus `Header.astro`/`MainLayout.astro` (wurde durchgereicht, aber nirgends ausgewertet; einziger Setzer war die entfernte Route)

## 2026-06-12 — Theme-System überarbeitet (Agent)

### Hinzugefügt
- Zwei Custom-daisyUI-Themes „light“ (Standard) und „dark“ mit Markenfarben aus dem Schlaumeise-Logo (Meisen-Blau, Meisen-Gelb, Violett-Akzent) inkl. `color-scheme` pro Theme; eingebaute Themes deaktiviert (`themes: false`)
- Inline-Skript im `<head>` von `MainLayout`: setzt das Theme vor dem ersten Paint — kein Aufblitzen des falschen Themes mehr
- Versioniertes Speicherformat `schlaumeise:theme:v1` (`{mode, contrast}`) mit Migration vom alten `theme`-Key; Kontrast-Feld für die geplanten High-Contrast-Themes vorbereitet (Vorlage am Ende von `global.css`, todo #6b)

### Geändert
- `ThemeController`: nur noch Toggle-UI + Speichern (Auflösung übernimmt das Head-Skript)
- `site.config.ts`: `defaultTheme` von „cupcake“ (war toter Wert, wurde immer überschrieben) auf „light“
- Projekt-Tokens in `global.css` umgedreht: Light liegt jetzt auf `:root` (vorher Dark — dadurch mischten sich beim ersten Paint helle daisyUI- und dunkle Projekt-Farben), Dark via `[data-theme="dark"]`
- `--color-gray-7` auch im Dark-Theme definiert (war nur in Light vorhanden — latenter Bug, betraf u. a. `.audio`)

## 2026-06-12 — Content-Datei umbenannt + Namenskonvention (Agent)

### Geändert
- `knowledge_collection/ai+bioacoustic.md` → `ai-and-bioacoustic.md` (das `+` in der URL war ein Encoding-Risiko); Redirect von der alten URL in `astro.config.mjs`
- Neue Konvention in `docs/conventions.md`: Content-Dateinamen sind englisch und in allen Sprachversionen identisch (nur Inhalte werden übersetzt) — einzige Bestandsausnahme: `impressum.mdx`

## 2026-06-12 — Platzhaltertext in survey.mdx ersetzt (Agent)

### Geändert
- `guides/birdnet_live/survey.mdx`: daisyUI-Template-Platzhalter („Box Office News!“, Lorem ipsum, funktionsloser „Get Started“-Button) durch echten Survey-Beschreibungstext ersetzt; Button → Anker-Link zur Anleitung; `h1` → `h2` (Seite hatte zwei h1, a11y); Hero nicht mehr bildschirmfüllend (`min-h-screen` → `rounded-box`); redundanten Satz unter dem Hero entfernt (identisch mit Overview-Hero); Hero-Bild responsiv gemacht (`w-full h-auto` zusätzlich zu `max-w-sm` — vorher Overflow auf schmalen Screens)

## 2026-06-12 — site-Option gesetzt (Agent)

### Geändert
- `astro.config.mjs`: `site: "https://rajsei.github.io"` ergänzt (GitHub Pages; Base `/schlaumeise` unverändert) — die Sitemap wird damit beim Build erzeugt, absolute URLs sind korrekt

## 2026-06-12 — Bildmigration zu astro:assets (Agent)

### Geändert
- Alle 64 Inhaltsbilder von `public/images/` nach `src/assets/images/` verschoben (Struktur erhalten) — Bilder laufen jetzt durch die Astro-Bildoptimierung (WebP, Größenanpassung, Hashing)
- `ImageCarousel`, `LinkCard`, `RevealImage`: Bild-Props akzeptieren jetzt `string | ImageMetadata`; bei importierten Bildern wird `<Image>` aus `astro:assets` mit Breitenbegrenzung gerendert (Carousel 1024 px, RevealImage 800 px, LinkCard 640 px)
- `sd-setup.mdx` (17 Bilder), `hotspot-setup.mdx` (13 Bilder): Markdown-Bilder von hartkodierten `/schlaumeise//images/…`-Pfaden auf relative Pfade umgestellt (automatische Optimierung)
- `project01/index.mdx`, `assembly.mdx`: Carousel-Bilder und LinkCard-Vorschaubilder auf Imports umgestellt
- `audiosample.mdx`: `RevealImage` erhält importierte Bilder direkt (`ImageMetadata`) statt `.src`-Strings
- `guides/birdnet_live/index.md` und `survey.md` nach `.mdx` konvertiert (URLs unverändert): Hero-Hintergrund bzw. Hero-Bild nutzen jetzt importierte Assets; Survey-Bild hat jetzt einen Alt-Text (war ohne)
- Doku aktualisiert: `content-handbook.md` (neue Bild-Anleitung), `AGENTS.md` (Bildregel), `features.md`, `roadmap.md`, `todo.md`, `analysis.md`

### Verifiziert
- `npm run build` (Windows, 2026-06-12): 23 Seiten gebaut, 44 Bilder optimiert — Gesamtgröße der Inhaltsbilder von ~29,5 MB auf ~2,2 MB reduziert (≈ 93 %), keine Fehler

### Offen
- Platzhalter-Text in `survey.mdx` („Box Office News!“) ersetzen — als TODO #21 erfasst

## 2026-06-12 — Projekt-Audit & Aufräum-Refactoring (Agent)

### Hinzugefügt
- Projektdokumentation unter `docs/`: analysis, architecture, conventions, content-handbook, quiz-handbook, features, roadmap, todo, changelog
- `AGENTS.md` mit verbindlichen Regeln für KI-Agenten
- `.gitignore`
- Quiz-Datenmodell: `src/lib/quiz-schema.ts` (Zod + Typen), `src/lib/quizzes.ts` (Loader mit Build-Validierung), Beispiel `src/data/quizzes/de/voegel-basiswissen.json`
- Footer: Impressum-Link und EU-Förderlogo (EFRE/ESF) inkl. i18n-Keys `footer.*`
- Content-Schema: optionale Felder `category` und `tags` (wurden zuvor stillschweigend verworfen)

### Geändert
- `README.md`: Starter-Template durch echte Projektbeschreibung ersetzt
- `package.json`: Name `schlaumeise` gesetzt
- Header: totes Mobile-Dropdown (Trigger war auskommentiert) entfernt
- Footer: daisyUI-Platzhalter (tote Links ohne `href`) entfernt; `--sl-color-white`-Altlast korrigiert

### Entfernt
- Müll-Dateien im Root: `{console.error(e)`, `clipboard`, `tmp-guides.html`, `astro-dev.*.log`
- Leere, ungenutzte Dateien `src/content/about_us.mdx`, `src/content/index.mdx`
- Tote Navigationslinks `/services` und `/contact` (404) inkl. Dictionary-Keys `nav.parent/services/contact`
- `DropdownNavItem`-Einbindung im Header (Komponente bleibt als reserviert erhalten)

### Offen
- Build-Verifikation auf Windows (`npm run build`) — Sandbox konnte keine nativen Binaries laden

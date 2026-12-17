# 🕒 Glass Scheduler Card für Home Assistant

Eine moderne, eigenständige Lovelace-Karte im **3D-Glas-Design** zur komfortablen Verwaltung von Zeitplänen und Schaltuhren in Home Assistant – optimiert für Wand-Tablets, Smartphones und Desktop.

---

## ✨ Highlights & Funktionen

* **100 % eigenständig:** Keine zusätzlichen Frontend-Add-ons (kein `card-mod`, `button-card` oder `glass-card`) erforderlich.
* **Intuitives 3D-Scrollrad:** Einstellung von Uhrzeiten über ein touchfreundliches Scrollrad im Apple-Stil.
* **Astro-Steuerung:** Schalten zu **Sonnenaufgang** oder **Sonnenuntergang** inklusive minutengenauem Offset (`−180` bis `+180` Minuten).
* **Mehr-Zeiten-Pläne (`Zeitplan`):** Beliebig viele Zeitfenster pro Gerät in einer einzigen Schaltuhr kombinieren (ideal für Heizpläne, z. B. `07:00 – 16:00 → 17 °C`, `16:00 – 21:00 → 20 °C`).
* **Breite Geräte-Unterstützung:** Rollos (`cover`), Heizung/Klima (`climate`), Licht (`light`), Steckdosen (`switch`), Lüftung (`fan`), Sollwert-Helfer (`number`, `input_number`), Auswahlfelder (`select`, `input_select`), Media-Player (`media_player`), Szenen (`scene`) und Skripte (`script`).
* **Intelligente Übersicht:** Aktive Schaltuhren werden automatisch oben und chronologisch nach dem nächsten Schaltzeitpunkt sortiert; ab zwei Uhren erscheinen automatisch Filter-Pills (`Alle`, `Aktiv`, sowie nach Bereichen).

---

## 📋 Voraussetzungen

In Home Assistant muss die Integration **[Scheduler Component](https://github.com)** (über HACS) installiert und eingerichtet sein.

---

## 🚀 Installation

### Weg 1: Über HACS (empfohlen)
1. Öffne in Home Assistant **HACS**.
2. Klicke oben rechts auf das **Drei-Punkte-Menü (`⋮`) → Benutzerdefinierte Repositories**.
3. Füge die URL dieses GitHub-Repositories ein, wähle als Kategorie **Dashboard** und klicke auf **Hinzufügen**.
4. Suche in HACS nach **Glass Scheduler Card**, klicke auf **Herunterladen** und lade dein Dashboard anschließend neu (`Strg + F5`).

### Weg 2: Manuelle Installation
1. Kopiere die Datei `glass-scheduler-card.js` in deinen Home-Assistant-Ordner `/config/www/`.
2. Öffne **Einstellungen → Dashboards → `⋮` → Ressourcen → + Ressource hinzufügen**:
   * **URL:** `/local/glass-scheduler-card.js`
   * **Ressourcentyp:** `JavaScript-Modul`
3. Lade dein Dashboard anschließend einmal komplett neu (`Strg + F5`).

---

## ⚙️ Konfiguration im Dashboard (YAML)

Füge auf deinem Dashboard eine neue **Manuelle Karte** hinzu und passe die Optionen nach Wunsch an:

### Minimale Konfiguration (zeigt alle unterstützten Geräte)
```yaml
type: custom:glass-scheduler-card
title: Schaltuhren
```

### Erweiterte Konfiguration (gefiltert nach Raum oder Gewerk)
```yaml
type: custom:glass-scheduler-card
title: Rollos & Heizung
height: 624px
transparent: false
accent_color: '#0A84FF'
include:
  - cover
  - climate.wohnzimmer
  - light.flur
exclude:
  - cover.dachfenster_alt
```

### Alle verfügbaren Optionen

| Option | Standard | Beschreibung |
| :--- | :--- | :--- |
| `title` | `Schaltuhren` | Überschrift oben links in der Karte. |
| `height` | `624px` | Feste Höhe der Karte (mit internem Scrollbereich bei vielen Uhren). |
| `transparent` | `false` | Bei `true` wird der Kartenhintergrund transparent (ideal für eigene Hintergründe). |
| `accent_color` | `#0A84FF` | Akzentfarbe für aktive Schalter, Wochentage und Buttons (Hex-Code). |
| `include` | *alle unterstützten Domains* | Liste von Domains (z. B. `cover`, `light`) oder einzelnen Entitäten (`climate.kuche`), die angezeigt und gesteuert werden sollen. |
| `exclude` | `[]` | Liste einzelner Entitäten oder Schaltuhren, die ausgeblendet werden sollen. |

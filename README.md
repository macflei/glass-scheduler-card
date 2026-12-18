# 🕒 Glass Scheduler Card für Home Assistant

Eine moderne, eigenständige Lovelace-Karte im **3D-Glas-Design** zur komfortablen Verwaltung von Zeitplänen und Schaltuhren in Home Assistant – optimiert für Wand-Tablets, Smartphones und Desktop.

---

## ✨ Highlights & Funktionen

* **Tags & Profile (`tag`):** Trenne Zeitpläne sauber nach Situationen (z. B. `alltag`, `ferien`, `urlaub`), selbst wenn sie exakt dieselben Geräte steuern – inklusive automatischer Zuweisung beim Erstellen neuer Uhren sowie farblich abgestimmten Tag-Badges im Kartenkopf und direkt neben der Uhrzeit auf jeder Kachel.
* **Gruppen-Aktionen (Mehrere Geräte pro Schaltuhr):** Füge einer Schaltuhr per **„+ Weiteres Gerät hinzufügen“** beliebig viele kompatible Geräte derselben Kategorie hinzu (z. B. mehrere Lampen oder Rollos gleichzeitig schalten).
* **Live-Test & Duplizieren im Editor:** Teste jede eingestellte Aktion direkt über **„▶ Testen“** am Gerät oder erstelle per **„Kopieren“** mit einem Klick eine exakte Vorlage einer bestehenden Schaltuhr.
* **Optionaler Master-Schalter (`show_header_toggle`):** Schalte über einen eigenen Hauptschalter im Kartenkopf alle Schaltuhren einer Karte gleichzeitig ein oder aus.
* **All-in-One-Zeitpläne (`Zeitplan`):** Kombiniere beliebig viele Zeitabschnitte in einer einzigen Schaltuhr – pro Abschnitt wahlweise als feste **Uhrzeit** oder als **Sonnenauf- / -untergang** (inkl. Minuten-Versatz und **„Frühestens um / Spätestens um“**-Zeitgrenzen) sowie mit oder ohne automatische Rückschaltung am Block-Ende.
* **100 % eigenständig:** Keine zusätzlichen Frontend-Add-ons (kein `card-mod`, `button-card` oder `glass-card`) erforderlich.
* **Intuitives 3D-Scrollrad:** Einstellung von Uhrzeiten über ein touchfreundliches Scrollrad im Apple-Stil.
* **Astro-Steuerung:** Schalten zu **Sonnenaufgang** oder **Sonnenuntergang** inklusive minutengenauem Offset (`−180` bis `+180` Minuten).
* **Breite Geräte-Unterstützung:** Rollos (`cover`), Heizung/Klima (`climate`), Licht (`light`), Steckdosen (`switch`), Lüftung (`fan`), Sollwert-Helfer (`number`, `input_number`), Auswahlfelder (`select`, `input_select`), Media-Player (`media_player`), Szenen (`scene`) und Skripte (`script`).
* **Intelligente Übersicht, Live-Countdown & Sortierung:** Aktive Schaltuhren stehen automatisch ganz oben und zeigen den nächsten Schaltzeitpunkt inklusive sich selbst aktualisierender Restzeit an (deaktivierte Uhren folgen darunter alphabetisch); ab zwei Uhren erscheinen automatisch Filter-Pills (`Alle`, `Aktiv`, sowie nach Bereichen).

---

<img width="1669" height="942" alt="Sample" src="https://github.com/user-attachments/assets/1f593cf9-b3c0-40db-a1ff-d30c87c52ed2" />


---

## 📋 Voraussetzung (einmalig vorab)

Diese Karte ist die Oberfläche – im Hintergrund sorgt die kostenlose Erweiterung **Scheduler Component** dafür, dass die Schaltzeiten zuverlässig ausgeführt werden.

1. Öffne in Home Assistant links in der Seitenleiste **HACS**.
2. Tippe oben in die Suchleiste **Scheduler Component** ein und klicke darauf.
3. Klicke unten rechts auf **Herunterladen** und bestätige mit **Herunterladen**.
4. **Wichtig:** Starte Home Assistant danach einmal neu (**Einstellungen → System → oben rechts auf das Ein/Aus-Symbol → Home Assistant neu starten**).
5. Gehe nach dem Neustart auf **Einstellungen → Geräte & Dienste → + Integration hinzufügen**, suche nach **Scheduler** und füge sie hinzu.

---

## 🚀 Installation der Karte über HACS (empfohlen)

1. Kopiere diesen Repository-Pfad `https://github.com/macflei/glass-scheduler-card`
2. Öffne in deinem Home Assistant links in der Seitenleiste **HACS**.
3. Klicke oben rechts auf die **drei Punkte (`⋮`)** und wähle **Benutzerdefinierte Repositories**.
4. Im Pop-up-Fenster:
   * Füge bei **Repository** genau den Pfad `https://github.com/macflei/glass-scheduler-card` ein.
   * Wähle bei **Typ / Kategorie** den Punkt **Dashboard** aus.
   * Klicke auf **Hinzufügen** und schließe das Fenster wieder.
5. Tippe nun oben in die HACS-Suchleiste **Glass Scheduler Card** ein und klicke auf den Eintrag.
6. Klicke unten rechts auf **Herunterladen** und bestätige das Pop-up erneut mit **Herunterladen**.
7. Lade dein Home Assistant im Browser einmal komplett neu (am PC mit **`Strg + F5`**, am Tablet/Handy die App einmal komplett schließen und neu öffnen).

---

## 🖥️ Karte auf deinem Dashboard anzeigen (ganz ohne YAML!)

1. Öffne dein gewünschtes Dashboard und klicke oben rechts auf das **Stift-Symbol (✏️)**, um den Bearbeitungsmodus zu starten.
2. Klicke unten rechts auf **+ Karte hinzufügen**.
3. Suche nach **Glass Scheduler Card** (oder scrolle in der Kartenauswahl nach unten) und klicke sie an.
4. Es öffnet sich direkt der **grafische Konfigurator** mit Live-Vorschau:
   * Gib oben deinen gewünschten **Kartentitel** ein (z. B. *„Meine Schaltuhren“* oder *„Heizung Wohnzimmer“*).
   * Wähle bei Bedarf deine **Akzentfarbe**, **Höhe** oder einen **transparenten Hintergrund**.
   * Klicke an, welche **ganzen Bereiche** (z. B. *Rollos*, *Licht*) oder **einzelnen Geräte** (über das Suchfeld) in dieser Karte angezeigt werden sollen.
5. Klicke unten rechts auf **Speichern** und oben rechts auf **Fertig** – ab sofort kannst du über das **`+`** in der Karte deine ersten Schaltuhren anlegen!


---

### ⏱️ Deine erste Schaltuhr anlegen
* Klicke in der Karte oben rechts auf **`+`**.
* Wähle oben einen der vier Modi: **Uhrzeit** (per 3D-Scrollrad), **Aufgang** oder **Untergang** (mit Minuten-Offset) oder **Zeitplan** (mehrere Zeitfenster pro Tag).
* Lege **Wochentage**, **Gerät** und **Aktion** fest und tippe auf **Fertig**.
* **Bearbeiten oder Löschen:** Tippe einfach eine bestehende Schaltuhr direkt auf der Karte an.


---

> **💡 Praxis-Tipp: `Uhrzeit` vs. `Zeitplan`**
> * **Tab `Zeitplan` (mit Start & Ende, z. B. `07:00 – 08:00`):** Bei Steckdosen (`switch`), Lichtern (`light`) und Rollos (`cover`) schaltet Home Assistant am Ende eines Zeitfensters automatisch wieder aus (bzw. fährt das Rollo zu). Für einen Tagesbetrieb (z. B. `07:00 – 08:00` und `09:00 – 10:00` eingeschaltet) reicht also **ein einziger Zeitplan** mit zwei Einschalt-Blöcken. Bei Heizung/Klima bleibt die eingestellte Solltemperatur hingegen bestehen, bis der nächste Zeitabschnitt einen neuen Wert setzt.
> * **Tab `Zeitplan` mit Haken „Ohne automatisches Ausschalten am Ende“:** Blendet die Endzeit aus – ideal, um beliebig viele einzelne Schaltbefehle (z. B. `07:00 Einschalten`, `08:30 Ausschalten`, `18:00 Einschalten`) ohne automatische Gegenaktion in **einer einzigen Schaltuhr** zu sammeln.
> * **Astro + Zeitgrenzen direkt im `Zeitplan`:** Jeder Abschnitt im `Zeitplan` lässt sich einzeln auf **Uhrzeit**, **🌅 Aufgang** oder **🌇 Untergang** umstellen – inklusive Minuten-Versatz (`-180` bis `+180` Min.) und optionaler Grenze (**„Frühestens um“** / **„Spätestens um“**), z. B. *„10 Min. vor Sonnenaufgang, aber spätestens um 08:00 Uhr“*.
> * **Tab `Uhrzeit` / `Aufgang` / `Untergang`:** Ideal für schnelle, einzelne Schaltbefehle ohne mehrstufigen Tagesplan.


---


## ⚙️ Erweiterte Konfiguration (optional)

Wenn du mehrere Karten für verschiedene Räume oder Gewerke anlegen möchtest, kannst du die Geräte über `include` und `exclude` gezielt eingrenzen:

```yaml
type: custom:glass-scheduler-card
title: Rollos & Heizung
tag: ferien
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

Alle Optionen lassen sich bequem über den **visuellen Karten-Editor** in Home Assistant einstellen oder direkt per YAML definieren:

| Option | Typ | Standard | Beschreibung |
| :--- | :--- | :--- | :--- |
| `type` | `string` | **Pflichtfeld** | Muss `custom:glass-scheduler-card` sein. |
| `title` | `string` | `'Schaltuhren'` | Überschrift im Kartenkopf. |
| `tag` | `string` | `''` *(leer)* | Optionales Profil-Etikett (z. B. `alltag`, `ferien`, `urlaub`). Zeigt nur Schaltuhren mit diesem Tag an, weist es neuen Uhren automatisch zu und blendet farbige Tag-Badges ein. Bleibt das Feld leer, werden nur ungetaggte Standard-Uhren angezeigt. |
| `show_header_toggle` | `boolean` | `false` | Blendet im Kartenkopf links neben dem `+` einen Master-Schalter ein, mit dem alle Schaltuhren dieser Karte gleichzeitig ein- oder ausgeschaltet werden können. |
| `accent_color` | `string` | `'#0A84FF'` | Akzentfarbe (Hex-Code) für aktive Schalter, Buttons, Filter-Pills und Tag-Badges. |
| `height` | `string` | `'624px'` | Feste Kartenhöhe (z. B. `'624px'`) oder `'auto'` für flexible Höhe. |
| `transparent` | `boolean` | `false` | Blendet den dunklen Glashintergrund sowie Rahmen und Schatten der Hauptkarte aus (`true` / `false`). |
| `include` | `list` | Alle unterstützten Domains | Liste der erlaubten Domains (z. B. `cover`, `climate`, `light`), Wildcards (`*heizung*`) oder einzelnen Entitäts-IDs (`climate.wohnzimmer`). |
| `exclude` | `list` | `[]` | Liste der Domains, Wildcards oder Entitäts-IDs, die trotz `include` ausgeblendet werden sollen. |

🕒 Glass Scheduler Card für Home Assistant (by macflei & KI)

Eine moderne, eigenständige Lovelace-Karte im 3D-Glas-Design zur komfortablen Verwaltung von Zeitplänen und Schaltuhren in Home Assistant – optimiert für Wand-Tablets, Smartphones und Desktop.

✨ Highlights & Funktionen

• 100 % eigenständig: Keine zusätzlichen Frontend-Add-ons (kein card-mod, button-card oder glass-card) erforderlich.
• Intuitives 3D-Scrollrad: Einstellung von Uhrzeiten über ein touchfreundliches Scrollrad im Apple-Stil.
• Astro-Steuerung: Schalten zu Sonnenaufgang oder Sonnenuntergang inklusive minutengenauem Offset (−180 bis +180 Minuten).
• Mehr-Zeiten-Pläne (Zeitplan): Beliebig viele Zeitfenster pro Gerät in einer einzigen Schaltuhr kombinieren (ideal für Heizpläne, z. B. 07:00 – 16:00 → 17 °C, 16:00 – 21:00 → 20 °C).
• Breite Geräte-Unterstützung: Funktioniert direkt mit Rollos (cover), Heizung/Klima (climate), Licht (light), Steckdosen (switch), Lüftung (fan), Sollwert-Helfern (number, input_number), Auswahlfeldern (select, input_select), Media-Playern (media_player), Szenen (scene) und Skripten (script).
• Intelligente Übersicht: Aktive Schaltuhren werden automatisch oben und chronologisch nach dem nächsten Schaltzeitpunkt sortiert; ab zwei Uhren erscheinen automatisch Filter-Pills (Alle, Aktiv, sowie nach Bereichen).

📋 Voraussetzungen

In Home Assistant muss die Integration Scheduler Component (über HACS) installiert und eingerichtet sein.

🚀 Installation

1. Datei ablegen:
Kopiere die Datei glass-scheduler-card.js in deinen Home-Assistant-Ordner /config/www/ (z. B. nach /config/www/own_glass_card_scripts/glass-scheduler-card.js).
2. Dashboard-Ressource hinzufügen:
	• Öffne in Home Assistant Einstellungen → Dashboards.
	• Klicke oben rechts auf das Drei-Punkte-Menü (⋮) → Ressourcen.
	• Klicke unten rechts auf + Ressource hinzufügen:
		• URL: /local/own_glass_card_scripts/glass-scheduler-card.js
		• Ressourcentyp: JavaScript-Modul
	• Lade das Dashboard anschließend einmal komplett neu (Strg + F5 bzw. Browser-Cache leeren).

⚙️ Konfiguration im Dashboard (YAML)

Füge auf deinem Dashboard eine neue Manuelle Karte hinzu und passe die Optionen nach Wunsch an:

Minimale Konfiguration (zeigt alle unterstützten Geräte)

yaml
type: custom:glass-scheduler-card
title: Schaltuhren
Verwende Code mit Vorsicht.

Erweiterte Konfiguration (gefiltert nach Raum oder Gewerk)

yaml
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
Verwende Code mit Vorsicht.

Alle verfügbaren Optionen


Option	Standard	Beschreibung
title
	Schaltuhren	Überschrift oben links in der Karte.
height
	624px	Feste Höhe der Karte (mit internem Scrollbereich bei vielen Uhren).
transparent
	false	Bei true wird der Kartenhintergrund transparent (ideal für eigene Hintergründe).
accent_color
	#0A84FF	Akzentfarbe für aktive Schalter, Wochentage und Buttons (Hex-Code).
include
	alle unterstützten Domains	Liste von Domains (z. B. cover, light) oder einzelnen Entitäten (climate.kuche), die angezeigt und gesteuert werden sollen.
exclude
	[]	Liste einzelner Entitäten oder Schaltuhren, die ausgeblendet werden sollen.
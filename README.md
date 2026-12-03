# Cherry Tools 🍒

Softwaremodule für Home Assistant mit grafischem Signallaufplan – eingerichtet im eigenen Panel, ohne YAML.

* **Präsenzerkennung** mit Kurzzeitpräsenz („Adaptives Licht“): kurz durchgelaufen ⇒ kurz Licht, Präsenz bestätigt ⇒ an bis
  Präsenzende – mit jedem Bewegungsmelder. Eine gemeinsame Lichtschwelle (Lux-Sensor oder Schätzung aus Sonnenstand und Wetter).
* **Raumtemperaturregelung als Modulkette**: Sollwertmanager (Komfort/ECO, Fenster, Vorgabe, Manuell, „Wer hat entschieden?“),
  Temperatursturz, PID-Regler mit Sprungversuch und Parameterempfehlung, PWM mit Ventilmodell und Totzeiten.
* **Raumsimulation** mit Regelgenauigkeit angelehnt an EN 15500, **Scheduler**, **Binding**, **MQTT**, **KNX ⇄ MQTT**,
  **JUNG BT Mesh** und das Display **ESP480p**.

## Installation über den Marketplace (Home Assistant 2026.11 oder neuer)

1. **Einstellungen → Marketplace → ⋮ → Add from link** und `https://github.com/gerlachmichael/CherryTools-Release` eintragen,
   Kategorie *Integration*.
2. **Cherry Tools** installieren.
3. **Einstellungen → Geräte & Dienste → Integration hinzufügen → Cherry Tools**. In der Seitenleiste erscheint „Cherry Tools“.

Updates zeigt Home Assistant danach wie bei jeder anderen Integration an.

## Installation von Hand

Unter [Releases](https://github.com/gerlachmichael/CherryTools-Release/releases) `cherry_tools.zip` herunterladen, den Inhalt
nach `/config/custom_components/cherry_tools/` entpacken (dort muss `manifest.json` liegen) und Home Assistant neu starten.

## Voraussetzungen

* Home Assistant OS oder Container auf **amd64** (PC, VM, NUC) oder **aarch64** (Raspberry Pi 3/4/5 mit 64-Bit-System).
* Der Programmcode ist kompiliert und passt zur **Python-Version** von Home Assistant. Welche das ist, steht in den Release-Notizen
  und in `BUILD_INFO.txt`. Wechselt Home Assistant die Python-Version, erscheint ein neues Release.

## Hinweise

* Dieses Repository enthält nur die fertigen Releases; der Quellcode wird privat entwickelt.
* Nutzung auf eigene Verantwortung, ohne Gewähr. Cherry Tools schaltet Licht, Heizung und andere Geräte – bitte Einstellungen
  prüfen, bevor es echte Anlagen steuert.
* Fehler und Wünsche bitte unter [Issues](https://github.com/gerlachmichael/CherryTools-Release/issues).

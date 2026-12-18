# Errata zum Make STM32-Special

Hier sammeln wir Korrekturen und Ergänzungen zum Make-Sonderheft **STM32-Special**.

## Seite 19 – Fehlerhafte Verdrahtung von Blue Pill und ST-Link

Im Kasten **„Reihenfolge der Pins beachten“** ist die Verkabelung zwischen der Blue Pill und dem ST-Link in **Bild 9** fehlerhaft dargestellt.

**Bitte verwendet nicht die im Heft abgebildete Verdrahtung.**

Die folgende Abbildung zeigt die korrekte Verbindung:

![Korrekte Verkabelung von Blue Pill und ST-Link](doc/stlink-bluepill-korrektur.svg)

### Korrekte Pinbelegung

| ST-Link | Blue Pill |
| ------- | --------- |
| 3,3 V   | 3V3       |
| GND     | GND       |
| SWDIO   | DIO       |
| SWCLK   | CLK       |

**Wichtig:** Achtet beim Anschließen auf die tatsächliche Pinbelegung eures ST-Link-Adapters. Die Anordnung der Anschlüsse kann je nach Modell abweichen.

Wir bitten um Entschuldigung für den Fehler.

### Seite 66 – Die Bluepill als VGA-Spielkonsole, Bild 3

Das vertikale Synchronisationssignal (VSync, Pin 14 des VGA-Anschlusses, violette Leitung) muss mit PB6 statt mit PB8 der Bluepill verbunden werden. Der Anschluss des horizontalen Synchronisationssignals (HSync) an PA9 ist korrekt.

### Seite 94 – USB und Echtzeituhr

**Schlecht lesbare Pinbeschriftungen:** Die Beschriftungen der Bluepill-Anschlüsse sind in der abgedruckten Fritzing-Abbildung nur schwer zu erkennen.

Eine höher aufgelöste Version des Verdrahtungsbildes steht [hier auf GitHub](12-USB-und-Echtzeituhr/echtzeituhr_breadboard_1.png) zur Verfügung.


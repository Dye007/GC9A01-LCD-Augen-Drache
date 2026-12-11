# GC9A01-LCD-Augen-Drache
GC9A01-LCD-Augen Drache


## Anleitung

Animierte Babydrachen-Augen für einen klassischen ESP32 und zwei runde GC9A01-SPI-Displays mit 240 × 240 Pixeln. Pupille und goldene Iris bewegen sich in dieselbe Richtung, jeweils mit eigener Bewegungskurve. Beide Displays zeigen denselben Blick.

[**Aktuelle Einbau-Firmware herunterladen**](./ESP32-GC9A01-Babydrache-Einbau.zip) · [Bebilderte PDF-Anleitung](./Babydrachen-Augen-Kurzanleitung.pdf) · [PDF mit GitHub-Link](./Babydrachen-Augen-Kurzanleitung-mit-GitHub.pdf)

### Displays anschließen

Den ESP32 vor dem Verkabeln vom USB trennen. Die fünf Leitungen aus der Tabelle jeweils mit **beiden** Displays verbinden.

| An beiden GC9A01 | Am ESP32 | Kabelfarbe in der Anleitung |
| --- | --- | --- |
| VCC | 3V3 | Orange |
| GND | GND | Gelb |
| SCL | D18 / GPIO18 | Grün |
| SDA | D23 / GPIO23 | Blau |
| DC | D27 / GPIO27 | Lila |

Die **CS-Leitungen getrennt** anschließen. Die Steckerposition gilt von vorne betrachtet.

| Stecker am Display | CS am ESP32 |
| --- | --- |
| Links | D25 / GPIO25 |
| Rechts | D26 / GPIO26 |

RST darf bei den gezeigten Modulen mit Pull-Widerständen frei bleiben. Die Einbau-Firmware dreht die Displays gegensinnig um 90°. Stehen beide Bilder auf dem Kopf, die CS-Kabel an D25 und D26 bei abgezogenem USB-Kabel tauschen.

### Firmware unter Windows aufspielen

1. Das Einbau-ZIP vollständig entpacken und den ESP32 mit einem USB-Datenkabel anschließen.
2. `Flashen.cmd` im entpackten Ordner starten. Den erkannten COM-Port übernehmen oder bei mehreren Geräten den passenden Port aus der Liste wählen.
3. Mit `j` bestätigen. Der Flash-Vorgang ersetzt die vorhandene Firmware. Nach dem Neustart startet die Animation automatisch.

Falls esptool fehlt, Python installieren und im Terminal `python -m pip install esptool` ausführen. Wenn der Port belegt ist, den seriellen Monitor schließen.

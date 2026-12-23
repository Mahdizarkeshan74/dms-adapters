# DMS-ADAPTER

Dieses Repository enthält das KiCad-10-Projekt einer kleinen Adapterplatine. Sie verbindet einen DMS-Sensor (Dehnungsmessstreifen) mit einem Messverstärker. Der Sensor kann in Vierleitertechnik oder in Sechsleitertechnik angeschlossen werden.

## Vierleitertechnik und Sechsleitertechnik

Ein DMS-Sensor ist meistens eine Wheatstone-Brücke. Der Messverstärker versorgt die Brücke mit einer Spannung (Speisung) und misst eine sehr kleine Spannung zurück (Messsignal). Das Messsignal ist proportional zur Speisespannung, die wirklich am Sensor ankommt.

### Vierleitertechnik

Der Sensor hat vier Leitungen:

- zwei für die Speisung: +US und -US
- zwei für das Messsignal: +UD und -UD

Durch die Speiseleitungen fließt Strom. Deshalb fällt am Widerstand des Kabels ein Teil der Spannung ab, und am Sensor kommt weniger Spannung an. Der Messverstärker bemerkt das nicht und zeigt einen etwas zu kleinen Wert an. Der Kabelwiderstand ändert sich außerdem mit der Temperatur.

**Beispiel:** Bei einer 350-Ω-Brücke und 10 m Kabel mit 0,14 mm² Querschnitt haben die beiden Speiseleitungen zusammen etwa 2,5 Ω. Das Messsignal wird dadurch um etwa 0,7 % kleiner.

### Sechsleitertechnik

Der Sensor hat zusätzlich zwei Fühlerleitungen: +UF und -UF. Sie messen die Speisespannung direkt am Sensor. Durch die Fühlerleitungen fließt fast kein Strom, deshalb gibt es dort fast keinen Spannungsabfall. Der Messverstärker kennt so die echte Spannung am Sensor und gleicht den Verlust im Kabel aus.

### Vergleich

| | Vierleitertechnik | Sechsleitertechnik |
|---|---|---|
| Leitungen | 4 | 6 |
| Speisung (US) | ja | ja |
| Messsignal (UD) | ja | ja |
| Fühlerleitungen (UF) | nein | ja |
| Spannungsabfall im Kabel | wird nicht ausgeglichen | wird ausgeglichen |
| Geeignet für | kurze Kabel | lange Kabel und genaue Messungen |

## Einstellung auf der Platine

| Sensor | Jumper JP1 (+UF/+US) | Jumper JP2 (-UF/-US) |
|---|---|---|
| Vierleitertechnik | geschlossen | geschlossen |
| Sechsleitertechnik | offen | offen |

Bei der Vierleitertechnik verbinden die Jumper die Fühlereingänge auf der Platine mit der Speisung. So bleiben die Fühlereingänge des Messverstärkers nicht offen. Der Spannungsabfall im Kabel zwischen Sensor und Platine wird dabei nicht ausgeglichen.

## Pinbelegung

| Signal | Bedeutung | Pin am Sub-D 15 HD |
|---|---|---|
| +US | Speisung + | 3 |
| -US | Speisung - | 2 |
| +UD | Messsignal + | 5 |
| -UD | Messsignal - | 10 |
| +UF | Fühlerleitung + | 8 |
| -UF | Fühlerleitung - | 7 |

Die Pinbelegung ist je nach Messverstärker verschieden. Vor dem Anschließen immer mit dem Handbuch des Geräts vergleichen.

## Dateien

- `DMS_Adapter.kicad_pro`: Projektdatei (diese Datei in KiCad öffnen)
- `DMS_Adapter.kicad_sch`: Schaltplan
- `DMS_Adapter.kicad_pcb`: Platinenlayout
- `DMS_Adapter.kicad_prl`: lokale Einstellungen

## Status

Die Platine ist fertig entwickelt. Schaltplan und Layout sind abgeschlossen.

## Autor 

Entwickelt von Mahdi Zarkeshan 


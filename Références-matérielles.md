## Carte électronique

Le micrologiciel est conçu pour fonctionner sur une carte [Arduino MEGA 2560](https://store.arduino.cc/arduino-mega-2560-rev3), ou tout autre clone. Dans notre cas, il s'agit de la carte [Joy-It 2560 R3](https://www.gotronic.fr/art-carte-joy-it-2560-r3-25502.htm).

- [Schéma de raccordement - Arduino MEGA 2560](https://content.arduino.cc/assets/Pinout-Mega2560rev3_latest.pdf)
- [Fiche technique - Arduino MEGA 2560](https://www.robotshop.com/media/files/pdf/arduinomega2560datasheet.pdf)
- [Fiche technique - ATmega640](https://ww1.microchip.com/downloads/en/DeviceDoc/ATmega640-1280-1281-2560-2561-Datasheet-DS40002211A.pdf)
- [Fiche technique - Joy-It 2560 R3](https://joy-it.net/files/files/Produkte/ARD-Mega2560R3/ARD-Mega2560R3%20Manual%20(A7).pdf)

Broche | Type | Attribution
--- | --- | ---
0 | RX | Entrée MIDI
20 | SDA | Signal MOSI pour CNAs
21 | SCL | Signal SCK pour CNAs
22 | Numérique | LED 1
23 | Numérique | Signal GATE pour VCO 8
24 | Numérique | LED 2
25 | Numérique | Signal GATE pour VCO 7
26 | Numérique | LED 3
27 | Numérique | Signal GATE pour VCO 6
28 | Numérique | LED 4
29 | Numérique | Signal GATE pour VCO 5
30 | Numérique | LED 5
31 | Numérique | Signal GATE pour VCO 4
32 | Numérique | LED 6
33 | Numérique | Signal GATE pour VCO 3
34 | Numérique | LED 7
35 | Numérique | Signal GATE pour VCO 2
36 | Numérique | LED 8
37 | Numérique | Signal GATE pour VCO 1
40 | Numérique | Interrupteur d'activation de l'allocation de voie selon le canal MIDI
41 | Numérique | Signal SS pour CNA 4
42 | Numérique | Interrupteur de sélection du mode de priorité
43 | Numérique | Signal SS pour CNA 3
45 | Numérique | Signal SS pour CNA 2
47 | Numérique | Signal SS pour CNA 1
A8 | Analogique | Potentiomètre de sélection du mode de polyphonie

## Convertisseurs numérique-analogique

Les signaux GATE, étant carrés, sont générés avec huit broches numériques. Les signaux CV sont générés par l'intermédiare de quatre convertisseurs numérique-analogique MCP4822, commandés via une interface périphérique sérielle (SPI).

- [Fiche technique - MCP4822](https://ww1.microchip.com/downloads/en/DeviceDoc/20002249B.pdf)
- [Documentation - Bibliothèque `SPI`](https://www.arduino.cc/en/reference/SPI)
- [Documentation - Bibliothèque `MCP48xx`](https://www.arduino.cc/reference/en/libraries/mcp48xx-dac-library/)

## Clavier MIDI

Le clavier MIDI utilisé lors du développement est un [Roland A-500PRO](https://www.roland.com/fr/products/a-500pro/), mais seule la sortie MIDI de ce clavier est considérée.

- [Fiche technique - Roland](https://www.roland.com/fr/support/by_product/a-500pro/brochures/2fcdcffb-ff09-4d5c-9238-61610cdc4c69/)
- [Spécifications MIDI](https://www.midi.org/specifications)
- [Documentation - Bibliothèque `SoftwareSerial`](https://www.arduino.cc/en/Reference/softwareSerial)
- [Documentation - Bibliothèque `MIDI`](https://github.com/FortySevenEffects/arduino_midi_library)

### Contrôles MIDI

Contrôle | Identifiant | Type
-------- | ----------- | ----
B1 | 80 | Interrupteur
B2 | 81 | Interrupteur
B3 | 82 | Interrupteur
B4 | 83 | Interrupteur
R1 | 74 | Potentiomètre
R2 | 71 | Potentiomètre
R3 | 65 | Potentiomètre
R4 |  2 | Potentiomètre
R5 |  5 | Potentiomètre
R6 | 76 | Potentiomètre
R7 | 77 | Potentiomètre
R8 | 78 | Potentiomètre
R9 | 10 | Potentiomètre
S1 | 73 | Potentiomètre à glissière
S2 | 75 | Potentiomètre à glissière
S3 | 72 | Potentiomètre à glissière
S4 | 91 | Potentiomètre à glissière
S5 | 92 | Potentiomètre à glissière
S6 | 93 | Potentiomètre à glissière
S7 | 94 | Potentiomètre à glissière
S8 | 95 | Potentiomètre à glissière
S9 | 97 | Potentiomètre à glissière

Outre l'implémentation d'une politique d'allocation des voies, la fonctionnalité première de l'interface MIDI-VCO est de pouvoir définir un potentiel en fonction d'une hauteur musicale donnée, avec une contrainte d'accordage de l'ensemble des notes possibles.

## Composants

Voici la chaîne des composants intervenant dans cette conversion :

![Chaîne des composants](images/composants-midi.svg)

### Le clavier MIDI

Le clavier MIDI envoie des messages définis selon le [protocole MIDI](https://www.midi.org/specifications). Ces messages correspondent à des notes de l'échelle chromatique, dont la hauteur, en demi-tons, est spécifiée par un nombre entier codé sur 7 bits. Il y a donc 128 notes différentes possibles. Arbitrairement, ces notes vont entre le Do -1 et le Sol 9.

C-1 | A0  | A1  | A2  | A3  | A4  | A5  | A6  | A7  | A8  | A9  | G9
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---
  0 |   9 |  21 |  33 |  45 |  57 |  69 |  81 |  93 | 105 | 117 | 127

La variation de hauteur (également appelée *pitch-bend*) est un modificateur de la valeur de la hauteur d'une note par translation. L'intensité relative de cette variation est codée sur un entier signé de 14 bits (donc entre -8192 et 8191). L'intervalle de cette variation est définissable, en nombre de demi-tons, par la constante `PITCH_BEND_RANGE`. Par défaut, cette valeur vaut 2, indiquant que l'on peut donc atteindre 2^14 valeurs entre -2 et +2 demi-tons.

### Le Convertisseur numérique-analogique

Ce composant est commandé numériquement. Il accepte comme consigne un nombre entier codé sur `N` bits. Dans notre cas, `N` vaut 12, permettant donc une consigne entre 0 et 4095.

Le convertisseur émet en sortie un signal entre 0V et `DAC_VMAX`, proportionnel à la consigne. Dans notre cas, `DAC_VMAX` vaut 4,096V. La résolution est donc de 1mV.

### L'Amplificateur

L'amplificateur permet de multiplier le signal en sortie du convertisseur numérique-analogique avant de le passer à l'oscillateur. Il permet d'atteindre un intervalle de potentiels plus large que le convertisseur seul, permettant donc de jouer plus de notes.

Nous nommerons le coefficient multiplicateur de cet amplificateur `AMP_GAIN`. Dans notre cas, ce coefficient vaut environ 1,84.

### L'Oscillateur

L'oscillateur est commandé par le signal CV, qui n'est autre qu'un potentiel appliqué en entrée du composant. Cette tension définit la note qui sera jouée. Les basses fréquences sont associées aux faibles potentiels, les hautes fréquences aux hauts potentiels.

L'oscillateur dispose d'un **accordeur** pour effectuer des translations en fréquence, mais l'écart entre deux notes reste fixe : 1V/octave, soit environ 83mV par demi-ton.

## Conversion

La tâche consiste donc à convertir une hauteur définie comme un nombre de demi-tons entre 0 et 127 en une tension où l'écart entre les notes reste fixe.

### Plage de valeurs

Pour une hauteur `h` donnée en nombre de demi-tons, nous souhaitons donc avoir une tension de `h/12` en sortie de l'amplificateur, soit une tension de `h/12/AMP_GAIN` en sortie du convertisseur. La consigne s'exprimant en millivolts, nous rajoutons enfin un facteur 1000.

```cpp
int pitch_to_voltage(byte pitch) {
    double voltage = (double) pitch / 12.0 / AMP_GAIN;
    if (voltage > DAC_VMAX) {
        voltage = DAC_VMAX;
    }
    return (int) (1000 * voltage);
}
```

Cela permet de représenter `12 * DAC_VMAX * AMP_GAIN` écarts d'un demi-ton. Dans notre cas, cela correspond à 90 écarts, soit un peu plus de 7 octaves.

### Décalage MIDI

Telle quelle, la fonction de conversion ne permet de considérer que les valeurs de hauteur entre 0 et 90. Les valeurs supérieures sont artificiellement ramenées à 90. Dans certains cas (d'appareils MIDI peu contrôlable), on peut souhaiter décaler la fenêtre de ces valeurs. On considère donc une constante `MIDI_MIN_PITCH` indiquant la première valeur de hauteur à considérer, en demi-tons.

```cpp
int pitch_to_voltage(byte pitch) {
    double voltage = (double) (pitch - MIDI_MIN_PITCH) / 12.0 / AMP_GAIN;
    if (voltage < 0) {
        voltage = 0;
    } else if (voltage > DAC_VMAX) {
        voltage = DAC_VMAX;
    }
    return (int) (1000 * voltage);
}
```

### Variation de hauteur

Voici enfin la dernière version de cette fonction de conversion, prenant en compte l'information de variation de hauteur.

```cpp
int pitch_to_voltage(byte pitch, int bend) {
    double bent_pitch = (double) pitch + (double) bend * PITCH_BEND_RANGE / 8192.0;
    double voltage = (bent_pitch - MIDI_MIN_PITCH) / 12.0 / AMP_GAIN;
    if (voltage < 0) {
        voltage = 0;
    } else if (voltage > DAC_VMAX) {
        voltage = DAC_VMAX;
    }
    return (int) (1000 * voltage);
}
```

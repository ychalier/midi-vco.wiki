Le micrologiciel gère huit voies d'oscillateurs. Chaque voie est **monophonique** : une seule note peut être jouée dessus. En gérant convenablement l'assignation des notes aux voies, il est possible de simuler un comportement général **polyphonique**, où plusieurs notes différentes peuvent être jouées en même temps.

## Groupes de voies

### Modes de polyphonie

Au maximum, huit notes peuvent être jouées en même temps : une sur chaque voie. À l'inverse, une seule note peut être jouée sur les huit voies en même temps. Plusieurs modes de fonctionnement sont donc possibles. Ci-dessous la liste des modes implémentés.

Mode | Description
--- | ---
Monophonique | Un seul groupe de huit voies
Duo-phonique | Deux groupes de quatre voies
Quadro-phonique | Quatre groupes de deux voies
Octo-phonique | Huit groupes d'une voie

La fonction d'allocation des voies a donc pour tâche, en fonction du mode choisi, de sélectionner un groupe de voie lorsqu'une note vient d'être jouée.

### Masques de voies

Une implémentation efficace est nécessaire pour garantir une latence faible pour le traitement du signal MIDI. Un bon moyen de représenter un groupe de voies est d'utiliser un masque d'un octet, dans lequel le i*ème* bit est mis à 1 si la voie fait partie du groupe. Quelques exemples :

- Dans le mode monophonique, il n'y qu'un seul groupe, dont le masque est `0b11111111`.
- Dans le mode quadro-phonique, les quatre groupes ont pour masque `0b11000000`, `0b00110000`, `0b00001100` et `0b00000011`.

Cette représentation permet de représenter n'importe quelle partition des voies. Elle n'est pas optimale d'un point de vue mémoriel, mais nous privilégions ici la rapidité de manipulation à la taille mémoire.

### Gestion de la mémoire

Lorsque l'utilisateur sélectionne un mode, le nombre de groupe et leur masques changent. Cela provoque des opérations mémoires qui peuvent être couteuses en temps d'exécution (allocation dynamique de mémoire, ré-initialisation de paramètres, …). Heureusement, nous connaissons le nombre maximal de groupes : huit. En effet, un groupe doit contenir au minimum une voie, et les voies de deux groupes différents doivent êtres distinctes. Nous pouvons donc initialiser dès le début huit groupes. Selon le mode sélectionné, certains ne sont pas utilisé : leur masque est tout simplement mis à 0.

## Filtrer les canaux MIDI

Si l'interface MIDI-VCO est utilisée avec un séquenceur MIDI simulant plusieurs instruments (en général on utilise alors un canal par instrument), il peut être intéressant de réserver certaines voies à certains canaux MIDI.

### Masques de canaux

Chacun des huit groupes de voies est donc également muni d'un masque de canaux MIDI. Son fonctionnement est similaire au masque de voie : le i*ème* bit est mis à 1 si le canal 1 est autorisé sur ce groupe. Le masque possède donc une taille de 16 bits, pour les 16 canaux MIDI.

Lorsque le filtrage par canal est désactivé, les masques de canaux sont mis à `0xFFFF`. Ils acceptent donc tous les canaux.

### Nouveaux modes de polyphonie

Lorsque le filtrage par canal est activé, la définition des groupes en fonction du mode change.

Mode | Description
--- | ---
Monophonique | Un seul groupe de huit voies, assigné au canal 1
Duo-phonique | Un groupe de quatre voies pour le canal 1, et un groupe de quatre voies pour le canal 2
Quadro-phonique | Deux groupes de deux voies pour le canal 1, et deux groupes de deux voies pour le canal 2
Octo-phonique | Un groupe de deux voies pour le canal 1, idem pour les canaux 2, 3 et 4

## Allocation des voies

Une fois ces groupes définis, lorsqu'une note doit être jouée :

- Parmi les groupes acceptant le canal de cette note, si l'un est libre, on lui assigne la note.
- Si aucun n'est libre, une règle de priorité défini la marche à suivre.

Règle | Description
--- | ---
Priorité au premier | Les notes déjà en place sont prioriaitres ; la nouvelle note est donc ignorée.
Remplacer le premier | La note est assignée de force au groupe actif depuis le plus longtemps.
Remplacer le dernier | La note est assignée de force au groupe actif depuis le moins longtemps.
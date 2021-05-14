Bienvenue sur le wiki de `midi-vco` !

## Contenu

- [Références matérielles](https://github.com/ychalier/midi-vco/wiki/R%C3%A9f%C3%A9rences-mat%C3%A9rielles)
- [Conversion du MIDI en tension](https://github.com/ychalier/midi-vco/wiki/Conversion-du-MIDI-en-tension)
- [Politique d'allocation des voies](https://github.com/ychalier/midi-vco/wiki/Politique-d'allocation-des-voies)
- [Carte des entrées](https://github.com/ychalier/midi-vco/wiki/Carte-des-entr%C3%A9es)

## Feuille de route

Statut | Tâche | Date
------ | ----- | ----
✅ | Test du contrôle des convertisseurs numériques analogiques | 2021-04-12
✅ | Test du contrôle des signaux GATE | 2021-04-12
✅ | Test de la communication MIDI avec le clavier | 2021-04-19
✅ | Conception du protocole d'allocation des voies | 2021-04-20
✅ | Implémentation de la variation de hauteur | 2021-04-21
✅ | Conception de l'interface utilisateur | 2021-04-21
✅ | Test du protocole d'allocation des voies | 2021-04-29
✅ | Test de l'interface utilisateur | 2021-04-29
✅ | Intégration du mode paraphonique | 2021-05-03
✅ | Intégration du séquenceur | 2021-05-08
✅ | Intégration de l'arpégiateur | 2021-05-09
✅ | Test de l'arpégiateur | 2021-05-13
✅ | Test du séquenceur | 2021-05-13
✅ | Test du mode paraphonique | 2021-05-13
✅ | Implémentation du mode *hold* pour l'arpégiateur | 2021-05-14
✅ | Implémentation du séquenceur *grille* | 2021-05-14
▶️ | Suppression des répétitions du mode *up-down* |
▶️ | Implémentation de la durée des notes de l'arpégiateur |

## Erreurs connues

Statut | Description | Occurence | Résolution 
------ | ----------- | --------- | ----------
❌ | Lorsque le signal d'enveloppe est ignoré, utiliser le *pitch-bend* force la note jouée à la plus basse hauteur | 2021-05-13 | 
❌ | Écart de hauteur entre la note appuyée et la note relachée lorsque le signal d'enveloppe est ignoré | 2021-05-13



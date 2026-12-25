# XRONOS

**Le rythme comme géométrie.**

Séquenceur polygonal et sampler pour consoles portables Linux.
Seize voix, deux cycles indépendants, huit effets.

**[Télécharger sur latest-craze.com](https://latest-craze.com/sound/xronos/)** · [Voir la démo](https://youtube.com/shorts/K1c0Pd1HgUk) · [English version](README.md)

![XRONOS, Master](xronos-master.png)

## Principe

Un cycle est un cercle. Un son y place ses points. Reliés, ces points forment un polygone.
Une aiguille parcourt le cercle, et chaque point touché sonne.
Plusieurs polygones, une polyrythmie.

## Pages

| Page | Rôle |
|---|---|
| Master | Deux decks de huit voix. Tempo et division indépendants, synchrones ou en dérive, liés au crossfader |
| Polygon | Une voix en détail : motif, rotation, sample, enveloppe, saturation à lampe, filtre, probabilité, condition |
| Mixer | Volume, solo, mute, groupes, choke |
| FX | Stick gauche : passe-haut, passe-bas, delay, reverb. Stick droit : gate, roll, drive, crush |
| Memory | 64 mémoires, enchaînées en séquence |

| Polygon | Mixer | FX |
|---|---|---|
| ![Polygon](xronos-polygon.png) | ![Mixer](xronos-mixer.png) | ![FX](xronos-fx.png) |

## Caractéristiques

| | |
|---|---|
| Logiciel | C natif et SDL2 |
| Moteur sonore | 48 kHz, 32 bits à virgule flottante, polyphonie de 32 notes |
| Motifs | 150, plus rotation libre |
| Tempo | 20 à 240 BPM, par deck |
| Samples | WAV et AIFF, aucun fourni |
| Sortie MIDI | Notes, horloge, CC 14 à 17 |
| Affichage | 640 × 480 |
| Plateforme | PortMaster, ARM 64 bits |

## Compatibilité

Testé sur R36S sous dArkOSRE.
Les autres consoles PortMaster ARM 64 bits devraient fonctionner, mais ne sont pas encore testées. Deux sticks sont requis pour les effets.

Essayé sur une autre console ? [Ouvrir une issue](../../issues) avec le modèle et le système.

## Installation

1. Récupérer le fichier sur [latest-craze.com](https://latest-craze.com/sound/xronos/). La page demande un nom et un mail.
2. Décompresser dans le dossier `ports` de la carte SD. `Xronos.sh` et `xronos` restent côte à côte.
3. Copier les samples dans `ports/xronos/userdata/samples`.
4. Redémarrer, ouvrir Ports, lancer Xronos. R2 charge un sample, START lance la lecture.

## Prix

Gratuit. La version complète. Un café à 5 € est facultatif.

## Origines

D'après le travail de Godfried Toussaint sur la géométrie du rythme, et [XronoMorph](https://www.dynamictonality.com/xronomorph.htm) d'Andrew Milne et son équipe.

## Note

Ce dépôt présente XRONOS et recueille les retours. Il ne contient ni le code source ni le téléchargement.

Fait par Aken, La Marsa, Tunisie. © 2026

# Recomp Launcher

Un launcher Windows : tu ajoutes **ta propre ROM**, ton PC en fabrique une version native, puis tu joues.

**[Télécharger la dernière version](../../releases/latest)** (le fichier `Recomp-Launcher-….zip`), l'extraire, puis ouvrir `Recomp Launcher.exe`. Ensuite, le launcher propose lui-même les mises à jour.

| Jeu | Console | ROM |
|---|---|---|
| God of War: Ghost of Sparta | PSP | `.iso` américaine (UCUS-98737) |
| Légendes Pokémon : Z-A | Switch | `.nsp`, `.xci` ou `.nup`, avec ton propre `prod.keys` |
| Mario & Luigi: Brothership | Switch | `.nsp`, avec ton propre `prod.keys` (mise à jour 1.0.1 conseillée) |
| Pokémon X et Y | 3DS | `.3ds` déchiffrée de X ou de Y |
| Pokémon Rubis Oméga et Saphir Alpha | 3DS | `.3ds` déchiffrée de Rubis ou de Saphir (tout nouveau, encore peu essayé) |

Aucun jeu, aucune clé et aucune sauvegarde ne sont fournis. Projet non officiel, sans lien avec Sony ni Nintendo.

## Licences
Les licences des composants sont dans le zip (dossiers `licences/` et `moteur/`). Sources des composants libres :
- déchiffreur PSP (GPL) : dans le zip, `jeux/god-of-war/licences/source_dechiffreur/`
- moteur Z-A (MIT) et `zaprompts` (GPLv3) : [PokeZ-ARecomp](https://github.com/Hexveil404/PokeZ-ARecomp)
- moteur Mario & Luigi (GPLv3) : [Brothership-Recomp 1.0.1](https://github.com/Coaltergeist/Brothership-Recomp/tree/Release1.0.1)
- moteur 3DS (MIT) : [zakuro](https://github.com/fearkov/zakuro) et [3dsrecomp](https://github.com/fearkov/3dsrecomp), modifiés ; composants MPL-2.0 non modifiés, listés avec leur adresse dans `jeux/pokemon-xy/licences/composants.txt`
- FFmpeg (LGPL) : [ffmpeg.org](https://ffmpeg.org)

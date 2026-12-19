# IUT Adventures

> **Projet en cours de développement** — de nouveaux personnages et scènes arrivent bientôt ! <br> 
> Sur mon temps libre, je développe une version 3D de ce jeu. Vous pourrez réellement vous balader dans l'IUT du littoral et rencontrer les personnages. D'autres fonctionnalités et easter eggs sont à venir... La direction artistique est d'avoir un jeu dans une ambiance rétro. <br>
> Cette version du jeu est développée avec Godot, Pixelorama et Blender. 

Jeu textuel à choix multiples développé dans le cadre du BUT1 (2025-2026).


## Principe du jeu

- Fais les bons choix pour progresser et atteindre la victoire
- Un mauvais choix peut mener au **Game Over**
- Des **événements aléatoires** peuvent surgir à tout moment et te poser des questions surprises
- Une **carte de l'IUT** est disponible en cours de partie (touche `m`)
- Le jeu est disponible en **français et en anglais**

## Personnages jouables

| Touche | Personnage         | Statut           |
|--------|--------------------|------------------|
| `M`    | Mme MELEC          | Disponible       |
| `D`    | Mme La DAUPHINE    | En développement |
| `T`    | Mr CAPTAIN         | Disponible en fr |
| `L`    | Mme LETTRES        | En développement |
| `A`    | Mr ATHE            | Disponible       |
| `C`    | Mr COCOT           | En développement |

### Prérequis
- GCC installé ([MinGW](https://www.mingw-w64.org/) sur Windows)

### Compiler
```bash
gcc iutadventures.c -o iutadventures
```

### Exécuter
```bash
# Windows
.\iutadventures.exe
```

## Part de l'IA dans ce jeu:
Pour la version textuelle de ce jeu, le code en C a été rédigé **à l'aide d'une IA**. Les scènes, personnages et dialogues ainsi que la documentation et toute la version 3D ont/vont être réalisés à la main. <br>
Pour la version 3D, je suis une **feuille de route**, elle générée par IA (Claude). Elle me sert de guide car je ne partais de rien au niveau des outils que j'utilise. (Disponible dans le dossier src).

**Autrice: PLAETEVOET Gaëlle**

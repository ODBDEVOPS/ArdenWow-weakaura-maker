# Arden. Onizuka.

> Projet de jeu de rôle massivement multijoueur inspiré de **Ascension / Conquest of Azeroth**,
> avec 21 classes personnalisées et un univers original : **Wikora Dédiée**.

## Statut

- **Phase actuelle** : Prototype (PT)
- **Version** : 0.0.1-alpha
- **Moteur** : _à préciser (Godot / Unity / Unreal / moteur maison)_
- **Langue principale du code** : _à préciser_
- **Langue de jeu** : Français (traduction EN prévue)

## Objectifs du projet

1. Créer un MMO de type « Classic+ » avec **21 classes jouables** uniques.
2. Proposer une progression PvE et PvP complète (niveau 1 → max).
3. Offrir un univers original (lore, factions, zones) cohérent.
4. Utiliser **4 agents GPT spécialisés** pour accélérer la production.

## Structure du dépôt

| Dossier | Rôle |
|---|---|
| `00_conception/` | Game Design, lore, équilibrage, prompts GPT |
| `01_assets/` | Art, audio, données JSON/CSV |
| `02_code/` | Code source (core, scènes, UI, réseau, outils) |
| `03_documentation/` | Guides techniques et utilisateur |
| `04_tests/` | Tests unitaires, intégration, QA, équilibrage |
| `05_build/` | Binaires générés (non versionné) |
| `06_outils_externes/` | Fichiers Blender, GIMP, Audacity, etc. |
| `07_archives/` | Prototypes et versions obsolètes |

## Démarrage rapide

```bash
# Cloner le dépôt
git clone <url-du-depot> arden_onizuka
cd arden_onizuka

# Copier les variables d'environnement
cp .env.example .env

# Lancer le prototype (exemple Godot)
# godot --path 02_code/ scenes/menus/main.tscn

# Lancer les tests
# ./scripts/run_tests.sh

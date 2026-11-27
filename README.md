# ZXAMD

### L'émulation, optimisée pour AMD.

ZXAMD est un projet expérimental consacré à l'émulation et à l'optimisation des performances graphiques sur PC, avec une attention particulière portée aux GPU AMD Radeon.

Son objectif est d'explorer des optimisations avancées de gestion mémoire, de rendu graphique et de traitement des shaders afin d'exploiter au mieux les capacités matérielles des cartes graphiques AMD.

**Le projet est actuellement en développement.**

---

## 🎯 Objectifs du projet

ZXAMD explore plusieurs axes d'optimisation :

- **Gestion mémoire :** réduire les copies inutiles et améliorer les transferts de données.
- **In-Place Memory :** étudier l'utilisation directe des ressources mémoire lorsque l'architecture le permet.
- **GPU Rendering :** optimiser le traitement et la préparation des ressources graphiques.
- **Shaders :** améliorer leur compilation, leur gestion et leur mise en cache.
- **Direct3D :** optimiser les interactions entre le moteur, le CPU et le GPU.
- **AMD Optimization :** exploiter les capacités spécifiques des GPU Radeon.

## ⚙️ Configuration de développement

Configuration matérielle principale utilisée pour le développement et les tests :

| Composant | Configuration |
|---|---|
| Processeur | AMD Ryzen 5 7600X |
| Carte graphique | AMD Radeon RX 9060 XT 16 Go |
| Mémoire vive | 32 Go DDR5-6000 |
| Stockage | SSD NVMe 2 To |
| Système | Windows 11 Pro |

Cette configuration constitue la plateforme de référence du projet, et non une configuration minimale obligatoire.

## 🚀 Axes de développement

| Domaine | État |
|---|---|
| Optimisation mémoire | En développement |
| In-Place Memory | Expérimental |
| Gestion des ressources GPU | À approfondir |
| Optimisation des shaders | À étudier |
| Synchronisation CPU/GPU | À étudier |
| Monitoring des performances | À développer |
| ZXAMD Launcher | Prévu |

## 🗺️ Feuille de route

- [ ] Stabiliser la gestion mémoire.
- [ ] Finaliser les optimisations In-Place.
- [ ] Réduire les transferts mémoire inutiles.
- [ ] Étudier les optimisations spécifiques AMD.
- [ ] Améliorer la gestion des shaders.
- [ ] Optimiser le pipeline de rendu.
- [ ] Développer ZXAMD Launcher.
- [ ] Effectuer des benchmarks reproductibles.
- [ ] Améliorer la stabilité et la compatibilité.

## 🧪 Philosophie du développement

ZXAMD privilégie les optimisations mesurables plutôt que les gains théoriques.

Chaque amélioration doit être évaluée selon plusieurs critères :

- Performances réelles.
- Stabilité.
- Utilisation de la mémoire.
- Temps de traitement CPU/GPU.
- Fidélité du rendu graphique.

Les fonctionnalités expérimentales doivent rester identifiables et désactivables lorsqu'elles le permettent.

## 📌 État du projet

ZXAMD est un projet indépendant en développement actif.

Les fonctionnalités, performances et niveaux de compatibilité peuvent évoluer au fil des expérimentations.

Aucun résultat de benchmark ne sera annoncé sans mesure vérifiable.

## ⚠️ Avertissement

ZXAMD est un projet non officiel et indépendant.

Il n'est ni développé, ni approuvé, ni affilié à Rockstar Games, Take-Two Interactive, Microsoft ou AMD.

Grand Theft Auto et Xbox sont des marques appartenant à leurs propriétaires respectifs.

Ce dépôt ne contient pas et ne doit pas distribuer de fichiers propriétaires du jeu.

## 👨‍💻 Auteur

**Zxldrok**

Développement, expérimentation et optimisation du projet ZXAMD.

---

*ZXAMD — Exploiter davantage le potentiel des GPU AMD.*

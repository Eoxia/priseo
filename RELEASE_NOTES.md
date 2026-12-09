# [Priseo] [23.1.0] - Thème moderne sur la fiche prix concurrent - Saturne vérifié à l'activation

Description : La fiche de création et de modification d'un prix concurrent adopte enfin le thème moderne des autres écrans du module. Priseo active désormais Saturne avec lui, refuse avec un message clair un Saturne trop ancien ou absent au lieu d'une erreur fatale, et s'installe mieux hors du dossier `custom/` (racine de modules alternative, lien symbolique).

**Cette version demande Saturne 23.13.0 ou supérieur.**

## Nouvelles fonctionnalités et innovations

### Fiche prix concurrent au thème moderne

* La fiche de **création et de modification d'un prix concurrent** prend le **thème moderne** commun aux modules basés sur Saturne, comme la liste des prix concurrents : titre en gras avec son pictogramme, champs regroupés dans un bloc blanc aux coins arrondis, libellés plus discrets, boutons « Créer » et « Annuler » redessinés. Jusqu'ici, c'était le seul écran de Priseo resté au style Dolibarr par défaut, avec ses boutons violets en majuscules.

Avant, en 23.0.0 :

<img src="https://raw.githubusercontent.com/nicolas-eoxia/priseo/refs/heads/assets/release-23.1.0/fiche-prix-concurrent-avant.png" alt="Formulaire « Nouveau prix concurrent » en 23.0.0, au style Dolibarr par défaut : titre gris, champs Libellé, Prix concurrent HT et TTC, URL page produit et Concurrent sur fond blanc entre deux filets, boutons violets CRÉER et ANNULER en majuscules">

Après, en 23.1.0 :

<img src="https://raw.githubusercontent.com/nicolas-eoxia/priseo/refs/heads/assets/release-23.1.0/fiche-prix-concurrent-apres.png" alt="Formulaire « Nouveau prix concurrent » en 23.1.0, au thème moderne : titre en gras avec son pictogramme, libellé « Formation CSSCT 5 jours, plus de 300 salariés », prix HT 2150 et TTC 2580, URL de la page produit et concurrent « Atelier Formation Prévention » dans un bloc blanc aux coins arrondis, bouton bleu Créer et bouton Annuler">

## Améliorations & corrections

### Fiche prix concurrent

* La fiche n'affiche plus les erreurs PHP aux utilisateurs : un réglage de débogage, oublié en tête de la page en 23.0.0, les forçait à l'écran.
* Le clonage d'un prix concurrent n'est plus interrompu par une erreur fatale sous PHP 8 quand un autre module surveille les créations d'objets (le module Sous-total, par exemple) : le clonage est signalé à Dolibarr sous la forme qu'il attend.
* Plus d'avertissement « propriété dynamique dépréciée » de PHP 8.2 au chargement d'un prix concurrent.

### Dépendance à Saturne

* Saturne fait désormais partie des dépendances de Priseo : activer Priseo active aussi Saturne. Sans les fichiers de Saturne, l'activation est refusée avec un message au lieu d'une erreur fatale.
* Priseo refuse de s'activer sur un Saturne plus ancien que la version demandée, avec un message qui indique la version minimale et la version installée, au lieu d'une erreur fatale.
* Quand Saturne est introuvable, les pages de Priseo affichent un message qui dit où l'installer : à côté du module (en général dans `custom/`), ou à côté de la cible si le module est un lien symbolique.

### Installation hors du dossier `custom/`

* Installé par un lien symbolique, Priseo trouve les classes, bibliothèques et modèles de Saturne par les chemins de Dolibarr, au lieu de les chercher à côté de la cible du lien et de s'arrêter en erreur fatale.
* Installé dans une racine de modules alternative, l'onglet « Prix concurrent » de la fiche produit et son pictogramme ne pointent plus vers `custom/` en dur.

## Testez les nouveautés maintenant

**Allez tester la nouvelle fiche prix concurrent sur la démo : [https://demodoli.digirisk.com/](https://demodoli.digirisk.com/)**

## Comparaison des versions [23.0.0](https://github.com/Eoxia/priseo/compare/23.0.0...23.1.0) et 23.1.0

* [#104] [Saturne] fix: message explicite quand l'amorçage ne trouve pas Saturne [`d968d1e1`](https://github.com/Eoxia/priseo/commit/d968d1e1)
* [#102] [Module] fix: onglet produit résolu par le cœur, sans custom/ [`20fd2146`](https://github.com/Eoxia/priseo/commit/20fd2146)
* [#102] [Module] fix: dol_buildpath('custom/…') sans custom/ [`e6f5b913`](https://github.com/Eoxia/priseo/commit/e6f5b913)
* [#100] [CompetitorPrice] fix: déclarer la propriété vat (deprecated PHP 8.2) [`30d3b7a2`](https://github.com/Eoxia/priseo/commit/30d3b7a2)
* [#98] [CompetitorPrice] fix: context de clonage en tableau, comme l'attend Dolibarr [`73425e3c`](https://github.com/Eoxia/priseo/commit/73425e3c)
* [#96] [CI] ci: actions GitHub en Node 24 (checkout@v7, cache@v6) [`2fb984cd`](https://github.com/Eoxia/priseo/commit/2fb984cd)
* [#94] [CI] ci: contrôle « API Saturne publiée » dans la CI qualité [`4ffcea33`](https://github.com/Eoxia/priseo/commit/4ffcea33)
* [#92] [CI] ci: retrait du workflow Generate Auto Changelog [`a32751f3`](https://github.com/Eoxia/priseo/commit/a32751f3)
* [#88] [Mod] feat: version minimale de Saturne, activation refusee sur un Saturne trop ancien [`28079ef5`](https://github.com/Eoxia/priseo/commit/28079ef5)
* [#89] [CompetitorPrice] fix: retirer le display_errors de debug en tete de la fiche [`b845bf13`](https://github.com/Eoxia/priseo/commit/b845bf13)
* [#86] [CI] ci: refuser les inclusions relatives de Saturne [`fa72ada6`](https://github.com/Eoxia/priseo/commit/fa72ada6)
* [#86] [Saturne] fix: inclure Saturne par dol_include_once / dol_buildpath [`8eb4c041`](https://github.com/Eoxia/priseo/commit/8eb4c041)
* [#84] [Module] fix: depend on Saturne, activate dependencies before init, no fatal without Saturne [`cb751ee8`](https://github.com/Eoxia/priseo/commit/cb751ee8)
* [#82] [Header] feat: thème partagé sur la fiche prix concurrent [`20b73ec1`](https://github.com/Eoxia/priseo/commit/20b73ec1)
* [#79] [Mod] fix: renommer le changelog en ChangeLog.md [`d63347a7`](https://github.com/Eoxia/priseo/commit/d63347a7)
* [#79] [Mod] fix: renommer le changelog en ChangeLog.md [`6d8c44c7`](https://github.com/Eoxia/priseo/commit/6d8c44c7)
* [#76] [CI] feat: PHPStan, lint PHP et parite des langues [`78caeee7`](https://github.com/Eoxia/priseo/commit/78caeee7)
* [#73] [Mod] fix: versionner .gitattributes et exclure l'outillage de l'archive [`48915da9`](https://github.com/Eoxia/priseo/commit/48915da9)

# Historique des soumissions csqv

Ce dépôt retrace, dans l'ordre chronologique, chaque lot d'empilements csqv dont l'envoi est documenté, soumis à la table Packomania (responsable : E. Specht, packomania.com).

csqv : pour un N donné, placer N cercles sans chevauchement, à rayons libres, dans le carré unité, de façon que la somme des rayons soit la plus grande possible. Packomania publie la meilleure somme connue pour chaque N.

## Contenu

- `HISTORY.md` : une ligne par soumission (date d'envoi, nombre de fichiers, plage de N, nombre de fichiers battant la table du jour quand le manifeste du lot le dit, nom et sha256 de l'archive).
- `submissions/<date>_<étiquette>/submission.csv` : pour chaque fichier du lot, `N,sum_radii,sha256,file`. Les sommes et les empreintes sont recalculées depuis les fichiers `.pck`.
- `MANIFESTE_SHA256.txt` : `sha256  chemin` pour chaque fichier suivi, plus `sha256  release/<archive>` pour chaque archive de release.
- Les fichiers `.pck` ne sont pas dans git. Chaque lot est joint à une release GitHub sous la forme d'une archive zip dont le contenu est exactement ce qui a été envoyé.

## Le format .pck

Un fichier `csqvN.pck` est un fichier texte de N + 2 lignes :

1. le rayon du plus grand cercle ;
2. la ligne d'auteur (`Jean-Rene Denoual` dans le premier lot, puis `Jean-Ren&eacute; Denoual`, l'entité HTML utilisée par la table) ;
3. puis N lignes `x y r` : coordonnées du centre et rayon d'un cercle, triées par rayon croissant, dans le carré unité centré à l'origine (côté 1 : x et y entre -0,5 et 0,5).

Le score d'un fichier est la somme des N rayons.

## Vérifier un fichier, en mots

1. Compter les lignes : N + 2, N étant le nombre du nom de fichier. Vérifier que la première ligne vaut le plus grand rayon et que les rayons ne décroissent pas le long du fichier.
2. Additionner les N rayons : c'est le score listé dans `submission.csv` (15 décimales).
3. Vérifier que chaque cercle est dans le carré : son centre est à au moins un rayon de chaque côté, soit |x| + r <= 0,5 et |y| + r <= 0,5.
4. Vérifier qu'aucun couple de cercles ne se chevauche : la distance entre deux centres est au moins la somme de leurs rayons.
5. Comparer le sha256 du fichier à celui de `submission.csv`.

Des arrondis de l'ordre de 1e-12 sont normaux, les coordonnées étant écrites avec 16 à 20 chiffres.

### Deux exemples (premier lot)

- `csqv54.pck` : première ligne 0.09822965222105773, auteur `Jean-Rene Denoual`, 54 cercles, somme des rayons 3.842678286690508. Plus petite marge au carré : 1.0e-14. Plus petit écart entre deux cercles : 3.0e-14. sha256 `f22b9433abff2da716ede7434932a4db3aa7903511699bf52f91729fc28d89e7`.
- `csqv101.pck` : première ligne 0.06982894269352811, auteur `Jean-Rene Denoual`, 101 cercles, somme des rayons 5.291214017820604. Plus petite marge au carré : 1.0e-14. Plus petit écart entre deux cercles : 2.5e-14. sha256 `afe00575a2b251d36d10d8a437ae664e073c3d7aa0b232de9d1c39eb700ff411`.

Une marge ou un écart de l'ordre de 1e-14 ou moins signifie qu'à la précision écrite, le cercle touche la paroi ou son voisin.

## Limites

- Les empilements sont numériques (coordonnées en virgule flottante). Aucune optimalité n'est revendiquée, pour aucun N.
- Certaines dates d'envoi sont approximatives (voir les notes de `HISTORY.md`). Les lots préparés sans trace d'envoi ne figurent pas ici.
- Les dates des commits sont celles de la construction du dépôt (2026-12-02), pas des dates d'envoi.

## Licence

Creative Commons Attribution 4.0 International (CC BY 4.0) : https://creativecommons.org/licenses/by/4.0/legalcode . Copyright 2026, le propriétaire de github.com/Prev56. Voir `LICENSE`. Toute valeur tirée de la table Packomania appartient à ses auteurs et à E. Specht et ne relève pas de cette licence.

## Citation

DOI de concept Zenodo de la note associée : https://doi.org/10.5281/zenodo.24044720

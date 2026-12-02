# Ordonnancement d'une ligne de conditionnement par algorithme génétique

Projet d'optimisation (IIT, Sfax).

## Problème
10 produits (eaux et jus, 3 familles) passent dans le même ordre sur 3 machines : remplissage, scellage, étiquetage. Un temps de réglage dépend de la famille du produit précédent. Objectif : trouver l'ordre qui minimise le **makespan** (instant de sortie du dernier produit).

## Méthode
Chromosome = permutation des produits. Population initiale aléatoire (100 individus), sélection par élitisme (50 % meilleurs), croisement à 1 point avec complétion dans l'ordre du 2ᵉ parent, mutation par échange (probabilité 0,5), 300 générations.

## Résultats
| | Makespan |
|---|---|
| Ordre aléatoire (moyenne de 1 000 tirages) | 196 min |
| Algorithme génétique | 152 min (−22 %) |
| Heuristique NEH | 152 min |
| Optimum exact (énumération des 3 628 800 ordres) | 152 min |

Sur 10 graines : 7 retrouvent l'optimum (152 min), 3 donnent 154 min.

## Comparaison avec NEH
Sur l'instance de 10 produits, NEH et l'AG trouvent le même makespan (152 min, optimum exact). Sur des instances aléatoires plus grandes (20 et 30 produits), NEH reste meilleur que l'AG simple. L'AG est utile comme base d'étude, mais ne remplace pas NEH.

## Limites
Données **illustratives**. L'énumération complète n'est possible que pour un petit nombre de produits (≈ 10 à 11).

## Utilisation
Python 3, matplotlib. Ouvrir le notebook et choisir « Tout exécuter ». Pour utiliser d'autres données, modifier `PRODUITS` et `REGLAGE`.

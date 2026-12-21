# Ponctualité des trains belges (Infrabel) — pipeline Bronze / Silver / Gold

Projet de fin de formation data analyst, réalisé par **Brice Atontsop**.

**Question** : où et quand les trains perdent-ils leur ponctualité en Belgique, et sur quelles causes agir en priorité ?

**Résultat en une phrase** : sur plus de 65 millions de passages, environ 91 % des trains sont à l'heure ; les retards se concentrent sur les trains internationaux et les débuts et fins de semaine, et la météo ne pèse que modérément.

## Architecture

Tout tourne dans **Microsoft Fabric**, autour d'un Lakehouse (`LH_Infrabel`) organisé en trois couches (architecture « médaillon ») :

| Couche | Rôle |
|---|---|
| **Bronze** | Données brutes, telles que reçues |
| **Silver** | Données nettoyées, typées, avec une table des rejets |
| **Gold** | Modèle en étoile prêt pour l'analyse |

Le rapport **Power BI** (4 pages : vue d'ensemble, où et quand, météo, causes) lit le modèle Gold en mode Direct Lake.

Un **pipeline** (`PL_Infrabel_J1_Quotidien`) enchaîne chaque jour à 12 h : Bronze J-1, Silver J-1, Gold J-1, Gold villes météo, contrôles qualité. Chaque étape a une branche d'échec qui envoie un e-mail d'alerte.

## Sources de données

| Source | Format | Contenu |
|---|---|---|
| Ponctualité mensuelle Infrabel | CSV | 65 480 624 lignes, janvier 2024 à octobre 2026 |
| Ponctualité J-1 Infrabel | JSON | Fichier de la veille, archivé chaque jour |
| Météo Open-Meteo | JSON | 12 villes, heure par heure (306 720 lignes) |
| Gares Infrabel | JSON | 1 359 points |
| Causes de perte de ponctualité | JSON | Par mois et par responsable |

## Qualité des données

- 27 règles contrôlées à chaque exécution (complétude, unicité, validité, cohérence, intégrité, exactitude, actualité).
- Les lignes invalides vont dans une table de rejets, avec leur motif.
- Bilan Bronze vers Silver : 65 480 290 lignes valides + 333 rejets + 1 doublon exact = 65 480 624 lignes.
- Comparaison avec les chiffres publiés par Infrabel (octobre 2026) : 91,06 % chez nous contre 91,21 % chez Infrabel.

## Modèle Gold

Une table de faits `fact_retards` (une ligne = le passage d'un train à un point de mesure) et des dimensions : `dim_date`, `dim_arret`, `dim_relation`, `dim_meteo`, `dim_ville`. Une table `causes_mensuelles` est séparée, car Infrabel ne publie pas la cause par train.

## Notebooks de ce dépôt

| Notebook | Rôle |
|---|---|
| `NB_10_Bronze_mensuel.ipynb` | Téléchargement des fichiers mensuels et table Bronze |
| `NB_11_Bronze_J1.ipynb` | Téléchargement du fichier J-1 et chargement incrémental en Bronze |
| `NB_20_Silver_mensuel.ipynb` | Nettoyage, rejets, doublons |
| `NB_21_Silver_J1.ipynb` | Nettoyage incrémental du J-1 (seuls les nouveaux fichiers sont traités) |
| `NB_30_Gold.ipynb` | Dimensions et table de faits |
| `NB_31_Gold_J1.ipynb` | Ajout incrémental du J-1 à la table de faits et aux dimensions |
| `NB_40_Controles_qualite.ipynb` | Les 27 règles de qualité et l'alerte |

Les notebooks 11, 21 et 31 forment la chaîne quotidienne du pipeline. Les autres notebooks (météo, causes, tests) seront ajoutés ensuite.

## Limites

- On compte des **passages**, pas des trains distincts.
- Les causes ne sont pas disponibles par train, seulement par mois.
- Pas de ville météo en Brabant wallon.
- L'historique du fichier J-1 n'existe que depuis décembre 2026 (archivage quotidien).

## Auteur

Brice Atontsop — Data analyst / Dev Web.

===================================================================
# PostgreSQL & Python – Projet de gestion et d'analyse de données
===================================================================

------------------------------------
## Présentation du projet
---------------------------------------------
Ce projet a été réalisé dans le cadre de ma formation Data Engineer chez LIORA (DataScientest).

Il a pour objectif de mettre en pratique les compétences en conception de bases de données relationnelles, SQL, PostgreSQL et Python.

Le projet est composé de trois parties.


---------------------------------------------------
## Partie 1 – Conception d'une base de données Anime
---------------------------------------------------------
- Analyse du dataset Anime.
- Modélisation avec la méthode MERISE.
- Normalisation des données selon les formes normales 1FN, 2FN et 3FN.
- Création des tables et des relations avec PostgreSQL.
- Insertion des données.
- Documentation du modèle logique de données (MLD).


-----------------------------------------------
## Partie 2 – Requêtes SQL sur Pokémon
------------------------------------------------
Réalisation de huit requêtes SQL permettant d'analyser les données Pokémon :

- Comptage des Pokémon par type.
- Filtrage selon les statistiques.
- Calcul de moyennes par type.
- Recherche par capacité spéciale.
- Identification des types principaux et secondaires.
- Comparaison des statistiques par génération.

--------------------------------------------------
## Partie 3 – Automatisation avec Python
-------------------------------------------------------
Développement d'un script Python utilisant `psycopg2` pour se connecter à PostgreSQL et exécuter automatiquement les huit requêtes SQL.

## Technologies utilisées

- PostgreSQL
- SQL
- Python
- psycopg2
- pgAdmin
- Docker
- MERISE

## Compétences développées

- Modélisation relationnelle.
- Normalisation des bases de données.
- Gestion des clés primaires et étrangères.
- Relations plusieurs-à-plusieurs.
- Jointures SQL.
- Agrégations et fonctions de fenêtrage.
- Sous-requêtes et CTE.
- Connexion Python à PostgreSQL.
- Automatisation de requêtes SQL.

## Structure du projet

- `partie_1_anime/` : création et alimentation de la base Anime.
- `partie_2_pokemon/` : requêtes d'analyse SQL.
- `partie_3_python/` : automatisation des requêtes avec Python.
- `database/` : sauvegarde de la base de données.


Projet réalisé dans le cadre de la formation Data Engineer – LIORA (DataScientest).

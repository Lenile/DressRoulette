# Déclaration d'usage de l'IA

Ce fichier suit la [règle d'usage de l'IA de Dalamud](https://dalamud.dev/plugin-publishing/ai-policy).
Il est mis à jour **à chaque modification** du projet faite avec l'aide d'une IA.

## Niveau déclaré

- **Niveau : Copilot** — l'IA écrit la plus grande partie du code ; l'auteur conçoit, décide, relit et teste.
- **Outil** : Claude (Anthropic).

## Répartition du travail

Lénile (auteur) :

- concept du plugin, cahier des charges complet et règles de la série et des jokers ;
- listes françaises des 254 thèmes et 126 contraintes ;
- choix des fonctionnalités et des formulations ;
- compilation sous Windows et tests en jeu.

IA :

- code C# du plugin ;
- fichiers de données JSON, construits à partir des listes françaises de l'auteur ;
- traductions anglaises des thèmes, des contraintes et de l'interface ;
- README, workflow GitHub, tests de la logique.

Icône : faite à la main, sans IA, par une proche de l'auteur (un cercle chromatique classique en base, le pointeur et le « DR » dessinés par elle).

## Pour la soumission

- La description de la PR sur DalamudPluginsD17 doit être **écrite par l'auteur lui-même**, et indiquer le niveau d'usage de l'IA.
- Les traductions faites avec l'IA sont signalées dans la description du plugin (visible dans l'installateur). L'icône n'a pas été faite avec l'IA.

## Journal des modifications

### 2026-11-17 — Première version

- Demandé par Lénile : écrire le plugin complet à partir de son cahier des charges.
- Fait par l'IA : tout le code, les données JSON, les traductions anglaises, le README, les tests.
- Testé par Lénile en jeu : le 17/11/2026, tout fonctionne (version 1.0.0.0, installée depuis le dépôt de test).

### 2026-11-17 — Vérification des règles Dalamud

- Demandé par Lénile : relire le code pour respecter les conditions de Dalamud ; lien Discord fourni par Lénile.
- Fait par l'IA : lien d'invitation Discord, réparation des configurations abîmées, retrait d'un service inutilisé, emplacement de l'icône corrigé, marche à suivre de soumission dans le README.
- Testé par Lénile en jeu : le 17/11/2026, tout fonctionne (version 1.0.0.0, installée depuis le dépôt de test).

### 2026-11-17 — Contrainte 73 et nouvelles fonctionnalités

- Décidé par Lénile : remplacer la contrainte 73 (qui parlait de la boutique), ajouter le rappel dans le chat, le calendrier de série et l'exclusion de thèmes.
- Fait par l'IA :
    - contrainte 73 : « Au moins une pièce achetée chez un marchand PNJ » / « At least one piece bought from an NPC vendor » (même identifiant, le calcul du jour ne change pas) ;
    - rappel facultatif du thème du jour dans le chat, désactivé par défaut, visible par le joueur seul ;
    - calendrier des 7 ou 30 derniers jours (partagé, sauvé par un joker, raté) ;
    - bouton « Ne plus tirer ce thème » et liste des thèmes exclus dans les réglages ;
    - mention des traductions IA dans la description du plugin.
- Testé par Lénile en jeu : le 17/11/2026, tout fonctionne (version 1.0.0.0, installée depuis le dépôt de test).

### 2026-11-17 — README public en anglais

- Demandé par Lénile : un README en anglais, destiné aux joueurs, sans les consignes internes (compilation, soumission).
- Fait par l'IA : réécriture complète du README.
- Testé par Lénile en jeu : sans objet (documentation seulement).

### 2026-11-17 — Dépôt de test non officiel

- Demandé par Lénile : un dépôt public non officiel pour installer le plugin avant la soumission.
- Fait par l'IA : fichier `repo.json` (dépôt personnalisé Dalamud) et section « Status » du README avec l'adresse du dépôt.
- Fait par Lénile : compilation du plugin et publication du zip dans une Release GitHub.
- Testé par Lénile en jeu : le 17/11/2026, tout fonctionne (version 1.0.0.0, installée depuis le dépôt de test).

### 2026-11-17 — Compilation et Release automatiques

- Demandé par Lénile : faire compiler le plugin par GitHub.
- Fait par l'IA : workflow `.github/workflows/main.yml` (compile le plugin et publie la Release avec `latest.zip`, lancé à la main).
- Testé par Lénile : le 17/11/2026, la compilation sur GitHub et la Release v1.0.0.0 fonctionnent.

### 2026-11-17 — Préparation de la soumission

- Demandé par Lénile : tout préparer pour la soumission au dépôt officiel.
- Fait par l'IA :
    - icône du plugin (`images/icon.png`, 512x512), dessinée par un script ;
    - mention de l'icône et des traductions faites avec l'IA dans la description du plugin ;
    - `IconUrl` dans `repo.json` ;
    - dossier de soumission `testing/live/DressRoulette/` (`manifest.toml` et icône), changelog.
- Non fait par l'IA, volontairement : la description de la PR, que la règle Dalamud demande d'écrire soi-même.
- Testé par Lénile en jeu : sans objet (aucun changement de code).

### 2026-11-17 au 2026-11-21 — Réparation du dépôt GitHub

- Problème : un fichier vide nommé `DressRoulette`, créé avec le dépôt, entrait en conflit avec le dossier du même nom et rendait l'arborescence invalide.
- Fait par l'IA, avec l'accord de Lénile : suppression de ce fichier, puis renvoi de tout le dossier `DressRoulette` ; chaque fichier a été comparé octet par octet avec la version testée.
- Testé : compilation vérifiée après la réparation.

### 2026-11-21 — Nouvelle icône

- Icône faite à la main, sans IA, par une proche de Lénile (cercle chromatique classique en base, pointeur et « DR » dessinés) ; elle remplace l'icône générée par un script.
- Fait par l'IA : mise au format (512x512, fond transparent) et mise à jour de la déclaration d'IA dans la description du plugin.

### 2026-11-21 — Envoi de l'icône

- Fait par l'IA, à la demande de Lénile : icône réduite en 256x256 (256 couleurs, fond transparent), puis envoyée sur GitHub via le navigateur, dans ce dépôt et dans la branche de soumission DalamudPluginsD17. L'empreinte SHA-256 a été vérifiée aux deux endroits.
- Fait par l'IA : la déclaration d'IA dit maintenant « made by hand » au lieu de « drawn by hand », plus juste pour une icône partie d'un cercle chromatique existant.
- Rien n'a été généré par IA dans l'image elle-même.

### 2026-12-10 — Données des thèmes et contraintes compactées

- Demandé par Lénile, après accord de l'équipe Dalamud pour mettre à jour pendant la relecture : rendre les fichiers de données plus lisibles.
- Fait par l'IA : `themes.json` et `constraints.json` réécrits avec un élément par ligne (environ 2 200 lignes en moins). Contenu identique, vérifié automatiquement.
- Testé : tests de la logique relancés, tous passent (mêmes thèmes du jour qu'avant). Pas de nouveau test en jeu, le code n'a pas changé.

### 2026-12-10 — Version 1.0.0.1

- Demandé par Lénile : publier la version avec les données compactées, pour qu'elle apparaisse comme mise à jour dans le dépôt de test.
- Fait par l'IA : version passée à 1.0.0.1 (fichier du projet et `repo.json`), nouvelle Release GitHub, soumission mise à jour.
- Testé : contenu identique à la 1.0.0.0, tests de la logique passés.

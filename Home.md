# eMDB

Application de tracking films/séries — profil multi-utilisateur, fiches détaillées (films, séries, saisons/épisodes, personnes), recommandations, dataviz personnelle et notifications, avec une app Android (Capacitor) en plus du web.

Monorepo TypeScript : API REST (NestJS), worker asynchrone (BullMQ/Redis), frontend (Next.js), packages partagés (client TMDB, mapping, sync, recommandation, client Wikidata).

## Sommaire

- [Architecture](./Architecture) — stack technique, organisation du dépôt, modules, flux de données, migrations
- [Dictionnaire de données](./Dictionnaire-de-données) — les 31 tables, vues matérialisées et fonctions PL/pgSQL
- [Déploiement](./Déploiement) — hébergement 100% gratuit (Render + Vercel + Supabase + Upstash), administration

## Fonctionnalités

- **Films & séries** : recherche (TMDB + local), fiche détaillée (genres, pays, casting, saisons/épisodes), titres/personnes similaires
- **Suivi personnel** : visionnages, notation, listes personnalisées, suivi de séries avec calendrier des épisodes non vus
- **Listes partagées** : le créateur d'une liste invite d'autres utilisateurs (recherche par pseudo ou email exact) et choisit un mode pour tous : *lecture* (consulter), *collaboratif* (réordonner, changer les statuts, renommer) ou *ouvert* (ajouter et retirer des titres). Supprimer la liste et gérer les membres restent réservés au créateur ; un membre peut quitter la liste. Chaque liste partagée a un suivi « vu » commun : quand un membre marque un titre comme vu, il l'est pour tous.
- **Historique** : deux vues, par date (cartes groupées par période) ou en tableau (date de visionnage, sortie, genres, studios, réalisation, note IMDb, moyenne eMDB, ma note, support, compagnie, émotions, commentaire, listes). Tri par colonne, filtres, colonnes masquables, regroupement des épisodes par série, et modification sur place de la note, du contexte, du commentaire, de la date, des listes, ou suppression d'un visionnage.
- **Commentaires** : un commentaire perso par titre, affiché sur la page du titre, dans l'historique et dans les listes ; chacun choisit dans les réglages s'il est visible des membres de ses listes partagées. Chaque titre d'une liste partagée a aussi un fil de discussion entre membres (écriture selon le mode de partage).
- **Comptes** : à l'inscription, un email de confirmation est envoyé ; une fois l'adresse confirmée, la demande part chez l'admin, qui valide le compte. « Mot de passe oublié ? » sur la page de connexion envoie un lien de réinitialisation (valable 1 heure, à usage unique). Le mot de passe se change aussi dans les paramètres ; changer ou réinitialiser son mot de passe déconnecte toutes les autres sessions.
- **Barre d'outils des pages de titres** (une liste, Watchlist, Favoris, Historique, Continuer à regarder, Recommandés, Tendances / Populaires / Attendus / Sorties) : recherche sur tous les champs à gauche ; à droite, vue affiches / tableau, ajout rapide, bouton crayon, et en vue tableau « Trier / filtrer » et « Colonnes ». Boutons ronds, libellé au survol. Tableau épuré (lignes horizontales seulement), colonnes par défaut : affiche, titre, réalisation, sortie (+ vu le dans l'historique), durée ou épisodes, ma note, menu d'actions.
- **Bouton crayon** : « Configurer la liste » (listes perso : nom, description, partage, suppression) et « Modifier le contenu » : on choisit l'action (marquer comme vu, retirer de la liste, ajouter à / retirer d'une autre liste, ajouter à / retirer d'un groupe, supprimer de l'historique, réordonner), on coche les titres, on valide : modification en masse.
- **Ajout rapide** : en haut de la page d'une liste, une barre de recherche (films et séries) avec les résultats sur une ligne, comme le module « Titres recommandés » ; un clic sur « + » ajoute le titre (importé depuis TMDB s'il n'est pas encore en base). Visible pour ceux qui peuvent ajouter : le créateur, ou les membres en mode *ouvert*.
- **Emoji** : chaque liste, groupe et sous-groupe peut avoir un emoji (choisi dans « Configurer la liste », à la création, ou dans le dialogue du sous-groupe), affiché devant son nom : en-tête de la page liste, page des listes, barre latérale, barre des sous-groupes.
- **Sous-groupes** : dans n'importe quelle liste, des sous-groupes imbriqués (ex. Sport › Tennis, Sport › Foot) ; un titre peut être rangé dans plusieurs, et apparaît aussi dans les groupes parents. En mode « Modifier le contenu », on choisit un groupe ou sous-groupe cible puis on y ajoute ou en retire chaque titre en un clic (« Groupes… » pour en choisir plusieurs).
- **Découverte** : tendances, sorties à venir, sélections festivals & cérémonies (Wikidata)
- **Recommandations** : algorithme maison (similarité Jaccard pondérée genres/acteurs/réalisateurs), calcul batch asynchrone
- **Dataviz** : temps de visionnage et nombre de films/épisodes vus, ventilés par période / genre / pays / animation
- **Notifications** : nouveaux épisodes, premières de saison, retours de série — génération automatique + push (FCM, app Android)
- **Admin** : refresh des vues matérialisées, recalcul des recommandations, coupe-circuit d'urgence pour le worker embarqué

## Stack

| Couche | Techno |
| --- | --- |
| Frontend | Next.js (App Router) + React + TypeScript, Tailwind + shadcn/ui, Zustand, TanStack Query |
| Backend API | NestJS + TypeScript, Prisma/PostgreSQL |
| Worker | BullMQ + Redis (import TMDB, refresh périodique, recommandations, notifications) |
| Mobile | Capacitor (wrapper Android autour du frontend web) |
| Sources de données | TMDB (films/séries/personnes), Wikidata (festivals) |
| Hébergement | Vercel (frontend) + Render (API/worker) + Supabase (Postgres) + Upstash (Redis) — voir [Déploiement](./Déploiement) |

Détails complets : [Architecture](./Architecture).

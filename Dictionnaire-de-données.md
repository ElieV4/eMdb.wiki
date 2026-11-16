# Dictionnaire de données

Référence complète du schéma PostgreSQL — 31 tables (`packages/db/prisma/schema.prisma`, source de vérité), 3 fonctions PL/pgSQL, 2 triggers (`packages/db/sql/db_init.sql` et migration `list_share_modes`) et 8 vues matérialisées.

> Toutes les clés primaires sont des `UUID` (`gen_random_uuid()`) sauf mention contraire. Tous les timestamps sont `TIMESTAMPTZ` sauf mention contraire.

## Sommaire

- [Utilisateurs](#utilisateurs)
- [Médias — films & séries](#médias--films--séries)
- [Personnes & studios](#personnes--studios)
- [Activité utilisateur](#activité-utilisateur)
- [Listes](#listes)
- [Notifications & push](#notifications--push)
- [Recommandations](#recommandations)
- [Découverte & divers](#découverte--divers)
- [Fonctions PL/pgSQL](#fonctions-plpgsql)
- [Triggers](#triggers)
- [Vues matérialisées](#vues-matérialisées)

---

## Utilisateurs

### `users`

| Colonne | Type | Contraintes |
| --- | --- | --- |
| `id` | UUID | PK |
| `email` | text | unique |
| `password_hash` | text | bcrypt |
| `pseudo` | text | unique |
| `avatar_url` | text | nullable |
| `status` | text | défaut `'active'` |
| `commentaires_visibles` | boolean | défaut `false` — commentaires perso visibles des membres de ses listes partagées (réglage) |
| `created_at` | timestamptz | défaut `now()` |

Référencée par : `user_lists`, `user_ratings`, `user_watches`, `user_follows_serie`, `user_follows_person`, `user_follows_studio`, `list_shares`, `list_item_comments`, `list_items.vu_by`, `notifications` (auteur + destinataire), `push_tokens`.

### `push_tokens`

Jetons FCM pour les notifications push (app Android).

| Colonne | Type | Contraintes |
| --- | --- | --- |
| `id` | UUID | PK |
| `user_id` | UUID | FK → `users`, cascade |
| `token` | text | unique |
| `platform` | text | |
| `created_at`, `last_seen_at` | timestamptz | défaut `now()` |

---

## Médias — films & séries

### `titles`

Table centrale films/séries.

| Colonne | Type | Contraintes |
| --- | --- | --- |
| `id` | UUID | PK |
| `tmdb_id` | int | unique, nullable |
| `type` | text | `film` \| `serie` |
| `titre_vo`, `titre_vf` | text | `titre_vf` nullable |
| `synopsis`, `affiche_url` | text | nullable |
| `date_sortie` | date | nullable |
| `duree_minutes` | int | nullable |
| `statut_serie`, `statut_production` | text | nullable |
| `note_imdb` | decimal(3,1) | nullable |
| `is_animation` | boolean | défaut `false` |
| `next_episode_air_date` | date | nullable — calendrier |
| `source` | text | défaut `'tmdb'` |
| `created_at` | timestamptz | défaut `now()` |

Index : `date_sortie`, `note_imdb`, `titre_vo`, `type`.

### `seasons`

| Colonne | Type | Contraintes |
| --- | --- | --- |
| `id` | UUID | PK |
| `title_id` | UUID | FK → `titles`, cascade |
| `numero` | int | unique avec `title_id` |
| `titre`, `synopsis` | text | nullable |
| `date_sortie` | date | nullable |

### `episodes`

| Colonne | Type | Contraintes |
| --- | --- | --- |
| `id` | UUID | PK |
| `season_id` | UUID | FK → `seasons`, cascade |
| `numero` | int | unique avec `season_id` |
| `titre`, `synopsis`, `image_url` | text | nullable |
| `date_sortie` | date | nullable, indexé |
| `duree_minutes` | int | nullable |

### `genres`, `countries`, `studios`

Référentiels liés à TMDB.

| Table | Colonnes propres |
| --- | --- |
| `genres` | `nom` (unique), `tmdb_id` (unique, nullable) |
| `countries` | `code` (CHAR(2), unique), `nom` |
| `studios` | `tmdb_id` (unique, nullable), `nom`, `logo_url` |

### Tables de jointure titres ↔ référentiels

| Table | Clé composite | Rôle |
| --- | --- | --- |
| `title_genres` | (`title_id`, `genre_id`) | genres d'un titre |
| `title_countries` | (`title_id`, `country_id`) | pays de production |
| `title_studios` | (`title_id`, `studio_id`) | studios de production |

### `credits`

Casting & équipe technique, y compris au niveau épisode.

| Colonne | Type | Contraintes |
| --- | --- | --- |
| `id` | UUID | PK |
| `title_id` | UUID | FK → `titles`, cascade |
| `person_id` | UUID | FK → `people`, cascade |
| `episode_id` | UUID | FK → `episodes`, cascade, nullable |
| `role_id` | UUID | FK → `roles` |
| `personnage` | text | nullable |
| `ordre` | int | nullable — tri du casting |
| `source` | text | défaut `'tmdb'` |

Contrainte unique : (`title_id`, `person_id`, `role_id`, `episode_id`).

### `roles`

Référentiel des rôles de crédit (acteur, réalisateur, scénariste...).

| Colonne | Type | Contraintes |
| --- | --- | --- |
| `code` | text | unique |
| `libelle` | text | |

---

## Personnes & studios

### `people`

| Colonne | Type | Contraintes |
| --- | --- | --- |
| `id` | UUID | PK |
| `tmdb_id` | int | unique, nullable |
| `nom` | text | indexé |
| `genre` | text | nullable |
| `date_naissance` | date | nullable |
| `pays_id` | UUID | FK → `countries`, nullable |
| `photo_url`, `bio`, `wiki_url` | text | nullable — `wiki_url` résolu via Wikidata |
| `source` | text | défaut `'tmdb'` |
| `created_at` | timestamptz | défaut `now()` |

---

## Activité utilisateur

### `user_watches`

Visionnages, avec contexte (support/compagnie/émotion).

| Colonne | Type | Contraintes |
| --- | --- | --- |
| `id` | UUID | PK |
| `user_id` | UUID | FK → `users`, cascade |
| `title_id` | UUID | FK → `titles`, nullable |
| `episode_id` | UUID | FK → `episodes`, nullable |
| `date_vue` | timestamptz | — |
| `support` | text | nullable (ex. streaming, salle) |
| `compagnie` | text | nullable |
| `emotion` | text[] | nullable |
| `created_at` | timestamptz | défaut `now()` |

Index : `episode_id`, `title_id`, `user_id`, (`user_id`, `date_vue`).

### `user_ratings`

| Colonne | Type | Contraintes |
| --- | --- | --- |
| `id` | UUID | PK |
| `user_id` | UUID | FK → `users`, cascade |
| `title_id` / `episode_id` | UUID | FK, nullables (l'un des deux) |
| `note_perso` | decimal(3,1) | nullable |
| `commentaire` | text | nullable — commentaire perso sur le titre, affiché sur la page du titre, dans l'historique et dans les listes (visible des membres des listes partagées si `users.commentaires_visibles`) |
| `created_at`, `updated_at` | timestamptz | `updated_at` maintenu par trigger |

Contraintes uniques : (`user_id`, `episode_id`), (`user_id`, `title_id`).

### `user_follows_serie`, `user_follows_person`, `user_follows_studio`

Tables de suivi (abonnement), même forme : clé composite (`user_id`, `<entité>_id`) + `followed_at`.

| Table | Entité suivie |
| --- | --- |
| `user_follows_serie` | `titles` (séries) — alimente le calendrier des épisodes non vus |
| `user_follows_person` | `people` |
| `user_follows_studio` | `studios` |

---

## Listes

### `user_lists`

| Colonne | Type | Contraintes |
| --- | --- | --- |
| `id` | UUID | PK |
| `user_id` | UUID | FK → `users`, cascade |
| `nom` | text | |
| `type` | text | `watchlist` \| `favoris` \| `custom` |
| `description` | text | nullable |
| `share_mode` | text | défaut `'lecture'` (`lecture` \| `collaboratif` \| `ouvert`) — droits de tous les membres, voir ci-dessous |

### `list_items`

| Colonne | Type | Contraintes |
| --- | --- | --- |
| `list_id` | UUID | PK composite, FK → `user_lists`, cascade |
| `title_id` | UUID | PK composite, FK → `titles`, cascade |
| `position` | int | nullable — réordonnancement |
| `statut` | text | défaut `'en_cours'` (`en_cours` \| `a_jour` \| `abandonnee`) |
| `added_at` | timestamptz | défaut `now()` |
| `vu_at` | timestamptz | nullable — « vu » dans le cadre de la liste, un seul état pour tous les membres |
| `vu_by` | UUID | nullable, FK → `users`, `SET NULL` — qui a marqué le titre comme vu |

### `list_item_comments`

Fil de commentaires partagés sur un titre d'une liste, visible par tous ses membres.

| Colonne | Type | Contraintes |
| --- | --- | --- |
| `id` | UUID | PK |
| `list_id`, `title_id` | UUID | FK composite → `list_items`, cascade |
| `user_id` | UUID | FK → `users`, cascade — auteur |
| `contenu` | text | 1 à 2000 caractères |
| `created_at`, `updated_at` | timestamptz | défaut `now()` |

Droits (RLS via `fn_list_can`) : lecture pour tout membre ; écrire et modifier ses commentaires en `collaboratif` / `ouvert` (jamais au nom d'un autre) ; supprimer : l'auteur, ou le créateur de la liste.

### `list_groups`

Sous-groupes d'une liste, en arbre (ex. Sport › Tennis).

| Colonne | Type | Contraintes |
| --- | --- | --- |
| `id` | UUID | PK ; `UNIQUE (id, list_id)` |
| `list_id` | UUID | FK → `user_lists`, cascade |
| `parent_id` | UUID | nullable ; FK composite `(parent_id, list_id)` → `list_groups (id, list_id)`, cascade : parent dans la même liste |
| `nom` | text | 1 à 100 caractères |
| `position` | int | défaut 0 — ordre parmi les frères |
| `created_at` | timestamptz | défaut `now()` |

### `list_item_groups`

Rangement d'un titre de la liste dans un ou plusieurs sous-groupes. Un titre rangé dans un sous-groupe apparaît aussi dans ses groupes parents (calculé à l'affichage).

| Colonne | Type | Contraintes |
| --- | --- | --- |
| `group_id` | UUID | PK composite ; FK `(group_id, list_id)` → `list_groups`, cascade |
| `title_id` | UUID | PK composite ; FK `(list_id, title_id)` → `list_items`, cascade |
| `list_id` | UUID | même liste que le titre et le groupe (garanti par les deux FK) |

### `list_shares`

| Colonne | Type | Contraintes |
| --- | --- | --- |
| `list_id` | UUID | PK composite, FK → `user_lists`, cascade |
| `shared_with_user_id` | UUID | PK composite, FK → `users`, cascade |
| `shared_at` | timestamptz | défaut `now()` |

Appartenance seule : les droits des membres viennent de `user_lists.share_mode`.

| Action | `lecture` | `collaboratif` | `ouvert` |
| --- | --- | --- | --- |
| Voir la liste et ses titres | ✅ | ✅ | ✅ |
| Réordonner, changer le statut, renommer, modifier la description | ❌ | ✅ | ✅ |
| Marquer « vu » dans la liste, ranger un titre, renommer un sous-groupe | ❌ | ✅ | ✅ |
| Ajouter / retirer un titre, créer / supprimer un sous-groupe | ❌ | ❌ | ✅ |
| Supprimer la liste, gérer les membres, changer le mode | créateur | créateur | créateur |

Appliqué en base par la fonction `fn_list_can()` et les policies RLS de `user_lists`, `list_items`, `list_shares`, `list_groups` et `list_item_groups`, et côté API par `apps/api/src/lists/list-permissions.ts`. Les listes `watchlist` et `favoris` ne sont pas partageables.

---

## Notifications & push

### `notifications`

| Colonne | Type | Contraintes |
| --- | --- | --- |
| `id` | UUID | PK |
| `user_id` | UUID | FK → `users`, cascade — destinataire |
| `episode_id` | UUID | FK → `episodes`, nullable |
| `title_id` | UUID | FK → `titles`, nullable, indexé |
| `related_user_id` | UUID | FK → `users`, nullable — utilisateur lié (fonctionnalités sociales) |
| `message` | text | nullable |
| `type` | text | `new_episode` \| `season_premiere` \| `series_return` |
| `lu` | boolean | défaut `false` |
| `created_at` | timestamptz | défaut `now()` |

Nettoyage automatique (worker) : notifications lues > 30j (hebdo), non lues > 90j (mensuel).

### `push_tokens`

Voir [Utilisateurs](#utilisateurs).

---

## Recommandations

Générées en batch (algorithme Jaccard pondéré, cf. [Architecture](./Architecture)).

### `title_recommendations`

| Colonne | Type | Contraintes |
| --- | --- | --- |
| `title_id`, `recommended_id` | UUID | PK composite, FK → `titles` (x2) |
| `score` | decimal(5,4) | similarité |
| `generated_at` | timestamptz | défaut `now()` |

### `person_recommendations`

Même forme que `title_recommendations`, sur `people`.

---

## Découverte & divers

### `free_watch_sites`

Sites de streaming gratuit configurables (paramètres).

| Colonne | Type | Contraintes |
| --- | --- | --- |
| `nom` | text | |
| `url_recherche` | text | |
| `url_directe` | text | nullable |
| `selecteur_resultat` | text | nullable — sélecteur CSS pour le scraping |
| `actif` | boolean | défaut `true` |

### `festival_editions_notified`

Suivi des éditions de festivals/cérémonies déjà notifiées (module Découvrir → Sélection), évite les doublons de notification.

| Colonne | Type | Contraintes |
| --- | --- | --- |
| `edition_qid` | text | PK — identifiant Wikidata |
| `festival_nom` | text | |
| `notified_at` | timestamptz | défaut `now()` |

### `tmdb_sync_log`

Journal des synchronisations TMDB (import/refresh).

| Colonne | Type | Contraintes |
| --- | --- | --- |
| `tmdb_id` | int | indexé avec `type` |
| `type`, `action`, `status` | text | |
| `error` | text | nullable |
| `created_at` | timestamptz | défaut `now()` |

---

## Fonctions PL/pgSQL

| Fonction | Paramètres | Retour | Usage |
| --- | --- | --- | --- |
| `fn_episodes_non_vus(p_user_id, p_title_id)` | UUID, UUID | `INT` | Épisodes sortis non vus — calendrier |
| `fn_progress_serie(p_user_id, p_title_id)` | UUID, UUID | `TABLE(saison INT, vus INT, total INT)` | Progression par saison |
| `fn_list_can(p_list_id, p_action)` | UUID, TEXT | `BOOLEAN` | Droits de l'utilisateur courant (`app.user_id`) sur une liste, utilisée par les policies RLS des listes. `SECURITY DEFINER`, exécutable par `emdb_app` seulement (migration `list_share_modes`) |

## Triggers

| Trigger | Table | Fonction | Effet |
| --- | --- | --- | --- |
| `trg_user_ratings_updated_at` | `user_ratings` | `fn_set_updated_at()` | Met à jour `updated_at` avant chaque `UPDATE` |
| `trg_user_lists_guard_owner_columns` | `user_lists` | `fn_user_lists_guard_owner_columns()` | Empêche un membre d'une liste partagée de modifier `share_mode`, `type` ou `user_id` (migration `list_share_modes`) |

## Tables dataviz (dbt)

Ex vues matérialisées SQL brutes — désormais des tables gérées par [dbt](./Architecture#dbt) (`packages/dbt-analytics`, modèles `marts/dataviz`), reconstruites + testées toutes les 3h par le worker (`dbt build`). Nom physique inchangé.

| Table | Groupement |
| --- | --- |
| `mv_watch_time_by_period` | Temps de visionnage par semaine/mois |
| `mv_watch_time_by_genre` | Temps de visionnage par genre |
| `mv_watch_time_by_country` | Temps de visionnage par pays |
| `mv_watch_time_by_animation` | Temps de visionnage : animation vs live-action |
| `mv_watch_count_by_period` | Nombre de visionnages par période |
| `mv_watch_count_by_genre` | Nombre de visionnages par genre |
| `mv_watch_count_by_country` | Nombre de visionnages par pays |
| `mv_watch_count_by_animation` | Nombre de visionnages : animation vs live-action |

---

_Généré à partir de `packages/db/prisma/schema.prisma` et `packages/db/sql/db_init.sql`. Le schéma évolue via [migrations versionnées](./Architecture#migrations) — cette page doit être mise à jour à chaque migration significative._

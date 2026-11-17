# Architecture

## Vue d'ensemble

eMDB suit une architecture **monorepo** (npm workspaces) avec séparation claire entre :

- **API REST** (NestJS) — expose toutes les fonctionnalités métier
- **Worker** (BullMQ + Redis) — tâches asynchrones et planifiées
- **Packages partagés** — logique métier réutilisable (clients API, mapping, sync, recommandation)
- **Base de données** (PostgreSQL) — stockage principal ; les tables dataviz sont construites/testées par dbt
- **Frontend** (Next.js) — consomme l'API, également packagé en app Android via Capacitor

## Stack technique

| Composant | Techno | Rôle |
| --- | --- | --- |
| Backend API | Node.js + TypeScript + NestJS | API REST principale |
| ORM | Prisma | Accès base de données type-safe |
| Base de données | PostgreSQL | Stockage persistant + fonctions PL/pgSQL |
| Cache & files | Redis + BullMQ | Cache API TMDB + gestion des jobs |
| Worker | BullMQ + Redis | Import, refresh, recommandations, notifications |
| Frontend | Next.js 14+ (App Router) + TypeScript | SSR/SSG, routing déclaratif |
| UI | Tailwind CSS + shadcn/ui + Radix UI | Composants accessibles, thème sombre/clair |
| Dataviz | Recharts | Graphiques interactifs |
| État | Zustand (global) + React Context (auth) | Gestion d'état légère |
| API client | TanStack Query | Cache, mutations, refetch automatique |
| Auth | JWT (access + refresh) + bcrypt, fait maison | Pas de dépendance à un service d'auth externe |
| Mobile | Capacitor | Wrapper Android autour du build web |
| Data | dbt (dbt-postgres) | Transformations, tests et doc pour les tables dataviz |
| Conteneurisation | Docker Compose | Environnement de développement |

## Schéma d'architecture

```
                    FRONTEND (Next.js / React) — web + Android (Capacitor)
                                    │
                                    ▼
                          API REST (NestJS)
   auth · users · titles · people · seasons-episodes · credits · studios
   watches · ratings · lists · discover · dataviz · notifications · push
   recommender · import · admin · settings
                                    │
                     Prisma ORM (packages/db)
                    │               │               │
                    ▼               ▼               ▼
            PostgreSQL         Redis            TMDB / Wikidata
            (données)        (cache/jobs)          (externe)
                    │               │
                    ▼               ▼
                    WORKER (BullMQ)
   import TMDB batch · refresh périodique · recommandations
   génération/nettoyage notifications · refresh vues matérialisées
```

## Organisation du dépôt

```
emdb/
├── apps/
│   ├── api/                 # API REST NestJS
│   │   └── src/
│   │       ├── auth/, users/, titles/, people/, studios/
│   │       ├── seasons-episodes/, credits/
│   │       ├── watches/, ratings/, lists/, discover/
│   │       ├── dataviz/, notifications/, push/
│   │       ├── recommender/, import/, admin/, settings/
│   │       └── common/      # Prisma, guards, filtres
│   ├── worker/               # Worker asynchrone (BullMQ)
│   │   └── src/               # jobs TMDB, cron, recommandations, notifications
│   └── web/                  # Frontend Next.js (+ wrapper Android/Capacitor)
│       └── src/
│           ├── app/           # Pages (App Router)
│           ├── components/    # Composants React par domaine
│           ├── hooks/         # Hooks (api, auth, dataviz)
│           ├── lib/           # API client, auth client, utils
│           └── store/         # Zustand
│
├── packages/
│   ├── db/                   # Schéma Prisma, migrations, fonctions SQL
│   ├── tmdb-client/           # Client HTTP TMDB (rate limiting + cache)
│   ├── tmdb-mapper/            # Mapping TMDB → modèle interne
│   ├── tmdb-sync/              # Orchestration import/refresh + notifications
│   ├── wikidata-client/        # Client Wikidata (festivals, résolution d'IDs)
│   ├── recommender/            # Algorithme de similarité (Jaccard)
│   └── dbt-analytics/          # Projet dbt (tables dataviz, tests, doc)
│
├── scripts/                  # Scripts utilitaires (imports one-off, run-dbt.js)
├── docker-compose.yml         # Environnement de dev local
└── package.json                # Workspaces npm
```

## Modules fonctionnels (API)

| Module | Rôle |
| --- | --- |
| `auth` | Inscription/connexion, JWT access+refresh, sessions stateless |
| `users` | Profil, avatar, recherche d'utilisateurs pour le partage de listes (fragment de pseudo ou email exact, comptes actifs, jamais d'email renvoyé) |
| `titles` | Films & séries : recherche, détail, import TMDB à la demande, recommandations |
| `people` | Acteurs/réalisateurs : détail, filmographie, résolution Wikidata |
| `studios` | Studios de production |
| `seasons-episodes` | Hiérarchie saisons/épisodes d'une série |
| `credits` | Casting & crew, groupés par rôle |
| `watches` | Visionnages, progression de série, calendrier des épisodes non vus, suivi de séries, historique en tableau (`GET /watches/table`, une ligne par visionnage enrichie : genres, studios, réalisateurs, notes, contexte, listes) |
| `ratings` | Notation (0-10) titres/épisodes |
| `lists` | Listes personnalisées avec sous-groupes imbriqués, listes partagées entre utilisateurs avec un mode par liste (`lecture`, `collaboratif`, `ouvert`) un suivi « vu » commun et un fil de commentaires par titre |
| `discover` | Tendances, sorties à venir, sélections festivals & cérémonies (Wikidata) |
| `dataviz` | Statistiques de visionnage via vues matérialisées |
| `notifications` | Nouveaux épisodes, premières de saison, retours de série + nettoyage automatique |
| `push` | Notifications push (Firebase Cloud Messaging) pour l'app Android |
| `recommender` | Déclenchement/suivi du calcul batch de recommandations (BullMQ) |
| `import` | Imports en masse (ex. historique Trakt) |
| `settings` | Réglages annexes (ex. sites de streaming gratuit) |
| `admin` | Refresh des vues matérialisées, coupe-circuit du worker embarqué |

## Flux de données principaux

**Import depuis TMDB**
`Frontend → API /titles/search → tmdb-client → tmdb-mapper → tmdb-sync → Base de données` (rate limiting + cache Redis)

**Visionnage & notation**
`Frontend → Auth (JWT) → watches/ratings/lists → Base de données`

**Dataviz**
`Frontend → API /dataviz → vues matérialisées (refresh worker toutes les 3h)`

**Notifications**
`Worker (sync quotidien) → génération notifications → Base de données → API /notifications → Frontend (badge) + push FCM`

## Base de données

31 tables (utilisateurs, médias, personnes, cast/crew, séries, activité utilisateur, listes, notifications, recommandations, logs de sync), 8 tables dataviz gérées par dbt et 3 fonctions PL/pgSQL. Détail complet : [Dictionnaire de données](./Dictionnaire-de-données).

**Tables dataviz** (8, ex vues matérialisées) : temps de visionnage et nombre de visionnages, ventilés par période / genre / pays / animation — vs live-action. Reconstruites toutes les 3h par `dbt build` (voir § dbt ci-dessous).

**Fonctions PL/pgSQL** : `fn_episodes_non_vus(user_id, title_id)` (calendrier), `fn_progress_serie(user_id, title_id)` (progression par saison).

## Migrations

Le schéma (`packages/db/prisma/schema.prisma`) est versionné via **Prisma Migrate** — chaque évolution de table est un fichier SQL horodaté dans `packages/db/prisma/migrations/`, appliqué séquentiellement. Les objets hors du domaine Prisma (extension `pgcrypto`, triggers, fonctions PL/pgSQL) restent en SQL brut (`packages/db/sql/db_init.sql`) et sont appliqués après coup par un script idempotent (`apply-raw-sql`).

```
docker compose up -d          # PostgreSQL vierge
npm run prisma:migrate:deploy  # tables (historique de migrations)
npm run prisma:apply-raw-sql    # extension, trigger, fonctions
npm run dbt -- build            # les 8 tables dataviz
```

## dbt

`packages/dbt-analytics` remplace les 8 anciennes vues matérialisées SQL brutes par un vrai projet dbt : `source` (tables Prisma) → `staging` (`stg_*`) → `intermediate` (`int_watches_enriched`, jointure commune) → `marts/dataviz` (8 modèles, un par table dataviz), avec tests génériques (`not_null`, `unique`, `relationships`) et un test singulier custom. Chaque mart garde son nom physique historique (`config(alias=...)`) : l'API continue de lire les mêmes tables sans aucun changement de code.

Le worker appelle `dbt build --select marts.dataviz` (au lieu de `REFRESH MATERIALIZED VIEW CONCURRENTLY`) toutes les 3h — si un test échoue, le job échoue explicitement au lieu de publier une donnée fausse. Détails : `packages/dbt-analytics/README.md`.

**`int_watches_enriched` (vue, non matérialisée) alimente aussi en direct l'endpoint `GET /dataviz/query`** — le moteur d'exploration dynamique de la page Profil (seul consommateur côté frontend actuel ; `getWatchTime`/`getWatchCount` sur les 8 marts sont gardés pour compatibilité/tests). Remplace un `LEFT JOIN episodes/seasons` + calcul de durée auparavant dupliqué dans 8 requêtes SQL du service — sans perte de fraîcheur (vue = toujours à jour, pas de cycle de refresh). C'est donc une dépendance directe et critique de l'app : sans elle (bootstrap dbt non exécuté), la page Profil répond en 500.

La CI reconstruit la base à partir de zéro à chaque run et compare le résultat au schéma courant (`prisma migrate diff --exit-code`) — toute dérive entre les migrations et `schema.prisma` fait échouer le build. Détails et procédure de baseline (base déjà provisionnée avant l'introduction des migrations) : `packages/db/prisma/README.md`.

## Sécurité

- JWT (access 15min / refresh 7j), hashage bcrypt, secret obligatoire en variable d'environnement (pas de fallback en dur)
- `helmet` (en-têtes HTTP) + rate limiting global sur l'API
- CORS restreint aux origines configurées
- `.env` jamais commité (voir `.env.example`)
- **Data API Supabase fermée** : l'application n'utilise jamais l'API REST de Supabase (tout passe par Prisma en connexion directe). Les rôles `anon` / `authenticated`, accessibles à quiconque a la clé publishable, n'ont aucun droit sur le schéma `public`, ni sur les objets futurs. dbt refait ce `REVOKE` à chaque build (migration `lock_down_supabase_data_api`, détail dans `packages/db/prisma/README.md`).
- **RLS** sur toutes les tables, policies par utilisateur sur les tables user-scoped (voir § Listes partagées).

## Lexique

| Terme | Définition |
| --- | --- |
| TMDB | The Movie Database — API externe de métadonnées films/séries |
| PL/pgSQL | Procedural Language/PostgreSQL |
| MV | Materialized View — vue pré-calculée |
| BullMQ | Librairie de jobs asynchrones basée sur Redis |
| JWT | JSON Web Token — authentification stateless |

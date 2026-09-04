# Architecture

## Vue d'ensemble

eMDB suit une architecture **monorepo** (npm workspaces) avec séparation claire entre :

- **API REST** (NestJS) — expose toutes les fonctionnalités métier
- **Worker** (BullMQ + Redis) — tâches asynchrones et planifiées
- **Packages partagés** — logique métier réutilisable (clients API, mapping, sync, recommandation)
- **Base de données** (PostgreSQL) — stockage principal, avec vues matérialisées pour la dataviz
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
│   └── recommender/            # Algorithme de similarité (Jaccard)
│
├── scripts/                  # Scripts utilitaires (imports one-off)
├── docker-compose.yml         # Environnement de dev local
└── package.json                # Workspaces npm
```

## Modules fonctionnels (API)

| Module | Rôle |
| --- | --- |
| `auth` | Inscription/connexion, JWT access+refresh, sessions stateless |
| `users` | Profil, avatar, recherche d'utilisateurs |
| `titles` | Films & séries : recherche, détail, import TMDB à la demande, recommandations |
| `people` | Acteurs/réalisateurs : détail, filmographie, résolution Wikidata |
| `studios` | Studios de production |
| `seasons-episodes` | Hiérarchie saisons/épisodes d'une série |
| `credits` | Casting & crew, groupés par rôle |
| `watches` | Visionnages, progression de série, calendrier des épisodes non vus, suivi de séries |
| `ratings` | Notation (0-10) titres/épisodes |
| `lists` | Listes personnalisées, partage avec permissions |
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

28 tables (utilisateurs, médias, personnes, cast/crew, séries, activité utilisateur, listes, notifications, recommandations, logs de sync), 8 vues matérialisées et 2 fonctions PL/pgSQL. Détail complet : [Dictionnaire de données](./Dictionnaire-de-données).

**Vues matérialisées** (8) : temps de visionnage et nombre de visionnages, ventilés par période / genre / pays / animation — vs live-action. Rafraîchies toutes les 3h via `REFRESH MATERIALIZED VIEW CONCURRENTLY`.

**Fonctions PL/pgSQL** : `fn_episodes_non_vus(user_id, title_id)` (calendrier), `fn_progress_serie(user_id, title_id)` (progression par saison).

## Migrations

Le schéma (`packages/db/prisma/schema.prisma`) est versionné via **Prisma Migrate** — chaque évolution de table est un fichier SQL horodaté dans `packages/db/prisma/migrations/`, appliqué séquentiellement. Les objets hors du domaine Prisma (extension `pgcrypto`, triggers, fonctions PL/pgSQL, vues matérialisées) restent en SQL brut (`packages/db/sql/db_init.sql`) et sont appliqués après coup par un script idempotent (`apply-raw-sql`).

```
docker compose up -d          # PostgreSQL vierge
npm run prisma:migrate:deploy  # tables (historique de migrations)
npm run prisma:apply-raw-sql    # triggers, fonctions, vues matérialisées
```

La CI reconstruit la base à partir de zéro à chaque run et compare le résultat au schéma courant (`prisma migrate diff --exit-code`) — toute dérive entre les migrations et `schema.prisma` fait échouer le build. Détails et procédure de baseline (base déjà provisionnée avant l'introduction des migrations) : `packages/db/prisma/README.md`.

## Sécurité

- JWT (access 15min / refresh 7j), hashage bcrypt, secret obligatoire en variable d'environnement (pas de fallback en dur)
- `helmet` (en-têtes HTTP) + rate limiting global sur l'API
- CORS restreint aux origines configurées
- `.env` jamais commité (voir `.env.example`)

## Lexique

| Terme | Définition |
| --- | --- |
| TMDB | The Movie Database — API externe de métadonnées films/séries |
| PL/pgSQL | Procedural Language/PostgreSQL |
| MV | Materialized View — vue pré-calculée |
| BullMQ | Librairie de jobs asynchrones basée sur Redis |
| JWT | JSON Web Token — authentification stateless |

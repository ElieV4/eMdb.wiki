# Déploiement cloud (gratuit)

Ce document décrit comment eMDB est déployé en cloud, entièrement sur des offres gratuites, et comment l'administrer au quotidien.

## Vue d'ensemble

| Composant       | Service            | URL                       |
| --------------- | ------------------- | -------------------------- |
| Frontend (`apps/web`) | Vercel         | à compléter après création du projet |
| Backend (`apps/api` + workers) | Render (Web Service) | à compléter après création du service |
| Base de données | Supabase (Postgres)  | dashboard.supabase.com     |
| Redis (BullMQ)  | Upstash               | console.upstash.com        |
| Keep-alive      | cron-job.org          | console.cron-job.org       |

Le dev local (`docker-compose up -d`) n'est pas affecté par ce qui suit : il continue de tourner avec Postgres/Redis en conteneurs locaux et `api`/`worker` comme deux conteneurs séparés.

## Pourquoi un seul service Render (API + workers)

Les "background workers" Render dédiés ne sont plus gratuits (7$/mois min). Pour rester 100% gratuit, le service Render unique qui héberge `apps/api` lance aussi les workers BullMQ (`apps/worker`) **comme process enfant** au démarrage, quand la variable d'env `EMBED_WORKER=true` est positionnée (voir `apps/api/src/main.ts`). En local, `docker-compose.yml` force `EMBED_WORKER=false` sur le conteneur `api` : le conteneur `worker` reste séparé, comportement inchangé.

## Pourquoi le ping keep-alive

- **Render (free)** : le service se met en veille après 15 min sans trafic HTTP. Un ping toutes les 5 min le maintient éveillé en continu, ce qui reste largement sous le quota de 750h/mois du compte pour un seul service.
- **Supabase (free)** : le projet est mis en pause après 1 semaine sans requête DB. Le ping keep-alive tape aussi `/health/db` (une requête `SELECT 1`) pour l'éviter.
- Garder le service éveillé en continu a un effet de bord utile : les cron BullMQ internes du worker (sync TMDB quotidien/hebdo, notifications, recommandations mensuelles — voir `apps/worker/src/worker.ts` et `cron.ts`) se déclenchent normalement, sans avoir eu besoin de les réécrire en endpoints déclenchés manuellement.

**Pourquoi cron-job.org et pas GitHub Actions** : le déclencheur `schedule` de GitHub Actions n'est pas fiable à l'échelle de la minute — mesuré en pratique sur ce repo, l'intervalle réel entre deux exécutions était en moyenne de ~4h (jusqu'à 6h40) pour une configuration à 5 min, largement au-delà des 15 min de tolérance de Render. cron-job.org (gratuit, jusqu'à 1 min d'intervalle) est un service dédié à ce cas d'usage et respecte l'intervalle configuré.

## Provisionnement (à faire une fois)

### 1. Supabase (base de données)

1. Créer un projet sur [supabase.com](https://supabase.com).
2. Récupérer la connection string — **utiliser le "Session pooler" (IPv4)**, pas la connexion directe : depuis fin 2023 la connexion directe (port 5432 sur `db.<ref>.supabase.co`) est IPv6-only sauf add-on payant, et Render/la plupart des réseaux n'ont pas de sortie IPv6. Project Settings > Database > Connection string > onglet **Session pooler** :
   ```
   postgresql://postgres.<project-ref>:[PASSWORD]@aws-0-<région>.pooler.supabase.com:5432/postgres
   ```
   C'est cette chaîne qui sert de `SUPABASE_DB_URL` / `DATABASE_URL` partout (localement pour appliquer le schéma, et sur Render).
3. Appliquer le schéma (base vierge, pas de données à migrer) via l'historique de migrations Prisma, puis les objets hors-Prisma (triggers, fonctions, vues matérialisées) :
   ```bash
   DATABASE_URL="$SUPABASE_DB_URL" npm run prisma:migrate:deploy
   DATABASE_URL="$SUPABASE_DB_URL" npm run prisma:apply-raw-sql
   ```
   Aucune dérive possible entre `schema.prisma` et la base : les migrations sont générées à partir du schéma et appliquées telles quelles (voir [Architecture § Migrations](./Architecture#migrations)). La CI fait déjà cette vérification (`prisma migrate diff --exit-code`) à chaque run.
4. **Vérifier que la Data API Supabase est fermée** : Dashboard > Advisors > Security ne doit signaler aucune erreur, et une requête anonyme doit être refusée (`401`) :
   ```bash
   curl -I "https://<project-ref>.supabase.co/rest/v1/user_watches" -H "apikey: <clé publishable>"
   ```
   À refaire après chaque migration appliquée en production : Supabase accorde par défaut tous les droits à `anon` / `authenticated` sur chaque nouvel objet (la migration `lock_down_supabase_data_api` retire ce défaut).
5. Générer le client Prisma en pointant sur cette base si besoin de vérifier :
   ```bash
   DATABASE_URL="$SUPABASE_DB_URL" npm run prisma:generate
   ```

> **Base Supabase déjà provisionnée avant l'introduction des migrations ?** Ne pas rejouer `migrate:deploy` dessus (les tables existent déjà). La baseliner à la place — voir `packages/db/prisma/README.md` § "Production (base déjà provisionnée avant l'introduction des migrations)".

### 2. Upstash (Redis)

1. Créer une base Redis sur [upstash.com](https://upstash.com) (région proche de celle choisie pour Render).
2. Récupérer l'URL `rediss://...` (TLS) — compatible telle quelle avec `ioredis`/BullMQ, aucun changement de code nécessaire.

### 3. Render (backend : API + workers)

1. Créer un Web Service sur [render.com](https://render.com), branché sur ce repo GitHub, Dockerfile = `apps/api/Dockerfile`.
2. Auto-deploy sur push `main` (activé par défaut).
3. Variables d'environnement à renseigner :
   - `DATABASE_URL` = connection string Supabase
   - `REDIS_URL` = URL Upstash (`rediss://...`)
   - `JWT_SECRET` = secret fort généré pour la prod (jamais celui du `.env` local)
   - `TMDB_API_KEY`, `TMDB_ACCESS_TOKEN`, `TMDB_BASE_URL`, `TMDB_IMAGE_BASE_URL`
   - `EMBED_WORKER` = `true`
   - `CORS_ORIGIN` = URL du frontend Vercel (ex. `https://emdb.vercel.app`)
   - `JWT_REFRESH_SECRET` = second secret fort (facultatif : sans lui, dérivé de `JWT_SECRET`)
   - Emails (confirmation d'inscription, mot de passe oublié) — Brevo, gratuit jusqu'à 300 emails/jour :
     - `MAIL_PROVIDER` = `brevo`
     - `BREVO_API_KEY` = clé API Brevo (SMTP & API › Clés API)
     - `MAIL_FROM` = expéditeur vérifié chez Brevo, ex. `eMDB <adresse@exemple.fr>`
     - `WEB_APP_URL` = URL du frontend Vercel, pour les liens des emails

     Sans `MAIL_PROVIDER`, aucun email n'est envoyé (le lien est seulement écrit dans les logs Render) : les nouveaux comptes ne peuvent pas confirmer leur adresse et « mot de passe oublié » ne fonctionne pas.
   - `PORT` = `3001` (ou la valeur imposée par Render)
4. Une fois déployé, noter l'URL du service (ex. `https://emdb.onrender.com`).

### 4. Vercel (frontend)

1. Créer un projet sur [vercel.com](https://vercel.com), branché sur ce repo, root directory = `apps/web`.
2. Auto-deploy sur push `main` (activé par défaut).
3. Variable d'environnement : `NEXT_PUBLIC_API_URL` = URL Render.

### 5. Keep-alive cron-job.org

1. Créer un compte gratuit sur [cron-job.org](https://cron-job.org).
2. Créer deux cronjobs (Create cronjob) :
   - URL `https://emdb.onrender.com/health`, intervalle 5 minutes.
   - URL `https://emdb.onrender.com/health/db`, intervalle 5 minutes.
3. Laisser les réglages par défaut (timeout, notifications d'échec) — l'essentiel est l'intervalle.

Pas de variable de repo à configurer : les deux URLs sont saisies directement dans l'interface cron-job.org.

## Administration au quotidien

- **Redéployer** : `git push` sur `main` suffit (Render et Vercel redéploient automatiquement).
- **Voir les logs backend** : dashboard Render > le service > onglet "Logs" (affiche à la fois l'API et le worker embarqué, préfixé `[api]` / `[worker]`).
- **Voir les logs frontend** : dashboard Vercel > le projet > onglet "Deployments" > logs du build/runtime.
- **Forcer un job manuellement** : `POST /admin/compute-recommendations` sur l'URL Render (voir Swagger de l'API).
- **Si Supabase se met en pause** malgré le keep-alive (ex. après une interruption prolongée du ping) : dashboard Supabase > le projet > bouton "Restore"/"Unpause" — la base redémarre en quelques minutes.
- **Si le service Render semble down** : dashboard Render > "Manual Deploy" > "Clear build cache & deploy" en dernier recours.

## Limites des tiers gratuits à surveiller

| Service  | Quota                              | Où vérifier |
| -------- | ------------------------------------ | ----------- |
| Render   | 750h/mois cumulées (tous services)   | Dashboard > Billing |
| Supabase | 500 Mo de stockage DB                | Dashboard > Database > Usage |
| Upstash  | 500k commandes Redis/mois, 256 Mo    | Dashboard > la base > Usage |
| Vercel   | 100 Go bande passante/mois (hobby)   | Dashboard > Usage |

Si un quota approche sa limite, c'est le signal pour soit optimiser (réduire la fréquence du keep-alive, limiter la concurrency BullMQ), soit passer un composant précis sur un plan payant — pas besoin de tout migrer.

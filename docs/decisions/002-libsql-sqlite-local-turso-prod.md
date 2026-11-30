# ADR 002 — @libsql/client sans ORM, SQLite en local et Turso en production

- Status: accepted
- Date: 2026-11-23
- Scope: story lot-6

## Context
Vercel a un système de fichiers éphémère : un fichier SQLite ne survit pas aux redéploiements. INTENT.md demande SQLite en local et Turso en production.

## Decision
Un seul client, `@libsql/client`, pour les deux environnements. `resolveDatabaseConfig` utilise Turso si `TURSO_DATABASE_URL` est défini (le token est alors obligatoire), sinon `file:pipeline.db`. Sur Vercel sans Turso, l'app refuse de démarrer. Le schéma est en SQL brut (`CREATE TABLE IF NOT EXISTS`).

## Considered options
- ORM (Drizzle, Prisma) — rejected because une seule table : la dépendance et l'outillage de migration ne se justifient pas.
- Deux drivers (better-sqlite3 en local, libSQL en prod) — rejected because deux implémentations du repository à maintenir.
- Postgres managé (Supabase, Neon) — rejected because INTENT.md impose Turso, et SQLite reste l'option la plus légère en local.

## Consequences
+ Même code et même dialecte SQL en local et en production.
− Aucun outil de migration : une évolution du schéma devra être gérée à la main, ou justifier un nouvel ADR.

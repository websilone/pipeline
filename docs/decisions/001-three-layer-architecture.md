# ADR 001 — Architecture en trois couches avec repository

- Status: accepted
- Date: 2026-11-19
- Scope: framing

## Context
INTENT.md impose : présentation → service → données, et un passage de SQLite à une base managée qui ne touche que la couche données. Les règles métier doivent être testables unitairement.

## Decision
- `src/app` + `src/components` : présentation, appellent uniquement `@/services`.
- `src/services` : règles métier (étapes, relances), dépendent de l'interface `ContactRepository`.
- `src/data` : seule couche qui parle à la base ; `createContactRepository()` choisit l'implémentation.

## Considered options
- Accès base direct depuis les Server Actions / Server Components — rejected because ça mêle règles métier et SQL, et un changement de base toucherait la présentation.
- Service qui importe directement le client libSQL — rejected because les tests unitaires du service auraient besoin d'une vraie base.

## Consequences
+ Les services se testent avec un faux repository ; changer de base = une nouvelle implémentation de `ContactRepository`.
− Une couche d'indirection de plus pour un CRUD simple.

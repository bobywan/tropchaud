<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

## Projet TropChaud

Application web de demandes de devis pour un artisan en climatisation : les clients déposent une demande et reçoivent un code de suivi `CLIM-XXXXXX` ; l'artisan gère les demandes et les devis PDF depuis un espace admin. Voir `README.md`.

- Stack : Next.js App Router, TypeScript strict, Tailwind v4, Prisma 7 (PostgreSQL), Auth.js v5, MinIO (S3).
- Lint et format : Biome seul (pas d'ESLint ni de Prettier). Vérifier avec `npm run check`, `npm run typecheck`, puis `npm run build`.
- Server Components par défaut ; `"use client"` seulement si nécessaire. Imports internes avec l'alias `@/`.
- Variables d'environnement : les ajouter à `.env.example` (commité), jamais de secret dans le dépôt.
- `scripts/sync-boilerplate.sh` resynchronise la config depuis `boby-boilerplate` (`npm run sync`).

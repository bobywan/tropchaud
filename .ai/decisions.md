# Décisions

Journal des décisions d'architecture. Format : voir `README.md`.

## [2026-12-12] Cursor abandonné, seul Claude Code

**Contexte :** Cursor n'est plus utilisé ; Claude Code ne lit pas `.cursor/`.
**Décision :** Les règles propres au projet sont rapatriées dans `AGENTS.md` (importé par `CLAUDE.md`) et `.cursor/` est supprimé.
**Alternatives écartées :** Garder `.cursor/` en parallèle, ce qui dupliquerait des règles génériques déjà couvertes ailleurs.
**Conséquences :** Une seule source de règles. `scripts/sync-boilerplate.sh` ne retélécharge plus `.cursor/`.

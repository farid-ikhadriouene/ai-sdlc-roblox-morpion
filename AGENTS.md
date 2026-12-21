# Projet Roblox : Morpion (Rojo + Luau)

## Architecture
- `src/shared/` : constantes, types, noms de RemoteEvents (source de vérité unique).
- `src/server/` : autorité serveur complète (grille, tour par tour, validation, victoire/nul).
- `src/client/` : affichage `ScreenGui` et envoi des actions (aucune logique de victoire).
- `docs/specs/` : spécifications fonctionnelles avant toute implémentation.

## Règles strictes
- Utilise `--!strict` dans les fichiers Luau quand c'est pertinent.
- Valide systématiquement tous les arguments reçus par le serveur (types, bornes, tour du joueur).
- Ne modifie jamais `morpion.rbxl` ni `rokit.toml` sans demande explicite.
- Fais des changements petits et ciblés, faciles à relire dans `git diff`.

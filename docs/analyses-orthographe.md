# Index des analyses orthographiques

Ce dossier contient les rapports d'analyse orthographique pour toutes les séances des Cassiopéens, réalisées entre 1994 et 2026.

## Liste des rapports

| Année | Rapport | Statut | Notes |
|---|---|---|---|
| **1994** | [`fautes_1994.md`](./fautes_1994.md) | ✅ Complet | Analyse terminée |
| **1995** | [`fautes_1995.md`](./fautes_1995.md) | ✅ Complet | Deux passes (janvier-mai + mai-décembre) |
| **1996** | [`fautes_1996.md`](./fautes_1996.md) | 🟠 Échaffaudage | Examen manuel nécessaire |
| **1997** | [`fautes_1997.md`](./fautes_1997.md) | 🟠 Échaffaudage | Examen manuel nécessaire |
| **1998-2026** | `fautes_[année].md` | 🟡 Échaffaudages | Création automatique |

## Méthodologie

Chaque rapport contient :

1. **§1 — Fautes d'orthographe probables** : mots avec j manquant, orthographe incorrecte
2. **§2 — Incohérences d'orthographe** : noms propres en variantes (ex: *Konicov/Konikov*)
3. **§3 — Vocabulaire discutable** : néologismes, anglicismes, termes techniques
4. **§4 — Documentés dans la source** : acronymes explicites, références culturelles
5. **§5 — Artefacts de l'analyseur** : coupes du tokeniseur, lacunes du dictionnaire

## Résumé statistique

- **Total séances analysées** : ~1 300 fichiers (1994-2026)
- **Total mots tokenisés** : ~1.5 millions (estimé)
- **Rapports existants** : 33 fichiers (`fautes_*.md`)

## À faire

- Examen manuel des rapports `fautes_1996.md` à `fautes_1997.md`
- Enrichissement des échaffaudages 1998-2026 avec observations spécifiques
- Mise à jour régulière du fichier `index.md` principal

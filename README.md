# Exercice intégrateur — Skill `relecture-avant-push`

Ce dépôt documente la conception complète d'une skill d'agent en sept étapes, du contexte initial jusqu'au versionnage, pour relire un composant React/TypeScript ou un module Laravel/PHP avant un `git push` ou une pull request.

## Contenu du dossier

| Étape | Fichier | Rôle |
| :--- | :--- | :--- |
| 1 | `contexte.md` | Décor du besoin, pile technique et conventions (sans aucune consigne d'agent) |
| 2 | `journal-prompts.md` | Dix prompts réellement saisis et extraction des éléments récurrents |
| 3 | `pourquoi-une-skill.md` | Justification du choix d'une skill plutôt qu'une règle, un prompt ou un MCP |
| 4 | `candidats.md` | Trois skills publiques sourcées (dépôts officiels + annuaire `skills.sh`) |
| 5 | `audit.md` | Audit en 5 étapes des fichiers placés dans `quarantaine/` et verdicts motivés |
| 6 | `SKILL.md` | Version recréée maison (55 lignes, 100 % texte, hors ligne) |
| 7 | `tests-validation.md` | Résultats des tests sur 3 cas (dont 1 cas d'erreur) |

## Périmètre d'installation et justification

**Périmètre retenu : dépôt du projet (usage d'équipe).**
La skill encode des conventions propres au projet (isolation multi-établissement `AppartientAEtablissement`, gardes `<RequireRole />`, interface en français, exigences d'accessibilité). L'installer dans le dépôt du projet plutôt que dans le dossier global personnel garantit que chaque membre de l'équipe applique exactement les mêmes critères et que les évolutions de la skill sont versionnées avec le code.

## Installation

Copiez le fichier `SKILL.md` dans le répertoire de skills de votre dépôt (selon votre outil) :

```bash
mkdir -p .agents/skills/relecture-avant-push
cp SKILL.md .agents/skills/relecture-avant-push/SKILL.md
```

*(Pour Claude Code : `.claude/skills/relecture-avant-push/SKILL.md`.)*

## Utilisation

Avant un `git push` ou l'ouverture d'une PR, invoquez la skill en indiquant un fichier local ou un diff :

```text
Utilise la skill relecture-avant-push pour relire frontend/src/components/AbsenceBanner.tsx
```

La skill retourne les constats classés par gravité (`Bloquant`, `Important`, `Mineur`) avec `[fichier:ligne]`, le risque concret, la piste de correction et un verdict final (`PRÊT À POUSSER` ou `À CORRIGER AVANT PUSH`).

## Limites connues

- **Hors ligne et statique** : la skill n'exécute pas `php artisan test`, `vitest` ni les linters ; elle vérifie le code lu et signale les tests manquants, mais ne remplace pas la CI.
- **Portée ciblée** : conçue pour une revue de fichier ou de diff de taille raisonnable, pas pour l'audit d'un dépôt complet en une seule passe.
- **Relecture humaine requise** : le verdict assiste la décision mais le développeur reste responsable du code poussé.

# Candidats — Trois skills publiques pour la relecture avant push

Recherche effectuée en partant des dépôts officiels d'éditeurs puis des annuaires de skills (`skills.sh` / GitHub). Les trois liens ont été vérifiés et les fichiers téléchargés en quarantaine.

---

## Candidate 1 — `vercel-react-best-practices` (Dépôt officiel d'éditeur + annuaire `skills.sh`)
- **Source** : [github.com/vercel-labs/agent-skills — `skills/react-best-practices/SKILL.md`](https://github.com/vercel-labs/agent-skills/blob/main/skills/react-best-practices/SKILL.md) (également référencée sur `skills.sh` via `npx skills add vercel-labs/agent-skills --skill vercel-react-best-practices`)
- **Auteur** : Vercel Engineering (`vercel-labs`)
- **Licence** : MIT
- **Popularité / Installations** : Dépôt officiel Vercel Labs largement adopté dans l'écosystème `skills.sh` (plusieurs dizaines de milliers d'installations cumulées et de nombreux dépôts dépendants).
- **Pourquoi retenue** : Couvre directement la relecture de composants React et priorise les règles par niveau d'impact (`CRITICAL` à `LOW`).

---

## Candidate 2 — `requesting-code-review` (Annuaire `skills.sh` / créateur reconnu)
- **Source** : [github.com/obra/superpowers — `skills/requesting-code-review/SKILL.md`](https://github.com/obra/superpowers/blob/main/skills/requesting-code-review/SKILL.md) (référencée sur `skills.sh` et les annuaires communautaires de skills)
- **Auteur** : Jesse Vincent (`obra`)
- **Licence** : MIT
- **Popularité / Installations** : Dépôt `obra/superpowers` parmi les frameworks de skills les plus populaires sur GitHub (> 300 000 étoiles cumulées).
- **Pourquoi retenue** : Encadre précisément la relecture avant fusion, distingue les niveaux de gravité (`Critical`, `Important`, `Minor`) et lutte contre les rationalisations qui poussent à sauter la revue.

---

## Candidate 3 — `code-review` (Dépôt officiel d'éditeur)
- **Source** : [github.com/anthropics/claude-plugins-official — `plugins/code-review/commands/code-review.md`](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/code-review/commands/code-review.md)
- **Auteur** : Anthropic (`anthropics`)
- **Licence** : Apache-2.0
- **Popularité / Installations** : Plugin officiel distribué dans le catalogue principal `claude-plugins-official` d'Anthropic.
- **Pourquoi retenue** : Définit une approche « high signal » qui élimine les faux positifs et le bruit cosmétique lors des revues de diff.

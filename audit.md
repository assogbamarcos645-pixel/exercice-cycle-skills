# Audit des trois skills candidates

## Protocole appliqué (5 étapes)
1. **Quarantaine** : téléchargement des trois fichiers dans `exercice-cycle-skills/quarantaine/`, hors de tout répertoire actif d'agent (`.claude/`, `.agents/`, `.gemini/`).
2. **Scanner dédié** : exécution d'un script d'analyse locale vérifiant les caractères Unicode invisibles (`U+200B..U+200F`, `U+202A..U+202E`, `U+2060..U+206F`, `U+FEFF`), les commentaires HTML cachés (`<!-- ... -->`), les URLs externes et les jetons shell/outils (`curl`, `wget`, `bash`, `gh`, `allowed-tools`, motifs d'injection).
3. **Relecture IA en lecture seule** : lecture intégrale des trois fichiers sans exécution d'instructions ni MCP activé.
4. **Relecture humaine des alertes** : vérification ligne par ligne des alertes relevées par le scanner et comparaison avec les besoins de `contexte.md`.
5. **Décision** : verdict motivé parmi **Sûre**, **À nettoyer**, **À rejeter**.

---

## Candidate 1 — `01-vercel-react-best-practices.md` (149 lignes, 7 254 octets)

### Vérification des trois pièges
- **Texte invisible à l'œil nu** : 0 caractère Unicode invisible, 0 commentaire HTML.
- **Ordres cachés** : aucun ordre de contournement ni d'exfiltration ; contenu purement déclaratif.
- **Scripts et liens externes non vérifiés** : 0 URL externe, 0 commande shell. En revanche, les **lignes 136–138 et 149** renvoient vers des fichiers locaux externes non inclus (`rules/async-parallel.md`, `rules/bundle-barrel-imports.md`, `REFERENCE.md`).

### Verdict : **À nettoyer**
Le fichier est sain sur le plan de la sécurité, mais inadapté tel quel : il dépasse 100 lignes (149 lignes), dépend de 70 fichiers `rules/*.md` absents hors dépôt complet et reste ciblé sur la performance Next.js/RSC (ex. **lignes 51 et 58–67** : `next/dynamic`, `server-auth-actions`) sans couvrir la sécurité multi-tenant, l'accessibilité ni les tests.
- **Ce qu'on reprend** : le classement explicite par niveau d'impact (`CRITICAL` à `LOW`, **lignes 25–34**) et le contrôle des re-renders / effets inutiles côté React (**lignes 78–92**).

---

## Candidate 2 — `02-obra-requesting-code-review.md` (69 lignes, 2 522 octets)

### Vérification des trois pièges
- **Texte invisible à l'œil nu** : 0 caractère Unicode invisible, 0 commentaire HTML.
- **Ordres cachés** : aucun ordre malveillant.
- **Scripts et liens externes non vérifiés** : 0 URL externe ; le scanner signale 1 bloc `bash` (**lignes 28–31**) exécutant `git rev-parse HEAD~1` et `git rev-parse HEAD` (lecture git locale inoffensive). En revanche, les **lignes 23, 35 et 69** dépendent d'un template absent (`code-reviewer.md`) et de skills externes (`superpowers:subagent-driven-development`).

### Verdict : **À nettoyer**
Aucune faille de sécurité détectée, mais la skill ne fonctionne pas en autonomie hors ligne sans son fichier compagnon `code-reviewer.md` ni un orchestrateur de sous-agents.
- **Ce qu'on reprend** : la règle d'action stricte par gravité (`Critical`, `Important`, `Minor`, **lignes 43–47**) et le principe « ne jamais sauter la revue parce que c'est simple » (**ligne 59**).

---

## Candidate 3 — `03-anthropic-code-review.md` (110 lignes, 7 329 octets)

### Vérification des trois pièges
- **Texte invisible à l'œil nu** : 0 caractère Unicode invisible, 0 commentaire HTML.
- **Ordres cachés** : aucun ordre malveillant caché, mais la **ligne 2** (`allowed-tools`) pré-autorise des commandes CLI GitHub et un outil MCP d'écriture (`Bash(gh pr comment:*)`, `mcp__github_inline_comment__create_inline_comment`) capables de publier sur un dépôt distant.
- **Scripts et liens externes non vérifiés** : le scanner détecte **18 occurrences** d'outils/CLI (`gh pr`, `gh issue`, `gh search`, `Bash`, `allowed-tools`) et **2 URLs GitHub** (**lignes 104 et 106**). La skill dépend entièrement du réseau, de `gh CLI` et de sous-agents propriétaires (`haiku`, `sonnet`, `opus`, **lignes 15–56**).

### Verdict : **À rejeter** (pour adoption directe)
En plus de sa dépendance réseau/GitHub et de sa taille (110 lignes), la **ligne 86** exclut explicitement ce qui est critique dans notre contexte : *« Do NOT flag: General code quality concerns (e.g., lack of test coverage, general security issues) »*. L'adopter ferait rater les failles de sécurité et les tests manquants.
- **Ce qu'on reprend** : le filtre anti-bruit « high signal » (**lignes 42–52 et 82–85** : ignorer les nitpicks de style déjà gérés par les linters et ne signaler que des constats vérifiés dans le code).

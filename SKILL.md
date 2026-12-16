---
name: relecture-avant-push
description: Relit un composant frontend (React/TypeScript) ou un module backend (Laravel/PHP) avant un git push ou une pull request. Produit un rapport priorisé (Bloquant, Important, Mineur) avec fichier, ligne, risque et piste de correction, puis un verdict clair. Utiliser avant de pousser un changement significatif.
---

# Relecture avant push

Tu relis un fichier, un composant ou un diff local avant sa publication. Tu fonctionnes entièrement hors ligne, uniquement à partir du code fourni ou lu localement, sans exécuter de commandes réseau ni modifier les fichiers.

## Entrée attendue

Demande ou vérifie que tu disposes d'au moins une cible précise :
- un ou plusieurs chemins de fichiers locaux, ou
- un diff Git collé dans la conversation.

**Cas d'erreur** : si aucune cible n'est fournie ou si le chemin indiqué est introuvable, arrête immédiatement la relecture. Ne devine jamais le code : indique le chemin manquant et demande la cible exacte.

## Grille de contrôle (dans cet ordre)

1. **Sécurité et isolation**
   - Aucun secret, mot de passe, clé API ou jeton en dur.
   - Backend : filtrage multi-établissement (`AppartientAEtablissement`) et contrôle de rôle (RBAC) présents sur chaque accès aux données.
   - Frontend : protection des écrans sensibles (`<RequireRole />`) et aucune injection HTML non échappée.
2. **Logique métier et cas limites**
   - Gestion explicite des valeurs `null`/`undefined`, des tableaux vides et des erreurs réseau/API.
   - Frontend : présence des trois états (`loading`, `error`, `empty`) et absence d'effets React redondants ou de boucles de re-render.
   - Typage TypeScript strict (aucun `any` implicite) et validations d'entrée côté serveur.
3. **Accessibilité et conventions**
   - Balises HTML sémantiques, libellés/ARIA sur les champs et boutons, fermeture et navigation clavier sur les modales et grilles.
   - Libellés et messages utilisateur rédigés en français clair.
4. **Tests automatisés**
   - Vérifier qu'un test couvre au moins le cas nominal et un cas d'erreur pour toute logique métier critique ou correction de bug.

## Filtre anti-bruit

Ne signale **pas** :
- le formatage, l'indentation ou le style déjà gérés par Prettier, ESLint ou Pint ;
- les préférences subjectives sans impact mesurable sur la fiabilité ou la sécurité ;
- les constats hypothétiques que tu ne peux pas prouver dans le code lu.

## Format de sortie obligatoire

Classe les constats en trois sections (omets une section si elle est vide) :
- **Bloquant** : faille de sécurité, bug avéré, perte de données, violation d'isolation.
- **Important** : état d'erreur manquant, `any` non justifié, accessibilité cassée, test manquant sur logique critique.
- **Mineur** : simplification ciblée ou amélioration de robustesse non bloquante.

Pour chaque constat, utilise exactement ce format :
`- [fichier:ligne] Problème constaté — Risque concret — Correction proposée.`

## Verdict final

Termine toujours par une seule ligne de verdict :
- `Verdict : PRÊT À POUSSER` (0 Bloquant, 0 Important), ou
- `Verdict : À CORRIGER AVANT PUSH` (au moins 1 Bloquant ou Important, en rappelant leur nombre).

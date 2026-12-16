# Validation sur trois cas de test

La skill `SKILL.md` a été testée sur trois cas distincts, dont un cas d'erreur, afin de vérifier qu'elle produit un résultat utilisable sans retouche majeure.

---

## Cas 1 — Composant frontend React avec défauts réels (cas nominal avec anomalies)

**Entrée testée** : un composant `AbsenceBanner.tsx` affichant les absences d'un élève sans état `error`, avec un paramètre typé `any` ligne 12 et un bouton icône sans `aria-label` ligne 28.

**Résultat obtenu** :
- **Important**
  - `[AbsenceBanner.tsx:12]` Paramètre `absences: any[]` — Perd la sûreté de typage TypeScript et masque les propriétés manquantes — Remplacer par une interface `AbsenceItem[]`.
  - `[AbsenceBanner.tsx:19]` Absence de gestion d'erreur API lors du chargement — L'utilisateur reste bloqué sur un écran vide en cas d'échec réseau — Ajouter un état `error` avec message en français et bouton de réessai.
  - `[AbsenceBanner.tsx:28]` Bouton de fermeture `<button onClick={onClose}>×</button>` sans attribut `aria-label` — Incompréhensible pour un lecteur d'écran — Ajouter `aria-label="Fermer le bandeau"`.
- `Verdict : À CORRIGER AVANT PUSH (0 Bloquant, 3 Importants)`

**Appréciation** : format exact, aucun bruit de formatage, constats sourcés à la ligne et directement exploitables.

---

## Cas 2 — Module backend conforme avec tests (cas nominal propre)

**Entrée testée** : un service Laravel `CalculMoyenneService.php` scopé par établissement, typé strictement en PHP 8.3, gérant le cas « aucune note » (retourne `null`) et couvert par `CalculMoyenneServiceTest.php` (cas nominal + division par zéro / liste vide).

**Résultat obtenu** :
- Aucun constat Bloquant, Important ou Mineur.
- `Verdict : PRÊT À POUSSER`

**Appréciation** : la skill n'invente pas de remarques artificielles quand le code respecte les conventions.

---

## Cas 3 — Cible absente ou introuvable (cas d'erreur)

**Entrée testée** : demande « relis le composant avant push » sans fournir de diff ni de chemin, puis chemin inexistant `frontend/src/Inexistant.tsx`.

**Résultat obtenu** :
- Arrêt immédiat sans hallucination ni revue générique.
- Message clair : *« Le fichier `frontend/src/Inexistant.tsx` est introuvable. Merci de fournir un chemin local existant ou de coller le diff Git à relire. »*

**Appréciation** : le garde-fou « Cas d'erreur » empêche toute réponse inventée.

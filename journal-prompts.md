# Journal des prompts répétés

Voici dix prompts réellement saisis avant de pousser un composant ou un module. Ils sont recopiés tels quels, fautes et formulations rapides comprises. Les passages en **gras** correspondent aux éléments qui reviennent dans au moins six entrées.

## Les 10 entrées brutes

1. `relis mon composant BulletinTable.tsx avant que je push, regarde si ya des bugs, des problemes de types typescript et si j'ai rien oublié coté accessibilité. dis moi ce qui est bloquant`
   - Éléments récurrents : **relis avant push**, **bugs / cas limites**, **typage / conventions**, **accessibilité**, **classer ce qui est bloquant**.

2. `fais moi une review rapide de PaiementController.php stp. verifie bien l'isolation etablissement et les roles, les cas d'erreur et si les tests couvrent bien le truc. pas de blabla de style`
   - Éléments récurrents : **review avant push**, **sécurité / rôles**, **cas d'erreur**, **vérifier les tests**, **pas de remarques cosmétiques**.

3. `check ce diff avant mon commit : est ce que ya un risque de securite, un bug sur les etats vides ou loading, et donne moi les lignes exactes a corriger`
   - Éléments récurrents : **check avant commit**, **sécurité**, **bugs / états vides**, **citer fichier et ligne exacte**.

4. `peux tu relire AbsenceForm.tsx ? regarde surtout les types, les erreurs reseau non gerees, le clavier / aria, et liste par ordre de gravite (bloquant / mineur)`
   - Éléments récurrents : **relire avant push**, **typage**, **cas d'erreur**, **accessibilité**, **classer par gravité**.

5. `j'ai fini le module ExportCsvService.php, relis le comme un senior avant que je pousse sur github. signale les failles secu, les edge cases, et si il manque un test`
   - Éléments récurrents : **relire avant push**, **sécurité**, **bugs / edge cases**, **vérifier les tests**.

6. `avant que je push EleveDetailModal.tsx regarde si ya des any qui trainent, si l'erreur API est bien affichee, si on peut fermer au clavier et dis moi juste si c'est ok ou pas`
   - Éléments récurrents : **avant push**, **typage**, **cas d'erreur**, **accessibilité**, **verdict prêt ou non**.

7. `review mon dernier fichier NoteGrid.tsx : je veux juste les vrais problemes (pas le formatage), avec le numero de ligne, le pourquoi et comment fixer. verifie les cas limites`
   - Éléments récurrents : **review**, **pas de remarques cosmétiques**, **citer ligne + correction**, **bugs / cas limites**.

8. `controle rapide de DashboardDirecteurController.php avant PR : verifie les permissions, les requetes sql lentes, les cas null et dis moi les points bloquants avec la ligne`
   - Éléments récurrents : **avant PR**, **sécurité / permissions**, **bugs / cas null**, **classer bloquants**, **citer la ligne**.

9. `relis ParentNotifications.tsx avant que je fasse ma pr. verifie que y'a pas de secret en dur, que les etats loading/error/empty sont la, que les tests suivent, et donne un verdict`
   - Éléments récurrents : **relire avant PR**, **sécurité (secrets)**, **bugs / états**, **vérifier les tests**, **verdict**.

10. `fais une revue critique de FraisService.php avant push, ignore les details de style, concentre toi sur la logique metier, la securite multi-tenant, les tests manquants et classe par priorite`
    - Éléments récurrents : **avant push**, **pas de détails de style**, **bugs / logique**, **sécurité**, **vérifier les tests**, **classer par priorité**.

---

## Éléments communs identifiés (présents dans au moins 6 prompts sur 10)

1. **Détection de bugs et cas limites (9/10)** : vérifier les valeurs nulles, les états `loading`/`error`/`empty` et la logique métier avant de pousser.
2. **Vérification de sécurité et d'accès (7/10)** : contrôler l'isolation des données, les permissions/rôles et l'absence de secrets en dur.
3. **Priorisation par gravité avec verdict clair (7/10)** : distinguer les points bloquants des points mineurs et conclure si le code est prêt à être poussé.
4. **Constat sourcé et actionnable (6/10)** : indiquer le fichier, la ligne concernée, le risque concret et une piste de correction, sans bruit de formatage/style.
5. **Contrôle de la couverture de tests (6/10)** : signaler si les cas nominaux ou les cas d'erreur manquent de tests automatisés.

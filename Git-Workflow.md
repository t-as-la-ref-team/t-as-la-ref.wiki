# Git Workflow

- [Présentation des branches](#présentation-des-branches)
- [Mise en place d'une feature](#mise-en-place-dune-feature)
- [Rebase de la feature à partir de la branche `dev`](#rebase-de-la-feature-à-partir-de-la-branche-dev)
- [Fusion d'une feature dans `dev`](#fusion-dune-feature-dans-dev)
- [Conseils Supplémentaires](#conseils-supplémentaires)
- [Crédits](#crédits)

## Présentation des branches

![image](https://github.com/user-attachments/assets/666a806c-fa9f-4ea7-868d-ca073be06dfd)

**Master/Main**: Branche principale contenant les versions stables du projets

**Dev/Develop**: Branche de développement "continue"

**Feature**: Branches de développement spécifique à une fonctionnalité

## Mise en place d'une Feature

1. **Assurez-vous d'avoir le projet à jour :**

```bash
   git fetch
```

2. **Passage sur la branche `origin/dev`**

```bash
   git checkout origin/dev
```

3. **Création d'une branche `feature/` à partir de `dev`**

```bash
   git checkout -b feature/<nom_de_feature>
```

4. **Commencez à travailler sur votre fonctionnalité et faites des commits réguliers :**

```bash
    git add .
    git commit -m "Ajout de la fonctionnalité X"
```

*Préférez des commits par fonctionnalité et ne pas surcharger de commit.*

## Rebase de la feature à partir de la branche `dev`:

1. **Assurez-vous d'être sur la branche `feature/<nom_de_feature>` :**

```bash
    git checkout feature/<nom_de_feature>
```

2. **Assurez-vous d'avoir le projet à jour :**

```bash
   git fetch
   git pull
```

3. **Rebase la branche `dev` sur `feature/<nom_de_feature>` :**

```bash
    git rebase origin/dev
```

4. **Résolvez les conflits s'il y en a, puis continuez le rebase :**

```bash
    git add <fichiers_résolus>
    git rebase --continue
```

*Répétez les étapes de résolution des conflits si nécessaire jusqu'à ce que le rebase soit terminé.*

5. **Poussez les modifications rebased vers le dépôt distant :**

```bash
    git push --force-with-lease origin feature/nom_de_feature
```

*Note : L'option `--force-with-lease` est utilisée pour forcer la mise à jour de la branche distante tout en protégeant contre les écrasements involontaires.*

## Fusion d'une feature dans `dev`

1. **Après avoir push sur votre branche feature, accédez à votre dépôt GitHub.**

2. **Créez une Pull Request (PR) :**
    - Cliquez sur le bouton **"Compare & pull request"** qui apparaît généralement après avoir poussé une nouvelle branche.
    - Sinon, allez dans l'onglet **"Pull requests"** et cliquez sur **"New pull request"**.
    - Sélectionnez la branche `feature/nom_de_feature` comme branche source et `dev` comme branche cible.

3. **Remplissez les Détails de la Pull Request :**
    - **Titre :** Utilisez un titre descriptif, par exemple, "Ajout de la fonctionnalité X".
    - **Description :** Décrivez les changements apportés, les problèmes résolus, etc.

4. **Assignez un Relecteur :**
    - Dans la section **"Reviewers"** de la PR, ajoutez un membre de votre groupe qui devra valider les changements avant le merge.

5. **Demandez une Validation :**
    - Cliquez sur **"Create pull request"** pour soumettre la PR.
    - Informez le relecteur assigné qu'une validation est requise.
    - Une fois que le relecteur a approuvé la PR, vous verrez un indicateur d'approbation dans la PR.

6. **Fusionnez la Pull Request :**
    - Cliquez sur le bouton **"Merge pull request"**.
    - Confirmez le merge en cliquant sur **"Confirm merge"**.
    - **Important** Supprimez la branche `feature/nom_de_feature` en cliquant sur **"Delete branch"** pour garder votre dépôt propre.

7. **Mettez à Jour Votre Branche `dev` Localement :**

    ```bash
    git checkout dev
    git pull origin dev
    ```

## Conseils Supplémentaires

- **Utiliser des Noms de Branche Clairs :**
  - Adoptez une convention de nommage cohérente pour vos branches, par exemple, `feature/ajout-authentification` ou `bugfix/correction-erreur-500`.
    - Faites des commits petits et logiques pour faciliter la revue de code et la gestion des versions.

---

## Crédits

- Ce guide est maintenu par Nolan CANO
- Petite modification par Yohan VELAY
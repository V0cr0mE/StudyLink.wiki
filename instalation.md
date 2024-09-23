Pour pousser un dossier sur GitHub, voici les étapes à suivre :

1. **Créer un dépôt sur GitHub :**
   - Connectez-vous à votre compte GitHub.
   - Cliquez sur le bouton "New" pour créer un nouveau dépôt.
   - Donnez un nom à votre dépôt et choisissez s'il doit être public ou privé.
   - Cliquez sur "Create repository".

2. **Configurer Git sur votre machine :**
   - Si vous ne l’avez pas déjà fait, installez Git sur votre machine.
   - Configurez votre nom d'utilisateur et votre adresse e-mail :
     ```bash
     git config --global user.name "Votre Nom"
     git config --global user.email "votre.email@example.com"
     ```

3. **Initialiser votre projet :**
   - Ouvrez un terminal (ou un invite de commande) et accédez au dossier que vous souhaitez pousser :
     ```bash
     cd chemin/vers/votre/dossier
     ```
   - Initialisez un dépôt Git dans ce dossier :
     ```bash
     git init
     ```

4. **Ajouter vos fichiers :**
   - Ajoutez tous les fichiers à l’index :
     ```bash
     git add .
     ```

5. **Faire un commit :**
   - Commitez vos fichiers :
     ```bash
     git commit -m "Premier commit"
     ```

6. **Lier le dépôt local à GitHub :**
   - Ajoutez l'URL de votre dépôt distant :
     ```bash
     git remote add origin https://github.com/votre-utilisateur/votre-repo.git
     ```

7. **Pousser le dossier vers GitHub :**
   - Enfin, poussez vos commits vers GitHub :
     ```bash
     git push -u origin main
     ```

Assurez-vous que la branche que vous poussez (ici `main`) correspond à celle de votre dépôt sur GitHub (vous pourriez devoir utiliser `master` selon la configuration de votre dépôt). Voilà, votre dossier est maintenant sur GitHub ! Si vous avez d'autres questions, n'hésitez pas.
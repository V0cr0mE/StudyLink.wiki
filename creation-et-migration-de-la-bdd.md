Voici les commandes pour créer la base de données et exécuter les migrations dans Symfony.

### 1. **Création de la base de données :**

Si vous avez configuré votre fichier `.env` avec les bonnes informations de connexion (comme `DATABASE_URL`), vous pouvez créer la base de données avec la commande suivante :

```bash
php bin/console doctrine:database:create
```

Cette commande va créer la base de données définie dans votre fichier `.env`.

### 2. **Générer les fichiers de migration :**

Une fois vos entités créées ou modifiées, vous devez générer un fichier de migration. Ce fichier contient les instructions SQL pour synchroniser votre base de données avec les entités.

Pour générer un fichier de migration, utilisez :

```bash
php bin/console make:migration
```

Cette commande va comparer les entités de votre projet avec la structure actuelle de votre base de données, puis générer un fichier SQL dans le répertoire `migrations/`.

### 3. **Exécuter les migrations :**

Après avoir généré les fichiers de migration, vous devez appliquer les migrations à votre base de données pour la mettre à jour.

Pour exécuter les migrations, utilisez :

```bash
php bin/console doctrine:migrations:migrate
```

Cette commande va appliquer toutes les migrations non exécutées à la base de données.

### Résumé des commandes :

1. Créer la base de données :
   ```bash
   php bin/console doctrine:database:create
   ```

2. Générer les fichiers de migration :
   ```bash
   php bin/console make:migration
   ```

3. Appliquer les migrations :
   ```bash
   php bin/console doctrine:migrations:migrate
   ```

Avec ces commandes, votre base de données sera créée et synchronisée avec vos entités.
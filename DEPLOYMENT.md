# Déploiement du backend EasyTravel sur Railway

Le backend est une API Laravel. Le frontend React est déployé séparément sur Vercel.

## 1. Ajouter PostgreSQL

Dans le projet Railway, créer un service PostgreSQL. Le service Laravel utilisera la variable `DATABASE_URL` exposée par PostgreSQL.

## 2. Variables du service Laravel

Variables minimales :

```text
APP_ENV=production
APP_DEBUG=false
APP_KEY=base64:...
APP_URL=https://VOTRE_BACKEND.up.railway.app
FRONTEND_URL=https://VOTRE_FRONTEND.vercel.app
LOG_CHANNEL=stderr
DB_CONNECTION=pgsql
DB_URL=${{Postgres.DATABASE_URL}}
SESSION_DRIVER=file
CACHE_STORE=file
QUEUE_CONNECTION=sync
RAILPACK_PHP_EXTENSIONS=pdo_pgsql
COMPOSER_NO_DEV=1
```

Générer `APP_KEY` localement avec :

```bash
php artisan key:generate --show
```

`RAILPACK_PHP_EXTENSIONS=pdo_pgsql` force l'installation du pilote PostgreSQL dans l'image PHP Railpack. `COMPOSER_NO_DEV=1` évite d'embarquer les dépendances de développement dans l'image de production. Ne pas conserver SQLite comme base de production.

`FRONTEND_URL` accepte plusieurs domaines séparés par des virgules, sans espace ni `/api`. Un domaine absent de cette liste est bloqué par le navigateur (CORS).

## 3. Compte agent initial

Le seeder ne crée aucun compte de démonstration avec un mot de passe connu en production. Pour provisionner le premier agent lors du seeding Railway, ajouter au minimum :

```text
EASYTRAVEL_AGENT_EMAIL=adresse@example.com
EASYTRAVEL_AGENT_PASSWORD=un-mot-de-passe-solide
```

Les variables `EASYTRAVEL_AGENT_NOM`, `EASYTRAVEL_AGENT_PRENOM`, `EASYTRAVEL_AGENT_CNI` et `EASYTRAVEL_AGENT_TELEPHONE` sont facultatives.

Commande de pré-déploiement du service Laravel (migrations, puis création de l'agent) :

```bash
for i in 1 2 3 4 5 6; do php artisan migrate --force && php artisan db:seed --force && exit 0; sleep 5; done; exit 1
```

Le mot de passe de `EASYTRAVEL_AGENT_PASSWORD` est réappliqué à chaque déploiement : pour le changer, modifier la variable.

## 4. Mise en veille de PostgreSQL

Sur l'offre gratuite de Railway, PostgreSQL se met en veille et refuse les connexions pendant son réveil. La commande ci-dessus réessaie donc plusieurs fois, et `App\Database\RetryingPostgresConnector` fait de même pour les requêtes de l'API (8 secondes au maximum).

## 5. Vérifications après déploiement

- `/` doit retourner `EasyTravel API` et `status: ok` ;
- `/up` doit répondre correctement au health check Laravel ;
- le frontend doit utiliser `https://VOTRE_BACKEND.up.railway.app/api` ;
- les logs ne doivent plus mentionner `database/database.sqlite`.

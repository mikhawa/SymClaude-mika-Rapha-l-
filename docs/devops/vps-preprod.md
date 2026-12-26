# Préproduction sur VPS Ubuntu avec Dokploy

Ce guide déploie la boutique comme service « Docker Compose » de Dokploy, derrière Traefik (TLS Let's Encrypt).

**Avant tout déploiement** : passage de l'agent `auditeur-securite` sur `deploy/preprod/`, `docker/prod/` et `docker/nginx/templates/`.

**Ce qui a été vérifié et ce qui ne l'a pas été.** La pile (build, démarrage à froid, migrations, parcours d'achat, volumes) a été testée sur un poste de développement (WSL), avec un réseau `dokploy-network` temporaire et une surcharge imitant celle de Dokploy. **Rien n'a été testé sur un vrai serveur** : installation de Dokploy, Traefik, certificat, DNS, pare-feu, sauvegardes, auto-déploiement et retour arrière sont décrits d'après le fonctionnement de Dokploy et sont à confirmer au premier déploiement (les libellés de l'interface peuvent différer selon la version).

## 1. Ce qui est déployé

| Service | Rôle | Exposition |
| --- | --- | --- |
| `web` | nginx, fichiers statiques et proxy FastCGI | Traefik seulement (port 80 interne) |
| `php` | php-fpm 8.5 | réseau interne, alias `sylphea-php` |
| `worker` | `messenger:consume async` (emails) | réseau interne |
| `migrate` | migrations Doctrine, une fois par déploiement ; `php` et `worker` attendent sa réussite | réseau interne |
| `database` | MariaDB 11.4 | réseau `donnees`, sans accès sortant |
| `mailer` | Mailpit, capture tous les emails | interface sur `127.0.0.1:8025` du serveur |

Volumes nommés (conservés entre les déploiements) : `database_data`, `uploads` (images produits), `media` (miniatures), `sessions`, `share` (`cache.app`, donc compteurs des limiteurs). Ils sont préfixés par le nom d'application Dokploy (`<appName>_uploads`…) : supprimer puis recréer le service crée des volumes neufs.

Fichiers : `deploy/preprod/compose.yaml`, `deploy/preprod/.env.example`, `docker/prod/`, `docker/nginx/templates/`, `.dockerignore`.

Le paiement est **simulé et activé** (`PAIEMENT_FACTICE_AUTORISE=true`) : aucun argent réel. Toute personne qui s'inscrit peut « payer » une commande, ce qui décrémente le stock. À remettre à `false` pour une vraie production.

## 2. Prérequis

- VPS Ubuntu 24.04 LTS, 4 Go de RAM conseillés, 30 Go de disque.
- Ports 80 et 443 libres et ouverts ; 3000 le temps de configurer Dokploy.
- Un nom de domaine (ou sous-domaine) dont vous gérez le DNS.
- Un accès SSH avec un compte pouvant utiliser `sudo`.
- La limite de mémoire cumulée des conteneurs est d'environ 2,3 Go, hors Dokploy. La construction des images se fait sur le serveur : prévoir de la mémoire libre (un fichier d'échange de 2 Go est prudent).

## 3. Sécuriser le serveur

1. Mettre à jour : `sudo apt update && sudo apt upgrade`.
2. SSH par clés seulement : copier sa clé (`ssh-copy-id utilisateur@serveur`), **vérifier la connexion dans un second terminal**, puis mettre `PasswordAuthentication no` et `PermitRootLogin prohibit-password` dans `/etc/ssh/sshd_config.d/`, et `sudo systemctl reload ssh`.
3. Pare-feu : **Docker contourne UFW pour les ports publiés**. Préférer le pare-feu du fournisseur (console de l'hébergeur) : autoriser 22, 80, 443, et 3000 temporairement (idéalement depuis votre seule IP).
4. Activer les mises à jour de sécurité automatiques (`unattended-upgrades`).

## 4. Installer Dokploy

```sh
curl -sSL https://dokploy.com/install.sh | sudo sh
```

(Script distant exécuté en root : le télécharger et le relire avant si vous le souhaitez.)

Ouvrir `http://IP_DU_SERVEUR:3000` et créer **immédiatement** le compte administrateur. Dans les réglages du serveur web de Dokploy, lui attribuer un domaine HTTPS, vérifier l'accès par ce domaine, puis **fermer le port 3000** (pare-feu du fournisseur).

## 5. DNS

Créer un enregistrement `A` (et `AAAA` seulement si le serveur répond réellement en IPv6) du domaine de préproduction vers l'IP du serveur. Vérifier avec `dig +short preprod.example.org` avant de demander le certificat.

Si un CDN ou un second proxy est placé devant Traefik (Cloudflare…), l'IP cliente vue par l'application sera la sienne : configuration non traitée ici.

## 6. Créer le service

1. Créer un projet puis un service **Docker Compose** (type « Docker Compose », pas « Stack »).
2. Source : le dépôt Git, branche `main`.
3. **Compose Path** : `./deploy/preprod/compose.yaml`.
4. Onglet Environment : activer **« Create .env file »**.

À ne pas faire :

- **aucun « file mount »** Dokploy : il ajoute `--project-directory <racine du code>` et casse les chemins relatifs du compose ;
- ne pas déplacer le compose à la racine : le `.env` écrit par Dokploy écraserait celui de Symfony et les secrets seraient copiés dans l'image ;
- ne pas activer le déploiement isolé (« Isolated Deployment ») sans le tester : il modifie les réseaux.

## 7. Variables d'environnement

Sur le serveur, générer les valeurs :

```sh
openssl rand -hex 32   # APP_SECRET
openssl rand -hex 24   # DB_PASSWORD
openssl rand -hex 24   # DB_ROOT_PASSWORD (différent)
docker network inspect dokploy-network --format '{{(index .IPAM.Config 0).Subnet}}'   # PROXY_CIDR
```

Coller dans l'onglet Environment le contenu de `deploy/preprod/.env.example` rempli.

| Variable | Obligatoire | Rôle |
| --- | --- | --- |
| `DOMAINE` | oui | nom d'hôte seul ; `DEFAULT_URI` et `TRUSTED_HOSTS` en découlent |
| `APP_SECRET` | oui | 32 caractères minimum ; jamais celui de `.env.dev` |
| `DB_PASSWORD`, `DB_ROOT_PASSWORD` | oui | hexadécimal (placés dans une URL) |
| `PROXY_CIDR` | oui | sous-réseau de Traefik ; sert à retrouver l'IP réelle |
| `PAIEMENT_FACTICE_AUTORISE` | non | défaut `true` en préproduction |
| `HSTS_MAX_AGE` | non | défaut `86400` (un jour), sans `includeSubDomains` |
| `MAILPIT_PORT` | non | défaut `8025` |
| `MAILER_DSN` | non | défaut Mailpit. Un SMTP réel enverrait de vrais emails |

Les mots de passe de la base ne sont appliqués qu'à la **création** du volume. Les changer ensuite dans Dokploy casse la connexion : il faut d'abord les changer dans MariaDB (`ALTER USER`).

## 8. Domaine

Onglet **Domains** : ajouter un domaine sur le service **`web`**, hôte = `DOMAINE`, chemin `/`, port **80**, HTTPS activé, certificat Let's Encrypt. Dokploy ajoute les labels Traefik et les réseaux `dokploy-network` et `default` à ce seul service ; Traefik termine le TLS et redirige HTTP vers HTTPS.

**Redéployer après tout ajout ou changement de domaine**, et garder `DOMAINE` identique.

## 9. Premier déploiement

Cliquer sur **Deploy** et suivre le journal (la première construction prend plusieurs minutes et a besoin d'un accès Internet : Composer et importmap).

Ordre attendu : `database` saine, `migrate` terminé avec le code 0, `php` sain, `web` sain. `worker` et `php` affichent « OK : environnement de production cohérent. » et un avertissement attendu sur la banque factice.

Sur le serveur, repérer les conteneurs :

```sh
APP=nom-d-application-dokploy
docker ps -a --filter label=com.docker.compose.project=$APP
PHP=$(docker ps -q --filter label=com.docker.compose.project=$APP --filter label=com.docker.compose.service=php)
DB=$(docker ps -q --filter label=com.docker.compose.project=$APP --filter label=com.docker.compose.service=database)
```

## 10. Premier administrateur

1. S'inscrire sur le site (`/inscription`) avec un mot de passe fort.
2. Promouvoir le compte :

```sh
docker exec -it $PHP php bin/console app:utilisateur:promouvoir-admin adresse@example.org
```

3. Se reconnecter, puis ouvrir `/admin`.

**Ne jamais charger les fixtures** (comptes `admin` / `client` à mot de passe connu ; le paquet n'est d'ailleurs pas installé dans l'image).

## 11. Importer le catalogue de démonstration (facultatif)

À faire sur une base au catalogue **vide**, et de préférence avant de créer des produits. Seules les tables `category` et `product` sont exportées (aucun compte, aucune commande).

Sur le poste de développement, à la racine du dépôt :

```sh
docker compose exec -T database sh -c 'mariadb-dump -uapp -p"$MARIADB_PASSWORD" --no-create-info --complete-insert --hex-blob --skip-triggers --no-tablespaces app category product' > catalogue.sql
tar -C public/uploads/products -czf images-produits.tar.gz .
scp catalogue.sql images-produits.tar.gz utilisateur@serveur:
```

Sur le serveur (variables `PHP` et `DB` du § 9) :

```sh
docker exec -i $DB sh -c 'mariadb -uapp -p"$MARIADB_PASSWORD" app' < catalogue.sql
docker exec -i $PHP tar -xzf - -C /var/www/html/public/uploads/products < images-produits.tar.gz
rm catalogue.sql images-produits.tar.gz
```

L'extraction passe par le conteneur `php` pour que les fichiers appartiennent à l'utilisateur applicatif. Les miniatures sont générées à la première visite. Si `DB_USER` ou `DB_NAME` ont été changés en dev, adapter la première commande.

## 12. Consulter les emails (Mailpit)

Depuis votre poste :

```sh
ssh -L 8025:127.0.0.1:8025 utilisateur@serveur
```

puis ouvrir `http://localhost:8025`. L'interface n'a pas de mot de passe : ne jamais publier ce port autrement. Les messages sont perdus quand le conteneur est recréé.

## 13. Sauvegardes

- Définir une destination S3 (réglages de Dokploy, « S3 Destinations »).
- **Base** : onglet **Backups** du service, type MariaDB, service `database`, base `app` ; planification quotidienne.
- **Images** : onglet **Volume Backups**, volume `<appName>_uploads`. `media`, `sessions` et `share` se reconstruisent et n'ont pas besoin d'être sauvegardés.
- Conserver `APP_SECRET` et les mots de passe dans un gestionnaire de mots de passe.
- **Tester une restauration** : une sauvegarde jamais restaurée n'est pas fiable.

Sauvegarde manuelle de la base :

```sh
docker exec $DB sh -c 'mariadb-dump -uroot -p"$MARIADB_ROOT_PASSWORD" --single-transaction app' | gzip > app-$(date +%F).sql.gz
```

## 14. Auto-déploiement

S'il est activé, Dokploy redéploie à chaque push sur la branche configurée, **sans attendre la CI**. Donc : ne pousser sur `main` que par pull request, fusionnée une fois la CI verte (protéger la branche sur GitHub). Sinon, laisser l'auto-déploiement désactivé et cliquer sur Deploy.

Un redéploiement recrée les conteneurs : brève interruption possible. Les sessions et les volumes sont conservés.

## 15. Retour arrière

1. Sauvegarder la base **avant** tout déploiement contenant une migration.
2. Annuler le commit fautif (`git revert` par pull request), puis redéployer.
3. Les migrations ne sont **pas** annulées automatiquement. Si la version annulée contenait une migration : soit restaurer la sauvegarde, soit exécuter **avant** le redéploiement, avec l'image encore en place, `docker exec -it $PHP php bin/console doctrine:migrations:migrate <version précédente>` (vérifier que le `down()` est correct et ne perd pas de données).

Ne jamais exécuter `docker compose down -v` ni supprimer les volumes : la base et les images seraient détruites.

## 16. Dépannage

| Symptôme | Piste |
| --- | --- |
| Déploiement : « … est obligatoire » | variable absente, ou « Create .env file » désactivé |
| `php` redémarre en boucle avec « ECHEC : … » | `DOMAINE` mal formé (`https://`, `/`, port) ou `APP_SECRET` trop court |
| `migrate` en échec, `php` et `web` non démarrés | `docker logs` du conteneur `migrate` ; mot de passe modifié après la création du volume |
| 404 « page not found » brut (Traefik) | domaine ajouté sans redéploiement, ou `web` non sain |
| 400 sur toutes les pages | l'hôte demandé diffère de `DOMAINE` |
| 502 | `php` arrêté ou en cours de démarrage |
| Limites de débit déclenchées pour tout le monde | `PROXY_CIDR` faux : les journaux de `web` montrent l'IP de Traefik au lieu de celle du client |
| Connexion qui échoue sans message | accès en HTTP (cookie `Secure`) |
| Certificat absent | DNS pas encore propagé, port 80 fermé ; journaux de `dokploy-traefik` |
| Email absent de Mailpit | journaux de `worker` ; `docker exec $PHP php bin/console messenger:failed:show` |

Journaux : onglet Logs de Dokploy ou `docker logs` (rotation : 3 fichiers de 10 Mo par conteneur). Les dépréciations PHP y apparaissent au niveau `INFO` : ce n'est pas une erreur.

## 17. Liste de contrôle après déploiement

- [ ] `https://DOMAINE/`, `/catalogue`, `/connexion` répondent 200, styles et images visibles.
- [ ] `http://` redirige vers `https://`, certificat valide.
- [ ] `curl -sI https://DOMAINE/` montre `X-Robots-Tag: noindex, nofollow`, `Strict-Transport-Security` et les autres en-têtes.
- [ ] Le cookie `PHPSESSID` est `Secure` et `HttpOnly`.
- [ ] Les journaux de `web` montrent votre IP publique, pas une adresse `172.x`.
- [ ] Depuis l'extérieur, les ports 3000, 3306, 8025 et 9000 sont fermés.
- [ ] **Parcours complet** : inscription, ajout au panier, commande, « Simuler Succès », commande au statut payé, stock décrémenté, email de confirmation visible dans Mailpit avec un lien `https://DOMAINE/...`.
- [ ] Administrateur promu ; création d'un produit avec image dans `/admin`.
- [ ] Après un redéploiement : compte, commandes et images toujours présents.
- [ ] Sauvegardes planifiées et restauration testée.

## 18. Limites connues

- `dokploy-network` est partagé entre tous les projets du serveur : un conteneur d'un autre projet peut joindre `web:80` directement et falsifier `X-Forwarded-For` (contournement des limites de débit). N'héberger sur ce serveur que des projets de confiance.
- CSP partielle (`script-src`, `style-src`, `form-action` absents), pas de Redis, l'application utilise le compte `app` de la base avec tous les droits sur celle-ci, pas de vérification d'email.
- Les images Docker sont épinglées par étiquette (pas par empreinte) : les relever régulièrement (`docker/prod/Dockerfile`, `deploy/preprod/compose.yaml`).
- La file des emails en échec (`failed`) n'est pas purgée automatiquement.

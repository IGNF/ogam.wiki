# Commandes usuelles utilisées pour le développement

## 1 Côté serveur

### 1.1 Symfony

#### 1.1.1 La console de Symfony

La console est un petit utilitaire fourni avec Symfony pour effectuer plusieurs tâches. L'ensemble des tâches disponibles peuvent être visualisées grâce à la commande:

root@ogam:/var/www/ogam/website/htdocs/server/ogamServer# **php app/console**

#### 1.1.1.1 Recharger les images et les css du bundle ogam

root@ogam:/var/www/ogam/website/htdocs/server/ogamServer# **php app/console assets:install && php app/console assetic:dump**

#### 1.1.1.2 Création du cache

root@ogam:/var/www/ogam/website/htdocs/server/ogamServer# **php app/console cache:warmup**

#### 1.1.1.3 Suppression du cache

root@ogam:/var/www/ogam/website/htdocs/server/ogamServer# **php app/console cache:clear**

#### 1.1.1.4 Vérifier que le mapping de doctrine est correct

root@ogam:/var/www/ogam/website/htdocs/server/ogamServer# **php app/console doctrine:mapping:info**

#### 1.1.2 Composer

#### 1.1.2.1 Générer les fichiers d'autoload optimisés (Pour améliorer les performances)

root@ogam:/var/www/ogam/website/htdocs/server/ogamServer# **php composer.phar install -o**

#### 1.1.4 Les proxys

Il y a deux proxys différents dans OGAM:

- mapserverProxy : Script php permettant d'accéder à mapserver directement sans passer par Symfony,
- tilecacheProxy : Script php permettant d'accéder à tilecache directement sans passer par Symfony.

##### 1.1.4.1 Débuguer une image vide via le proxy mapserver

##### 1.1.4.1.1 Solution 1 : via les logs de mapserver

root@ogam:/var/log/ogam# **tail -n 100 mapserver_ogam.log**

##### 1.1.4.1.2 Solution 2 : via le navigateur

- Dans le fichier 'mapserverProxy.php':
	- Mettre en commentaire les headers nécessaire en fonction du cas à tester (ex: header('Content-Type: image/png');),
	- Décommenter la ligne 78 ('echo $uri;exit;') pour afficher la requête locale générée par le proxy,
- Relancer la requête qui renvoie une image vide,
- Copier-coller l'url générée dans un nouvel onglet du navigateur, remplacer 'localhost' par l'IP de la VM (par défaut: 192.168.50.4) et supprimer le paramètre 'EXCEPTIONS=BLANK' de l'url.
- Ouvrir le fichier 'mapserv-ogam' téléchargé par le navigateur avec un editeur de text et consulter les logs d'erreur.

## 2 Côté client

### 2.1 Extjs

#### 2.1.1 Builder OgamDesktop pour le développement

root@ogam:/var/www/ogam/website/htdocs/client/ogamDesktop# **sencha app build -e development**

**Note**: La commande est très lente dans la vm. Pour accélérer les performances lancer la commande directement dans Git Bash (Nécessite d'installer Sencha Cmd (version identique à celle de la VM) sur votre poste de travail).

**Note**: L'utilisation de l'option de build '-c' provoque la disparition des fichiers des builds précédents dans le cas d'un enchaînement de build. Un enchaînement de build est provoqué par la déclaration de plusieurs langues via le paramètre "locales" (ex: ["fr","en"]) du fichier "app.json".

#### 2.1.2 Builder OgamDesktop pour la production

root@ogam:/var/www/ogam/website/htdocs/client/ogamDesktop# **sencha app build -e production**

**Note**: La commande est très lente dans la vm. Pour accélérer les performances lancer la commande directement dans Git Bash (Nécessite d'installer Sencha Cmd (version identique à celle de la VM) sur votre poste de travail).

**Note**: L'utilisation de l'option de build '-c' provoque la disparition des fichiers des builds précédents dans le cas d'un enchaînement de build. Un enchaînement de build est provoqué par la déclaration de plusieurs langues via le paramètre "locales" (ex: ["fr","en"]) du fichier "app.json".

## 3 Qualité

### 3.1 Procédure à suivre pour réaliser une recette

#### 3.1.1 Création de la branche de recette

- Ouvrir la page : 'https://github.com/IGNF/ogam/tree/develop',
- Déplier le menu "Branch" et entrer le nom de la nouvelle branche (ex: Release_Vx.x.x).

#### 3.1.2 Se positionner sur la branche de recette

Ouvrir un Git Bash et se placer dans le répertoire app/ qui est à la racine du projet (Répertoire contenant le dossier caché .git).

Lancer successivement les commandes suivantes :

- git fetch origin
- git checkout Release_Vx.x.x
- git pull
- git reset --hard
- git clean -fxd

#### 3.1.4 Cahier de tests et corrections

- Copier le dernier fichier de recette: "Dossier de tests Vx.x.x.doc",
- Créer un nouveau fichier de recette en respectant la convention de nommage,
- Lorqu'un nouveau bug est trouvé:
	- Créer un ticket dans GitHub en indiquant la page et le numéro de ligne du test dans les commentaires,
	- Reporter le numéro de bug et le libellé dans le dossier de tests,
	- Corriger le bug et le commiter sur la branche de recette.
- Une fois les tests finis commiter le dossier de tests.

#### 3.1.5 Merge de la branche de recette

Une fois tous les bugs corrigés et que l'application est jugée suffisamment stable, il faut merger la branche sur la branche 'master' et sur la branche 'develop'.

#### 3.1.5.1 Merge sur master

Jouer les lignes de commande suivantes:

- git fetch origin
- git checkout Release_Vx.x.x
- git pull
- git checkout master
- git pull
- git merge --no-ff -m "Merge version x.x.x" Release_Vx.x.x
- git tag -a vx.x.x -m "Version x.x.x" HEAD
- git push --tags origin master

Vérifier que tout est bien passé sur [GitHub](https://github.com/IGNF/ogam/tree/master).

#### 3.1.5.2 Merge sur develop

Jouer les lignes de commande suivantes:

- git fetch origin
- git checkout Release_Vx.x.x
- git pull
- git checkout develop
- git pull
- git merge --no-ff -m "Merge version x.x.x" Release_Vx.x.x
- git push origin develop

Vérifier que tout est bien passé sur [GitHub](https://github.com/IGNF/ogam/tree/develop).

#### 3.1.6 Clôturer la version dans GitHub

Pour les tâches de la version:

- Déplacer dans une version postérieure les tâches non cloturées si nécessaire,
- Sélectionner toutes les tâches clôturées et les fermer via un traitement par lot,
- Publier la version.

### 3.2 Lancer un test unitaire rapide (sans couverture) sur un contrôleur

root@ogam:/var/www/ogam/website/htdocs/server/ogamServer# **./vendor/phpunit/phpunit/phpunit --no-coverage --configuration ./phpunit.xml ./src/Ign/Bundle/OGAMBundle/Tests/Controller/QueryControllerTest.php**

**Note**: Pour ajouter la couverture, retirer l'option '--no-coverage' (Attention cela nuit gravement aux performances). Les résultats de couverture sont consultables via la page web "OGAM/website/htdocs/server/build/test-results/phpunit/coverage/index.html"

### 3.3 Générer la documentation

#### 3.3.1 Générer la documentation Javascript avec JSDuck

root@ogam:/var/www/ogam/website/htdocs/client# **gradle jsduck**

## 4 Divers

### 4.1 Vagrant

Plusieurs provisions ont été créées pour automatiser certaines tâches. Il est possible de lancer les provisions avec une commande du type (commande à lancer depuis la racine du projet):

**vagrant provision --provision-with 'nom_de_la_provision'**

**Note**: Les provisions en italic sont des provisions qui servent à construire la vm en environnement de développement. Les provisions en gras sont les provisions qui peuvent servir durant le développement.

Voir la [documentation](https://github.com/sgalopinIGN/ogam-deploy-env/blob/development/README.md) sur le dépôt d'installation.

### 4.2 Gradle

Les tâches gradle ont été créées pour servir de support aux provisions vagrant et à Jenkins pour l'intégration continue. Elles ne sont donc pas vouées à être utilisées directement en ligne de commande. Toutefois, pour les besoins du développement, il peut être pratique de les utiliser pour lancer uniquement certaines tâches gradle bien identifiées plutôt qu'un ensemble de tâches via vagrant.

#### 4.2.1 Voir toutes les tâches gradle disponibles depuis la racine du projet

root@ogam:/var/www/ogam# **gradle tasks**

#### 4.2.2 Trouver toutes les sous-tâches gradle disponibles dans le projet

root@ogam:/var/www/ogam# **locate build.gradle**

	/var/www/ogam/build.gradle
	/var/www/ogam/database/build.gradle
	/var/www/ogam/service_common/build.gradle
	/var/www/ogam/service_harmonization/build.gradle
	/var/www/ogam/service_integration/build.gradle
	/var/www/ogam/website/htdocs/client/build.gradle
	/var/www/ogam/website/htdocs/server/build.gradle

Se placer dans un répertoire contenant un fichier 'build.gradle' et lancer la commande 'gradle tasks'.

Exemple: root@ogam:/var/www/ogam/website/htdocs/client# **gradle tasks**

#### 4.2.3 Les tâches gradle déclarées dans le répertoire '**root**'

Aucunes tâches n'est déclarées dans le fichier de build, mais on peut y trouver de la configuration pour les sous-tâches.

#### 4.2.4 Les sous-tâches gradle déclarées dans le répertoire '**client**'

**sencha_***: Importation des tâches de sencha Cmd.

**jsduck**: Lance la génération de la doc javascript et stocke le résultat dans './build/docs/'.

**deploy**: Copie les fichiers javascript dans le répertoire de déploiement:
- './build/deploy/public/', sur la VM de développement.
- '/var/www/html/public/', sur le serveur d'intégration continue.

#### 4.2.5 Les sous-tâches gradle déclarées dans le répertoire '**server**'

**installComposer**: Télécharge et installe Composer.

**installLibraries**: Télécharge et installe les librairies nécessaires au projet via Composer.

**phpdoc**: Lance la génération de la documentation php via PHPDoc.

**phpcheckstyle**: Lance les analyses statistiques via PHPCheckstyle.

**phpunit**: Lance les tests unitaires via PHPUnit.

**cleanDeploy**: Nettoie de dossier de déploiement.

**deploy**: Copie les fichiers PHP dans le répertoire de déploiement.

**setBuildNumber**: Met à jour le numéro de déploiement.

**clearCache**: Supprime le cache de symfony.

**installAssets**: Installe les assets (images, css...).

**asseticDump**: Recopie les assets (images, css...).

**buildAll**: Construit l'application (clearCache, asseticDump, installAssets).

#### 4.2.6 Les sous-tâches gradle déclarées dans le répertoire '**database**'

Aucunes tâches n'est déclarées dans le fichier de build. Toutefois les tâches de **Liquibase** sont importées.

#### 4.2.7 Les sous-tâches gradle déclarées dans le répertoire '**service_common**'

Aucunes tâches n'est déclarées dans le fichier de build, mais on peut y trouver de la configuration pour les sous-tâches (checkstyle).

#### 4.2.8 Les sous-tâches gradle déclarées dans le répertoire '**service_generation_rapport**'

**cargo***: Importation des tâches de déploiement de Cargo

**addReports**: Ajoute les rapports à l'archive war.

**deploy**: Déploie l'archive war dans le Tomcat local.

#### 4.2.9 Les sous-tâches gradle déclarées dans le répertoire '**service_harmonization**'

**cargo***: Importation des tâches de déploiement de Cargo

**deployConfig**: Copie les fichiers de configuration dans le Tomcat local.

**deploy**: Déploie l'archive war dans le Tomcat local.

#### 4.2.10 Les sous-tâches gradle déclarées dans le répertoire '**service_integration**'

**cargo***: Importation des tâches de déploiement de Cargo

**deployConfig**: Copie les fichiers de configuration dans le Tomcat local.

**deploy**: Déploie l'archive war dans le Tomcat local.


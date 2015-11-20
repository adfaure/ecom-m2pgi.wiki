#Installation

## Prérequis
Pour lancer le projet, il vous faudra les outils suivants : 
* maven (3) - disponible ici : https://maven.apache.org  
* wildfly 9 - http://wildfly.org/downloads/ (version 9.0.1.FINAL)
* Java 7/8 
* Postgres SQL - http://www.postgresql.org/download/ (version 9.4) 
    - mais je n'ai pas testé sous windows, à vous d'expérimenter :)
* git mais ça normalement c'est bon
* nodejs npm et browserify pour les dépendances javascripts.
     * https://nodejs.org/en/ 
     * https://www.npmjs.com/
 
## Installation
###Dépôt git
tout d'abord, il faudra cloner le dépôt git :
 `$git clone https://github.com/oldDadou/ECOM-M2PGI`
###Serveur Wildfly 9
C'est le serveur d'application qui servira au déploiement du fichier ear compilé par eclipse/maven,
vous devez le télécharger et le mettre dans un dossier de votre choix (en général /opt/ sous unix).
Ensuite pour lancer le serveur aller dans le dossier bin du serveur wildfly, il faut lancer l'exécutable standalone.(sh/exe). Mais d'abord, penser à ajouter un utilisateur de type management (via l'exécutable add-user.exe ). 
Une fois le serveur en marche aller à L’URL . Si vous avez la page d'accueil du serveur c'est gagné. Vous pouvez normalement vous connecter à l'interface d'administration via L’URL `localhost:8080`.

Sous Windows, surtout si vous êtes joueur, il est possible que certains ports soient déjà liés à Nvidia, ce qui empêchera certains services Wildfly de fonctionner (comme l'interface d'administration du serveur...).
Pour régler ce problème, une méthode est de déterminer un offset des numéros de ports en configurant le fichier `\wildfly-9.0.1.Final\wildfly-9.0.1.Final\standalone\configuration\standalone.xml`.
La ligne 395 devant être celle-ci `<socket-binding-group name="standard-sockets" default-interface="public" port-offset="${jboss.socket.binding.port-offset:0}">`, remplacer le 0 de la fin de la ligne par 100 a permis un fonctionnement normal chez moi (Le serveur est alors à `localhost:8180`, tous les ports de celui-ci étant décalés de 100).
Il est aussi envisageable de le faire en ligne de commande, [voir ici parmi d'autres détails](http://www.mastertheboss.com/jboss-server/jboss-configuration/configuring-port-offset-on-jboss-as-wildfly).

#####Ligne de commande
Ensuite si vous êtes en ligne de commande (via un terminal ou le power shell sous windows )
`$mvn install`.
Si vous avez BUILD SUCCES dans votre terminal à la fin de l'installation, c'est parfait.
Retourner sur l'interface d'administration du serveur et sélectionner l'onglet "Deployment". A droite, cliquez sur add et aller chercher le fichier ecom-ear normalement situé dans le dossier `ECOM-M2PGI/ecom/ecom-ear/target/`.
Maintenant aller à L’URL `localhost:8080/ecom-web/hello`. Si vous voyez affiché `hello world !` c'est que l'application est déployée.

#####Sous eclipse
fichier -> import -> maven project
clic droit sur le dossier ear, et sélectionner run on serveur. Normalement vous devez configurer un serveur wildfly 9 (il suffit juste de renseigner la racine du serveur) et cliquez next. Normalement l'application devrait être automatiquement déployée et un navigateur va se lancer. (penser à aller à L’URL `ecom-web/hello`)

### Postgres
####Installation
Alors, pour la bd c'est un peu plus compliqué. 
Il faut d'abord installer postgres (malheureusement je ne sais pas faire sous windows ... pour le moment ). 
Sous linux j'ai simplement suivi ce tutoriel : http://www.postgresql.org/download/linux/ubuntu/
#### Setup
##### Serveur
Ensuite, c'est là que ça devient délicat. Pour se connecter à la base de données, les ejb on besoin d'une data source qui spécifiera le nom de l'objet de persistance ainsi que L’URL à la base de données et un driver. 
Il faudra donc installer manuellement le driver dans le serveur wildfly. Ensuite (et je ne sais pas pourquoi ), il faudra aller dans la configuration du serveur et modifier le fichier standalone.xml pour lui indiquer la data source et les drivers. C'est fastidieux et pas évident ... 
J'ai suivi ce tutoriel qui explique bien comment procéder : https://gesker.wordpress.com/2015/03/13/postgresql-datasource-and-xadatasource-on-wildfly-8-2-0/
##### Base de données
Vous allez devoir créer une base de données ecom appartenant à l'user postgres et avec comme mot de passe postgres. Puis lancer le script de création situé dans le repo à `/scripts/database/`
Une fois l'installation terminée, lancer le serveur, normalement vous verrez apparaître "hello world" à la page habituelle. Vérifier dans la bdd grâce à un `select * from entity`.

La plupart des méthodes pour créer une base de données ecom nécessite d'obtenir les droits root, ce qui n'est pas toujours possible, notamment sur les machines de la fac. Il existe néanmoins un moyen simple décrit par ce tutoriel. http://blog.endpoint.com/2013/06/installing-postgresql-without-root.html (l'utilisateur par défaut pour se connecter à la base de données par défaut postgres est alors votre login.)

### Angular

Enfin ! La partie sexy du projet. 
Donc c'est pas difficile. Il faut installer nodejs et npm (qui est le gestionnaire de dépendance de nodejs). Ensuite il faut installer browserify, qui permet de compacter les sources javascripts et de créer un seul fichier de source. comme ça, on peut coder de façon modulaire et minimiser le fichier HTML (ne pas devoir ajouter 3 fichier chaque nouveau contrôleurs etc).

#### Installation

Il faut d'abord installer npm.

Puis installer browserify : `$ [sudo]npm install -g browserify`.

Ensuite allez dans le dossier webApp et faites npm install. A la façon de maven, npm va télécharger vos sources et les placer dans un dossier appelé node_modules.


#### WebApp

Vous constaterez que le dossier webapp (ecom-web/srm/main/webapp) est un projet à part entière. Personnellement je l'ouvre avec webstorm. Lorsque vous voudrez tester votre code javascript, il faut malheureusement passer par quelques étapes. 

`$ pwd /path/to/ECOM-M2PGI/ecom-web/src/main/webapp`

`$ browserify js/main.js -o js/app.js` : cette commande générera le fichier js/app.js à partir de votre main.js

il est ensuite possible de redéployer le projet normalement.


     
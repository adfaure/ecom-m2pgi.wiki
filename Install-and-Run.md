#Installation

## Prérequis
Pour lancer le projet il vous faudra les outils suivants : 
* maven (3) - disponible ici : https://maven.apache.org  
* wildfly 9 - http://wildfly.org/downloads/ (version 9.0.1.FINAL)
* Java 7/8 
* Postgres SQL - http://www.postgresql.org/download/ (version 9.4) 
    - mais je n'ai pas testé sous windows, à vous d'expérimenter :)
* git mais ça normalement c'est bon

## installation
###Dépot git
tout dabors il faudra cloner le dépot git :
 `$git clone https://github.com/oldDadou/ECOM-M2PGI`
###Server wildfly 9
C'est le serveur d'application qui servira au déploiement du fichier ear compilé par eclipse/maven
vous devez le télécharger et le mettre dans un dossier de votre choix (en général /opt/ sous unix)
Ensuite pour lancer le server aller dans le dossier bin du server wildfly il faut lancer l'éxécutable standalone.(sh/exe). mais d'abors pensez à ajouter un utilisateur de type management (via l'éxécutable add-user.exe ). 
Une fois le serveur en amrche aller à l'url localhost:8080. Si vous avez la page d'acceuil du server c'est gagné. Vous pouvez normalement vous connecter à l'interface d'administration via l'url localhost:8080.

#####ligne de commande
ensuite si vous êtes en ligne de commande (via un terminal ou le power shell sous windows )
`$mvn install`
Si vous avez BUILD SUCCES dans votre terminal à la fin de l'instalation, c'est parfait.
Retourner sur l'interface d'administration du serveur et selectionnez l'onglet "Deployment". A droite, cliquez sur add et allez cherché le fichier ecom-ear normalement situé dans le dossier ECOM-M2PGI/ecom/ecom-ear/target/.
Maintenant allez à l'url `localhost:8080/ecom-web/hello`. Si vous voyer afficher hello world ! c'est que l'applciation est déployé.

#####sous eclipse
fichier -> import -> maven project
clickez droit sur le dossier ear, et seletionnez run on server. Normalement vous devriez devoir configurer un server wildfly 9 (il suffit juste de renseigner la racine du server) et cliquez next. Normalement l'application devrais être automatiquement déployé et un navigateur va se lancer. (pensez à aller à l'url ecom-web/hello)

### Postgres
####instalation
Alors, pour la bd c'est un peu plus compliqué. 
Il faut d'abors installer postgres (malheureusement je ne sais pas faire sous windows ... pour le moment ). 
Sous linux j'ai simplement suivis ce tutoriel : http://www.postgresql.org/download/linux/ubuntu/
#### setup
##### serveur
ensuite, c'est la que ca deviens délicat. Pour ce connecter à la base de donné, les ejb on besoin d'une data source qui spécifiera le nom de l'objet de persistence ainsi que l'url à la base de donné et un driver. 
Il faudra donc installer manuellement le driver dans le server wildfly. Ensuite ( et je ne sais pas pourquoi ), il faudra aller dans la configuration du serveur et modifier le fichier standalone.xml pour lui indiquer la data source et les drivers. C'est fastidieu et pas évident ... 
J'ai suivis ce tutoriel qui explique bien comment procéder : https://gesker.wordpress.com/2015/03/13/postgresql-datasource-and-xadatasource-on-wildfly-8-2-0/
##### base de donnée
vous allez devoir créer un base de donné ecom appartenant à l'user postgres et avec comme mots de passe postgres.  et lancer le script de création situé dans le repo à `/scripts/database/`
une fois l'installation terminé, lancez le serveur, normalement vous verrez apparaitre "hello world" à la apge habituelle. vérifier dans la bdd grace à un `select * from entity`.


# Les Pull requests

## Introduction
Pour faire simple, lorsque vous allez prendre une tâche dans Trello, vous allez créer une branche. 
Le nom de la branche n'est pas très important **tant qu'il reste fidèle à la feature**.
Une fois que vous avez fini (ou estimez avoir fini votre taches) vous allez mettre votre feature en test (dans Trello) et ensuite créer une [pull request](https://github.com/oldDadou/ECOM-M2PGI/pulls). 
Ainsi lorqu'une personne va tester votre ajout, elle va pouvoir tirer le dépot et se mettre à jour sur la branche en question. Les défauts ou modifications trouvées feront l'objet de checklist dans Trello. Si la tâche est validée, alors on peut valider la pull request et merger la branche de la feature et la branche principale.
Si jamais les tests ne passent pas (et ça arrive ...), il faut bien sûr les corriger et continuer à commiter les modifications sur votre nouvelle branche. Dès que les tests passent, on peut alors merger.      

## En pratique 

### Les branches 

Tout d'abord je vous conseille de lire ce [tuto](https://github.com/Kunena/Kunena-Forum/wiki/Create-a-new-branch-with-git-and-manage-branches). 
Toutes les commandes nécessaires sont présentes.

1) Créer la branche 
`git checkout -b ma_feature`

2) Vérifier que nous sommes bien sur notre nouvelle branche `git branch`. A partir de ce moment, les commits que vous allez faire seront sur la branche avec une étoile. **Il est important d'être sur la branche consacrée à votre feature avant de commiter**. 

3) Une fois votre tâche finie il suffit de pusher sur le dépôt : 
`git push origin ma_feature` 

4) Il faut ensuite créer une pull request. Aller à l'url https://github.com/oldDadou/ECOM-M2PGI/pulls. Ensuite cliquez sur CREATE PULL request en VERT. 
Choisir comme base master et comme compare votre branche.

5) Voilà !

# Les commits 

En faisant des branches/pull requests nous décomposons notre code de façon à avoir sur la branche master une version stable. Je voulais faire un petit mot sur les commits. 

1) Pas de troll svp dans les commits (ou peu XD) 

2) Expliquer de façon claire et concise ce que vous avez fait "fixed bug in something", "added controller for " etc.

3) En anglais (c'est plus la classe ;)

4) Un commit est une version stable, pas 50 commits par feature (si possible)

5) Un commit si vous avez modifié un comportement global (modification d'un fichier de conf, ajout d'une librairie etc)


## Conclusion

A la fin de ECOM; je changerai le dépôt en dépôt public. Les contributions que vous aurez apportées seront donc visibles par tout le monde. Soyez sérieux , ce sera un plus pour votre profil. 
  
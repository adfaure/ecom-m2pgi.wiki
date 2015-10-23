# Les Pull requests

## Introduction
Pour faire simple lorsque vous allez prendre un tâche dans trello, vous allez créer une branche. 
Le nom de la branche n'est pas très important **tant qu'il reste fidèle à la feature**.
Une fois que vous avez fini (ou estimez avoir finis votre taches) vous aller mettre votre feature en test (dans trello) et ensuite creer une [pull request](https://github.com/oldDadou/ECOM-M2PGI/pulls). 
Ainsi lorqu'une personne va tester votre ajout, elle va pouvoir tirer le dépot et ce mettre à jours sur la branche en question. Les défauts ou modificaitons trouver ferons l'objet de checklist dans trello. Si la tâche est validé, alors on peut valider la pull request et merger la branche de la feature et la branche principale.
Si jamais les tests ne passent pas (et ça arrive ...), il faut biensure les corriger est continuer à commiter les modification sur votre nouvelle branche. Dès que les tests passent, on peut alors merger.      

## en pratique 

### Les branches 

Tout d'abors je vous conseil de lire ce [tuto](https://github.com/Kunena/Kunena-Forum/wiki/Create-a-new-branch-with-git-and-manage-branches). 
Toutes les commandes necessaire sont présentes.

1) creer la branche 
`git checkout -b ma_feature`

2) verifier que nous somme bien sur notre nouvelle branch 
`git branch`. A partir de ce moment les commits que vous aller faire serons sur la branche avec une étoile. **Il est important d'être sur la branch consacrer à votre feature avant de commiter**. 

3) Une fois votre tache fini il suffit de pusher sur le depot : 
`git push origin ma_feature` 

4) Il faut ensuite creer une pull request. aller à l'url https://github.com/oldDadou/ECOM-M2PGI/pulls. Ensuite clicker sur CREATE PULL request en VERT. 
Choisir comme base master et comme compare votre branch.

5) Voila !

# Les commits 

Même si nous en faisant des branches/pull requests nous décomposons notre code de facon à avoir sur la branch master une version stable. Je voulais faire une petit mots sur les commit. 

1) Pas de troll svp dans les commit (ou peut XD) 

2) Expliquer de façon claire et concsise ce que vous avez fait "fixed bug in something", "added controller for " etc.

3) En anglais (c'est plus la classe ;)

4) Un commit est une version stable, pas 50 commits par feature (si possible)

5) Un commit si vous avez modifié un comportement global (modification d'un fichier de conf, ajout d'une librairie etc)


## Conclusion

A la fin de ECOM je changerai le depot en dépot public. Les contritions que vous aurais apporté serons donc visible pas tout le monde. Soyez serieux , ce sera un plus pour votre profil. 
  
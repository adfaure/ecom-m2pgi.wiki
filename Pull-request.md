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

3)  git push origin [name_of_your_new_branch]
Collaboration sous git/Github
-----------------------------
Utilisation du modèle GitFlow Workflow.

1) Création d'une branche de développement sur le projet initial :  
  `git branch development`  
  `git push -u origin development`

2) Clonage du dépôt et suivi de la branche de développement par les collaborateurs :  
  `git clone https://github.com/WildCodeSchool/bdx-1702-coprosyndic.git`  
  `git checkout -b development origin/development` _(crée une branche 'development' locale qui suit la branche 'development' du dépôt distant)_

3) Création d'une nouvelle fonctionnalité :  
  `git checkout -b <your_feature> development` _(crée une branche '<your_feature>' basée sur la branche 'development')_  

4) Travail sur la fonctionnalité (ajouts, modifications, ...) :  
  `git status`  
  `git add <fichiers>`  
  `git commit -m "<Message>"`

5) Mettre à jour régulièrement les branches 'develop' et 'master' :  
  `git fetch origin`  
  `git checkout development`  
  `git rebase origin/development`  
  `git checkout master`  
  `git rebase origin/master`

6) Envoyer sa fonctionnalité "finie" :  
  `git push origin <your_feature>`  
  Faire une **Pull Request** sur Github de la branche **<your_feature> (compare)** vers la **branche development (base)**

7) Supprimer la branche locale de la fonctionnalité :  
  `git branch -d <your_feature>`  

8) Supprimer la branche distante de la fonctionnalité :  
  `git push origin --delete <your_feature>`  

***

### Code Review
Pour faire une revue de code d'une Pull Request :  
+ `git fetch origin`  
+ `git checkout -b <someone_feature> origin/<someone_feature>`  
+ Tests, modifications, ajouts, suppresions, ...
+ Si modifications apportées :  
  - `git status`  
  - `git add <fichiers>`  
  - `git commit -m "<Message>"`  
  - `git push origin <someone_feature>`  
Voici la description du mode opératoire du développement collaboratif sur le projet Galak, .

### Pour les collaborateurs du projet :

Il est interdit de travailler directement sur le **master**, ce répertoire doit rester stable et chaque publication doit faire l'objet de revue de code. 
Pour ce faire, nous préconisons le fonctionnement suivant : 

1. création d'une branche par sujet étudié (propEngine, explanations, etc.) avec un développeur référent par branche (son créateur),

2. chaque branche est administré de manière autonome par le référent (commit, revert, etc.), 

3. avant proposition d'intégration du code d'une branche au master, le référent doit s'assurer que les 2 branches sont synchronisées (les différences portent uniquement sur le sujet étudié dans la branche) 

4. l'intégration d'un code faire l'objet d'une requête ("pull request") soumis à la revue de code des autres collaborateurs du projet.

**Pour simplifier le travail d'intégration, il est demandé que les requêtes soit de taille suffisamment petites pour que leurs analyses puissent être effectuées efficacement.** 

### Pour les non collaborateurs :

Le principe reste le même, à une différence qu'une fourche doit être créée avant tout par le référent.
La mise à jour de la fourche par rapport au master se fait via l'onglet Fork Queue sur l'interface web.
 
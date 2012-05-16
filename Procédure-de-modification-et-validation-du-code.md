Voici la description du mode opératoire du développement collaboratif sur le projet Galak.

On se base sur les instructions décrites [ici](http://nvie.com/posts/a-successful-git-branching-model/).

### Pour les collaborateurs du projet :

Il est interdit de travailler directement sur le **master**, ce répertoire doit rester stable et chaque publication doit faire l'objet de revue de code. 
Pour ce faire, nous préconisons le fonctionnement suivant : 

1. création d'une branche par sujet étudié (propEngine, explanations, etc.) avec un développeur référent par branche (son créateur),

2. chaque branche est administrée de manière autonome par le référent (commit, revert, etc.), 

3. avant proposition d'intégration du code d'une branche, ex MY_WORK au master (pull request), le référent doit :

	* s'assurer que sa branche MY_WORK est à jour avec le master,

	* créer une branche temporaire prefixée avec "PR_": PR_MY_WORK

	* faire une pull request de cette nouvelle branche avec le master, **via l'interface web**

4. une fois la pull request soumise, **deux autres collaborateurs** doivent ajouter un commentaire de validation (en ayant au préalable parcouru le code), le dernier pouvant la valider.

**Pour simplifier le travail d'intégration, il est demandé que les requêtes soient de taille suffisamment petite pour que leurs analyses puissent être effectuées efficacement.** 

### Pour les non collaborateurs :

Le principe reste le même, à une différence qu'une fourche doit être créée avant tout par le référent.
La mise à jour de la fourche par rapport au master se fait via l'onglet Fork Queue sur l'interface web.
 
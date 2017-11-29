Il est inutile de perdre trop de temps à tenter d'installer SXP. Il suffit d'avoir le code et de pouvoir faire des gradle build pour les tests.

Après un gradle build, il faut aller dans le dossier build de SXP. Ici, on y trouve tous les rapports de Jacoco sur la couverture de code ainsi que le résultat des tests effectués. Ces informations sont essentielles pour localiser les problèmes. 

Pour l'erreur  classmethod de protocol, il faut vérifier l'instance dans applcation.java

Développement des tests pour le module Network :
- Utiliser un cadre de simulation (Mocking Framework), pour avancer un peu plus rapidement sur le développement des tests unitaires dans une application qu'on ne connait pas, il est recommandé d'utiliser le framework Mockito (c'est l'un des plus populaires), il permet de "mock up" automatiquement les objets java, ceci nous permet de configurer un environnement contrôlé avec des comportements déterministes strictement définis par tous les objets impliqués dans la classe en question. Le meilleur endroit pour l'utiliser est dans la classe où toutes ses dépendances sont clairement montrées dans les constructeurs ou les méthodes.
- Écrire les test d'intégration ou les identifier, pour pouvoir tester le module network dans un environnement qui ne soit pas local (Réviser Docker et Travis CI).
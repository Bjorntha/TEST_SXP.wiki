L'architecture globale de Test SXP est exactement la même que celle de SXP :

![](https://camo.githubusercontent.com/3ac70ed4f1e7483e9eefcfc1d585265a8f3bc5b3/68747470733a2f2f646f63732e676f6f676c652e636f6d2f64726177696e67732f642f316147372d4745696e546e6467724d645732394d7762796f58415a383170546770555f4e6c6c782d745177732f7075623f773d39333526683d343437)

Le diagramme UML ci-dessus est l'un de ceux disponibles sur la page du Wiki officiel de SXP (https://github.com/pja35/SXP/wiki) sous la rubrique architecture. Il s'agit du diagramme illustrant le cœur du projet. 
Pour Test SXP, nous avons surtout travaillé sur les tests du module Network ainsi que sur d'autres classes de Test liées au problème des bases de données (Controller et Protocols principalement).

Les principaux packages pour les classes sont : 

- Controller : module servant de coeur à SXP,
- Crypt : module dédié aux protocoles de sécurité et de cryptage,
- Model : module gérant les bases de données,
- Network : module s'occupant de tous les aspects réseau, y compris le système de Pair à Pair,
- Protocol : module responsable de la gestion des contrats entre deux clients,
- Rest : module permettant l'authentification d'un client.

Pour les Tests, il y existe des packages identiques à ceux ci-dessus, avec en plus le package « utils » servant de boite à outils pour les classes de test.

Puisque nous n'avons implémenté que de tests, il n'y a pas de points spécialement difficiles à comprendre hormis ceux inhérents au projet SXP originel et aux tests Junit.
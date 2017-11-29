# Bugs :
- Bases de données :
	Lors des gradles build sur Eclipse, nous avons observé qu'il y un cycle au niveau des erreurs. 	Si on effectue un gradle build, les tests se déroulent bien pour une grande majorité sauf ceux liées aux classes de test :

	 protocol.imp.SigmaEstablisherTest (tous les test peuvent ne pas passer)

	 et 

	 controller/managers.CryptoMessageManagerDecoratorTest (uniquement tests B et C)

	Les erreurs affichées sont principalement des java.lang.AssertionError pour 	CryptoMessageManagerDecoratorTest 
	ou des org.bouncycastle.crypto.DataLengthException: input too large for ElGamal cipher 	with 125 characters pour SigmaEstablisherTest

	Une fois ces tests effectués, si on refait un gradle build, les tests B et C de  	controller/managers.CryptoMessageManagerDecoratorTest passent mais on a de nouveaux problèmes sur les classes de test :

	controller.controllerTest

	et

	protocol.imp.SigmaEstablisherTest

	Toutes deux affichent deux fois « ClassMethod »  comme étant les tests ratés. 

	Nous avons également remarqué que d'après le fichier de résultats de tests de Controller Test, il manque le fichier service.properties dans SXP/.db-5600/simpleDb.


	En accédant à de dossier via une console, on remarque que le dossier contient beaucoup des fichiers après les affichages d'erreur "ClassMethod" et aucun si les tests se passent bien. Il est probable que lorsque les tests se passent normalement et que les fichiers utilisés sont supprimés, il ne sont pas recréés lors des tests suivants, ce qui entraîne une erreur. Le fichiers serait alors recréés après ces erreurs, permettant aux prochains tests de passer et ainsi de suite.

## Évolutions :
- Il faudrait réussir à régler le problème des bases de données. Pour cela, il serait utile de commencer par vérifier plus en profondeur la disparition des fichiers dans le dossier
 /SXP/.db-5600/simpleDb.
-  Implémenter des tests pour les classes suivantes 

	- Dans SXP/src/main/java/network/impl :

	    -AbstractAdvertisement

	    -MessagesImpl

	- Dans SXP/src/main/java/network/impl/advertisement :

	    -EstablisherAdvertisement

	    -MessageAdvertisement

	- Dans SXP/src/main/java/network/impl/jxta :

	    -JxtaPeer

	    -JxtaSyncSearch

	    -JxtaUserService

	    -JxtaUserSenderService

	    -JxtaItemsSenderService

	    -JxtaMessageSenderService

	- Dans SXP/src/main/java/network/impl/messages :

	    -EstablisherMessage

	    -RequestMessageUserMessage

	    -RequestUserMessage
- Utiliser un cadre de simulation (Mocking Framework), pour avancer un peu plus rapidement sur le développement des tests unitaires dans une application qu'on ne connais pas, il est recommandable d'utiliser le framework Mockito, il permet de "mock up" automatiquement les objets java, ça nous permet de configurer un environnement contrôlé avec des comportements déterministes strictement définis par tous les objets impliqués dans la classe en question. Le meilleur endroit pour l'utiliser est dans la classe où toutes ses dépendances sont clairement montrées dans les constructeurs ou les méthodes.
- Écrire les test d'intégration ou les identifier, pour pouvoir tester le module network dans un environnement qui ne soit pas local (Réviser Docker et Travis CI).
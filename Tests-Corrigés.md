# Tests Unitaires

- Lors des gradle build, nous avons remarqué qu'en fonction des versions de Linux ou de Windows, un test renvoyait une erreur ou non. Il s'agissait du test testStoreInKeystore() dans la classe de test X509V3GeneratorTest du module crypt.impl.certificate. L'erreur renvoyée était une erreur de comparaison entre deux chaines de caractère. Nous pensions que le problème venait de la fonction assertequals() puisque c'est elle qui s'occupe de la comparaison mais il s'agissait en fait d'un problème de println qu'il fallait remplacer par un print

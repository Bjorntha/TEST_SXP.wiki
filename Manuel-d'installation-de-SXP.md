Test SXP n'influant que sur des tests, il suffit de suivre les informations disponibles sur le Wiki officiel de SXP (https://github.com/pja35/SXP/wiki) sous la rubrique Installation pour installer SXP.

Il y a cependant quelques problèmes sur Windows notamment. Pour installer SXP sous Windows, il faut remplacer la ligne de commande :

`electron-packager . SXP --platform=windows --arch=x64 --version=1.2.3`

par 

`electron-packager . SXP --platform=win32 --arch=x64 --electron-version=1.2.3`

De plus lors de l'installation initiale, il était impossible d'accéder, lors du gradle build, à certains sites contenant des informations nécessaires à l'installation (sur tous les OS) mais il semblerait que ce problème soit déjà résolu.
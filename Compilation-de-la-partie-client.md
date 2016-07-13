# Télécharger QT (version 5.7)
Disponible sur ce lien : [https://www.qt.io/download-open-source/](https://www.qt.io/download-open-source/). Lancez l'installation et suivez les instructions en cochant les cases "5.7" et "Tools".

# Mac OSX
## Compilation des sources
Depuis le terminal, lancer _qmake_ dans le répertoire /client
Si _qmake_ n'est pas installé en ligne de commande, vous trouverez le binaire dans : Qt/(version)/(système)/bin/qmake

Dans le répertoire /client/build, executer make.

## Lancer le programme
Dans le répertoire /client/build, lancer l'executable port_client

# Linux

## Dépendences

Avant de pouvoir compiler les sources, il va falloir installer la bibliothèque OpenGL utilisée par Qt.

Pour ce faire, exécutez copiez-collez la ligne de commande suivante : ```sudo apt-get install mesa-common-dev libgl1-mesa-dev libglu1-mesa-dev```

## Compilation des sources

_Mêmes instructions que pour Mac OS X_

## Lancer le programme

_Mêmes instructions que pour Mac OS X_

# Windows

1. Commenter la ligne ```MAKEFILE = build/Makefile``` dans le fichier "port_client.pro".
2. Lancez le programme QT Creator et ouvrez le projet de la partie client (fichier "port_client.pro").
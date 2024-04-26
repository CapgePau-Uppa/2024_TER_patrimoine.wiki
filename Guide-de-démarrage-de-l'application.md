# Guide de démarrage de l'application

Ce guide vous explique comment démarrer l'application sur votre environnement local.

<br />

## Récupération de la base de donnée

Pour récupérer la base, il suffit de lancer le script `./start-docker.sh`(pour Linux/MacOS) ou `start-docker.bat`(pour Windows) depuis la racine du projet.

Ce fichier s'occupe de :
- Lancer l'application docker desktop (assurez-vous d'avoir l'application installée),
- Récupérer le database dump pour créer une base de donnée mySQL sur le container,
- Lancer le script `start.sh`ou `start.bat`selon le système utilisé.

<br />

Si vous avez déjà la base, vous pouvez exécuter directement les fichiers `start`, voir ci-dessous.

<br />

## Lancement du site

Pour lancer l'application, exécutez le script `./start.sh`(pour Linux/MacOS) ou `start.bat`(pour Windows) depuis al racine du projet.

Ce fichier s'occupe de : 
- Lancer le backend de l'application,
- Lancer le frontend de l'application,
- Donner le lien localhost à ouvrir sur un navigateur pour accéder au site.

<br />

Cela lancera l'application et vous permettra d'accéder à celle-ci via votre navigateur web en cliquant sur le lien localhost fourni par le terminal.
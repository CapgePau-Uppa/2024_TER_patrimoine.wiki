# Guide de démarrage de l'application

Ce guide vous explique comment démarrer l'application sur votre environnement local.

<br />

## Lancement du site

Pour lancer l'application, exécutez le fichier start comme spécifié ci-dessous.

Ce fichier s'occupe de : 
- Lancer l'application docker desktop (assurez-vous d'avoir l'application installée),
- Récupérer le database dump pour créer une base de donnée mySQL sur le container,
- Lancer le backend de l'application,
- Lancer le frontend de l'application,
- Donner le lien localhost à ouvrir sur un navigateur pour accéder au site.

<br />

### Sur Linux / MacOS

Exécutez le script de lancement `start.sh` depuis le terminal à la racine du projet.

```bash
./start.sh
```

### Sur Windows

Exécutez le script de lancement `start.bat` depuis le terminal à la racine du projet.

```bash
start.bat
```

<br />

Cela lancera l'application et vous permettra d'accéder à celle-ci via votre navigateur web en cliquant sur le lien localhost fourni par le terminal.
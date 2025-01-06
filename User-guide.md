# GL02_TriCode

Welcome to the GL02_TriCode wiki!

## Installation and requirement

- Recent LTS version of Node.js
- npm package management tool 

Before using this software, you must install all dependencies using the following command: 

```bash
npm install
```

You can then access the software documentation with:
```bash
node main.cjs --help
```

## Software use

You can execute this software in command line. Here are all the useful commands that you could need and how to use them.

### EF0

**For a given course, gets all the associated classrooms and for which course type it is used (lecture, tutorial, lab work)**

This command requires 2 arguments : a file path to search in, and a course id to search for.

```bash
node ./caporalCli.js get-classroom ./sample.cru +AP03
```

### EF1

**For a given classroom, gets its capacity**

This command requires 2 arguments : a file path to search in, and a classroom id to search for.

```bash
node ./caporalCli.js get-capacity ./sample.cru B103
```

### EF2

**For a given classroom, gets all available timeslots**

This command requires 1 arguments : a classroom id to search for in all CRU files.

```bash
node ./caporalCli.js get-slots B101
```

### EF3

**For a given timeslot, gets all available classrooms for this week**

This command requires 2 arguments : a file path to search in, and a timeslot given in this form `DAY HH:MM`.

```bash
node ./caporalCli.js get-free-classrooms sample.cru J 12:00
```

### EF4
**Générer un fichier ICS pour une période donnée** : Cette fonctionnalité permet de générer un fichier ICS (au format RFC 5545) contenant tous les enseignements auxquels vous participez pendant une période définie. Utilisez la commande suivante :

```bash
node ./caporalCli.js get-calendar 2024-12-06 2024-12-20 +NF16 +GL02 +PO03
```

Le fichier sera sauvegardé dans le dossier `Downloads`.

### EF5
**Visualiser le taux d'occupation des salles** : Vous pouvez générer une visualisation graphique du taux d'occupation des salles ainsi qu'un classement basé sur leur capacité. Pour cela, utilisez cette commande :

```bash
node ./caporalCli.js generate-occupancy sample.cru
```

### EF6
**Générer un classement des salles par capacité d'accueil** : Cette commande produit un tableau classant les salles selon leur capacité d'accueil, accompagné d'un graphique. Exemple :

```bash
node ./caporalCli.js rank-classrooms sample.cru
```
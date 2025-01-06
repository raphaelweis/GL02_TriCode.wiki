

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
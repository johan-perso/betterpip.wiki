Lors de la création d'un fichier `python-package.json`, l'assistant vous propose de rajouter une ou plusieurs commandes globales.

Ces commandes permettront de démarrer le fichier principal plus rapidement.

## Ajouter la/les commandes sur votre système

Lors de l'installation de code à partir de GitHub (`betterpip install --github`), les commandes seront automatiquement ajoutées sur votre système si une liste est présente dans le fichier `python-package.json`.

Sinon, vous pouvez utiliser la commande `betterpip link` pour l'effectuer manuellement, ou si votre code n'a pas été installé à partir de GitHub.

## Supprimer la/les commandes sur votre système

Vous pouvez utiliser `betterpip unlink <nom de la commande>` pour la supprimer à partir de son nom, ou `betterpip unlink` si vous êtes dans un dossier contenant un fichier `python-package.json`

## Comment ça marche

**Sous Windows :**

Un fichier `<nom de la commande>.cmd` sera créé dans le dossier `~/AppData/Roaming/BetterPip`.

Ce dossier sera également ajouté à PATH, pour que le fichier puisse être exécuté en tant que commande depuis n'importe quel dossier.

**Sous Linux et macOS :**

Un fichier avec le nom de la commande sera créé dans `/usr/local/bin` et sera rendu exécutable.
## `help`

Cette commande affiche la liste des commandes disponible, ainsi que leur alias et une description courte.

Des informations sur votre version de BetterPip sont également affichées.


## `version`

Affiche la version actuellement installée de votre BetterPip.


## `init` / `createPackage`

Permet d'initialiser un fichier `python-package.json` dans le dossier actuel via un assistant. Ce fichier permet d'ajouter certaines informations à votre projet, telle que son nom et son créateur.

*similaire à [`npm link`](https://docs.npmjs.com/cli/v8/commands/npm-link)*


## `install` / `i`

Installe un/plusieurs modules à partir de la commande pip, exemple :

```
# Installer le module pychalk
betterpip install pychalk

# Installer le module pychalk, version 1.0.0
betterpip install pychalk==1.0.0

# Installer le module pychalk et pynput
betterpip install pychalk pynput
```

Il est aussi possible de télécharger du code à partir de GitHub (pour installer un CLI par exemple) :

```
# Installer johan-perso/betterpip-test
betterpip install --github johan-perso/betterpip-test

# Note :
# Si le repo contient un fichier python-package.json avec des dépendances, celles-ci seront installées. De même pour les commandes globales.
```

*similaire à [`npm install`](https://docs.npmjs.com/cli/v8/commands/npm-install)*


## `uninstall` / `remove`

Désinstalle un/plusieurs modules, exemple :

```
# Désinstaller le module pychalk
betterpip uninstall pychalk

# Désinstaller le module pychalk et pynput
betterpip uninstall pychalk pynput
```

*similaire à [`npm uninstall`](https://docs.npmjs.com/cli/v8/commands/npm-uninstall)*


## `doctor` / `check`

Effectue certaines vérifications sur votre installation de `python`, `pip` et `git`.

*similaire à [`flutter doctor`](https://docs.flutter.dev/get-started/install/windows#run-flutter-doctor)*

## `info` / `show`

Affiche des informations sur un module déjà installé, exemple :

```
# Installer discord.py
betterpip install discord.py

# Afficher des informations sur ce dernier
betterpip info discord.py
```

*raccourci direct de [`pip show`](https://pip.pypa.io/en/stable/cli/pip_show)*


## `list` / `tree`

Affiche la liste des modules installés sur votre système, exemple :

```
betterpip list
```

*raccourci direct de [`pip list`](https://pip.pypa.io/en/stable/cli/pip_list)*


## `link`

Crée des commandes sur votre système à partir de celles présentes dans le python-package.json

```
betterpip link
```

*similaire à [`npm link`](https://docs.npmjs.com/cli/v8/commands/npm-link)*


## `unlink`

Supprime une commande installée avec BetterPip, exemple :

```
# Supprimer la commande "pytest"
betterpip unlink pytest

# Supprimer toute les commandes à partir du python-package.json
betterpip unlink
```

*similaire à [`npm unlink`](https://docs.npmjs.com/cli/v8/commands/npm-unlink)*

## `start`

Lance un script Python à partir du fichier principale défini dans le python-package.json

```
betterpip start
```

*similaire à [`npm start`](https://docs.npmjs.com/cli/v8/commands/npm-start)*


## `build`

Assistant permettant de générer des script d'installation (télécharge tous les fichiers avec Git, puis installe les dépendances).

**Fonctionnement :**

Le script vérifiera si BetterPip est installé sur le système :
* Si oui, le script utilisera la commande `betterpip install --github`
* Dans le cas contraire, le script utilisera la commande git pour télécharger tous les fichiers et installera les dépendances avec Pip.

**Limitation :**

* Les fichiers tels que setup.py ne peuvent pas être exécuté automatiquement, vous pouvez cependant éditer les scripts d'installation après que l'assistant les a créés.
* Si la commande `betterpip` n'est pas installé, la création de commandes globales ne sera pas faite automatiquement.

**Exemple :**

```
betterpip build
```



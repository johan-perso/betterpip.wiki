## Remplacer `pip`

Vous pouvez remplacer la commande `pip` de votre système avec un alias, pour que l'exécution de `betterpip` soit plus simple.

**PowerShell :**

1. Ouvrez votre fichier profil avec un éditeur de texte (`notepad` dans cet exemple) : `notepad $PROFILE`
2. Ajouter les lignes suivantes à la fin du fichier
```
$_pip = gcm "pip"
Set-Alias _pip $_pip
Set-Alias pip betterpip
```
3. Relancer le shell pour que les actions prennent effets

**ZSH :**

1. Ouvrez votre fichier profil avec un éditeur de texte : `nano ~/.zshrc`
2. Ajouter les lignes suivantes à la fin du fichier
```
pipPath=$(which pip)
alias _pip=${pipPath}
alias pip=betterpip
```
3. Utiliser `source ~/.zshrc` pour que les actions prennent effets.


## Lancer `pip`, après l'avoir remplacé

Lors de la création de l'alias, la commande `pip` est remplacé par `betterpip`, mais un alias `_pip` est aussi créé.

Si vous souhaitez utiliser `pip`, vous devrez utiliser `_pip` à la place.


## Arrêter le remplacement

Si vous souhaitez supprimer l'alias vers `betterpip`, vous n'avez qu'à effectuer les étapes inverses que celle pour le créer, c'est à dire :

1. Ouvrez le fichier profil correspondant à votre shell (PowerShell: `$PROFILE`, ZSH: `~/.zshrc`)
2. Supprimer les lignes que vous avez précédemment ajoutées pour la création de l'alias
3. Redémarrer le shell
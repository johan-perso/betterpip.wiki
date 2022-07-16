Vous pouvez modifier certains paramètres de BetterPip grâce aux variables d'environnements suivantes :

| Nom                                     | Utilité                                                         | Valeur acceptée           |
|-----------------------------------------|-----------------------------------------------------------------|---------------------------|
| `BETTERPIP_PYTHON_COMMAND`              | Modifie la commande utilisée pour lancer Python                 | Commande existante        |
| `BETTERPIP_PIP_COMMAND`                 | Modifie la commande utilisée pour lancer Pip                    | Commande existante        |
| `BETTERPIP_SILENT_OUTPUT`               | Masque certains menus et textes affichés                        | `true`/rien               |
| `BETTERPIP_DEFAULT_VALUE_FOR_INIT`      | Ne demande pas d'informations lors de la création d'un package  | `true`/rien               |
| `BETTERPIP_OPEN_PACKAGE_AFTER_INIT`     | Ouvre automatiquement le fichier package après sa création      | `true`/rien               |

## Note additionnelle

1. La variable `BETTERPIP_DEFAULT_VALUE_FOR_INIT` est activé automatiquement lorsque `BETTERPIP_SILENT_OUTPUT` est actif
2. L'argument `-y` avec la sous commande `init` provoque le même effet que la variable `BETTERPIP_DEFAULT_VALUE_FOR_INIT`
2. Il n'y a pas de valeur par défaut pour chaque variable, pour les définir à leur état original, vous n'avez qu'à les supprimer.
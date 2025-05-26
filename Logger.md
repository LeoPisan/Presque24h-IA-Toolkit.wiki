Ici nous entreront dans le détail de l'usage du Logger fournit dans le toolkit.

# Actions principales

Les éléments principaux du logger que vous aurez besoin de comprendre pour l'utiliser.

## Fonction Log

```cs
public static void Log(NiveauxLog niveauMessage, string message)
```

Permet de logger un message.

### Paramètres

`niveauMessage` : Enumération indiquant le niveau d'importance du message parmi les valeurs suivantes :

* `InfoToolkit` : Informations générales concernant le toolkit. L'usage de cette valeur est réservée aux appels de logger depuis l'intérieur du toolkit.
* `Info` : Information basique permettant de connaître l'état du programme (ex : prise d'une décision, lecture d'une info...).
* `Action` : Action entreprise par l'IA ou le toolkit (ex : envoi ou réception d'un message).
* `Erreur` : Quelque chose qui n'aurait pas dû arriver s'est produit.

Attention : il existe également une valeur `None` dans cette énumération, NE L'UTILISEZ PAS DANS UN LOG !!!

### Exemple d'usage

```cs
Logger.Log(NiveauxLog.Info, $"--- DÉBUT DU TOUR {tourActuel} ---");
```

## Paramétrage du niveau de log

```cs
public static NiveauxLog NiveauLog { get; set; }
```

Définis le niveau des logs à prendre en considération parmi les valeurs suivantes :

* `InfoToolkit` : Informations générales concernant le toolkit.
* `Info` : Information basique permettant de connaître l'état du programme (ex : prise d'une décision, lecture d'une info...).
* `Action` : Action entreprise par l'IA ou le toolkit (ex : envoi ou réception d'un message).
* `Erreur` : Quelque chose qui n'aurait pas dû arriver s'est produit.
* `None` : Aucun message ne doit être loggé.

La valeur par défaut est `Action`.

# Configuration du logger

## Sortie des logs dans la console

```cs
public static bool LogConsole { get; set; }
```

Permet de définir si les logs doivent s'afficher dans la console ou non. Par défaut la valeur est à `true`.

## Sortie des logs dans un fichier

```cs
public static void ActiveLogFichier(string chemin)
```

Permet d'activer l'écriture des logs dans un fichier placé dans le chemin indiqué en paramètre.

```cs
public static void DesactiveLogFichier()
```

Permet de désactiver l'écriture des logs dans un fichier
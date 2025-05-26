Classe de configuration utilisée dans la partie Interface de communication du toolkit.

## Valeurs stockées

### Hostname du serveur

```cs
public static string HostnameServeur { get; set; }
```

Indique l'hostname de connexion par défaut pour contacter le serveur. Sa valeur par défaut est `"127.0.0.1"`.

### Port de connexion au serveur

```cs
public static int PortServeur { get; set; }
```

Indique le port auquel la connexion au serveur doit s'effectuer par défaut. Par défaut `1234`.

### Délimiteur d'arguments

```cs
public static string DelimiteurArguments { get; set; }
```

Indique quel caractère ou quelle chaîne de caractères séparent les arguments dans les messages envoyés et reçus du serveur. Par défaut `"|"`.

### Délimiteur de sous arguments

```cs
public static string DelimiteurSousArguments { get; set; }
```

Indique quel caractère ou quelle chaîne de caractère séparent les sous-arguments dans le messages envoyés par le serveur. Par défaut `";"`.

### Message d'erreur du serveur

```cs
public static string MessageErreurServeur { get; }
```

Indique comment doit débuter un message envoyé par le serveur indiquant une erreur. Par défaut `"ERREUR"`.
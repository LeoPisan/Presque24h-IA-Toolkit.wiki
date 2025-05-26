Classe de base permettant d'établir une connexion au serveur et d'échanger des messages avec lui. Utile si vous avez besoin d'établir plusieurs connexions en parallèle.

## Usage

### Ouverture d'une connexion

Pour ouvrir une connexion il suffit d'instancier la classe avec son constructeur. Elle utilisera par défaut la configuration fournie dans le plugin pour choisir un host (URI) et un port pour se connecter au serveur.

```cs
public Connexion(string? host = null, int? port = null)
```

### Fermeture d'une connexion

La méthode Stop() permet de couper la connexion, si elle est encore en cours.

```cs
public void Stop()
```

### Envoi d'un message

```cs
public void EnvoyerMessage(string message)
```

Cette méthode permet d'envoyer un message fourni en paramètre directement au serveur si la connexion est toujours établie.

### Réception d'un message

```cs
public string RecevoirMessage()
```

Cette méthode permet de lire la ligne suivante dans la liste des messages reçus du serveur.
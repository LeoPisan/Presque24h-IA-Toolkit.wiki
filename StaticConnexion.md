Permet d'échanger des messages avec le serveur sans se préoccuper de l'instance de la [connexion](https://github.com/LeoPisan/Presque24h-IA-Toolkit/wiki/Connexion). Tous les messages reçus et envoyés le sont via l'URI et le port de connexion inscrit dans la configuration.

## Usage

### Envoyer un message

```cs
public static void EnvoyerMessage(string message)
```

Envoie le message passé en paramètre au serveur.

### Recevoir un message

```cs
public static string RecevoirMessage()
```

Lis le message suivant dans la liste des messages envoyés par le serveur.

### Couper la connexion

```cs
public static void Stop()
```

Coupe la connexion au serveur.
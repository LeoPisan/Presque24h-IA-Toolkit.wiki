Cette classe associe un [message](https://github.com/LeoPisan/Presque24h-IA-Toolkit/wiki/Message) envoyé par une IA et le message serveur envoyé en réponse.

## Propriétés

### Message joueur

```cs
public Message MessageJoueur { get; }
```

La propriété indique le message qui a été envoyé au serveur pour obtenir cette réponse.

### Arguments

```cs
public string[] ReponseArgumentsDecoupes { get; }
```

Fournit un tableau de string contenant les arguments du message.

### Sous-arguments

```cs
public string[][] ReponseSousArgumentsDecoupes { get; }
```

Fournit les sous-arguments du message sous format d'un tableau de tableau de string. Chaque string est un sous-argument, chaque tableau de string est un argument. Le message est le tableau racine.


### Erreur

```cs
public bool EstErreur { get; }
```

Indique si le message est porteur d'une erreur.
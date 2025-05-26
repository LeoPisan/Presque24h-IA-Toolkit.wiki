Message reçu depuis le serveur, hérite de [Message](https://github.com/LeoPisan/Presque24h-IA-Toolkit/wiki/Message-(legacy)) et en reprend la structure, se baser sur sa page pour les informations complètes.

## Propriétés ajoutées 

### EstErreur

```cs
public bool EstErreur { get; }
```
Indique s'il s'agit d'un message d'erreur.

### VerbeMessage

```cs
public string VerbeMessage { get; }
```
Indique le verbe du message, c'est-à-dire le "mot" principal qu'il transporte (ex : "OK", "NOK", "ERREUR").

### Arguments

```cs
public string[] Arguments { get; }
```
Fournit la liste des arguments contenus dans le message.

## Autres différences avec [Message](https://github.com/LeoPisan/Presque24h-IA-Toolkit/wiki/Message-(legacy))

### Ajout d'arguments retiré

Contrairement à la classe message, celle-ci ne doit pas pouvoir être modifiée, aussi il n'est plus possible d'utiliser les méthodes [décrites ici](https://github.com/LeoPisan/Presque24h-IA-Toolkit/wiki/Message-(legacy)#ajouter-des-arguments).
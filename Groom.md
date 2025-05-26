Le groom vous met à l'aise et gère toutes vos entrées et sorties avec le serveur. Vous pouvez l'utiliser en complément des autres outils de connexion ou vous en servir de substitution.

## Méthodes

### Envoyer un message et recevoir la réponse

```cs
public ReponseServeur EnvoyerMessage(Message message);
```

Envoie un [message](https://github.com/LeoPisan/Presque24h-IA-Toolkit/wiki/Message) au serveur et attend puis retourne sa [réponse](https://github.com/LeoPisan/Presque24h-IA-Toolkit/wiki/ReponseServeur).

### Envoyer une liste de messages et recevoir leurs réponses

```cs
public List<ReponseServeur> EnvoyerListeMessages(List<Message> messagesList)
```

Envoie une liste de [messages](https://github.com/LeoPisan/Presque24h-IA-Toolkit/wiki/Message) et retourne une liste contenant leurs [réponses](https://github.com/LeoPisan/Presque24h-IA-Toolkit/wiki/ReponseServeur) associées à ceux-ci.
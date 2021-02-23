# TakaoTwitchShotBot Configurazione

Attuale file di config.json
```
{
  "streamerName": "",
  "soMessage": "Impostate una rotta verso %1s, l'ultima volta stava giocando a %2s qui %3s",
  "oAuth2ChatKey": "",
  "applicationId": "",
  "applicationSecret": "",
  "cooldownSO": ""
}
```

* streamerName: nome streamer
* soMessage: messaggio per lo shotout
* oAuth2ChatKey: 
Per ottenere questo token andate su https://twitchtokengenerator.com/

Selezionate Bot Chat Token

![](https://i.imgur.com/y2EK0IG.png)

Copiate l'"Access Token"

![](https://i.imgur.com/meqMDxK.png)

Andate successivamente su https://www.base64decode.org/
e fate l'encode in Base64

* cooldownSO: cooldown prima di un nuovo SO.
Per configurare questo campo fare riferimento a questa doc [CD SO](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/time/Duration.html#parse(java.lang.CharSequence))

Per questi campi contattatemi in privato
* applicationId
* applicationSecret
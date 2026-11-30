---
title: 'Firebase Cloud Functions + Cloud Messaging (FCM)'
description: 'Saiba como usar o Firebase Cloud Functions em conjunto com o FCM para notificar os utilizadores sobre algo que aconteceu na base de dados.'
pubDate: 'Mar 25 2017'
heroImage: '/images/medium/1_lDJxCk5HD2OL7BGKJFhlcg.png'
translationKey: 'firebase-cloud-functions-cloud-messaging-fcm'
---

**Este artigo é parte da série Firebase Cloud Functions:**

1. [O que é Firebase Cloud Functions?](/pt/blog/o-que-e-firebase-cloud-functions/)
2. [Firebase Cloud Functions — Como começar?](/pt/blog/firebase-cloud-functions-como-comecar/)
3. Firebase Cloud Functions + Cloud Messaging
4. [Firebase Cloud Functions — Limpeza e Manutenção da Realtime Database](/pt/blog/firebase-cloud-functions-limpeza-e-manutencao-da-realtime-database/)
5. [Firebase Cloud Functions — Chame uma função na sua app](/pt/blog/firebase-cloud-functions-chame-uma-funcao-na-sua-app-android/)
6. [Firebase Cloud Functions — Pesquisa de Texto na Base de Dados](/pt/blog/firebase-cloud-functions-pesquisa-de-texto-na-base-de-dados/)

---

## Firebase Cloud Messaging (FCM)

O Cloud Messaging é um serviço do Firebase que permite enviar mensagens/notificações aos nossos utilizadores de forma simples.

Para utilizar a plataforma, precisamos de escrever o código em 2 partes: Uma no servidor para enviar as mensagens e uma no lado do cliente para poder receber as mensagens.

### Mas porque estamos a falar sobre o FCM?

Você provavelmente já se deparou com o caso de estar a utilizar o Firebase e precisar de notificar os seus utilizadores quando acontece algo que irá lhes interessar na base de dados, como por exemplo quando há uma nova mensagem ou quando eles têm um novo seguidor.

Sim, o Cloud Messaging permite que enviemos as notificações para os utilizadores, mas ele não tem como saber sobre as alterações que ocorrem na base de dados. Por isso, fazemos a junção do FCM com o novo membro da famíla Firebase — Cloud Functions.

## Vamos à prática

Vamos então criar uma função simples que notifica o utilizador sempre que há uma nova mensagem na sua caixa de entrada. Para isso, temos de ter a nossa base de dados com uma estructura semelhante a esta:

```json title="export.json"
{
  "mensagens" : {
    "idDestinatario123" : {
      "emissor" : "id123456",
      "mensagem" : "Novo artigo sobre Firebase :)"
    },
    "idDestinatario234" : {
      "emissor" : "id231297",
      "mensagem" : "Thanks :D"
    }
  },
  "utilizadores" : {
    "id123456" : {
      "email" : "rosariofernandes51@gmail.com",
      "nome" : "Rosário Pereira Fernandes",
      "FirebaseToken": "CloudMessagingID123"
    },
    "id231297" : {
      "email" : "johndoe@gmail.com",
      "nome" : "John Doe",
      "FirebaseToken": "CloudMessagingID234"
    }
  }
}
```

Note que temos o atributo “Firebase Token”. Este atributo guarda o Token que o FCM utiliza para o envio de mensagens. Esse Token é obtido na aplicação Android onde o utilizador irá receber notificações. Vamos começar então por obter este id, integrando o Firebase Cloud Functions na nossa aplicação Android.

### Adicionar o Firebase Cloud Messaging ao Android

Como todas as funcionalidades do Firebase, temos de adicionar a sua dependencia ao gradle:

```groovy
dependencies {
     compile 'com.google.firebase:firebase-messaging:10.2.1'
}
```

Em seguida, temos de criar 2 serviços e adicioná-los ao Manifest:

- O primeiro serviço tem de herdar do ***FirebaseMessagingService***. Este serviço irá permitir receber mensagens, mesmo que a aplicação esteja no background.
- O segundo serviço herdará do ***FirebaseInstanceIdService*** para manter o nosso Token sempre actualizado.

```xml title="AndroidManifest.xml"
<service
    android:name=".MeuFirebaseMessagingService">
    <intent-filter>
        <action android:name="com.google.firebase.MESSAGING_EVENT"/>
    </intent-filter>
</service>
<service
    android:name=".MeuFirebaseInstanceIDService">
    <intent-filter>
        <action android:name="com.google.firebase.INSTANCE_ID_EVENT"/>
    </intent-filter>
</service>
```

Vamos começar por criar o *MeuFirebaseInstanceIDService* pois ele será responsável por manter o nosso Token actualizado na Realtime Database. Para fazer isso, basta sobrecarregarmos o método *onTokenRefresh():*

```java title="MeuFirebaseInstanceIDService.java"
public class MeuFirebaseInstanceIDService extends FirebaseInstanceIdService {
    @Override
    public void onTokenRefresh() {
        super.onTokenRefresh();
        // Obter o novo InstanceID
        String firebaseToken = FirebaseInstanceId.getInstance().getToken();

        //Actualizar na base de dados
        String uid = FirebaseAuth.getInstance().getCurrentUser().getUid();
        FirebaseDatabase.getInstance().getReference().child("utilizadores/"+uid+"/FirebaseToken")
                .setValue(firebaseToken);

    }
}
```

```java title="MeuFirebaseMessagingService.java"
public class MeuFirebaseMessagingService extends FirebaseMessagingService {

    @Override
    public void onMessageReceived(RemoteMessage remoteMessage) {

        // Verifica se a mensagem não veio nula (em caso de erro)
        if (remoteMessage.getNotification() != null) {
            //Fazer algo com a mensagem
        }
    }
}
```

E assim temos o lado do cliente funcional. Vamos ao lado do servidor.

### Criar a nossa função

Então criamos a função que irá obter o Firebase Token do nosso destinatário, encontrar esse utilizador no Firebase Authentication e por fim enviar a nossa notificação:

```js title="index.js"
'use strict';

const functions = require('firebase-functions'); //Constante para invocar o Firebase Cloud Functions
const admin = require('firebase-admin'); //Constante para invocar o Firebase Admin SDK
admin.initializeApp(functions.config().firebase); //Inicializar o Firebase com configurações do functions

exports.sendFollowerNotification = functions.database.ref('/mensagens/{idDestinatario}').onWrite(event => {
  const idDestinatario = event.params.idDestinatario;
  const conversa = event.data.val();

    // Notification details.
  var texto = conversa.mensagem;

  //Pegamos o FirebaseToken do nosso destinatário
  const getInstanceIdPromise = admin.database().ref(`/utilizadores/${idDestinatario}/FirebaseToken`).once('value');
  //Pegamos o nosso destinatario no Firebase Auth
  const getReceiverUidPromise = admin.auth().getUser(idDestinatario);

  return Promise.all([getInstanceIdPromise, getReceiverUidPromise]).then(results => {
      const instanceId = results[0].val();//Pegar o instanceId
      const destinatario = results[1]; //E o utilizador que irá receber a mensagem

      const payload = { //Criar a notificação
          notification: {
              title: destinatario.displayName+ " enviou-lhe uma mensagem",
              body: texto,
              icon: destinatario.photoURL
          }
      };

      admin.messaging().sendToDevice(instanceId, payload) //enviar a notificação
            .then(function (response) {
              console.log("Mensagem enviada com sucesso:", response);
            })
            .catch(function (error) {
                console.log("Erro ao enviar a mensagem:", error);
            });
  });
});
```

E pronto. Da próxima vez que o seu utilizador receber uma mensagem, o Cloud Functions será responsável por notificá-lo. :)

No [4º artigo desta série](/pt/blog/firebase-cloud-functions-limpeza-e-manutencao-da-realtime-database/), vemos como utilizar o Firebase Cloud Functions para limpeza e manutenção da nossa base de dados:

> **[Firebase Cloud Functions — Limpeza e Manutenção da Realtime Database](/pt/blog/firebase-cloud-functions-limpeza-e-manutencao-da-realtime-database/)**
> *Aprenda a utilizar o Firebase Cloud Functions para evitar palavrões na sua aplicação.*

---

Se você tem alguma dúvida ou sugestão, não hesite em me contactar pelo email [rosariofernandes51@gmail.com](mailto:rosariofernandes51@gmail.com) ou pelo [Telegram](https://telegram.me/rosariopfernandes). Ficarei feliz por conversar com você. :)

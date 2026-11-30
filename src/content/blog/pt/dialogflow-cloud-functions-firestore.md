---
title: 'DialogFlow + Cloud Functions + Firestore'
description: 'Um simples webhook para conectar à uma base de dados'
pubDate: 'Jun 10 2018'
heroImage: '/images/medium/1__TBbgk94feXf2vS5BFDvLA.png'
translationKey: 'dialogflow-cloud-functions-firestore'
---

Foi ontem que aconteceu o primeiro evento da série [Build Actions for Your Community](https://developers.google.com/events/buildactions/) em Maputo. Esta série de eventos visa ensinar a desenvolver aplicações utilizando o Google Assistant.

Todos que desenvolverem uma app para o Google Assistant, podem submeter essa app para ser avaliada. E se a app cumprir com [alguns critérios](https://developers.google.com/actions/community/faq#eligibility), os desenvolvedores tornam-se parte da [Comunidade de Desenvolvedores do Google Assistant](https://developers.google.com/actions/community/) onde têm a chance de ganhar vários prêmios.

Com o objetivo de ajudar todos que estiverem interessados em participar da comunidade, decidi escrever este artigo em que mostro como conectar o nosso agente do DialogFlow com uma base de dados ([Cloud Firestore for Firebase](/pt/blog/o-que-e-cloud-firestore/)).

---

Assumo que você já conheça o DialogFlow, sabe criar Intents e Entities para ter um diálogo simples com o utilizador. Caso não, veja como fazer isso [neste artigo](/pt/blog/machine-learning-entrando-no-mundo-dos-assistentes-virtuais/).

Bom, para este artigo vamos desenvolver uma app para reportar casos de contentores de lixo cheios. Este é um problema muito comum em Maputo e foi uma das sugestões durante o nosso Build Actions for Your Community.

Basicamente, os utilizadores irão utilizar a app para:

1. Reportar quando vêm um contentor de lixo cheio, indicando o bairro onde viram isso;
2. Verificar se o problema que eles reportaram já foram resolvidos;
3. Ver todos problemas reportados.

## Entities

Vamos começar então a criar as nossas Entities. A primeira Entity seria o nome de alguns bairros de Maputo:

![Entity com bairros de Maputo](/images/medium/1_hHDEpSaEfM7MhY6FhyRpqA.png)
*Entity com bairros de Maputo*

Você pode encontrar a Entity Bairro [aqui](https://github.com/rosariopfernandes/Lixo-Report/blob/master/entities/Bairro.json).

## Intents

Depois de ter a nossa Entity criada, podemos começar a criar os Intents.

### Intent 1 — Reportar

Podemos começar com o Intent para reportar um contentor cheio:

![Training Phrases do Intent “Reportar”](/images/medium/1_HJREOHkaungpD5gyplaqyg.png)
*Training Phrases do Intent “Reportar”*

### Intent 2 — Verificar Estado

De seguida podemos criar um Intent para verificar o estado do report:

![Training Phrases do Intent “Verificar Estado”](/images/medium/1_WI65eSBtaoGL9afy9ziU0A.png)
*Training Phrases do Intent “Verificar Estado”*

### Intent 3 — Ver Reports

Criamos então o último Intent que vai procurar todos os reports já criados:

![Training Phrases do Intent “Ver Reports”](/images/medium/1_e3VzipWu3CCgAkYvi5FbSA.png)
*Training Phrases do Intent “Ver Reports”*

E para todos os 3 Intents, temos de ativar a opção Fullfilment (última opção da página de cada Intent):

![](/images/medium/1_ofqe7_G06T9qOR9EO7PFvw.png)

Você pode encontrar todos os Intents [aqui](https://github.com/rosariopfernandes/Lixo-Report/tree/master/intents).

## Fulfillment (Cloud Functions)

Agora que temos o Fulfillment ativo, podemos utilizar [Cloud Functions](/pt/blog/o-que-e-firebase-cloud-functions/) para conectar o nosso agente do DialogFlow ao [Cloud Firestore](/pt/blog/o-que-e-cloud-firestore/) (a nossa base de dados).

Para isso, clicamos na opção “Fulfillment” que fica na aba à esquerda e ativamos a opção “Inline Editor”:

![](/images/medium/1_YB_Hv6Z7_Qw76rS_1nbMAA.png)

Isso dá-nos um editor onde podemos editar 2 ficheiros: `index.js` e `package.json`. Estes 2 ficheiros fazem parte do serviço Cloud Functions for Firebase.

Começamos por editar o ficheiro `package.json`. Isso porque, por defeito, ele vem configurado com versões antigas do Cloud Functions(0.5.7) e do Firebase Admin SDK(4.2.1). Então temos de atualizar essas dependências:

```json title="package.json"
{
  "name": "dialogflowFirebaseFulfillment",
  "description": "This is the default fulfillment for a Dialogflow agents using Cloud Functions for Firebase",
  "version": "0.0.1",
  "private": true,
  "license": "Apache Version 2.0",
  "author": "Google Inc.",
  "engines": {
    "node": "~6.0"
  },
  "scripts": {
    "start": "firebase serve --only functions:dialogflowFirebaseFulfillment",
    "deploy": "firebase deploy --only functions:dialogflowFirebaseFulfillment"
  },
  "dependencies": {
    "actions-on-google": "2.0.0-alpha.4",
    "firebase-admin": "~5.4.2",
    "firebase-functions": "^0.9.1",
    "dialogflow": "^0.1.0",
    "dialogflow-fulfillment": "0.3.0-beta.3"
  }
}
```

E aqui deixo o código do `index.js` com comentários que explicam as linhas de código:

```js title="index.js"
'use strict';

// Importar os módulos necessários
const {dialogflow} = require('actions-on-google');
const functions = require('firebase-functions');
const admin = require('firebase-admin');

//Inicializar a app Firebase
admin.initializeApp({
  credential: admin.credential.applicationDefault()
});
//Inicilizar a app DialogFlow
const app = dialogflow({debug: true});

//Variável para aceder à nossa base de dados
const db = admin.firestore();

//Variável para aceder à nossa "tabela" chamada "Reports"
const reportsRef = db.collection('reports');
//É nessa "tabela" onde iremos colocar todos os nossos reports

//Receber o Intent "Reportar"
app.intent('Reportar', (conv, {Bairro}) => {
    //Guardar o novo report
    return reportsRef.add({
        //Dados do novo Report
        bairro: Bairro,
        data: admin.firestore.FieldValue.serverTimestamp(),
        categoria: "Contentor Está Cheio",
        estado: "Registado"

    }).then(function(){
        conv.close('Report enviado!');
    }).catch(function(error){
        conv.close('Não foi possível enviar o Report.');
    });
});

//Receber o Intent "Verificar Estado"
app.intent('Verificar Estado', (conv, {Bairro}) => {
    //Ler todos reports onde o Bairro é o bairro pedido pelo utilizador
    return reportsRef.where('bairro', '==', Bairro).get()
        .then(function (snapshot){
            //Verificar se já existem reports nesse bairro
            if(snapshot.size === 0)
            {
                conv.close("Não foi encontrado nenhum report para esse bairro");
            }
            else{
                //Variável para a resposta
                var resposta = "Aqui estão os reports do bairro "+Bairro+": ";
                //Ciclo para percorrer cada report encontrado
                snapshot.forEach(function(snap){
                    //Obter os dados do report encontrado
                    const report = snap.data();
                    //Adicionar os dados do report à reposta.
                    resposta += report.data + " " + report.estado + ", ";
                });
                //Enviar a resposta e terminar a conversa
                conv.close(resposta);
            }
        });
});

//Receber o Intent "Ver Reports"
app.intent('Ver Reports', (conv) => {
    //Ler todos Reports
    return reportsRef.get()
        .then(function (snapshot){
            //Verificar se já foram criados reports
            if(snapshot.size === 0)
                conv.close("Ainda não existem reports");
            else
            {
                //Variável para a resposta
                var resposta = "Os reports são: ";
                //Ciclo para percorrer cada report encontrado
                snapshot.forEach(function(snap){
                    //Obter os dados do report encontrado
                    const report = snap.data();
                    //Adicionar os dados do report à resposta.
                    resposta += report.bairro + " " + report.estado + ", ";
                });
                //enviar a resposta e terminar a conversa.
                conv.close(resposta);
            }

        });
});

// Fazer com que o DialogFlow receba as requisições HTTP
exports.dialogflowFirebaseFulfillment = functions.https.onRequest(app);
```

Espero que esteja fácil de perceber.

Mas antes de testarmos a nossa aplicação, fica uma dúvida: Onde vão parar esses dados?

## Cloud Firestore for Firebase

O código que deixei acima serve para escrever e ler dados do Firestore que é um dos serviços de armazenamento do Firebase. Podemos aceder esses dados na [Consola do Firebase](https://console.firebase.google.com).

Ao acedermos à consola, é mostrada uma lista de projetos que temos no Firebase. Escolha o projeto que tem o mesmo nome que o agente que criou no DialogFlow.  
Será exibida uma página de Visão Geral do projeto. Na aba esquerda, clique na opção “Database” e você verá 2 opções: “Realtime Database” e “Firestore”.

Escolha Firestore e inicie em modo de teste (base de dados pública).

![](/images/medium/1_epIPhd4lumCRiOKz-bE9Ww.png)

Quando o Cloud Firestore for ativado, você pode então testar a aplicação.

## Considerações Finais

- O código do fulfillment utiliza a função `close()` que termina a conversa com a nossa app. Se você quiser continuar a executar a app, substitua-o pela função `ask()`;
- O modo de teste do Firestore não é seguro pois ele deixa a base de dados pública, o que significa que qualquer pessoa poderá ler e escrever dados lá. Veja [aqui](https://firebase.google.com/docs/firestore/security/get-started?hl=pt-br) como manter os seus dados seguros.

---

Se você tem alguma dúvida ou sugestão, não hesite em me contactar pelo email [rosariofernandes51@gmail.com](mailto:rosariofernandes51@gmail.com) ou pelo [Telegram](https://telegram.me/rosariopfernandes). Ficarei feliz por conversar com você. :)

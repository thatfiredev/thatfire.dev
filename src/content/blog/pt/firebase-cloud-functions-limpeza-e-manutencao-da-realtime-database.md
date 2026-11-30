---
title: 'Firebase Cloud Functions — Limpeza e Manutenção da Realtime Database'
description: 'Aprenda a utilizar o Firebase Cloud Functions para evitar palavrões na sua aplicação.'
pubDate: 'Apr 01 2017'
heroImage: '/images/medium/1_lDJxCk5HD2OL7BGKJFhlcg.png'
translationKey: 'firebase-cloud-functions-limpeza-e-manutencao-da-realtime-database'
---

**Este artigo é parte da série Firebase Cloud Functions:**

1. [O que é Firebase Cloud Functions?](/pt/blog/o-que-e-firebase-cloud-functions/)
2. [Firebase Cloud Functions — Como começar?](/pt/blog/firebase-cloud-functions-como-comecar/)
3. [Firebase Cloud Functions + Cloud Messaging](/pt/blog/firebase-cloud-functions-cloud-messaging-fcm/)
4. Firebase Cloud Functions — Limpeza e Manutenção da Realtime Database
5. [Firebase Cloud Functions — Chame uma função na sua app](/pt/blog/firebase-cloud-functions-chame-uma-funcao-na-sua-app-android/)
6. [Firebase Cloud Functions — Pesquisa de Texto na Base de Dados](/pt/blog/firebase-cloud-functions-pesquisa-de-texto-na-base-de-dados/)

---

## Limpeza e Manutenção da Realtime Database

Agora que já [conhecemos o Firebase Cloud Functions](/pt/blog/o-que-e-firebase-cloud-functions/) e sabemos [como utilizá-lo](/pt/blog/firebase-cloud-functions-como-comecar/), vamos ver um outro uso dele: manter e limpar a base de dados.

Por exemplo, numa aplicação de conversas, os utilizadores podem enviar palavras insultuosas ou obscenas (chamemos de palavrões daqui em diante). Com o Cloud Functions, podemos censurar estas palavras para manter um bom ambiente na nossa aplicação:

![Quando surge uma nova mensagem, ela é passada ao Function para ser verificada e “limpa” se necessária e no fim reescrita na base de dados](/images/medium/1_JFHksp2GUgIO5WV5tONiZQ.png)
*Quando surge uma nova mensagem, ela é passada ao Function para ser verificada e “limpa” se necessária e no fim reescrita na base de dados*

Para isso, vamos utilizar [bad-words](https://www.npmjs.com/package/bad-words) e [badwords-list](https://www.npmjs.com/package/badwords-list), que transformam palavrões (em inglês) em *****. Mas se você não quiser filtrar só os palavrões em inglês, também pode adicionar alguns palavrões em português que devem ser filtrados.

Supondo que as mensagens na nossa base de dados são guardadas apenas com o atributo “texto”, depois de uma mensagem ser enviada, ela passará a ter mais 2 atributos:

- verificada — indica se a mensagem já foi verificada pelo Cloud Functions
- censurada — indica se a mensagem teve de ser censurada depois da verificação.

```json title="export-antes.json"
"msgs":{
    "id123":{
      "texto":"Olá Rosário",
    },
    "id456":{
      "texto":"Viste a merda que aconteceu?",
    }
  }
```

```json title="export-verificado.json"
  "msgs":{
    "id123":{
      "texto":"Olá Rosário",
      "verificada":true,
      "censurada":false
    },
    "id456":{
      "texto":"Viste a ***** que aconteceu?",
      "verificada":true,
      "censurada":true
    }
  }
```

### Mão na massa!

Vamos então começar por adicionar as dependencias. Navegue para o directório *functions* do seu projecto e instale as dependencias utilizando o comando:

```bash
npm install bad-words
npm install badwords-list
```

Em seguida, adicione as dependências para o seu ficheiro *package.json* (do directório functions):

```json title="package.json"
{
  "name": "functions",
  "description": "Firebase Cloud Functions - Limpeza e manutençao da bd",
  "dependencies": {
    "bad-words": "^1.3.1",
    "firebase-admin": "^4.1.1",
    "firebase-functions": "^0.5.1"
  }
}
```

Tendo as dependências prontas, podemos criar a nossa função:

```js title="index.js"
'use strict';

const functions = require('firebase-functions');//Importar o Cloud Functions
const Filter = require('bad-words');            //Importar o Bad words
const badWordsFilter = new Filter(['merda','qualquer','palavrão']);//Criar um novo filtro do Bad words

// Função para limpar a base de dados removendo palavrões
exports.limpezaManutencao = functions.database
    .ref('/msgs/{Id}').onWrite(event => {
      const mensagem = event.data.val();
      const texto = mensagem.texto;

      if (mensagem && !mensagem.verificada) { //Atenção que é importante verificar se a mensagem ainda não foi verificada, senão
        // causará um loop infinito

        // Verifica a mensagem e censura se for necessário
        if (texto !== badWordsFilter.clean(texto)) {
            texto = badWordsFilter.clean(texto);
        }

        // Actualizar a base de dados com a nova mensagem
        return event.data.adminRef.update({
          texto: texto,
          verificada: true,
          censurada: mensagem.texto !== texto
        });
      }
    });
```

E agora é só fazer um `firebase deploy` e testar. ;) Envie uma mensagem obscena para a base de dados be ela será automaticamente verificada e censurada.

Outros casos em que você pode querer utilizar esta técnica:

- [Eliminar dados de um ex-utilizador Realtime Database](https://github.com/firebase/functions-samples/tree/master/user-data-cleanup)
- [Limitar o número de subnós na Firebase database](https://github.com/firebase/functions-samples/tree/master/limit-children)
- [Copiar dados da Realtime Database para o Google Cloud BigQuery](https://github.com/firebase/functions-samples/tree/master/bigquery-import)
- Converter texto para emoji

No artigo seguinte vemos como criar uma função que pode ser chamada diretamente da nossa aplicação Android:

[Firebase Cloud Functions — chame uma função na sua app Android](/pt/blog/firebase-cloud-functions-chame-uma-funcao-na-sua-app-android/)

---

Se você tem alguma dúvida ou sugestão, não hesite em me contactar pelo email [rosariofernandes51@gmail.com](mailto:rosariofernandes51@gmail.com) ou pelo [Telegram](https://telegram.me/rosariopfernandes). Ficarei feliz por conversar com você. :)

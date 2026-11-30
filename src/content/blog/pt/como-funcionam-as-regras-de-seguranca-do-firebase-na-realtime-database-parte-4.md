---
title: 'Como funcionam as regras de segurança do Firebase na Realtime Database? — Parte 4'
description: 'Parte 4 — Testes Unitários'
pubDate: 'Oct 29 2018'
heroImage: '/images/medium/1_FiOk3gqNFoavQW8n4vO7Fw.png'
translationKey: 'como-funcionam-as-regras-de-seguranca-do-firebase-na-realtime-database-parte-4'
---

Na [parte 3](/pt/blog/como-funcionam-as-regras-de-seguranca-do-firebase-na-realtime-database-parte-3/) desta série de artigos mostrei como utilizar o Simulador de Regras da Realtime Database. O simulador é uma ferramenta muito útil e que ajuda bastante na hora de testar as nossas regras online.

Mas hoje, durante o [Firebase Summit 2018](http://firebase.google.com/summit), foram lançadas 2 novas ferramentas que ajudam também na hora de testar regras: o [**Emulador da Realtime Database**](https://firebase.google.com/docs/database/security/test-rules-emulator) e o módulo **firebase-testing** da Firebase CLI. Neste artigo mostro como funcionam estas ferramentas e como elas facilitam-nos quando queremos verificar o comportamento das nossas regras de segurança.

## Realtime Database Emulator

O emulador da Realtime Database é uma ferramenta que permite simular uma instância de uma database na nossa máquina local. Todas as operações que executamos na nossa Realtime Database podem ser simuladas localmente no emulador. A única diferença é que o emulador não está interligado aos outros serviços do Firebase.

### Instalação

Para instalar o emulador, temos de executar os seguintes comandos:

```bash
firebase --open-sesame emulators
firebase setup:emulators:database
```

### Iniciar

Agora que temos o emulador instalado, podemos iniciá-lo usando o comando: `firebase serve --only firestore`. Ao introduzir o comando, deverá aparecer uma mensagem dizendo “Listening on port 9000” no seu ecrã.

Geralmente a Realtime Database pode ser acedida através da URL `https://<nome-da-database>.firebaseio.com/caminho/dos/dados.json`. Ao iniciar o emulador, a mesma database pode ser acedida também pela URL `http://localhost:9000/caminho/dos/dados.json?ns=<nome-da-database>`.

Quando você inicia o emulador, a realtime database simulada é criada com as regras privadas (`.write` e `.read` em `false`).

## Módulo node.js firebase-testing

Este módulo permite-nos escrever testes unitários para a nossa database. Neste artigo, vamos criar um diretório chamado `teste`, e neste diretório vamos instalar o nosso módulo `firebase-testing`. Para isso, basta utilizarmos o comando:

```bash
npm install --save @firebase/testing
```

### async/await

Antes de começarmos a escrever os testes unitários, há 2 conceitos que podem ser novos para você: `async` e `await`.

Você já deve saber que as funções de leitura e escrita do Firebase [funcionam de forma assíncrona](https://pt.stackoverflow.com/a/278696/39181). Mas como os nossos testes serão executados em sequência, não podemos fazê-los de forma assíncrona, pois a sequência se perderá.

E para nos ajudar com isso, o JavaScript possui o `async` e o `await` que permitem-nos esperar pelo resultado de uma operação antes de ir para a próxima. Por exemplo, para ler um utilizador de forma assíncrona no JavaScript, você faria:

```js
function lerUtilizador(uid)
{
  rootRef.child("utilizadores").child(uid).once('value', function(snapshot){
      var utilizador = snapshot.val();
      //Mostrar o utilizador
  });
}
```

Para fazer a mesma leitura, de forma síncrona, você deve fazer:

```js
async function lerUtilizador(uid)
{
  var snapshot = await rootRef.child("utilizadores").child(uid).once('value');
  var utilizador = snapshot.val();
  //Mostrar o utilizador
}
```

Há uma coisa a notar: o `async` serve para anotar funções e o `await` só pode ser utilizado em funções que foram declaradas com a anotação `async`.

Você pode aprender mais sobre async e await [neste post](https://medium.com/@pedrodava/javascript-101-async-await-50a0428a0929) do [Jose Pedro Dava](https://medium.com/u/58a6ee125066).

### Escrever Testes Unitários

Para escrever os nossos testes, o firebase-testing possui as funções:

- `initializeTestApp({ databaseName, auth })` — simula uma app que está a ser acedida por um utilizador autenticado, que é especificado no parâmetro `auth`.
- `initializeAdminApp({ databaseName })` — simula uma app que está ser acedida com privilégios de administrador (é como usar o Admin SDK ou a REST API para aceder à database).
- `loadRules({ databaseName , rulesPath })` — carrega as regras de segurança que iremos testar.
- `apps()` — retorna a lista de todos as apps que foram inicializadas para simulação.
- `assertFails(pr: Promise)` — verifica se uma escrita/leitura irá falhar.
- `assertSucceeds(pr: Promise)` — verifica se uma escrita/leitura irá ser executada com sucesso.

Agora que conhecemos as funções, podemos então escrever testes unitários para as regras (veja [database.rules.json](https://gist.github.com/thatfiredev/1ec0d39cd0322a4b13edb6a5ace1decb)) da database que temos usado durante esta série de artigos (veja [MyDatabase.json](https://gist.github.com/thatfiredev/d9af6a5c5aca7caf0c5471bfef8771ea#file-mydatabase-json)).

Por exemplo, uma regra que definimos foi: *“Utilizadores só podem enviar mensagens para grupos que fazem parte”*. A regra escrita foi:

```json title="database.rules.json"
"mensagens":{
	"$grupoID":{
		".write":"root.child('grupos').child($grupoID).child('membros').child(auth.uid).val() == true",
		".read": "root.child('grupos').child($grupoID).child('membros').child(auth.uid).val() == true"
	}
}
```

E o código JavaScript para enviar a mensagem seria algo como:

```
rootRef.child(“mensagens/g1”).push().set(“Olá Mundo!”);
```

Então usamos este mesmo código simulando um utilizador autenticado. Podemos verificar se o utilizador de `uid=”uid1"` pode realmente escrever no grupo com a chave “g1” (que ele faz parte):

```
let firebase = require("@firebase/testing");
let app = firebase.initializeTestApp({ databaseName: "MinhaDB", auth: {uid:"uid1"} });
await firebase.assertSucceeds(app.database().ref("mensagens/g1").push().set("Olá Mundo"));
```

E podemos nos certificar que ele não tem acesso ao grupo “g2”:

```
await firebase.assertFails(app.database().ref("mensagens/g2").push().set("Olá Mundo"));
```

Juntando os dois, o nosso ficheiro `index.js`(no directório `teste`) ficaria assim:

```js title="index.js"
let firebase = require("@firebase/testing");
let app = firebase.initializeTestApp({ databaseName: "MinhaDB", auth: {uid:"uid1"} });


describe("Caso das mensagens", function(){

  it("Utilizadores só podem adicionar mensagens em grupos que fazem parte", async function(){

    await firebase.assertSucceeds(app.database().ref("mensagens/g1").push().set("Olá"));

    await firebase.assertFails(app.database().ref("mensagens/g2").push().set("Olá Mundo"));

  });

});
```

Este é um dos exemplos mais simples. Completei o ficheiro `index.js` para testar todas as regras que foram definidas, e ficou assim:

```js title="index.js"
let firebase = require("@firebase/testing");

const databaseName = "medium";

function noAuthApp(){
  return firebase.initializeTestApp({databaseName : databaseName})
}

function authApp(auth) {
  return firebase.initializeTestApp({
    databaseName: databaseName,
    auth: auth
  });
}

function adminApp() {
  return firebase.initializeAdminApp({ databaseName: databaseName })
}

//Antes de iniciar a sequência de testes
before(async function() {
  // Carregar as regras
  await firebase.loadDatabaseRules({ databaseName: databaseName, rulesPath: "medium.rules.json" });
});

//Antes de testar cada caso
beforeEach(async function() {
  let app = adminApp();

  // Adicionar alguns utilizadores
  await app.database().ref().child("utilizadores/uid1").set({nome:"Rosario", idade: 20, visto:20180610, email:"rosariofernandes51@gmail.com"});
  await app.database().ref().child("utilizadores/uid2").set({nome:"Paulo", idade: 21, visto:20180620, email:"exemplo@medium.com"});

  // Adicionar alguns grupos
  await app.database().ref().child("grupos/g1").set({
    nome : "Comunidade Firebase",
    membros : {
      "uid1":true,
      "uid2":true
    }
  });
  await app.database().ref().child("grupos/g2").set({
    nome : "GDG Maputo",
    membros : {
      "uid1":true
    }
  });

  //Adicionar Mensagens nos grupos
  await app.database().ref().child("mensagens/g1/msg1").set({remetente:"uid1",texto:"Parabéns"});
  await app.database().ref().child("mensagens/g1/msg2").set({remetente:"uid2",texto:"Khanimambo"});
  await app.database().ref().child("mensagens/g2/msg66").set({remetente:"uid1",texto:"Olá Mundo"});
});

//Depois de cada caso
afterEach(function() {
  // Remover apps inicializadas
  firebase.apps().forEach(app => app.delete());
});


//Os casos a serem testados
describe("Caso dos Utilizadores", function(){
  it("Utilizadores só podem ler seus próprios dados", async function(){
    let user1App = authApp({uid:"uid1"});
    let user2App = authApp({uid:"uid2"});

    await firebase.assertSucceeds(user1App.database().ref("utilizadores/uid1").once("value"));
    await firebase.assertFails(user2App.database().ref("utilizadores/uid1").once("value"));
  });

  it("Utilizadores só podem escrever seus próprios dados", async function(){
    let user1App = authApp({uid:"uid1"});
    let user2App = authApp({uid:"uid2"});

    await firebase.assertSucceeds(user1App.database().ref("utilizadores/uid1").set(null));
    await firebase.assertFails(user2App.database().ref("utilizadores/uid1").set("valor"));
  });
});

describe("Caso das mensagens", function(){
  it("Utilizadores só podem adicionar mensagens em grupos que fazem parte", async function(){
    let user2App = authApp({uid:"uid2"});
    await firebase.assertSucceeds(user2App.database().ref("mensagens/g1").push().set("Olá"));
    await firebase.assertFails(user2App.database().ref("mensagens/g2").push().set("Olá"));
  });

  it("Utilizadores só podem ler mensagens de grupos que fazem parte", async function(){
    let user2App = authApp({uid:"uid2"});
    await firebase.assertSucceeds(user2App.database().ref("mensagens/g1").once("value"));
    await firebase.assertFails(user2App.database().ref("mensagens/g2").once("value"));
  });
});

describe("Caso dos grupos", function(){
  it("Somente utilizadores autenticados têm acesso aos grupos", async function(){
    let user1App = noAuthApp();
    let user2App = authApp({uid:"uid1"});
    await firebase.assertSucceeds(user2App.database().ref("grupos/g1").once("value"));
    await firebase.assertFails(user1App.database().ref("grupos/g2").once("value"));
    await firebase.assertSucceeds(user2App.database().ref("grupos/g2").set(null));
    await firebase.assertFails(user1App.database().ref("grupos/g1").set(null));
  });
});
```

Depois de escrever os testes, temos de executá-los. Para isso, voltamos à terminal e (no diretório parente do diretório teste) executamos o comando `npm test teste`. Você deverá ter um output semelhante à este:

![](/images/medium/1_AH1yajM6wSHkRjZqieahLw.png)

E por hoje é tudo. Espero que você tenha compreendido e que comece também a escrever testes unitários para a sua database. ;)

---

Caso tenha alguma dúvida ou sugestão, deixe abaixo nos comentários. Se você estiver tentando escrever testes unitários e teve um problema, [coloque ele no StackOverflow](https://pt.stackoverflow.com/questions/ask?tags=firebase), mostrando o que você fez e qual foi o erro que teve. De certeza que você obterá ajuda de mim ou de alguém da comunidade. 🙂

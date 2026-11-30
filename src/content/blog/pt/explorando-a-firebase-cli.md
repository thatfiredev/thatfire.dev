---
title: 'Explorando a Firebase CLI'
description: 'As funcionalidades que você (provavelmente) não conhecia'
pubDate: 'Jan 24 2018'
heroImage: '/images/medium/1_U1ShecPuD2KWxJDefvBd_A.png'
translationKey: 'explorando-a-firebase-cli'
---

De certeza que todo desenvolvedor que já trabalhou com o Firebase Hosting e/ou Firebase Cloud Functions conhece a Firebase Command Line Interface (linha de comandos). Mas para quem não conhece, eu explico:

[Firebase CLI](https://github.com/firebase/firebase-tools) é um conjunto de ferramentas (na linha de comandos) que permite gerir o seu projecto Firebase, especialmente para publicar os nossos arquivos no Firebase Hosting e/ou funções no Cloud Functions.

Quem já conhece a CLI, provavelmente conheceu da mesma forma que eu: Precisava utilizar o [Firebase Hosting](https://firebase.google.com/docs/hosting/quickstart) ou precisava criar [Cloud Functions](https://firebase.google.com/docs/functions/get-started) (ou porque leu o [meu artigo sobre Cloud Functions](/pt/blog/firebase-cloud-functions-como-comecar/) 😉).

Ao usar estas 2 ferramentas, passamos a conhecer alguns dos comandos da CLI:

`firebase login`— Este comando nos leva ao browser para que possamos autenticar a CLI com a nossa conta do Firebase. E depois de autorizarmos o acesso utilizamos o `firebase init` que inicializa o projecto no directório em que estamos. Este comando depois dá-nos as opções de escolher quais as funcionalidades da Firebase CLI que pretendemos utilizar nesse directório:

![](/images/medium/1_-ru0N8oNDzUyblexBEa-8Q.png)

Repare que todas as opções que temos aqui falam sobre fazer “deploy”. Isso mostra que você utilizará também o comando `firebase deploy` que permite enviar as alterações locais para o Firebase. Se você quiser enviar apenas as alterações do hosting pode utilizar a opção` --only hosting` que irá enviar apenas o hosting ou `--only functions` para enviar apenas as cloud functions.

Um último comando famoso entre os utilizadores do Firebase Hosting é o `firebase serve` que inicia um servidor local.

Mas estes são apenas alguns dos comandos mais simples. A Firebase CLI possui mais ferramentas além destas, e as que achei mais interessantes são as que interagem com a Realtime Database e as que interagem com o Firebase Auth. Por isso, vou falar sobre elas neste artigo.

---

## Firebase CLI + Realtime Database

Pois é, além dos comandos para Hosting e Cloud Functions, a Firebase CLI possui também alguns comandos para gerir a nossa amada Realtime Database. Vamos, então, ver estes comandos:

### firebase database:get

Este comando permite buscar dados da Realtime Database e exibir na command line, ou salvar num ficheiro JSON se você preferir. O comando mais básico exige apenas que você indique o caminho de onde quer buscar os dados. Por exemplo:

```bash
firebase database:get /
```

Eu usei a barra (/) porque ela indica o nó raíz. Assim como está, o comando irá me mostrar toda a base de dados. Mas eu posso também pegar apenas um sub-nó (como o nó “utilizadores”, por exemplo): `firebase database:get /utilizadores/ `.

Mas se você testar este comando, verá que a resposta obtida não está muito organizada. Então você pode utilizar a opção` --pretty` para tornar o JSON mais legível. E se que quiser guardar os dados num ficheiro, é só utilizar a opção `-o nomeFicheiro`. Por exemplo, vamos guardar os dados do nó de utilizadores no ficheiro **Users.json**:

```bash
firebase database:get /utilizadores/ -o Users.json --pretty
```

Um último aspecto a notar é que você pode também executar as suas queries através deste comando, pois ele permite [classificar e filtrar dados](https://firebase.google.com/docs/database/web/lists-of-data?hl=pt-br#sorting_and_filtering_data) tal como você faz com um SDK cliente:

![Queries do SDK e as equivalentes na CLI](/images/medium/1_5JNhwp8ZbaeuoLB47__JpA.png)
*Queries do SDK e as equivalentes na CLI*

### firebase database:set

Tal como o nome indica, este comando permite-nos adicionar dados, de um ficheiro JSON, à um nó da nossa base de dados. Atenção que ao utilizar este comando, você irá substituir todos os dados que existem no nó especificado. Eu recomendo que você faça backup dos seus dados antes de testar este comando.

```bash
firebase database:set /utilizadores/ Users.json
```

### firebase database:update

Este comando é muito parecido com o `database:set`, mas a diferença é que ele não substitui os dados que existem no nó. Ele actualiza aqueles que já existem ou cria novos, caso necessário. A sintaxe é a mesma:

```bash
firebase database:update /utilizadores/ Users.json
```

### firebase database:push

Quem utiliza a Realtime Database, de certeza que já conhece o/a método/função [push](https://firebase.googleblog.com/2015/02/the-2120-ways-to-ensure-unique_68.html)(). O push é uma função que cria uma key única para armazenar um ficheiro na base de dados. E na Firebase CLI não é diferente. Podemos utilizar o push para adicionar um novo objecto à nossa base de dados. Por exemplo, vamos supor que eu tenho um utilizador num ficheiro JSON (*ana.json*) que pretendo adicionar à nossa base de dados:

```
{
 “nome” : “Ana”,
 “email” : “ana@email.com”,
 “idade” : 21,
 “cidade” : “nampula”
}
```

Para colocar a Ana na lista de utilizadores (com uma key única e aleatória), basta escrever:

```bash
firebase database:push /utilizadores/ ana.json
```

### firebase database:remove

Depois de criar, ler e actualizar, a última operação que estava a faltar para completar o CRUD é a remoção. Para remover um nó da nossa database só temos de indicar a key:

```bash
firebase database:remove /utilizadores/key
```

### firebase database:profile

Este comando permite monitorar operações que estão a ocorrer na base de dados em tempo real. Ele gera relatórios de velocidade e de uso de dados, mais ou menos assim:

![](/images/medium/1_EKCVL96o1czT0zhe2ie80w.png)

Vou colocar aqui o comando mais completo e vamos analisar as opções:

```bash
firebase database:profile -o resultado.txt -d 60 --raw
```

- `-o resultado.txt` — indica que o resultado tem de ser guardado no ficheiro `resultado.txt`
- `-d 60 `— indica que o monitoramento deve ser executado por 60 segundos
- `--raw` — mostra dados adicionais.

---

## Firebase CLI + Firebase Auth

Já conhecemos os comandos relacionados à firebase Database. Vamos agora conhecer os comandos do Firebase Auth. O Firebase Auth na CLI tem apenas 2 comandos: um para importar e outro para exportar utilizadores registados com o Auth.

### firebase auth:export

Este comando permite exportar dados do Firebase Auth para um ficheiro JSON ou CSV:

```bash
firebase auth:export contas.csv
(ou contas.json)
```

### firebase auth:import

Importa os utilizadores que já existem em um ficheiro json ou csv:

```bash
firebase auth:import contas.json
(ou contas.csv)
```

E é isso. Espero que este artigo tenha despertado um bocado de criatividade em você. Porque a Firebase CLI é Open Source ([repo do GitHub](https://github.com/firebase/firebase-tools)) e a Firebase Team encoraja a todos a serem criativos e desenvolverem novas ferramentas que ajudem desenvolvedores a utilizarem o Firebase. 🙂

## Referências

- [Read and Write your Realtime Database with the Firebase CLI](https://firebase.googleblog.com/2017/12/read-and-write-your-realtime-database.html) (Doug Stevenson — Firebase Blog)
- [Criar perfil do seu banco de dados](https://firebase.google.com/docs/database/usage/profile?hl=pt-br) (Documentação do Firebase)
- [Comandos do Firebase Auth](https://firebase.google.com/docs/cli/auth?hl=pt-br) (Documentação do Firebase)
- [Realtime Database Profile na CLI](https://firebase.google.com/docs/cli/database-profile?hl=pt-br) (Documentação do Firebase)

---

Se você tem alguma dúvida ou sugestão, não hesite em me contactar pelo email [rosariofernandes51@gmail.com](mailto:rosariofernandes51@gmail.com) ou pelo [Telegram](https://telegram.me/rosariopfernandes). Ficarei feliz por conversar com você. :)

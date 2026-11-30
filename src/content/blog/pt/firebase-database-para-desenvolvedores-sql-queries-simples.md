---
title: 'Firebase Database para Desenvolvedores SQL — Queries simples'
description: 'Uma série para desenvolvedores SQL poderem começar a utilizar o Firebase.'
pubDate: 'Jan 01 2017'
heroImage: '/images/medium/1_6te-lQLMM128FEZxJJCwKQ.png'
translationKey: 'firebase-database-para-desenvolvedores-sql-queries-simples'
---

**ATENÇÃO! O FIREBASE TEM AGORA O** [**CLOUD FIRESTORE**](/pt/blog/o-que-e-cloud-firestore/) **QUE É UM SERVIÇO DE BASE DE DADOS MAIS SIMPLES DE ESTRUTURAR. SE VOCÊ ESTIVER A COMEÇAR UM PROJECTO, RECOMENDO QUE UTILIZE O** [**FIRESTORE**](/pt/blog/o-que-e-cloud-firestore/) **AO INVÉS DA REALTIME DATABASE.**

---

Depois de explicar [algumas operações básicas da Realtime Database](/pt/blog/firebase-database-para-desenvolvedores-sql-o-basico/), fiquei com a dívida de mostrar outras formas de leitura de dados. E é sobre isso que falarei neste artigo.

Bom, normalmente, quando desenvolvemos uma aplicação em SQL, a nossa forma de pensar é a seguinte:  
“Teremos todos os dados em tabelas, e quando precisarmos de algo, basta criar uma API para ir buscar esses dados e colocá-los na nossa interface gráfica. Não importa muito como estes dados estão estructurados.”

No Firebase, a forma de pensar tem de ser um bocado diferente. **Temos de estructurar os nossos dados de acordo com a forma como eles serão visualizados** (dependemos da interface gráfica para estructurar a nossa base de dados).  
Mas muitas vezes, é um bocado complicado fazer isso. E é por isso que existem **Queries**.

Na realtime database, a Query dá-nos mais opções ao ler dados, como ordenar e filtrar dados (tal como o comando WHERE do SQL). Para fazer isso no android, utilizamos a classe **Query**.

### [Ordenar dados](https://firebase.google.com/docs/database/android/lists-of-data#data-order)

Para ordenar dados, temos 3 métodos (funções):

1. orderByChild() — ordena de acordo com o valor de um dos atributos
2. orderByKey() — ordena de acordo com a chave primária
3. orderByValue() — ordena de acordo com o valor de cada nó

### [Filtrar dados](https://firebase.google.com/docs/database/android/lists-of-data#filtering_data)

Para filtrar os dados, o firebase nos oferece 5 métodos:

1. limitToFirst() — permite-nos limitar quantos registros pretendemos ler (retorna os primeiros resultados);
2. limitToLast() — funciona como o método acima, mas retorna os últimos resultados;
3. startAt() — mais para definir intervalos. Especifica-se o valor por onde deve começar.
4. endAt() — especifica-se o valor onde o intervalo termina.
5. equalTo() — retorna o resultado que for igual ao valor que passamos por parametro.

## “Não percebi nada. Tem exemplos?”

![](/images/medium/1_R9L5Pw4Bg6_FaVcKQcsYcg.gif)

Confesso que quando li acerca destes métodos na documentação, também não percebi quase nada. Mas depois de utilizá-los na prática, deu para perceber como funcionam. Por isso, vamos ver algumas queries SQL e como convertê-las para o Firebase.

Para aceder à base de dados no Java, vou deixar aqui a referência para a raíz da base de dados que será utilizada em todos os exemplos:

```
DatabaseReference raiz = FirebaseDatabase.getInstance().getReference();
```

Vamos utilizar a mesma base de dados do [artigo anterior](/pt/blog/firebase-database-para-desenvolvedores-sql-o-basico/):

![As tabelas em SQL](/images/medium/1_LCQ62dtqQefnWpFZFO7fmA.png)
*As tabelas em SQL*

![A árvore JSON no firebase](/images/medium/1__ev9mJKUXAY0XCr_flPUkQ.png)
*A árvore JSON no firebase*

### 1. Ler o primeiro grupo de estudo que tem o nome “Analise Matematica”

**Em SQL:**

```sql
SELECT * FROM grupos WHERE nome = "Analise Matematica" LIMIT 1;
```

**No Firebase para Android:**

```java
Query query1 = raiz.child("grupos").orderByChild("nome").equalTo("Analise Matematica").limitToFirst(1);
query1.addListenerForSingleValueEvent(new ValueEventListener() {
    @Override
    public void onDataChange(DataSnapshot dataSnapshot) {
           //Passar os dados para a interface grafica
}

    @Override
    public void onCancelled(DatabaseError databaseError) {
     //Se ocorrer um erro
    }
});
```

### 2. Encontrar um usuário pelo email

**Em SQL:**

```sql
SELECT * FROM usuarios WHERE email = "maria@email.com";
```

**No Firebase para android:**

```
Query query2 = raiz.child('usuarios').orderByChild('email').equalTo('alice@email.com');
//Depois basta colocar o listener para ter acesso aos dados
```

### 3. Obter 5 grupos

**Em SQL:**

```sql
SELECT * FROM grupos LIMIT 5;
```

**No Firebase para android:**

```
Query query3 = raiz.child('grupos').limitToFirst(5);
```

### 4. Encontrar todos os usuários cujo nome começa com ‘R’

**Em SQL:**

```sql
SELECT * FROM usuarios WHERE nome LIKE 'R%';
```

**No Firebase para android:**

```
Query query4 = raiz.child('usuarios').orderByChild('nome').startAt('R');
```

### 5. Encontrar todos os usuários com menos de 20 anos

**Em SQL:**

```sql
SELECT * FROM usuarios WHERE idade < 20;
```

**No Firebase para android:**

```
Query query5 = raiz.child('usuarios').orderByChild('idade').endAt(19);//endAt 19 indica que não podemos passar de 19. 20 não serve.
```

Se quisessemos encontrar todos os usuários com mais de 20 anos, usariamos *startAt(21).*

### 6. Encontrar todos os usuários cuja idade está entre 25 a 50 anos

**Em SQL:**

```sql
SELECT * FROM usuarios WHERE idade>=25 AND idade<=50
```

**No Firebase para android:**

```
Query query6 = raiz.child('usuarios').orderByChild('idade').startAt(25).endAt(50);
```

Espero que os exemplos estejam claros e de fácil compreensão. Mas você deve ter reparado que aqui não foram abrangidas certas queries, como por exemplo: “Como encontrar todos os usuários com 21 anos e que vivem em Maputo?”, “Como encontrar os participantes de cada grupo de estudo?”, ou “Como saber quais são os grupos de estudo em que cada usuário participa?”.

Bom, tais queries envolveriam algumas alterações na nossa base de dados, por isso que deixo esse assunto para [o próximo artigo](/pt/blog/firebase-database-para-desenvolvedores-sql-queries-avancadas/). Nele vamos acrescentar algumas coisas na base de dados para queries avançadas.

---

Caso tenha alguma dúvida ou sugestão, deixe abaixo nos comentários. Se você estiver tentando usar a Realtime Database e teve um problema, [coloque ele no StackOverflow](https://pt.stackoverflow.com/questions/ask?tags=firebase), explicando o que você fez e qual foi o erro que teve. De certeza que você obterá ajuda de mim ou de alguém da comunidade. 🙂

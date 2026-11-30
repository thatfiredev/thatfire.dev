---
title: 'Machine Learning — Intents no api.ai (parte 2 — Acções e parametros)'
description: 'Ok, eu criei uma aplicação capaz de conversar comigo no Android. Mas eu tenho amigos para isso. Eu preciso de um assistente capaz de fazer…'
pubDate: 'Mar 23 2017'
heroImage: '/images/medium/1_P9fogFeO3KumEO2CzGH9ow.png'
translationKey: 'machine-learning-intents-no-api-ai-parte-2-accoes-e-parametros'
---

> Ok, eu criei uma aplicação capaz de conversar comigo no Android. Mas eu tenho amigos para isso. Eu preciso de um assistente capaz de fazer mais, como controlar o meu calendário por exemplo.

Pois é, até agora só temos um assistente virtual no Android que conversa conosco (veja o [artigo anterior](/pt/blog/machine-learning-api-ai-android/)). Mas nós precisamos mais do que isso, certo? Então vamos ver como fazer o nosso aplicativo executar acções que requisitamos ao agente.

Este é o 6º artigo da série Machine Learning. Se você não acompanhou a série desde o princípio, esta é a sua chance de parar de ler este artigo e começar do básico:

> **[Machine Learning — Entrando no mundo dos assistentes virtuais](/pt/blog/machine-learning-entrando-no-mundo-dos-assistentes-virtuais/)**
> *Aprenda a criar o seu próprio assistente virtual em 4 passos simples.*

Para permitir que o aplicativo execute acções no dispositivo Android temos de conhecer mais 2 conceitos essenciais do [api.ai](http://api.ai):

## Actions

Uma acção corresponde ao passo que a nossa aplicação dará quando um Intent for chamado.

Acções podem conter parametros para passar alguns detalhes extras à nossa aplicação, quando necessário. Estes parametros podem ser definidos no campo *Action*, quando estamos a criar um Intent na consola do api.ai:

![](/images/medium/1_evj8qIP_Jv0kFXp161hBsA.png)

## Parameters

Como já foi dito, parametros são argumentos que podem, opcionalmente, ser adicionados ao nosso Intent para que a nossa aplicação tenha mais detalhes sobre a acção que deve tomar. Estes parametros podem ser definidos automaticamente de acordo com os exemplos que você coloca automaticamente no campo “*User says*” ou você pode colocá-los na tabela de forma manual.

### Definição automática

Quando você introduz um exemplo no campo *User says* que contém uma entity (tanto *system* como *developer entity*), ele automaticamente irá destacar essa entity e adicionar à tabela de parametros:

![](/images/medium/1_ii0pZY3Xw0pBMKI2LvGYkA.png)

### Definição de constantes

Dependendo da aplicação que estamos a desenvolver, por vezes podemos querer que a nossa acção tenha parametros constantes.

Por exemplo, se o utilizador quiser fazer a aplicação ficar muda, podemos definir o nível do volume nos parametros da acção:

![](/images/medium/1_jgYzp8vA6rZXGcA0H6LHSg.png)

### Definição de padrões

Caso o nosso utilizador não especifique um certo parâmetro, as vezes o mais correcto é definirmos um valor padrão ao invés de voltar a perguntar.

### Parametros obrigatórios

No api.ai é possível marcarmos parametros como *required* (obrigatórios) quando a nossa acção não pode ser executada sem que o utilizador especifique este parametro. Consequentemente, isto irá gerar “Árvores de decisão” (*Decision trees*). Abordaremos esse assunto num outro artigo. **Actualização (06/04/2017)**: Esse artigo está [aqui](/pt/blog/machine-learning-mantendo-dialogos/).

### Fazer referência de parametros no Text Response

Quando quisermos referenciar ao parametro utilizado na resposta do nosso bot, podemos chamá-lo colocando um *$* antes do nome da variavél:

![](/images/medium/1_1RiIC4MC-i367t4IHWD6dg.png)

## Acções na aplicação Android

Agora que já sabemos como funcionam as acções do nosso agente, vamos fazer com que o nosso aplicativo mostre todos os eventos que temos marcados para hoje. Para isso, podemos utilizar o [Calendar Intent](https://developer.android.com/guide/components/intents-common.html#Calendar) que usa o ContentProvider do calendário do Android.

Criamos o Intent “calendar.read” no api.ai:

![O Intent “calendar.read” na consola do api.ai](/images/medium/1_VOyKsmbNuzd1uVg3dEZ7ag.png)
*O Intent “calendar.read” na consola do api.ai*

E então programamos a parte do Android. É só alterarmos o nosso método onResult para chamar o Calendar caso o resultado venha do Intent que tem a action “*calendar.read*”. Para chamar o Calendar, criei um método para obter os eventos do Content Provider e chamo no onResult:

```java title="MainActivity.java"
@Override
    public void onResult(AIResponse response) {
        Result result = response.getResult();

        // Obter os parametros caso existam
        String parameterString = "";
        if (result.getParameters() != null && !result.getParameters().isEmpty()) {
            for (final Map.Entry<String, JsonElement> entry : result.getParameters().entrySet()) {
                parameterString += "(" + entry.getKey() + ", " + entry.getValue() + ") ";
            }
        }
        String action = result.getAction(); //Pegar a acção
        if(action.equalsIgnoreCase("calendar.read"))
        {
            textView.setText(lerEventos());
        }
        else {
            // Caso não tenha sido especificada nenhuma acção, fazemos o habitual
            textView.setText("Query:" + result.getResolvedQuery() + //A frase que o utilizador usou
                    "\nSpeech: " + result.getFulfillment().getSpeech() + //A resposta
                    "\nParameters: " + parameterString); //Os parametros
        }
}

private String lerEventos() {
        String events = "";//Criar a String que receberá os eventos
        Cursor cursor = getContentResolver()
                .query(
                        Uri.parse("content://com.android.calendar/events"), //Calendar Content provider
                        new String[]{"calendar_id", "title", "description", //Os campos a obter (apesar de estarmos a usar apenas o title,
                                "dtstart", "dtend", "eventLocation"}, null,// coloquei aqui outros campos possíveis)
                        null, null);
        cursor.moveToFirst();
        for (int i = 0; i < cursor.getCount(); i++) {
            events+=cursor.getString(1)+", ";
            cursor.moveToNext();
        }
        return events;
    }
```

E pronto. Com apenas um botão e algumas palavras você pode pedir tudo ao seu aplicativo. O código desta aplicação está disponível no [GitHub](https://github.com/rosariopfernandes/meuassistentepessoal/tree/actionsParams).

No [próximo artigo](/pt/blog/machine-learning-intents-no-api-ai-parte-3-contexto/) analisaremos mais um dos conceitos básicos dos Intents: Contexto.

> **[Machine Learning — Intents no api.ai (parte 3 — Contexto)](/pt/blog/machine-learning-intents-no-api-ai-parte-3-contexto/)**
> *Saiba como utilizar Contexts para definir o tópico da conversa com o bot do api.ai.*

---

Se você tem alguma dúvida ou sugestão, não hesite em me contactar pelo email [rosariofernandes51@gmail.com](mailto:rosariofernandes51@gmail.com) ou pelo [Telegram](https://telegram.me/rosariopfernandes). Ficarei feliz por conversar com você. :)

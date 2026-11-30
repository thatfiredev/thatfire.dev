---
title: 'Android Architecture Components — LiveData'
description: 'Conheça o “LiveData” da biblioteca Android Architecture Components apresentada no Google I/O 2017'
pubDate: 'Jun 30 2017'
heroImage: '/images/medium/1_DTvjN0-i-n6_6Iez5XEY9w.png'
translationKey: 'android-architecture-components-livedata'
---

**Este artigo é parte da série Android Architecture Components:**

1. [Android Architecture Components — Olá Mundo](/pt/blog/android-architecture-components-ola-mundo/)
2. [Android Architecture Components — Lifecycle](/pt/blog/android-architecture-components-lifecycle/)
3. [Android Architecture Components — LifecycleOwner](/pt/blog/android-architecture-components-lifecycleowner/)
4. [Android Architecture Components — ViewModel](/pt/blog/android-architecture-components-viewmodel/)
5. [Android Architecture Components — LiveData](/pt/blog/android-architecture-components-livedata/)
6. [Android Architecture Components — Room](/pt/blog/android-architecture-components-room/)

---

Hora de cumprir mais uma promessa: Explicar a classe LiveData. Então vamos a isso.

LiveData é uma classe capaz de conter dados que passamos à ela, para serem observados. Esta classe é tão simples, que pode parecer exagero dedicar um artigo inteiro só para falar sobre ela. Ela só tem uma função que é notificar o LifecycleOwner sobre alterações que ocorrem nos dados, mas existem alguns pormenores que eu gostaria de abordar também neste artigo.

Se olharmos para o código que temos no nosso ViewModel:

```java
private LiveData< ArrayList<Tarefa> > tarefas;
```

Notamos que apenas criamos a variável LiveData e em momento nenhum eu mostrei como inicializar esta variável. Bom, para fazermos isso, temos 2 opções:

1. Utilizar uma biblioteca capaz de inicializar o LiveData (Como a biblioteca Room, sobre a qual iremos abordar no próximo artigo);
2. Substituir a classe LiveData por MutableLiveData. A MutableLiveData é uma classe que herda de LiveData, a única diferença é que ela possui o método setValue() que permite entregarmos os dados que pretendemos que o LiveData armazene.

## Transformations

Por vezes, podemos querer fazer alterações ao valor do LiveData antes de passá-lo para os observers, ou querer retornar um LiveData diferente baseado no valor de um outro LiveData.

Para isso, podemos utilizar a classe Transformations que possui 2 métodos auxiliares:

### Transformations.map()

O método *map()* permite que apliquemos uma função no nosso LiveData.Por exemplo:

```java title="TarefaModel.java"
public LiveData<List<Tarefa>> getTarefas() {
        if(tarefas == null) {
            carregarDados();
        }
        if(tarefas.getValue().size()==0) {
            //Transformations.map()
            tarefas = Transformations.map(tarefas, new Function<List<Tarefa>,
                    List<Tarefa>>() {
                @Override
                public List<Tarefa> apply(List<Tarefa> novasTarefas) {
                    novasTarefas.add(new Tarefa(0, "Bem-vindo",
                            "Bem-vindo ao mundo dos Architecture Components"));
                    return novasTarefas;
                }
            });

        }
        return tarefas;
    }
```

## Porquê utilizar o LiveData e o ViewModel?

A principal vantagem de se utilizar o LiveData e o ViewModel é que não haverá “vazamento de memória” (Memory leaks) quando houver alguma alteração no ciclo de vida do LifecycleOwner.

Com o ViewModel, podemos dividir as responsabilidades dos componentes da nossa aplicação. Agora que temos um ViewModel, a nossa activity já não está encarregue de fazer requisições para obter os dados a serem mostrados pois agora o ViewModel é que tem essa responsabilidade.

Sendo assim, muito código que antes era utilizado para fazer requisições e persistir dados e que ficava a ocupar várias linhas da nossa classe Activity agora fica no ViewModel. E assim temos classes mais curtas, simples e fáceis de rever.

E se você costuma criar testes para as suas aplicações, já deve ter notado também que fica mais fácil de testar pois todas a parte Android (Activities e Fragments) está separada dos nossos dados.

E por hoje é tudo. LiveData foi a última classe dos Architecture Components. No [próximo artigo](/pt/blog/android-architecture-components-room/) veremos uma outra biblioteca que faz parte dos Components: Room.

> **[Android Architecture Components — Room](/pt/blog/android-architecture-components-room/)**
> *Conheça o “Room” da biblioteca Android Architecture Components apresentada no Google I/O 2017*

---

Se você tem alguma dúvida ou sugestão, não hesite em me contactar pelo email [rosariofernandes51@gmail.com](mailto:rosariofernandes51@gmail.com) ou pelo [Telegram](https://telegram.me/rosariopfernandes). Ficarei feliz por conversar com você. 🙂

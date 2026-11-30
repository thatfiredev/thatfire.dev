---
title: 'Android Architecture Components — Olá Mundo'
description: 'Conheça a biblioteca Android Architecture Components apresentada no Google I/O 2017'
pubDate: 'Jun 16 2017'
heroImage: '/images/medium/1_zFdMHDH-C3Zcs5DhTxkEdQ.png'
translationKey: 'android-architecture-components-ola-mundo'
---

**Este artigo é parte da série Android Architecture Components:**

1. [Android Architecture Components — Olá Mundo](/pt/blog/android-architecture-components-ola-mundo/)
2. [Android Architecture Components — Lifecycle](/pt/blog/android-architecture-components-lifecycle/)
3. [Android Architecture Components — LifecycleOwner](/pt/blog/android-architecture-components-lifecycleowner/)
4. [Android Architecture Components — ViewModel](/pt/blog/android-architecture-components-viewmodel/)
5. [Android Architecture Components — LiveData](/pt/blog/android-architecture-components-livedata/)
6. [Android Architecture Components — Room](/pt/blog/android-architecture-components-room/)

---

Depois de um [Google I/O](https://events.google.com/io/) cheio de grandes novidades no mês passado, aqui estou eu para falar sobre uma das novidades do Android que chamou a minha atenção (e de muitos outros desenvolvedores): [**Android Architecture Components**](https://developer.android.com/topic/libraries/architecture/index.html).

## O que é?

De acordo com o [website](https://developer.android.com/topic/libraries/architecture/index.html), Android Architecture Components é

> Uma coleção de bibliotecas que ajudam a desenvolver aplicações robustas, testáveis e sustentáveis.

Basicamente, esta biblioteca procura nos ajudar a gerir o ciclo de vida das nossas UIs e gerir melhor a persistência de dados mesmo com as alterações no *Lifecycle* da nossa aplicação.

Os componentes trazidos nesta biblioteca são:

- [**Lifecycle**](https://developer.android.com/topic/libraries/architecture/lifecycle.html#lc) — uma classe responsável por guardar informação sobre o ciclo de vida de uma activity/fragment (seus estados e eventos). Por ser uma classe abstracta, para usar esta classe, utilizamos o [LifecycleObserver](https://developer.android.com/reference/android/arch/lifecycle/LifecycleObserver.html) (veremos mais sobre isto no próximo artigo);
- [**LifecycleOwner**](https://developer.android.com/topic/libraries/architecture/lifecycle.html#lco) — uma interface que possui apenas um método: [*getLifecycle()*](https://developer.android.com/reference/android/arch/lifecycle/LifecycleOwner.html#getLifecycle%28%29) que devolve o Lifecycle da nossa Activity/Fragment. Esta interface serve simplesmente para dizer que a nossa activity tem um objecto [Lifecycle](https://developer.android.com/reference/android/arch/lifecycle/Lifecycle.html). (Para melhor percepção, digamos que o LifecycleOwner é a nossa Activity/Fragment)
- [**ViewModel**](https://developer.android.com/topic/libraries/architecture/viewmodel.html) — uma [classe](https://developer.android.com/reference/android/arch/lifecycle/ViewModel.html) capaz de sobreviver à alterações de estado do ciclo de vida da activity/fragment. Isto significa que mesmo que o utilizador gire o telemóvel (de *portrait* para *landscape* ou vice-versa), o [ViewModel](https://developer.android.com/reference/android/arch/lifecycle/ViewModel.html) mantém o seu estado e os seus dados.
- [**LiveData**](https://developer.android.com/topic/libraries/architecture/livedata.html) — uma [classe](https://developer.android.com/reference/android/arch/lifecycle/LiveData.html) capaz de conter dados que passamos à ela, para serem observados. Ela é que notifica o LifecycleOwner sobre alterações que ocorrem nos dados.
- [**Room**](https://developer.android.com/topic/libraries/architecture/room.html) — uma biblioteca que visa facilitar o uso de base de dados SQLite. É semelhante ao [realm](https://realm.io/) e/ou o [SugarORM](http://satyan.github.io/sugar/index.html).

## Como começar

Bom, para começar basta ter o [Android Studio](https://developer.android.com/studio/index.html) 3.0 e adicionar a biblioteca ao projecto, como qualquer outra biblioteca — basta adicionar o Maven da Google no *build.gradle* do projecto:

```
maven { url 'https://maven.google.com' }
//Actualização Dezembro de 2017:
google()
```

E depois adicionar as dependências no *build.gradle* da app:

```groovy
compile "android.arch.lifecycle:extensions:1.0.0"
annotationProcessor "android.arch.lifecycle:compiler:1.0.0"
```

E depois é só sincronizar o gradle e, se não tiver erros, já está. Ainda não vamos começar a utilizar as classes trazidas na biblioteca porque quero explicar cada uma delas, mas isso tornaria este artigo longo demais, então fica para os próximos artigos.

Por hoje é tudo. Espero ter despertado o seu interesse por esta nova biblioteca. No [próximo artigo](/pt/blog/android-architecture-components-lifecycle/) vamos começar por ver a classe Lifecycle.

> **[Android Architecture Components - Lifecycle - Android Dev Moz - Medium](/pt/blog/android-architecture-components-lifecycle/)**
> *Agora que já sabemos o que são Architecture Components, está na hora de conhecer cada um deles e saber como (e quando…*

---

Se você tem alguma dúvida ou sugestão, não hesite em me contactar pelo email [rosariofernandes51@gmail.com](mailto:rosariofernandes51@gmail.com) ou pelo [Telegram](https://telegram.me/rosariopfernandes). Ficarei feliz por conversar com você. 🙂

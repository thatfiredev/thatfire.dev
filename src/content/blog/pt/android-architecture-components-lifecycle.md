---
title: 'Android Architecture Components — Lifecycle'
description: 'Conheça o “Lifecycle” da biblioteca Android Architecture Components apresentada no Google I/O 2017'
pubDate: 'Jun 20 2017'
heroImage: '/images/medium/1_sPrF4GuQJbCZPecl-rWoyQ.png'
translationKey: 'android-architecture-components-lifecycle'
---

**Este artigo é parte da série Android Architecture Components:**

1. [Android Architecture Components — Olá Mundo](/pt/blog/android-architecture-components-ola-mundo/)
2. [Android Architecture Components — Lifecycle](/pt/blog/android-architecture-components-lifecycle/)
3. [Android Architecture Components — LifecycleOwner](/pt/blog/android-architecture-components-lifecycleowner/)
4. [Android Architecture Components — ViewModel](/pt/blog/android-architecture-components-viewmodel/)
5. [Android Architecture Components — LiveData](/pt/blog/android-architecture-components-livedata/)
6. [Android Architecture Components — Room](/pt/blog/android-architecture-components-room/)

---

Agora que já sabemos o que são Architecture Components, está na hora de conhecer cada um deles e saber como (e quando) utilizá-los. Vamos começar pelo principal motivo da criação da biblioteca: [**Lifecycle**](https://developer.android.com/topic/libraries/architecture/lifecycle.html).

Como já tinha dito no artigo anterior, [Lifecycle](https://developer.android.com/reference/android/arch/lifecycle/Lifecycle.html) é uma classe responsável por guardar informação sobre o ciclo de vida de uma activity/fragment (seus estados e eventos). Então o que são estes [estados](https://developer.android.com/reference/android/arch/lifecycle/Lifecycle.State.html) e [eventos](https://developer.android.com/reference/android/arch/lifecycle/Lifecycle.Event.html)?

## Eventos

Este evento representa o evento do ciclo de vida que é chamado quando acontece uma alteração no ciclo de vida (como ao voltar a abrir a activity, por exemplo).

A biblioteca Components traz algumas *Annotations* para utilizarmos quando queremos definir os métodos que devem ser chamados na alteração de eventos do clico de vida. Antes de vermos como estas anotações funcionam, gostaria de mostrar um exemplo simples:

```java
@OnLifecycleEvent(ON_RESUME)
private void resumo(){}
```

Achei este conceito de anotações muito prático porque assim não temos de reescrever uma aplicação já existente. Basta adicionarmos anotações aos métodos já criados para que sejam chamados durantes os eventos que pretendemos.

Os eventos que podem ocorrer são:

- **ON_CREATE** — quando o [LifecycleOwner](https://developer.android.com/reference/android/arch/lifecycle/LifecycleOwner.html) é criado. (Corresponde ao *onCreate* do Android framework)
- **ON_DESTROY** — quando o [LifecycleOwner](https://developer.android.com/reference/android/arch/lifecycle/LifecycleOwner.html) é destruído. (Corresponde ao *onDestroy* do framework)
- **ON_PAUSE** — quando o LifecycleOwner é pausado. (Corresponde ao *onPause* do framework)
- **ON_RESUME** — quando o [LifecycleOwner](https://developer.android.com/reference/android/arch/lifecycle/LifecycleOwner.html) é resumido. (Corresponde ao *onResume* do framework)
- **ON_START** — quando o [LifecycleOwner](https://developer.android.com/reference/android/arch/lifecycle/LifecycleOwner.html) é iniciado. (Corresponde ao *onStart* do framework)
- **ON_STOP** — quando o [LifecycleOwner](https://developer.android.com/reference/android/arch/lifecycle/LifecycleOwner.html) é parado. (Corresponde ao *onStop* do framework)
- **ON_ANY** — chamado quando ocorre qualquer tipo de evento no ciclo de vida do LifecycleOwner. (Qualquer um dos eventos acima mencionados)

## Estados

Os estados servem simplesmente para indicar o ponto em que o nosso LifecyclerOwner se encontra no seu ciclo de vida. Sempre que ocorre um evento há também uma mudança de estado, como podemos ver no diagrama a seguir:

![](/images/medium/1_BUgFAj2kf8CmkM_vXnr_fA.png)

Dá para notar, pelo diagrama, que existem 5 estados:

- **INITIALIZED** — o estado em que fica o LifecycleOwner antes do seu primeiro evento (antes de ser criado).
- **CREATED** — o estado depois do **ON_CREATE**, mas antes do **ON_START** . E também depois do **ON_STOP** e antes do **ON_DESTROY**.
- **STARTED** — o estado depois do **ON_START**, mas antes do **ON_RESUME**. E também depois do **ON_PAUSE** e antes do **ON_STOP**.
- **RESUMED** — o estado depois do **ON_RESUME**.
- **DESTROYED** — o estado depois do **ON_DESTROY**.

E a grande novidade aqui é algo que a maior parte de nós desenvolvedores já vinha pedindo há muito: **um método para saber em que estado a activity/fragment está!**

Sim, é isso mesmo. A classe Lifecycle possui um método para sabermos em que estado estamos. Este método chama-se [*getCurrentState()*](https://developer.android.com/reference/android/arch/lifecycle/Lifecycle.html#getCurrentState%28%29).

Além deste método, esta classe possui também mais 2 métodos:

- [addObserver()](https://developer.android.com/reference/android/arch/lifecycle/Lifecycle.html#addObserver%28android.arch.lifecycle.LifecycleObserver%29) — Este método serve para adicionar um Observer que é notificado sempre que ocorrem alterações no ciclo de vida do nosso LifecycleOwner.
- [removeObserver()](https://developer.android.com/reference/android/arch/lifecycle/Lifecycle.html#removeObserver%28android.arch.lifecycle.LifecycleObserver%29) — Este método serve para remover o Observer que está no nosso LifecycleOwner. É boa prática chamar este método no evento **ON_DESTROY** do nosso Observer, ao invés de chamá-lo no *onStop()* do LifecycleOwner, pois assim o nosso LifecycleOwner terá apenas o *OnCreate()* e nada mais.

### Então como utilizar esta classe?

Para implementar a Lifecycle na nossa app, precisamos de conhecer mais um conceito: — [LifecycleOwner](https://developer.android.com/reference/android/arch/lifecycle/LifecycleOwner.html) — que é o tema do próximo artigo. Então é nesse artigo onde, depois de conhecer o LifecycleOwner, vamos finalmente à parte prática e usamos os Architecture Components.

> **[Android Architecture Components — LifecycleOwner](/pt/blog/android-architecture-components-lifecycleowner/)**
> *Conheça o “LifecycleOwner” da biblioteca Android Architecture Components apresentada no Google I/O 2017*

---

Se você tem alguma dúvida ou sugestão, não hesite em me contactar pelo email [rosariofernandes51@gmail.com](mailto:rosariofernandes51@gmail.com) ou pelo [Telegram](https://telegram.me/rosariopfernandes). Ficarei feliz por conversar com você. 🙂

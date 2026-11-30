---
title: 'Android Architecture Components — LifecycleOwner'
description: 'Conheça o “LifecycleOwner” da biblioteca Android Architecture Components apresentada no Google I/O 2017'
pubDate: 'Jun 23 2017'
heroImage: '/images/medium/1_E3d5lobptX6fnhISxmUP4Q.png'
translationKey: 'android-architecture-components-lifecycleowner'
---

**Este artigo é parte da série Android Architecture Components:**

1. [Android Architecture Components — Olá Mundo](/pt/blog/android-architecture-components-ola-mundo/)
2. [Android Architecture Components — Lifecycle](/pt/blog/android-architecture-components-lifecycle/)
3. [Android Architecture Components — LifecycleOwner](/pt/blog/android-architecture-components-lifecycleowner/)
4. [Android Architecture Components — ViewModel](/pt/blog/android-architecture-components-viewmodel/)
5. [Android Architecture Components — LiveData](/pt/blog/android-architecture-components-livedata/)
6. [Android Architecture Components — Room](/pt/blog/android-architecture-components-room/)

---

Depois de conhecermos a classe [Lifecycle](https://developer.android.com/reference/android/arch/lifecycle/Lifecycle.html), fiquei de mostrar como fazer o uso dela. Mas antes, temos de conhecer o [LifecycleOwner](https://developer.android.com/reference/android/arch/lifecycle/LifecycleOwner.html).

O [LifecycleOwner](https://developer.android.com/reference/android/arch/lifecycle/LifecycleOwner.html) é uma interface que possui apenas um método: [*getLifecycle()*](https://developer.android.com/reference/android/arch/lifecycle/LifecycleOwner.html#getLifecycle%28%29) que devolve o Lifecycle da nossa Activity/Fragment. Esta interface serve simplesmente para dizer que a nossa activity tem um objecto Lifecycle.

> **Nota: Porque a biblioteca ainda está na versão alpha, ainda não podemos utilizar esta interface nas classes AppCompatActivity ou Fragment. Por enquanto temos de utilizar LifecycleActivity e LifecycleFragment. Mas quando a versão estável for lançada, estas 2 classes serão depreciadas (deprecated) e poderemos implementar o LifecycleOwner. Nessa altura, irei actualizar este artigo.**

Com esta nota em mente, vamos fazer a implementação:

1. A nossa Activity tem de ser um LifecycleOwner:

```java
public class MainActivity extends LifecycleActivity {
```

2. Pegamos o Lifecycle do LifecycleOwner e adicionamos um [Observer](https://developer.android.com/reference/android/arch/lifecycle/LifecycleObserver.html):

```java title="MainActivity.java"
import android.arch.lifecycle.Lifecycle;
import android.arch.lifecycle.LifecycleOwner;
import android.arch.lifecycle.LifecycleObserver;
import android.arch.lifecycle.OnLifecycleEvent;
import android.os.Bundle;
import android.widget.Toast;

public class MainActivity extends AppCompatActivity implements LifecycleOwner {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        getLifecycle().addObserver(new LifecycleObserver() {
            @OnLifecycleEvent(Lifecycle.Event.ON_RESUME)
            void resumiu()
            {
                Toast.makeText(MainActivity.this,
                        "Activity resumida", Toast.LENGTH_SHORT).show();
            }

            @OnLifecycleEvent(Lifecycle.Event.ON_DESTROY)
            void terminou()
            {
                Toast.makeText(MainActivity.this,
                        "Activity terminou", Toast.LENGTH_SHORT).show();
                getLifecycle().removeObserver(this);
            }
        });
    }
}
```

E pronto. Com este código definimos como reagir à alterações no ciclo de vida: o método *resumiu()* será chamado quando o LifecycleOwner for resumido e o método *terminou()* quando o LifecyclerOwner for destruído.

Agora que já sabemos como utilizar o Lifecycle e o LifecycleOwner para reagir à alterações de ciclo de vida, já podemos avançar para o [próximo artigo: ViewModel](/pt/blog/android-architecture-components-viewmodel/).

> **[Android Architecture Components — ViewModel](/pt/blog/android-architecture-components-viewmodel/)**
> *Conheça o “ViewModel” da biblioteca Android Architecture Components apresentada no Google I/O 2017*

---

Se você tem alguma dúvida ou sugestão, não hesite em me contactar pelo email [rosariofernandes51@gmail.com](mailto:rosariofernandes51@gmail.com) ou pelo [Telegram](https://telegram.me/rosariopfernandes). Ficarei feliz por conversar com você. 🙂

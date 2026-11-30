---
title: 'Android Architecture Components — ViewModel'
description: 'Conheça o “ViewModel” da biblioteca Android Architecture Components apresentada no Google I/O 2017'
pubDate: 'Jun 27 2017'
heroImage: '/images/medium/1_JbYNwMLPakuvlOWxAd1x8Q.png'
translationKey: 'android-architecture-components-viewmodel'
---

**Este artigo é parte da série Android Architecture Components:**

1. [Android Architecture Components — Olá Mundo](/pt/blog/android-architecture-components-ola-mundo/)
2. [Android Architecture Components — Lifecycle](/pt/blog/android-architecture-components-lifecycle/)
3. [Android Architecture Components — LifecycleOwner](/pt/blog/android-architecture-components-lifecycleowner/)
4. [Android Architecture Components — ViewModel](/pt/blog/android-architecture-components-viewmodel/)
5. [Android Architecture Components — LiveData](/pt/blog/android-architecture-components-livedata/)
6. [Android Architecture Components — Room](/pt/blog/android-architecture-components-room/)

---

Mais um artigo, mais um Architecture Component. Desta vez, vamos conhecer o [ViewModel](https://developer.android.com/topic/libraries/architecture/viewmodel.html).

Como já foi dito no [primeiro artigo](/pt/blog/android-architecture-components-ola-mundo/), [ViewModel](https://developer.android.com/reference/android/arch/lifecycle/ViewModel.html) é uma classe capaz de “sobreviver” à alterações de estado do ciclo de vida da activity/fragment. Isto significa que mesmo que o utilizador gire o telemóvel (de *portrait* para *landscape* ou vice-versa), o ViewModel mantém o seu estado e os seus dados.

Se você já utilizou a metodologia [MVVM (Model-View-ViewModel)](http://www.devmedia.com.br/entendendo-o-pattern-model-view-viewmodel-mvvm/18411) provavelmente já conhece este conceito. Se não, eu explico: O ViewModel armazena os dados que têm de ser mostrados numa (mais que uma por vezes) determinada view (Activity/Fragment).

Para exemplificar este e os próximos Architecture Components, vamos criar uma app simples capaz de [gerir as tarefas que temos por fazer](https://pt.wikipedia.org/wiki/Gerenciamento_de_tempo) (TODO List).

Comecemos por criar a classe Tarefa:

```java title="Tarefa.java"
/**
 * Created by rosariopfernandes on 6/9/17.
 */

public class Tarefa {
    private int id;
    private String titulo;
    private String tarefa;

    public Tarefa(){}

    public Tarefa(int id, String titulo, String tarefa) {
        this.id = id;
        this.titulo = titulo;
        this.tarefa = tarefa;
    }

    public int getId() {
        return id;
    }

    public void setId(int id) {
        this.id = id;
    }

    public String getTitulo() {
        return titulo;
    }

    public void setTitulo(String titulo) {
        this.titulo = titulo;
    }

    public String getTarefa() {
        return tarefa;
    }

    public void setTarefa(String tarefa) {
        this.tarefa = tarefa;
    }

    public String toString() {
        return "Tarefa{" +
                "id=" + id +
                ", titulo='" + titulo + '\'' +
                ", tarefa='" + tarefa + '\'' +
                '}';
    }
}
```

E então criamos um ViewModel para as Tarefas:

```java title="TarefaModel.java"
import android.arch.lifecycle.LiveData;
import android.arch.lifecycle.ViewModel;

import java.util.List;

/**
 * Created by rosariopfernandes on 6/9/17.
 */

public class TarefaModel extends ViewModel {
    private LiveData< List<Tarefa> > tarefas;

    public TarefaModel()
    {
        carregarDados();
    }

    public LiveData<List<Tarefa>> getTarefas() {
        if(tarefas == null) {
            carregarDados();
        }
        return tarefas;
    }

    private void carregarDados()
    {
        //Carregar os dados da nossa Base de dados e armazenar no LiveData
    }
}
```

Acredito que a única novidade aqui é a classe [LiveData](https://developer.android.com/reference/android/arch/lifecycle/LiveData.html), que é o tema do nosso próximo artigo. Por enquanto só precisamos saber que ele será o responsável por passar os nossos dados à Activity.

Note que a responsabilidade do ViewModel é apenas de armazenar os dados da View e não deve de modo nenhum acessar a hierarquia da View ou qualquer referência para a Activity/Fragment. Se você precisar de passar algo como o *Context* (a biblioteca Room, por exemplo, precisa do context) da aplicação, pode utilizar a classe [AndroidViewModel](https://developer.android.com/reference/android/arch/lifecycle/AndroidViewModel.html) que possui a classe Application no seu constructor.

## Mostrar os dados na Activity

Agora que temos o nosso ViewModel, temos de saber como utilizá-lo na nossa Activity. E para fazer isso, utilizamos a classe [ViewModelProviders](https://developer.android.com/reference/android/arch/lifecycle/ViewModelProviders.html):

```java title="MainActivity.java"
import android.arch.lifecycle.Lifecycle;
import android.arch.lifecycle.LifecycleActivity;
import android.arch.lifecycle.LifecycleObserver;
import android.arch.lifecycle.Observer;
import android.arch.lifecycle.OnLifecycleEvent;
import android.arch.lifecycle.ViewModelProviders;
import android.os.Bundle;
import android.support.annotation.Nullable;
import android.widget.Toast;

import java.util.List;

public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        ViewModelProviders.of(this)
                            .get(TarefaModel.class)
                            .getTarefas()
                            .observe(this, new Observer<List<Tarefa>>() {
                                @Override
                                public void onChanged(@Nullable List<Tarefa> tarefas) {
                                    //Colocar as tarefas na tela do utilizador
                                }
                            });
    }
}
```

Esta classe utiliza 2 métodos que precisamos de conhecer:

- of() — indica a activity ou Fragment em que o ViewModel será utilizado;
- get() — indica o ViewModel que será utilizado.

E pronto. Assim, teremos os nossos dados apresentados na Activity e capazes de sobreviver à alterações do ciclo de vida. No [próximo artigo](/pt/blog/android-architecture-components-livedata/) ficaremos a saber o que é o LiveData e qual a sua importância.

> **[Android Architecture Components — LiveData](/pt/blog/android-architecture-components-livedata/)**
> *Conheça o “LiveData” da biblioteca Android Architecture Components apresentada no Google I/O 2017*

---

Se você tem alguma dúvida ou sugestão, não hesite em me contactar pelo email [rosariofernandes51@gmail.com](mailto:rosariofernandes51@gmail.com) ou pelo [Telegram](https://telegram.me/rosariopfernandes). Ficarei feliz por conversar com você. 🙂

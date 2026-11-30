---
title: 'Android Architecture Components — Room'
description: 'Conheça o “Room” da biblioteca Android Architecture Components apresentada no Google I/O 2017'
pubDate: 'Jul 03 2017'
heroImage: '/images/medium/1_QgCFnJ7zOy-Wp6HG_F63Hw.png'
translationKey: 'android-architecture-components-room'
---

**Este artigo é parte da série Android Architecture Components:**

1. [Android Architecture Components — Olá Mundo](/pt/blog/android-architecture-components-ola-mundo/)
2. [Android Architecture Components — Lifecycle](/pt/blog/android-architecture-components-lifecycle/)
3. [Android Architecture Components — LifecycleOwner](/pt/blog/android-architecture-components-lifecycleowner/)
4. [Android Architecture Components — ViewModel](/pt/blog/android-architecture-components-viewmodel/)
5. [Android Architecture Components — LiveData](/pt/blog/android-architecture-components-livedata/)
6. [Android Architecture Components — Room](/pt/blog/android-architecture-components-room/)

---

Agora que já sabemos fazer os nossos dados reagirem correctamente aos eventos no ciclo de vida de cada activity/fragment, vamos conhecer uma forma simples de persistir estes dados localmente.

No Android existem 3 formas de persistir dados localmente:

**SharedPreferences** — armazena os dados em xml temporariamente. Geralmente utilizado para armazenar as preferências do utilizador.

**Ficheiros** — armazena os dados na memória do telemóvel ou cartão de memória de modo que possam ser acedidos pelo Gestor de Ficheiros.

**Base de dados SQLite** — uma base de dados estructurada que armazena os dados na memória local do telemóvel.

Para quem utilizou este último método sabe o tamanho de código que tem de escrever: criar uma classe que herda de SQLiteHelper, criar queries para criar cada uma das tabelas com a sua devida estructura, criar queries para ler/armazenar os dados, processar os resultados utilizando cursors, apresentar os dados utilizando loaders, etc.

E é para lhe poupar desse trabalho todo que foi criada a biblioteca Room. Room é uma biblioteca que visa facilitar o uso de base de dados SQLite. Com esta biblioteca você não precisa de utilizar cursors ou loaders. E pode executar queries utilizando apenas anotações na sua classe modelo.

Para quem já utilizou outras bibliotecas para persistir dados localmente, como o [realm](https://realm.io/) e/ou o [SugarORM,](http://satyan.github.io/sugar/index.html) irá se sentir avontade com esta biblioteca pois é bem parecida e a forma de utilização é praticamente a mesma.

## Mãos à obra

Para começar, temos de adicionar mais 2 dependencias (além das que adicionamos no 1º artigo) no *build.gradle* da app:

```groovy
compile "android.arch.persistence.room:runtime:1.0.0"
annotationProcessor "android.arch.persistence.room:compiler:1.0.0"
```

Em seguida, temos de ter 3 classes:

1. **Model (Entity)**— neste caso iremos utilizar a classe Tarefa criada no 4º artigo desta série. A única diferença é que vamos anotá-la para o Room.
2. **DAO (Database Access Object)** — a interface que irá definir todas as queries a serem feitas na base de dados.
3. **Database** — a classe que servirá para conectarmos à base de dados.

Vamos então começar pelo nosso modelo:

```java title="Tarefa.java"
package io.github.rosariopfernandes.aac;

import android.arch.persistence.room.Entity;
import android.arch.persistence.room.PrimaryKey;

/**
 * Created by rosariopfernandes on 6/9/17.
 */

@Entity
public class Tarefa {

    @PrimaryKey(autoGenerate = true)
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

Você deve ter reparado que a única coisa nova aqui são as anotações:

- Entity indica que a classe será uma tabela SQL.
- PrimaryKey indica que a variável id será a chave primária da nossa base de dados e activamos o autoGenerate para que o id seja gerado automaticamente.

Então agora vamos criar a interface que irá fazer o CRUD - o nosso DAO:

```java title="TarefaDAO.java"
import android.arch.lifecycle.LiveData;
import android.arch.persistence.room.Dao;
import android.arch.persistence.room.Delete;
import android.arch.persistence.room.Insert;
import android.arch.persistence.room.Query;
import android.arch.persistence.room.Update;

import java.util.ArrayList;

/**
 * Created by rosariopfernandes on 6/15/17.
 */
@Dao
public interface TarefaDAO {

    @Insert
    void criarTarefa(Tarefa tarefa);

    @Query("SELECT * FROM Tarefa")
    LiveData<ArrayList<Tarefa>> lerTarefas();

    @Query("SELECT * FROM Tarefa WHERE id = :id")
    Tarefa lerTarefaPeloId(int id);

    @Update
    void actualizarTarefa(Tarefa tarefa);

    @Delete
    void eliminarTarefa(Tarefa tarefa);
}
```

E mais uma vez olhamos para as anotações:

- Dao indica que a nossa classe irá aceder à base de dados.
- Creio que Insert, Update e Delete estão claros: indicam que são métodos de inserção, actualização e remoção respectivamente.
- Query indicamos a query que será executada através de uma String.

Em seguida criamos uma classe que herda de RoomDatabase:

```java title="BaseDados.java"
package io.github.rosariopfernandes.aac;

import android.arch.persistence.room.Database;
import android.arch.persistence.room.Room;
import android.arch.persistence.room.RoomDatabase;
import android.content.Context;

/**
 * Created by rosariopfernandes on 6/15/17.
 */

@Database(entities = {Tarefa.class}, version = 1)
public abstract class BaseDados extends RoomDatabase {

    private static BaseDados INSTANCE;

    public static BaseDados getDatabase(Context context) {
        if (INSTANCE == null) {
            INSTANCE =
                    Room.databaseBuilder(context.getApplicationContext(),
                            BaseDados.class,
                            "arch_components_db")
                            .build();
        }
        return INSTANCE;
    }

    public abstract TarefaDAO tarefaDao();

}
```

Por fim, para aceder aos métodos do CRUD basta criar uma variável da classe BaseDados, aceder à TarefaDAO e chamar o método:

```
BaseDados db = new BaseDados.getDatabase(this);
db.tarefaDao().criarTarefa(tarefa);
```

Pronto. Agora você tem uma base de dados local que reage de forma correcta às mudanças do ciclo de vida.

E este é o último artigo da série ***Android Architecture Components***. Espero que tenha gostado e que ela tenha sido útil para você :)

O código-fonte completo da aplicação de Gestão de Tarefas pode ser encontrado [neste repositório](https://github.com/rosariopfernandes/AndroidArchitectureComponents).

> **[rosariopfernandes/AndroidArchitectureComponents](https://github.com/rosariopfernandes/AndroidArchitectureComponents)**
> *AndroidArchitectureComponents - Utilizado para demonstrar a utilização dos Android Architecture Components (Lifecycle…*

---

Se você tem alguma dúvida ou sugestão, não hesite em me contactar pelo email [rosariofernandes51@gmail.com](mailto:rosariofernandes51@gmail.com) ou pelo [Telegram](https://telegram.me/rosariopfernandes). Ficarei feliz por conversar com você. 🙂

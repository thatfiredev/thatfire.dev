---
title: 'Apresentando o fireXtensions'
description: 'Mudando a forma como você utiliza o Firebase no Android'
pubDate: 'Sep 05 2018'
heroImage: '/images/medium/1_sZ9hPBXaot4xmaZr1NYYTg.png'
translationKey: 'apresentando-o-firextensions'
---

**ATUALIZAÇÃO 29/09/2019: O fireXtensions foi descontinuado a favor das** [**bibliotecas KTX oficiais do Firebase**](https://firebaseopensource.com/projects/firebase/firebase-android-sdk/#kotlin_extensions)**. Obrigado a todos que contribuiram, apoiaram ou utilizaram o fireXtensions.**

18 de Maio de 2017 foi o dia em que a Google anunciou, durante o Google I/O, que [Kotlin](https://developer.android.com/kotlin/) passa a ser (oficialmente) uma linguagem para desenvolvimento de aplicações Android. Isso porque:

> Kotlin is expressive, concise, and powerful.  
> (Kotlin é expressivo, conciso e poderoso)

Essa foi uma das melhores novidades do I/O, pois esta linguagem traz várias funcionalidades que facilitam a vida dos desenvolvedores e de certa forma melhora a produtividade deles. Se você não conhece as funcionalidades da linguagem, recomendo que leia esta série de artigos do [Paulo Enoque](https://medium.com/u/bda34d240011):

1. [Introdução a Kotlin](https://medium.com/kotlin-para-android/introdu%C3%A7%C3%A3o-a-kotlin-51a4355f3bc8)
2. [Sintaxe básica do Kotlin](https://medium.com/kotlin-para-android/sintaxe-b%C3%A1sica-do-kotlin-7548a441f5e5)
3. [Detalhes avançados sobre Kotlin](https://medium.com/kotlin-para-android/detalhes-avan%C3%A7ados-sobre-kotlin-c0a9b0059880)
4. [Kotlin Android Extensions](https://medium.com/kotlin-para-android/kotlin-android-extensions-8abdc33f21ef)

## Kotlin Extensions

Uma funcionalidade que, em particular, chamou a minha atenção foi [Kotlin Extensions](https://kotlinlang.org/docs/reference/extensions.html). Esta funcionalidade permite que você adicione novos métodos à classes que não são suas, sem ter de herdar (o famoso `extends` do java) dessa classe. Por exemplo: eu posso criar um método que verifica se uma `String` contém ponto de exclamação(`!`), algo como:

```kotlin
fun contemPontoExclamacao(umaString: String): Boolean {
    return umaString.contains('!')
}
```

Mas para usar o método, eu tenho de chamar da seguinte forma: `contemPontoExclamacao("Olá Mundo!")`. Isso parece ok, mas imagine se eu tiver de chamar o método em várias classes — teria de declarar o método em todas elas ou declará-lo em uma só classe e definí-lo como estático. Ou até criar uma classe `MinhaString` que herda da classe `String` e implementa o método `contemPontoExclamacao()`. Depois teria de mudar o tipo de dado de todas as Strings do meu programa para que passasse a ser do tipo`MinhaString`.

Utilizando Kotlin Extensions, eu posso fazer com que este método faça parte da classe String:

```
fun String.contemPontoExclamacao(): Boolean{
    return contains('!')
}
```

E então posso chamá-lo em qualquer classe, sempre da mesma forma:

```
"Olá Mundo!".contemPontoExclamacao()
// ou:
val frase = "Olá Mundo"
frase.contemPontoExclamacao()
```

Como você pode ver, Kotlin simplifica o código que temos de escrever. Muitos desenvolvedores (a google inclusive) aproveitaram disso para desenvolver bibliotecas que tornam o desenvolvimento Android mais simples. Falo de bibliotecas como [Android KTX](https://developer.android.com/kotlin/ktx), [Anko](https://github.com/Kotlin/anko), [Nahu](https://github.com/PauloEnoque/Nahu), entre outras.

---

## FireXtensions

Foi inspirado nessas bibliotecas que decidi desenvolver o [**fireXtensions**](https://firebaseopensource.com/projects/rosariopfernandes/firextensions/). fireXtensions é uma biblioteca que vem para simplificar a forma como nós (desenvolvedores) executamos operações no Firebase. Atualmente, a biblioteca suporta a Realtime Database e Cloud Firestore.

**Por exemplo**:  
Para ler utilizadores da Realtime Database com Kotlin, você utilizaria o código:

```kotlin
ref.addValueEventListener(object: ValueEventListener {
    override fun onDataChange(dataSnapshot: DataSnapshot) {
        val utilizadores = ArrayList<Utilizador>()
        for (snapshot in dataSnapshot.children) {
            val utilizador = dataSnapshot.getValue(Utilizador::class.java)
            utilizadores.add(utilizador!!)
        }
        // Mostrar os utilizadores na UI
    }

    override fun onCancelled(error: DatabaseError) {
        // Mostrar o erro
    }
})
```

Com fireXtensions:

```
ref.observeChildren<Utilizador> { utilizadores, error ->
    utilizadores?.let {
        // Mostrar os utilizadores na UI
    }
    error.let {
        // Mostrar o erro
    }
}
```

Fica mais simples, não é?

**Exemplo 2**: Ler dados da cidade “Maputo que está na coleção “cidades” do Firestore:

```
val docRef = db.collection("cidades").document("Maputo")
docRef.get().addOnCompleteListener { task ->
    if (task.isSuccessful()) {
        val cidade = task.result.toObject(Cidade::class.java)
        // Mostrar a cidade
    }
}
```

Com fireXtensions:

```
docRef.getDocument<Cidade>() { cidade, _ ->
    cidade?.let {
        // Mostrar a cidade
    }
}
```

### Como fazer essa magia?

Utilizar o fireXtensions na sua aplicação é muito simples, basta seguir as instruções encontradas no [site](https://firebaseopensource.com/projects/rosariopfernandes/fireXtensions/):

1. Adicionar o maven do jitpack para o `build.gradle` do projecto:

```
allprojects {
        repositories {
            ...
            maven { url 'https://jitpack.io' }
        }
}
```

2. Adicionar a dependência ao `build.gradle` da app. Aqui você tem 2 opções:

- Adicionar as extensions para Realtime Database **e** Cloud Firestore:

```groovy
dependencies {
        implementation 'com.github.rosariopfernandes:fireXtensions:0.3.4'
}
```

- Ou adicionar as extensions só para Realtime Database **ou** só para Cloud Firestore:

```groovy
dependencies {
        // Use apenas uma:
        // Importar só a database
        implementation 'com.github.rosariopfernandes.fireXtensions:database:0.3.4'

        // ou importar só o firestore
        implementation 'com.github.rosariopfernandes.fireXtensions:firestore:0.3.4'
}
```

Conheça todas as extensions oferecidas pela biblioteca nos tutoriais:

- [Realtime Database](https://firebaseopensource.com/projects/rosariopfernandes/firextensions/tutorials/realtime-database.md/);
- [Cloud Firestore](https://firebaseopensource.com/projects/rosariopfernandes/firextensions/tutorials/cloud-firestore.md/).

### Contribuir para a biblioteca

fireXtensions é open source (sob a [MIT License](https://github.com/rosariopfernandes/fireXtensions/blob/master/LICENSE.md)) e você pode contribuir no [GitHub](https://github.com/rosariopfernandes/fireXtensions). [Abra um issue](https://github.com/rosariopfernandes/fireXtensions/issues/new) para sugerir uma alteração, pode ser uma nova funcionalidade ou correção de bugs. Se a sua alteração for aprovada, aí você poderá mandar um Pull Request para fazê-la ou esperar que alguém o faça.

---

Espero que esta biblioteca simplifique a forma como você escreve o seu código Android e que ajude-lhe a melhorar a sua produtividade. 🙂 Caso tenha alguma dúvida ou sugestão, deixe abaixo nos comentários. Se você estiver tentando usar o fireXtensions e teve um problema, [abra um issue](https://github.com/rosariopfernandes/fireXtensions/issues/new) no GitHub explicando o que você fez e qual foi o erro que teve.

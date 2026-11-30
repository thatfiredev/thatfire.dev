---
title: 'Java 8 + Android: Expressões Lambda e Referências de Métodos'
description: 'Junto com o Android N Developer Preview, o Android SDK trouxe algumas novidades na sua forma de compilar código. Agora, você pode o usar no…'
pubDate: 'Aug 28 2016'
heroImage: '/images/medium/1_87mOAhfKWCwdVddSXun4tA.png'
translationKey: 'java-8-android-expressoes-lambda-e-referencias-de-metodos'
---

Junto com o Android N Developer Preview, o Android SDK trouxe algumas novidades na sua forma de compilar código. Agora, você pode o usar no novo [***Jack Compiler***](https://source.android.com/source/jack.html?hl=pt-br). Com o Jack, é possível utilizar algumas das novas funcionalidade do Java 8: Lambda Expressions, Method References, Default and static references, Repeatable Annotations e Stream APIs.

Neste artigo, vamos olhar às funcionalidades que são compatíveis apartir da API9: Lambda Expressions e Method References. As outras funcionalidades só estão disponíveis apartir da API24.

### Como usar o Jack Compiler

Para usar o Jack Compiler, você precisa de estar a usar o [**Android Studio 2.1 (ou superior)**](https://developer.android.com/studio/index.html) e ter o Android Nougat 7.0 SDK.

No seu ficheiro *build.gradle*, coloque as seguintes linhas:

```
android {
  ...
  defaultConfig {
    ...
    jackOptions {
      enabled true
    }
  }
  compileOptions {
    sourceCompatibility JavaVersion.VERSION_1_8
    targetCompatibility JavaVersion.VERSION_1_8
  }
}
```

> **Actualização 25.10.2017:**

> A partir do Android Studio 3.0, o compilador jack foi deprecado. Agora só precisamos de colocar as compileOptions, desde que estejamos a utilizar o Gradle 3.0.0 ou superior.

E pronto. Você já pode usar as funcionalidades do Java 8. Vamos algumas delas em detalhes:

### [Lambda Expressions](https://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html)

Lambda Expressions são uma forma simples de usar interfaces que contêm apenas 1 método. Com Lambda Expressions, podemos alterar o nosso clássico onClickListener:

```java
btnEntrar.setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View view) {
        fazerAlgo();
    }
});
```

para algo como:

```
btnEntrar.setOnClickListener(view -> {
        fazerAlgo();
});
```

Note que o tipo de dado do parametro é opcional. Aqui estamos a utilizar chavetas, mas se o método só tiver uma expressão, podemos retirá-las:

```
btnEntrar.setOnClickListener(view -> fazerAlgo());
```

Muito cool, right?

### [Method References](https://docs.oracle.com/javase/tutorial/java/javaOO/methodreferences.html)

Method References são “primas” das lambda expressions. Ajudam a diminuir o código na hora de chamar métodos. Assim, o nosso onClickListener pode ficar ainda menor:

```
btnEntrar.setOnClickListener(this::fazerAlgo);
```

Existem 3 formas de utilizar as referências de métodos:

```
NomeDaClasse::nomeDoMetodoEstatico //para chamar um método estático
nomeDoObjecto::nomeDoMetodo//para chamar o método de um objecto instanciado
NomeDaClasse::new //para chamar o construtor dessa classe
```

---

Como você pode ver, o Java 8 oferece várias novas funcionalidades para os desenvolvedores Android escreverem código de forma mais productiva.

Tenha em mente que o Jack Compiler ainda não tem suporte para funcionalidades como [**Instant Run**](https://developer.android.com/studio/run/index.html#instant-run) ou [**Data Binding**](https://dariomungoi.wordpress.com/2015/10/15/databinding-library-part-1/).

Se tiver alguma dúvida ou sugestão, deixe um comentário ou mande um email para [rosariofernandes51@gmail.com](mailto:rosariofernandes51@gmail.com).

Até a próxima!

Rosário Pereira Fernandes

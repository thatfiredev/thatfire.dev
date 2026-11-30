---
title: 'Machine Learning — api.ai + Android'
description: 'Embora ter o nosso agente no Facebook e a enviar imagens pode ser bastante útil para lojas e empresas/organizações, talvez você queria desenvolver um assistente pessoal: a sua própria Siri ou Cortana.'
pubDate: 'Mar 16 2017'
heroImage: '/images/medium/1_zlRUcY7jmlrgx91DblgyuQ.png'
translationKey: 'machine-learning-api-ai-android'
---

Embora ter o nosso agente no Facebook e a enviar imagens pode ser bastante útil para lojas e empresas/organizações, talvez você queria desenvolver um assistente pessoal: a sua própria [*Siri*](http://www.apple.com/ios/siri/) ou [*Cortana*](https://support.microsoft.com/en-us/help/17214/windows-10-what-is).

Lembrar que este é o 5º artigo da série Machine Learning. Se você não acompanhou esta série desde o ínicio, aí tem uma oportunidade:

> **[Machine Learning — Entrando no mundo dos assistentes virtuais](/pt/blog/machine-learning-entrando-no-mundo-dos-assistentes-virtuais/)**
> *Aprenda a criar o seu próprio assistente virtual em 4 passos simples.*

Como sempre, para começarmos uma aplicação Android, temos de criar o projecto no Android Studio. Não vou detalhar este passo assumindo que você já sabe fazer isso (caso não, [leia este artigo](https://nerdbegin.wordpress.com/2016/02/03/o-primeiro-projecto-com-android-studio/)).

## Adicionar o api.ai ao projecto Android

### Adicionar as bibliotecas

Depois de criar o nosso projecto, temos que adicionar as bibliotecas do api.ai ao projecto Android. E fazemos isso adicionando dependencias ao gradle, basta colocar as seguintes linhas no ficheiro *build.gradle* (app):

```groovy
compile 'ai.api:libai:1.3.5'
compile 'ai.api:sdk:2.0.2@aar'
compile 'com.android.support:appcompat-v7:23.2.1'
compile 'com.google.code.gson:gson:2.3'
compile 'commons-io:commons-io:2.4'
```

### Adicionar permissões ao Manifest

No seu ficheiro **AndroidManifest.xml** que fica na pasta **app/src/main**, adicione as seguintes permissões (antes da tag *<application>*):

```xml
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.RECORD_AUDIO" />
```

## Criar a Activity

### Desenho da interface do utilizador (xml)

Vamos criar uma interface simples só para que você tenha uma noção de como funciona esta integração. A nossa Activity terá apenas uma TextView e um Button:

```xml title="activity_main.xml"
<?xml version="1.0" encoding="utf-8"?>
<android.support.design.widget.CoordinatorLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:fitsSystemWindows="true"
    tools:context="io.github.rosariopfernandes.meuassistentepessoal.MainActivity">

    <android.support.design.widget.AppBarLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:theme="@style/AppTheme.AppBarOverlay">

        <android.support.v7.widget.Toolbar
            android:id="@+id/toolbar"
            android:layout_width="match_parent"
            android:layout_height="?attr/actionBarSize"
            android:background="?attr/colorPrimary"
            app:popupTheme="@style/AppTheme.PopupOverlay" />

    </android.support.design.widget.AppBarLayout>

    <LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
        xmlns:app="http://schemas.android.com/apk/res-auto"
        xmlns:tools="http://schemas.android.com/tools"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:paddingBottom="@dimen/activity_vertical_margin"
        android:paddingLeft="@dimen/activity_horizontal_margin"
        android:paddingRight="@dimen/activity_horizontal_margin"
        android:paddingTop="@dimen/activity_vertical_margin"
        android:orientation="vertical"
        app:layout_behavior="@string/appbar_scrolling_view_behavior"
        android:gravity="center_horizontal"
        tools:context="io.github.rosariopfernandes.meuassistentepessoal.MainActivity"
        tools:showIn="@layout/activity_main">

        <TextView
            android:id="@+id/textView"
            android:textAppearance="?android:attr/textAppearanceLarge"
            android:layout_marginBottom="24dp"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"/>

        <Button
            android:id="@+id/button"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Iniciar" />
    </LinearLayout>

</android.support.design.widget.CoordinatorLayout>
```

### Conexão com o nosso agente

Vamos começar por permitir que a nossa aplicação receba as respostas do agente. Para isso, temos de ter uma classe que implementa a interface *AIListener*. Podemos implementar esta interface na nossa Activity:

```java
public class MainActivity extends AppCompatActivity implements AIListener {
```

Esta interface tem 6 métodos que você deve obrigatoriamente colocar na Activity:

```
void onResult(AIResponse result){} // é aqui onde você processa o resultado da requisição (a resposta)
void onError(AIError error){} // chamado caso ocorra um erro
void onAudioLevel(float level){} // indica o nível do som quando o usuário está a falar
void onListeningStarted() // quando o microfone é activado
void onListeningCanceled(){} // quando o microfone é cancelado (porque o usuário cancelou ou ocorreu um erro)
void onListeningFinished(){} // quando o microfone é desactivado (porque o usuário terminou de falar)
```

Em seguida, vamos criar duas variáveis e inicializá-las:

```java
public class MainActivity extends AppCompatActivity implements AIListener{
    private AIConfiguration config;
    private AIService service;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        config = new AIConfiguration("CLIENT_ACCESS_TOKEN",
                AIConfiguration.SupportedLanguages.Portuguese,//Altere esta linha de acordo com o idioma que voce escolheu na consola
                AIConfiguration.RecognitionEngine.System);
        service = AIService.getService(this, config);
        service.setListener(this);
    }

}
```

Substitua **CLIENT_ACCESS_TOKEN** pelo access token do seu agente. Para obter este token, basta ir às [definições do agente na consola do api.ai](https://console.api.ai/api-client/#/editAgent/).

![](/images/medium/1_5ldVJL3mmI5R7BO2hrjz_Q.png)

### Enviar requisições

Para a nossa aplicação poder enviar requisições por voz, basta adicionarmos um onClickListener ao nosso botão e chamar o metodo *startListening()*:

```java
button.setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View view) {
        service.startListening();
    }
});
```

### Mostrar a resposta

E depois recebemos respostas e/ou erros da requisição nos métodos onResult e onError:

```java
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

    // Show results in TextView.
    textView.setText("Query:" + result.getResolvedQuery() + //A frase que o utilizador usou
            "\nSpeech: " + result.getFulfillment().getSpeech() + //A resposta
            "\nParameters: " + parameterString); //Os parametros
}

@Override
public void onError(AIError error) {
    textView.setText(error.toString());
}
```

A Activity final fica assim:

```java title="MainActivity.java"
package io.github.rosariopfernandes.meuassistentepessoal;

import android.os.Bundle;
import android.support.v7.app.AppCompatActivity;
import android.support.v7.widget.Toolbar;
import android.view.View;
import android.widget.Button;
import android.widget.TextView;

import com.google.gson.JsonElement;

import java.util.Map;

import ai.api.AIListener;
import ai.api.android.AIConfiguration;
import ai.api.android.AIService;
import ai.api.model.AIError;
import ai.api.model.AIResponse;
import ai.api.model.Result;

public class MainActivity extends AppCompatActivity implements AIListener{
    private AIConfiguration config;
    private AIService service;
    private Button button;
    private TextView textView;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        config = new AIConfiguration("TEU_TOKEN",
                AIConfiguration.SupportedLanguages.Portuguese,//Altere esta linha de acordo com o idioma que voce escolheu na consola
                AIConfiguration.RecognitionEngine.System);
        service = AIService.getService(this, config);
        service.setListener(this);

        Toolbar toolbar = (Toolbar) findViewById(R.id.toolbar);
        setSupportActionBar(toolbar);
        button = (Button) findViewById(R.id.button);
        textView = (TextView) findViewById(R.id.textView);

        button.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                service.startListening();
            }
        });
    }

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

        // Show results in TextView.
        textView.setText("Query:" + result.getResolvedQuery() + //A frase que o utilizador usou
                "\nSpeech: " + result.getFulfillment().getSpeech() + //A resposta
                "\nParameters: " + parameterString); //Os parametros
    }

    @Override
    public void onError(AIError error) {
        textView.setText(error.toString());
    }

    @Override
    public void onAudioLevel(float level) {}

    @Override
    public void onListeningStarted() {
        textView.setText("Escutando...");
    }

    @Override
    public void onListeningCanceled() {

    }

    @Override
    public void onListeningFinished() {
        textView.setText("Carregando...");
    }
}
```

E agora é so executar a aplicação no seu telemóvel ou emulador e você terá uma tela semelhante a esta:

![](/images/medium/1_y5jbMUpB2q9zRNunKSuPRQ.png)

E pronto. Criar uma versão simplificada do [*Google Assistant*](https://assistant.google.com/) é tão simples quanto isto. Você pode obter o projecto inteiro no [GitHub](https://github.com/rosariopfernandes/meuassistentepessoal).

No [próximo artigo](/pt/blog/machine-learning-intents-no-api-ai-parte-2-accoes-e-parametros/) veremos como permitir que a nossa aplicação realize acções de acordo com o Intent utilizado:

> **[Machine Learning — Intents no api.ai (parte 2 — Acções e parametros)](/pt/blog/machine-learning-intents-no-api-ai-parte-2-accoes-e-parametros/)**
> *Ok, eu criei uma aplicação capaz de conversar comigo no Android. Mas eu tenho amigos para isso. Eu preciso de um…*

---

Se você tem alguma dúvida ou sugestão, não hesite em me contactar pelo email [rosariofernandes51@gmail.com](mailto:rosariofernandes51@gmail.com) ou pelo [Telegram](https://telegram.me/rosariopfernandes). Ficarei feliz por conversar com você. :)

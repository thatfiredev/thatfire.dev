---
title: 'Explorando o ML Kit for Firebase — Parte 2'
description: 'Parte 2 — Linguagem Natural e Identificação de Linguagem'
pubDate: 'Feb 01 2019'
heroImage: '/images/medium/1_N-7n22WhRw9ydZrMCCnS6Q.png'
translationKey: 'explorando-o-ml-kit-for-firebase-parte-2'
---

Este artigo faz parte da série Explorando o ML Kit for Firebase:

1. [O novo serviço de Machine Learning do Firebase](/pt/blog/explorando-o-ml-kit-for-firebase/)
2. Linguagem Natural e Identificação de Linguagem

---

No ano passado, a equipa do Firebase anunciou um novo SDK que foi adicionado à plataforma — o [ML Kit](https://firebase.google.com/docs/ml-kit/). O ML Kit é um SDK que permite que desenvolvedores utilizem Machine Learning em aplicativos Android e iOS. Se você ainda não conhece o ML Kit, leia o [primeiro artigo](/pt/blog/explorando-o-ml-kit-for-firebase/) desta série.

Quando foi anunciado, o ML Kit só tinha funcionalidades relacionadas com o ramo [Visão Computacional](https://pt.wikipedia.org/wiki/Vis%C3%A3o_computacional) (Computer Vision). Mas hoje foi adicionada a primeira funcionalidade do ramo [Processamento de Linguagem Natural](https://pt.wikipedia.org/wiki/Processamento_de_linguagem_natural) (Natural Language Processing) — a chamada identificação de linguagem (Language Identification).

Assim, o ML Kit conta agora com 2 pacotes: o **ML Vision** (sobre o qual falei no [artigo anterior](/pt/blog/explorando-o-ml-kit-for-firebase/)) e o **Natural Language** (o tema deste artigo).

## Natural Language

Enquanto que o ML Vision aplica conceitos de Machine Learning em imagens, o pacote Natural Language usa ML no processamento de texto.  
Atualmente a única funcionalidade inclusa neste pacote é a [**Identificação de Linguagem**](https://firebase.google.com/docs/ml-kit/identify-languages), só está disponível para Android ou iOS e só é possível utilizá-la **on-device**, pois ainda não tem uma versão **cloud**.

Para ter o Natural Language na sua app, você só tem de:

1. [Adicionar o Firebase ao projecto](/pt/blog/explorando-o-ml-kit-for-firebase/);
2. Adicionar a dependência do Natural Language no ficheiro build.gradle:

```groovy
implementation 'com.google.firebase:firebase-ml-natural-language:18.1.1'
```

### Identificação de linguagem

Como o nome sugere, esta funcionalidade analisa um texto e identifica em que linguagem/idioma esse texto está escrito.

Para utilizar esta funcionalidade, você tem de adicionar a sua dependência no build.gradle:

```groovy
implementation 'com.google.firebase:firebase-ml-natural-language-language-id-model:18.0.2'
```

E na sua Activity/Fragment crie um objecto do tipo `FirebaseLanguageIdentification` :

```
val identification = FirebaseNaturalLanguage.getInstance().languageIdentification
```

Esta funcionalidade pode ser usada de 2 maneiras:

1. **Identificar a linguagem mais provável**  
   É como clicar no botão “Estou com sorte” (I’m feeling lucky) do Google Search. Será mostrada a linguagem com maior probabilidade.  
   Basta utilizar o método:

```kotlin
private fun identificarLinguagemMaisProvavel(texto: String) {
identification.identifyLanguage(texto)
        .addOnSuccessListener { linguagem ->
            if (linguagem == "und") {
                // Linguagem desconhecida
            } else {
                // Mostrar a linguagem na UI
            }
        }
        .addOnFailureListener { e ->
            // Ocorreu um erro
        }
}
```

Por padrão, o SDK irá mostrar a linguagem mais provável que tenha confidência maior do que 0,5 . Mas se você quiser especificar o número mínimo de confidência, você pode criar um objecto `FirebaseLanguageIdentificationOptions` e passar para o identificador:

```
val options = FirebaseLanguageIdentificationOptions.Builder()
    .setConfidenceThreshold(0.5f)
    .build()

val identification = FirebaseNaturalLanguage.getInstance()
    .getLanguageIdentification(options)
```

2. **Identificar todas linguagens possíveis:**  
Para ver todas as possibilidades, é só utilizar o método:

```kotlin
private fun identificarLinguagensPossiveis(texto: String) {
    identification.identifyPossibleLanguages(texto)
        .addOnSuccessListener { linguagens ->
            var output = ""
            for (linguagem in linguagens) {
                output += linguagem.languageCode + " (${linguagem.confidence})\n"
            }
            // Mostrar o output na UI
        }
        .addOnFailureListener { e ->
            // Ocorreu um erro
        }
}
```

Por padrão, serão mostradas todas linguagens com confidência maior do que 0,01. Mas se você quiser especificar o número mínimo de confidência, crie um objeto `FirebaseLanguageIdentificationOptions` como mostrado no método 1 (linguagem mais provável).

Note que a String retornada pelo SDK é o [código BCP-47 da linguagem](https://en.wikipedia.org/wiki/IETF_language_tag). Você pode encontrar a lista de todas as linguagens suportadas [aqui](https://firebase.google.com/docs/ml-kit/langid-support).

Veja o código completo da Activity aqui:

```java title="MainActivity.java"
import android.os.Bundle
import android.support.v7.app.AppCompatActivity
import android.util.Log
import com.google.firebase.ml.naturallanguage.FirebaseNaturalLanguage
import com.google.firebase.ml.naturallanguage.languageid.FirebaseLanguageIdentificationOptions
import kotlinx.android.synthetic.main.activity_main.*
import kotlinx.android.synthetic.main.content_main.*

class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        setSupportActionBar(toolbar)

        btnSingleLanguage.setOnClickListener { _ ->
            val text: String? =  tilInput.editText?.text.toString()
            text?.let {
                identifyMostLikelyLanguage(it)
            }
        }

        btnMultipleLanguages.setOnClickListener { _ ->
            val text: String? =  tilInput.editText?.text.toString()
            text?.let {
                identifyPossibleLanguages(text)
            }
        }
    }

    private fun identifyMostLikelyLanguage(text: String) {
        val options = FirebaseLanguageIdentificationOptions.Builder()
            .setConfidenceThreshold(0.3f)
            .build()

        val identification = FirebaseNaturalLanguage.getInstance()
            .getLanguageIdentification(options)

        identification.identifyLanguage(text)
            .addOnSuccessListener { language ->
                if (language == "und") {
                    tvOutput.text = getString(R.string.hint_output_und)
                } else {
                    tvOutput.text = getString(R.string.hint_output, language)
                }
            }
            .addOnFailureListener { e ->
                Log.e("MainActivity", "Language Indentification error", e)
                tvOutput.text = e.message
            }
    }

    private fun identifyPossibleLanguages(text: String) {
        val identification = FirebaseNaturalLanguage.getInstance().languageIdentification
        identification.identifyPossibleLanguages(text)
            .addOnSuccessListener { languages ->
                var output = ""
                for (language in languages) {
                    output += language.languageCode + " (${language.confidence})\n"
                }
                tvOutput.text = output
            }
            .addOnFailureListener { e ->
                Log.e("MainActivity", "Language Indentification error", e)
                tvOutput.text = e.message
            }
    }

}
```

Identificar linguagens no Android com o Firebase é tão simples quanto isso. Esta funcionalidade pode não parecer útil, mas é sim em alguns casos de uso. Por exemplo: se você tiver criado uma aplicação que é uma espécie de um blog, você pode usar a identificação de linguagens para analisar os blog posts que cada utilizador lê. Se você souber que um certo utilizador lê muitos posts em chinês, talvez seja uma boa ideia recomendar-lhe mais posts em chinês.

Pude notar que diferentemente do pacote ML Vision, o SDK do Natural Language não ocupa tanto espaço assim. Quando testei o ML Vision pela primeira vez, o APK gerado tinha aproximadamente 15Mb. Enquanto usando o Natural Language, o APK tem aproximadamente 5Mb. Acho que é uma diferença compreensível, pois o SDK do ML Vision certamente usa modelos mais complexos e provavelmente leva consigo algumas imagens usadas para o treinamento destes modelos.

Vale lembrar que esta é só a primeira funcionalidade que o Firebase traz para o pacote Natural Language. É provável que ao longo do tempo sejam adicionadas mais funcionalidades para este pacote, afinal de contas vem aí o [Cloud Next 19](https://cloud.withgoogle.com/next18/) e o [Google I/O 2019](https://events.google.com/io/) — dois eventos anuais onde a Google tradicionalmente anuncia novas funcionalidades do Firebase. Irei atualizar este artigo sempre que houverem novidades neste pacote, então continue me seguindo para não perdê-las.

---

Caso tenha alguma dúvida ou sugestão, deixe abaixo nos comentários. Se você estiver tentando usar o ML Kit e teve um problema, [coloque ele no StackOverflow](https://pt.stackoverflow.com/questions/ask?tags=firebase), explicando o que você fez e qual foi o erro que teve. De certeza que você obterá ajuda de mim ou de alguém da comunidade. 🙂

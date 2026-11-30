---
title: '12 Dicas para escrever um artigo técnico'
description: 'Tudo que eu aprendi desde o meu primeiro artigo'
pubDate: 'Jan 31 2018'
heroImage: '/images/medium/1_v0Fih4B_mqiXi5Ng6Hn7WQ.jpeg'
translationKey: '12-dicas-para-escrever-um-artigo-tecnico'
---

*Photo by [Glenn Carstens-Peters](https://unsplash.com/photos/npxXWgQ33ZQ?utm_source=unsplash&utm_medium=referral&utm_content=creditCopyText) on [Unsplash](https://unsplash.com/search/photos/write?utm_source=unsplash&utm_medium=referral&utm_content=creditCopyText)*

Passam-se mais de 2 anos desde que escrevi o meu [primeiro artigo técnico](https://palhotaandroid.wordpress.com/2015/12/08/criar-uma-aplicacao-android/), inspirado pelo [Dario Mungoi](https://medium.com/u/9d9c86920a50) , e durante estes 2 anos tenho sempre recebido feedback (a maioria positivo) acerca dos artigos que escrevo.

Fico orgulhoso de ver que, recentemente, mais desenvolvedores moçambicanos estão também a escrever artigos técnicos que beneficiam a nossa comunidade. 🙂  
E é por isso que decidi escrever este artigo para partilhar um pouco da experiência que obtive a escrever artigos para desenvolvedores.

> Algumas das dicas que vou deixar aqui estão ligadas ao [Medium,](https://medium.com/u/504c7870fdb6) por ser a plataforma que utilizo há mais tempo para escrever e publicar os meus artigos, mas outras plataformas não devem ser muito diferentes.

### Mas porquê escrever artigos técnicos?

Partilhar conhecimento pode ajudar muitos iniciantes que têm vontade de aprender uma determinada tecnologia. Além disso, você cria uma reputação para si mesmo. Quem lê os seus artigos fica com uma noção de quais habilidades você tem e quais tecnologias domina.

## Antes de escrever

Vamos começar por observar 2 aspetos antes de por os dedos no teclado.

### 1. Escolha um tema relevante

Antes de começar a escrever um artigo é necessário, claro, saber qual será o tema abordado no artigo. Mas existem 2 coisas que influenciam na escolha do tema:

- **importância do tema** — Este tema é importante? Irá beneficiar a alguém? É importante escolher um tema da actualidade, pois acho muito difícil que alguém leia um artigo que explica como fazer o “Hello World” com COBOL em pleno 2018.

![](/images/medium/1_lXUx8uDhzJZPZvliGGNvjQ.png)

- **domínio do autor no tema escolhido** — é importante que você entenda bem o tema que vai escrever. Não se esqueça que o seu artigo será publicado na Internet (uma rede com mais de 3 bilhões de pessoas) e que uma boa parte dos seus leitores irão lhe contactar com possíveis dúvidas. Você terá de dar o seu melhor para responder as questões deles.

Neste artigo vou, por várias vezes, referenciar o meu primeiro artigo no Medium: [Drive API for Android — criar um ficheiro no Drive](/pt/blog/drive-api-for-android-criar-um-ficheiro-no-drive/) por ser o único artigo do qual nunca recebi nenhum feedback. Creio que uma das razões de não haver feedback é o tema escolhido, pois poucas pessoas desenvolvem aplicações que conectam-se ao Google Drive (e quem desenvolve usa a nova Drive API, que é bem mais simples). Ou seja: má escolha do tema.

### 2. Não reescreva o que já existe

Tenho alguns artigos onde o que fiz foi apenas reescrever/traduzir um outro artigo ou a documentação de uma ferramenta. Apesar de isso ajudar os leitores que não entendem inglês, não traz grande impacto para os que percebem a língua inglesa.

Fale sobre a sua experiência com ferramentas recém-lançadas. Conte qual foi aquela [“*magaiva*”](http://recebiporemail.com.br/2009/08/quem-e-magaiver-macgyver.html) que você utilizou para chegar ao resultado desejado. Explique como utilizar aquela classe que não consta na documentação oficial da ferramenta (é raro, mas acontece).

Olhando para o [meu artigo do Drive](/pt/blog/drive-api-for-android-criar-um-ficheiro-no-drive/) você notará que não é muito diferente da [documentação oficial](https://developers.google.com/drive/android/get-started). Porque que alguém irá ler esse artigo ao invés de ler a documentação?!

## Na hora de escrever

Já sabemos o que escrever, então vamos escrever aquele artigo que merece o “[Prêmio Camões](https://pt.wikipedia.org/wiki/Pr%C3%A9mio_Cam%C3%B5es) da Informática”.

### 3. Estrutura

![](/images/medium/1_1MqzbFKK4JyYVekBQooNxg.png)

É sempre bom seguir as regras de escrita de artigos científicos. Comece o seu artigo com uma **Introdução**, faça um **Desenvolvimento** do assunto e termine com uma breve **Conclusão**.

- Introdução — convença ao leitor a ler o artigo até ao fim. Explique o que será abordado no artigo; o que lhe levou a escrever o artigo e todos os antecedentes.
- Desenvolvimento — dê tudo que tiver para dar. 😉
- Conclusão — explique ao leitor o que você tentou passar a ele. Indique quais os próximos passos a seguir para aprender mais.

### 4. KISS (Keep it Short & Simple)

O Medium tem uma funcionalidade que mostra quanto tempo em média um utilizador levaria para ler um artigo. Se você olhar para os artigos que eu já publiquei verá que a maioria deles não levam mais de 5 minutos. Eu procuro deixar o artigo mais simples e curto possível porque, pessoalmente, não gosto de ler artigos longos (e tenho visto muitos assim aqui no Medium).  
Se o conteúdo que você quer publicar é muito longo, você pode dividir em 2 ou mais artigos. Assim, quando o leitor termina um artigo ele já consegue decidir se quer continuar até ao fim ou não.

Quando falo de simplicidade não me refiro apenas ao tamanho do artigo, mas também à linguagem utilizada. Procure explicar tudo de forma simples e detalhada para não deixar muitas dúvidas. Se necessário, utilize esquemas e imagens para ilustrar o que você está a tentar explicar.  
Imagens e GIFs engraçados também cativam o leitor, mas evite usar demais estes conteúdos.

### 5. Código-fonte no artigo

Quando escrevemos artigos sobre programação, é sempre bom mostrar exemplos práticos do uso da ferramenta a ser falada. O Medium tem uma opção para formatar código:

```
exemplo(){
de.um();
código}
```

Mas o ponto negativo desta formatação é que ela não destaca palavras reservadas, não diferencia variáveis de valores, enfim, não faz mais do que mudar a fonte e a cor de fundo para mostrar que é um código. Isto faz com que por vezes seja difícil de ler o código todo ([meu artigo do Drive](/pt/blog/drive-api-for-android-criar-um-ficheiro-no-drive/) é um exemplo disso).

Por isso, quando o meu código tem mais de 5 linhas eu colo ele no [Gist](http://gist.github.com/), pego o link, e venho colar aqui no Medium. O Medium integra o Gist no artigo de uma forma bonita e fácil de ler.

### 6. Adicione links

Sempre que você menciona um outro artigo, um site, uma aplicação ou qualquer conceito que você não vai explicar ao longo do artigo, é sempre bom adicionar um hyperlink nessa palavra para que o leitor tenha a oportunidade de ir ao artigo/site e entender de que se trata.

## Antes de publicar

Pronto. O artigo já está escrito. Mas será que já está pronto para ser publicado?

![](/images/medium/1_NuiOWzBSewCkpnKt60VqvQ.png)

### 7. Torne o artigo atractivo

Antes de publicar o seu artigo, reveja o título. Se puder, escreva um título que mostre a pessoa que ela precisa de ler esse artigo.

Aqui no Medium, você tem a possibilidade de adicionar um subtítulo e uma imagem de capa ao seu artigo. Use isso ao seu favor. (Mais uma referência ao [meu artigo do Drive](/pt/blog/drive-api-for-android-criar-um-ficheiro-no-drive/) - não tem imagem de capa)

### 8. #RightTagsMatter

Maior parte das plataformas para escrita de artigos permite que você adicione Tags ao seu artigo. É importante que você coloque as tags certas, e maior parte destas plataformas tem um limite de tags. Então comece das tags mais específicas até as mais amplas, por exemplo: Se você escreveu um artigo que mostra como desenvolver um Music Player no Android, coloque as tags nesta ordem: `Android`, `Programação`, `Informática`, `Música`. `Entretenimento`. Assim, se a plataforma for limitada à 3 tags por exemplo, você irá garantir que as mais relevantes estão lá.

### 9. Revisões

Antes de publicar o artigo é importante voltar a ler pelo menos 2 vezes para verificar se está tudo no lugar e para corrigir possíveis erros ortográficos.  
Envie também à alguns amigos ou colegas para fazerem um pequena revisão antes do artigo ser publicado. (Se reparar, alguns dos meus artigos têm uma pequena nota de agradecimento no fim)

## Depois de publicar

Já clicamos no botão de publicar. E agora?

### 10. Partilhe

![](/images/medium/1_L5xWeKqtuCLCyA5O9tVLOg.png)

Não fique a espera que as pessoas encontrem o seu artigo por acaso na Internet. Partilhe o link: com colegas/amigos à quem o artigo possa interessar; nas redes sociais; em grupos de tecnologia. Fale sobre ele em conversa com outros fanáticos por tecnologia, em eventos e conferências relacionados à tecnologia. O seu artigo pode ajudar muito à essas pessoas.

Se você segue alguma [publicação no Medium](https://medium.com/me/publications) que tem a ver com o tema que você escreveu, procure um dos editores dessa publicação e peça para adicionar o seu artigo à publicação. Os leitores que seguem a publicação, provavelmente, passarão a ser seus leitores.

### 11. Qualidade e não quantidade

Não espere que o seu artigo tenha milhares de visualizações e leituras. Esses factores não indicam que o seu artigo é bom. Ao invés disso, espere por feedback. Feedback positivo mostra quão bom o artigo é. Procure saber se o seu artigo ajudou alguém, o que eles conseguiram alcançar com base no artigo.

### 12. Receba bem qualquer tipo de feedback

Depois de publicar o artigo surgirão sempre dúvidas, sugestões e críticas. Receba bem todas elas, mesmo que sejam negativas ou desrespeitosas. Esteja aberto para receber feedback negativo e responda à eles com respeito e seriedade, mesmo que sejam mal educados ou ofensivos.  
Deixe o seu email e/ou contacto de redes sociais no fim do artigo para que as pessoas tenham alternativas para lhe contactar para esclarecimento de dúvidas.

---

Se tiver seguido estas 12 dicas, você terá um bom artigo técnico. Agora o desafio é repetir isto mais vezes e escrever vários artigos.  
Não esqueça de partilhar o seu artigo comigo no [Twitter](https://twitter.com/_rpfernandes) ou no [Telegram](http://telegram.me/rosariopfernandes)! 😉

Se você também escreve artigos técnicos há algum tempo e tem uma dica que eu deixei de mencionar aqui, deixe-a nos comentários.

---

Se você tem alguma dúvida ou sugestão, não hesite em me contactar pelo email [rosariofernandes51@gmail.com](mailto:rosariofernandes51@gmail.com) ou pelo [Telegram](https://telegram.me/rosariopfernandes). Ficarei feliz por conversar com você. :)

---
title: 'Machine Learning — Intents no api.ai (parte 1)'
description: 'Depois de integrarmos o nosso agente com o Facebook Messenger, vejamos outras formas de dar respostas aos utilizadores.'
pubDate: 'Mar 09 2017'
heroImage: '/images/medium/1_P9fogFeO3KumEO2CzGH9ow.png'
translationKey: 'machine-learning-intents-no-api-ai-parte-1'
---

Depois de integrarmos o nosso agente com o Facebook Messenger no [artigo anterior](/pt/blog/machine-learning-api-ai-facebook-messenger/), está na hora de vermos outras formas de dar respostas aos utilizadores. E para fazer isso, utilizamos os Intents.

Acredito que o conceito de Intents não é novo pois foi introduzido no primeiro artigo, onde criamos um Intent para testar o nosso agente. Se você não leu esse artigo, aí vai:

> **[Machine Learning — Entrando no mundo dos assistentes virtuais](/pt/blog/machine-learning-entrando-no-mundo-dos-assistentes-virtuais/)**
> *Aprenda a criar o seu próprio assistente virtual em 4 passos simples.*

---

Vamos então ao assunto — comecemos por analisar cada um dos campos necessários para criar um Intent no api.ai.

Lembre-se que quando criamos o nosso primeiro Intent, preenchemos 3 campos: *nome do Intent*, *User says* e *Response.* Os dois primeiros são bem simples e já foram explicados nos artigos anteriores, por isso, neste artigo vamos aprender mais sobre o último.

## Response

Como você provavelmente já sabe, o campo response permite definirmos a resposta que o nosso agente dará quando o Intent for chamado. Esta resposta não precisa de ser apenas uma; o api.ai permite definir até 10 respostas sequenciais.

Até agora só conhecemos a resposta em texto, mas o nosso bot também pode responder de outras formas:

### Imagem

Se você estiver a desenvolver um bot capaz de funcionar em redes sociais (Facebook Messenger, Kik, Slack ou Telegram), é provável que você queira que o seu bot seja capaz de enviar imagens aos utilizadores. E é exactamente para isso que existe a *Image Response.*

Para adicionar uma Image Response, basta:

1. Fazer upload da imagem para algum serviço de hospedagem de imagens (se você não conhece nenhum, experiment o [imgur](http://imgur.com) ou [imgbb](http://imgbb.com)) para que a imagem esteja disponível através de um url.
2. Clicar em *Add Message Content*;
3. Escolher *Image*;
4. Você verá um novo campo chamado *Image*. Coloque o URL da imagem que você fez upload.

![Coloque aqui o url da imagem](/images/medium/1_5jwd1J8WD2fJgCk7Pkf7fQ.png)
*Coloque aqui o url da imagem*

Note que as redes sociais têm certas limitações para imagens:

- Facebook Messenger: só suporta jpg, png e gif (incluindo os animados);
- Kik: só jpg e a imagem não deve exceder 1Mb;
- Slack: só suporta jpg, png, bmp e gif;
- Telegram: basta não exceder 5Mb.

### Resposta rápida

As respostas rápidas (quick replies) oferecem-nos a possibilidade de “prevermos” a resposta do utilizador. Damos algumas opções/sugestões (no máximo 10) ao utilizador de como responder. Quando ele clica numa dessas opções, o texto dessa opção é enviado ao agente como se fosse uma requisição do utilizador.

Nas redes sociais, estas opções são mostradas como botões para facilitar a interação entre o utilizador e o agente.

![Exemplos das respostas rápidas no Facebook Messenger](/images/medium/1_Z6KOEqfY_JV7Jrl5H5ewWw.png)
*Exemplos das respostas rápidas no Facebook Messenger*

Note que pelo facto de serem apresentados em botões, cada opção da resposta rápida não pode ter mais de 20 caracerteres.

### Card

Com as cartas (cards), podemos permitir que o bot dê uma resposta mais completa em relação às responses anteriores.

As cartas possuem 4 elementos:

- Imagem;
- Título;
- Subtítulo;
- Botões interactivos.

![Exemplo de uma carta no Facebook Messenger](/images/medium/1_0I-dV4wy23qb1kv815TTaA.png)
*Exemplo de uma carta no Facebook Messenger*

E por agora é tudo. Espero que os novos tipos de respostas apresentados aqui ajudem a melhorar a experiência do utilizador do seu bot.

Saiba como integrar o agente numa aplicação Android, no [artigo a seguir](/pt/blog/machine-learning-api-ai-android/):

> **[Machine Learning — api.ai + Android](/pt/blog/machine-learning-api-ai-android/)**

---

Se você tem alguma dúvida ou sugestão, não hesite em me contactar pelo email [rosariofernandes51@gmail.com](mailto:rosariofernandes51@gmail.com) ou pelo [Telegram](https://telegram.me/rosariopfernandes). Ficarei feliz por conversar com você. :)

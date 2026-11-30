---
title: 'Machine Learning — api.ai + Facebook Messenger'
description: 'Algumas aplicações de chat como o Fb Messenger permitem a utilização de bots. Neste artigo, vamos integrar o nosso api.ai bot com esta app.'
pubDate: 'Mar 02 2017'
heroImage: '/images/medium/1_-stpnq_Kav33zXZ6cfJJKA.png'
translationKey: 'machine-learning-api-ai-facebook-messenger'
---

> -Estou a criar um assistente virtual para a minha loja de doces!

> -Sério? Posso ver?

> -Espera, tenho de entrar no website, aceder à consola e fazer o login para te mostrar.

Já lá foram 2 artigos sobre a criação de assistentes virtuais com a plataforma api.ai e à esta altura, você deve estar ancioso para mostrar aos seus amigos, colegas e/ou familiares o fantástico “Robô” que está a construir. Mostrar a consola do api.ai não parece-me uma boa ideia. Que tal mostrar o nosso agente em uma plataforma que maior parte dos internautas já conhece e está familiarizado? Numa aplicação de conversas.

Se você não leu nenhum dos 2 artigos de que falo, aí estão:

> **[Machine Learning — Entrando no mundo dos assistentes virtuais](/pt/blog/machine-learning-entrando-no-mundo-dos-assistentes-virtuais/)**
> *Aprenda a criar o seu próprio assistente virtual em 4 passos simples.*

> **[Machine Learning — Entities no api.ai](/pt/blog/machine-learning-entities-no-api-ai/)**
> *Depois da introdução à plataforma api.ai, está na hora de “mergulharmos” em alguns dos seus conceitos principais …*

Voltando ao assunto: sim, algumas aplicações de *chat* como o Facebook Messenger, Kik, Slack e Telegram permitem a utilização de bots. Neste artigo, vamos integrar o nosso agente com o Facebook, por ser a rede social mais utilizada e popular.

## Criar uma Facebook app e a sua página

- Vá para a [consola de desenvolvedores do Facebook](https://developers.facebook.com/) e no menu “*My Apps*” clique em “*Add a new App*”;

![](/images/medium/1_VX10wx-vICyPeUpp2J4bNg.png)

- Escreva o nome da aplicação, introduza o seu email, escolha uma categoria e clique em “*Create App ID*”;

![](/images/medium/1_NeOJ4u-dJcb8MrwcRmtnQg.png)

- Quando a app for criada, você será redirecionado para a aba “*Product Setup*”. Clique no botão “*Get Started*” da secção “*Messenger*”;

![](/images/medium/1_wENVv1hfnpbLnGwD6FqCPQ.png)

- Vá para a secção “*Token generation*” e selecione a página do bot. Se você ainda não tem uma página para o bot, clique em “*Create a new page*”;

![](/images/medium/1_FnajKsckKvgvZkdYz0eDXQ.png)

- Depois de você selecionar a página, será gerado um Token. Copie esse token.

## Integrar o nosso agente com a Facebook app

- Na plataforma api.ai, vá para a aba “*Integrations*” e active “*Facebook Messenger*”;

![](/images/medium/1_lN9XtgLNfUjEsp5OLD-Rog.png)

- Crie um “*Verify Token*” ao seu critério. Pode ser qualquer String. A seguir, cole o Token que copiamos do facebook anteriormente. Clique em “*start*” e copie o “*CallBack URL*”;

![](/images/medium/1_t9B2-cxz2K14mkZdF5TMJA.png)

- Volte para consola do facebook e clique em “*setup webhooks*”;

![](/images/medium/1_pixEBZUL1Iq7jdYs-P8c2g.png)

- No formulário que aparece, cole o *Callback URL* que copiamos no passo 2 e introduza o *Verify Token;*

![](/images/medium/1_dvTAo2dYsYZHX5kPVBn-SQ.png)

- Selecione os campos “*messages*” e “*messaging_postbacks*” e finalmente clique em “*Verify and save*”.

E Pronto. Agora você pode testar o seu agente no Facebook Messenger. Basta ir à página e clicar na opção de enviar uma mensagem. Experimente encomendar pastéis de nata. ;)

No [próximo artigo](/pt/blog/machine-learning-intents-no-api-ai-parte-1/) vemos como fazer o bot responder de outras formas (com imagens, por exemplo):

> **[Machine Learning — Intents no api.ai (parte 1)](/pt/blog/machine-learning-intents-no-api-ai-parte-1/)**
> *Depois de integrarmos o nosso agente com o Facebook Messenger, vejamos outras formas de dar respostas aos utilizadores.*

---

Se você tem alguma dúvida ou sugestão, não hesite em me contactar pelo email [rosariofernandes51@gmail.com](mailto:rosariofernandes51@gmail.com) ou pelo [Telegram](https://telegram.me/rosariopfernandes). Ficarei feliz por conversar com você. :)

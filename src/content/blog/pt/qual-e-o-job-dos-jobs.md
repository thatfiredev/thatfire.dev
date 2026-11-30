---
title: 'Qual é o job dos Jobs?'
description: 'Descubra para quê servem os Jobs no Android e como utilizá-los'
pubDate: 'Oct 31 2017'
heroImage: '/images/medium/1_KjBlveYFmLDZkPF7gLm41Q.png'
translationKey: 'qual-e-o-job-dos-jobs'
---

*“El Bob de Bobs?”*

**Este artigo é parte da série “O job dos Jobs”:**

1. [Qual é o job dos Jobs?](/pt/blog/qual-e-o-job-dos-jobs/)
2. [O job dos Jobs — JobServices](/pt/blog/o-job-dos-jobs-jobservices/)
3. [O job dos Jobs — Firebase JobDispatcher](/pt/blog/o-job-dos-jobs-firebase-jobdispatcher/)

---

Todo programador que desenvolve aplicações para a plataforma Android provavelmente já precisou de executar tarefas em segundo plano (no background) e para fazer isso a primeira opção que encontrou foi, provavelmente, Services. Nas primeiras versões do Android os Services davam conta do recado, mas com o passar do tempo surgiram algumas necessidades (que o service pode resolver, mas fazendo mais trabalho) e algumas actualizações foram feitas.

Tenho em mente 2 limitações que os Services apresentam:

1. Vamos supor que pretendemos que a nossa aplicação realize um backup através do carregamento (upload) de um arquivo com mais de 10Mb. E a app tem de:

- Repetir o backup todos dias;
- Fazer backup só quando houver Wi-fi;
- Fazer só quando o dispositivo estiver a carregar (para poupar bateria);
- Tentar novamente, mais tarde, se o backup falhar por algum motivo.

**Como fazer isso?**  
Bom, a forma mais primordial é utilizar os Background Services: criar um Service que é executado de 24h em 24h; quando ele for executado verificar o Wi-fi e o estado da bateria; se estes não estiverem em condições calcular quando voltar a executar o service. E já deu para notar que isso é complicado e complexo.

2. Com o lançamento do Android Oreo, os Background Services foram extintos (falei sobre isto [no artigo anterior](/pt/blog/android-oreo-os-poderes-e-as-limitacoes-do-novo-heroi/)). Agora as aplicações só podem executar tarefas utilizando Foreground Services (em primeiro plano) ou recorrendo aos Jobs ✨ (em segundo plano). Por isso não há como fugir dos Jobs, eles são o futuro.

## Mas o que são Jobs?

Bom, eu gosto de dizer que os Jobs são como minions que acordam com um alarme, realizam um determinado trabalho e quando terminam voltam para a cama e dormem até que voltem a ser chamados. Diferente dos Services, os jobs não estão sempre a ser executados no Background e isto reduz o uso de memória e bateria dos nossos dispositivos Android.

## JobScheduler

Os Jobs foram introduzidos com o Android Lollipop (API 21) com a classe [JobScheduler](https://developer.android.com/reference/android/app/job/JobScheduler.html). Com esta classe basta instanciar o JobScheduler com o Contexto, passar uma tag (para identificar unicamente este job) e um [JobService](https://developer.android.com/reference/android/app/job/JobService.html), definir quais as condições necessárias para que o Job seja executado e agendar o Job.

Atenção que o JobService é executado na thread principal (Main Thread) e por isso não podemos executar tarefas complexas nele. Devemos usar o JobService apenas para invocar a execução de uma tarefa noutra Thread (utilizando [AsyncTasks](https://developer.android.com/reference/android/os/AsyncTask.html), por exemplo).

Vamos ver um exemplo do JobScheduler:

```java title="MainActivity.java"
JobScheduler js = (JobScheduler) context.getSystemService(Context.JOB_SCHEDULER_SERVICE);
JobInfo job = new JobInfo.Builder("MyUploadJob", new ComponentName(context,//MyUploadJob é a tag que identifica o job
                                                                   MyJobService.class))  //MyJobService é o nosso JobService
                                  .setRequiredNetworkType(JobInfo.NETWORK_TYPE_UNMETERED) //Só é executado em conexões sem limites com o Wi-fi
                                  .setRequiresCharging(true) //Só é executado quando o dispositivo estiver a carregar
                                  .setMinimumLatency(FIFTEEN_MINUTES) //Especifica o atraso que o Job pode sofrer
                                  .build();
js.schedule(job);
```

Mas por ter sido introduzido no Android Lollipop, o JobScheduler é suportado apenas em dispositivos com API 21 ou superior. Se você estiver a desenvolver para dispositivos com Android inferior ao Lollipop, a solução é utilizar o [Firebase JobDispatcher](https://github.com/firebase/firebase-jobdispatcher-android).

## Firebase JobDispatcher

Firebase JobDispatcher é uma biblioteca para agendar Jobs que serão executados em segundo plano na sua aplicação. Ela permite realizar o mesmo que o JobScheduler em dispositivos Android com API superior a 9, desde que tenham Google Play Services instalado.

O código não é muito diferente do JobScheduler, como podemos ver a seguir:

```java title="MainActivity.java"
FirebaseJobDispatcher dispatcher = new FirebaseJobDispatcher(new GooglePlayDriver(context));

Job myJob = dispatcher.newJobBuilder()
    .setService(MyJobService.class)//MyJobService é o nosso JobService
    .setTag("MyUploadJob")//MyUploadJob é a tag que identifica o job
    .setRecurring(false)//O job só irá executar uma vez
    .setTrigger(Trigger.executionWindow(0, 900)) //O job tem de começar dentro de 15 minutos (900s)
    .setReplaceCurrent(false)// Não sobrepor um job que tenha a mesma tag
    .setConstraints(
        Constraint.ON_UNMETERED_NETWORK,//Só é executado em conexões sem limites com o Wi-fi
        Constraint.DEVICE_CHARGING//Só é executado quando o dispositivo estiver a carregar
    )
    .build();

dispatcher.mustSchedule(myJob);
```

Este artigo foi só para dar uma demonstração de como funcionam os Jobs. No [próximo artigo](/pt/blog/o-job-dos-jobs-jobservices/) vemos mais detalhes de como agendar estes jobs.

> **[O job dos Jobs — JobServices](/pt/blog/o-job-dos-jobs-jobservices/)**
> *Veja como utilizar os JobServices para substituir os Background Services*

---

Se você tem alguma dúvida ou sugestão, não hesite em me contactar pelo email [rosariofernandes51@gmail.com](mailto:rosariofernandes51@gmail.com) ou pelo [Telegram](https://telegram.me/rosariopfernandes). Ficarei feliz por conversar com você. 🙂

---
title: 'O job dos Jobs — JobServices'
description: 'Veja como utilizar os JobServices para substituir os Background Services'
pubDate: 'Jan 10 2018'
heroImage: '/images/medium/1_hSsWSlm1-R6TDrVwEmDmaQ.png'
translationKey: 'o-job-dos-jobs-jobservices'
---

*“Bob Servicios?”*

**Este artigo é parte da série “O job dos Jobs”:**

1. [Qual é o job dos Jobs?](/pt/blog/qual-e-o-job-dos-jobs/)
2. [O job dos Jobs — JobServices](/pt/blog/o-job-dos-jobs-jobservices/)
3. [O job dos Jobs — Firebase JobDispatcher](/pt/blog/o-job-dos-jobs-firebase-jobdispatcher/)

---

Quem leu o primeiro artigo desta série já conhece os Jobs do Android. Se você não conhece, por favor leia [o primeiro artigo](/pt/blog/qual-e-o-job-dos-jobs/) antes de continuar.

Pois bem, agora que estamos familiarizados com os Jobs, vamos então ver como criá-los. Para criar Jobs, tanto no JobScheduler como no Firebase JobDispatcher, é necessário começar por criar um JobService. Por isso, dedico este artigo somente ao JobService.

Como o próprio nome diz, o JobService é basicamente um tipo de Service, e para criá-lo só temos de criar uma classe que estende da classe JobService e implementar 3 métodos:

1. **onStartJob()** — este método é chamado quando está na hora do seu Job ser executado. Se o nosso job for uma tarefa simples, colocamos neste método e retornamos false. Mas se o nosso job for mais complexo e necessitar de realizar funções como aceder à internet, por exemplo, devemos executar a tarefa numa outra thread (através de AsyncTasks por exemplo) e retornar true para indicar ao Android que ainda há algum trabalho a ser executado;  
   Como você já deve ter notado, o boolean que é retornado deste método serve para responder à pergunta: “Ainda há algo a ser executado?”.
2. **onStopJob()** — tal como o nome indica, este método é chamado quando o nosso job é cancelado antes de terminar. O boolean retornado irá responder a pergunta “Tentar novamente?”, indicando se o job foi executado correctamente (retorne *false*) ou não (retorne *true*). Usamos este método para fazer verificações de segurança ou para desfazer alterações caso seja necessário.
3. **jobFinished()** — diferentemente dos métodos acima, o sistema não irá executar este método automaticamente — nós é que devemos o chamar. Chamamos este método depois de terminarmos o nosso job e passamos um boolean a indicar se o job foi executado com (retorne false) ou sem sucesso (retorne true). Se nos esquecermos, a app irá continuar a consumir bateria em segundo plano.

Então a estrutura básica de um JobService seria mais ou menos assim:

```java title="MyJobService.java"
public class MyJobService extends JobService{

    @Override
    public boolean onStartJob(JobParameters job) {
        jobFinished(job,false);
        return false; //Ainda há algo a ser executado?
    }

    @Override
    public boolean onStopJob(JobParameters job) {
        return false;//Tentar novamente?
    }

}
```

Mas vamos ver um exemplo mais concreto de um Job que executa alguns processos em segundo plano e de seguida gera uma notificação:

```java title="NotificationJobService.java"
public class NotificationJobService extends JobService{

    private final String TAG = NotificationJobService.class.getSimpleName();
    private AsyncTask backgroundTask;

    @Override
    public boolean onStartJob(JobParameters job) {
        //Executar todo trabalho no background
        backgroundTask = new AsyncTask()
        {
            @Override
            protected Object doInBackground(Object[] objects){
                //Executar qualquer trabalho que for necessário
                return null;
            }

            @Override
            protected void onPostExecute(Object o)
            {
                notificar("Olha Que Novidade","Já sei utilizar JobServices!")
                jobFinished(job, false);
            }
        };
        mBackgroundTask.execute();
        return true; //Ainda há algo a ser executado?
        //Retornamos true porque o trabalho ainda está sendo executado dentro
        //do AsyncTask.
        //Se fosse uma operação mais simples retornavamos false.
    }

    private void notificar(String title, String text)
    {
        NotificationCompat.Builder notification =
                new NotificationCompat.Builder(getApplicationContext());
        notification.setStyle(new NotificationCompat.BigTextStyle());
        notification.setSmallIcon(R.drawable.icon);
        notification.setContentText(text);
        notification.setContentTitle(title);
        notification.setPriority(NotificationCompat.PRIORITY_MIN);
        notification.setAutoCancel(true);
        Intent update = new Intent(Intent.ACTION_VIEW);
        TaskStackBuilder stackBuilder1 = TaskStackBuilder.create(getApplicationContext());
        stackBuilder1.addNextIntent(update);
        PendingIntent updateIntent = stackBuilder1.getPendingIntent(0,
                PendingIntent.FLAG_UPDATE_CURRENT);
        notification.setContentIntent(updateIntent);
        NotificationManagerCompat.from(getApplicationContext())
                .notify(100, notification.build());
    }

    @Override
    public boolean onStopJob(JobParameters job) {
        return false;//Tentar novamente?
    }

}
```

Para quem tinha um Service na sua aplicação, já deve ter notado que todo o código que antes ficava no *onStart()* do Service (ou *onHandleIntent()* do IntentService) agora fica dentro do método *doInBackground* de um AsyncTask.

Note que eu só criei um AsyncTask simples para servir de exemplo. Você pode criar o AsyncTask como você quiser, ou usar uma outra biblioteca que execute o seu código fora da Main Thread.

E claro, como qualquer outro Service do Android, temos de adicionar o nosso JobService ao AndroidManifest.xml:

```xml
<service
 android:name=”.NotificationJobService”
 android:permission=”android.permission.BIND_JOB_SERVICE”>
 </service>
```

Mas atenção que esta declaração **serve apenas para o** [**JobScheduler**](https://developer.android.com/reference/android/app/job/JobScheduler.html). No [Firebase JobDispatcher](https://github.com/firebase/firebase-jobdispatcher-android), temos de adicionar um intent filter e já não precisamos da permission:

```xml
<service
 android:name=”.NotificationJobService”
 android:exported=”false”>
 <intent-filter>
 <action android:name=”com.firebase.jobdispatcher.ACTION_EXECUTE”/>
 </intent-filter>
 </service>
```

É exactamente sobre o Firebase JobDispatcher que falo no [artigo seguinte](/pt/blog/o-job-dos-jobs-firebase-jobdispatcher/):

> **[O job dos Jobs - Firebase JobDispatcher - Rosário Pereira Fernandes - Medium](/pt/blog/o-job-dos-jobs-firebase-jobdispatcher/)**
> *Como agendar Jobs para dispositivos pré-lollipop. "O job dos Jobs - Firebase JobDispatcher" is published by Rosário…*

---

Se você tem alguma dúvida ou sugestão, não hesite em me contactar pelo email [rosariofernandes51@gmail.com](mailto:rosariofernandes51@gmail.com) ou pelo [Telegram](https://telegram.me/rosariopfernandes). Ficarei feliz por conversar com você. 🙂

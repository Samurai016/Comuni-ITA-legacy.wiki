> ## ⚠️ ATTENZIONE! Aggiornamento importante ⚠️  
> A causa delle [nuove politiche di Heroku](https://devcenter.heroku.com/changelog-items/2461), a partire dal 28 Novembre 2022 **l'API non sarà più disponibile all'attuale URL** [https://comuni-ita.herokuapp.com](https://comuni-ita.herokuapp.com)  
> Sto lavorando per trovare una soluzione alternativa affinchè l'API possa continuare a rimanere online, in ogni caso l'attuale URL verrà dismesso (non farà redirect su nuovi domini) quindi invito chiunque stia utilizzando l'API a tenere in considerazione questa cosa.  
> La repository rimarrà attiva e aggiornata e sarà sempre possibile scaricare liberamente il codice e hostarlo su un proprio server.  
> Ricordo che il progetto è un mio side-project personale, tenuto in vita gratuitamente e che quindi si appoggia solamente a risorse disponibili gratuitamente.  
>  
> Ulteriori aggiornamenti verranno pubblicati nel [README](https://github.com/Samurai016/Comuni-ITA) e [sull'homepage della documentazione](https://comuni-ita.herokuapp.com)  

Tramite questa REST API hai accesso ad una lista di tutti i comuni, le province e le regioni italiane.
I dati sono ottenuti e aggiornamenti da un sistema di aggiornamento semiautomatico che preleva i dati direttamente dagli [archivi ISTAT](https://www.istat.it/it/archivio/6789) e integra le informazioni mancanti interrogando [Wikidata](https://www.wikidata.org/).  \
I dati non ottenuti automaticamente dal sistema vengono inoltrati direttamente a me che procedo a verificarli e modificarli manualmente.

L'API è scaricabile e installabile su un server proprietario oppure è usufruibile in maniera gratuita all'indirizzo [https://comuni-ita.herokuapp.com/](https://comuni-ita.herokuapp.com/).  \
Dato che l'API è hostata su un servizio gratuito sarebbe opportuno evitare di sovraccaricare l'API per dare a tutti la possibilità di accedervi.

In questa wiki troverai una spiegazione di come funzionano gli endpoint e di come installare l'API su un server.

La documentazione è disponibile anche all'indirizzo [https://comuni-ita.herokuapp.com/](https://comuni-ita.herokuapp.com/) sotto forma di documentazione Swagger.

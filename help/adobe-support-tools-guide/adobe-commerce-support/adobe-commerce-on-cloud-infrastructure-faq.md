---
title: Domande frequenti su Adobe Commerce sull’infrastruttura cloud
description: Risposte alle domande comuni sull’infrastruttura cloud di Adobe Commerce, tra cui aggiornamenti dei servizi, manutenzione, backup, scalabilità e supporto.
feature: Support, Roles/Permissions, Tools and External Services, Admin Workspace, Iaas, Marketing Tools
feature-set: Commerce
solution: Commerce
TQID: 'https://experienceleague.adobe.com/VIaRuZRC8RszH4aBY7aa9zuS6JfdP-NwG859kUOcEGM'
product_v2:
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
feature_v2:
  - id: 1e0ea71a-a210-5748-9b0f-c02c2ef6a746
    internal-label: Workflows
  - id: 498495a2-cf39-51d9-b3fa-0013e205931b
    internal-label: Marketing
  - id: 68e23950-998e-54c9-b633-64f802aa0fea
    internal-label: Migration
  - id: c9e8aacc-3520-5f37-83f1-3025bd0e798b
    internal-label: Database
  - id: fdbb8fc9-ffa3-4b86-88fe-aa4c5a3e1bc6
    internal-label: Administration
subfeature_v2:
  - id: b75843fa-0a67-4a44-a6b1-cc627b0481dc
    internal-label: Support
  - id: f1299f18-ec4b-4531-b2a2-df3b94ff9a68
    internal-label: User management
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: dd7253dcf6809b75380f20a86c8ef5a279f77944
workflow-type: tm+mt
source-wordcount: '4507'
ht-degree: 0%
---

## Domande frequenti su Adobe Commerce sull’infrastruttura cloud

Risposte alle domande frequenti sugli aggiornamenti dei servizi, la manutenzione, la capacità e la connettività per Adobe Commerce su infrastrutture cloud. I requisiti e i potenziali tempi di inattività variano a seconda del progetto, dell’ambiente e delle modifiche richieste. Conferma l’eventuale finestra di manutenzione necessaria e i passaggi successivi con il supporto Adobe Commerce prima di apportare modifiche.

### &#x200B;1. Richiesta e programmazione delle modifiche

#### Come richiedere l&#39;installazione o l&#39;aggiornamento di un servizio?

Per Pro Staging e Produzione, invia un ticket di supporto Adobe Commerce con:

- Il progetto e l’ambiente.
- Il servizio da modificare, ad esempio MariaDB, Redis/Valkey, OpenSearch o RabbitMQ e la versione richiesta.
- File di configurazione del progetto aggiornati.
- Per Produzione, la finestra di manutenzione preferita in UTC.

Adobe gestisce le modifiche lato infrastruttura. Il tuo team deve aggiornare `.magento/services.yaml` e `.magento.app.yaml` come richiesto, quindi distribuire la configurazione del progetto in modo che la modifica diventi effettiva.

Vedere [Configurare i servizi](https://experienceleague.adobe.com/it/docs/commerce-on-cloud/user-guide/configure/service/services-yaml).

#### Posso pianificare in anticipo una modifica al servizio di staging Pro?

No. Le modifiche di Pro Staging vengono gestite su richiesta, non pianificate in anticipo come Produzione.

#### Quanto preavviso è necessario per un aggiornamento del servizio Pro Production?

Preavviso di almeno 48 ore lavorative per l&#39;infrastruttura Adobe.

- Richiedi la finestra di manutenzione preferita in UTC.
- Attendi la conferma finale del supporto Adobe prima di considerare la modifica pianificata.
- Adobe consiglia di attivare la modalità di manutenzione durante la modifica.

Consulta [Best practice per aggiornare i servizi](https://experienceleague.adobe.com/it/docs/commerce-operations/implementation-playbook/best-practices/maintenance/update-services).

### &#x200B;2. Aggiornamenti dei servizi e responsabilità delle applicazioni

#### Cosa aggiorna Adobe e cosa aggiorna il mio team?

Adobe aggiorna i servizi dell&#39;infrastruttura come MariaDB, Valkey/Redis, OpenSearch e RabbitMQ in Pro Staging and Production. Per gli aggiornamenti delle versioni del servizio, aggiornare anche `.magento/services.yaml` con le versioni di destinazione. In Pro Staging and Production, la modifica di questo file da sola non applica la modifica della versione del servizio. Vedi l&#39;esempio [.magento/services.yaml](https://github.com/magento/magento-cloud/blob/master/.magento/services.yaml). Il tuo team gestisce la versione PHP tramite `.magento.app.yaml` e le dipendenze Composer tramite `composer.json` e `composer.lock`, inclusi gli aggiornamenti delle dipendenze. Il tuo team è inoltre responsabile dell’aggiornamento dell’applicazione Commerce e delle relative estensioni e della distribuzione delle modifiche di configurazione necessarie per l’applicazione e il progetto.

Prima di aggiornare un servizio in Produzione, testare l’aggiornamento in un ambiente non di produzione, ad esempio Pro Staging.

#### È possibile aggiornare più servizi contemporaneamente?

Sì. Diversi servizi, come MariaDB, Redis/Valkey, OpenSearch e RabbitMQ, possono essere aggiornati in un&#39;unica finestra di manutenzione di Produzione.

- L’ordine dipende dalla compatibilità della versione.
- Alcuni aggiornamenti del database richiedono prima un aggiornamento del sistema operativo.
- Testare la modifica combinata in Pro Staging, quindi confermare il piano di produzione e la finestra di manutenzione con il supporto Adobe.

Vedi [Aggiorna Commerce versione](https://experienceleague.adobe.com/it/docs/commerce-on-cloud/user-guide/develop/upgrade/commerce-version).

#### Posso aggiornare personalmente i servizi in Pro Integration?

Sì. Gli aggiornamenti del servizio nell&#39;integrazione Pro sono self-service.

1. Aggiornare le versioni del servizio in `.magento/services.yaml`.
1. Apportare le modifiche necessarie a `.magento.app.yaml`.
1. Esegue il commit e implementa le modifiche in tale ambiente di integrazione.

Utilizza versioni di servizio compatibili con la versione di Adobe Commerce in uso.

#### L&#39;aggiornamento di RabbitMQ consente di conservare i messaggi in coda?

No. Non è garantito che i messaggi in sospeso sopravvivano a un aggiornamento di RabbitMQ e potrebbe essere necessario ricreare le code stesse. Prima dell’aggiornamento, lascia che i consumatori finiscano l’elaborazione in modo che le code siano vuote, quindi attiva la modalità di manutenzione e interrompi cron in modo che non vengano aggiunti nuovi messaggi. Dopo l’aggiornamento, ridistribuisci l’ambiente per ricreare le code, quindi verifica che i consumatori siano in esecuzione e rielaborino i messaggi.

#### Un aggiornamento di OpenSearch manterrà i dati di ricerca?

I dati del catalogo e del prodotto sono sicuri perché vengono memorizzati nel database di Commerce e non in OpenSearch. Gli indici di ricerca, tuttavia, non vengono trasferiti in modo affidabile e devono essere ricompilati con una reindicizzazione completa dopo l’aggiornamento. Fino al termine della reindicizzazione, i prodotti potrebbero non essere presenti nei risultati di ricerca e categoria, pertanto pianifica l’aggiornamento e la reindicizzazione nelle ore non di punta. Il tempo di reindicizzazione dipende dalle dimensioni del catalogo, da minuti per i cataloghi di piccole dimensioni a poche ore per quelli di grandi dimensioni.

Vedere [Configurazione del servizio OpenSearch](https://experienceleague.adobe.com/it/docs/commerce-on-cloud/user-guide/configure/service/opensearch).

#### Le mie sessioni e la mia cache verranno mantenute durante il trasferimento da Redis a Valkey?

No. Considera lo switch come la creazione di una nuova cache. La memorizzazione della cache e dei dati di sessione esistenti non è garantita e gli utenti vengono disconnessi dopo la migrazione. Pianifica la modifica per una finestra a traffico ridotto.

Vedere [Configurazione del servizio Valkey](https://experienceleague.adobe.com/it/docs/commerce-on-cloud/user-guide/configure/service/valkey).

### &#x200B;3. Tempi di inattività e preparazione all’aggiornamento

#### Non è garantito alcun downtime?

No. Adobe non garantisce tempi di inattività pari a zero per gli aggiornamenti dei servizi. Pianifica una finestra di manutenzione che consenta il tempo necessario per la modifica, la distribuzione, l’eventuale reindicizzazione e la convalida.

#### Chi deve essere disponibile durante un aggiornamento della produzione?

Un tecnico del team o del partner di implementazione deve rimanere online e disponibile in tutta la finestra di aggiornamento della produzione pianificata per coordinarsi con il supporto Adobe, abilitare la modalità di manutenzione e implementarla in base alle esigenze e convalidare i flussi di lavoro critici per applicazioni e aziende. La pianificazione durante un periodo di traffico ridotto o l’attivazione della modalità di manutenzione non sostituisce questo requisito.

Consulta [Disponibilità del cliente durante gli aggiornamenti](https://experienceleague.adobe.com/it/docs/commerce-on-cloud/user-guide/develop/upgrade/commerce-version#customer-availability-during-upgrades).

#### La vetrina e l’amministratore rimarranno disponibili?

Per le modifiche pianificate al servizio, abilita la modalità di manutenzione prima dell’inizio del lavoro, in coordinamento con il supporto Adobe. Quando la modalità di manutenzione è attivata, i clienti non possono accedere alla vetrina. L’accesso come amministratore può essere influenzato anche dai riavvii o dalle distribuzioni del servizio. Conferma l’impatto previsto con il supporto Adobe. Dopo la modifica, convalida la vetrina, l’amministratore e i flussi di lavoro critici prima di disabilitare la modalità di manutenzione.

#### Quanto tempo ci vorrà per un aggiornamento del servizio?

Non esiste una durata di aggiornamento garantita. Le seguenti stime possono essere utili per pianificare:

- **Backup del database:** da circa 30 minuti a 1,5 ore, a seconda delle dimensioni del database.
- **Un aggiornamento del servizio di produzione, ad esempio MariaDB:** circa da 1 a 1,5 ore in modalità manutenzione.
- **Una modifica del servizio combinato che coinvolge MariaDB, Redis/Valkey, OpenSearch e RabbitMQ:** può richiedere diverse ore in un intervallo di manutenzione. Il tuo team gestisce qualsiasi modifica della versione PHP, aggiornamenti delle dipendenze del compositore, aggiornamenti dell’applicazione Commerce e dell’estensione, nonché le modifiche della configurazione del progetto richieste, coordinando la distribuzione con la modifica del servizio.
- **Aggiornamento del sistema operativo, se necessario:** circa 1 ora per nodo. Potrebbe essere necessario avviare la modalità di manutenzione da 2 a 3 ore prima.

Queste sono stime, non garanzie. Utilizza la tempistica dell’aggiornamento dello staging per aiutare a pianificare la produzione. Gli aggiornamenti del servizio di produzione richiedono un preavviso. Vedere i [requisiti di pianificazione](#how-much-notice-is-needed-for-a-pro-production-service-upgrade) sopra.

#### Cosa devo fare dopo un aggiornamento del servizio?

Assicurarsi che `.magento/services.yaml` rifletta le versioni del servizio aggiornate e che `.magento.app.yaml` contenga le modifiche necessarie alla relazione o alla configurazione dell&#39;applicazione. Se hai già aggiornato questi file per la richiesta di aggiornamento, verifica che corrispondano alla modifica completata.

Distribuisci l’ambiente dopo che Adobe ha completato la modifica del servizio, anche se la versione dell’applicazione Commerce non è stata modificata. Per OpenSearch, pianificare una reindicizzazione completa. Per RabbitMQ, ridistribuisci per reinizializzare le code dei messaggi. Quindi chiedi al tuo team di testare la vetrina, l’amministratore e i flussi di lavoro critici delle applicazioni prima di considerare il completamento dell’aggiornamento.

Vedi [Aggiorna Commerce versione](https://experienceleague.adobe.com/it/docs/commerce-on-cloud/user-guide/develop/upgrade/commerce-version).

### &#x200B;4. Manutenzione del sistema operativo

Questa sezione descrive il processo standard di manutenzione del sistema operativo dell’infrastruttura cloud. I clienti AMS seguono un processo diverso, in vigore da maggio 2026. Alcuni progetti Ultimate possono seguire il processo AMS per eccezione; si tratta di un progetto specifico e non dovrebbe essere utilizzato. Conferma il processo applicabile, la pianificazione e la tempistica delle notifiche per il progetto con il supporto Adobe Commerce.

#### Gestione degli aggiornamenti del sistema operativo

Con il processo standard, Adobe esegue il sistema operativo di routine, il pacchetto dipendente dal sistema operativo, il servizio secondario e gli aggiornamenti di sicurezza. La tempistica e il preavviso dipendono dal processo e dall’ambiente applicabili; il supporto Adobe conferma la finestra di manutenzione per il progetto.

- Gli aggiornamenti di staging e produzione sono pianificati separatamente.
- La durata dell’aggiornamento dipende dal processo applicabile, dalla configurazione del progetto e dalle dimensioni del cluster. Il supporto Adobe confermerà la stima per il progetto.
- La durata totale dipende dalle dimensioni del cluster.

#### Verrà inviata una notifica sull&#39;aggiornamento del sistema operativo?

Il proprietario dell’account Cloud riceve una notifica e-mail anticipata. Il lead time di notifica applicabile dipende dall’offerta e dall’ambiente; conferma le comunicazioni di notifica e completamento previste con il supporto Adobe.

#### È possibile saltare o riprogrammare un aggiornamento del sistema operativo?

È necessaria la manutenzione ordinaria. Se la data proposta presenta un conflitto, contatta il supporto Adobe per discutere se è disponibile una pianificazione diversa; le opzioni dipendono dalla procedura applicabile e non sono garantite.

#### Quali pacchetti vengono aggiornati?

Per motivi di sicurezza, Adobe non condivide i dettagli specifici del pacchetto. Tutti gli aggiornamenti vengono convalidati in base ai requisiti di sistema di Adobe Commerce.

Consulta [Requisiti di sistema](https://experienceleague.adobe.com/it/docs/commerce-operations/installation-guide/system-requirements).

### &#x200B;5. Backup e ripristino

#### È possibile eseguire il rollback dell’aggiornamento di un servizio su richiesta?

Un downgrade o rollback non è standard ed è considerato l&#39;ultima risorsa. Adobe valuta se è tecnicamente fattibile e appropriato dopo aver valutato i rischi e il piano di ripristino; invia un ticket di supporto per discutere le opzioni. Un servizio di database declassato inizia a essere vuoto, pertanto il team deve ripristinare i dati da un backup o un dump del database creato dal cliente. Prima dell’aggiornamento, crea e convalida i backup del database e del codice e abilita la modalità di manutenzione in coordinamento con il supporto Adobe.

Vedi [Backup (snapshot) su Cloud: FAQ](https://experienceleague.adobe.com/it/docs/commerce-knowledge-base/kb/faq/backup-snapshot-on-cloud-faq#preparing-for-an-upgrade).

#### Come si crea un backup manuale?

Per l’integrazione Starter e Pro, crea un backup manuale dalla Cloud Console o un’istantanea dalla Cloud CLI. Devi avere un [Ruolo amministratore](https://experienceleague.adobe.com/it/docs/commerce-on-cloud/user-guide/project/user-access) per l&#39;ambiente. Un backup manuale può essere ripristinato entro sette giorni.

Per Pro Staging and Production, create un dump del database quando è necessario un backup manuale separato del database. Il team è responsabile della creazione e del ripristino delle immagini di database; Adobe/Platform non esegue queste operazioni di dump/ripristino gestite dal cliente. Vedere [Backup del database](https://experienceleague.adobe.com/it/docs/commerce-on-cloud/user-guide/develop/storage/database-dump).

È inoltre possibile eseguire il backup del codice direttamente nei cluster Pro Staging e Production. Il comando seguente crea un archivio compresso in `var/support` dai percorsi di progetto e applicazione elencati, escludendo `pub/media`. Non esegue il backup del database; se necessario, crea un dump separato del database. Esamina i percorsi e le esclusioni inclusi nel progetto prima di utilizzare l’archivio. Esegui il comando nel terminale, regolandolo per le cartelle o i percorsi che desideri includere o escludere:

```bash
mkdir -p var/support
/usr/bin/nice -n 15 /bin/tar -czhf var/support/code-$(date +"%Y%m%d%H%M%p").tar.gz app bin composer.* dev lib pub/*.php pub/errors setup vendor --exclude='pub/media'
```

Consulta [Gestione backup](https://experienceleague.adobe.com/it/docs/commerce-on-cloud/user-guide/develop/storage/snapshots).

#### Come richiedere il ripristino da un backup automatico?

Se per Pro Staging o Production è disponibile un backup di disaster recovery, aprire un caso di supporto Adobe Commerce per richiedere il ripristino. Includi l’ID progetto, l’ambiente, la data e l’ora di backup richieste in UTC e il motivo del ripristino. Il supporto Adobe esaminerà la richiesta, confermerà i dettagli di backup disponibili e coordinerà il recupero. Questi backup di disaster recovery non sostituiscono il backup convalidato pre-aggiornamento.

#### Quanto tempo richiede un backup o un ripristino del database?

Il tempo necessario per un dump del database dipende dalle dimensioni e dall&#39;ambiente del database. Pianifica le immagini di produzione durante le ore non di punta e lascia un tempo sufficiente per il completamento. Durante un dump, l’applicazione viene posta in modalità di manutenzione, i consumatori in coda si arrestano e i processi cron vengono disabilitati. Pianifica di mantenere queste funzioni in pausa fino al completamento dell’immagine.

Per i ripristini manuali di snapshot, Experience League fornisce esempi che vanno da un’ora circa per un database da 60 GB a cinque ore per un database da oltre 200 GB. Si tratta di stime di ripristino, non di garanzie, e il ripristino manuale delle istantanee non è disponibile per Pro Staging o Production.

Vedere [Backup del database](https://experienceleague.adobe.com/it/docs/commerce-on-cloud/user-guide/develop/storage/database-dump).

### &#x200B;6. Capacità, storage e scalabilità automatica

#### Il mio ambiente di integrazione è lento. Posso aumentarne la capacità?

Se utilizzi un ambiente Pro Integration di dimensioni standard, puoi richiedere l’aggiornamento all’Integrazione avanzata tramite il supporto Adobe Commerce.

L’integrazione avanzata fornisce più risorse, ma potrebbe non risolvere tutti i problemi di prestazioni. Il vantaggio dipende dai requisiti di risorse dell&#39;applicazione. Per le procedure relative alle prestazioni dell&#39;ambiente di integrazione, vedere [Guida all&#39;ambiente di integrazione](https://experienceleague.adobe.com/it/docs/commerce-cloud-service/user-guide/architecture/starter-architecture?lang=en#integration-environment).

Consulta [Richiesta di miglioramento dell&#39;ambiente di integrazione](https://experienceleague.adobe.com/it/docs/experience-cloud-kcs/kbarticles/ka-27242).

#### Che cos&#39;è un upsize per Pro Staging e Produzione?

Il processo di upsize qui descritto si applica alla capacità del cluster Pro Staging e Production. Per l’integrazione Pro, utilizza la richiesta di integrazione avanzata descritta in precedenza. Un upsize aumenta la vCPU e le dimensioni di un cluster esistente, senza aggiungere nodi. Gli upsize più grandi richiedono un’ulteriore approvazione prima che Adobe possa apportare la modifica, il che può aggiungere tempo, quindi invia la richiesta il prima possibile.

#### Come si richiede un aumento vCPU temporaneo?

Invia un ticket di supporto con:

- Ambiente.
- La dimensione di destinazione, se nota.
- La data e l’ora di inizio e fine in UTC.

Adobe pianifica sia l’aumento che il ritorno alle dimensioni originali e chiede di confermare.

#### Come posso prepararmi per una vacanza o un picco di traffico stagionale?

Richiedi capacità aggiuntiva ben prima dell’evento. Inviare un ticket di supporto con la capacità di destinazione richiesta in vCPU o dimensione cluster, ambiente e date e ore di inizio e fine richieste in UTC. Includi i dettagli previsti del traffico e dell’evento per aiutare Adobe a valutare la richiesta. Adobe coordina e applica l’aumento temporaneo, quindi pianifica il ritorno alla capacità originale. L&#39;aumento utilizza la capacità di eccedenza concessa in licenza.

Un aumento di capacità pianificato viene gestito come una richiesta P2, non come una P1. Se devi estendere l’aumento, richiedi una data di fine successiva prima che venga raggiunta la data di fine esistente.

#### Come si abilita la scalabilità automatica?

La disponibilità dipende dall’architettura:

- **Scalabilità automatica orizzontale** aggiunge o rimuove nodi Web. Richiede un&#39;architettura scalata, disponibile per cluster Pro 48 o versioni successive.
- **La scalabilità automatica verticale** ridimensiona i nodi esistenti. È disponibile su Pro standard e Scaled Architecture.

Per richiedere l&#39;abilitazione, inviare un ticket di supporto con il motivo del contatto **Richiesta di modifica dell&#39;infrastruttura**. Adobe abilita la scalabilità automatica in Staging prima per il test di carico, quindi in Produzione a una data e un’ora concordate.

Una volta abilitata la scalabilità automatica, il traffico in uscita proviene dagli IP del nodo di servizio. Aggiornare di conseguenza i elenchi Consentiti di terze parti di. Continua a richiedere capacità prima degli eventi pianificati di traffico elevato.

Consulta [Architettura ridimensionata](https://experienceleague.adobe.com/it/docs/commerce-on-cloud/user-guide/architecture/scaled-architecture) e [Scalabilità automatica](https://experienceleague.adobe.com/it/docs/commerce-on-cloud/user-guide/architecture/autoscaling).

#### Quanto tempo ci vuole per l’abilitazione della scalabilità automatica orizzontale e cosa attiva la scalabilità?

La scalabilità automatica orizzontale richiede un&#39;architettura scalata, disponibile per i cluster Pro 48 o versioni successive. Richiedi l’abilitazione tramite il supporto Adobe Commerce.

L’attivazione richiede in genere da 1 a 2 giorni lavorativi. Adobe lo abilita in Staging prima per il test di carico, quindi coordina l’abilitazione della produzione con te.

Una volta attivato:

- **Nodi aggiunti:** CPU/core in tutti i nodi Web attivi hanno una capacità del 75% per 1 minuto e il traffico aumenta del 20% per 5 minuti consecutivi.
- **Nodi rimossi:** CPU/core in tutti i nodi Web attivi caricati al 60% per 20 minuti. I nodi vengono rimossi nell’ordine in cui sono stati aggiunti.

I nuovi nodi non sono disponibili immediatamente dopo l’attivazione di un evento di scalabilità. Per picchi di traffico pianificati, richiedi la capacità prima dell’evento anziché affidarti alla scalabilità automatica per reagire.

#### Come aumentare lo storage su disco o database?

Il processo di richiesta dipende dall’ambiente:

- **Pro Staging and Production:** invia un ticket di supporto con l&#39;ambiente, il servizio (ad esempio MySQL) e l&#39;archiviazione aggiuntiva necessaria.
- **Integrazione e avvio:** l&#39;allocazione del disco è gestita nella configurazione del progetto.

Controllare prima lo spazio di archiviazione contrattuale:

- **Nell&#39;allocazione contrattuale:** non è necessaria alcuna ulteriore approvazione.
- **Oltre all&#39;allocazione contrattuale:** si applica un costo aggiuntivo e il team del tuo account deve contribuire ad approvare l&#39;aumento.

Gli aumenti successivi dei dischi possono essere soggetti a un periodo di raffreddamento AWS. Prima di richiedere un altro aumento, conferma la tempistica con il supporto Adobe.

Vedere [Gestione spazio su disco](https://experienceleague.adobe.com/it/docs/commerce-on-cloud/user-guide/develop/storage/manage-disk-space).

### &#x200B;7. Domini e certificati

#### Come si aggiunge un dominio

Invia un ticket di supporto con i nomi di dominio e l’ambiente. Per Produzione, concorda la data, l’ora e il fuso orario e specifica se il vecchio dominio deve rimanere attivo per il rollback.

Dopo l’aggiunta del dominio da parte di Adobe, configura il DNS con il tipo di record richiesto per ogni nome host. Non sono necessari entrambi i tipi di record per lo stesso nome host:

- **Sottodominio, ad esempio `www.example.com`:** utilizza un record CNAME che punta a `prod.magentocloud.map.fastly.net`.
- **Dominio apice o radice, ad esempio `example.com`:**, utilizzare record A che puntano a `151.101.1.124`, `151.101.65.124`, `151.101.129.124` e `151.101.193.124`.

Se configuri sia il dominio apex che un sottodominio, configura il record appropriato per ciascuno di essi. Se la zona DNS dispone di criteri CAA restrittivi, è necessario consentire a Crittografia di rilasciare il certificato.

Vedi [Elenco di controllo di Launch](https://experienceleague.adobe.com/it/docs/commerce-on-cloud/user-guide/launch/checklist).

#### Quanto tempo ci vuole per il provisioning dei certificati SSL?

Adobe fornisce un certificato Let&#39;s Encrypt convalidato dal dominio per ambienti di staging Pro, produzione Pro e produzione Starter. La convalida del dominio e il provisioning dei certificati possono richiedere fino a 12 ore dopo l’attivazione dei record DNS richiesti. Adobe consiglia di completare gli aggiornamenti DNS diversi giorni prima dell’avvio.

Per un dominio di produzione non ancora attivo, richiedi i record CNAME di verifica ACME al supporto Adobe e aggiungili in anticipo a DNS. Questo consente ad Adobe di convalidare la proprietà del dominio e preparare il certificato prima di indirizzare il traffico in tempo reale al dominio di produzione. Coordina la modifica DNS finale e la tempistica di avvio con il supporto e conferma la preparazione del certificato prima di indirizzare il traffico di produzione.

Se la convalida del certificato non riesce, verifica che i record DNS corrispondano ai valori forniti da Adobe. Se la zona DNS dispone di un criterio CAA restrittivo, confermare che consente la crittografia.

Consulta [Domande frequenti sui certificati SSL (TLS)](https://experienceleague.adobe.com/it/docs/commerce-knowledge-base/kb/how-to/ssl-tls-certificates-for-magento-commerce-cloud-faq).

#### Posso usare un mio certificato SSL?

Sì. Ottieni il certificato dal fornitore SSL utilizzando una CSR per il tuo dominio.

Caricare i file di certificato da SFTP in una cartella server non accessibile al Web, ad esempio `var/ssl`, e specificare il percorso del file in un ticket di supporto.

Non allegare file di certificato al ticket. I file allegati a un ticket sono considerati compromessi.

- **Installazione:** in genere entro circa un giorno lavorativo, senza downtime pianificato.
- **Rinnovo:** rinnovo più di 30 giorni prima della scadenza. In caso contrario, l’automazione di Adobe sostituisce il certificato personalizzato con un certificato Let’s Encrypt.
- **Certificati con caratteri jolly:** supportati solo come certificati personalizzati.

Consulta [Informazioni sulla scadenza del certificato SSL personalizzato](https://experienceleague.adobe.com/it/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/custom-ssl-certificate-expiration-information).

### &#x200B;8. Accesso e connettività

#### È possibile ottenere un utente di database di sola lettura?

Sì, per Pro Staging e Produzione. Inviare un ticket di supporto con l’ambiente e l’uso previsto.

#### Dove posso trovare i miei indirizzi IP in uscita per un inserisco nell&#39;elenco Consentiti di terze parti per l’accesso ai dati di un’istanza di?

Dipende dall&#39;ambiente. Per l&#39;integrazione, utilizzare gli indirizzi IP regionali pubblicati in [Indirizzi IP regionali](https://experienceleague.adobe.com/it/docs/commerce-on-cloud/user-guide/project/regional-ip-addresses). Per Pro Staging e Produzione, il traffico in uscita può utilizzare gli indirizzi dei nodi o l’uscita basata su NAT attraverso i nodi di base o di servizio, a seconda dell’architettura del progetto. Chiedi al supporto Adobe di confermare gli indirizzi IP in uscita applicabili al tuo ambiente prima di aggiornare i inserisce nell&#39;elenco Consentiti di di terze parti. Se è abilitata la scalabilità automatica, verifica se sono necessari anche gli IP dei nodi di servizio. Se hai bisogno di aiuto, apri un caso di supporto.

#### Perché si verificano errori 403 in Admin?

Una risposta 403 Forbidden indica che la richiesta è stata compresa ma l&#39;accesso è stato negato. Il solo stato non identifica quale livello ha negato la richiesta; le origini possibili includono l’applicazione, i controlli di autenticazione o autorizzazione, le regole CDN/WAF o un altro livello di piattaforma. Non trattare lo stato come prova di un problema di ACL Fastly. Se la causa non è chiara, invia un caso di supporto con l’ambiente, l’URL interessato, l’ora della richiesta ed eventuali ID di richiesta o correlazione.

#### Come si configura AWS PrivateLink?

Invia un ticket di supporto con l’ID progetto, l’ID account AWS, il nome del servizio endpoint e le porte necessarie (ad esempio, 3306 per MySQL). Adobe e il tuo team completano ciascuno un lato della connessione, quindi accetti la connessione in sospeso. La configurazione richiede in genere alcuni giorni lavorativi. Per i prerequisiti e i dettagli dell&#39;installazione, vedere [Servizio PrivateLink](https://experienceleague.adobe.com/it/docs/commerce-on-cloud/user-guide/develop/privatelink-service).

#### Come posso ottenere l’accesso a New Relic?

Il proprietario dell&#39;account New Relic del progetto concede l&#39;accesso. L’aggiunta al progetto Cloud non fornisce automaticamente l’accesso a New Relic.

Chiedi al proprietario dell&#39;account di aggiungerti in **Amministrazione** > **Gestione utente** in New Relic.

- **Più account:** utilizzare il commutatore account per selezionare l&#39;account corretto. Vedi [Trovati più account durante l&#39;accesso](https://knowledge.newrelic.com/s/article/Multiple-Accounts-Found-when-logging-in).
- **Nerdlet non trovato:** l&#39;app potrebbe non essere abilitata o l&#39;utente potrebbe disporre solo dell&#39;accesso di base.
- **Progetto non configurato oppure il proprietario dell&#39;account non può accedervi:** contattare Adobe Customer Technical Advisor (CTA) o inviare un ticket di supporto per assistenza nella configurazione.

Vedi [Impossibile accedere a New Relic nel progetto Adobe Commerce Cloud](https://experienceleague.adobe.com/it/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/cannot-access-new-relic-for-adobe-commerce-cloud-account).

#### Posso ottenere l&#39;accesso sudo o root, o le password del server?

No. Gli ambienti cloud sono infrastrutture gestite e l’accesso è limitato alle autorizzazioni dell’utente del progetto. Se un’attività sembra aver bisogno di un accesso elevato, invia un ticket di supporto descrivendo tale attività; Adobe ti consiglierà quindi l’approccio supportato.

#### Un terzo che non ha un utente di progetto può ottenere l’accesso SSH?

No. Per accedere a SSH è necessario un utente del progetto con un ruolo nell’ambiente. Se un fornitore deve trasferire solo i file, utilizza sFTP.

Vedi [Connessioni sicure](https://experienceleague.adobe.com/it/docs/commerce-on-cloud/user-guide/develop/secure-connections).

#### Perché non posso collegarmi tramite SSH?

Verifica che l’utente sia stato aggiunto al progetto con un ruolo in tale ambiente e che sia impostata l’autenticazione a più fattori. Se hai appena aggiunto la chiave SSH o l’utente, ridistribuisci l’ambiente.

Vedere [Accesso SSH negato dopo l&#39;aggiunta dell&#39;utente o della chiave SSH](https://experienceleague.adobe.com/it/docs/experience-cloud-kcs/kbarticles/ka-34043).

### &#x200B;9. E-mail (SendGrid)

#### Come si imposta l’invio di e-mail per il dominio?

Invia un ticket di supporto con il dominio di invio e l’indirizzo &quot;da&quot;. Per Pro Staging e Produzione, Adobe fornisce record DNS (DKIM e SPF) da aggiungere. Ogni ambiente ha bisogno dei propri record.

#### Le e-mail non arrivano. Cosa devo controllare?

Per l&#39;integrazione e la gestione temporanea iniziale, utilizza l&#39;impostazione **Abilita e-mail in uscita** della console cloud: apri il progetto, vai a **Ambienti**, seleziona l&#39;ambiente, apri **Configura ambiente** e seleziona l&#39;opzione. Questa impostazione non controlla Pro Staging o Production, dove l’e-mail in uscita è abilitata per impostazione predefinita; Cloud Console potrebbe non riflettere il suo stato effettivo. Se hai bisogno della conferma dello stato Pro, contatta il supporto Adobe Commerce. Consulta [Configurare le e-mail in uscita](https://experienceleague.adobe.com/it/docs/commerce-on-cloud/user-guide/project/outgoing-emails). Verifica che l&#39;indirizzo del mittente utilizzi un dominio di tua proprietà e che i record DNS del dominio del mittente siano configurati correttamente. Per Pro Staging and Production, verificare che tutti i record di autenticazione SendGrid forniti dal supporto tecnico siano pubblicati in DNS.

Dall’ambiente, invia un messaggio di test controllato a un indirizzo che puoi controllare, quindi controlla la casella in entrata e la cartella di posta indesiderata:

```bash
php -r 'mail("your-address@example.com", "Test message", "This is a test email.", "From: noreply@your-domain.com");'
```

Negli ambienti Pro, esaminare `/var/log/mail.log` per individuare eventuali errori di consegna, inclusi i messaggi che indicano esplicitamente che è stato superato il numero massimo di crediti SendGrid. In caso di esito positivo, l’invio dall’applicazione non conferma di per sé la consegna nella casella in entrata.

Se il problema persiste, invia un ticket di supporto con l’ambiente, l’indirizzo del destinatario interessato, l’oggetto del messaggio e il tempo di invio approssimativo. Il supporto può esaminare i registri attività SendGrid per gli ultimi 30 giorni.

Consulta [Servizio e-mail SendGrid](https://experienceleague.adobe.com/it/docs/commerce-on-cloud/user-guide/project/sendgrid) e [Configurare le e-mail in uscita](https://experienceleague.adobe.com/it/docs/commerce-on-cloud/user-guide/project/outgoing-emails).

#### Posso ricevere i registri e-mail degli ultimi 30 giorni?

Sì. Invia un ticket di supporto con l’ambiente e l’intervallo di date. Il supporto Adobe estrae i registri e-mail e li condivide con te.

#### È possibile reimpostare o aumentare i crediti SendGrid?

**Integrazione e gestione temporanea**

La soglia mensile pubblicata è di 12.000 e-mail per i rami Integrazione e Staging. I crediti vengono rinnovati automaticamente il primo giorno di ogni mese. I crediti di staging non possono essere aumentati.

**Produzione**

La produzione non ha un tetto massimo mensile difficile, mentre la reputazione del mittente rimane al 95% o superiore. L’allocazione giornaliera predefinita è di 12.000 e-mail e può aumentare in base al volume di invio recente. Se le e-mail di produzione vengono rifiutate perché sono stati superati i crediti, invia un ticket di supporto con l&#39;errore di `/var/log/mail.log` e richiedi un aumento. L&#39;approvazione dipende dalla reputazione del mittente e dall&#39;individuazione della causa del superamento del credito.

**Dimensione del messaggio:** i messaggi sono limitati a 30 MB in totale. Mantieni gli allegati al di sotto di 10 MB.

Vedi [Messaggi e-mail non inviati quando i crediti SendGrid superano](https://experienceleague.adobe.com/it/docs/experience-cloud-kcs/kbarticles/ka-25701), [Limitazione file SendGrid](https://experienceleague.adobe.com/it/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/sendgrid-file-limitation) e [Messaggi e-mail destinati allo spam](https://experienceleague.adobe.com/it/docs/experience-cloud-kcs/kbarticles/ka-27596).

### &#x200B;10. Credenziali e distribuzioni

#### Come si ruota una password di database o un token API Fastly?

**Rotazione pianificata**

Richiedi la modifica con almeno 48 ore di anticipo e fornisci l’ora preferita in UTC. Al momento concordato, il team prepara l’ambiente per la manutenzione e conferma la disponibilità del caso. Dopo che Adobe ruoterà le credenziali, completa la distribuzione richiesta e gli aggiornamenti della configurazione Fastly Admin.

**Compromissione sospetta**

Avvisa immediatamente il supporto Adobe e segnala il caso come urgente. Adobe ruoterà le credenziali il prima possibile senza il preavviso di 48 ore pianificato.

#### La distribuzione è bloccata o il sito è in modalità di manutenzione. Cosa devo fare?

Una distribuzione ancora in esecuzione può bloccare una nuova distribuzione e viene visualizzato &quot;In attesa del completamento di altre attività&quot;. Controlla il registro di distribuzione e l’attività corrente nella console Cloud. Se l’attività non può essere annullata tramite Cloud Console, invia un ticket di supporto con l’ID attività e i dettagli dell’errore pertinenti. Se l’implementazione rimane bloccata o l’ambiente segnala una manutenzione pianificata, contatta il supporto per richiedere assistenza. Diversi problemi possono causare l’arresto di una distribuzione, pertanto utilizza il registro di distribuzione e i dettagli dell’attività per guidare la diagnosi anziché presupporre uno stato specifico del modulo o della manutenzione.

#### Come si disabilitano i processi cron?

Esegui quanto segue prima del lavoro di manutenzione, ad esempio la reindicizzazione:

```bash
vendor/bin/ece-tools cron:disable
```

Al termine, esegui:

```bash
vendor/bin/ece-tools cron:enable
```

Vedi la proprietà [Crons](https://experienceleague.adobe.com/it/docs/commerce-on-cloud/user-guide/configure/app/properties/crons-property).

### &#x200B;11. Ottenere supporto

#### Come si riapre un caso chiuso?

Entro 14 giorni dalla chiusura, rispondere al caso.

#### Quando può essere chiuso un caso?

Se non rispondi entro la scadenza comunicata, il supporto può chiudere un caso dopo i tentativi di follow-up. I tempi dipendono dal contesto del caso e dai passaggi successivi concordati con te. Questo processo è distinto dal processo di chiusura automatica del caso; la tempistica dipende dal processo applicabile al caso, quindi non si supponga un timer di chiusura universale di tre giorni lavorativi.

#### Come posso ricevere notifiche sulla manutenzione pianificata?

Iscriviti alle notifiche proattive all&#39;indirizzo [status.adobe.com](https://status.adobe.com/it-it/help/proactivesubscriptions) e seleziona Adobe Commerce.

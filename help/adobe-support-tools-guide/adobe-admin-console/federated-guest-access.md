---
title: Accesso guest federato
description: Scopri Federated Guest Access in Adobe Admin Console. Eseguire l'onboarding dei partner esterni come utenti federati con gli stessi SSO e controlli di sicurezza dei dipendenti.
feature-set: Experience Cloud Services
solution: Admin Console
feature: Admin Console
autotag-review: '2026-12-11T10:23:02.129Z'
TQID: 'https://experienceleague.adobe.com/IXPVSfoTTk-cBljyMDP0bkMvr9xWejDa7Id-Ixd92Lc'
product_v2:
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
feature_v2:
  - id: dab36b01-8bfa-48f3-8392-626455a058e6
    internal-label: Experience Cloud services
subfeature_v2:
  - id: d27b1945-f442-4607-91bd-537a0b16e687
    internal-label: Assets
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: bd060635b1d1a3614baaac3b34f3aac019048872
workflow-type: tm+mt
source-wordcount: '1995'
ht-degree: 1%
---

# Accesso guest federato

Federated Guest Access consente agli amministratori aziendali di integrare i lavoratori esterni di agenzie, fornitori e consulenze in Adobe Admin Console con gli stessi standard di SSO e sicurezza che si applicano ai dipendenti interni.

>[ !Iimportante]
>
>L’accesso come ospite federato è disponibile solo per le organizzazioni che hanno acquistato un piano aziendale direttamente da Adobe e dispongono di almeno una directory federata attiva. Se l&#39;organizzazione soddisfa questi criteri ma la funzionalità non è disponibile in Admin Console, contattare il [Supporto Adobe](https://adminconsole.adobe.com/support).

## Panoramica

La creazione di un utente Federated ID richiedeva in precedenza la proprietà del dominio e-mail. Tale requisito bloccava l’onboarding degli utenti su domini esterni, compresi i domini e-mail personali che non possono essere rivendicati e i domini rivendicati da altre organizzazioni.

Con Federated Guest Access, gli amministratori possono aggiungere un utente con qualsiasi indirizzo e-mail come utente federato dell’organizzazione. L&#39;SSO viene quindi applicato allo stesso modo per i dipendenti interni e i partner esterni. La funzione supporta un set limitato di prodotti. Vedi [Prodotti supportati](#supported-products).

## Prodotti supportati

Agli ospiti federati possono essere assegnati solo i seguenti prodotti:

- AEM Assets as a Cloud Service
- AEM Sites
- Adobe Express
- GenStudio
- Workfront

L&#39;assegnazione di qualsiasi altro prodotto a un guest federato [&#x200B; non riesce senza utilizzare una licenza](https://helpx.adobe.com/it/business/enterprise/products-entitlements/manage-products/assign-products.html). Per fornire ai partner esterni altri prodotti, utilizza un [metodo di onboarding alternativo](https://helpx.adobe.com/it/business/enterprise/users/users-and-groups/manage-users-individually.html) che fornisca i diritti di licenza corretti.

## Vantaggi dell’accesso come ospite federato

Federated Guest Access offre i seguenti vantaggi:

- **Collaborazione perfetta.** I partner esterni possono accedere agli strumenti di Adobe senza alcun attrito.
- **Sicurezza unificata.** Gli amministratori applicano criteri SSO e di autenticazione coerenti per tutti gli utenti.
- **Efficienza operativa.** Non sono più necessarie soluzioni alternative per i fornitori di soluzioni di onboarding.
- **Accesso controllato.** Gli account guest federati rimangono isolati dagli account interni, pertanto i diritti e le risorse rimangono separati.

## Scenari aziendali e casi d’uso

L’accesso unificato come ospite è adatto alle organizzazioni che si basano su competenze esterne, come i team di marketing che lavorano con le agenzie, i reparti IT che assumono consulenti e le aziende che collaborano tra le organizzazioni.

Prendi in considerazione un appaltatore di vendor.com che si unisce a un’azienda per un breve progetto. In precedenza, l’azienda poteva assumere l’appaltatore solo tramite un account federato esistente controllato dal suo datore di lavoro. Con l’accesso come ospite federato, l’azienda aggiunge il contraente come ospite federato nella propria directory. Il collaboratore esterno effettua l’accesso tramite l’SSO aziendale per utilizzare app quali Workfront o AEM Assets, senza la necessità di un indirizzo e-mail sul dominio aziendale.

Il conto ospite è indipendente dal conto datore di lavoro, con diritti e attività separati. Il contraente può passare da un account all’altro con il commutatore dell’account. Ogni switch richiede la disconnessione e la nuova autenticazione con il metodo di accesso dell&#39;altro account. Nessuna delle due organizzazioni è in grado di visualizzare gli account dell&#39;altra e il datore di lavoro non deve apportare alcuna modifica.

## Account guest federati

Un ospite federato è una variante del tipo di account Federated ID che supporta i domini e-mail che l’azienda non possiede o rivendica. Gli amministratori possono integrare i partner esterni in una directory federata e autenticarli tramite il provider di identità dell’organizzazione (IdP).

Ogni account ospite federato ha l’ambito dell’organizzazione che lo ha creato, con i propri diritti, le proprie risorse e la propria federazione. Rimane separato da qualsiasi altro account che utilizza lo stesso indirizzo e-mail in un’altra organizzazione.

## Gestione del dominio

Gli amministratori aggiungono domini esterni nella scheda **[!UICONTROL Domini guest]** di [Admin Console](https://adminconsole.adobe.com/). I domini guest non richiedono una prova di proprietà e possono essere aggiunti sia domini dichiarabili che domini non dichiarabili. I proprietari dei domini rivendicati controllano se altre organizzazioni possono utilizzare i propri domini come domini guest.

Per impostazione predefinita, tutti i domini rivendicati consentono l’utilizzo del dominio guest. Quando un proprietario del dominio blocca l’utilizzo, altre organizzazioni non possono aggiungere il dominio come dominio guest né crearne di nuovi. Gli utenti guest federati esistenti in tale dominio non possono accedere finché il proprietario non ne consente di nuovo l&#39;utilizzo.

### Aggiungere domini guest

Aggiungi un dominio guest a una directory federata in modo che gli utenti di tale dominio possano essere inseriti come guest federati.

1. Accedi a [Admin Console](https://adminconsole.adobe.com/) e passa a **[!UICONTROL Impostazioni]**.
1. Dall&#39;elenco **[!UICONTROL Directory]**, apri la directory a cui aggiungere i domini guest.
1. Apri la scheda **[!UICONTROL Domini guest]** e aggiungi i domini.

### Verifica utilizzo del dominio guest

I proprietari dei domini possono vedere quali organizzazioni utilizzano i domini rivendicati come domini guest. L’utilizzo del dominio ospite non influisce sulla proprietà del dominio o sugli utenti del proprietario.

Per vedere quali organizzazioni utilizzano i domini rivendicati come domini guest:

1. Accedi a [Admin Console](https://adminconsole.adobe.com/) e passa a **[!UICONTROL Impostazioni]** > **[!UICONTROL Impostazioni identità]**.
1. Apri la scheda **[!UICONTROL Domini]**.
1. Select **[!UICONTROL Altre opzioni (...)]**, quindi selezionare **[!UICONTROL Scarica rapporto Federated Guest Access]**.

### Blocca o consenti l&#39;utilizzo del dominio guest

Per impedire o consentire a tutte le organizzazioni di utilizzare un dominio registrato come dominio guest, contattare il [Supporto Adobe](https://adminconsole.adobe.com/support). Adobe applica la modifica per dominio.

Dopo un blocco, nessuna organizzazione può aggiungere il dominio come dominio guest. Le organizzazioni che hanno già aggiunto il dominio perdono l’accesso e i guest federati esistenti in tale dominio non possono accedere.

## Sicurezza e salvaguardie

L&#39;IdP rimane la fonte della verità. I partner esterni devono avere già un account nell’IdP dell’organizzazione prima di poter essere inseriti come ospiti federati, il che riflette il modo in cui i dipendenti vengono inseriti come utenti Federated ID.

Prima del primo accesso, ogni ospite federato completa una verifica una tantum. Adobe invia un codice di verifica all’indirizzo e-mail dell’ospite, che riceve le recensioni e i consensi per l’iscrizione all’organizzazione che invita. Se non hai completato il flusso, al primo accesso ti verrà richiesto di farlo.

## Esperienza di amministrazione

L’onboarding di ospiti federati rispecchia l’onboarding degli utenti federati regolari:

- **Imposta domini:** amministratori [configura domini guest](https://helpx.adobe.com/it/business/enterprise/directories-domains-access/directories-and-domains/add-domains-to-directories.html) in Admin Console.
- **Aggiungi utenti:** i guest federati vengono aggiunti nello stesso modo dei normali utenti federati.
- **Assegna prodotti:** I prodotti sono [assegnati](https://helpx.adobe.com/it/business/enterprise/products-entitlements/manage-products/assign-products.html) allo stesso modo, ma è possibile assegnare solo [prodotti supportati](#supported-products). I prodotti non supportati, come ad esempio Photoshop, hanno esito negativo senza richiedere licenze.
- **Invia inviti alla collaborazione:** Le e-mail di invito includono il nome dell&#39;organizzazione proprietaria della risorsa o dell&#39;istanza, il che riduce la confusione quando gli utenti passano a un altro profilo o account.

Per semplificare l’esperienza di accesso del guest federato, è consigliabile fornire collegamenti di accesso specifici per le directory. Puoi trovare i collegamenti di accesso in Admin Console:

1. Accedi a [Admin Console](https://adminconsole.adobe.com/) e passa a **[!UICONTROL Impostazioni]** > **[!UICONTROL Impostazioni identità]**.
1. Apri la scheda **[!UICONTROL Domini guest]**.
1. Copia il collegamento di accesso per condividerlo con i guest federati.

Qualsiasi utente nella directory può utilizzare questi collegamenti di accesso, indipendentemente dal fatto che sia o meno un ospite federato.

## Esperienza utente finale

Al primo accesso, gli ospiti federati verificano il proprio indirizzo e-mail e il consenso per partecipare all’organizzazione che invita. Dopo di che, effettuano l’accesso tramite l’IdP dell’azienda che invita, come i dipendenti, compreso l’accesso avviato dall’IdP.

L’immissione di un indirizzo e-mail nella pagina di accesso standard di Adobe non determina l’apertura di un account guest federato. Utilizza invece l&#39;[accesso avviato da IdP](https://helpx.adobe.com/it/business/enterprise/identity-sso/set-up-identity/idp-initiated-sso-login.html) o un collegamento di accesso dell&#39;amministratore.

Quando un indirizzo e-mail è collegato a più account Adobe, il commutatore dell’account li elenca tutti dopo l’accesso. A differenza del cambio di profilo, il cambio di account richiede la riautenticazione perché ogni account dispone di un proprio metodo di federazione o autenticazione.

## Gerarchia Global Admin Console

Solo le organizzazioni con Federated Guest Access abilitato possono aggiungere domini guest. Un dominio guest aggiunto da un&#39;organizzazione padre è visibile a tutte le organizzazioni figlio nella gerarchia. L&#39;organizzazione proprietaria può creare relazioni di trust con altre organizzazioni nella gerarchia per utilizzare il dominio come qualsiasi altro dominio registrato.

Solo una directory nella gerarchia può aggiungere un determinato dominio guest. Le organizzazioni esterne alla gerarchia non possono visualizzare o utilizzare questi domini guest, anche con relazioni di trust, e i loro utenti vengono aggiunti come ID business gestiti da Adobe o dal proprietario del dominio. Quando lo stesso indirizzo e-mail viene registrato in più organizzazioni, vengono creati account guest federati separati, in modo che gli utenti debbano passare da un account all’altro.

## Domande frequenti

**Perché non viene visualizzata la scheda Domini guest?**

Se non trovi la scheda **[!UICONTROL Domini guest]**, la tua organizzazione potrebbe non essere idonea per l&#39;accesso come ospite federato. Per essere idonei, è necessario disporre di un piano aziendale acquistato direttamente da Adobe e di almeno una directory federata attiva. Se i criteri sono soddisfatti ma la scheda non viene visualizzata, contattare il [Supporto Adobe](https://adminconsole.adobe.com/support) per richiedere l&#39;abilitazione.

**È possibile visualizzare la scheda Domini guest, ma non è possibile aggiungere il dominio desiderato. Si è verificato un errore?**

Il dominio esterno che stai tentando di aggiungere potrebbe non riuscire durante il processo di aggiunta del dominio guest per diversi motivi, tra cui:

* Il proprietario del dominio ha bloccato l&#39;accesso come ospite a tale dominio.
* Il dominio è già stato aggiunto come dominio guest in una directory all’interno dell’organizzazione.
* Il dominio è già stato aggiunto come dominio guest da un’altra organizzazione nella gerarchia di Global Admin Console.
* Dominio non valido o incompleto.

**Cosa succede se ho già aggiunto partner esterni alla mia organizzazione?**

Se hai già effettuato l’onboarding di partner esterni nella tua organizzazione, aggiorna tali account anziché creare nuovi account guest federati. In questo modo si evita la perdita di risorse o dati.

Se hai aggiunto partner esterni utilizzando i loro indirizzi e-mail originali, devi aggiornare i loro account di autenticazione. Vedi [Cambia tipo di identità dell&#39;utente](https://helpx.adobe.com/it/business/enterprise/manage-users/switch-user-identity.html).

Se hai aggiunto partner esterni come Federated ID a un indirizzo e-mail diverso con il dominio richiesto, devi aggiornare i loro indirizzi e-mail. Per ulteriori informazioni, vedere [Modifica dettagli utente](https://helpx.adobe.com/it/business/enterprise/manage-users/user-management-strategies/bulk-upload-users.html).

**Perché l&#39;assegnazione del prodotto non riesce per i miei ospiti federati?**

Solo [prodotti supportati](#supported-products) possono essere assegnati a ospiti federati. Qualsiasi altra assegnazione di prodotto genera uno stato di provisioning **[!UICONTROL nessun accesso]** per i guest federati.

Per verificare lo stato di provisioning completo per tutti gli utenti, scarica il rapporto sullo stato della licenza:

1. Accedi a [Adobe Admin Console](https://adminconsole.adobe.com/) e passa a **[!UICONTROL Utenti]**.
1. Select **[!UICONTROL Altre opzioni (...)]**, quindi selezionare **[!UICONTROL Rapporto stato licenza]**.

**Il proprietario del dominio ha appena revocato l&#39;accesso al dominio ospite. Cosa succederà?**

* Quando il proprietario del dominio blocca l’accesso al dominio guest per il dominio registrato, non è più possibile utilizzare tale dominio guest per l’accesso come ospite federato.
* Non è possibile aggiungere nuovi ospiti federati con quel dominio guest.
* I tuoi ospiti federati esistenti con quel dominio guest si trovano nello stato *ospite federato revocato*. In questo stato, ai guest federati revocati viene impedito di accedere ai propri account. Tutti i diritti precedentemente assegnati a loro vengono inseriti in uno stato di provisioning **[!UICONTROL nessun accesso]**.
* Quando il proprietario del dominio ripristina l’accesso al dominio guest, i guest federati revocati in precedenza vengono riattivati. Ogni ospite federato può accedere ancora una volta e lo stato di provisioning dei diritti viene aggiornato a **[!UICONTROL completato]**, consentendo l&#39;utilizzo continuo dei prodotti assegnati.

**Posso usare UMAPI per gestire i guest federati?**

Sì, tutte le funzionalità di gestione degli utenti esistenti si applicano ai guest federati. Per verificare se un utente è un ospite federato, aggiungi `federatedGuestInfo=true` alla richiesta e acconsenti al recupero di questi dettagli aggiuntivi.

**Sono un ospite federato, ma non posso accedere al mio account ospite federato.**

Prima di poter accedere al tuo account guest federato, devi completare il flusso di verifica una tantum.

Non puoi accedere a un account guest federato immettendo il tuo indirizzo e-mail direttamente nelle pagine di accesso standard di Adobe. Utilizza invece uno dei metodi seguenti:

* Tramite il portale IdP o la Intranet dell’organizzazione (se configurato dall’amministratore)
* Utilizzando un collegamento di accesso fornito dall’amministratore
* Accesso a un altro account (Business/Personale) collegato all&#39;e-mail, quindi utilizzo del commutatore di account per accedere all&#39;account ospite federato

**Sono un proprietario del dominio e non desidero che altri utenti utilizzino il dominio registrato come dominio guest.**

Contatta il [Supporto Adobe](https://adminconsole.adobe.com/support). Adobe aggiorna l’impostazione per tuo conto e la modifica viene applicata per ciascun dominio.

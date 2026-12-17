---
title: Applicazione del dominio per l'autenticazione con restrizioni
description: Scopri come applicare i domini in Adobe Admin Console. Limita i domini e-mail dell’organizzazione al provider di identità e impedisci la creazione di Adobe ID personali.
feature-set: Experience Cloud Services
solution: Admin Console
feature: Admin Console
autotag-review: '2026-12-11T09:42:51.241Z'
TQID: 'https://experienceleague.adobe.com/KJXHYkAi-FAPea2M5Qdq-ketR53WBAnzT5--tbvzupE'
product_v2:
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
feature_v2:
  - id: dab36b01-8bfa-48f3-8392-626455a058e6
    internal-label: Experience Cloud services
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
source-git-commit: 7a975ad758a9385977470ea96d2ff3079e94cc16
workflow-type: tm+mt
source-wordcount: '380'
ht-degree: 0%
---

# Applicazione del dominio per l&#39;autenticazione con restrizioni

L’applicazione del dominio limita gli indirizzi e-mail dell’organizzazione al sistema di identità gestito dall’organizzazione in Adobe Admin Console. Con l’applicazione del dominio, gli amministratori possono impedire agli utenti di creare account Adobe ID personali tramite e-mail di lavoro, il che offre all’organizzazione maggiore controllo e visibilità e riduce i rischi per la sicurezza.

## Vantaggi della limitazione dei domini

L’imposizione del dominio offre diversi vantaggi:

- **Blocca la creazione di nuovi account Adobe ID:** limita gli account personali che utilizzano le e-mail aziendali.
- **Crea un flusso di lavoro di accesso coerente:** Invia tutti gli accessi tramite il provider di identità dell&#39;organizzazione.
- **Limita account utente e profili:** Rimuovi account shadow e duplicati.
- **Migliora la collaborazione tra gli utenti finali:** mantieni la condivisione delle risorse all&#39;interno dell&#39;ambiente gestito.
- **Blocca l&#39;acquisto di software per uso personale:** Interrompere gli acquisti non autorizzati effettuati tramite e-mail aziendali.

## Gestire l’imposizione del dominio

L’imposizione del dominio è attivata per impostazione predefinita per le directory Enterprise e Federated appena create. Gli amministratori possono utilizzare l’imposizione del dominio per:

- Limita la creazione di account Adobe ID nei domini di proprietà dell’organizzazione.
- Sposta gli utenti Adobe ID esistenti in account Enterprise ID o Federated ID, che richiedono l’accesso sicuro per la licenza e l’archiviazione.
- Genera report degli utenti che hanno account Adobe ID sui domini imposti.
- Richiedi che gli account Adobe ID esistenti vengano modificati in un indirizzo e-mail personale.

## Best practice per l’applicazione del dominio

Configura i domini e le directory in modo che corrispondano ai requisiti di autenticazione e sicurezza dell’organizzazione.

**Collegare i domini alle directory:** Per impedire agli utenti di un dominio di creare account o di utilizzare l&#39;e-mail dell&#39;organizzazione per scopi personali, [collegare il dominio a una directory in cui è abilitata l&#39;imposizione del dominio](https://helpx.adobe.com/it/business/enterprise/directories-domains-access/directories-and-domains/add-domains-to-directories.html).

**Trasferisci domini in una directory diversa:** Per consentire l&#39;uso personale della posta elettronica dell&#39;organizzazione in uno o più domini, [trasferisci i domini in una directory di destinazione](https://helpx.adobe.com/it/business/enterprise/directories-domains-access/directories-and-domains/move-domains-across-directories.html), quindi disattiva l&#39;imposizione del dominio per tale directory.

**Consenti creazione account automatica:** Per consentire agli utenti di creare un Federated ID con un solo indirizzo e-mail, abilitare sia l&#39;imposizione del dominio che la [creazione account automatica](https://helpx.adobe.com/it/business/enterprise/directories-domains-access/directories-and-domains/enable-automatic-account-creation.html).

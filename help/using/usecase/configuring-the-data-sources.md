---
product: adobe campaign
title: Configurazione delle origini dati
description: Scopri come configurare l’origine dati per il caso d’uso avanzato del percorso
badge: label="Legacy" type="Informative"
feature: Journeys
role: User
level: Intermediate
exl-id: 2cfa4397-fe8f-44b3-b219-2fd5d3bdd156
product_v2:
  - id: cf67d108-ecf9-4fde-af49-3a3c39083bc8
    internal-label: Journey Orchestration
feature_v2:
  - id: 7de3230f-9523-5ba5-8d5c-2313288b27ef
    internal-label: Journeys
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 214d784f146c88c6a0ac4985ddfbf725a416a046
workflow-type: tm+mt
source-wordcount: '498'
ht-degree: 24%
---
# Configurazione delle origini dati {#concept_vml_hdy_w2b}


>[!CAUTION]
>
>**Stai cercando Adobe Journey Optimizer**? Fai clic [qui](https://experienceleague.adobe.com/it/docs/journey-optimizer/using/ajo-home){target="_blank"} per la documentazione di Journey Optimizer.
>
>
>_Questa documentazione fa riferimento ai precedenti materiali su Journey Orchestration, che è stato sostituito da Journey Optimizer. In caso di domande sull’accesso a Journey Orchestration o Journey Optimizer, contatta il team del tuo account._


Nel nostro caso d’uso, vogliamo utilizzare i dati di personalizzazione per i nostri messaggi. Dobbiamo anche verificare se la persona è un membro fedeltà e non è stata contattata nelle ultime 24 ore. Queste informazioni vengono memorizzate nel database Profilo cliente in tempo reale. L&#39;**utente tecnico** deve configurare l&#39;origine dati di Adobe Experience Platform per recuperare tali campi.

Per ulteriori informazioni sulla configurazione dell&#39;origine dati, consultare [questa pagina](../datasource/about-data-sources.md).

1. Nel riquadro dei menu, selezionare **[!UICONTROL Admin]**. Nella sezione **[!UICONTROL Data sources]**, fare clic su **[!UICONTROL Manage]**.
1. Seleziona l’origine dati integrata di Adobe Experience Platform.

   ![](../assets/journey23.png)

1. Nei campi del gruppo preconfigurato, verifica che siano selezionati i campi seguenti:

   * _persona > nome > nome_
   * _persona > nome > cognome_
   * _e-mail personale > indirizzo_

1. Fai clic su **[!UICONTROL Add a New Field Group]**, seleziona uno schema **[!UICONTROL Profiles]** e aggiungi il campo **Membro fedeltà** per la condizione. Il campo **Membro fedeltà** è un campo personalizzato ed è stato aggiunto in XDM: &quot;_customer > marlton > loyaltyMember&quot;

   ![](../assets/journeyuc2_6.png)

1. Fai clic su **[!UICONTROL Add a New Field Group]**, seleziona uno schema **[!UICONTROL ExperienceEvent]** e scegli i campi necessari per la nostra condizione sul numero di messaggi inviati in un determinato periodo: _timestamp_ per la data e _directMarketing > invii > valore_ per il numero di messaggi inviati.

   ![](../assets/journeyuc2_7.png)

1. Fai clic su **[!UICONTROL Save]**.

Dobbiamo anche verificare se la persona ha una prenotazione nel sistema di prenotazione dell’hotel. L&#39;**utente tecnico** deve configurare una seconda origine dati per recuperare questo campo.

1. Nell&#39;elenco delle origini dati fare clic su **[!UICONTROL Add]** per aggiungere una nuova origine dati esterna per definire la connessione al sistema di prenotazione dell&#39;hotel.

   ![](../assets/journeyuc2_9.png)

1. Immettere un nome per l&#39;origine dati e l&#39;URL del servizio esterno, ad esempio: _https://marlton.com/reservation_

   >[!CAUTION]
   >
   >Per motivi di sicurezza, è consigliabile utilizzare HTTPS.

1. Imposta l’autenticazione in base alla configurazione del servizio esterno: **[!UICONTROL No authentication]**, **[!UICONTROL Basic]**, **[!UICONTROL Custom]** o **[!UICONTROL API key]**. Nel nostro esempio, scegliamo &quot;Base&quot; per il tipo e specifichiamo il nome utente e la password per la chiamata API.

   ![](../assets/journeyuc2_10.png)

1. Fare clic su **[!UICONTROL Add a New Field Group]** per definire le informazioni da recuperare e i parametri API. Nel nostro esempio, esiste un solo parametro (l’ID), pertanto è necessario creare un gruppo di campi con le seguenti informazioni:

   * **[!UICONTROL Method]**: seleziona il metodo POST o GET. Nel nostro caso, scegliamo il metodo GET.
   * **[!UICONTROL Response Payload]**: fare clic all&#39;interno del campo **[!UICONTROL Payload]** e incollare un esempio del payload. Verifica la correttezza dei tipi di campi. Ogni volta che viene chiamata l’API, il sistema recupera tutti i campi inclusi nell’esempio di payload. Nel nostro esempio, il payload contiene solo lo stato della prenotazione:

   ```
   {
       "reservation" : true
   }
   ```

   * **[!UICONTROL Dynamic Values]**: immetti il parametro corrispondente alla chiave utilizzata per identificare ogni cliente, &quot;id&quot; nel nostro esempio. Il valore di questo parametro verrà definito nel percorso.

   ![](../assets/journeyuc2_11.png)

1. Fai clic su **[!UICONTROL Save]**.

   Le origini dati sono ora configurate e pronte per essere utilizzate nel percorso.

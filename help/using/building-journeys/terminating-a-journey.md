---
product: adobe campaign
title: Conclusione di un percorso
description: Scopri come terminare un percorso
badge: label="Legacy" type="Informative"
feature: Journeys
role: User
level: Intermediate
exl-id: 2d1b9d6b-0a53-436c-b251-ce77cb931aaa
source-git-commit: 214d784f146c88c6a0ac4985ddfbf725a416a046
workflow-type: tm+mt
source-wordcount: '412'
ht-degree: 18%
---
# Conclusione di un percorso


>[!CAUTION]
>
>**Stai cercando Adobe Journey Optimizer**? Fai clic [qui](https://experienceleague.adobe.com/it/docs/journey-optimizer/using/ajo-home){target="_blank"} per la documentazione di Journey Optimizer.
>
>
>_Questa documentazione fa riferimento ai precedenti materiali su Journey Orchestration, che è stato sostituito da Journey Optimizer. In caso di domande sull’accesso a Journey Orchestration o Journey Optimizer, contatta il team del tuo account._


Le opzioni **[!UICONTROL Stop]** e **[!UICONTROL Close to new entrances]** consentono di terminare **live** percorsi. La chiusura di un percorso comporta **il blocco dell&#39;arrivo di nuovi clienti nel percorso** e la possibilità per i clienti che sono già entrati nel percorso di sperimentarlo fino alla fine. Si tratta del metodo più consigliato per porre fine a un percorso in quanto offre la migliore esperienza per i clienti. L&#39;arresto di un percorso comporta che le persone che sono già entrate in un percorso siano tutte fermate nel loro avanzamento. Il percorso è spento.

>[!NOTE]
>
>Non è possibile riprendere un percorso chiuso o interrotto.
>
>Il concetto di fine percorso è descritto in questa [sezione](../building-journeys/journey.md#ending_a_journey).

## Chiusura di un percorso

È possibile chiudere un percorso manualmente per garantire che i clienti che hanno già inserito il percorso possano completare il percorso ma che i nuovi utenti non siano in grado di accedere al percorso.

Quando viene chiuso, un percorso avrà lo stato **[!UICONTROL Closed (no entrance)]**. Dopo il timeout globale predefinito di 30 giorni, il percorso passerà allo stato **Completato**. Consulta questa [sezione](../building-journeys/changing-properties.md#entrance).

Impossibile riavviare o eliminare una versione di percorso chiusa. Puoi crearne una nuova versione o duplicarla. È possibile eliminare solo i percorsi finiti.

È possibile chiudere un percorso facendo clic su **[!UICONTROL Close to new entrances]** mentre si passa il puntatore del mouse su un percorso nell&#39;elenco dei percorsi.

![](../assets/do-not-localize/journey-finish-quick-action.png)

È inoltre possibile:

1. In **[!UICONTROL Home]**, fare clic sul percorso che si desidera chiudere.
1. In alto a destra, fai clic sulla freccia giù.

   ![](../assets/finish_drop_down_list.png)

1. Fai clic su **[!UICONTROL Close to new entrances]**. Viene visualizzata una finestra di dialogo.
1. Fai clic su **[!UICONTROL Close to new entrances]** per confermare.

## Interruzione di un percorso

È possibile interrompere un percorso quando si è verificata un&#39;emergenza e tutte le operazioni di elaborazione devono essere terminate immediatamente in un percorso.

Impossibile riavviare una versione del percorso interrotta.

Quando viene interrotto, un percorso avrà lo stato **[!UICONTROL Stopped]**.

È possibile arrestare un percorso (ad esempio se un addetto marketing si rende conto che il percorso esegue il targeting del pubblico errato o che un&#39;azione personalizzata che prevede di inviare messaggi non funziona correttamente...) facendo clic su **[!UICONTROL Stop]** mentre si passa il puntatore del mouse su un percorso nell&#39;elenco dei percorsi.

![](../assets/do-not-localize/journey-stop-quick-action.png)

È inoltre possibile:

1. In **[!UICONTROL Home]**, fare clic sul percorso che si desidera interrompere.
1. In alto a destra, fai clic sulla freccia giù.

![](../assets/finish_drop_down_list.png)

1. Fai clic su **[!UICONTROL Stop]**. Viene visualizzata una finestra di dialogo.
1. Fai clic su **[!UICONTROL Stop]** per confermare.

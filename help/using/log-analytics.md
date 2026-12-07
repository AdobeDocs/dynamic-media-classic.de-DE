---
title: Anmelden bei Adobe Analytics
description: Erfahren Sie, wie Sie sich von Adobe Dynamic Media Classic aus bei Adobe Analytics anmelden.
contentOwner: Rick Brough
content-type: reference
products: SG_EXPERIENCEMANAGER/Dynamic-Media-Classic
geptopics: SG_SCENESEVENONDEMAND_PK/categories/adobe_analytics_instrumentation_kit
feature: Dynamic Media Classic
role: Developer,Admin,User
exl-id: 261b8f7c-c61c-4ce3-b9dc-8549347aca2e
topic: Integrations, Development
level: Experienced
autotag-review: '2026-05-13T19:52:50.845Z'
TQID: 'https://experienceleague.adobe.com/llwbODw-3hpZraR8fGPHQ-tCXMuTJsJmir-0kfico00'
product_v2:
  - id: beaff0dd-a904-4c6b-8290-b527cd877d75
    internal-label: Dynamic Media Classic
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
source-git-commit: b6221d5efb5aecba4c9081939487591676dd3d23
workflow-type: tm+mt
source-wordcount: '856'
ht-degree: 0%
---
# Anmelden bei Adobe Analytics{#log-in-to-adobe-analytics}

Vergewissern Sie sich, dass Sie Mitglied der Zugriffsgruppe für Webdienste in Adobe Analytics sind. Führen Sie diesen Schritt aus, bevor Sie sich anmelden, um Adobe Analytics-Berichte zu konfigurieren und Adobe Analytics-Berichtsvariablen mit Adobe Dynamic Media Classic-Ereignissen abzugleichen. Mitglieder dieser Gruppe können auf alle Berichte in den angegebenen Report Suites zugreifen. Führen Sie diese Aktion mithilfe der Experience Cloud Web Services-API aus, unabhängig von den in der Benutzeroberfläche konfigurierten Berechtigungen. Um ein Mitglied zur Gruppe hinzuzufügen, navigieren Sie in Adobe Analytics zu **[!UICONTROL Admin Tools]** > **[!UICONTROL User Management]** > **[!UICONTROL Gruppen bearbeiten]**.

Bei der Anmeldung haben Sie die Möglichkeit, Ihre Experience Cloud-Organisations-ID einzugeben, um die neueste Videoanalyseimplementierung zu verwenden. Wenn Sie Ihre ID nicht eingeben möchten, funktioniert die Videoberichte weiterhin. Es kann jedoch dazu führen, dass die Daten nicht korrekt mit anderen Daten für diesen Client außerhalb von Adobe Dynamic Media Classic integriert werden.

>[!NOTE]
>
>Wenn Ihr Adobe Analytics-Konto zur Anmeldung zur Adobe IMS-basierten Authentifizierung (Identity Management-System) migriert wurde, funktioniert die Eingabe der direkten Anmeldeinformationen nicht.

## Anmelden bei Adobe Analytics von Adobe Dynamic Media Classic aus {#log-in-to-analytics-from-dmc}

Integrieren von Dynamic Media Classic mit Adobe Analytics OAuth. Die Adobe Analytics OAuth-Integration mit Dynamic Media Classic wird in der Regel nur einmal pro Benutzerin bzw. Benutzer durchgeführt.

1. Zugriff auf [Adobe Developer Console](https://developer.adobe.com/console). Stellen Sie sicher, dass Ihr Konto über Administratorberechtigungen für die Organisation verfügt, für die die Integration erforderlich ist.
1. Wählen Sie rechts oben auf der Startseite aus der Dropdown-Liste das entsprechende Unternehmen aus. (Der folgende Screenshot dient nur zu Informationszwecken. Der tatsächlich ausgewählte Firmenname kann variieren.)

   ![Neues Projekt erstellen](assets/analytics-oauth1.png)

1. Select bietet eine der folgenden Optionen:

   * Wählen Sie oben auf der Seite auf der Registerkarte **[!UICONTROL Startseite]** die Option **[!UICONTROL Neues Projekt erstellen]**.
   * Wählen Sie oben auf der Seite die Registerkarte **[!UICONTROL Projekte]** aus. Wählen Sie in der rechten Ecke der Seite **[!UICONTROL Neues Projekt erstellen]**.

1. Wählen Sie auf der Projektseite **[!UICONTROL API hinzufügen]** aus.
1. Wählen Sie auf der Seite **[!UICONTROL API hinzufügen]** **[!UICONTROL Adobe Analytics]** aus.
1. Klicken Sie unten rechts auf der Seite auf **[!UICONTROL Weiter]**.

   ![API hinzufügen](assets/analytics-oauth2.png)

1. Wählen Sie auf der Seite **[!UICONTROL `Configure API`]** **[!UICONTROL BENUTZERAUTHENTIFIZIERUNG OAuth]** aus.
1. Klicken Sie unten rechts auf der Seite auf **[!UICONTROL Weiter]**.
1. Wählen Sie auf der Seite **[!UICONTROL `Configure API`]** **[!UICONTROL OAUTH 2.0 Web]** aus.
1. Geben Sie im Textfeld **[!UICONTROL Standard-Umleitungs-URI]** den folgenden Pfad genau wie abgebildet ein:

   `https://exploreadobe.com/dynamic-media-upgrade/`

1. Geben Sie im Textfeld **[!UICONTROL Umleitungs-URI-Muster]** den folgenden Pfad genau wie abgebildet ein:

   `https://exploreadobe\.com/dynamic-media-upgrade/`

1. Klicken Sie unten rechts auf der Seite auf **[!UICONTROL Konfigurierte API speichern]**.
1. Wählen Sie im Navigationsbereich links auf der Adobe Analytics-Seite unter **[!UICONTROL Anmeldedaten]** die Option **[!UICONTROL OAuth Web]** aus.
1. Gehen Sie unter **[!UICONTROL Anmeldedaten]** wie folgt vor:
   * Wählen Sie unter **[!UICONTROL Client-ID]** **[!UICONTROL Kopieren]**, um den Wert zu kopieren. Sie benötigen diesen Wert für die nachfolgende Analytics-Konfiguration im Dynamic Media Classic-Desktop-Programm.
   * Wählen Sie unter **[!UICONTROL Client-Geheimnis]** die Option **[!UICONTROL Client-Geheimnis abrufen]**, um den zugehörigen Wert anzuzeigen. Select **[!UICONTROL Kopieren]**, um den Wert zu kopieren. Sie benötigen diesen Wert für die nachfolgende Adobe Analytics-Konfiguration im Dynamic Media Classic-Desktop-Programm.

## Konfigurieren von Adobe Analytics in Adobe Dynamic Media Classic {#configure-analytics-in-dmc}

>[!NOTE]
>
>Nach der Erstkonfiguration von Adobe Analytics in Dynamic Media Classic müssen Sie die Konfiguration nur noch im folgenden Fall wiederholen:
>
>* In Analytics wird ein neuer Bericht hinzugefügt, und der/die Benutzende möchte beginnen, Daten an diesen neuen Bericht zu senden.
>* Der Trackingserver wird in Adobe Analytics aktualisiert.
>* In einem Bericht wird eine neue Tracking-Variable eingeführt, und Sie möchten eine bestimmte Viewer-Variable in der Dynamic Media Classic-Benutzeroberfläche mit dieser neuen Analytics-Variablen verknüpfen.
>

1. Wechseln Sie oben rechts im Adobe Dynamic Media Classic-Desktop-Programm zu **[!UICONTROL Einrichtung]** > **[!UICONTROL Anwendungseinstellungen]**.
1. Wählen Sie im linken Bedienfeld unter **[!UICONTROL Anwendungseinrichtung]** **[!UICONTROL Adobe Analytics]** aus.
1. Wählen Sie auf der Seite **[!UICONTROL Adobe Analytics-Konfiguration]** **[!UICONTROL Adobe Analytics-Anmeldung]** aus.
1. Fügen Sie im Dialogfeld **[!UICONTROL Adobe Analytics-Anmeldung]** in das Feld **[!UICONTROL CLIENT-ID]** und das Feld **[!UICONTROL CLIENT-GEHEIMNIS]** die entsprechenden Werte ein, die Sie zuvor kopiert haben.
1. Wählen Sie unten rechts im Dialogfeld die Option **[!UICONTROL Anmelden]** aus und melden Sie sich bei Adobe IMS (Identity Management Services) an.

   Bei erfolgreicher Anmeldung wird erneut das Dialogfeld &quot;Adobe Analytics-Anmeldung“ zusammen mit der Dropdown-Liste **[!UICONTROL UNTERNEHMEN]** angezeigt, in der die Unternehmen aufgeführt sind, die Ihnen zur Verfügung stehen.

1. Wählen Sie aus der Dropdown-Liste **[!UICONTROL UNTERNEHMEN]** eine Firma aus.

   Nachdem Sie ein Unternehmen ausgewählt haben, wird die Dropdown-Liste **[!UICONTROL SUITES]** angezeigt, in der die für das ausgewählte Unternehmen verfügbaren Report Suites aufgeführt sind.

1. Wählen Sie aus der Dropdownliste **[!UICONTROL SUITES]** eine Report Suite aus.

   >[!NOTE]
   >
   >Standardmäßig muss der/die Benutzende wissen, dass die Dropdown-Listen **[!UICONTROL UNTERNEHMEN]** und **[!UICONTROL SUITES]** leer sind. Daher muss der Benutzer einen Wert aus jeder Liste auswählen.

1. Select **[!UICONTROL OK]**, damit Sie die Konfiguration speichern können.

   >[!NOTE]
   >
   >Das Feld **[!UICONTROL Adobe Analytics-Server]** wird mit einem vorgeschlagenen Tracking-Server eines Drittanbieters ausgefüllt, der Ihrem Analytics-Namespace entspricht, wenn Sie **[!UICONTROL OK]** auswählen. Wenn Sie einen anderen Tracking-Server verwenden, aktualisieren Sie ihn in diesem Feld, um Datenverlust zu vermeiden.

1. Klicken Sie unten links auf der Seite &quot;Adobe Analytics-Konfiguration“ auf **[!UICONTROL Speichern]**, um sicherzustellen, dass die Adobe Analytics-Kontokonfiguration aktualisiert wird.

>[!MORELIKETHIS]
>
>* [Adobe Analytics-Berichte konfigurieren](configuring-analytics-reports.md#configuring_adobe_analytics_reports)

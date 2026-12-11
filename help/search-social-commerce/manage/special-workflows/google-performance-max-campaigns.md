---
title: Implementar [!DNL Google Ads] campañas de rendimiento máximo
description: Obtenga información acerca del flujo de trabajo para configurar [!DNL Google Ads] campañas de rendimiento máximo.
exl-id: 4208774c-e4dd-499d-987e-933fe073c04f
feature: Search Campaign Management
TQID: 'https://experienceleague.adobe.com/2vNnyo0W66ZuIZ3cY1nlSYWTjEPOiNXkc-ppbuxNMnI'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 88213dbad1b6f889b39a9e2bcdd5aa7b839df4e3
workflow-type: tm+mt
source-wordcount: '334'
ht-degree: 0%
---
# Implementar [!DNL Google Ads] campañas de rendimiento máximo

En [!DNL Google Ads] campañas con rendimiento máximo, no se configuran grupos de anuncios, anuncios ni palabras clave. En su lugar, en la configuración de la campaña debe especificar uno o más grupos de recursos, que incluyen titulares, descripciones e imágenes cargadas, logotipos y [!DNL YouTube videos]. [!DNL Google Ads] combina automáticamente los recursos para publicar anuncios basados en el canal (como [!DNL YouTube], [!DNL Gmail] o [!DNL Search]).

Puede ver sus campañas Máximo rendimiento existentes, con datos de rendimiento en formato de tabla y gráfico de tendencias, en la vista [!UICONTROL Manage] > [!UICONTROL Campaigns]. Los datos de rendimiento de nivel de campaña también están disponibles en los informes y en Adobe Analytics (para anunciantes con una [integración de Analytics](/help/integrations/analytics/overview.md)). Los datos de rendimiento del grupo de recursos están disponibles en &quot;[[!UICONTROL Google Asset Group Performance Report]](/help/search-social-commerce/reports/management/specialty/google-asset-group-performance-report.md)&quot;. Para ver los datos de rendimiento de las campañas Máximo rendimiento de [!DNL Analytics], la campaña debe usar el [código de seguimiento de ID de AMO actualizado](https://experienceleague.adobe.com/en/docs/analytics/components/dimensions/amo-id#dimension-items) (que realiza el seguimiento del ID de campaña y el ID de grupo de anuncios).

>[!NOTE]
>
>* Puede cargar imágenes y logotipos o seleccionarlos en su [!UICONTROL Asset Library]. No se admiten vínculos a [!DNL Google Merchant Center] fuentes de productos.
>* Solo están disponibles las configuraciones necesarias. Para obtener una configuración opcional, inicie sesión en el editor [!DNL Google Ads].
>* La compatibilidad con la lista de grupos no está disponible. Para administrar y ver los datos de los grupos de listas, inicie sesión en el editor [!DNL Google Ads].

## Pasos para configurar [!DNL Google Ads] campañas de rendimiento máximo

Puede configurar las campañas Máximo rendimiento de forma individual desde la vista [!UICONTROL Manage] > [!UICONTROL Campaigns].

1. [Crear una campaña](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-create) con **[!UICONTROL Campaign Type]** establecido en **[!UICONTROL Performance Max]** en la ficha [!UICONTROL Basic Settings].

   Especifique la configuración en las fichas [!UICONTROL Campaign Details], [!UICONTROL Budget Options], [!UICONTROL Campaign Targeting] y [!UICONTROL URL Options]. En la ficha [!UICONTROL Additional Campaign Information], si lo desea, escriba **[!UICONTROL Negative Keywords]**, escriba **[!UICONTROL Negative Websites]** o anule las opciones de **[!UICONTROL Campaign Tracking]**.

1. En la sección [!UICONTROL Asset Groups] de la configuración de la campaña, cree grupos de recursos y especifique los recursos de la campaña:

   1. Especifique la configuración del primer grupo de recursos, incluidas imágenes, logotipos y vídeos [!DNL YouTube] opcionales. Puede cargar imágenes y logotipos o seleccionarlos en su [!UICONTROL Asset Library]; en el caso de los vídeos, puede introducir direcciones URL o seleccionar vídeos en su [!UICONTROL Asset Library].

      Consulte [descripciones de la configuración del grupo de recursos](/help/search-social-commerce/manage/campaigns/campaign-settings-google.md) para conocer los requisitos y especificaciones.

   1. Añada grupos de recursos adicionales según sea necesario.

1. Haga clic en **[!UICONTROL Review and Save]**, revise la configuración y haga clic en **[!UICONTROL Create]**.

1. (Opcional) Añada la campaña a un portafolio híbrido para la optimización.

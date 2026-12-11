---
title: Implementar [!DNL Google Ads] anuncios dinámicos de búsqueda
description: Obtenga información acerca del flujo de trabajo para configurar [!DNL Google Ads] anuncios dinámicos de búsqueda.
exl-id: 69e5069f-3f82-4ee3-841a-0c1292677223
feature: Search Campaign Management
TQID: 'https://experienceleague.adobe.com/2HsYFUdcvlEr9-LZHMtgS07jZ5A0DOMEj-byGZlf6aE'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 88213dbad1b6f889b39a9e2bcdd5aa7b839df4e3
workflow-type: tm+mt
source-wordcount: '599'
ht-degree: 0%
---
# Implementar [!DNL Google Ads] anuncios dinámicos de búsqueda

*[!DNL Google Ads]campañas de solo búsqueda con solo seguimiento a nivel creativo o de palabras clave y nivel creativo*

Los anuncios dinámicos de búsqueda utilizan contenido del sitio web, en lugar de palabras clave, para decidir cuándo mostrar los anuncios. Puede definir las páginas de los sitios web cuyo contenido se utiliza para segmentar los anuncios dinámicos de búsqueda configurando objetivos de búsqueda dinámicos independientes para el grupo de anuncios o eligiendo una configuración de nivel de campaña para segmentar los anuncios mediante el contenido del sitio web.

Puede configurar anuncios dinámicos de búsqueda ya sea de forma individual o mediante hojas de edición por lotes. Las siguientes instrucciones incluyen vínculos para crear entidades individuales.

## Pasos para configurar [!DNL Google Ads] anuncios dinámicos de búsqueda

1. [Crear una campaña](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-create) para anuncios dinámicos de búsqueda:

   1. En la ficha [!UICONTROL Budget Options], establezca inicialmente el presupuesto de la campaña en el 10% del gasto diario en campañas de búsqueda.

      Más tarde, puede aumentar el presupuesto después de que los anuncios demuestren su valor.

   1. (Si desea que [!DNL Google Ads] muestre sus anuncios dinámicos de búsqueda basados en el contenido de su sitio web) Especifique el dominio raíz en **[!UICONTROL Website Domain]** y el idioma para el dominio en **[!UICONTROL DSA Language]** en la ficha [!UICONTROL DSA Options].

      >[!NOTE]
      >
      >Su dominio debe estar indexado por el índice de búsqueda orgánica [!DNL Google Ads] para ser segmentado. Además, si el dominio contiene páginas en varios idiomas y desea segmentarlas todas, cree una campaña independiente para cada idioma.

      Si no utiliza el dominio del sitio web para segmentar los anuncios, cree objetivos de búsqueda dinámica (consulte el paso 4) para cada grupo de anuncios. Puede crear los destinos [individualmente](/help/search-social-commerce/targeting/dynamic-search-target-manage.md#auto-target-create) o mediante [hojas de edición masiva](/help/search-social-commerce/set-up/bulksheets/about.md).

   1. En la ficha [!UICONTROL Basic Settings], establezca **[!UICONTROL Campaign Type]** en **[!UICONTROL Search Network Only]** (no la red de visualización).

   1. (Opcional) Excluya las palabras clave de **[!UICONTROL Negative Keywords]** en la ficha [!UICONTROL Additional Campaign Information].

   1. (Opcional) Configure un(a) **[!UICONTROL Tracking Template]** de nivel de campaña en la ficha [!UICONTROL URL Options], que anula la plantilla de seguimiento de nivel de cuenta, pero que se puede sobrescribir en los niveles inferiores.

      (Anunciantes con Adobe Analytics sin seguimiento del lado del servidor) Para incluir el seguimiento de la fuente de datos de Search, Social y Commerce en [!DNL Analytics], agregue el código de seguimiento de ID de AMO al nivel de cuenta [!UICONTROL Landing Page Suffix], que adjunta el código a la dirección URL final. Los sufijos de nivel inferior anulan el sufijo de nivel de cuenta, por lo que debe incluir el ID de AMO en cualquier sufijo de anulación. Consulte &quot;[Adobe Advertising ID usados por [!DNL Analytics]](/help/integrations/analytics/ids.md)&quot;.

1. [Cree un grupo de anuncios](/help/search-social-commerce/manage/ad-groups/ad-group-manage.md#ad-group-create) dentro de la campaña, incluidos los pasos siguientes:

   1. En la ficha [!UICONTROL Ad Group Details], establezca **[!UICONTROL Ad Group Type]** en **[!UICONTROL Search Dynamic]**.

   1. En la ficha [!UICONTROL Budget Options], establezca el valor predeterminado **[!UICONTROL Bid]** para todos los anuncios.

      Si se configuran, se puede anular la oferta predeterminada para destinos de búsqueda dinámica concretos.

   1. (Opcional) Configure un **[!UICONTROL Tracking Template]** de nivel de grupo de anuncios en la ficha [!UICONTROL URL Options], que anula cualquier plantilla de seguimiento en niveles superiores, pero que se puede sobrescribir en el nivel de anuncio.

1. [Cree cada anuncio de búsqueda dinámica](/help/search-social-commerce/manage/ads/ad-manage.md#ad-create) dentro del grupo de anuncios.

   Select la red, la cuenta, la campaña, el grupo de anuncios y el tipo de anuncio en [!UICONTROL Basic Settings] y, a continuación, especifique la [configuración de anuncios de búsqueda dinámica expandida](/help/search-social-commerce/manage/ads/ad-settings-google-dsa.md).

   [!DNL Google Ads] genera dinámicamente el titular, la dirección URL para mostrar y la dirección URL de la página de aterrizaje para cada anuncio. Opcionalmente, puede agregar redirecciones y seguimiento al nivel de anuncio **[!UICONTROL Tracking Template]** en [!UICONTROL Tracking URL], lo que anula las plantillas de seguimiento en niveles superiores.

1. (Obligatorio cuando no se incluyen el dominio raíz y el idioma del dominio en la ficha [!UICONTROL DSA Options] de la configuración de campaña; opcional en caso contrario) [Crear destinos de búsqueda dinámica](/help/search-social-commerce/targeting/dynamic-search-target-manage.md#auto-target-create) para el grupo de anuncios. Si lo desea, puede anular la oferta en el nivel de grupo de anuncios con ofertas en el nivel de destino.

   Los objetivos definen si la red de anuncios utiliza todas las páginas del sitio web o un subconjunto de ellas para segmentar los anuncios dinámicos de búsqueda. Para realizar el mejor seguimiento del rendimiento, configure la campaña con un grupo de anuncios por cada destino de búsqueda dinámica e incluya un grupo de anuncios que se ajuste a todos los criterios.

1. Si es necesario, [edite la configuración de la campaña](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-edit) para ajustar el presupuesto de la campaña y restringir el tráfico mediante la exclusión de palabras clave adicionales de la campaña.

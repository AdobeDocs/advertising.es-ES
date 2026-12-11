---
title: Opciones de seguimiento de conversión para Search, Social y Commerce
description: Obtenga información acerca de las opciones de seguimiento de conversión para Search, Social y Commerce.
exl-id: 263da6a4-8d72-4882-8784-290a3be6f8fa
feature: Search Tracking
TQID: 'https://experienceleague.adobe.com/Zv-ncIkpwqM24hoF9I2T8Er9Qf8R0j2fJSSk4jI7HSo'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 2206c6aa-b5c2-51b3-88e0-706d57048fe4
    internal-label: Search Tracking
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: ae9c98046013fddda4d90b2e1fc7f678049e56d6
workflow-type: tm+mt
source-wordcount: '904'
ht-degree: 0%
---
# Opciones de seguimiento de conversión para Search, Social y Commerce

Search, Social y Commerce pueden utilizar datos de conversión de los que se realiza un seguimiento de las siguientes maneras:

* **Conversiones rastreadas por Adobe Advertising:** El anunciante inserta una etiqueta de seguimiento de conversión de Adobe Advertising en cada página de conversión. La etiqueta envía los datos de conversión a un servidor de seguimiento. Puede utilizar el píxel de terceros heredado o el píxel de origen más reciente. Consulte &quot;[Comparación de cada método de seguimiento de conversión](#conversion-tracking-comparison)&quot; y &quot;[Generar e implementar una etiqueta de seguimiento de conversión de Adobe Advertising](/help/search-social-commerce/goals/conversions/conversion-tag-generate.md).&quot;

* **Conversiones de Adobe Analytics:** El anunciante usa el seguimiento de Adobe Analytics para todas las conversiones. Esta opción requiere una integración Adobe Advertising-Adobe Analytics. Consulte &quot;[Seguimiento de conversión de Adobe Analytics](conversion-tracking-analytics.md)&quot; para obtener más información.

* **[!DNL Google Analytics]conversiones:** El anunciante usa la etiqueta [!DNL Google Analytics] para realizar el seguimiento de todas las conversiones. Consulte &quot;[[!DNL Google Ads] datos de conversión en Search, Social y Commerce](google-conversion-data.md)&quot; para obtener más información sobre las conversiones que se sincronizan automáticamente.

* **[!DNL ChatGPT Ads]conversiones:** El anunciante [crea e implementa un [!DNL ChatGPT Ads] píxel](/help/search-social-commerce/goals/conversions/conversion-pixel-chatgpt-create.md) y [crea eventos de conversión](/help/search-social-commerce/goals/conversions/conversion-event-chatgpt-create.md) para la cuenta de publicidad. Las conversiones rastreadas por [!DNL ChatGPT Ads], las conversiones de clics y las conversiones de visualizaciones están disponibles en la vista [[!UICONTROL Campaigns] &#x200B;](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-view-about). Esta configuración es independiente del [seguimiento basado en sufijos de página de aterrizaje y de los [!DNL Analytics] informes](/help/search-social-commerce/manage/accounts/api-accounts/api-account-manage.md#account-details).

* **Conversiones rastreadas por el anunciante:** (solo para clientes de Search, Social y Commerce) El anunciante proporciona a Search, Social y Commerce un archivo de fuente con cualquier combinación de datos de conversión en línea y sin conexión. Consulte &quot;[Seguimiento de conversión mediante una fuente de ID de EF](feed-efid.md)&quot; y &quot;[Seguimiento de conversión mediante una fuente de ID de transacción](feed-transaction-id.md).&quot;

## Comparación de cada método de seguimiento de conversión {#conversion-tracking-comparison}

A medida que las políticas de cookies del explorador siguen siendo más estrictas, es importante comprender sus capacidades de seguimiento actuales e identificar sus mejores opciones a largo plazo.

| Método de seguimiento | Descripción | Limitaciones | Ventajas | ¿Recomendado? |
|----|----|----|----|----|
| Adobe Analytics | Los anunciantes con [Adobe Analytics para Advertising](https://experienceleague.adobe.com/docs/advertising/integrations/analytics/overview.html?lang=es) importan automáticamente sus [!DNL Analytics] eventos estándar y personalizados a Adobe Advertising para la generación de informes y la optimización. | <ul><li>[!DNL Safari] solo permite una retrospectiva de conversión de siete días, que se restablece en las visitas repetidas al sitio durante la ventana retrospectiva.</li><li> Se esperan limitaciones similares en [!DNL Chrome] en 2024.</li></ul> | <ul><li>Integración perfecta con [!DNL Analytics]</li> <li>Ver datos de búsqueda pagada en [!DNL Analytics] Analysis Workspace</li><li>Ventajas más allá de la búsqueda de pago</li></ul> | Sí |
| Adobe Advertising Pixel heredado | Los anunciantes añaden píxeles de JavaScript o imágenes de Adobe Advertising heredadas a sus páginas de conversión. El píxel se activa cuando un usuario que ha hecho clic en un anuncio llega a la página. Este método se basa en cookies de terceros. | <ul><li>[!DNL Safari] bloquea todo el seguimiento de conversión mediante este método.</li><li>Se esperan limitaciones similares en [!DNL Chrome] en 2024.</li></ul> | El píxel ya está implementado. Sin embargo, aún debe [implementar la etiqueta de asignación ITP adicional](itp-conversion-mapping-tag.md).<br><br>Recomendación: cambie al píxel de origen. | No |
| Píxel de origen de Adobe Advertising | Los anunciantes hacen lo siguiente: <ul><li>Implemente la biblioteca JavaScript para el [servicio Adobe Experience Cloud ID (ECID)](https://experienceleague.adobe.com/docs/id-service/using/intro/overview.html?lang=es) en todo el sitio.</li><li>Agregue las etiquetas Adobe Advertising [JavaScript con asignación ITP](itp-conversion-mapping-tag.md) a cualquier página que pueda ser una página de aterrizaje haciendo clic en la búsqueda (lo ideal es que esto ocurra en todas las páginas, ya que las páginas de aterrizaje pueden cambiar con el tiempo). La etiqueta permite a Adobe Advertising rastrear un evento de conversión que se produce en una página que convierte grandes cantidades en notación científica en la página de aterrizaje.</li><li>Agregue la etiqueta de seguimiento de conversión Adobe Advertising [JavaScript v3](format-conversion-tag-jsv3.md) a las páginas de conversión.</li></ul> | <ul><li>[!DNL Safari] solo permite una retrospectiva de conversión de siete días, que se restablece en las visitas repetidas al sitio durante la ventana retrospectiva.</li><li>Se esperan limitaciones similares en [!DNL Chrome] en 2022.</li></ul> | [!DNL Safari] rastrea conversiones durante la retrospectiva de siete días. Debido a que la retrospectiva se restablece en las visitas repetidas al sitio durante la ventana retrospectiva, la limitación no afecta a todos los usuarios de [!DNL Safari]. | No |
| Fuente EFID | Las cuentas de búsqueda del anunciante están configuradas para generar direcciones URL de destino o direcciones URL finales con ID únicos de Adobe Advertising (tokens). Cuando un usuario hace clic en un anuncio, Adobe Advertising crea un identificador único (`EFID`) y lo muestra al final de la dirección URL final. El sistema cliente del anunciante captura el EFID como identificador único de las conversiones resultantes del clic y lo envía a Adobe Advertising en una fuente de ingresos que incluye el EFID, la fecha de transacción y la métrica de conversión. A continuación, Adobe Advertising utiliza el EFID para hacer coincidir la conversión con el clic original. | <ul><li>El anunciante debe tener una forma de recopilar el EFID y enviar fuentes automatizadas a Adobe Advertising diariamente.</li><li>Las conversiones se pueden rastrear hasta 180 días (por Adobe Advertising) o según los límites del sistema del anunciante.</li></ul> | <ul><li>Este método utiliza datos de conversión de origen, por lo que no se ve afectado por las limitaciones de cookies de terceros.</li><li>Las conversiones en línea y sin conexión se pueden enviar en una fuente.</li><li>No se requieren cambios de código ni etiquetas para el sitio.</li></ul> | Sí |
| Fuente de ID de transacción [fuente combinada] | Los anunciantes agregan píxeles de Adobe Advertising que incluyen un parámetro para un identificador de transacción único (`ev_transid=&lt;transid&gt;`) a sus páginas web y Adobe Advertising captura el identificador de transacción único que se crea cuando se activa el píxel. El sistema cliente del anunciante también captura [!UICONTROL Transaction ID] y envía a Adobe Advertising una fuente de ingresos para las conversiones sin conexión con valores de [!UICONTROL Transaction ID] que coinciden | <ul><li>Si el anunciante utiliza el píxel heredado, que [!DNL Safari] bloquea la activación, el ID no se captura para utilizarlo con los datos sin conexión.</li><li>La fuente no está automatizada.</li></ul> | <ul><li>Si implementa el píxel de origen, [!UICONTROL Transaction ID] se captura en [!DNL Safari].</li><li>Proporciona seguimiento de eventos de conversión sin conexión/aprobados.</li></ul> | No |
| Conversiones de [!DNL Google] | Las conversiones rastreadas con etiquetas [!DNL Google Analytics] se importan automáticamente a Adobe Advertising a través de una conexión API. Cada nombre de conversión tiene un prefijo `&quot;GGL_&quot;`. | <ul><li>[!DNL Google] no suele rastrear datos sin conexión.</li><li>No se incluyen [!DNL Microsoft Advertising] conversiones.</li></ul> | [!DNL Google] usa el aprendizaje automático para extrapolar &quot;[conversiones modeladas](https://support.google.com/google-ads/answer/10081327)&quot;. | No |

<!--
| [!DNL Microsoft Advertising] Conversions | Conversions tracked with [!DNL Microsoft Advertising] universal event tags (UET) are automatically imported to Adobe Advertising via an API connection. Each conversion name has a &quot;???&quot; prefix. | [!DNL Microsoft Advertising] typically doesn't track offline data. [!DNL Google] conversions aren't included. | ?? | No |
-->

>[!MORELIKETHIS]
>
>* [Acerca de las etiquetas de seguimiento de conversión de Adobe Advertising](/help/search-social-commerce/tracking/conversion-tracking-advertising.md)
>* [Seguimiento de conversión de Adobe Analytics](/help/search-social-commerce/tracking/conversion-tracking-analytics.md)
>* [Seguimiento de conversión mediante una fuente de ID de EF](/help/search-social-commerce/tracking/feed-efid.md)
>* [Seguimiento de conversión mediante una fuente de ID de transacción](/help/search-social-commerce/tracking/feed-transaction-id.md)

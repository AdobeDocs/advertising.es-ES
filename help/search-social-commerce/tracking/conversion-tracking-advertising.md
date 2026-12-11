---
title: Acerca de las etiquetas de seguimiento de conversión de Adobe Advertising
description: Obtenga información acerca del uso de etiquetas de seguimiento de conversión de Adobe Advertising.
exl-id: 8194d5eb-9a5d-4c4e-bb02-e578ffb84d18
feature: Search Tracking
TQID: 'https://experienceleague.adobe.com/SKNAm2olxXOI-qdf67XVYpo9GtQCpQO9acywqE7YTv0'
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
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
source-git-commit: ae9c98046013fddda4d90b2e1fc7f678049e56d6
workflow-type: tm+mt
source-wordcount: '511'
ht-degree: 0%
---
# Acerca de las etiquetas de seguimiento de conversión de Adobe Advertising

Adobe Advertising realiza un seguimiento de las conversiones resultantes de los clics en las publicidades mediante las etiquetas de seguimiento de conversión de Adobe Advertising que se insertan en las páginas web que se abren cuando se produce un evento de conversión, como una página de &quot;éxito&quot;. Las etiquetas incluyen información incrustada para enviar los datos de transacción, junto con la cookie de Adobe Advertising del usuario, a un servidor de seguimiento, desde el cual la transacción se acredita al clic o impresión correspondientes del anuncio (según la configuración de atribución de conversión del anunciante).

Puede [generar etiquetas de seguimiento de conversión](/help/search-social-commerce/goals/conversions/conversion-tag-generate.md) en Search, Social y Commerce o mediante etiquetas en Adobe Experience Platform (anteriormente conocido como Adobe Experience Platform Launch).

>[!NOTE]
>
>Si el usuario no tiene una cookie válida, Adobe Advertising no informa de la conversión.

Para cada conjunto de métricas de conversión que desee rastrear, debe crear e implementar una etiqueta de conversión independiente. Puede generar cualquiera de los siguientes tipos de etiquetas de conversión.

* (Recomendado) Las etiquetas de JavaScript (versión 3 o 2), que no son visibles en las páginas web.

* Las etiquetas de imagen de HTML muestran imágenes transparentes de 1 píxel x 1 píxel (píxeles), que son invisibles para los usuarios finales, en las páginas web. Utilice etiquetas de imagen únicamente cuando la empresa tenga una política de no utilizar etiquetas de JavaScript.

Para obtener más información sobre las diferencias entre los tipos de etiquetas, consulte &quot;[preguntas frecuentes sobre las etiquetas de seguimiento de conversión de Advertising Cloud](/help/search-social-commerce/tracking/faqs-conversion-page-view-tracking-tags.md)&quot;.

>[!NOTE]
>
>* Esta función no agrega etiquetas de imagen ni de JavaScript a las páginas web del anunciante. Las etiquetas deben añadirse según el procedimiento normal del anunciante para actualizar páginas web.
>* Asegúrese de tener en cuenta cuánto tiempo se tarda en implementar las etiquetas. Según las políticas de la empresa, la implementación puede tardar semanas o incluso meses.

## Funciones de las etiquetas de seguimiento de conversión de Adobe Advertising

El píxel de seguimiento de conversión permite a Adobe Advertising hacer lo siguiente:

* Rastree e informe de datos de conversión en el nivel de palabra clave para campañas de búsqueda.

* Rastree e informe de datos de conversión a nivel de anuncio (creativo) en todos los canales de marketing (búsqueda de pago y visualización), lo que puede facilitar las pruebas creativas.

* Rastree y genere informes de datos de conversión en el nivel de transacción en todos los canales de marketing.

* Muestre cómo se distribuyen las conversiones entre los distintos canales de marketing para que pueda ver cuál es la más eficaz.

* Informar y optimizar en diferentes niveles de atribución (como la atribución de conversiones al último evento relacionado o la ponderación uniforme de todos los eventos).

* Proporcionar visibilidad sobre las ayudas de clic (palabras clave de búsqueda o ubicaciones que hayan contribuido a un funnel de conversión) y las ayudas para canales (eventos de usuario que han contribuido a un funnel de conversión, posiblemente en varios canales de marketing).

* Proporcione visibilidad sobre la distribución geográfica y los dominios de referencia del tráfico y las conversiones del sitio, para que pueda refinar la segmentación geográfica y del sitio web.

* Analice las tendencias de día de la semana o dentro del día, que se pueden utilizar para mejorar las tasas de conversión.

>[!MORELIKETHIS]
>
>* [Opciones de seguimiento de conversión](conversion-tracking-about.md)
>* [Generar e implementar una etiqueta de conversión de Adobe Advertising](/help/search-social-commerce/goals/conversions/conversion-tag-generate.md)
>* [Formato de las etiquetas de seguimiento de conversión de JavaScript versión 3](format-conversion-tag-jsv3.md)
>* [Formato de las etiquetas de seguimiento de conversión de JavaScript versión 2](format-conversion-tag-jsv2.md)
>* [Formato de etiquetas de seguimiento de conversión de imagen](format-conversion-tag-image.md)
>* [Preguntas más frecuentes acerca de las etiquetas de conversión y seguimiento de vista de página](faqs-conversion-page-view-tracking-tags.md)
>* [Etiqueta de asignación de conversión de Adobe Advertising JavaScript](/help/search-social-commerce/tracking/itp-conversion-mapping-tag.md)

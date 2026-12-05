---
title: Recomendaciones basadas en el rendimiento para anuncios estándar
description: Revise y descargue recomendaciones basadas en el rendimiento en Adobe Advertising Creative, genere variaciones de anuncios flexibles de HTML5 y asigne nuevos anuncios a las experiencias.
feature: Creative Experiences
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: d0d9f2ed-c163-44e1-97a1-4ace121416b8
    internal-label: Creative
subfeature_v2:
  - id: f1a0ef49-c5d6-4fdf-b0dc-ae6685afe30b
    internal-label: Creative experiences
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: f89723691b6140a47782006518a8d49f1598ca09
workflow-type: tm+mt
source-wordcount: '1202'
ht-degree: 0%
---
# Recomendaciones basadas en el rendimiento para anuncios estándar

*característica de Beta*

La característica **[!UICONTROL Recommendations]** proporciona sugerencias para cambiar elementos de anuncios individuales, como titulares, CTA e imágenes de fondo, en anuncios estándar utilizados en sus experiencias. Revise las recomendaciones y su impacto proyectado en los indicadores clave de rendimiento (KPI) y, a continuación, utilice [!UICONTROL Ad Variations Generator] para crear nuevas variaciones de los elementos creativos flexibles de HTML5 aptos.

Recommendations le ayuda a decidir qué contenido de publicidad cambiar. No cambian automáticamente tus anuncios existentes ni reemplazan la [configuración de optimización y rotación creativa](experience-about.md#ad-serving-and-optimization) que determina qué anuncios se muestran.

>[!NOTE]
>
>El impacto proyectado es una estimación, no una garantía de un mejor rendimiento de la campaña.

## Disponibilidad {#availability}

La característica **[!UICONTROL Recommendations]** debe estar habilitada para su cuenta. La columna **[!UICONTROL Recommendations]** está disponible en las vistas de tarjeta y tabla de **[!UICONTROL Experiences]** para los usuarios con acceso a la característica, independientemente de si **[!UICONTROL Metrics]** está habilitado o no.

La generación de anuncios basada en recomendaciones está disponible para los creativos de visualización de HTML5. Para una experiencia con segmentación del árbol de decisiones, el paquete seleccionado debe contener al menos un elemento creativo flexible. Para una experiencia sin segmentación del árbol de decisiones, el elemento creativo seleccionado debe ser flexible.

Puede revisar las recomendaciones de otros elementos creativos estándar cuando haya recomendaciones disponibles, pero no puede abrir el generador basado en recomendaciones para una selección que no contenga elementos creativos flexibles. Actualmente no se admiten recomendaciones de publicidad dinámica.

## Ver recomendaciones {#view-recommendations}

1. En el menú principal, haga clic en **[!UICONTROL Creative]** > **[!UICONTROL Experiences]**.

1. En la columna **[!UICONTROL Recommendations]** de la experiencia, haga clic en el icono de información.

   El resumen muestra la cantidad total de recomendaciones, los recuentos de **[!UICONTROL Addressed]** y **[!UICONTROL Open]**, y hasta tres paquetes o elementos creativos con las recomendaciones más abiertas.

1. Haga clic en **[!UICONTROL View all recommendations]**.

   La vista de recomendaciones se abre con la ficha **[!UICONTROL Overall]** seleccionada. Muestra recuentos de resumen e impacto proyectado de los KPI, seguidos de recomendaciones organizadas según la estructura de la experiencia:

   * **Experiencias con segmentación en el árbol de decisiones:** Cada grupo de **[!UICONTROL Target]** representa una rama de segmentación y contiene filas para sus paquetes creativos.

   * **Experiencias sin segmentación en el árbol de decisiones:** Cada grupo de **[!UICONTROL Tag]** representa una etiqueta de anuncio y contiene filas para sus creativos.

1. Expanda un paquete o fila creativa para revisar sus recomendaciones.

   Cada fila incluye el recuento de recomendaciones y las métricas de rendimiento, como impresiones, clics, CTR, y conversiones de clics y visualizaciones. Las recomendaciones incluyen el cambio sugerido y el aumento proyectado, que puede mostrarse como un rango cuando los creativos afectados tienen diferentes valores de impacto.

1. (Opcional) Haga clic en **[!UICONTROL Show more]** junto a una recomendación truncada para leer el texto completo. Haga clic en **[!UICONTROL Show less]** para contraerlo.

>[!NOTE]
>
>Cuando una experiencia no tiene recomendaciones abiertas, **[!UICONTROL View all recommendations]** se deshabilita. El resumen indica si las recomendaciones aún no están disponibles o si se han aplicado todas.

## Descargar recomendaciones {#download-recommendations}

1. [Abrir la vista de recomendaciones](#view-recommendations).

1. Realice una de las siguientes acciones:

   * Para descargar recomendaciones en toda la experiencia, haga clic en **[!UICONTROL Download]** en el encabezado.

   * Para descargar recomendaciones para una rama de segmentación o etiqueta de publicidad, haga clic en el icono de descarga de ese grupo.

   Las recomendaciones se descargan como archivo CSV.

## Generar variaciones de anuncios a partir de recomendaciones {#generate-variations}

### Abra el generador {#open-generator}

1. [Abrir la vista de recomendaciones](#view-recommendations).

1. Junto al paquete o creativo aplicable, haga clic en **[!UICONTROL Apply Recommendations]**.

   [!UICONTROL Ad Variations Generator] se abre con el contexto creativo de origen. Para las experiencias con segmentación del árbol de decisiones, la sesión se dirige a la rama y al paquete de segmentación seleccionado. Para las experiencias sin segmentación del árbol de decisiones, se aplica un ámbito a la etiqueta de anuncio seleccionada y a lo creativo.

   >[!NOTE]
   >
   >Si **[!UICONTROL Apply Recommendations]** está deshabilitado, mantenga el cursor sobre el botón para ver el motivo. Es posible que la selección no contenga elementos creativos flexibles o que los detalles de segmentación necesarios para abrir el generador no estén disponibles. Un paquete en pausa por sí solo no impide que genere variaciones.

### Select y aplicar recomendaciones {#apply-recommendations}

1. En el panel **[!UICONTROL AI Assistant]**, haga clic en **[!UICONTROL Show me all the recommendations]** o escriba una solicitud en el campo de chat.

   También puede hacer clic en **[!UICONTROL Show me recommendations for specific creative]** para iniciar una solicitud de creatividad individual.

1. Revise la lista de comprobación de recomendaciones. Cada recomendación muestra el elemento de anuncio, el cambio sugerido, el impacto de los KPI y los tamaños afectados. Las variaciones que no son de inglés incluyen el idioma.

   Las recomendaciones etiquetadas como **[!UICONTROL Out of scope]** son visibles, pero no se pueden seleccionar.

1. Revise las casillas de verificación seleccionadas y anule la selección de las recomendaciones que no desee aplicar. Las recomendaciones en ámbito en una nueva lista de comprobación están seleccionadas de forma predeterminada.

1. Haga clic en **[!UICONTROL Apply selected]**.

   Las recomendaciones seleccionadas se envían al asistente de IA para generar variaciones de anuncios. Revise los conceptos y las variaciones resultantes en el lienzo.

1. (Opcional) Refine los resultados enviando solicitudes de seguimiento en el chat. Para hacer referencia a un concepto o variación específicos, use su acción **[!UICONTROL Add to chat]**.

   Para ver los controles generales de lienzo y edición, consulte [Administrar anuncios estándar en Creative Studio](/help/creative/creative-studio/creative-studio-manage-standard-ads.md#generate-standard-ads). En sesiones basadas en recomendaciones, puede eliminar un concepto, pero la acción **[!UICONTROL Delete]** no está disponible para variaciones individuales. Guardar también difiere, como se describe a continuación.

### Proporcionar comentarios o restaurar recomendaciones {#recommendation-feedback}

* Para marcar una recomendación como útil, mantenga el cursor sobre la recomendación y haga clic en el botón de miniaturas. Esto registra los comentarios; no genera ni activa anuncios.

* Para ocultar una recomendación, mantenga el cursor sobre la recomendación y haga clic en el botón de miniaturas hacia abajo. La solicitud se envía al asistente de IA.

* Si una lista de comprobación muestra recomendaciones ocultas con una acción **[!UICONTROL Restore selected]**, si lo desea, seleccione las recomendaciones que desea restaurar y haga clic en **[!UICONTROL Restore selected]**.

Después de aplicar recomendaciones o enviar otro mensaje de chat, las listas de comprobación anteriores pasan a ser de solo lectura. Utilice la lista de comprobación actual para seleccionar recomendaciones.

## Guarde y asigne los anuncios generados {#save-and-assign}

>[!IMPORTANT]
>
>Guardar los anuncios generados crea nuevos elementos creativos en la biblioteca creativa. No asigna automáticamente los nuevos creativos o paquetes a la experiencia. Complete los pasos de asignación y optimización aplicables a continuación antes de utilizar los nuevos anuncios en la experiencia.

### Experiencias con segmentación en árbol de decisión {#save-targeted}

1. Cuando esté satisfecho con los conceptos generados, haga clic en **[!UICONTROL Save Standard Ads]** en el encabezado.

1. En el diálogo **[!UICONTROL Save Standard Ads]**:

   * Revise **[!UICONTROL Advertiser]** y **[!UICONTROL Creative Library]**. Se rellenan previamente desde el contexto de origen y no se pueden editar.

   * Select define los conceptos que desea guardar y anula la selección de los que no desee guardar.

   * Para cada concepto seleccionado, revise o cambie el **[!UICONTROL Bundle name]** al que están adjuntos los nuevos elementos creativos. Los nombres se rellenan previamente con el nombre del paquete de origen seguido de `-recommendations-` y un contador. Cada concepto seleccionado se guarda en su paquete con nombre.

   * Revise o cambie las direcciones URL de pulsación de cada variación **[!UICONTROL Name]**, **[!UICONTROL Language]**.

1. Haga clic en **[!UICONTROL Save Standard Ads]**.

   Los elementos creativos y los paquetes se guardan en la biblioteca creativa de origen y usted vuelve a la experiencia de origen. Para un árbol de decisiones publicado y activo, se abre el cuadro de diálogo de optimización y asignación de paquetes de la rama.

1. Si se abre el cuadro de diálogo de optimización y asignación de paquetes de la sucursal:

   1. En la ficha **[!UICONTROL Assign Bundles]**, active la casilla de verificación situada junto a cada nuevo paquete que desee asignar.

   1. (Opcional) En la ficha **[!UICONTROL Creative optimisation]**, revise o cambie la [configuración de rotación y programación](experience-optimization-scheduling-targeting.md#rotation-settings).

   1. Haga clic en **[!UICONTROL Save]** para guardar los cambios de la rama.

   Si el cuadro de diálogo no se abre, [edite la experiencia](experience-edit-targeting.md) para [asignar los paquetes](experience-assign-creative-bundles.md) y [configurar la optimización y la programación](experience-optimization-scheduling-targeting.md). Siga los pasos aplicables para guardar y publicar del editor que esté utilizando.

### Experiencias sin segmentación en el árbol de decisiones {#save-nontargeted}

1. Cuando esté satisfecho con los conceptos generados, haga clic en **[!UICONTROL Save Standard Ads]** en el encabezado.

1. En el diálogo **[!UICONTROL Save Standard Ads]**:

   * Revise **[!UICONTROL Advertiser]** y **[!UICONTROL Creative Library]**. Se rellenan previamente desde el contexto de origen y no se pueden editar.

   * Select define los conceptos que desea guardar y anula la selección de los que no desee guardar.

   * Revise o cambie las direcciones URL de pulsación de cada variación **[!UICONTROL Name]**, **[!UICONTROL Language]**.

1. Haga clic en **[!UICONTROL Save Standard Ads]**.

   Los nuevos elementos creativos se guardan sin archivos adjuntos del paquete en la biblioteca creativa de origen y vuelve a la etiqueta de anuncio de origen.

1. [Asigne los nuevos creativos a la etiqueta de anuncio](experience-tag-assign-creatives.md) y luego revise la [configuración de programación y optimización creativa](experience-optimization-scheduling-no-targeting.md).

>[!MORELIKETHIS]
>
>* [Acerca de las experiencias en Advertising Creative](experience-about.md)
>* [Administrar anuncios estándar en Creative Studio](/help/creative/creative-studio/creative-studio-manage-standard-ads.md)
>* [Generar variaciones de elementos creativos flexibles de HTML5](/help/creative/creative-libraries/creative-generate-variations.md)
>* [Asignar y cancelar la asignación de paquetes creativos a un nodo final](experience-assign-creative-bundles.md)
>* [Asignar elementos creativos a una etiqueta de anuncio para experiencias sin segmentación](experience-tag-assign-creatives.md)

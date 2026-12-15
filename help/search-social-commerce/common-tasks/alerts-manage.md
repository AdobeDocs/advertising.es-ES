---
title: (Nueva IU) Administrar alertas personalizadas
description: Obtenga información sobre cómo crear, configurar, pausar, activar, eliminar, ver y exportar alertas personalizadas y plantillas de alertas.
feature: Search Alerts
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: d26a7c77-52b3-5c68-80ee-315aaaaee689
    internal-label: Search Alerts
source-git-commit: 6254e9c53aecc39b28ce288927d3647655f84f1a
workflow-type: tm+mt
source-wordcount: '1867'
ht-degree: 0%
---
# (Nueva IU) Administrar alertas personalizadas

Cree plantillas de alerta para identificar cuándo cualquier portafolio, cuenta, campaña, grupo de publicidad, anuncio, palabra clave o grupo de productos cumple condiciones específicas, como una métrica de rendimiento, durante un período especificado y, a continuación, genere una alerta. Las alertas están disponibles para un solo anunciante. Las alertas incluyen todas las columnas en la vista predeterminada relevante. Por ejemplo, las alertas de nivel de campaña incluyen todas las columnas en la vista predeterminada [!UICONTROL Campaigns].

Puede crear plantillas de alerta desde la ficha [!UICONTROL Alert Templates] del panel [!UICONTROL Custom Alerts] o desde la parte superior de cualquier página.

Cuando se activa una instancia de alerta para una plantilla de alerta:

* Los destinatarios especificados reciben un aviso por correo electrónico. Cuando la alerta contiene hasta 1000 registros, el aviso por correo electrónico incluye un archivo [CSV](/help/search-social-commerce/glossary.md#c-d) con los datos de alerta, incluidos los datos de todas las entidades que activaron la alerta.

* La alerta aparece en la ficha [!UICONTROL Triggered Alerts] del panel [!UICONTROL Custom Alert Templates].<!-- Not available as of 5/22 for alerts triggered the day before:  A downloadable report is available for ten days after the alert is triggered. -->

<!-- This doesn't seem to be true as of 5/22 -- check on this behavior:    * The alert is listed in the [!UICONTROL Notifications] center in the applicable entity view, which is available from the right toolbar. Notifications remain in the [!UICONTROL Notifications] center unless you delete them or mark them as read. -->

## Casos de uso de ejemplo

Utilice los siguientes ejemplos para identificar problemas de rendimiento y lagunas en la configuración de la cuenta. Reemplace los umbrales de ejemplo por valores adecuados para su negocio y seleccione la métrica de conversión que representa su objetivo.

Las columnas disponibles en [!UICONTROL Alert me when] dependen del anunciante y de la entidad seleccionada en [!UICONTROL What entity to monitor?]. Utilice únicamente columnas y operadores disponibles para esa entidad. Para medidas calculadas como CPA, ROI o una proporción de seguimiento, seleccione una métrica existente o la primera [creación de una métrica personalizada](/help/search-social-commerce/common-tasks/custom-metrics/custom-metric-create.md) y confirme que aparece en la lista de condiciones. No se puede escribir una fórmula directamente en una condición de alerta.

Todas las condiciones de una alerta se unen mediante AND. Para almacenar en déclencheur una alerta cuando se cumpla cualquiera de las condiciones, cree una plantilla de alerta independiente para cada condición.

En las expresiones siguientes, *X* representa su umbral y *Conversiones* representa su métrica de conversión seleccionada. Las expresiones resumen las condiciones que se deben seleccionar en la interfaz de usuario; no son fórmulas que se puedan introducir.

| Caso de uso | Entidad a monitorizar | Ejemplo de condiciones y ventana de datos | Finalidad |
|---|---|---|---|
| Alto CPA o bajo ROI | [!UICONTROL Campaign] o [!UICONTROL Ad Group] | CPA `>` *X*<br> Alerta separada: ROI `<` *X*<br> Ventana: [!UICONTROL Last 7 Days], u otro rango con suficientes conversiones. Hacer coincidir cada umbral con la definición y las unidades de la métrica seleccionada. | Identifique campañas o grupos de anuncios que no cumplan los objetivos de eficiencia. Para el gasto sin conversiones, utilice el ejemplo &quot;Alto coste sin conversiones&quot; en lugar de una relación CPA con un denominador cero. |
| Alto coste sin conversiones | [!UICONTROL Campaign] o [!UICONTROL Ad Group] | [!UICONTROL Cost] `>` *X* Y *Conversiones* `= 0`<br>Ventana: [!UICONTROL Last 7 Days]. | Identifique los gastos que no producen las conversiones deseadas. |
| CPC alto para tráfico de marca | [!UICONTROL Campaign], [!UICONTROL Ad Group] o [!UICONTROL Keyword] | [!UICONTROL CPC] `>` *X* Y nombre `contains "brand"`<br>Ventana: [!UICONTROL Last 7 Days]. Reemplace la condición de nombre por la convención de nomenclatura de marcas o por una condición de clasificación de etiquetas disponible. | Identifique el aumento de los costes por clic del tráfico de su marca. Utilice una convención de nombres o una etiqueta que distinga de forma fiable el tráfico de la marca. |
| Clics de palabras clave sin conversiones | [!UICONTROL Keyword] | [!UICONTROL Clicks] `>` *X* Y *Conversiones* `= 0`<br>Ventana: [!UICONTROL Last 7 Days]. | Identificar palabras clave que atraigan clics sin producir las conversiones deseadas. |
| Impresiones de palabras clave sin clics | [!UICONTROL Keyword] | [!UICONTROL Impressions] `>` *X* Y [!UICONTROL Clicks] `= 0`<br>Ventana: [!UICONTROL Last 7 Days]. | Identificar palabras clave con exposición pero sin actividad de pulsación. |
| Impresiones de publicidad sin coste | [!UICONTROL Ad] | [!UICONTROL Impressions] `>` *X* Y [!UICONTROL Cost] `= 0`<br>Ventana: [!UICONTROL Last 7 Days]. | Identifique los anuncios con impresiones pero sin coste registrado. Revise la tasa de clics y clics para evaluar la participación. |
| Campañas activas sin gasto | [!UICONTROL Campaign] | [!UICONTROL Status] `= active` Y [!UICONTROL Cost] `= 0`<br>Ventana: [!UICONTROL Yesterday]. | Identificar inactividad inesperada. Investigue la entrega, las aprobaciones, los presupuestos, la facturación y la sincronización de datos según corresponda. |
| Campañas activas sin conversiones | [!UICONTROL Campaign] | [!UICONTROL Status] `= active` Y *Conversiones* `= 0`<br>Ventana: [!UICONTROL Yesterday] o [!UICONTROL Last 7 Days] para campañas con un volumen de conversión menor. | Identificar posibles problemas de envío, sitio o seguimiento. Revise el tráfico y el volumen de conversión normal antes de extraer conclusiones. |
| Proporción de instancias y clics baja de Adobe Analytics | [!UICONTROL Campaign] | Proporción de instancias a clics `< 0.5` Y [!UICONTROL Clicks] `> 0`<br>Ventana: [!UICONTROL Yesterday]. Primero cree una métrica numérica personalizada para `instances / clicks` mediante la métrica de instancias de [!DNL Analytics] disponible. | Marcar una proporción inferior al 50 % para la investigación. Utilice el nombre real de la métrica importada y confirme que la métrica personalizada está disponible como condición de alerta. |
| No hay vistas de página de Adobe Analytics | [!UICONTROL Campaign] | Vistas de página `= 0`<br>Ventana: [!UICONTROL Yesterday]. Requiere una métrica de vista de página [!DNL Analytics] importada disponible como condición de alerta. | Identifique campañas sin vistas de página registradas. Revise el tráfico y la disponibilidad de los datos para distinguir la inactividad de un posible sitio o problema de seguimiento. |
| Campañas activas sin portafolio | [!UICONTROL Campaign] | [!UICONTROL Status] `= active` Y [!UICONTROL Portfolio] `=` [!UICONTROL unassigned]. | Identifique las campañas que puedan ser necesarias para asignarlas a un portafolio. Revise si la falta de una asignación es intencional. |
| Campañas activas sin etiqueta | [!UICONTROL Campaign] | [!UICONTROL Status] `= active` Y la clasificación de etiquetas `=` [!UICONTROL unassigned]. Requiere que la columna de clasificación y el operador estén disponibles. | Identifique las etiquetas que faltan y que pueden provocar una segmentación incompleta en los informes. Cree una plantilla independiente para cada clasificación que necesite comprobar de forma independiente. |

En el caso de los ejemplos que usan conversiones o métricas de [!DNL Analytics], permita los retrasos normales en la creación de informes y la atribución al elegir la ventana de datos y la hora de notificación. Una alerta identifica condiciones coincidentes; no establece la causa de un problema.

## La vista [!UICONTROL Custom Alerts]

Para abrir el panel [!UICONTROL Custom Alerts], haga clic en ![Alerta personalizada](/help/search-social-commerce/assets/custom-alert.png "Alerta personalizada") en la parte superior derecha.

El panel [!UICONTROL Custom Alerts] incluye la vista [!UICONTROL Alert Templates], que enumera todas las plantillas de alerta creadas para la cuenta y desde las cuales puede crear, editar, pausar, reactivar y eliminar plantillas de alerta. La vista [!UICONTROL Triggered Alerts] enumera las instancias de alerta generadas.

## Acciones disponibles

* [Ver alertas activadas](#alert-view)

* [Ver plantillas de alerta personalizadas](#alert-template-view)

* [Crear una plantilla de alerta personalizada](#alert-template-create)

* [Editar una plantilla de alerta personalizada](#alert-template-edit)

* [Pausar una plantilla de alerta personalizada](#alert-template-pause)

* [Activar una plantilla de alerta personalizada](#alert-template-activate)

* [Eliminar una plantilla de alerta personalizada](#alert-template-delete)

<!-- Not available as of 5/22:  * [Export data for triggered alerts](#alert-export-data) -->

## Ver alertas activadas {#alert-view}

1. En la parte superior derecha de cualquier página, haga clic en ![Alerta personalizada](/help/search-social-commerce/assets/custom-alert.png "Alerta personalizada").

1. Haga clic en la ficha **[!UICONTROL Triggered Alerts]**.

1. (Opcional) Filtre la lista para incluir alertas para un tipo de entidad específico o busque una cadena de texto dentro del nombre de la plantilla. Las consultas de búsqueda no distinguen entre mayúsculas y minúsculas.

## Ver plantillas de alerta personalizadas {#alert-template-view}

1. En la parte superior derecha de cualquier página, haga clic en ![Alerta personalizada](/help/search-social-commerce/assets/custom-alert.png "Alerta personalizada"), que se abre en la ficha [!UICONTROL Alert Templates].

1. (Opcional) Filtre la lista para incluir alertas para un tipo de entidad específico o busque una cadena de texto dentro del nombre de la plantilla. Las consultas de búsqueda no distinguen entre mayúsculas y minúsculas.

1. (Opcional) Para ver todos los criterios de una plantilla de alerta, haga clic en el número de criterios (como ![Ejemplo de botón de criterios de alerta personalizados](/help/search-social-commerce/assets/custom-alert-criteria.png "Ejemplo de botón de criterios de alerta personalizados").

## Crear una plantilla de alerta personalizada {#alert-template-create}

Las nuevas plantillas de alerta tienen el estado &quot;[!UICONTROL Active]&quot;.

1. Realice una de las acciones siguientes:

   * En la parte superior derecha de cualquier página, haga clic en ![Alerta personalizada](/help/search-social-commerce/assets/custom-alert.png "Alerta personalizada") > **[!UICONTROL Create Custom Alert]**.

   * En la parte superior derecha de cualquier página, haga clic en ![Alerta personalizada](/help/search-social-commerce/assets/custom-alert.png "Alerta personalizada") > **[!UICONTROL View Custom Alerts]**, que se abre en la ficha [!UICONTROL Alert Templates]. Haga clic en **[!UICONTROL Create Alert]**.

1. En el formulario [!UICONTROL Create Custom Alert], especifique la [configuración de alertas](#alert-template-settings): **[!UICONTROL Alert name]**, **[!UICONTROL What entity to monitor?]**, **[!UICONTROL Alert me when]**, **[!UICONTROL Data Window]** y **[!UICONTROL Notify me]**.

1. Haga clic en **[!UICONTROL Create Alert]**.

## Editar una plantilla de alerta personalizada {#alert-template-edit}

1. En la esquina superior derecha, haga clic en ![Alerta personalizada](/help/search-social-commerce/assets/custom-alert.png "Alerta personalizada") > **[!UICONTROL View Custom Alerts]**, que se abre en la ficha [!UICONTROL Alert Templates].

1. (Opcional) Filtre la lista para incluir alertas para un tipo de entidad específico o busque una cadena de texto dentro del nombre de la plantilla. Las consultas de búsqueda no distinguen entre mayúsculas y minúsculas.

1. Junto al nombre de la plantilla, haga clic en ![Editar](/help/search-social-commerce/assets/edit-new.png "Editar").

1. En el formulario [!UICONTROL Edit Custom Alert], edite la [configuración de alerta](#alert-template-settings), que incluye **[!UICONTROL Alert name]** y la configuración en **[!UICONTROL Alert me when]**, **[!UICONTROL Data Window]** y **[!UICONTROL Notify me]**.

   No se puede cambiar el tipo de entidad supervisada al editar una plantilla de alerta.

1. Haga clic en **[!UICONTROL Update Alert]**.

## Pausar una plantilla de alerta personalizada {#alert-template-pause}

1. En la esquina superior derecha, haga clic en ![Alerta personalizada](/help/search-social-commerce/assets/custom-alert.png "Alerta personalizada") > **[!UICONTROL View Custom Alerts]**, que se abre en la ficha [!UICONTROL Alert Templates].

1. (Opcional) Filtre la lista para incluir alertas para un tipo de entidad específico o busque una cadena de texto dentro del nombre de la plantilla. Las consultas de búsqueda no distinguen entre mayúsculas y minúsculas.

1. En la fila de la plantilla, seleccione *[!UICONTROL Paused]*.

## Activar una plantilla de alerta personalizada {#alert-template-activate}

1. En la esquina superior derecha, haga clic en ![Alerta personalizada](/help/search-social-commerce/assets/custom-alert.png "Alerta personalizada") > **[!UICONTROL View Custom Alerts]**, que se abre en la ficha [!UICONTROL Alert Templates].

1. (Opcional) Filtre la lista para incluir alertas para un tipo de entidad específico o busque una cadena de texto dentro del nombre de la plantilla. Las consultas de búsqueda no distinguen entre mayúsculas y minúsculas.

1. En la fila de la plantilla, seleccione *[!UICONTROL Active]*.

## Eliminar una plantilla de alerta personalizada {#alert-template-delete}

Sólo puede eliminar las plantillas de alerta que ha creado.

1. En la esquina superior derecha, haga clic en ![Alerta personalizada](/help/search-social-commerce/assets/custom-alert.png "Alerta personalizada") > **[!UICONTROL View Custom Alerts]**, que se abre en la ficha [!UICONTROL Alert Templates].

1. (Opcional) Filtre la lista para incluir alertas para un tipo de entidad específico o busque una cadena de texto dentro del nombre de la plantilla. Las consultas de búsqueda no distinguen entre mayúsculas y minúsculas.

1. En la fila de la plantilla, haga clic en ![Eliminar](/help/search-social-commerce/assets/delete-new.png "Eliminar").

1. En el cuadro del mensaje de confirmación, haga clic en **[!UICONTROL Delete]**.

## Configuración de plantilla de alerta personalizada {#alert-template-settings}

| Sección | Parámetro | Descripción |
|--- |--- |--- |
| | [!UICONTROL Alert name] | Un nombre único para la alerta. Debe incluir al menos cinco caracteres. |
| | [!UICONTROL What entity to monitor?] | (Solo nuevas plantillas de alerta) El tipo de entidad que se va a evaluar: <i>[!UICONTROL Portfolio]</i>, <i>[!UICONTROL Campaign]</i>, <i>[!UICONTROL Ad Group]</i>, <i>[!UICONTROL Keyword]</i>, <i>[!UICONTROL Ad]</i>, <i>[!UICONTROL Account]</i> o <i>[!UICONTROL Product Group]</i>. |
| [!UICONTROL Alert me when] | \[Condiciones definidas\] | Condiciones para activar la alerta a la hora especificada en [!UICONTROL Notify me]. Las columnas disponibles varían según el tipo de entidad. Todas las condiciones se unen mediante la función booleana AND, lo que significa que se deben cumplir todas las condiciones especificadas.<ul><li><p>Para definir una condición, haga lo siguiente:</p><ol><li><p>En el menú [!UICONTROL Select Condition], seleccione un nombre de columna. Opcionalmente, escriba una cadena de texto para filtrar los nombres de las columnas.</p></li><li><p>Defina la condición en la columna:</p><ul><li><p>(Condiciones sin campos de entrada) Haga clic en ![Flecha abajo](/help/search-social-commerce/assets/arrow-down-expand.png "Flecha abajo") junto al segundo menú y, a continuación, active las casillas de verificación situadas junto a cada valor que desee incluir.</p></li><li><p>(Todas las demás condiciones con campos de entrada) Select un operador desde el segundo menú y, a continuación, introduzca el valor aplicable.</p><p>Por ejemplo, si ha seleccionado la columna [!UICONTROL Clicks] y desea devolver solamente filas con más de 100 clics, seleccione [!UICONTROL greater than] e introduzca 100 en el campo de entrada.</p><p>Según el tipo de datos, los operadores disponibles pueden incluir <i>[!UICONTROL greater than]</i>, <i>[!UICONTROL less than]</i>, <i>[!UICONTROL equals]</i>, <i>[!UICONTROL contains]</i>, <i>[!UICONTROL doesn't contain]</i>, <i>[!UICONTROL starts with]</i>, <i>[!UICONTROL ends with]</i>, <i>[!UICONTROL no value]</i>, <i>[!UICONTROL has value]</i>, <i>[!UICONTROL before]</i>, <i>[!UICONTROL after]</i> o <i>[!UICONTROL no date]</i>.</p><p>Para las métricas numéricas admitidas, también puede seleccionar [!UICONTROL increases by] o [!UICONTROL decreases by] para comparar el rendimiento entre intervalos de fechas. Estos operadores no están disponibles para propiedades como [!UICONTROL Budget]. Introduzca una cantidad positiva para identificar un aumento o una disminución de al menos esa cantidad y seleccione el [!UICONTROL Date comparison format] que se describe a continuación.</p><p>**Nota:** Los valores de texto no distinguen entre mayúsculas y minúsculas. Por ejemplo, si filtra por campañas con &quot;préstamo&quot; en el nombre, los resultados podrían incluir &quot;Préstamos al consumidor&quot; y &quot;solicitudes de préstamo&quot;.</p></li></ul></li></ol></li><li><p>Para agregar otra condición, haga clic en [!UICONTROL Add Condition] y defina la condición en la nueva fila.</p></li><li><p>Para quitar una condición, haga clic en ![Eliminar](/help/search-social-commerce/assets/delete.png "Eliminar") junto a la condición.</p></li></ul> |
| [!UICONTROL Alert me when] | [!UICONTROL Date comparison format] | (Cuando al menos una condición utiliza [!UICONTROL increases by] o [!UICONTROL decreases by]) Cómo expresar el cambio entre el período seleccionado y el período de comparación:<ul><li><i>[!UICONTROL Variance(#)]</i> (valor predeterminado): expresa el cambio como valor numérico. Los valores de condición de comparación muestran el sufijo #.</li><li><i>[!UICONTROL Percentage(%)]</i>: expresa el cambio como porcentaje. Los valores de condición de comparación muestran un sufijo %.</li></ul>El formato seleccionado se aplica a todas las métricas que utilizan la comparación de fechas en la alerta. No afecta a otras condiciones. Al cambiar el formato, no se convierten los valores introducidos; revise y ajuste los valores de las condiciones de comparación según sea necesario. |
| [!UICONTROL Data Window] | [!UICONTROL Select date range] | Intervalo de fecha móvil para el que evaluar las condiciones de la alerta. Las métricas se evalúan en conjunto en todo el intervalo de fechas. Select un ajuste preestablecido, de *[!UICONTROL Yesterday]* a *[!UICONTROL Last 180 Days]*, o seleccione *[!UICONTROL Custom]* para especificar un desplazamiento de [!UICONTROL Window length] y [!UICONTROL Starting from]. Las ventanas personalizadas son intervalos relativos, no fechas de calendario fijas, y avanzan a medida que se ejecuta la alerta.<br><br>Para condiciones que utilizan [!UICONTROL increases by] o [!UICONTROL decreases by], Search, Social y Commerce seleccionan automáticamente el período de comparación inmediatamente anterior de la misma longitud. Por ejemplo, compara [!UICONTROL Last 7 Days] con [!UICONTROL Previous 7 Days]. Se compara una ventana personalizada de siete días con los siete días inmediatamente anteriores a esa ventana. |
| [!UICONTROL Data Window] | [!UICONTROL Window length] | (Cuando se selecciona [!UICONTROL Custom]) El número de días en el intervalo móvil. Escriba un número entero de al menos 1. El valor inicial es de 7 días. |
| [!UICONTROL Data Window] | [!UICONTROL Starting from] | (Cuando se selecciona [!UICONTROL Custom]) El desplazamiento, en días, usado para colocar el intervalo móvil. Escriba un número entero de al menos 1. El valor inicial es 1 día. Revise el intervalo calculado que se muestra debajo de los campos de ventana personalizada. Los valores guardados se restauran al editar la plantilla de alerta. |
| [!UICONTROL Notify me] | [!UICONTROL Trigger frequency] | La frecuencia con la que la alerta comprueba las condiciones especificadas y, cuando se cumplen todas las condiciones, envía notificaciones por correo electrónico. Select [!UICONTROL Daily], [!UICONTROL Weekly] o [!UICONTROL Every month] y, a continuación, seleccione el día y la hora aplicables. **Nota:** Este valor no afecta al período de evaluación. |
| [!UICONTROL Notify me] | [!UICONTROL Email Recipients] | (Editable solo por el creador de la plantilla de alerta; solo lectura para todos los demás) Usuarios de búsqueda registrada, medios sociales y Commerce a los que enviar notificaciones cuando se activa una alerta. De forma predeterminada, el nombre de la cuenta de usuario está seleccionado. Si lo desea, puede agregar o eliminar usuarios con acceso a los datos del anunciante.<br><br>Cuando la alerta incluye hasta 1000 registros, se adjunta una versión CSV de la alerta al mensaje de correo electrónico. |

<!-- Confirm the intended Starting from offset before adding a dated example. The current UI derives the window start by adding Window length and Starting from, rather than treating Starting from as the window's ending date. -->

<!--

Not available as of 5/22:

## Export data for triggered alerts {#alert-export-data}

You can export data for a triggered alert or data for the most recently triggered alert for an alert template as a [!DNL Microsoft Excel] workbook ([XLS](/help/search-social-commerce/glossary.md#w-x) file), a tab-separated values ([TSV](/help/search-social-commerce/glossary.md#s-t)) file, or a comma-separated values ([CSV](/help/search-social-commerce/glossary.md#c-d)) file. Downloadable reports are available for ten days after the alert is triggered and are then automatically deleted.

1. Do either of the following:

   * (To export data for the most recently triggered alert for an alert template) In the upper right, click ![Custom Alert](/help/search-social-commerce/assets/custom-alert.png "Custom Alert") > **[!UICONTROL View Custom Alerts]**, which opens to the [!UICONTROL Alert Templates] tab.

   * (To export data for a specific triggered alert) In the upper right, click ![Custom Alert](/help/search-social-commerce/assets/custom-alert.png "Custom Alert"). Click **[!UICONTROL Triggered Alerts]**.

1. In the [!UICONTROL Export] column next to the template or report name, click the name of a format, and then open or save the file according to your browser's normal procedure:

   * **[!UICONTROL XLS]:** For an [!DNL Excel] workbook with a single worksheet (XLS). The report includes one worksheet, labeled at the top with the parameters, with one row for each included component when data for the component is available. Rows with no data are omitted. Basic reports include a total for each numeric column.

   * **[!UICONTROL TSV]:** For a TSV file. The report includes the parameters and one row for each included component.

   * **[!UICONTROL CSV]:** For a CSV file. The report includes the parameters and one row for each included component.

-->

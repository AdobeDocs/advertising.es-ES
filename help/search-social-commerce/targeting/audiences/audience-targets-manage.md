---
title: Administrar destinos de audiencia para [!DNL Google Ads] y [!DNL Microsoft Advertising]
description: Obtenga información sobre cómo administrar los objetivos de audiencia y sus ajustes de oferta para Google Ads y Microsoft Advertising.
feature: Search Campaign Management
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: aed5e38a-3e62-42fa-8d16-cd080729b2a0
    internal-label: Search, Social, & Commerce
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
subfeature_v2:
  - id: f3d33161-c519-436e-bbbd-730ba428736b
    internal-label: Campaign management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: cab5e6126ed2f5a2a5a5e2c67a56f54f98363129
workflow-type: tm+mt
source-wordcount: '787'
ht-degree: 0%
---
# Administrar destinos de audiencia para [!DNL Google Ads] y [!DNL Microsoft Advertising]

*[!DNL Google Ads]y [!DNL Microsoft Advertising] solo cuentas*

>[!NOTE]
>
>Los procedimientos de esta página no se aplican a [!DNL ChatGPT Ads]. Para dirigirse a audiencias personalizadas en una campaña de [!DNL ChatGPT Ads], selecciónelas en la configuración &quot;[!UICONTROL Include audience]&quot; en [configuración de campaña](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md), en lugar de en la vista [!UICONTROL Targets].

[!DNL Google Ads] campañas y grupos de anuncios, y [!DNL Microsoft Advertising] grupos de anuncios, pueden dirigirse a [audiencias](audience-manage.md) específicas desde la misma red de anuncios. La red de anuncios determina el tamaño de la audiencia a la que se debe dirigir.

Un público objetivo asocia una audiencia existente con una campaña o un grupo de publicidad. Puede editar el ajuste de oferta y el estado de los destinos existentes.

>[!NOTE]
>
>[Las exclusiones de audiencia](audience-exclusions.md) siempre anulan los destinos.

## Acerca de la vista [!UICONTROL Targets] {#audience-targets-view-about}

La vista [!UICONTROL Targeting] > [!UICONTROL Audiences] > [!UICONTROL Targets] enumera los destinos de audiencia en la vista filtrada para el anunciante seleccionado.

Para ver los datos se requiere el permiso [!UICONTROL View Audiences]. Para crear, editar, cambiar el estado y eliminar destinos se requiere el permiso [!UICONTROL Edit Audience Targets].

### Acciones disponibles

* [Configuración de destinatarios de audiencia](#audience-targets-create)

* [Editar los ajustes y el estado de las ofertas de audience target](#audience-targets-edit)

* [Cambiar el estado de los objetivos de audiencia o eliminarlos](#audience-targets-status)

* [Copiar todos los datos de las filas seleccionadas en el portapapeles](#copy-to-clipboard)

## Configuración de destinatarios de audiencia {#audience-targets-create}

La creación de destinos requiere el permiso [!UICONTROL Edit Audience Targets].

1. En el menú principal, haga clic en **[!UICONTROL Targeting]>[!UICONTROL Audiences]** y luego haga clic en la ficha **[!UICONTROL Targets]**.

1. Haga clic en **[!UICONTROL Create Target]**.

1. En **[!UICONTROL Basic Settings]**, seleccione la red publicitaria y la cuenta.

1. Select tiene una o más audiencias de la cuenta. Puede buscar en la lista.

   Las audiencias de coincidencia de cliente de [!DNL Google Ads] solo están disponibles para campañas de búsqueda y compras.

1. Select debe usar al menos una campaña o grupo de anuncios para segmentar:

   * Para seleccionar una campaña, haga clic en el círculo de selección que hay junto a ella en la columna **[!UICONTROL Campaigns]**.

   * Para seleccionar grupos de anuncios individuales, haga clic en la flecha situada junto a una campaña para mostrar la columna **[!UICONTROL Adgroups]** y, a continuación, haga clic en el círculo de selección situado junto a cada grupo de anuncios aplicable.

   * Para buscar campañas o grupos de anuncios específicos, haga clic en el icono de filtro en el encabezado de columna correspondiente e introduzca el texto de búsqueda.

   Sus selecciones aparecen bajo **[!UICONTROL Included]** en el área **[!UICONTROL Selection]**. Puede seleccionar campañas y sus grupos de publicidad de forma independiente.

1. Haga clic en **[!UICONTROL Review and Save]**.

1. Revise las selecciones. Para realizar cambios, haga clic en **[!UICONTROL Edit]** en la sección correspondiente.

1. Haga clic en **[!UICONTROL Create]**.

Para establecer opcionalmente un ajuste de oferta después de crear los destinos, [edite los destinos](#audience-targets-edit).

## Editar los ajustes y el estado de las ofertas de audience target {#audience-targets-edit}

Puede editar uno o más objetivos de audiencia a la vez. Los cambios se aplican a todos los destinos seleccionados.

También puede editar el ajuste de oferta de un solo destino directamente en la tabla de datos haciendo clic en su valor en la columna **[!UICONTROL Bid Adjustment]**.

>[!NOTE]
>
>Search, Social y Commerce optimizan automáticamente el modificador de oferta cuando la campaña principal utiliza la estrategia de oferta de CPC y está en un portafolio configurado para optimizar automáticamente los valores de ajuste de oferta para los objetivos de audiencia. Los modificadores de oferta para [!DNL Microsoft Advertising] destinos de audiencia de remarketing dinámico no están optimizados.

1. En el menú principal, haga clic en **[!UICONTROL Targeting]>[!UICONTROL Audiences]** y luego haga clic en la ficha **[!UICONTROL Targets]**.

1. Select activa la casilla de verificación situada junto a cada destino que se va a editar.

   Para obtener sugerencias sobre cómo seleccionar varias filas, consulte &quot;[Select multiple rows](/help/search-social-commerce/common-tasks/navigation-editing-selection/multiple-rows-select.md)&quot;.

1. En la barra de herramientas de acciones masivas, haga clic en **[!UICONTROL Edit]**.

1. Edite la [configuración de audience target](#audience-targets-edit-settings).

   Deje un campo sin cambiar para conservar el valor existente.

1. Haga clic en **[!UICONTROL Save]**.

## Cambiar el estado de los objetivos de audiencia o eliminarlos {#audience-targets-status}

Puede pausar un público objetivo activo para deshabilitar las pujas por ese destino y luego reanudarlas activándolo. También puede eliminar destinos activos o en pausa.

1. En el menú principal, haga clic en **[!UICONTROL Targeting]>[!UICONTROL Audiences]** y luego haga clic en la ficha **[!UICONTROL Targets]**.

1. (Opcional) Filtre la lista para incluir destinos de audiencia específicos.

1. Select activa la casilla de verificación situada junto a cada destino cuyo estado desee cambiar.

1. En la barra de herramientas de acciones masivas, haga clic en una de las siguientes opciones:

   * **[!UICONTROL Activate]** para activar los destinos seleccionados.

   * **[!UICONTROL Pause]** para pausar los destinos seleccionados.

   * **[!UICONTROL Delete]** para eliminar los destinos seleccionados.

1. En el mensaje de confirmación, haga clic en **[!UICONTROL Confirm]**.

## Copiar todos los datos de las filas seleccionadas en el portapapeles {#copy-to-clipboard}

Copie la información visible en las filas seleccionadas, según los filtros aplicados y las columnas visibles en la vista. La información se guarda como valores separados por tabulaciones (TSV).

1. Select activa la casilla de verificación situada junto a cada fila cuyos datos desee copiar.

1. En la barra de herramientas de acciones masivas, haga clic en **[!UICONTROL Copy]**.

## Configuración de destinatario de audiencia {#audience-targets-edit-settings}

*Destinos de audiencia existentes*

**[!UICONTROL Bid Modifier]:** Cómo cambiar el ajuste de oferta de audiencia:

* *[!UICONTROL Set To]:* Reemplazar el ajuste de oferta existente con el porcentaje especificado.

* *[!UICONTROL Increase]:* Aumente el valor existente en el porcentaje especificado.

* *[!UICONTROL Decrease]:* Reducir el valor existente en el porcentaje especificado.

Para [!UICONTROL Increase] y [!UICONTROL Decrease], escriba un valor no negativo.

Para un valor establecido, el 0 % no ajusta la oferta. Otros valores admitidos van del -90 % al 900 %. Por ejemplo, si la oferta en el nivel de palabra clave es 1 USD y el ajuste de oferta de audiencia es 50 %, la oferta para esa audiencia aumenta a 1,50 USD.

**[!UICONTROL Status]:** Select **[!UICONTROL Active]** para habilitar las pujas o **[!UICONTROL Paused]** para deshabilitar las pujas para el destino.

Al editar un solo destino, se selecciona su estado actual. Cuando edita varios destinos, el campo muestra inicialmente **[!UICONTROL No change]**.

**[!UICONTROL Project Name]:** Un nombre opcional para el trabajo de edición, disponible en **[!UICONTROL ADDITIONAL DETAILS]**. Se genera automáticamente un nombre que puede cambiar.

**[!UICONTROL Description]:** Una descripción opcional del trabajo de edición, disponible en **[!UICONTROL ADDITIONAL DETAILS]**.

>[!MORELIKETHIS]
>
>* [Administrar audiencias](audience-manage.md)
>* [Administrar exclusiones de audiencia para [!DNL Google Ads] y [!DNL Microsoft Advertising]](audience-exclusions.md)

---
title: Administrar exclusiones de audiencia para [!DNL Google Ads] y [!DNL Microsoft Advertising]
description: Obtenga información sobre las exclusiones de audiencia de Google Ads y Microsoft Advertising, incluido cómo eliminar las exclusiones de Google Ads.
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
source-wordcount: '458'
ht-degree: 0%
---
# Administrar exclusiones de audiencia para [!DNL Google Ads] y [!DNL Microsoft Advertising]

*[!DNL Google Ads]y [!DNL Microsoft Advertising] solo cuentas*

>[!NOTE]
>
>Los procedimientos de esta página no se aplican a [!DNL ChatGPT Ads]. Para excluir audiencias personalizadas de una campaña [!DNL ChatGPT Ads], selecciónelas en la configuración &quot;[!UICONTROL Exclude audience]&quot; de [configuración de campaña](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md), en lugar de en la vista [!UICONTROL Exclusions].

La exclusión de audiencias impide que se muestren anuncios en una campaña o grupo de anuncios a usuarios de una [audiencia](audience-manage.md) específica.

No puede editar una exclusión de audiencia existente en esta vista.

Para las cuentas de [!DNL Google Ads], puede excluir cualquier tipo de audiencia. Para las cuentas de [!DNL Microsoft Advertising], solo puede excluir audiencias de remarketing dinámico.

>[!NOTE]
>
>Las exclusiones siempre anulan [destinos de audiencia](audience-targets-manage.md).

## Acerca de la vista [!UICONTROL Exclusions] {#audience-exclusions-view-about}

La vista [!UICONTROL Targeting] > [!UICONTROL Audiences] > [!UICONTROL Exclusions] enumera las exclusiones de audiencia en la vista filtrada del anunciante seleccionado.

Para ver los datos se requiere el permiso [!UICONTROL View Audiences]. La creación de exclusiones, la selección de filas y la eliminación de exclusiones admitidas requieren el permiso [!UICONTROL Edit Audience Exclusions].

### Acciones disponibles

* [Configuración de exclusiones de audiencia](#audience-exclusions-create)

* [Eliminar exclusiones de audiencia](#audience-exclusions-delete)

* [Copiar todos los datos de las filas seleccionadas en el portapapeles](#copy-to-clipboard)

## Configuración de exclusiones de audiencia {#audience-exclusions-create}

La creación de exclusiones requiere el permiso [!UICONTROL Edit Audience Exclusions].

1. En el menú principal, haga clic en **[!UICONTROL Targeting]>[!UICONTROL Audiences]** y luego haga clic en la ficha **[!UICONTROL Exclusions]**.

1. Haga clic en **[!UICONTROL Create Exclusion]**.

1. En **[!UICONTROL Basic Settings]**, seleccione la red publicitaria y la cuenta.

1. Select tiene una o más audiencias de la cuenta. Puede buscar en la lista.

   Las audiencias de coincidencia de cliente de [!DNL Google Ads] solo están disponibles para campañas de búsqueda y compras.

1. Select debe usar al menos una campaña o un grupo de publicidad para excluir las audiencias:

   * Para seleccionar una campaña, haga clic en el círculo de selección que hay junto a ella en la columna **[!UICONTROL Campaigns]**.

   * Para seleccionar grupos de anuncios individuales, haga clic en la flecha situada junto a una campaña para mostrar la columna **[!UICONTROL Adgroups]** y, a continuación, haga clic en el círculo de selección situado junto a cada grupo de anuncios aplicable.

   * Para buscar campañas o grupos de anuncios específicos, haga clic en el icono de filtro en el encabezado de columna correspondiente e introduzca el texto de búsqueda.

   Sus selecciones aparecen bajo **[!UICONTROL Excluded]** en el área **[!UICONTROL Selection]**. Puede seleccionar campañas y sus grupos de publicidad de forma independiente.

1. Haga clic en **[!UICONTROL Review and Save]**.

1. Revise las selecciones. Para realizar cambios, haga clic en **[!UICONTROL Edit]** en la sección correspondiente.

1. Haga clic en **[!UICONTROL Create]**.

## Eliminar exclusiones de audiencia {#audience-exclusions-delete}

*[!DNL Google Ads]exclusiones solamente*

Puede eliminar una o más [!DNL Google Ads] exclusiones de audiencia. No se admite la eliminación de [!DNL Microsoft Advertising] exclusiones en esta vista.

1. En el menú principal, haga clic en **[!UICONTROL Targeting]>[!UICONTROL Audiences]** y luego haga clic en la ficha **[!UICONTROL Exclusions]**.

1. (Opcional) Filtre la lista para incluir exclusiones de audiencia específicas.

1. Select muestra la casilla de verificación situada junto a cada exclusión [!DNL Google Ads] que se va a eliminar. No incluya exclusiones de otra red publicitaria en la selección.

   Para obtener sugerencias sobre cómo seleccionar varias filas, consulte &quot;[Select multiple rows](/help/search-social-commerce/common-tasks/navigation-editing-selection/multiple-rows-select.md)&quot;.

1. En la barra de herramientas de acciones masivas, haga clic en **[!UICONTROL Delete]**.

1. En el mensaje de confirmación, haga clic en **[!UICONTROL Confirm]**.

## Copiar todos los datos de las filas seleccionadas en el portapapeles {#copy-to-clipboard}

Copie la información visible en las filas seleccionadas, según los filtros aplicados y las columnas visibles en la vista. La información se guarda como valores separados por tabulaciones (TSV).

1. Select activa la casilla de verificación situada junto a cada fila cuyos datos desee copiar.

1. En la barra de herramientas de acciones masivas, haga clic en **[!UICONTROL Copy]**.

>[!MORELIKETHIS]
>
>* [Administrar audiencias](audience-manage.md)
>* [Administrar destinatarios para [!DNL Google Ads] y [!DNL Microsoft Advertising]](audience-targets-manage.md)

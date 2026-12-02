---
title: Crear un evento de conversión [!DNL ChatGPT Ads]
description: Obtenga información sobre cómo crear un evento de conversión para una cuenta de [!DNL ChatGPT Ads] y asociarlo a una campaña.
feature: Conversions
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: aed5e38a-3e62-42fa-8d16-cd080729b2a0
    internal-label: Search, Social, & Commerce
  - id: e6916c1b-e939-4e0b-99f5-768e83e1e99f
    internal-label: Conversion tracking
subfeature_v2:
  - id: d068b149-b9d1-421c-9033-a51495366ddc
    internal-label: Conversions
source-git-commit: fe08aecf6e525edee125f7022160b14451492b25
workflow-type: tm+mt
source-wordcount: '314'
ht-degree: 0%
---
# Crear un evento de conversión [!DNL ChatGPT Ads]

*Los anuncios de [!DNL ChatGPT] son una característica piloto de[!DNL OpenAI]*

Un evento de conversión define la acción que desea medir, como una compra o un registro. Cree el evento para una cuenta de [!DNL ChatGPT Ads] y luego asócielo a una campaña.

Antes de empezar, [cree e implemente un píxel](conversion-pixel-chatgpt-create.md) para la cuenta. La creación de un evento de conversión requiere permiso para editar las conversiones.

## Creación de un evento de conversión

1. En el menú principal, haga clic en **[!UICONTROL Goals]>[!UICONTROL Conversions]**.

1. Haga clic en la ficha **[!UICONTROL ChatGPT Ads]**.

1. En la lista **[!UICONTROL ChatGPT ad account]**, seleccione la cuenta.

1. Haga clic en **[!UICONTROL Conversion Events]** y, a continuación, haga clic en **[!UICONTROL Create conversion event]** en la esquina superior derecha.

1. Especifique la [configuración del evento de conversión](#conversion-event-settings).

1. Haga clic en **[!UICONTROL Create event]**.

La creación de un evento en Search, Social y Commerce no implementa el evento en el sitio web. Siga las [!DNL OpenAI] [instrucciones de medición de conversión](https://help.openai.com/en/articles/20001409-conversion-measurement) para enviar el evento correspondiente desde el sitio web.

## Configuración de eventos de conversión {#conversion-event-settings}

**[!UICONTROL Conversion name]:** Un nombre con 1-30 caracteres. El nombre aparece en la configuración de informes y campañas.

**[!UICONTROL Data source]:** El píxel que envía el evento. Select muestra un píxel existente para la cuenta. Si no hay píxeles disponibles, [cree primero un píxel](conversion-pixel-chatgpt-create.md).

**[!UICONTROL Base event]:** La acción que se va a seguir, como *[!UICONTROL Order created]* o *[!UICONTROL Registration completed]*.

Para especificar un evento personalizado, seleccione *[!UICONTROL Enter custom event]* e introduzca el nombre del evento. Utilice de 1 a 64 letras minúsculas, números, guiones bajos o guiones. El nombre no puede ser un nombre de evento integrado y debe coincidir con el evento personalizado enviado desde el sitio web.

**[!UICONTROL Attribution window]:** Período utilizado para atribuir conversiones a interacciones de anuncios: *[!UICONTROL 7 days]*, *[!UICONTROL 14 days]* o *[!UICONTROL 30 days]*. El valor predeterminado es *[!UICONTROL 30 days]*.

## Asocie el evento a una campaña

Cuando [cree o edite una campaña](/help/search-social-commerce/manage/campaigns/campaign-manage.md), seleccione el evento de **[!UICONTROL Conversion events]** en la ficha **[!UICONTROL Campaign Details]**.

* Para una nueva campaña con el objetivo *[!UICONTROL Conversions]*, seleccione exactamente un evento. No puede cambiar el evento después de guardar la campaña.

* Para las campañas con el objetivo *[!UICONTROL Clicks]* o *[!UICONTROL Reach]*, opcionalmente puede seleccionar varios eventos.

Para ver el rendimiento de la conversión, [agregue las métricas de conversión a la vista de campaña](/help/search-social-commerce/common-tasks/data-views/ad-hoc-settings/column-set-edit-sort-icon.md).

>[!MORELIKETHIS]
>
>* [Crear [!DNL ChatGPT Ads] píxel](conversion-pixel-chatgpt-create.md)
>* [[!DNL ChatGPT Ads] configuración de campaña](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md)

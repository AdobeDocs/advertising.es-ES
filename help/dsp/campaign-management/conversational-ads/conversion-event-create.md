---
title: Crear un evento de conversión para [!DNL ChatGPT Ads]
description: Aprenda a crear un evento de conversión basado en píxeles para rastrear u optimizar campañas de ChatGPT Ads.
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 5c8abd9803b9b84634160c93c29da110e232b2a0
workflow-type: tm+mt
source-wordcount: '198'
ht-degree: 0%
---
# Crear un evento de conversión para [!DNL ChatGPT Ads]

*característica de Beta*

Un evento de conversión define la acción que debe realizar un sitio web para medir sus campañas [!DNL ChatGPT Ads]. Al configurar una [campaña](campaign-manage.md#campaign-settings), puede seleccionar eventos de conversión para definir qué acciones del sitio web se cuentan como conversiones para la campaña.

Antes de crear un evento, [cree un píxel de seguimiento](conversion-pixel-create.md) para la misma cuenta de anuncio conversacional y utilícelo como origen de la actividad de conversión.

1. En el menú principal, haga clic en **[!UICONTROL Conversational Ads Beta]**.

1. En el submenú, haga clic en **[!UICONTROL Conversions]**.

1. En la esquina superior derecha, seleccione un anunciante y una cuenta de [!DNL ChatGPT Ads].

1. Haga clic en la ficha **[!UICONTROL Conversion Events]**.

1. Haga clic en **[!UICONTROL Create event]**.

1. Especifique la configuración del evento:

   * **[!UICONTROL Conversion name]:** Escriba un nombre de 1 a 30 caracteres. Este nombre aparece en la configuración de informes y campañas.

   * **[!UICONTROL Data source]:** Select el píxel que envía el evento.

   * **[!UICONTROL Base event]:** Select la acción que se va a seguir, como *Pedido creado* o *Posible cliente creado*. Para especificar una acción personalizada, seleccione **[!UICONTROL Enter custom event]** y, a continuación, escriba **[!UICONTROL Custom event name]**. Utilice de 1 a 64 letras minúsculas, números, guiones bajos (`_`) o guiones (`-`). Un nombre de evento personalizado no puede ser un nombre de evento integrado o `custom`.

   * **[!UICONTROL Attribution window]:** Select *7 días*, *14 días* o *30 días* (valor predeterminado).

1. Haga clic en **[!UICONTROL Create event]**.

>[!MORELIKETHIS]
>
>* [Acerca de [!DNL ChatGPT Ads] en DSP](about.md)
>* [Crear un píxel de seguimiento](conversion-pixel-create.md)
>* [Administrar campañas de anuncios conversacionales](campaign-manage.md)

---
title: Crear un píxel de seguimiento para [!DNL ChatGPT Ads]
description: Aprenda a crear un píxel de seguimiento y copiar su código para medir la actividad del sitio web para los anuncios de ChatGPT.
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
source-wordcount: '195'
ht-degree: 0%
---
# Crear un píxel de seguimiento para [!DNL ChatGPT Ads]

*característica de Beta*

Cree un píxel de seguimiento para enviar la actividad del sitio web a [!DNL ChatGPT Ads]. Un píxel pertenece a una [cuenta de anuncio conversacional](account-manage.md) y no se puede compartir entre cuentas. Después de crear el píxel, [cree un evento de conversión que utilice el píxel](conversion-event-create.md). Cada campaña puede especificar eventos de conversión para optimizarlos o rastrearlos.

Estos píxeles de seguimiento se administran por separado de las métricas de conversión en la vista de DSP [!UICONTROL Settings] > [!UICONTROL Conversions].

1. En el menú principal, haga clic en **[!UICONTROL Conversational Ads Beta]**.

1. En el submenú, haga clic en **[!UICONTROL Conversions]**.

1. En la esquina superior derecha, seleccione un anunciante y una cuenta de [!DNL ChatGPT Ads].

1. Haga clic en la ficha **[!UICONTROL Pixels]**.

1. Haga clic en **[!UICONTROL Create pixel]**.

1. Escriba un **[!UICONTROL Pixel name]** de entre 3 y 30 caracteres.

1. Haga clic en **[!UICONTROL Create pixel]**.

1. En el cuadro de diálogo **[!UICONTROL Copy pixel code]**, haga clic en **[!UICONTROL Copy pixel code]** para copiar el código.

   También puede hacer clic en **[!UICONTROL Copy pixel ID]** para copiar el ID por separado.

1. Haga clic en **[!UICONTROL Done]**.

1. Añada el código de píxel a cada página del sitio web en la que desee medir la actividad.

Para obtener información acerca de cómo implementar el píxel y enviar eventos, consulte la [!DNL OpenAI] [documentación de medición de conversión](https://help.openai.com/en/articles/20001409-conversion-measurement){target="_blank"}.

A continuación, [cree un evento de conversión que utilice el píxel](conversion-event-create.md).

>[!MORELIKETHIS]
>
>* [Acerca de [!DNL ChatGPT Ads] en DSP](about.md)
>* [Crear un evento de conversión](conversion-event-create.md)
>* [Administrar campañas de anuncios conversacionales](campaign-manage.md)

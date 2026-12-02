---
title: Crear un píxel [!DNL ChatGPT Ads]
description: Aprenda a crear un píxel para una cuenta de [!DNL ChatGPT Ads] y a copiar su código de instalación.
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
source-wordcount: '230'
ht-degree: 0%
---
# Crear un píxel [!DNL ChatGPT Ads]

*Los anuncios de [!DNL ChatGPT] son una característica piloto de[!DNL OpenAI]*

Un píxel [!DNL ChatGPT Ads] mide la actividad del sitio web para una cuenta [!DNL ChatGPT Ads]. Después de crear e implementar el píxel, puede utilizarlo como fuente de datos para [eventos de conversión](conversion-event-chatgpt-create.md). Cada píxel se guarda para el anunciante seleccionado y no se puede compartir entre anunciantes.

Antes de empezar, [conecta tu cuenta de publicidad](/help/search-social-commerce/manage/accounts/api-accounts/api-account-manage.md#create-account) a Search, Social y Commerce. La creación de un píxel requiere permiso para editar conversiones.

Para obtener más información sobre cómo funciona la medición de conversión en [!DNL ChatGPT Ads] y cómo mejorar la calidad de la medición, consulte la [[!DNL ChatGPT Ads] documentación sobre la medición de conversión](https://help.openai.com/en/articles/20001409-conversion-measurement).

1. En el menú principal, haga clic en **[!UICONTROL Goals]>[!UICONTROL Conversions]**.

1. Haga clic en la ficha **[!UICONTROL ChatGPT Ads]**.

1. En la lista **[!UICONTROL ChatGPT ad account]**, seleccione la cuenta.

1. Haga clic en **[!UICONTROL Pixel]** y, a continuación, haga clic en **[!UICONTROL Create pixel]** en la esquina superior derecha.

1. Escriba **[!UICONTROL Pixel name]** con 3-30 caracteres.

1. Haga clic en **[!UICONTROL Create pixel]**.

1. En el cuadro de diálogo **[!UICONTROL Copy Pixel Code]**, haga clic en ![Copiar código de píxel](/help/search-social-commerce/assets/clone-new.png "Copiar código de píxel ")**[!UICONTROL Copy pixel code]**&#x200B;junto al código.

   Para copiar **[!UICONTROL Pixel ID]** por separado, haga clic en ![Copiar ID de píxel](/help/search-social-commerce/assets/clone-new.png "Copiar ID de píxel ")**[!UICONTROL Copy pixel ID]**&#x200B;junto al ID.

1. Agregue el código copiado a cada página del sitio web en la que desee medir la actividad y las conversiones. Siga las [!DNL OpenAI] [instrucciones de medición de conversión](https://help.openai.com/en/articles/20001409-conversion-measurement) para implementar el píxel y los eventos que desee rastrear.

A continuación, [cree un evento de conversión](conversion-event-chatgpt-create.md) que use el píxel como origen de datos.

>[!MORELIKETHIS]
>
>* [Crear [!DNL ChatGPT Ads] evento de conversión](conversion-event-chatgpt-create.md)
>* [[!DNL ChatGPT Ads] configuración de campaña](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md)

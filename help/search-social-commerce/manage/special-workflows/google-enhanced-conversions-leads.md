---
title: Implementar [!DNL Google Ads] conversiones mejoradas para posibles clientes
description: Obtenga información acerca del flujo de trabajo para configurar [!DNL Google Ads] conversiones mejoradas para posibles clientes.
feature: Search Campaign Management, Conversions
exl-id: b708c9f2-2962-45d9-8780-4e96ef2ae8f7
TQID: 'https://experienceleague.adobe.com/yFJJ662wcsm2KLzCIpxXo6F8nPsklVItHMTBk1h6wHg'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
  - id: e6916c1b-e939-4e0b-99f5-768e83e1e99f
    internal-label: Conversion tracking
subfeature_v2:
  - id: d068b149-b9d1-421c-9033-a51495366ddc
    internal-label: Conversions
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 88213dbad1b6f889b39a9e2bcdd5aa7b839df4e3
workflow-type: tm+mt
source-wordcount: '430'
ht-degree: 0%
---
# Implementar [!DNL Google Ads] conversiones mejoradas para posibles clientes

*[!DNL Google Ads]solo cuentas*

[[!DNL Google Ads] las conversiones mejoradas para posibles clientes](https://support.google.com/google-ads/answer/9888656) le permiten asignar usuarios a conversiones sin conexión mediante los datos de conversión de origen. Utilice conversiones mejoradas para posibles clientes en entornos en los que los ID de clic no están disponibles, como para rastrear ventas por teléfono o correo electrónico resultantes de posibles clientes en sitios web.

En Buscar, Social y Commerce, puede:

* [Vea sus conversiones mejoradas existentes para posibles clientes](/help/search-social-commerce/goals/conversions/conversion-metrics-manage.md) en [!UICONTROL Goals] > [!UICONTROL Conversions] en la ficha [!UICONTROL Other Networks].

  Search, Social y Commerce sincronizan sus conversiones mejoradas existentes para posibles clientes diariamente a las 05:00 en el huso horario del anunciante.

* Cree conversiones mejoradas para posibles clientes.

* Cargue datos de conversión de origen y sin conexión para asignarlos a sus conversiones mejoradas para posibles clientes.

* Incluya sus conversiones mejoradas para posibles clientes como métricas dentro de los informes y como métricas ponderadas dentro de los objetivos de optimización.

Para utilizar esta función, complete los siguientes pasos. Los pasos para crear etiquetas de seguimiento de conversión y para crear acciones de conversión se pueden invertir de forma opcional.

1. En [!DNL Google Ads], adherirse a las conversiones mejoradas para posibles clientes:

   1. Abra la configuración de conversión de la cuenta.

   1. Select ofrece la opción de mejorar las conversiones para los posibles clientes y aceptar los términos de servicio.

   1. Select especifica si se debe usar una etiqueta [!DNL Google] o [!DNL Google Tag Manager] para crear la etiqueta de conversión.

1. Configure e implemente una etiqueta para realizar el seguimiento de la acción de conversión.

   Para obtener instrucciones, consulte la ayuda de [!DNL Google Ads] para crear etiquetas para las conversiones mejoradas de posibles clientes [mediante una [!DNL Google] etiqueta](https://support.google.com/google-ads/answer/11021502) o [mediante [!DNL Google Tag Manager]](https://support.google.com/google-ads/answer/11347292).

1. Cree una acción de conversión para la conversión mejorada de posibles clientes en [Search, Social y Commerce](/help/search-social-commerce/goals/conversions/conversion-action-google-create.md) o en [Google Ads](https://support.google.com/google-ads/answer/12216226).

   Si crea la acción de conversión en Buscar, Social y Commerce, seleccione **[!UICONTROL Create Conversion]** como **[!UICONTROL Setup Method]** y **[!UICONTROL Import conversion]** como **[!UICONTROL Type of conversions]**. Puede crear acciones de conversión para cuentas individuales de [!DNL Google Ads], no a nivel de cuenta de administrador.

1. Siempre que sea necesario, cargue datos de origen, incluidas direcciones de correo electrónico con hash o números de teléfono, para atribuirlos a la conversión de una cuenta especificada. Puede completar este paso desde [Search, Social y Commerce](/help/search-social-commerce/goals/conversions/conversions-upload-offline-enhanced-conversions.md) o desde [!DNL Google Data Manager].

   * En Search, Social y Commerce, puede descargar una plantilla en formato [!DNL Microsoft Excel], escribir los datos de conversión y guardar el archivo localmente y, a continuación, cargar el archivo editado. La plantilla incluye columnas para indicar si se dio el consentimiento del usuario para cargar datos en [!DNL Google] con fines publicitarios y de personalización de anuncios.

     Todos los datos cargados se sincronizan en tiempo real con [!DNL Google Ads].

   * Para obtener más información sobre cómo cargar datos mediante [!DNL Google Data Manager], consulte &quot;[Acerca del administrador de datos](https://support.google.com/google-ads/answer/14639041)&quot;.

>[!MORELIKETHIS]
>
>* [Crear una acción de conversión para una  [!DNL Google Ads] conversión mejorada para posibles clientes](/help/search-social-commerce/goals/conversions/conversion-action-google-create.md)
>* [Cargar datos de conversión sin conexión para conversiones mejoradas](/help/search-social-commerce/goals/conversions/conversions-upload-offline-enhanced-conversions.md)

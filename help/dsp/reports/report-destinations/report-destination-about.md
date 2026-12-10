---
title: Acerca de los destinos de informe
description: Obtenga información sobre la administración de ubicaciones de entrega para los informes personalizados.
feature: DSP Custom Reports
exl-id: f1cc7a0d-13cb-4a27-816b-897f373984a6
TQID: 'https://experienceleague.adobe.com/l9Fbughu2gYhR6rZujlWI0NNXtvMXtk3flVcmYZTceQ'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
  - id: a8f4be51-fec2-5e52-b41e-a611c28e444c
    internal-label: DSP Custom Reports
subfeature_v2:
  - id: cc3b7f3c-58f0-4ba4-b808-391002930fd4
    internal-label: Custom reports
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 8731ed75ef127c285618a232d247df931d0b7bcf
workflow-type: tm+mt
source-wordcount: '223'
ht-degree: 3%
---
# Acerca de los destinos de informe

Puede crear y administrar ubicaciones de entrega, denominadas *[!DNL report destinations]*, para sus informes personalizados. Una vez configurados los destinos de los informes, puede configurar cada uno de los informes personalizados para que se envíen a una o varias ubicaciones de un solo tipo de destino. Una vez guardado un informe, no se puede cambiar el tipo de destino.

## Disponible [!UICONTROL Destination Types]

* [!DNL Amazon Simple Storage Service] ([!DNL S3])
* FTP
* SSL de FTP (en versión beta)
* [!DNL Google Sheets]: el destino guardado contiene credenciales de cuenta de servicio. Cada informe especifica su hoja de cálculo de destino y su hoja de cálculo por separado, y el formulario del informe acepta un destino activo. Para usar los datos entregados en [!DNL Google Data Studio] paneles, consulte &quot;[Usar datos de informe personalizados en Google Data Studio](/help/dsp/reports/report-google-data-studio.md)&quot;.
* SFTP

>[!NOTE]
>
> También puede enviar los informes personalizados a los destinatarios de correo electrónico, que no requieren un destino de informe guardado. Puede especificar destinatarios de correo electrónico, en lugar de destinos guardados, dentro de la configuración del informe.

## La vista [!UICONTROL Report Destinations]

La vista [!UICONTROL Report Destinations] muestra todos los destinos existentes y el número de informes vinculados a cada uno. Puede filtrar la lista por tipo de destino.

Puede crear nuevos destinos y editar y eliminar destinos existentes desde esta vista.

>[!NOTE]
>
>La actualización de las credenciales de los destinos de informe existentes no interrumpe la entrega de informes siempre que las credenciales sean válidas.

![Destinos del informe](/help/dsp/assets/report-destinations.png)

>[!MORELIKETHIS]
>
>* [Crear un destino de informe](/help/dsp/reports/report-destinations/report-destination-create.md)
>* [Configuración de destino del informe](/help/dsp/reports/report-destinations/report-destination-settings.md)
>* [Editar un [!UICONTROL Report Destination]](/help/dsp/reports/report-destinations/report-destination-edit.md)
>* [Eliminar un destino de informe](/help/dsp/reports/report-destinations/report-destination-delete.md)

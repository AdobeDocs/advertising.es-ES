---
title: Configuración de destino del informe
description: Consulte los detalles necesarios para los destinos de informe, por tipo de destino.
feature: DSP Custom Reports
exl-id: 1437ceea-111a-4c2e-a439-037b3a35865c
TQID: 'https://experienceleague.adobe.com/VB5UY9vm147LQJMKKyGOlhZdNcq6mVDYTT0Ef4RcwVs'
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
  - id: e8b92199-d82f-4b20-9fc3-ffe694f93ce5
    internal-label: Planner
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: d5a6146a6904947286f570f9acf0566b21d5b909
workflow-type: tm+mt
source-wordcount: '486'
ht-degree: 0%
---
# Configuración de destino del informe

Los detalles necesarios para los destinos de informe que no son de correo electrónico varían según el tipo de destino.

>[!NOTE]
>
> También puede enviar los informes personalizados a los destinatarios de correo electrónico, que no requieren un destino de informe guardado. Puede especificar destinatarios de correo electrónico, en lugar de destinos guardados, dentro de la configuración del informe.

## [!UICONTROL FTP]

**[!UICONTROL Name]:** Un nombre que le ayudará a identificar el destino.

**[!UICONTROL Server]:** El nombre de host del servidor.

**[!UICONTROL Port]:** El número de puerto que se va a usar en el servidor. El valor predeterminado es *[!UICONTROL 21]*.

**[!UICONTROL Username]:** El nombre de usuario para iniciar sesión en el servidor.

**[!UICONTROL Password]:** Contraseña para iniciar sesión en el servidor.

**[!UICONTROL Path (Optional)]:** Ruta de acceso del servidor en el que se cargan los archivos.

## [!UICONTROL FTP SSL]

**[!UICONTROL Name]:** Un nombre que le ayudará a identificar el destino.

**[!UICONTROL Server]:** El nombre de host del servidor.

**[!UICONTROL Port]:** El número de puerto que se va a usar en el servidor. El valor predeterminado es *[!UICONTROL 21]*.

**[!UICONTROL Username]:** El nombre de usuario para iniciar sesión en el servidor.

**[!UICONTROL Password]:** Contraseña para iniciar sesión en el servidor.

**[!UICONTROL Path (Optional)]:** Ruta de acceso del servidor en el que se cargan los archivos.

## [!UICONTROL Google Sheets] {#google-sheets}

**[!UICONTROL Name]:** Un nombre que le ayudará a identificar el destino.

**[!UICONTROL GCP Key (JSON content)]:** El contenido completo de la clave JSON para la cuenta de servicio [!DNL Google Cloud] utilizada para la entrega de informes, no un nombre de archivo o una ruta de acceso. La clave debe ser una clave de cuenta de servicio válida que [!DNL Google] acepte. Al guardar el destino, DSP valida la clave con [!DNL Google], pero no comprueba el acceso a la hoja de cálculo u hoja de cálculo de destino del informe.

Expanda **[!UICONTROL How to create a GCP key]** para obtener instrucciones que permitan habilitar [!DNL Google Sheets API], crear una cuenta de servicio, descargar su clave JSON y compartir la hoja de cálculo con la cuenta de servicio como *[!UICONTROL Editor]*.

Comparta cada hoja de cálculo de destino con la dirección de correo electrónico de la cuenta de servicio, que es el valor `client_email` de la clave JSON, y conceda permiso para editarla. Si reemplaza la clave por credenciales para una cuenta de servicio diferente, conceda a la nueva cuenta de servicio acceso a todas las hojas de cálculo utilizadas por los informes vinculados.

Si se rechaza la clave, compruebe que el contenido JSON esté completo y pregunte al administrador de [!DNL Google Cloud] si la clave se ha deshabilitado, eliminado o revocado. Si se agota el tiempo de espera de la verificación de [!DNL Google] o no está disponible, intente guardar de nuevo.

>[!IMPORTANT]
>
>La clave JSON contiene credenciales privadas. No lo incluya en informes, hojas de cálculo o capturas de pantalla.

El destino solo almacena las credenciales. Especifique la hoja de cálculo de destino y la hoja de cálculo en [configuración del informe](/help/dsp/reports/report-settings.md#google-sheets-delivery). Para obtener el flujo de trabajo completo para el uso de los datos entregados en los paneles de [!DNL Google Data Studio], consulte &quot;[Usar datos de informe personalizados en Google Data Studio](/help/dsp/reports/report-google-data-studio.md)&quot;.

## [!UICONTROL S3]

**[!UICONTROL Name]:** Un nombre que le ayudará a identificar el destino.

**[!UICONTROL S3 Bucket URL]:** Ruta de acceso completa a la carpeta en el bloque [!DNL Amazon Simple Storage Service] (S3) en el que se ha cargado el informe. Ejemplo: `s3://dsp_account/reports`

**[!UICONTROL Access Key ID]:** Identificador de clave de acceso al bloque ([!DNL Amazon S3]) (proporcionado por [!DNL Amazon]).

**[!UICONTROL Secret Access Key]:** La clave de acceso secreta del contenedor ([!DNL Amazon S3]) (proporcionada por [!DNL Amazon]).

## [!UICONTROL SFTP]

**[!UICONTROL Name]:** Un nombre que le ayudará a identificar el destino.

**[!UICONTROL Server]:** El nombre de host del servidor.

**[!UICONTROL Port]:** El número de puerto que se va a usar en el servidor. El valor predeterminado es *[!UICONTROL 21]*.

**[!UICONTROL Username]:** El nombre de usuario para iniciar sesión en el servidor.

**[!UICONTROL Password]:** Contraseña para iniciar sesión en el servidor.

**[!UICONTROL Path (Optional)]:** Ruta de acceso del servidor en el que se cargan los archivos.

>[!MORELIKETHIS]
>
>* [Acerca de los destinos del informe](/help/dsp/reports/report-destinations/report-destination-about.md)
>* [Crear un destino de informe](/help/dsp/reports/report-destinations/report-destination-create.md)
>* [Editar un [!UICONTROL Report Destination]](/help/dsp/reports/report-destinations/report-destination-edit.md)
>* [Eliminar un destino de informe](/help/dsp/reports/report-destinations/report-destination-delete.md)

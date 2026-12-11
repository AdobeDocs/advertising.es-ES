---
title: Usar datos de informe personalizados en [!DNL Google Data Studio]
description: Aprenda a entregar datos de informe personalizados de DSP a [!DNL Google Sheets] para su uso en [!DNL Google Data Studio].
feature: DSP Custom Reports
source-git-commit: 1a2f941788dd063406ba3e8d02a995be21b319b4
workflow-type: tm+mt
source-wordcount: '491'
ht-degree: 0%
---
# Usar datos de informe personalizados en [!DNL Google Data Studio]

Puede enviar datos de informe personalizados de DSP a [!DNL Google Sheets] y usar el conector nativo [!DNL Google Sheets] en [!DNL Google Data Studio] para generar los paneles. DSP envía los datos del informe a una hoja de cálculo; [!DNL Google Data Studio] lee la hoja de cálculo en lugar de conectarse directamente a DSP.

<!-- Author review before publication: Confirm release availability and end-to-end delivery. The supplied workflow specifies replacement rather than appending; the delivery implementation wasn't found for independent verification. Verify empty results, formats, metadata/header removal, numeric/date handling, size limits, and delivery-error notifications. Verify report editing and copying: the inspected UI loads existing subscriptions without restoring the spreadsheet and worksheet metadata used to save Google Sheets targets. -->

[!DNL Google Sheets] destinos no son compatibles con los informes [!UICONTROL Household Conversions].

## Requisitos previos

* Una cuenta de servicio [!DNL Google Cloud] con una clave JSON válida y permiso para editar la hoja de cálculo de destino. Consulte la &quot;[!UICONTROL Google Sheets] configuración de destino&quot; en &quot;[Configuración de destino de informe](/help/dsp/reports/report-destinations/report-destination-settings.md#google-sheets)&quot;.
* Hoja de cálculo y hoja de cálculo [!DNL Google Sheets] existente para los datos del informe.
* Acceso a [!DNL Google Data Studio] mediante una cuenta de [!DNL Google] que puede leer la hoja de cálculo.

Utilice una hoja de cálculo específica para la entrega de DSP. Mantener los datos y fórmulas de enriquecimiento en hojas de cálculo independientes y no configurar distintos informes para que escriban en la misma hoja de cálculo.

## Configuración del envío de informes

1. Siga el procedimiento de &quot;[Crear un destino de informe](/help/dsp/reports/report-destinations/report-destination-create.md)&quot; para crear un destino de [!DNL Google Sheets] con **[!UICONTROL GCP Key (JSON content)]** para la cuenta de servicio. Consulte los [requisitos de credenciales](/help/dsp/reports/report-destinations/report-destination-settings.md#google-sheets).

1. Siga el procedimiento de &quot;[Crear un informe personalizado](report-create.md)&quot; para configurar los datos del informe y programar la entrega. Select **[!UICONTROL Google Sheets]** como **[!UICONTROL Destination Type]**, elija el destino guardado de **[!UICONTROL GCP Key]** e introduzca **[!UICONTROL Spreadsheet ID]** y **[!UICONTROL Sheet Name]**. Consulte la [configuración de envío](report-settings.md) para conocer los requisitos de campo.

1. Una vez ejecutado el informe, compruebe que los datos esperados estén disponibles en la hoja de cálculo.

Cada envío reemplaza los datos de informe existentes en la hoja de cálculo de destino en lugar de anexar nuevas filas.

## Conectar la hoja de cálculo a [!DNL Google Data Studio]

Para crear paneles y visualizaciones en [!DNL Google Data Studio], siga las instrucciones de [!DNL Google] en &quot;[Conectarse a hojas de cálculo de Google](https://docs.cloud.google.com/data-studio/connect-to-google-sheets)&quot; para conectar [!DNL Google Data Studio] a la hoja de cálculo que está configurada en la configuración de envío del informe de DSP.

Antes de crear el tablero, compruebe la salida de DSP entregada. Si aparecen filas de descripción del informe (como un nombre de informe o una marca de tiempo de generación) encima de los encabezados de columna, deje esas filas fuera del rango de datos del conector. Confirme que las fechas y métricas de DSP se interpretan correctamente en la fuente de datos.

La generación de informes de DSP y la actualización de los datos de [!DNL Google Data Studio] son independientes. Una programación de informes de DSP controla cuándo se envían nuevos datos a la hoja de cálculo; no garantiza que un panel abierto muestre inmediatamente los nuevos datos.

## Resolución de problemas

* **No se puede guardar el destino:** Compruebe los [requisitos de clave de cuenta de servicio](/help/dsp/reports/report-destinations/report-destination-settings.md#google-sheets).
* **El destino guardado no aparece en la lista:** Compruebe la configuración de [[!UICONTROL GCP Key]](report-settings.md#google-sheets-delivery) para ver los requisitos de la cuenta y las instrucciones para actualizar la lista.
* **La hoja de cálculo no se ha actualizado:** Compruebe el estado del informe, el identificador de la hoja de cálculo y el nombre exacto de la hoja de cálculo. Compruebe que la hoja de cálculo sigue existiendo y que la cuenta de servicio sigue teniendo permiso para editar la hoja de cálculo. Si sigue sin recibir los datos esperados, póngase en contacto con el equipo de cuenta de Adobe.
* **El panel muestra datos antiguos:** Compruebe los datos más recientes de la hoja de cálculo antes de investigar la configuración de actualización del origen de datos en [!DNL Google Data Studio].
* **Las fechas o métricas tienen tipos de campo incorrectos:** Compruebe los valores de origen y los tipos de campo en [!DNL Google Data Studio]. Mantenga el orden y los nombres de las columnas del informe coherentes con la fuente de datos del tablero.
* **Cambios en la clave de cuenta de servicio:** Siga el procedimiento de &quot;[Editar un destino de informe](/help/dsp/reports/report-destinations/report-destination-edit.md)&quot; con las [credenciales actualizadas](/help/dsp/reports/report-destinations/report-destination-settings.md#google-sheets).

>[!MORELIKETHIS]
>
>* &quot;[Acerca de los informes personalizados](report-about.md)&quot;
>* &quot;[Configuración de informe personalizado](report-settings.md)&quot;
>* &quot;[Acerca de los destinos del informe](/help/dsp/reports/report-destinations/report-destination-about.md)&quot;
>* &quot;[Configuración de destino de informe](/help/dsp/reports/report-destinations/report-destination-settings.md)&quot;

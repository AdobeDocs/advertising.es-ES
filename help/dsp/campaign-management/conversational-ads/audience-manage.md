---
title: Administrar audiencias personalizadas para [!DNL ChatGPT Ads]
description: Aprenda a crear y eliminar audiencias de lista de clientes para campañas de ChatGPT Ads.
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
source-wordcount: '402'
ht-degree: 0%
---
# Administrar audiencias personalizadas para [!DNL ChatGPT Ads]

*característica de Beta*

Cree audiencias personalizadas a partir de listas de clientes para segmentar o excluir personas en sus campañas de [!DNL ChatGPT Ads]. Estas audiencias pertenecen a la [cuenta de anuncios conversacionales](account-manage.md) seleccionada y se administran por separado de las audiencias normales de DSP.

La vista [!UICONTROL Conversational Ads Beta] > [!UICONTROL Audiences] enumera el estado, el recuento de usuarios coincidentes, la descripción y el ID de audiencia de cada audiencia. Los recuentos de usuarios coincidentes se muestran como intervalos, no como el número de identificadores cargados.

## Crear una audiencia personalizada {#audience-create}

Una audiencia no se puede editar después de crearla. Para usar una lista de clientes diferente, crea una audiencia nueva y actualiza la [segmentación de campaña](campaign-manage.md#campaign-settings).

### Preparación del archivo de audiencia

Utilice un archivo CSV o TXT no vacío de hasta 500 MB. Los identificadores admitidos son direcciones de correo electrónico y números de teléfono sin procesar o con hash SHA-256, e ID de publicidad de Android (GAID) sin procesar.

* **CSV:** incluye encabezados que identifican los datos de cada columna. Los encabezados admitidos son `email`, `phone_number`, `phone`, `email_sha256`, `phone_number_sha256` y `gaid`.

* **TXT:** Incluir un identificador por línea. Seleccionará el tipo de identificador al cargar el archivo.

### Cargar la lista y crear la audiencia

1. En el menú principal, haga clic en **[!UICONTROL Conversational Ads Beta]**.

1. En el submenú, haga clic en **[!UICONTROL Audiences]**.

1. En la esquina superior derecha, seleccione un anunciante y una cuenta de [!DNL ChatGPT Ads].

1. Haga clic en **[!UICONTROL Create audience]**.

1. Escriba un **[!UICONTROL Audience name]** y un **[!UICONTROL Description]** opcional.

1. Para **[!UICONTROL Audience file]**, haga clic en **[!UICONTROL Choose file]**, y después busque y seleccione el archivo.

1. (Solo archivos TXT) Select **[!UICONTROL Identifier type]**: *Correo electrónico*, *Teléfono*, *ID de publicidad de Android (GAID)*, *Correo electrónico con hash (SHA-256)* o *Teléfono con hash (SHA-256)*.

1. Lea las directivas de privacidad vinculadas y, a continuación, seleccione **[!UICONTROL I agree to these privacy policies.]**.

1. Haga clic en **[!UICONTROL Create audience]**.

El procesamiento puede tardar un poco. Haga clic en **[!UICONTROL Refresh]** para actualizar el estado de la audiencia y el recuento de usuarios coincidentes. Si la creación tarda más de lo normal, vuelva a comprobar la lista después de unos minutos antes de intentar crear la audiencia de nuevo.

### Uso de una audiencia en una campaña {#audience-eligibility}

Use los campos [!UICONTROL Include audience] y [!UICONTROL Exclude audience] en la [configuración de campaña](campaign-manage.md#campaign-settings):

* **Inclusión:** La audiencia debe estar lista y tener al menos 25.000 usuarios coincidentes.

* **Exclusión:** La audiencia debe estar lista, pero no hay un recuento mínimo de usuarios coincidentes.

No se pueden seleccionar audiencias que aún se están procesando, que no se han procesado correctamente o que no tienen usuarios coincidentes. No se puede incluir y excluir a la misma audiencia.

## Eliminar una audiencia personalizada {#audience-delete}

Al eliminar una audiencia, se archiva en [!DNL OpenAI]. No se puede deshacer la acción.

1. En el menú principal, haga clic en **[!UICONTROL Conversational Ads Beta]**.

1. En el submenú, haga clic en **[!UICONTROL Audiences]**.

1. En la esquina superior derecha, seleccione un anunciante y una cuenta de [!DNL ChatGPT Ads].

1. En la columna **[!UICONTROL Actions]** de la audiencia, haga clic en **[!UICONTROL ...]>[!UICONTROL Delete]**.

1. En el mensaje de confirmación, haga clic en **[!UICONTROL Delete audience]**.

>[!MORELIKETHIS]
>
>* [Acerca de [!DNL ChatGPT Ads] en DSP](about.md)
>* [Administrar campañas de anuncios conversacionales](campaign-manage.md)
>* [Administrar cuentas de anuncios conversacionales](account-manage.md)

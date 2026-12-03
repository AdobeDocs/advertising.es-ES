---
title: Administrar cuentas de anuncios conversacionales de [!DNL ChatGPT Ads]
description: Aprenda a crear y administrar cuentas de anuncios conversacionales de ChatGPT Ads y a configurar los ajustes de la cuenta en DSP.
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 381a983bb0dd81bdf7eb169c5630cee59a127f42
workflow-type: tm+mt
source-wordcount: '904'
ht-degree: 0%
---
# Administrar cuentas de anuncios conversacionales de [!DNL ChatGPT Ads]

*característica de Beta*

Crear y administrar [[!DNL ChatGPT Ads] cuentas de anuncios conversacionales en DSP](about.md)&quot;.

## La vista [!UICONTROL Conversational Ads Beta] > [!UICONTROL Accounts] {#accounts-view}

La ficha [!UICONTROL Conversational Ads Beta] > [!UICONTROL Accounts] enumera las cuentas de [!DNL OpenAI] del anunciante seleccionado. La información de cada cuenta incluye:

**[!UICONTROL Status]:** Indica si la cuenta está mostrando actualmente anuncios: *Activo* o *En pausa*. No puede cambiar el estado de una cuenta; póngase en contacto con el equipo de cuenta de Adobe si desea pausar o reactivar una cuenta.

**[!UICONTROL Review status]:** El estado de revisión [!DNL OpenAI]: *En revisión*, *Aprobado* o *Desaprobado*. Mantenga el cursor sobre el estado por el motivo, si hay alguno disponible.

**[!UICONTROL Active campaigns]:** Número de campañas activas actualmente en la cuenta.

**[!UICONTROL Media Cost]:** Gasto de medios de la cuenta.

**[!UICONTROL Total Cost]:** Gasto de medios de la cuenta más [!DNL Adobe] cargos de tecnología e impuestos estimados.

**[!UICONTROL Conversions]:** El número de conversiones registradas para la cuenta.

### Acciones disponibles

* [Ver límites de cuenta](#account-limits)

<!-- * [Refresh information about your accounts](#refresh) -- Add topic below. -->

* [Crear una cuenta](#account-create)

* [Editar una cuenta](#account-edit)

* [Actualizar la lista de cuentas](#account-refresh)

* [Vuelva al menú principal de DSP](#return-to-menu)

## Administrar cuentas

### Ver límites de cuenta {#account-limits}

Un límite de cuenta limita el gasto total de una cuenta en un intervalo de fechas específico. Puede ver los límites de una cuenta, pero solo su equipo de cuenta de Adobe puede crearlos, editarlos o eliminarlos.

1. En el menú principal, haga clic en **[!UICONTROL Conversational Ads Beta]**.

1. En la vista **[!UICONTROL Accounts]**, mantenga el cursor sobre la fila de la cuenta y haga clic en **[!UICONTROL ...]>[!UICONTROL View account limit]**.

La página [!UICONTROL Account limits] enumera cada límite de la cuenta:

**[!UICONTROL Name]:** El nombre del límite.

**[!UICONTROL Amount]:** Límite total de gasto para el período límite.

**[!UICONTROL Period]:** Intervalo de fecha al que se aplica el límite.

**[!UICONTROL Status]:** *Activo*, *Próximo* o *Completado*.

**[!UICONTROL Media Cost]:** Cantidad gastada hasta el momento dentro del período límite.

>[!NOTE]
>
>No puede editar ni eliminar los límites completados y los períodos de límite de la misma cuenta no se pueden superponer.

### Crear una cuenta de anuncio conversacional [!DNL ChatGPT Ads] {#account-create}

Para crear más de dos cuentas de [!DNL ChatGPT Ads] para un anunciante, comuníquese con el equipo de cuenta de Adobe.

1. En el menú principal, haga clic en **[!UICONTROL Conversational Ads Beta]**.

1. Realice una de las siguientes acciones:

   * (Solo su primera cuenta) En la pantalla de bienvenida, haga clic en **[!UICONTROL Create an Account]**.

   * En la vista **[!UICONTROL Accounts]**, seleccione un anunciante y haga clic en **[!UICONTROL Create Account]**.

1. Especifique la [configuración de la cuenta](#account-settings).

1. Select marcó la casilla **[!UICONTROL I agree to these terms and conditions.]**.

1. Haga clic en **[!UICONTROL Create account]**.

Las cuentas nuevas se crean en estado pausado mientras [!DNL OpenAI] las revisa. DSP activa la cuenta una vez que se aprueba.

### Editar una cuenta de publicidad conversacional de [!DNL ChatGPT Ads] {#account-edit}

Puede editar el nombre de cuenta, el nombre comercial legal, el nombre de marca, el sitio web, el icono de favoritos y la configuración de seguimiento de una cuenta después de crearla.

1. En el menú principal, haga clic en **[!UICONTROL Conversational Ads Beta]**.

1. En la vista **[!UICONTROL Accounts]**, mantenga el cursor sobre la fila de la cuenta y haga clic en **[!UICONTROL ...]>[!UICONTROL Edit account]**.

1. Editar la [configuración de la cuenta](#account-settings).

1. Haga clic en **[!UICONTROL Save changes]**.

>[!IMPORTANT]
>
>Al cambiar el nombre legal de la empresa, la marca, el sitio web o el icono de favoritos, se reinicia la revisión de la cuenta de [!DNL OpenAI]. La cuenta no volverá a mostrar anuncios hasta que se vuelva a aprobar la cuenta. Cambiar solo la configuración de seguimiento no reinicia la revisión de la cuenta.

### Actualizar la lista de cuentas {#account-refresh}

Volver a mostrar la lista de cuentas cuando otros usuarios hayan realizado cambios o adiciones.

1. En el menú principal, haga clic en **[!UICONTROL Conversational Ads Beta]**.

1. En la vista **[!UICONTROL Accounts]**, haga clic en **[!UICONTROL Refresh]** en la lista de cuentas.

### Vuelva al menú principal de DSP {#return-to-menu}

* Encima del menú principal, haga clic en **[!UICONTROL Back to DSP]**.

### [!DNL ChatGPT Ads] configuración de cuenta de publicidad conversacional {#account-settings}

**[!UICONTROL Account name]:** El nombre usado para identificar la cuenta de publicidad cuando la administra.

**[!UICONTROL Use this as your brand and legal business name]:** usa el nombre de cuenta como nombre de marca y nombre comercial válido. Esta opción está seleccionada de forma predeterminada. Desactive la casilla de verificación para introducir nombres separados.

**[!UICONTROL Legal business name]:** (cuando usa nombres separados) El nombre comercial registrado de la organización, tal como se muestra en los documentos oficiales. [!DNL OpenAI] usa este nombre para la verificación y la facturación.

**[!UICONTROL Brand name]:** (Cuando usa nombres separados) El nombre mostrado a las personas que ven sus anuncios en [!DNL ChatGPT].

La cuenta, la empresa legal y los nombres de marca deben incluir de 2 a 1000 caracteres cada uno y no pueden incluir `<` ni `>`.

**[!UICONTROL Advertiser Website]:** Dirección URL del sitio web del anunciante, que comienza por `http://` o `https://`.

**[!UICONTROL Country]:** El país en el que la organización está registrada legalmente (no el país en el que publicará anuncios). Debe ser el mismo que el país utilizado para el contrato DSP de la organización. No puede cambiar este valor después de guardar la cuenta.

**[!UICONTROL Currency]:** (solo lectura) La divisa que el equipo de cuenta de Adobe configura para la cuenta de [!DNL ChatGPT Ads]. Puede ser diferente a la moneda de su cuenta de DSP, que se puede ver en cualquier otra parte de DSP. **Nota:** Independientemente de este valor, todas las facturas de uso estarán en la *divisa de facturación* usada para la cuenta de DSP.

**[!UICONTROL Timezone]:** (solo lectura) Zona horaria que el equipo de la cuenta de Adobe configura para la cuenta de [!DNL ChatGPT Ads]. Puede no coincidir con la zona horaria de la cuenta de DSP, que puede verse en cualquier otra parte de DSP. **Nota:** Independientemente de este valor, todas las facturas de uso representarán la *zona horaria de facturación* usada para la cuenta de DSP.

**[!UICONTROL Favicon]:** La imagen se muestra con el nombre de la marca en sus anuncios. El archivo debe estar en formato JPG, PNG o WEBP y tener un mínimo de 256 x 256 píxeles.

Para cargar un icono, haga clic en **[!UICONTROL Upload favicon]** (cuentas nuevas) o **[!UICONTROL Replace favicon]** (cuentas existentes) y, a continuación, busque y seleccione un archivo en su dispositivo o red.

**[!UICONTROL Enable Tracking]:** Establece la configuración de seguimiento predeterminada para las nuevas campañas. Habilite el seguimiento para capturar y medir el rendimiento de la campaña mediante el seguimiento basado en sufijos de página de aterrizaje. El seguimiento está desactivado de forma predeterminada para las cuentas nuevas. Para la medición de Adobe Analytics, primero [confirme la integración del anunciante](about.md#analytics-tracking); a continuación, habilite el seguimiento en la cuenta y seleccione uno o más [!DNL Analytics] grupos de informes para usar en el seguimiento y la creación de informes.

Puede habilitar o deshabilitar el seguimiento para una campaña individual en [configuración de campaña](campaign-manage.md#campaign-settings), independientemente de la configuración de la cuenta.

La medición de conversión basada en píxeles requiere [píxel de seguimiento](conversion-pixel-create.md) y [evento de conversión](conversion-event-create.md) por separado.

**[!UICONTROL Adobe Analytics Report Suite]:** Uno o más de los [!DNL Analytics] grupos de informes disponibles del anunciante para recibir datos de seguimiento e informes de esta cuenta de [!DNL ChatGPT Ads]. Esta selección específica de la cuenta es independiente de la configuración de integración de [!DNL Analytics] del anunciante.

**[!UICONTROL I agree to these terms and conditions.]:** (solo cuentas nuevas) Casilla de verificación que indica que acepta los términos legales. Select marca la casilla de verificación para crear una cuenta.

>[!MORELIKETHIS]
>
>* [Acerca de [!DNL ChatGPT Ads] en DSP](about.md)
>* [Administrar campañas de anuncios conversacionales](campaign-manage.md)

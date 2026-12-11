---
title: Administrar cuentas de centros de comerciantes
description: Obtenga información sobre cómo crear y administrar detalles de cuenta para cuentas de Google Merchant Center y Microsoft Merchant Center.
feature: Search Campaign Management
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 88213dbad1b6f889b39a9e2bcdd5aa7b839df4e3
workflow-type: tm+mt
source-wordcount: '705'
ht-degree: 0%
---
# Administrar cuentas de centros de comerciantes

Search, Social y Commerce pueden descargar y mostrar datos de productos todos los días para las cuentas de un anunciante [!DNL Google Merchant Center] y [!DNL Microsoft Merchant Center]. Para trabajar directamente con los datos del producto en Search, Social y Commerce, cree un registro de cuenta correspondiente que contenga las credenciales de acceso de la cuenta y con el acceso habilitado.

Para ver las cuentas del centro comercial, debe tener el permiso [!UICONTROL View Products]. Para crear, editar o volver a autenticar cuentas, debe tener el permiso [!UICONTROL Edit Products].

## Acerca de la ficha [!UICONTROL Accounts] {#account-view-about}

En [!UICONTROL Library] > [!UICONTROL Products], la ficha [!UICONTROL Accounts] enumera las cuentas del centro de comerciantes. Desde esta pestaña, puede crear y editar detalles de la cuenta. La ficha [!UICONTROL Products] enumera los datos del producto.

### Acciones disponibles

* [Crear detalles de cuenta de comerciante](#create-merchant-account)

* [Editar detalles de la cuenta de comerciante](#edit-merchant-account)

* [Volver a autenticar una cuenta comercial](#reauthenticate)

* [Habilitar o deshabilitar el acceso a una cuenta de comerciante](#enable-disable-merchant-account)

## Crear detalles de cuenta de comerciante {#create-merchant-account}

Para recuperar los datos de producto de una cuenta de comerciante, cree un registro de cuenta correspondiente y habilite el acceso a la cuenta.

>[!NOTE]
>
>Para crear una cuenta real en la red de comerciantes, vaya al sitio web de la red.

1. En el menú principal, haga clic en **[!UICONTROL Library]>[!UICONTROL Products]** y luego haga clic en la ficha **[!UICONTROL Accounts]**.

1. Haga clic en **[!UICONTROL Create Account]** o **[!UICONTROL +]**.

   El botón que se muestra depende de la anchura del explorador.

1. Select **[!UICONTROL Google Merchant Center]** o **[!UICONTROL Bing Merchant Center]** (para [!DNL Microsoft Merchant Center]) y después haga clic en **[!UICONTROL Next]**.

1. En la ficha [!UICONTROL Authenticate], complete el inicio de sesión en la ventana emergente con las credenciales del anunciante y conceda el acceso a la cuenta solicitada.

   La pantalla de configuración se actualiza automáticamente y muestra [!UICONTROL Authentication Successful] cuando la autenticación se realiza correctamente. Si necesita volver a abrir la ventana de inicio de sesión, haga clic en **[!UICONTROL Open login again]**. Si el explorador bloquea la ventana, edite la configuración del explorador para permitir ventanas emergentes para el sitio.

1. Haga clic en **[!UICONTROL Next]**.

1. En la ficha [!UICONTROL Create Account], especifique la [configuración de cuenta de comerciante](#merchant-account-settings), incluidos el nombre de cuenta y el identificador de tienda. Deje **[!UICONTROL EF Account Type]** establecido en **[!UICONTROL Enabled]** para recuperar los datos del producto.

1. Haga clic en **[!UICONTROL Save]**.

   Los datos del producto están disponibles después de la siguiente sincronización diaria.

## Editar detalles de la cuenta de comerciante {#edit-merchant-account}

Para cambiar el nombre de la cuenta, habilitar o deshabilitar el acceso o actualizar la conexión, edite los detalles de la cuenta. Solo se puede editar una cuenta de comerciante a la vez.

>[!NOTE]
>
>Para editar una cuenta real en la red de comerciantes, vaya al sitio web de la red.

1. En el menú principal, haga clic en **[!UICONTROL Library]>[!UICONTROL Products]** y luego haga clic en la ficha **[!UICONTROL Accounts]**.

1. Select la cuenta de cualquiera de las siguientes maneras:

   * Select activó la casilla de verificación situada junto al nombre de la cuenta y, a continuación, hizo clic en **[!UICONTROL Edit]** en la barra de herramientas de acciones masivas.

   * Mantenga el cursor sobre el nombre de la cuenta, haga clic en **[!UICONTROL ...]** y, a continuación, haga clic en **[!UICONTROL Edit]**.

1. En la ficha [!UICONTROL Account Details], edite la [configuración de la cuenta comercial](#merchant-account-settings).

   No puede cambiar el origen del producto, el ID de tienda ni el huso horario de una cuenta existente.

1. Haga clic en **[!UICONTROL Save]**.

## Volver a autenticar una cuenta comercial {#reauthenticate}

Para actualizar la conexión o los permisos de actualización, vuelva a autenticar la cuenta.

1. [Abrir la configuración de la cuenta de comerciante para editar](#edit-merchant-account).

1. En [!UICONTROL Account Authentication], en la ficha [!UICONTROL Account Details], haga clic en **[!UICONTROL Re authenticate]**.

1. Complete el inicio de sesión en la ventana emergente y conceda acceso a la cuenta solicitada.

   Cuando la autenticación se realiza correctamente, se guardan las nuevas credenciales.

1. Si también cambió el nombre de cuenta o el estado habilitado, haga clic en **[!UICONTROL Save]** para guardar los cambios.

## Habilitar o deshabilitar el acceso a una cuenta de comerciante {#enable-disable-merchant-account}

Al deshabilitar una cuenta de comerciante, Search, Social y Commerce no inician sesión en la cuenta y, por lo tanto, no recuperan los datos actualizados del producto. Los datos recopilados mientras la cuenta estaba habilitada se seguirán almacenando y los anuncios existentes creados con datos de productos no se actualizarán, pausarán ni eliminarán según la plantilla de fuente y la configuración de los datos de fuente. Posteriormente, puede habilitar la cuenta para reanudar la recuperación de datos del producto.

1. [Abrir la configuración de la cuenta de comerciante para editar](#edit-merchant-account).

1. En [!UICONTROL Account Synchronization and Management], en la ficha [!UICONTROL Account Details], active o desactive **[!UICONTROL Account Enabled]**.

1. Haga clic en **[!UICONTROL Save]**.

## Configuración de cuenta de comerciante {#merchant-account-settings}

### Ficha [!UICONTROL Create Account]

*Solo cuentas nuevas*

**[!UICONTROL Account Name]:** (obligatorio) nombre mostrado para la cuenta en Search, Social y Commerce.

**[!UICONTROL Store ID]:** (obligatorio) El identificador de la cuenta o tienda del centro de comerciantes.

**[!UICONTROL EF Account Type]:** Si Search, Social y Commerce tienen acceso a la cuenta:

* *[!UICONTROL Enabled]* (predeterminado): Search, Social y Commerce pueden iniciar sesión en la cuenta para recuperar los datos del producto.

* *[!UICONTROL Disabled]:* Search, Social y Commerce no inician sesión en la cuenta ni recuperan datos de productos actualizados.

**[!UICONTROL Time Zone]:** Zona horaria de la cuenta. La zona horaria del anunciante está seleccionada de forma predeterminada cuando hay disponible una zona horaria coincidente. No puede cambiar el valor de una cuenta existente.

### Ficha [!UICONTROL Account Details]

*Solo cuentas existentes*

**[!UICONTROL Account Name]:** Nombre mostrado para la cuenta en Search, Social y Commerce.

**[!UICONTROL Store ID]:** (solo lectura) Identificador de la cuenta o tienda del centro de comerciantes.

**[!UICONTROL Time Zone]:** (solo lectura) Zona horaria de la cuenta.

**[!UICONTROL Account Enabled]:** Si Search, Social y Commerce acceden a la cuenta para recuperar los datos del producto.

**[!UICONTROL Re authenticate]:** Use para actualizar la conexión o los permisos de actualización.

>[!MORELIKETHIS]
>
>* [Acerca de las cuentas de red de anuncios](/help/search-social-commerce/manage/accounts/ad-network-account-about.md)
>* [Implementar [!DNL Google Ads] campañas de compras](/help/search-social-commerce/manage/special-workflows/google-shopping-campaigns.md)
>* [Implementar [!DNL Microsoft Advertising] campañas de compras](/help/search-social-commerce/manage/special-workflows/microsoft-shopping-campaigns.md)

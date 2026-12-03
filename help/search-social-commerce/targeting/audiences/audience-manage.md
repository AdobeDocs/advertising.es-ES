---
title: Administrar audiencias
description: Obtenga información acerca de la biblioteca de audiencias y cómo administrar las audiencias admitidas para [!DNL Google Ads], [!DNL Microsoft Advertising] y [!DNL ChatGPT Ads].
feature: Search Campaign Management
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: aed5e38a-3e62-42fa-8d16-cd080729b2a0
    internal-label: Search, Social, & Commerce
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
subfeature_v2:
  - id: f3d33161-c519-436e-bbbd-730ba428736b
    internal-label: Campaign management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 939c2d3f0d6f9230313d7f68423a05bb39512c08
workflow-type: tm+mt
source-wordcount: '2151'
ht-degree: 0%
---
# Administrar audiencias

Solo cuentas de *[!DNL Google Ads], [!DNL Microsoft Advertising] y [!DNL ChatGPT Ads]*

Una audiencia es un grupo de usuarios que puedes usar como [objetivo](audience-targets-manage.md) o [exclusión](audience-exclusions.md) para campañas compatibles y grupos de anuncios en la misma red publicitaria. La red de anuncios determina el tamaño de la audiencia a la que se debe dirigir.

Para [!DNL ChatGPT Ads], seleccione audiencias que desee incluir o excluir en la [configuración de campaña](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md), en lugar de en las vistas [!UICONTROL Targets] y [!UICONTROL Exclusions].

## Acerca de la vista [!UICONTROL Library] {#audience-view-about}

La vista [!UICONTROL Targeting] > [!UICONTROL Audiences] > [!UICONTROL Library] enumera las audiencias del anunciante seleccionado.

### Audiencias por red

Utilice el menú **[!UICONTROL Network]** para elegir las audiencias que desea ver:

* **[!UICONTROL All Other Network]:** audiencias de [!DNL Google Ads] y [!DNL Microsoft Advertising], incluidas:

  * **[!DNL Google Ads]:** audiencias basadas en datos del cliente, en el mercado y similares.

  * **[!DNL Microsoft Advertising]:** remarketing, remarketing dinámico, personalizado, coincidencia de clientes, en el mercado y audiencias similares.

* **[!UICONTROL ChatGPT Ads]:** audiencias de lista de clientes que pertenecen a cuentas individuales de [!DNL ChatGPT Ads].

### Permisos necesarios

* **[!UICONTROL View Audiences]:** Ver datos de audiencia.

* **[!UICONTROL Edit Audience Library]:** Cree y edite audiencias admitidas, seleccione filas y elimine audiencias admitidas.

### Acciones disponibles

* [Crear una  [!DNL ChatGPT Ads] audiencia personalizada a partir de una lista de clientes](#audience-chatgpt-create)

* [Crear una audiencia afín de clientes a partir de una lista de datos de clientes](#audience-customer-list-create)

* [Crear una  [!DNL Google Ads] audiencia a partir de [!DNL Adobe] audiencias](#audience-adobe-create)

* [Creación de una audiencia de remarketing dinámico de Microsoft Advertising](#audience-dynamic-create)

* [Actualizar una audiencia afín de clientes mediante una lista de datos de clientes](#audience-customer-list-edit)

* [Edición de una audiencia de remarketing dinámico](#audience-dynamic-edit)

* [Eliminación de una audiencia de remarketing dinámico](#audience-delete)

* [Copiar todos los datos de las filas seleccionadas en el portapapeles](#copy-to-clipboard)

## Fuentes de datos de audiencia {#audience-data-sources}

Puede utilizar audiencias basadas en las siguientes fuentes de datos:

* **Segmentos de audiencia de Adobe:** Los anunciantes con cuentas de Adobe Audience Manager o Adobe Analytics seleccionadas pueden usar [!DNL Google Ads] audiencias de coincidencia de clientes basadas en sus [!DNL Adobe] segmentos existentes.

  * Para los anunciantes con cuentas de [!DNL Analytics] que no tienen Audience Manager, las audiencias usan identificadores de usuario de [!DNL Analytics] segmentos compartidos con Adobe CX Enterprise.

  * Para los anunciantes con cuentas de Audience Manager, las audiencias utilizan ID de usuario de segmentos de Audience Manager que tienen Search, Social y Commerce como destino. Pueden incluir [!DNL Analytics] segmentos publicados en Adobe CX Enterprise y segmentos creados con la biblioteca de audiencias de Adobe CX Enterprise.

  La cuenta de [!DNL Google Ads] debe ser [elegible para la coincidencia de cliente](https://support.google.com/adspolicy/answer/6299717) y se ha suscrito para [segmentos de ID de usuario](https://support.google.com/google-ads/answer/9199250). La cuenta del anunciante en Buscar, Social y Commerce también debe configurarse para permitir la creación de audiencias de coincidencia de clientes. Póngase en contacto con el equipo de su cuenta de Adobe para habilitar la función.

  [!DNL Adobe] archivos de sincronización de cookies y datos de segmentos para audiencias basadas en datos de clientes se sincronizan diariamente con [!DNL Google Ads].

* **Listas de correos electrónicos de Adobe Campaign:** El equipo de tu cuenta de Adobe puede ayudarte a configurar un flujo de trabajo para crear y actualizar una audiencia de coincidencia de clientes de [!DNL Google Ads] desde una lista de correo electrónico de [!DNL Campaign]. El flujo de trabajo está configurado en [!DNL Campaign], no en la biblioteca de audiencias. Consulte &quot;[Crear una audiencia afín de clientes a partir de una lista de correo electrónico de Adobe Campaign](/help/search-social-commerce/legacy-ui/campaign-management/campaigns/google-audience-from-campaign-email-list.md)&quot;.

* **Listas de datos de clientes:** Los anunciantes con cuentas elegibles de [!DNL Google Ads] o [!DNL Microsoft Advertising] pueden usar audiencias de coincidencia de clientes basadas en archivos CSV que contienen identificadores principales de sus sistemas de administración de la relación con los clientes (CRM). [!DNL ChatGPT Ads] cuentas admiten [audiencias personalizadas creadas a partir de listas de clientes CSV o TXT](#audience-chatgpt-create).

* **Listas de remarketing dinámico:** Los anunciantes con cuentas de [!DNL Microsoft Advertising] pueden usar audiencias basadas en usuarios que interactuaron recientemente con sus productos, como visores de productos o compradores anteriores. Estas audiencias requieren la etiqueta de seguimiento de conversión y audiencia JavaScript de la red de anuncios en las páginas web relevantes.

  Las audiencias de remarketing dinámico se pueden utilizar con campañas de compra en las redes de búsqueda y audiencia para redireccionar a los usuarios con anuncios de productos y con campañas de búsqueda para redireccionar a los usuarios con anuncios de texto y anuncios dinámicos de búsqueda.

  >[!NOTE]
  >
  >Los modificadores de oferta para los destinos de audiencia de remarketing dinámico no están optimizados en los portafolios con la configuración [!UICONTROL Auto-optimize Bid Adjustment Values].

>[!NOTE]
>
>Para las audiencias [!DNL Google Ads] y [!DNL Microsoft Advertising], Search, Social y Commerce no almacenan los datos de clientes que usted carga o los datos de clientes de [!DNL Adobe] segmentos utilizados para crear o editar una audiencia.

## Crear una audiencia personalizada [!DNL ChatGPT Ads] a partir de una lista de clientes {#audience-chatgpt-create}

*Los anuncios de [!DNL ChatGPT] son una característica piloto de[!DNL OpenAI]*

Cree una audiencia personalizada a partir de una lista de clientes para segmentar o excluir personas en sus [!DNL ChatGPT Ads] campañas. La creación de una audiencia requiere el permiso [!UICONTROL Edit Audience Library].

No puede editar una audiencia [!DNL ChatGPT Ads] después de crearla. Para usar una lista de clientes diferente, crea una audiencia nueva y actualiza la [configuración de la campaña](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md).

### Preparación del archivo de audiencia

Utilice un archivo CSV o TXT de hasta 500 MB. Los identificadores admitidos son direcciones de correo electrónico y números de teléfono sin procesar o con hash SHA-256, e ID de publicidad de Android (GAID) sin procesar.

* **CSV:** incluye encabezados que identifican los datos de cada columna. Los encabezados admitidos son `email`, `phone_number`, `phone`, `email_sha256`, `phone_number_sha256` y `gaid`.

* **TXT:** Incluya un identificador por línea, sin fila de encabezado. Seleccionará el tipo de identificador al cargar el archivo.

### Cargar la lista y crear la audiencia

1. En el menú principal, haga clic en **[!UICONTROL Targeting]>[!UICONTROL Audiences]** y luego haga clic en la ficha **[!UICONTROL Library]**.

1. Select **[!UICONTROL ChatGPT Ads]** del menú **[!UICONTROL Network]**.

1. Haga clic en **[!UICONTROL Create Audience]**.

1. En **[!UICONTROL Basic Settings]**, seleccione [!DNL ChatGPT Ads] y la cuenta.

1. En **[!UICONTROL Audience Details]**, escriba un **[!UICONTROL Audience Name]** y un **[!UICONTROL Description]** opcional.

1. Lea las directivas de privacidad vinculadas de [!DNL Adobe] y [!DNL ChatGPT] y, a continuación, active la casilla de verificación para indicar que acepta los términos correspondientes.

1. Para **[!UICONTROL Audience file]**, seleccione el archivo de su dispositivo o red.

1. (Solo archivos TXT) Select **[!UICONTROL Identifier type]**: *[!UICONTROL Email]*, *[!UICONTROL Phone]*, *[!UICONTROL Android advertising ID (GAID)]*, *[!UICONTROL Hashed Email (SHA-256)]* o *[!UICONTROL Hashed Phone (SHA-256)]*.

1. Haga clic en **[!UICONTROL Upload File]** y espere a que finalice la carga.

1. Haga clic en **[!UICONTROL Review and Save]**.

1. Revise la configuración. Para cambiar una configuración, haga clic en **[!UICONTROL Edit]** en la sección correspondiente.

1. Haga clic en **[!UICONTROL Create]**.

El procesamiento puede tardar un poco. En la vista [!UICONTROL Library], haga clic en **[!UICONTROL Refresh]** para actualizar los datos de audiencia.

Después del procesamiento, seleccione la audiencia en **[!UICONTROL Include audience]** o **[!UICONTROL Exclude audience]** en la [configuración de campaña](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md). La audiencia debe pertenecer a la misma cuenta que la campaña y cumplir los requisitos de elegibilidad para la inclusión o exclusión.

## Crear una audiencia afín de clientes a partir de una lista de datos de clientes {#audience-customer-list-create}

*[!DNL Google Ads]y [!DNL Microsoft Advertising] cuentas elegibles para la coincidencia de clientes solamente*

Para [!DNL Microsoft Advertising], el archivo puede incluir direcciones de correo electrónico. Para [!DNL Google Ads], el archivo puede incluir direcciones de correo electrónico, direcciones de correo, números de teléfono, ID de usuario o ID de dispositivos móviles.

1. Prepare un archivo CSV de hasta 10 MB con los datos del cliente en el formato requerido.

   El nombre y los apellidos, las direcciones de correo electrónico y los números de teléfono deben tener un cifrado hash SHA-256. Siga los requisitos de formato de la red de anuncios para el tipo de identificador seleccionado. Consulte las [directrices de formato de Google Ads](https://support.google.com/google-ads/answer/7476159) o las [instrucciones de Microsoft Advertising para preparar listas de coincidencia de clientes](https://help.ads.microsoft.com/#apex/ads/en/56921).

1. En el menú principal, haga clic en **[!UICONTROL Targeting]>[!UICONTROL Audiences]** y luego haga clic en la ficha **[!UICONTROL Library]**.

1. Select **[!UICONTROL All Other Network]** del menú **[!UICONTROL Network]**.

1. Haga clic en **[!UICONTROL Create Audience]**.

1. En **[!UICONTROL Basic Settings]**, seleccione la red publicitaria y la cuenta.

1. En **[!UICONTROL Data Source]**, seleccione la opción de lista de clientes.

1. Escriba **[!UICONTROL Audience Name]** y seleccione **[!UICONTROL Data Upload Type]**:

   * ([!DNL Microsoft Advertising]) **[!UICONTROL Emails]**.

   * ([!DNL Google Ads]) **[!UICONTROL Emails, Phones, and/or Mailing Addresses]**, **[!UICONTROL User IDs]** o **[!UICONTROL Mobile Device IDs]**.

     Use listas de ID de usuario solo cuando la cuenta de [!DNL Google Ads] sea elegible y se haya suscrito para segmentos de ID de usuario.

1. (Solo listas de ID de dispositivos móviles) Select **[!UICONTROL OS Type]** e introduzca **[!UICONTROL App ID]**.

   Para una aplicación de Android, use su nombre de paquete en [!DNL Google Play], como `com.example.game` de `https://play.google.com/store/apps/details?id=com.example.game`. Para una aplicación de iOS, use su id. de aplicación del [!DNL App Store], como `id284882215`. Su equipo de desarrollo puede proporcionar el ID.

1. En **[!UICONTROL Select File]**, seleccione el archivo CSV de su dispositivo o red.

1. Select activó la casilla de verificación para indicar que está de acuerdo con [!DNL Adobe] y con las directivas de privacidad de red de anuncios.

1. ([!DNL Google Ads]; opcional) Si realiza negocios en el Espacio Económico Europeo (EEE) o en el Reino Unido (Reino Unido) y ha recopilado todos los consentimientos de usuario necesarios, active la casilla de verificación de consentimiento para enviar el estado de consentimiento como **[!UICONTROL GRANTED]** para la publicidad y personalización de anuncios.

   Si deja la casilla de verificación sin seleccionar, el estado de consentimiento se enviará como **[!UICONTROL UNSPECIFIED]**. [!DNL Google Ads] ignora los datos de los usuarios de EEE y Reino Unido con un estado de consentimiento no especificado, lo que puede causar discrepancias de datos y problemas de rendimiento.

1. Haga clic en **[!UICONTROL Upload File]** y espere a que finalice la carga.

1. Configure las opciones de audiencia restantes, incluso **[!UICONTROL Membership Days]** cuando estén disponibles.

   Los días de pertenencia especifican cuánto tiempo permanecerán los usuarios <!-- cookies --> en la audiencia. Siga los límites mostrados en el formulario para la cuenta y el tipo de audiencia seleccionados.

1. Haga clic en **[!UICONTROL Review and Save]**.

1. Revise la configuración. Para cambiar una configuración, haga clic en **[!UICONTROL Edit]** en la sección correspondiente.

1. Haga clic en **[!UICONTROL Create]**.

La red de anuncios puede tardar hasta 24 horas en procesar el archivo. Consulte la [Documentación de Google Ads sobre la coincidencia de clientes y sus limitaciones](https://support.google.com/displayvideo/answer/9539301).

## Crear [!DNL Google Ads] audiencias de coincidencia de cliente a partir de [!DNL Adobe] audiencias {#audience-adobe-create}

*Anunciantes con una integración Adobe Advertising-Adobe Audience Manager o Adobe Advertising-Adobe Analytics solamente*

Se crea una audiencia [!DNL Google Ads] independiente para cada segmento [!DNL Adobe] seleccionado. Cada nueva audiencia tiene el mismo nombre que la audiencia [!DNL Adobe] original. Estas audiencias no se pueden editar en la biblioteca.

1. Complete los requisitos previos:

   1. Pida a un administrador de [!DNL Adobe] o a un administrador de cuentas que habiliten audiencias de coincidencia de clientes para el anunciante.

   1. Implemente el [Servicio de identidad de Adobe Experience Platform](https://experienceleague.adobe.com/docs/id-service/using/home.html?lang=es){target="_blank"} versión 2.0 o superior.

   1. Implemente la siguiente etiqueta lo más alto posible en las páginas web del anunciante desde las que se debe realizar el seguimiento de la audiencia:

      `<script src="//pixel.everesttech.net/rlsa/<Advertising_Cloud_UserID>" type="text/javascript"> </script>`

      Reemplace `Advertising_Cloud_UserID` por el identificador numérico de usuario único del anunciante.

   1. Haga que un usuario autorizado [configure la sincronización con la cuenta de organización del anunciante en Adobe CX Enterprise](/help/search-social-commerce/legacy-ui/admin/sync-adobe-audiences.md).

1. En el menú principal, haga clic en **[!UICONTROL Targeting]>[!UICONTROL Audiences]** y luego haga clic en la ficha **[!UICONTROL Library]**.

1. Select **[!UICONTROL All Other Network]** del menú **[!UICONTROL Network]** y, a continuación, haga clic en **[!UICONTROL Create Audience]**.

1. En **[!UICONTROL Basic Settings]**, seleccione [!DNL Google Ads] y la cuenta.

1. En **[!UICONTROL Data Source]**, seleccione la opción de audiencia [!DNL Adobe].

   Si el formulario le solicita que se ponga en contacto con el administrador de cuentas de Adobe, la función no estará habilitada para el anunciante. No puede continuar hasta que esté habilitado.

1. En **[!UICONTROL Adobe Audience]**, seleccione uno o más segmentos disponibles. Puede buscar en la lista.

1. Select cambió la opción de ID de usuario de lista de clientes disponible en **[!UICONTROL Audience Type]**.

1. Select activó la casilla de verificación para indicar que está de acuerdo con [!DNL Adobe] y con las directivas de privacidad de red de anuncios.

1. Configure las opciones de audiencia restantes, incluso **[!UICONTROL Membership Days]** cuando estén disponibles.

   Siga los límites mostrados en el formulario para la cuenta y el tipo de audiencia seleccionados.

1. Haga clic en **[!UICONTROL Review and Save]**, revise la configuración y haga clic en **[!UICONTROL Create]**.

Search, Social y Commerce devuelven automáticamente una URL de seguimiento [!DNL Google] a cada segmento de origen para que [!DNL Google] pueda rastrear la audiencia. [!DNL Google] puede tardar hasta 24 horas en procesar la audiencia.

>[!TIP]
>
>Para la segmentación en tiempo real, utilice audiencias creadas por Audience Manager. [!DNL Analytics] segmentos sincronizados con Adobe CX Enterprise pueden tener poblaciones más pequeñas porque se sincronizan diariamente. Es posible que los usuarios que cumplan los requisitos para un segmento no se incluyan hasta el día siguiente.

## Creación de una audiencia de remarketing dinámico de Microsoft Advertising {#audience-dynamic-create}

Puede crear varias audiencias de remarketing dinámico utilizando la misma etiqueta de seguimiento.

1. Implemente la etiqueta [Seguimiento universal de eventos (UET) de Microsoft Advertising con el ID de producto y los parámetros de tipo de página necesarios](https://help.ads.microsoft.com/#apex/ads/en/56910/1/#exp85) en las páginas web correspondientes. Identifique el nombre de la etiqueta.

1. En el menú principal, haga clic en **[!UICONTROL Targeting]>[!UICONTROL Audiences]** y luego haga clic en la ficha **[!UICONTROL Library]**.

1. Select **[!UICONTROL All Other Network]** del menú **[!UICONTROL Network]** y, a continuación, haga clic en **[!UICONTROL Create Audience]**.

1. En **[!UICONTROL Basic Settings]**, seleccione [!DNL Microsoft Advertising] y la cuenta.

1. En **[!UICONTROL Data Source]**, seleccione la opción lista de remarketing dinámico.

1. Escriba **[!UICONTROL Audience Name]**.

1. En **[!UICONTROL Tag Name]**, seleccione la etiqueta UET en las páginas web cuyos usuarios forman la audiencia.

1. En **[!UICONTROL Whom to add to your audience]**, seleccione **[!UICONTROL General Visitors]**, **[!UICONTROL Product Searchers]**, **[!UICONTROL Product Viewers]**, **[!UICONTROL Past Buyers]** o **[!UICONTROL Shopping Cart Abandoners]**.

1. Configure las opciones de audiencia restantes, incluso **[!UICONTROL Membership Days]** cuando estén disponibles. Siga los límites que se muestran en el formulario.

1. Haga clic en **[!UICONTROL Review and Save]**, revise la configuración y haga clic en **[!UICONTROL Create]**.

Las audiencias de remarketing dinámico pueden segmentarse una vez que incluyan al menos 300 usuarios.

## Actualizar una audiencia afín de clientes mediante una lista de datos de clientes {#audience-customer-list-edit}

*[!DNL Google Ads]y [!DNL Microsoft Advertising] solo cuentas*

Puede actualizar las audiencias de coincidencia de clientes creadas a partir de archivos de datos, pero no las audiencias de [!DNL Google Ads] creadas a partir de audiencias de [!DNL Adobe]. Puede agregar o eliminar miembros, o reemplazar todos los miembros existentes. No puede editar varias audiencias de biblioteca a la vez ni cambiar **[!UICONTROL Audience Name]**, **[!UICONTROL Data Source]** o **[!UICONTROL Data Upload Type]**.

1. Prepare un archivo CSV de hasta 10 MB en el formato requerido, utilizando el mismo tipo de datos que la lista original.

   El nombre y los apellidos, las direcciones de correo electrónico y los números de teléfono deben tener un cifrado hash SHA-256. Siga los requisitos de formato de la red de anuncios para el tipo de identificador seleccionado. Consulte las [directrices de formato de Google Ads](https://support.google.com/google-ads/answer/7476159) o las [instrucciones de Microsoft Advertising para preparar listas de coincidencia de clientes](https://help.ads.microsoft.com/#apex/ads/en/56921).

1. En el menú principal, haga clic en **[!UICONTROL Targeting]>[!UICONTROL Audiences]** y luego haga clic en la ficha **[!UICONTROL Library]**.

1. Select **[!UICONTROL All Other Network]** del menú **[!UICONTROL Network]**.

1. Select activó la casilla de verificación situada junto a una audiencia y, a continuación, hizo clic en **[!UICONTROL Edit]** en la barra de herramientas de acciones por lotes.

1. (Solo listas de ID de dispositivos móviles) Select **[!UICONTROL OS Type]** e introduzca de nuevo **[!UICONTROL App ID]**, utilizando la misma aplicación y sistema operativo que la lista original.

1. En **[!UICONTROL Select Action]**, seleccione:

   * **[!UICONTROL Add]:** Agregue miembros del archivo cargado que no estén ya en la audiencia.

   * **[!UICONTROL Delete]:** Eliminar miembros en el archivo cargado de la audiencia.

   * **[!UICONTROL Replace]:** Reemplazar todos los miembros de la audiencia existentes con los datos cargados.

1. En **[!UICONTROL Select File]**, seleccione el archivo CSV, acepte las directivas de privacidad y configure la configuración de consentimiento aplicable.

   Se requiere la carga de un nuevo archivo y la aceptación de las políticas de privacidad cada vez que actualice la audiencia.

1. Haga clic en **[!UICONTROL Upload File]** y espere a que finalice la carga.

1. Haga clic en **[!UICONTROL Review and Save]**, revise la configuración y haga clic en **[!UICONTROL Update]**.

La red de anuncios puede tardar un tiempo en procesar las actualizaciones de la audiencia.

## Edición de una audiencia de remarketing dinámico {#audience-dynamic-edit}

Puede cambiar el nombre, la etiqueta UET y el tipo de visitante de una audiencia de remarketing dinámico de [!DNL Microsoft Advertising]. No se pueden editar varias audiencias de una biblioteca a la vez.

1. En el menú principal, haga clic en **[!UICONTROL Targeting]>[!UICONTROL Audiences]** y luego haga clic en la ficha **[!UICONTROL Library]**.

1. Select **[!UICONTROL All Other Network]** del menú **[!UICONTROL Network]**.

1. Select activó la casilla de verificación situada junto a una audiencia de remarketing dinámico y, a continuación, hizo clic en **[!UICONTROL Edit]** en la barra de herramientas de acciones masivas.

1. Editar **[!UICONTROL Audience Name]**, **[!UICONTROL Tag Name]** o **[!UICONTROL Whom to add to your audience]**.

1. Configure cualquier otra configuración que se pueda editar en el formulario.

1. Haga clic en **[!UICONTROL Review and Save]**, revise la configuración y haga clic en **[!UICONTROL Update]**.

## Eliminación de una audiencia de remarketing dinámico {#audience-delete}

Puede eliminar [!DNL Microsoft Advertising] audiencias de remarketing dinámico de una en una. No puede eliminar otros tipos de audiencia [!DNL Google Ads] o [!DNL Microsoft Advertising] de la biblioteca.

1. En el menú principal, haga clic en **[!UICONTROL Targeting]>[!UICONTROL Audiences]** y luego haga clic en la ficha **[!UICONTROL Library]**.

1. Select **[!UICONTROL All Other Network]** del menú **[!UICONTROL Network]**.

1. Select activa la casilla de verificación situada junto a una audiencia de remarketing dinámico.

1. En la barra de herramientas de acciones masivas, haga clic en **[!UICONTROL Delete]**.

1. En el mensaje de confirmación, haga clic en **[!UICONTROL Confirm]**.

## Copiar todos los datos de las filas seleccionadas en el portapapeles {#copy-to-clipboard}

Copie la información visible en las filas seleccionadas, según los filtros aplicados y las columnas visibles en la vista. La información se guarda como valores separados por tabulaciones (TSV).

1. Select activa la casilla de verificación situada junto a cada fila cuyos datos desee copiar.

1. En la barra de herramientas de acciones masivas, haga clic en **[!UICONTROL Copy]**.

>[!MORELIKETHIS]
>
>* [Administrar destinatarios para [!DNL Google Ads] y [!DNL Microsoft Advertising]](audience-targets-manage.md)
>* [Administrar exclusiones de audiencia para [!DNL Google Ads] y [!DNL Microsoft Advertising]](audience-exclusions.md)

---
title: Acerca de [!DNL ChatGPT Ads] en DSP
description: Obtenga información acerca de los anuncios de ChatGPT en DSP, incluidos los requisitos, la incorporación, el seguimiento de Adobe Analytics, la facturación y la administración de campañas.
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
source-wordcount: '431'
ht-degree: 0%
---
# Acerca de [!DNL ChatGPT Ads] en DSP

*característica de Beta*

A través de la integración de [!DNL Adobe] DSP con [!DNL OpenAI Ads], puede ejecutar [!DNL ChatGPT Ads] anuncios de tarjetas de chat, que aparecen dentro de [!DNL ChatGPT] conversaciones. Para esta función, DSP crea una cuenta de publicidad conversacional y compra contenido en nombre de la organización. No podrás acceder a la cuenta de publicidad desde ads.openai.com. Utilice esta característica para probar los medios de IA sin establecer una relación directa con [!DNL ChatGPT Ads].

Administrará sus cuentas de anuncios conversacionales de [!DNL ChatGPT Ads], incluidas sus campañas, grupos de anuncios y anuncios, por separado de sus campañas normales de DSP, que tienen una estructura diferente. También [verás datos de rendimiento de [!DNL ChatGPT Ads] campañas, grupos de anuncios y anuncios](campaign-manage.md#campaign-views-about) por separado de tus campañas de DSP.

En [!UICONTROL Conversational Ads], también puedes [crear píxeles de seguimiento](conversion-pixel-create.md) y [eventos de conversión](conversion-event-create.md), [administrar audiencias personalizadas](audience-manage.md) y [ver el historial de cambios](change-history-view.md) de tus cuentas.

## Idoneidad {#eligibility}

Lo siguiente determina la idoneidad para esta función:

* **Clientes existentes de [!DNL Search, Social, & Commerce]:** Si tu anunciante ya usa [!DNL Search, Social, & Commerce], [crea y administra sus [!DNL ChatGPT Ads] campañas en Search, Social y Commerce](/help/search-social-commerce/manage/campaigns/campaign-manage.md) en lugar de en DSP.

* **Industrias restringidas:** Los anunciantes de todas las categorías pueden crear cuentas de anuncios conversacionales. Las categorías restringidas, como servicios financieros y atención médica, requieren una revisión adicional de [!DNL OpenAI] y se aprueban caso por caso. La creación de cuentas no garantiza la entrega de anuncios.

Si el anunciante seleccionado no cumple los requisitos, las pestañas [!UICONTROL Accounts] y [!UICONTROL Campaigns] indican el motivo. Puede cambiar a otro anunciante con el selector de anunciante.

Para usar la característica, comuníquese con el equipo de cuenta de [!DNL Adobe] para iniciar el proceso de incorporación.

## Seguimiento de [!DNL Adobe Analytics] para [!DNL ChatGPT Ads] {#analytics-tracking}

Con una integración de [!DNL Adobe Analytics for Advertising], puede medir la actividad del sitio web asociada con sus campañas de [!DNL ChatGPT Ads] en [!DNL Analytics]. DSP envía la siguiente información a [!DNL Analytics]: las métricas de campaña agregadas (impresiones, clics y gasto de medios) y los rastreadores de nivel de clic (incluidos el identificador único [ef_id] y los identificadores de nivel de anuncio [ID de anuncio, ID de grupo de anuncios, ID de campaña e ID de cuenta de anuncio]).

Pida al equipo de cuenta de [!DNL Adobe] que confirme que la integración del anunciante está configurada para recibir datos de [!DNL ChatGPT Ads]. Para realizar el seguimiento y generar informes de los datos de campaña, debe especificar los [!DNL Analytics] grupos de informes para cada cuenta de [!DNL ChatGPT Ads] en lugar de utilizar los grupos de informes ya especificados para la integración de [!DNL Analytics] del anunciante.

Cuando cree o edite una cuenta, habilite el seguimiento y especifique el grupo de informes en [configuración de la cuenta](account-manage.md#account-settings). También puede habilitar o deshabilitar el seguimiento para campañas individuales en [configuración de campaña](campaign-manage.md#campaign-settings).

Esta configuración es independiente de la creación de [!DNL OpenAI] [píxel de seguimiento](conversion-pixel-create.md) y [eventos de conversión](conversion-event-create.md).

## Factura {#billing}

Se le factura por el uso de [!DNL ChatGPT Ads] al final del mes con sus otras facturas, usando la divisa de facturación y la zona horaria de facturación de su cuenta de DSP (independientemente de la [divisa y la zona horaria utilizadas para la [!DNL ChatGPT Ads] cuenta](account-manage.md#account-settings)). Si tiene alguna pregunta sobre facturación, comuníquese con el equipo de cuenta de [!DNL Adobe].

>[!MORELIKETHIS]
>
>* [Administrar [!DNL ChatGPT Ads] cuentas de anuncios conversacionales](account-manage.md)
>* [Administrar [!DNL ChatGPT Ads] campañas de anuncios conversacionales, grupos de anuncios y anuncios](campaign-manage.md)

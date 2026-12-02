---
title: '[!DNL ChatGPT Ads] configuración de campaña'
description: Hacer referencia a la configuración de [!DNL ChatGPT Ads] campañas.
feature: Search Campaign Management
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: aed5e38a-3e62-42fa-8d16-cd080729b2a0
    internal-label: Search, Social, & Commerce
subfeature_v2:
  - id: f3d33161-c519-436e-bbbd-730ba428736b
    internal-label: Campaign management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 260819c710e974348b01d83e22f8031bf0f5f27a
workflow-type: tm+mt
source-wordcount: '543'
ht-degree: 0%
---
# [!DNL ChatGPT Ads] configuración de campaña

*Los anuncios de [!DNL ChatGPT] son una característica piloto de[!DNL OpenAI]*

## Ficha [!UICONTROL Basic Settings]

*Solo nuevas campañas*

**[!UICONTROL Network]:** La red publicitaria.

**[!UICONTROL Account]:** La cuenta de red de publicidad.

**[!UICONTROL Campaign Type]:** Dónde colocar anuncios: la única opción es *[!UICONTROL Standard]* para mostrar anuncios en [!DNL ChatGPT].

## Ficha [!UICONTROL Campaign Details]

**[!UICONTROL Campaign Name]:** Un nombre de campaña único en la cuenta.

**[!UICONTROL Status]:** El estado de visualización de la campaña: *Activo* o *En pausa*. El valor predeterminado para las nuevas campañas de publicidad es *Activo*.

**[!UICONTROL Objective]:** El objetivo de la campaña: *[!UICONTROL Reach]*, *[!UICONTROL Clicks]* o *[!UICONTROL Conversions]*. El objetivo determina las [opciones de oferta de grupo de anuncios disponibles](/help/search-social-commerce/manage/ad-groups/ad-group-settings-chatgpt.md): la oferta de CPC de destino es compatible con los clics y la oferta de CPA de destino es compatible con las conversiones. Las ofertas de CPC de destino y de CPA de destino no están disponibles para las campañas de alcance. No puede cambiar el objetivo después de guardar la campaña.

**[!UICONTROL Billing Event]:** (Campañas con el objetivo [!UICONTROL Conversions]) Ya sea que se te cobre en base a *[!UICONTROL Impressions (CPM)]* o *[!UICONTROL Clicks (CPC)]*. El valor predeterminado para las nuevas campañas es *[!UICONTROL Impressions (CPM)]*. El objetivo determina para qué se optimiza la campaña; el evento de facturación determina cómo se le cobra.

**[!UICONTROL Conversion events]:** eventos de conversión existentes para que la cuenta se asocie a la campaña:

* Para una nueva campaña con el objetivo *[!UICONTROL Conversions]*, seleccione exactamente un evento. No puede cambiar el evento después de guardar la campaña.

* Para las campañas con el objetivo *[!UICONTROL Clicks]* o *[!UICONTROL Reach]*, opcionalmente puede seleccionar varios eventos.

Puede [crear un evento de conversión](/help/search-social-commerce/goals/conversions/conversion-event-chatgpt-create.md) desde [!UICONTROL Goals] > [!UICONTROL Conversions] > [!UICONTROL ChatGPT Ads]. Para ver el rendimiento, [agregue métricas de conversión a la vista de campaña](/help/search-social-commerce/common-tasks/data-views/ad-hoc-settings/column-set-edit-sort-icon.md).

**[!UICONTROL Location Targets]:** Ubicaciones geográficas de usuario admitidas para incluir como destinos o excluir de la campaña. De forma predeterminada, todas las ubicaciones admitidas están segmentadas.

* Para segmentar todas las ubicaciones, no seleccione ninguna ubicación.

* Para incluir una ubicación y sus ubicaciones secundarias, haga clic una vez en el círculo adyacente.

* Para excluir una ubicación y sus ubicaciones secundarias, haga clic dos veces en el círculo adyacente.

* Para expandir una ubicación en sus subcomponentes (como regiones, territorios o ciudades), haga clic en el nombre de la ubicación.

* Para buscar una ubicación, introduzca o pegue al menos los tres primeros caracteres de la ubicación en el campo de entrada.

**[!UICONTROL Platform Targets]:** (Opcional) Las plataformas de dispositivo en las que se pueden ejecutar los anuncios: *[!UICONTROL Android app]*, *[!UICONTROL Android web]*, *[!UICONTROL Desktop web]*, *[!UICONTROL iOS app]* y *[!UICONTROL iOS web]*. De forma predeterminada, todas las plataformas están seleccionadas. Para reducir el direccionamiento, elimine las plataformas a las que no desee destinarlo. Debe dirigirse al menos a una plataforma.

**[!UICONTROL Landing Page Suffix]:** (Opcional) Cualquier parámetro que se anexe al final de las direcciones URL de la página de aterrizaje para rastrear la información. Ejemplo: `param1=value1&param2=value2`.

**[!UICONTROL Include audience]:** (Opcional) [audiencias personalizadas](/help/search-social-commerce/targeting/audiences/audience-manage.md#audience-chatgpt-create) existentes para la cuenta cuyos usuarios pueden ver anuncios en la campaña. Solo se pueden seleccionar las audiencias que están listas y tienen al menos 25 000 usuarios coincidentes. Los tamaños de audiencia se muestran como intervalos, no como recuentos exactos.

**[!UICONTROL Exclude audience]:** (Opcional) [audiencias personalizadas](/help/search-social-commerce/targeting/audiences/audience-manage.md#audience-chatgpt-create) existentes para la cuenta cuyos usuarios no deberían ver anuncios en la campaña. Solo se pueden seleccionar las audiencias que están listas. Las audiencias listas con menos de 25 000 usuarios coincidentes se pueden excluir aunque no se puedan incluir.

Las audiencias que aún se están procesando, que no tienen usuarios coincidentes o que han fallado en el procesamiento no están disponibles para la inclusión o exclusión.

**[!UICONTROL Budget type]:** Tipo de presupuesto de campaña: *[!UICONTROL Daily budget]* o *[!UICONTROL Campaign total budget]*. No puede cambiar el tipo de presupuesto después de guardar la campaña.

**[!UICONTROL Budget]:** Presupuesto para el tipo de presupuesto especificado, en la divisa de la cuenta. El mínimo es 25 para un presupuesto diario o 100 para un presupuesto total de campaña.

<!-- **[!UICONTROL Start Date]:** -->

{{$include /help/_includes/start-date.md}}

<!-- **[!UICONTROL End Date]:** -->

{{$include /help/_includes/end-date.md}}

## Ficha [!UICONTROL Campaign Tracking]

**[!UICONTROL Enable Tracking]:** Si se habilita el seguimiento basado en sufijos de página de aterrizaje de [!UICONTROL Search, Social, & Commerce Tracking] para la campaña. Las nuevas campañas utilizan inicialmente la configuración de seguimiento de la cuenta. Puede cambiar la configuración de una campaña individual.

Para enviar datos de campaña a [!DNL Adobe Analytics], seleccione también los grupos de informes en la ficha [[!UICONTROL Set up Adobe Analytics] de la configuración de la cuenta](/help/search-social-commerce/manage/accounts/api-accounts/api-account-manage.md#adobe-analytics).

>[!MORELIKETHIS]
>
>* [Administrar campañas](campaign-manage.md)
>* [Crear [!DNL ChatGPT Ads] píxel](/help/search-social-commerce/goals/conversions/conversion-pixel-chatgpt-create.md)
>* [Crear [!DNL ChatGPT Ads] evento de conversión](/help/search-social-commerce/goals/conversions/conversion-event-chatgpt-create.md)

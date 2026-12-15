---
title: Ciclos de oferta automatizados para portafolios
description: Descubra cuándo pueden cambiar las ofertas, los ajustes de oferta y los presupuestos de campaña para los portafolios optimizados.
feature: Search Portfolios, Search Optimization
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 893a7eac-45bd-56c2-a120-18db6d297dcc
    internal-label: Search Portfolios
  - id: ae57d55f-b168-5358-b114-c3974b1b3d77
    internal-label: Search Optimization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: c2296997-5d79-4905-b32e-99b5aa892429
    internal-label: Search optimization
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 523beea4f9ddf150119d06c7f116fac4b4bac08b
workflow-type: tm+mt
source-wordcount: '360'
ht-degree: 0%
---
# Ciclos de oferta automatizados para portafolios

Search, Social y Commerce pueden cambiar ofertas y ajustes de oferta automatizados para campañas CPC en portafolios optimizados en los siguientes momentos. Todas las horas están en el huso horario del anunciante.

## Ejecución de ajustes de oferta y oferta {#bid-execution}

| Tiempo de ejecución | Portafolios aplicables | Condiciones |
| --- | --- | --- |
| 00:00 (medianoche) | Todos los portafolios optimizados aptos | Comienza el ciclo diario normal de ejecución de ofertas. |
| 07:00-11:00, por hora | Portafolios heredados elegibles a nivel de palabra clave con optimización intradía habilitada | Los cambios se realizan según sea necesario para las unidades de oferta en [!DNL Google Ads] y [!DNL Microsoft Advertising] campañas. |
| 12:00 (mediodía) | Portafolios optimizados aptos | Cuando [!UICONTROL Automatically adjust campaign budget limits] está habilitado, los cambios de destino de gasto realizados antes de las 11:30 pueden requerir cambios de presupuesto y oferta entre los ciclos de ejecución normales. Para los portafolios con optimización intradía, este ciclo se omite cuando no se requieren cambios en la oferta. |
| 13:00-17:00 por hora | Portafolios heredados elegibles a nivel de palabra clave con optimización intradía habilitada | Los cambios se realizan según sea necesario para las unidades de oferta en [!DNL Google Ads] y [!DNL Microsoft Advertising] campañas. |

Cuando se habilitan los ajustes automáticos de dispositivo, ubicación o oferta de audiencia, los ajustes relevantes pueden cambiar al mismo tiempo de ejecución.

>[!NOTE]
>
>Las pujas y los ajustes de las pujas no cambian cuando las tendencias son estables y coherentes con las predicciones o cuando los cambios no afectarían a los ingresos. Tampoco cambian cuando la cartera gasta más del 20 % debido a una oferta de impresión cero.

## Ajustes de presupuesto de campaña {#budget-adjustments}

Cuando [!UICONTROL Automatically adjust campaign budget limits] está habilitado, los ajustes de presupuesto de la campaña comienzan a las 21:00, antes de la ejecución regular de la oferta. Los cambios en el objetivo de gasto de cartera entre ciclos de ejecución regulares también pueden requerir ajustes en el presupuesto de la campaña al mediodía.

Para portafolios de nivel de palabras clave heredados con [!UICONTROL Enable Intraday Model And Optimize], los cambios necesarios en [!DNL Google Ads] y [!DNL Microsoft Advertising] presupuestos de campaña se ejecutan en la hora siguiente, a la hora, en lugar de esperar hasta el mediodía. Por ejemplo, un cambio realizado a las 10:30 puede resultar en un ajuste presupuestario a las 11:00.

Los portafolios híbridos tienen una opción [!UICONTROL Enable Intraday Pacing] independiente que ajusta los presupuestos de campaña varias veces al día. Este no es el calendario de ejecución de ofertas intradía heredado. Para ver la aplicabilidad y una descripción general de ambas opciones, consulte &quot;[Acerca de los portafolios](portfolio-about.md#intraday-bidding)&quot;.

Puede revisar los cambios de ofertas usando &quot;[Ver el historial de cambios de un portafolio y el historial de cambios de ofertas](portfolio-view-change-history.md)&quot;.

>[!MORELIKETHIS]
>
>* [Acerca de los portafolios](portfolio-about.md)
>* [Configuración de Portfolio](portfolio-settings.md)
>* [Ver el historial de cambios de un portafolio y el historial de cambios de ofertas](portfolio-view-change-history.md)
>* [Supervisión y administración del rendimiento del portafolio](portfolio-monitor-manage-performance.md)

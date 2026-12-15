---
title: (Nueva IU) Cambiar el estado de un portafolio
description: Obtenga información sobre cómo cambiar el estado de un portafolio o eliminar uno o más portafolios inactivos sin abrir la configuración del portafolio.
feature: Search Portfolios, Search Optimization
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 893a7eac-45bd-56c2-a120-18db6d297dcc
    internal-label: Search Portfolios
  - id: ae57d55f-b168-5358-b114-c3974b1b3d77
    internal-label: Search Optimization
source-git-commit: 523beea4f9ddf150119d06c7f116fac4b4bac08b
workflow-type: tm+mt
source-wordcount: '457'
ht-degree: 0%
---
# (Nueva IU) Cambiar el estado de un portafolio

*característica de Beta*

Puede cambiar rápidamente el estado de un [portafolio](/help/search-social-commerce/manage/portfolios/portfolio-about.md#portfolio-status) sin abrir la configuración completa del portafolio.

Para dejar de recopilar datos de costes, clics e impresiones y datos de ingresos de las campañas relevantes, elimine el portafolio. Al eliminar un portafolio, no estará disponible en Search, Social y Commerce.

Todos los cambios realizados en el estado del portafolio se registran en su historial de cambios.

>[!NOTE]
>
>Puede cambiar el estado de varios portafolios mediante [hojas de edición masiva de portafolios](portfolio-bulksheets.md).

## Optimizar, activar o desactivar un portafolio desde la vista [!UICONTROL Portfolios]

1. En el menú principal, haga clic en **[!UICONTROL Manage]>[!UICONTROL Portfolios]**.

1. Mantenga el cursor sobre la fila del portafolio y haga clic en ![Editar](/help/search-social-commerce/assets/edit.png "Editar") junto al [!UICONTROL Portfolio Status].

1. Cambiar el estado:

   * Para activar una cartera inactiva u optimizada, seleccione **[!UICONTROL Active]**.

   * Para desactivar una cartera activa u optimizada, seleccione **[!UICONTROL Inactive]**.

   * Para optimizar (iniciar) un portafolio activo:

     1. Select **[!UICONTROL Optimized]**.

     1. En el mensaje de confirmación, haga clic en **[!UICONTROL Update]**.

     1. Si aparecen mensajes de confirmación adicionales, siga las indicaciones para aplicar el cambio.

     >[!NOTE]
     >
     >* Puede cambiar el estado a optimizado solo si el portafolio ya está activo y contiene al menos una campaña activa con al menos un anuncio activo y una palabra clave/ubicación.
     >* Antes de cambiar el estado a optimizado, debe implementar etiquetas de seguimiento de conversión en las páginas web del anunciante. Además, se recomienda [realizar un análisis de línea de base](portfolio-establish-baseline.md).
     >* Cuando inicie un nuevo portafolio, asegúrese de que la fecha de inicio sea hoy o más tarde.
     >* Evite cambiar el portafolio en la primera semana después de la optimización, aunque el rendimiento sea volátil.
     >* Una vez que Search, Social y Commerce empiecen a optimizar un portafolio, déjelo administrar todo el presupuesto de campaña futuro y (cuando corresponda) el cambio de oferta (cuando corresponda). Search, Social y Commerce sobrescribirán los cambios que realice desde la red de publicidad.
     >* Puede establecer temporalmente ofertas manuales para cualquier campaña CPC optimizada en el portafolio creando y publicando hojas de edición masiva de campañas. Cualquier cambio de oferta que resulte de los datos publicados es aplicable por un día. Después, Search, Social y Commerce reanudan el establecimiento de ofertas según su propia estrategia de optimización.

## Eliminar uno o más portafolios inactivos de la vista [!UICONTROL Portfolios]

Solo puede eliminar portafolios inactivos. Si el portafolio está optimizado o activo, primero debe cambiar su estado a inactivo antes de tener la opción de eliminarlo.

1. En el menú principal, haga clic en **[!UICONTROL Manage]>[!UICONTROL Portfolios]**.

1. Realice una de las acciones siguientes:

   * Para eliminar un solo portafolio inactivo:

     1. Mantenga el cursor sobre la fila del portafolio y haga clic en **[!UICONTROL ...]>[!UICONTROL Delete]**.

     1. En el mensaje de confirmación, haga clic en **[!UICONTROL Confirm]**.

   * Para eliminar uno o varios portafolios inactivos:

     1. Select activa la casilla de verificación situada junto a cada portafolio inactivo que desee eliminar.

     1. En la barra de herramientas de acciones masivas, haga clic en ![Eliminar](/help/search-social-commerce/assets/delete-new.png "Eliminar").

     1. En el mensaje de confirmación, haga clic en **[!UICONTROL Confirm]**.

>[!MORELIKETHIS]
>
>* [Crear un portafolio](portfolio-create.md)
>* [(nueva interfaz de usuario) Editar un portafolio](portfolio-edit.md)
>* [Acerca de los portafolios](portfolio-about.md)

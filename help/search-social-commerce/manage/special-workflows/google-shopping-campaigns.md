---
title: Implementar [!DNL Google Ads] campañas de compras
description: Obtenga información acerca del flujo de trabajo para configurar [!DNL Google Ads] campañas de compras.
exl-id: d80370d9-534d-4854-b7d3-1384a84320ad
feature: Search Campaign Management
TQID: 'https://experienceleague.adobe.com/9xk2sCRBNJdRI1az99RyUkAlL-8P9s3OD70Htmnt4r8'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 88213dbad1b6f889b39a9e2bcdd5aa7b839df4e3
workflow-type: tm+mt
source-wordcount: '467'
ht-degree: 0%
---
# Implementar [!DNL Google Ads] campañas de compras

Los anuncios de las campañas de compras usan datos sobre los productos de la fuente de productos [!DNL Google Merchant Center] existente, en lugar de las palabras clave, para decidir cómo y dónde mostrar los anuncios.

[!DNL Google Ads] campañas pueden dirigirse a [!DNL Google Shopping Network] mediante [!UICONTROL Campaign Type] &quot;[!UICONTROL Shopping Network]&quot;. La configuración de [!DNL Google Shopping] campañas incluye una prioridad ([!UICONTROL High], [!UICONTROL Medium] o [!UICONTROL Low]). Opcionalmente, puede mostrar la información de inventario local en los anuncios de compra mediante una configuración de nivel de campaña.

Puede controlar qué productos se muestran con los anuncios de compras configurando *[grupos de productos](/help/search-social-commerce/manage/product-groups-manage.md)* de varios niveles en el nivel de grupo de anuncios. Los grupos de productos se basan en atributos de productos (categoría, tipo de producto, marca, condición, ID de producto y etiquetas personalizadas) y se pueden crear hasta siete niveles de grupos de productos para incluirlos o excluirlos de las ofertas, sin incluir &quot;[!UICONTROL All Products]&quot;. Puede establecer ofertas en el nivel más bajo de grupos de productos, utilizando la misma oferta para todos los productos coincidentes. Cuando el mismo producto se incluye en más de una campaña, [!DNL Google Ads] utiliza primero la prioridad de nivel de campaña para determinar qué campaña (y oferta asociada) es elegible para la subasta de anuncio. Cuando todas las campañas tienen la misma prioridad, es elegible la campaña con la oferta más alta.

## Pasos para configurar [!DNL Google Ads] campañas de compras

Puede configurar campañas de compra mediante [plantillas de fuente de inventario](/help/search-social-commerce/legacy-ui/campaign-management/inventory-feeds/inventory-feeds-about.md) para [!DNL Google Shopping] (interfaz de usuario heredada), [hojas de edición por lotes](/help/search-social-commerce/set-up/bulksheets/about.md) o por separado. Las siguientes instrucciones incluyen vínculos para crear entidades individuales.

1. Configure su cuenta de [!DNL Google Merchant Center] y rellénela con datos del producto.

1. [Permitir que Search, Social y Commerce descarguen datos de la [!DNL Google Merchant Center] cuenta](/help/search-social-commerce/library/merchant-account-manage.md#create-merchant-account).

1. [Crear una campaña](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-create) con **[!UICONTROL Campaign Type]** establecido en **[!UICONTROL Shopping Network]** en la ficha [!UICONTROL Basic Settings].

1. [Cree un grupo de anuncios](/help/search-social-commerce/manage/ad-groups/ad-group-manage.md#ad-group-create) dentro de la campaña y establezca el valor predeterminado **[!UICONTROL Bid]** en la ficha [!UICONTROL Budget Options].

   Puede anular la oferta predeterminada para grupos de productos individuales.

1. Cree grupos de productos para el grupo de publicidad:

   1. [Crear un grupo de productos &quot;[!UICONTROL All Products]&quot;](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-all-products).

   1. (Opcional) [Crear grupos de productos secundarios](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-child).

   >[!NOTE]
   >No es necesario crear anuncios de compra. Aunque el grupo de anuncios no incluya entidades de publicidad, [!DNL Google Ads] seguirá mostrando anuncios de los productos.

1. (Opcional) Para rastrear clics en el anuncio, cree una URL de seguimiento con el formato de plantilla de seguimiento [para anuncios de compras](/help/search-social-commerce/tracking/formats-click-tracking-google.md) y luego agréguela a **[!UICONTROL Tracking Template]** en la configuración de la cuenta, campaña o grupo de productos.

1. Supervise el rendimiento mediante [generación de informes](/help/search-social-commerce/reports/management/report-manage.md): el &quot;[[!UICONTROL AdWords Shopping Performance Report]](/help/search-social-commerce/reports/management/specialty/adwords-shopping-performance-report.md)&quot; y el &quot;[[!UICONTROL Product Group Report]](/help/search-social-commerce/reports/management/basic-advanced/product-group-report.md)&quot;.

1. Según sea necesario:

   1. [Edite la configuración de la campaña](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-edit) para ajustar el presupuesto de la campaña.

      Si la campaña forma parte de un portafolio, la configuración del portafolio &quot;[!UICONTROL Auto adjust campaign budget limits]&quot; permite que Search, Social y Commerce optimicen los presupuestos de todas las campañas del portafolio.

   1. [Ajuste la puja máxima para los grupos de productos existentes](/help/search-social-commerce/manage/product-groups-manage.md#node-edit-maxcpc), [elimine grupos de productos](/help/search-social-commerce/manage/product-groups-manage.md#node-delete) para los que ya no desee crear anuncios o agregue un [nuevo grupo de productos &quot;[!UICONTROL All Products]&quot;](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-all-products) o [nuevos grupos de productos secundarios](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-child) para crear anuncios de productos adicionales.

>[!NOTE]
>
>* Vea los campos requeridos para administrar [!DNL Google Shopping] campañas y grupos de productos mediante [hojas de edición por lotes](/help/search-social-commerce/set-up/bulksheets/bulksheet-data-formats/bulksheet-data-google.md) y [plantillas de fuentes de inventario](/help/search-social-commerce/legacy-ui/campaign-management/inventory-feeds/ad-templates/template-google-shopping.md) (IU heredada).
>* Para obtener más información acerca de [!DNL Google Shopping] campañas, consulte la [[!DNL Google Ads] documentación](https://support.google.com/google-ads/answer/2454022).

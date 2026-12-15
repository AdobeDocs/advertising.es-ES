---
title: Establecer una línea de base para el rendimiento del portafolio
description: Aprenda a evaluar los datos históricos, la cobertura del modelo y las simulaciones antes de lanzar un portafolio.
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
source-wordcount: '656'
ht-degree: 0%
---
# Establecer una línea de base para el rendimiento del portafolio

Antes de iniciar un portafolio, el usuario o el equipo de cuenta de Adobe deben establecer una línea de base de rendimiento. Search, Social y Commerce usan datos históricos de coste y conversión para predecir el rendimiento, por lo que necesita datos suficientes y fiables para crear modelos y evaluar el potencial del portafolio en su presupuesto actual o objetivo de rendimiento.

1. Recopile datos y empiece a modelar:

   * Confirme que el seguimiento de clics y conversiones está implementado y que las métricas del objetivo están disponibles. Consulte &quot;[Acerca del seguimiento para Search, Social y Commerce](/help/search-social-commerce/tracking/tracking-about.md)&quot;.

   * Establezca el portafolio en **[!UICONTROL Active]** para modelar los datos sin optimización. Consulte &quot;[Cambiar el estado de un portafolio](portfolio-change-status.md)&quot;.

   * En la configuración del portafolio, use [!UICONTROL Start Modeling From] para seleccionar la primera fecha con datos completos o déjela en blanco para comenzar a modelar cuando el portafolio se vuelva activo. Excluir fechas con datos inexactos o incompletos según sea necesario.

   * Deje tiempo suficiente para recopilar datos representativos. Para los anunciantes que utilizan el seguimiento de conversión basado en píxeles de Adobe Advertising, recopile datos durante al menos 14 días. Utilice al menos dos semanas de datos al evaluar las simulaciones antes del lanzamiento.

   Si proporciona datos de fuente de ingresos históricos para cuentas de red de publicidad existentes, Search, Social y Commerce recuperarán los datos de clics históricos cuando se sincronicen con esas cuentas.

1. (Unidades de oferta CPC y eCPC) Evalúe si suficientes unidades de oferta tienen modelos de coste e ingresos:

   * [Cobertura del modelo de costo](/help/search-social-commerce/glossary.md#c-d) indica las unidades de oferta con suficiente exposición para crear modelos de costo.

   * [Cobertura del modelo de ingresos](/help/search-social-commerce/glossary.md#q-r) indica las unidades de oferta con modelos de ingresos.

   La cobertura adecuada depende del presupuesto, el tamaño y la combinación de campañas del portafolio; no hay un porcentaje mínimo para cada portafolio. Por ejemplo, un portafolio con un presupuesto diario de 10 000 USD y solo 10 unidades de oferta modeladas puede ser un candidato para el lanzamiento deficiente a menos que contenga únicamente términos de marca. Una cartera con millones de unidades de oferta, pero solo una cobertura del modelo de coste del 1 % y una cobertura del modelo de ingresos del 0,05 %, también puede necesitar más exposición antes del lanzamiento.

   Revise las previsiones de unidades de oferta individuales y el rendimiento histórico mediante &quot;[Ver detalles de rendimiento del portafolio](portfolio-details.md)&quot;.

1. (Unidades de oferta de CPC y eCPC) Investigar la cobertura inadecuada del modelo:

   * *Exposición baja:* Proporcione a las palabras clave relevantes suficientes impresiones y clics en niveles de oferta representativos sin alcanzar repetidamente los límites presupuestarios de la campaña. Aumentar las pujas gradualmente y controlar los resultados.

   * *Cobertura del modelo de bajo costo:* Compruebe si las ofertas bajas o el volumen limitado del mercado están evitando la exposición. Revise el aprendizaje del portafolio y la configuración de exposición a cero impresiones. Los controles actuales son [!UICONTROL Set Learning Budget] y [!UICONTROL Manually manage zero impression bid units]; su aplicabilidad difiere. Consulte &quot;[Acerca de los portafolios](portfolio-about.md#learning-and-exposure).&quot;

   * *Cobertura del modelo de ingresos bajos:* Si el portafolio tiene miles de unidades de oferta que aún se están evaluando, espere al menos otra semana antes de volver a comprobar la cobertura. Si los presupuestos de campaña restringen el tráfico, revise [!UICONTROL Automatically adjust campaign budget limits]. Si las ofertas son demasiado bajas, revise la configuración de aprendizaje y exposición.

   * *Bajo potencial de ingresos:* Considere la posibilidad de eliminar las unidades de oferta ineficaces, agregar otras relevantes o agregar palabras clave negativas. Consulte &quot;[Supervisión y administración del rendimiento del portafolio](portfolio-monitor-manage-performance.md#bid-unit-set)&quot;.

   El aprendizaje y los ajustes automáticos del presupuesto surten efecto durante la optimización. Un portafolio activo sigue modelando los datos sin optimizar las ofertas o los presupuestos.

1. Supervise el rendimiento real con un &quot;[[!UICONTROL Portfolio Report]](/help/search-social-commerce/reports/management/basic-advanced/portfolio-report.md)&quot;. Incluya todas las métricas de conversión en el objetivo del portafolio.

1. Ejecute una simulación personalizada utilizando la configuración actual del portafolio para estimar el rendimiento previsto con el presupuesto o el objetivo actuales.

   La ejecución de una simulación personalizada requiere el permiso [!UICONTROL Create Simulation]. Consulte &quot;[Ejecutar y descargar simulaciones desde la vista [!UICONTROL Portfolios]](portfolio-create-simulation.md#run-simulation)&quot;.

   Compare las proyecciones con los resultados y expectativas históricas del anunciante. Si el rendimiento proyectado es menor de lo esperado, investigue y resuelva el problema antes del lanzamiento. Es posible que tenga que probar diferentes parámetros en otra simulación y luego ajustar la configuración del portafolio.

1. (Varios portafolios activos u optimizados con el mismo objetivo y moneda) Use [!UICONTROL Spend Planner] para evaluar la distribución del presupuesto en el conjunto de portafolios. Consulte &quot;[Uso de [!UICONTROL Spend Planner]](/help/search-social-commerce/plan/spend-planner.md)&quot;.

Cuando la línea de base admita la estrategia planificada y el portafolio cumpla los requisitos de lanzamiento, cambie su estado a **[!UICONTROL Optimized]**. Consulte &quot;[Información general sobre cómo iniciar y administrar portafolios](portfolio-launch-manage.md#initial-setup).&quot;

>[!MORELIKETHIS]
>
>* [Acerca de los portafolios](portfolio-about.md)
>* [Información general sobre cómo iniciar y administrar portafolios](portfolio-launch-manage.md)
>* [Configuración de Portfolio](portfolio-settings.md)
>* [Ver detalles de rendimiento del portafolio](portfolio-details.md)
>* [Ejecutar y descargar simulaciones desde la vista [!UICONTROL Portfolios]](portfolio-create-simulation.md)
>* [Supervisión y administración del rendimiento del portafolio](portfolio-monitor-manage-performance.md)

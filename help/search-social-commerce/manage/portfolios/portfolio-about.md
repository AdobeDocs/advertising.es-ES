---
title: (Nueva IU) Acerca de los portafolios
description: Conozca cómo los portafolios utilizan los objetivos, los modelos de previsión y la administración del gasto para optimizar el rendimiento de la campaña.
feature: Search Portfolios, Search Optimization
exl-id: 8d023c22-a1dd-4608-8c72-0a61f055e7e5
TQID: 'https://experienceleague.adobe.com/w-NpuD1q3atytkO8AL-ekUWzwhX3NHH-byW9ZIY7WdU'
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
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2296997-5d79-4905-b32e-99b5aa892429
    internal-label: Search optimization
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: ebef6e6f-6552-40b6-b842-0c5256698a4e
    internal-label: Predictive modeling
source-git-commit: 18a22fe3c29c3c318a18956dab68dd26514cf0e8
workflow-type: tm+mt
source-wordcount: '2873'
ht-degree: 0%
---
# (Nueva IU) Acerca de los portafolios

*característica de Beta*

Un portafolio es un conjunto de campañas de publicidad o conjuntos de anuncios, incluidas sus palabras clave y anuncios asociados, que Search, Social y Commerce administran colectivamente para lograr un único objetivo comercial. Todas las campañas de un portafolio utilizan la misma moneda.

Algunas funciones de usuario pueden crear y configurar portafolios. Según el tipo de portafolio, la configuración del portafolio puede incluir el objetivo del portafolio, las campañas asignadas, la estrategia de gasto, cualquier restricción de oferta en el nivel de portafolio, y los parámetros de modelado y optimización. Cuando esté listo para que Search, Social y Commerce inicien la optimización de un portafolio, cambie el estado a &quot;optimizado&quot;.

Opcionalmente, puede agrupar portafolios en [grupos de portafolios](portfolio-group-manage.md) para poder ver los datos compuestos de todo el grupo.

Para obtener información general sobre la configuración y la administración continua, consulte &quot;[Información general sobre cómo iniciar y administrar portafolios](portfolio-launch-manage.md)&quot;. Para obtener instrucciones sobre cómo evaluar los resultados y ajustar las estrategias, consulte &quot;[Supervisión y administración del rendimiento del portafolio](portfolio-monitor-manage-performance.md)&quot;.

## Cómo funcionan los portafolios {#how-portfolios-work}

### El enfoque de la teoría de portafolios {#portfolio-theory}

Al igual que una cartera de inversión, una cartera de publicidad combina activos con diferentes características de rendimiento. La teoría de Portfolio utiliza modelos matemáticos para maximizar el retorno general al ponderar el riesgo y el retorno de cada activo. Search, Social y Commerce aplican este enfoque utilizando modelos impulsados por IA para evaluar la combinación de ofertas, presupuestos y objetivos de estrategia de oferta en todas las campañas y sus unidades de oferta.

A diferencia de los enfoques basados en reglas que evalúan las [unidades de oferta](/help/search-social-commerce/glossary.md#a-b) individuales de forma independiente, un enfoque de portafolio considera cómo afecta cada unidad de oferta al rendimiento de todo el portafolio.

Dado que las campañas y las unidades de oferta pueden gastar diferentes cantidades o lograr diferentes rendimientos, una unidad de oferta individual no tiene que cumplir el objetivo del portafolio por sí sola. Por ejemplo, una palabra clave puede tener un coste por transacción mayor que el objetivo de la cartera si su contribución, junto con las otras unidades de oferta, ayuda a la cartera a lograr un mayor rendimiento general, cumpliendo al mismo tiempo el objetivo para toda la cartera.

### Objetivos de Portfolio {#portfolio-objectives}

El objetivo especifica las métricas de conversión que se van a rastrear y optimizar, y sus pesos relativos. Search, Social y Commerce usan estas métricas para crear modelos de clics e ingresos y evaluar el rendimiento con las conversiones ponderadas totales, denominado *valor objetivo* del portafolio.

Por ejemplo, una revista en línea podría valorar las suscripciones en línea básicas en 20 USD, las suscripciones en línea premium en 40 USD y las suscripciones impresas en 30 USD. Los pesos de 1, 2 y 1,5, respectivamente, representan esos valores relativos.

El objetivo y la estrategia de gasto trabajan juntos: el objetivo define qué maximizar, y la estrategia de gasto define el presupuesto o el objetivo de rendimiento, como un presupuesto mensual o un objetivo de retorno de la inversión. La estrategia de oferta de la campaña determina qué tipos de objetivos y pesos se admiten. Puede utilizar el mismo objetivo para varios portafolios, cada uno con su propia estrategia de gasto.

Para obtener más información, consulte &quot;[Acerca de los objetivos](/help/search-social-commerce/goals/objectives/objective-about.md)&quot;.

### Vincular clics a conversiones {#clicks-to-conversions}

Search, Social y Commerce usan datos de clics y conversiones para modelar el rendimiento y optimizar las ofertas de portafolios, los presupuestos de campaña y los objetivos de estrategia de oferta, según corresponda para el tipo de portafolio y las estrategias de oferta de campaña. El seguimiento preciso y los datos de conversión completos son esenciales para estos modelos.

Para ver las opciones de seguimiento, consulte &quot;[Acerca del seguimiento para Search, Social y Commerce](/help/search-social-commerce/tracking/tracking-about.md)&quot;. Para obtener datos de conversión y atribución proporcionados a través de integraciones, vea &quot;[Información general sobre [!DNL Analytics for Advertising]](/help/integrations/analytics/overview.md)&quot; y &quot;[Información general sobre la integración entre Adobe Advertising y  [!DNL Adobe Customer Journey Analytics]](/help/integrations/customer-journey-analytics/overview.md)&quot;.

## Niveles de optimización y compatibilidad con la estrategia de oferta {#optimization-by-bid-strategy}

El nivel de optimización determina el modo en que Search, Social y Commerce administran el portafolio. La estrategia de oferta de campaña o de grupo de publicidad determina qué acciones realizan Search, Social y Commerce y la red de publicidad.

### Niveles de optimización {#portfolio-types}

* *Optimización a nivel de campaña:* Search, Social y Commerce optimiza los presupuestos de campaña y los objetivos de coste por adquisición (CPA) o retorno de la inversión en publicidad (ROAS) admitidos a nivel de campaña, así como las ofertas para campañas CPC.

* *Optimización a nivel de grupo de anuncios:* Search, Social y Commerce optimiza los objetivos de CPA o ROAS admitidos a nivel de grupo de anuncios. Los presupuestos de campaña se siguen administrando en el nivel de campaña y las ofertas se pueden optimizar para las campañas CPC.

* *Optimización a nivel de palabra clave:* Search, Social y Commerce optimizan las ofertas a nivel de palabra clave y los presupuestos de campaña. Este es el nivel de optimización heredado.

La optimización a nivel de campaña y de grupo de anuncios combina los modelos de Search, Social y Commerce con las tecnologías de oferta de las redes de anuncios. Para las campañas de oferta inteligente, la red de anuncios controla las ofertas en tiempo de subasta mediante señales como el término de búsqueda, el idioma y el sistema operativo.

Se recomienda la optimización a nivel de campaña o de grupo de anuncios incluso cuando el portafolios contenga únicamente campañas CPC. Para obtener detalles y consideraciones sobre la configuración al cambiar el nivel de optimización, consulte &quot;[Configuración de Portfolio](portfolio-settings.md)&quot;.

### Cuándo considerar la optimización a nivel de campaña o de grupo de anuncios {#when-to-use}

Tenga en cuenta estos niveles de optimización cuando:

* El rendimiento de una cartera se ha estabilizado o disminuido.

* Desea probar la oferta inteligente mediante los conocidos controles de búsqueda, medios sociales y Commerce.

* Desea utilizar la oferta inteligente con automatización y supervisión de terceros.

* La cuenta contiene muchas palabras clave de coincidencia amplias.

### Asistencia por estrategia de oferta {#bid-strategy-support}

En la tabla siguiente se enumeran las acciones admitidas para cada estrategia de oferta de campaña o grupo de publicidad. La columna unidad de oferta identifica el nivel de optimización admitido por red de publicidad. Los portafolios con optimización a nivel de campaña y de grupo de anuncios también pueden optimizar las ofertas de palabras clave para las campañas CPC, por lo que el nivel de optimización del portafolio y la unidad de oferta de una campaña individual no son necesariamente los mismos.

Para las campañas con oferta CPC manual, Buscar, Social y Commerce pueden optimizar las ofertas directamente. Para las campañas con oferta automatizada, la red de publicidad controla las ofertas finales, mientras que Search, Social y Commerce pueden optimizar los presupuestos de campaña admitidos y los objetivos de estrategia de oferta.

>[!NOTE]
>
>Las &quot;pujas inteligentes&quot; y las &quot;pujas automatizadas&quot; suelen utilizarse indistintamente, pero no son lo mismo. Las pujas inteligentes solo hacen referencia a [!DNL Google Ads] y [!DNL Microsoft Advertising] estrategias de pujas automatizadas que utilizan pujas en tiempo de subasta, lo que significa que la red de anuncios optimiza las conversiones o los valores de conversión en el momento de cada subasta.

<!-- Add "Frequency of Bidding (or other actions, like adjusting campaign budget or bid adjustment values?) -->

| Estrategia de oferta | ¿Pujas inteligentes? | ¿Oferta a nivel de grupo de palabras clave/productos? | Nivel de soporte | Tipo de objetivo | Unidad de oferta | ¿Qué Establece Adobe? | ¿Qué establece la red de publicidad? |
|---|---|---|---|---|---|---|---|
| CPC manual (opción de solo [!DNL Google Ads]) | — | Sí | Crear, editar, optimizar | Objetivo de una o varias propiedades con cualquier valor de peso | Palabra clave + Tipo de coincidencia + Campaña | Palabra clave bid, campaign budget, valores de ajuste de oferta | n/a |
| ECPC (CPC mejorado) | Sí | Sí | Crear, editar, optimizar | Objetivo de una o varias propiedades con cualquier valor de peso | Palabra clave + Tipo de coincidencia + Campaña | Oferta por palabra clave, presupuesto de campaña | Ajusta las ofertas en tiempo real |
| Maximizar clics[^1] | — | — | Crear, editar, optimizar | Ninguno; solo optimiza los clics | Campaign | Presupuesto de campaña | Ajusta la oferta en tiempo real para maximizar los clics dentro del presupuesto |
| Maximizar conversiones<br>(con o sin TCPA) | Sí | — | Crear, editar, optimizar | Objetivo de una sola propiedad con una ponderación de 1 | Campaña o grupo de publicidad ([!DNL Google Ads])<br>Solo campaña ([!DNL Microsoft Advertising]) | Presupuesto de la campaña, CPA de destino cuando se establece<br>TCPA puede ser una estrategia de oferta independiente en [!DNL Microsoft Advertising]) | Ajusta la oferta en tiempo real para maximizar los pedidos/posibles clientes dentro del presupuesto y alcanzar el objetivo de la CPA cuando se establece el objetivo |
| Maximizar el valor de conversión<br>(con o sin TROAS) | Sí | — | Crear, editar, optimizar | Objetivo de varias propiedades con cualquier valor de peso o objetivo de una sola propiedad con un valor de peso mayor que 1 (para representar un valor monetario) | Campaña o grupo de publicidad ([!DNL Google Ads])<br>Solo campaña ([!DNL Microsoft Advertising]) | Presupuesto de la campaña, ROAS de destino cuando se establece<br>TROAS puede ser una estrategia de oferta independiente en [!DNL Microsoft Advertising]) | Ajusta las ofertas en tiempo real para maximizar los ingresos/beneficios dentro del presupuesto, cumpliendo el objetivo de ROAS cuando se establece el objetivo |
| Cuota de impresiones objetivo | — | — | Crear, editar | n/a | n/a | n/a: no se puede asignar a un portafolio | Ajusta las ofertas en tiempo real para alcanzar el objetivo de cuota de impresión |

[^1]: La configuración de la estrategia de oferta [!UICONTROL Maximize Clicks] en la red de anuncios no es la misma que el objetivo [!UICONTROL Maximize Clicks] de Search, Social y Commerce. Si la estrategia de oferta es [!UICONTROL Maximize Clicks], solo debe asignarla a un portafolio con optimización de nivel de campaña o de nivel de grupo de anuncios, no a un portafolios con optimización de nivel de palabra clave.

### Requisitos de datos de conversión para la optimización a nivel de campaña y de grupo de anuncios {#conversion-data}

Para los portafolios con optimización de nivel de campaña y de grupo de publicidad, Search, Social y Commerce, y la red de publicidad deben optimizarse para alcanzar las mismas métricas de conversión. Las fuentes admitidas dependen de las campañas y del objetivo del portafolio. Consulte con su equipo de cuenta de Adobe si no está seguro de qué fuente es la mejor para su organización.

#### Conversiones rastreadas por [!DNL Google Ads] {#google-conversions}

Para portafolios con optimización de nivel de campaña y de grupo de anuncios que contengan solamente [!DNL Google Ads] campañas, puede usar un objetivo que contenga solamente [!DNL Google Ads] conversiones rastreadas, cada una con una ponderación de 1. Las conversiones seleccionadas deben coincidir con aquellas para las que [!DNL Google Ads] optimiza las campañas del portafolio.

Para ver las métricas disponibles y la sincronización de datos, consulte &quot;[[!DNL Google Ads] datos de conversión](/help/search-social-commerce/tracking/google-conversion-data.md)&quot;.

#### Conversiones rastreadas por [!DNL Microsoft Advertising] {#microsoft-conversions}

Para portafolios con optimización de nivel de campaña y de grupo de anuncios que contengan solamente [!DNL Microsoft Advertising] campañas, puede usar un objetivo que contenga solamente [!DNL Microsoft Advertising] conversiones rastreadas, cada una con una ponderación de 1. Las conversiones seleccionadas deben coincidir con aquellas para las que [!DNL Microsoft Advertising] optimiza las campañas del portafolio.

Para ver las métricas disponibles y la sincronización de datos, consulte &quot;[[!DNL Microsoft Advertising] datos de conversión](/help/search-social-commerce/tracking/microsoft-conversion-data.md)&quot;.

#### [!DNL Adobe] y otros datos de conversión de origen {#first-party-conversions}

Para usar objetivos que incluyan conversiones rastreadas por Adobe Advertising, métricas estándar y personalizadas rastreadas por [!DNL Adobe Analytics] o conversiones de fuentes empresariales de origen para la optimización de nivel de campaña y de grupo de anuncios, habilite la carga objetiva.

Estos portafolios pueden incluir [!DNL Google Ads] y [!DNL Microsoft Advertising] campañas con CPC y estrategias de oferta automatizadas compatibles, así como campañas CPC de otras redes de anuncios.

Para conocer los requisitos de configuración y objetivos de conversión, consulte &quot;[Habilitar la carga de objetivos en las redes de anuncios](/help/search-social-commerce/goals/objectives/objective-upload-to-networks.md)&quot;.

## Previsión y modelado {#forecasting-models}

Search, Social y Commerce usan modelos de previsión para estimar el rendimiento de la campaña en diferentes niveles de gasto. La capacidad de optimización utiliza estas previsiones para tomar decisiones de asignación, y las simulaciones le ayudan a evaluar los cambios potenciales antes de aplicarlos.

Las opciones de modelado disponibles dependen del tipo de portafolio. Para obtener más información sobre la configuración, consulte &quot;[Configuración de Portfolio](portfolio-settings.md)&quot; y la Guía de optimización disponible en Search, Social y Commerce.

### Previsiones de unidades de oferta {#bid-unit-forecasts}

Según el rendimiento histórico, la capacidad de optimización predice el coste, el tráfico y los ingresos de las unidades de oferta en diferentes niveles de gasto utilizando dos tipos de modelos:

* *Modelos de costo* predicen la oferta necesaria para ganar una subasta, el volumen de clics o impresiones y el costo por clic (CPC) o el costo por mil impresiones (CPM), según corresponda al canal de marketing.

* *Modelos de ingresos* predicen la tasa de conversión y el retorno esperado, según los datos de clics o impresiones y las métricas de conversión en el objetivo del portafolio.

La calidad del pronóstico depende de la disponibilidad de los datos históricos, la capacidad de modelar las unidades de oferta de bajo volumen y la adaptabilidad a las condiciones cambiantes. Las palabras clave de cola a menudo reciben menos de un clic por día y tienen pocos datos propios. Search, Social y Commerce usan modelos de mezcla finita para agrupar datos de clics e ingresos de varias unidades de oferta y crear un modelo común para estos términos de bajo volumen.

Los modelos se reconstruyen diariamente para responder a los cambios en la competencia, la estacionalidad, el comportamiento del usuario y los algoritmos de red de publicidad. La segmentación de campañas, los tipos de coincidencia y los cambios en la página de aterrizaje también pueden afectar al rendimiento. Las semividas de los modelos controlan la intensidad con la que se ponderan los datos recientes y las exclusiones de fechas impiden que los datos atípicos influyan en las previsiones.

Puede examinar las previsiones de palabras clave individuales desde &quot;[Ver detalles de rendimiento del portafolio](portfolio-details.md)&quot;.

### Simulaciones en Portfolio {#portfolio-simulations}

Las previsiones a nivel de Portfolio, denominadas *simulaciones*, estiman el equilibrio entre el gasto y el objetivo comercial. Muestran el coste esperado, los clics, el valor objetivo y las métricas de conversión en varios niveles de gasto, así como los presupuestos o objetivos correspondientes. Utilícelos para evaluar cuánto presupuesto puede ser necesario para lograr un objetivo de rendimiento y el rendimiento que podría esperar en ese presupuesto.

Las simulaciones semanales utilizan los ajustes actuales del portafolio. Las simulaciones personalizadas pueden evaluar diferentes estrategias de gasto y otros ajustes sin cambiar el portafolio en sí. Los resultados de la simulación son predicciones, no garantías.

Para obtener detalles e instrucciones, consulte &quot;[Acerca de las simulaciones](/help/search-social-commerce/plan/simulations/simulation-about.md)&quot; y &quot;[Ejecutar y descargar simulaciones desde la vista [!UICONTROL Portfolios]](portfolio-create-simulation.md).&quot;

Para portafolios optimizados y activos con el mismo objetivo y moneda, [!UICONTROL Spend Planner] utiliza datos de simulación semanales para recomendar la distribución de presupuesto óptima. Consulte &quot;[Uso de [!UICONTROL Spend Planner]](/help/search-social-commerce/plan/spend-planner.md)&quot;.

### Aprendizaje y exposición de palabras clave {#learning-and-exposure}

Las opciones de aprendizaje y exposición ayudan a probar unidades de oferta nuevas o no probadas en lugar de asignar todo el presupuesto a ejecutantes establecidos:

* *Aprendizaje* usa [!UICONTROL Set Learning Budget] para asignar un porcentaje del objetivo de gasto del portafolio a probar unidades de oferta no aprendidas. Esta opción se aplica a la optimización en el nivel de campaña y en el nivel de palabra clave heredado.

* *Exposición de impresión cero* usa [!UICONTROL Manually manage zero impression bid units] para aumentar las ofertas de unidades de oferta CPC que carecen de datos suficientes para generar modelos de costo, utilizando incrementos, intervalos y límites de oferta especificados. El gasto puede superar el presupuesto de aprendizaje asignado.

### Optimización intradía {#intraday-bidding}

La optimización intradía ayuda a responder a los cambios durante el día actual. Las opciones disponibles dependen del tipo de portafolio y de las estrategias de oferta de la campaña:

* [!UICONTROL Enable Intraday Pacing] ajusta los presupuestos de campaña varias veces al día sin cambiar de forma permanente el objetivo de gasto diario del portafolio. Se aplica a los portafolios con optimización de nivel de campaña y de grupo de anuncios que contienen solo [!DNL Google Ads] y [!DNL Microsoft Advertising] campañas de oferta inteligente.

* [!UICONTROL Enable Intraday Model And Optimize] recupera datos adicionales sobre clics y costes, actualiza modelos y ajusta ofertas según sea necesario durante el día. Se aplica a [!DNL Google Ads] y [!DNL Microsoft Advertising] campañas en portafolios heredados de nivel de palabra clave.

Para ver los tiempos de ejecución, consulte &quot;[Ciclos de oferta automatizados para portafolios](portfolio-automated-bid-cycles.md)&quot;.

### Semividas del modelo de costes e ingresos {#model-half-lives}

Las semividas de los modelos controlan la rapidez con que los modelos responden a las cambiantes condiciones del mercado ponderando cada evento de coste o conversión según su antigüedad. Los datos de hace una semivida reciben la mitad del peso de los datos más recientes.

Por ejemplo, con una semivida del modelo de ingresos de 30 días, los ingresos de hace 30 días reciben el 50 % del peso de los ingresos más recientes y los ingresos de hace 60 días reciben el 25 %. Una semivida más corta responde más rápidamente a los cambios recientes; una semivida más larga conserva más influencia de los datos más antiguos.

### Exclusión de fechas de los modelos {#exclude-model-dates}

Use [!UICONTROL Date Exclusions] para excluir datos atípicos o que falten de los modelos de costo o ingresos del portafolio actual o de todos los portafolios de la cuenta. La eliminación de una exclusión se reanuda utilizando esos datos en los modelos.

Para obtener instrucciones sobre cómo ajustar el aprendizaje, las semividas y las exclusiones, consulte &quot;[Supervisión y administración del rendimiento del portafolio](portfolio-monitor-manage-performance.md#adjust-modeling)&quot;.

## Administración de gastos {#spend-management}

Las opciones de administración de gastos dependen del tipo de portafolio y de las estrategias de oferta de la campaña.

### Estrategias de gasto {#spending-strategies}

Las estrategias de gasto pueden optimizar el valor objetivo al intentar gastar una cantidad especificada diariamente, semanalmente, mensualmente o según los presupuestos de días individuales de la semana o el mes. Otras estrategias optimizan el valor objetivo mientras intentan alcanzar un objetivo de retorno de la inversión (ROI), costo por transacción (CPT) o CPT marginal. Para las estrategias de objetivos de rendimiento, puede configurar objetivos de gasto diario mínimos y máximos.

### Presupuestos de campaña optimizados {#campaign-budgets}

Search, Social y Commerce pueden ajustar automáticamente los límites presupuestarios de cada campaña para administrar el gasto en toda la cartera. Estima el gasto diario de campaña a partir del rendimiento histórico y el panorama de ofertas. Puede especificar un presupuesto de campaña mínimo y un multiplicador para el gasto previsto.

El límite presupuestario de campaña establecido en la red de anuncios es el mayor de los siguientes:

* Gasto de campaña previsto multiplicado por el multiplicador configurado.

* El límite mínimo del presupuesto de la campaña.

### Porcentaje de gasto en red {#network-spend-share}

Para portafolios con campañas en al menos dos redes de anuncios admitidas, [!UICONTROL Network spend share] establece los recursos compartidos de presupuesto mínimos y máximos por red. Admite estrategias de gasto diarias, semanales, de día de la semana, de día del mes y mensuales, y solo está disponible cuando [!UICONTROL Manually set campaign budget limits] está deshabilitado.

Cuando Search, Social y Commerce ajustan automáticamente los presupuestos de campaña, las restricciones de gasto de red funcionan dentro del multiplicador de presupuesto de campaña configurado y de la configuración mínima del presupuesto de campaña.

### Ajustes de oferta optimizados para campañas CPC {#bid-adjustments}

Para las campañas CPC aptas en portafolios optimizados, Search, Social y Commerce pueden ajustar automáticamente las ofertas por dispositivo, los objetivos de audiencia admitidos en el nivel de campaña o de grupo de anuncios y [!DNL Google Ads] los objetivos de ubicación en el nivel de campaña.

Las exclusiones de audiencia y ubicación no están optimizadas. Cada tipo de ajuste se calcula por separado utilizando los datos de rendimiento de la red de publicidad aplicable. Los ajustes se actualizan normalmente durante [ciclos diarios de ofertas](portfolio-automated-bid-cycles.md), o con mayor frecuencia cuando se aplica la optimización intradía.

### Exposición de marca {#brand-awareness}

Las palabras clave de marca pueden ayudar a las conversiones después de hacer clic en una palabra clave que no sea de marca, incluso sin recibir crédito de conversión directo. Evalúe las rutas de conversión para identificar los términos que pueden justificar una mayor exposición. Para las unidades de oferta elegibles en portafolios optimizados de nivel de palabra clave heredados, las restricciones pueden admitir la exposición de la marca, pero anular las decisiones de oferta del optimizador. Para obtener instrucciones de evaluación, consulte &quot;[Supervisión y administración del rendimiento del portafolio](portfolio-monitor-manage-performance.md#brand-strategy)&quot;.

## Estados de Portfolio {#portfolio-status}

Un portafolio puede tener los siguientes estados:

<!-- **Link to include file for "Portfolio status"** -->

{{$include /help/_includes/search-portfolio-status.md}}

## La vista [!UICONTROL Portfolios]

La vista [!UICONTROL Portfolios] enumera todos los portafolios existentes en la vista filtrada, con datos de rendimiento personalizables. Puede [personalizar las columnas dentro de la vista](/help/search-social-commerce/common-tasks/data-views/custom-default-views-manage.md) y filtrar los datos para incluir portafolios específicos [de la barra de herramientas](/help/search-social-commerce/common-tasks/data-views/ad-hoc-settings/column-filter-apply-from-toolbar.md) o del [encabezado de columna](/help/search-social-commerce/common-tasks/data-views/ad-hoc-settings/column-filter-apply-from-column-heading.md).

### Acciones disponibles {#available-actions}

* [Crear un portafolio](portfolio-create.md)

* [Duplicación de un portafolio](portfolio-duplicate.md)

* Editar configuración:

  * [Cambiar el nombre de un portafolio](portfolio-rename.md)

  * [Editar la configuración completa del portafolio](portfolio-edit.md)

  * Edite algunas configuraciones, incluido el estado del portafolio, directamente dentro de la fila del portafolio.

  * [Edición masiva de la configuración de portafolios mediante archivos de hojas de edición masiva](portfolio-bulksheets.md)

* Explore en profundidad las redes de anuncios, cuentas, campañas, grupos de anuncios y anuncios incluidos en el portafolio y, opcionalmente, explore en profundidad las palabras clave de una campaña incluida. Para empezar, haga clic en el nombre del portafolio. La información se enumera primero por red de anuncios en la vista [!UICONTROL Networks] filtrada. Haga clic en una red de anuncios para ver las cuentas incluidas en la vista [!UICONTROL Accounts] filtrada, haga clic en una cuenta para ver las campañas en la vista [!UICONTROL Campaigns] filtrada, etc.

  Para abrir una lista de palabras clave en la vista [!UICONTROL Keywords] desde la vista [!UICONTROL Campaigns] filtrada, haga clic en el valor de la columna [!UICONTROL Keywords].

* Abra una lista de todas las restricciones del portafolio, incluidos el nivel y el tipo de restricción. Para ver la lista de restricciones, haga clic en [!UICONTROL Yes] en la columna [!UICONTROL Constraints]. Esta opción está disponible cuando un portafolio o sus campañas asociadas y entidades de campaña secundarias están configuradas con cualquier restricción que afecte al gasto (incluida la red, el presupuesto de la campaña, el objetivo, los límites de CPC o las restricciones de unidad de oferta).

* [Ver un gráfico de rendimiento en todos los portafolios de la vista](portfolio-view-performance-graph.md)

* [Ver detalles de rendimiento del portafolio](portfolio-details.md)

* [Ejecutar una simulación personalizada o descargar simulaciones semanales](portfolio-create-simulation.md)

* [Ver el historial de cambios de un portafolio](portfolio-view-change-history.md)

* [Descargar datos en la vista [!UICONTROL Portfolios]](portfolio-view-report.md)

* [Agregar un portafolio a un grupo de portafolios y administrar grupos de portafolios](portfolio-group-manage.md)

>[!MORELIKETHIS]
>
>* [Información general sobre cómo iniciar y administrar portafolios](portfolio-launch-manage.md)
>* [Supervisión y administración del rendimiento del portafolio](portfolio-monitor-manage-performance.md)
>* [Crear un portafolio](portfolio-create.md)
>* [Duplicar un portafolio](portfolio-duplicate.md)
>* [Editar un portafolio](portfolio-edit.md)
>* [Administrar informes de vista de datos desde la vista [!UICONTROL Portfolios]](portfolio-view-report.md)

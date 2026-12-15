---
title: Monitorización y administración del rendimiento del portafolio
description: Aprenda a monitorizar el rendimiento real y predicho de la cartera, ajustar estrategias e identificar oportunidades de crecimiento.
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
source-wordcount: '1915'
ht-degree: 0%
---
# Monitorización y administración del rendimiento del portafolio

Después de iniciar un portafolio, siga supervisando el rendimiento real y predicho, analizando las tendencias y ajustando su configuración según sea necesario. Según service level agreement, el equipo de cuenta de Adobe, el equipo de la agencia o el anunciante realizan estas tareas.

Los controles de optimización disponibles dependen del tipo de portafolio y de las estrategias de oferta de la campaña. Para ver la aplicabilidad de las características, consulte &quot;[Acerca de los portafolios](portfolio-about.md)&quot;. Para ver los tiempos de ejecución, consulte &quot;[Ciclos de oferta automatizados para portafolios](portfolio-automated-bid-cycles.md)&quot;.

## Monitorización de problemas de rendimiento {#monitor-issues}

Revise diariamente las alertas personalizadas para ver si hay problemas actuales o potenciales con cuentas, campañas y portafolios. Cuando se activa una alerta, los destinatarios especificados reciben una notificación por correo electrónico y la alerta aparece en la vista [!UICONTROL Triggered Alerts] del panel [!UICONTROL Custom Alerts].

Configure alertas para condiciones relevantes para sus objetivos, como un coste elevado sin conversiones o campañas activas sin gasto. Tenga en cuenta los retrasos normales de informes y atribuciones al elegir el periodo de evaluación. Una alerta identifica una condición, no su causa. Consulte &quot;[Administrar alertas personalizadas](/help/search-social-commerce/common-tasks/alerts-manage.md)&quot;.

## Monitorización del rendimiento real {#monitor-actual}

Revise el rendimiento de la cartera diariamente, utilizando las tendencias medias de siete días para el gasto y el retorno de la inversión, a fin de evaluar la alineación con los objetivos a corto y largo plazo. Incluya todas las métricas de conversión en el objetivo del portafolio al configurar los informes.

### Rendimiento de Portfolio

* Utilice la vista [!UICONTROL Portfolios] para comparar portafolios y explorar en profundidad sus redes de anuncios, cuentas, campañas y entidades secundarias. Utilice grupos de portafolios para ver el rendimiento combinado. Consulte &quot;[Acerca de los portafolios](portfolio-about.md)&quot; y &quot;[Administrar grupos de portafolios](portfolio-group-manage.md)&quot;.

* Revise los detalles del portafolio para métricas reales y predichas, la precisión del modelo y el objetivo en comparación con el gasto real. Consulte &quot;[Ver detalles de rendimiento del portafolio](portfolio-details.md).&quot;

* Ejecute un &quot;[[!UICONTROL Portfolio Report]](/help/search-social-commerce/reports/management/basic-advanced/portfolio-report.md)&quot; configurable para comparar los resultados a lo largo del tiempo e incluir las métricas de conversión en el objetivo.

### Rendimiento de palabras clave

Para portafolios con campañas CPC, revise impresiones, clics, CPC, RPC y conversiones para identificar tendencias positivas y negativas:

* Desglose las palabras clave de los detalles del portafolio o filtre la vista [!UICONTROL Keywords] a las campañas o grupos de anuncios aplicables.

* Ejecute un &quot;[[!UICONTROL Keyword Report]](/help/search-social-commerce/reports/management/basic-advanced/keyword-report.md)&quot; para un portafolio o campaña, incluidas todas las métricas de conversión del objetivo.

Revise las cinco o diez palabras clave principales cada semana para ver los cambios en las tendencias del mercado. Para centrar un informe en los usuarios con mejor rendimiento, ordene por la métrica más importante para su objetivo y limite las filas. Por ejemplo, si se ordenan los pedidos en orden descendente y se limita el informe a 100 filas, se muestran las 100 palabras clave con la mayor cantidad de pedidos.

### Rendimiento del anuncio

Revise el rendimiento en la vista [!UICONTROL Ads] para las cuentas, campañas o grupos de anuncios relevantes. Ejecute un &quot;[[!UICONTROL Ad Variation Report]](/help/search-social-commerce/reports/management/basic-advanced/ad-variation-report.md)&quot; para comparar anuncios, incluidas todas las métricas de conversión del objetivo.

### Rendimiento geográfico

Use &quot;[[!UICONTROL Geo Distribution Report]](/help/search-social-commerce/reports/management/basic-advanced/geo-distribution-report.md)&quot; para evaluar la distribución geográfica estimada de los clics pagados y los datos de conversión disponibles para las campañas en las cuentas o portafolios seleccionados. Incluya todas las métricas de conversión en el objetivo. Utilice esta información para evaluar las oportunidades de segmentación geográfica.

## Monitorización del rendimiento previsto {#monitor-predicted}

Revise el rendimiento previsto al menos semanalmente y ajuste la configuración cuando las previsiones o los resultados reales indiquen un problema o una oportunidad. El acceso a las simulaciones y a los informes depende de los permisos que tenga.

### Simulaciones

Las simulaciones de Portfolio calculan el valor de tráfico y objetivo esperado en el objetivo de gasto actual y en objetivos cada vez más bajos. Revise las simulaciones semanales al menos una vez por semana y utilice simulaciones personalizadas para evaluar los cambios en las estrategias de gasto y otros ajustes antes de aplicarlas.

Consulte &quot;[Acerca de las simulaciones](/help/search-social-commerce/plan/simulations/simulation-about.md)&quot; y &quot;[Ejecutar y descargar simulaciones desde la vista [!UICONTROL Portfolios]](portfolio-create-simulation.md).&quot;

### Precisión de modelo {#model-accuracy}

Compare los resultados reales con las previsiones de al menos los últimos siete días para tener en cuenta las tendencias de día de la semana:

| Pronóstico | Desviación aceptable de siete días | Rango real a la previsión correspondiente |
| --- | --- | --- |
| Coste | 10% | El gasto real representa entre el 90 % y el 110 % del gasto previsto. |
| Ingresos | 15% | Los ingresos reales representan entre el 85 % y el 115 % de los ingresos previstos. |

Investigue las desviaciones más grandes. Revise las tendencias de precisión del modelo del portafolio, las previsiones y el historial de unidades de oferta subyacentes en &quot;[Ver detalles de rendimiento del portafolio](portfolio-details.md)&quot;. El nivel de anunciante &quot;[[!UICONTROL Forecast Accuracy Report]](/help/search-social-commerce/reports/management/model-accuracy/forecast-accuracy-report.md)&quot; le permite comparar la precisión de la previsión diaria entre portafolios.

### Distribución del presupuesto entre portafolios

Para portafolios optimizados y activos con el mismo objetivo y moneda, use [!UICONTROL Spend Planner] para evaluar la distribución del presupuesto. Consulte &quot;[Uso de [!UICONTROL Spend Planner]](/help/search-social-commerce/plan/spend-planner.md)&quot;.

## Ajustar estrategias del portafolio {#adjust-strategies}

Utilice el rendimiento real y predicho, los objetivos empresariales cambiantes y las condiciones del mercado para decidir qué configuración necesita ajustes. Para obtener instrucciones, consulte &quot;[Editar un portafolio](portfolio-edit.md)&quot;.

### Ajuste del presupuesto mediante simulaciones {#adjust-budget}

Antes de cambiar la configuración clave del portafolio, utilice simulaciones para estimar el efecto en las conversiones y otras medidas de rendimiento. Si las condiciones de mercado han cambiado desde los datos utilizados en la simulación, compare los resultados reales con los resultados simulados y tenga en cuenta la diferencia al planificar.

* *Planificación a largo plazo:* Combine simulaciones actuales con varios años de datos históricos de portafolios, palabras clave y anuncios para identificar tendencias de tráfico y estacionalidad en clics, CPC y tasas de conversión. Incorporar futuras iniciativas de negocio y crecimiento de mercado en las proyecciones anuales. Revise las proyecciones trimestralmente y utilícelas para guiar las asignaciones presupuestarias mensuales.

* *Planificación a corto plazo:* Revise las tendencias de dentro de un mes y dentro de una semana. Cuando las tasas de demanda o de conversión varían cada día, utilice una estrategia de gasto admitida que asigne presupuestos más altos a períodos más sólidos. Por ejemplo, la demanda de préstamos a corto plazo puede alcanzar su punto máximo a mediados y al final de un mes, mientras que la demanda de viajes puede variar según el día de la semana.

Ajuste la estrategia de gasto o el objetivo de la cartera cuando la asignación actual ya no admita sus objetivos.

### Ajustar el objetivo {#adjust-objective}

Analice la funnel de ventas para determinar si los pesos de la métrica de conversión aún reflejan su valor relativo para la empresa. Para los objetivos con varias métricas de conversión, pida al equipo de cuenta de Adobe que le ayude a calcular los pesos adecuados mediante el análisis de regresión.

Agregar o quitar métricas cuando cambien las prioridades empresariales. Las métricas de preconversión pueden ayudar a identificar el valor de los términos de venta minorista rentables; comparta los datos de preconversión disponibles con el equipo de cuenta de Adobe para su análisis. Cuando corresponda, ajuste el valor de clics del objetivo para cambiar el peso de los clics en relación con las conversiones.

Consulte &quot;[Editar un objetivo](/help/search-social-commerce/goals/objectives/objective-edit.md).&quot; Para asignar un objetivo diferente al portafolio, consulte &quot;[Editar un portafolio](portfolio-edit.md)&quot;.

### Ajustar parámetros de modelado {#adjust-modeling}

Para obtener información general sobre aprendizaje, semividas y exclusiones de fechas, consulte &quot;[Acerca de los portafolios](portfolio-about.md#forecasting-models)&quot;. Para obtener más información sobre la configuración, utilice la Guía de optimización disponible en Buscar, Social y Commerce.

#### Aprendizaje y exposición a cero impresiones

Si las estrategias de oferta de campaña y tipo de portafolio admiten el aprendizaje y la exposición a cero impresiones, considere la posibilidad de ajustar esta configuración en las siguientes situaciones:

* Se añaden nuevas unidades de oferta.

* La cobertura del modelo de costes o ingresos es baja para las unidades de oferta de CPC o eCPC.

* Las unidades de oferta individuales tienen ofertas bajas y modelos sin coste.

Reduzca el presupuesto de aprendizaje cuando las unidades de oferta no probadas gasten demasiado sin producir conversiones. Compare los costos reales y predichos de los términos de cola con menos de un clic por día para determinar si el aprendizaje está desviando el presupuesto de los ejecutantes establecidos.

#### Semividas del modelo de costes e ingresos

Una semivida más corta hace que un modelo responda más rápido a los cambios recientes, pero puede hacer que el rendimiento sea más errático. Una vida media más larga conserva más información histórica.

Considere la posibilidad de reducir la semivida del modelo de coste cuando:

* La competencia, las tendencias del mercado, la estacionalidad o los algoritmos de red publicitaria cambian.

* El presupuesto de la cartera cambia de forma significativa o con frecuencia, o las campañas alcanzan repetidamente sus límites presupuestarios.

* Anuncios, páginas de aterrizaje o cambios de precios, incluso durante las promociones.

* Se produce una actividad de búsqueda anormal.

Considere la posibilidad de reducir la semivida del modelo de ingresos cuando cambien los anuncios, las páginas de aterrizaje, los precios, la competencia o las tendencias del mercado. Evite acortarlo tanto que se pierda información de conversión útil para términos de cola.

Considere la posibilidad de aumentar la semivida del modelo de ingresos cuando los datos de conversión se retrasen o falten temporalmente debido a problemas de fuentes o análisis. Investigue y resuelva también los problemas de datos subyacentes.

#### Excluir datos atípicos o que faltan

Considere la posibilidad de excluir fechas de las previsiones de costes o ingresos cuando:

* Los clics, las impresiones o los ingresos son atípicos durante un evento temporal y no deben afectar a la optimización futura.

* Faltan datos de fuentes de ingresos o de clics desde hace más de 24 horas.

Un solo día atípico puede tener poco efecto cuando la semivida del modelo correspondiente es larga. Evalúe el impacto antes de excluirlo.

## Identificación de oportunidades de crecimiento {#growth-opportunities}

### Expandir o recortar el conjunto de unidades de oferta {#bid-unit-set}

Además de los cambios impulsados por la oferta de productos y el crecimiento natural, revise si las unidades de oferta de la cartera admiten sus objetivos.

#### Adición de unidades de oferta o cambio de tipos de coincidencia

Considere la posibilidad de expandir el conjunto de unidades de oferta cuando:

* Un término de búsqueda que coincide con una palabra clave de búsqueda de coincidencia amplia existente produce varias conversiones por semana. Considere la posibilidad de agregarla como palabra clave. Use &quot;[[!UICONTROL AdWords Search Query Report]](/help/search-social-commerce/reports/management/specialty/adwords-search-query-report.md)&quot; o &quot;[[!UICONTROL Bing Ads Search Query Report]](/help/search-social-commerce/reports/management/specialty/bing-ads-search-query-report.md)&quot; para identificar términos de búsqueda y evaluar datos de conversión cuando estén disponibles.

* La coincidencia más amplia o de frases podría proporcionar tráfico adicional relevante para una palabra clave de coincidencia exacta.

* Existe una unidad de oferta de búsqueda correcta en una red de anuncios, pero no en otra. Use &quot;[[!UICONTROL Keyword Report]](/help/search-social-commerce/reports/management/basic-advanced/keyword-report.md)&quot; para comparar la cobertura entre redes.

* La cartera no puede gastar su presupuesto porque tiene muy pocas unidades de oferta o las unidades de oferta existentes ya han alcanzado su potencial de tráfico disponible.

* Las unidades de oferta de alto rendimiento se pausaron o eliminaron sin motivo comercial. Obtenga la aprobación del anunciante antes de reactivarlos.

>[!NOTE]
>
>* Añadir o reactivar las unidades de oferta puede hacer que el rendimiento sea volátil mientras se recopilan los datos. El sistema se ajusta típicamente en una a tres semanas.
>* En las campañas [!DNL Google Ads] y [!DNL Microsoft Advertising], al cambiar el tipo de coincidencia de una palabra clave se elimina la palabra clave existente y se crea una nueva.
>* Para la optimización heredada a nivel de palabra clave, considere la posibilidad de habilitar el aprendizaje y evitar la exposición a impresiones después de agregar unidades de oferta o cambiar los tipos de coincidencia para que se puedan probar las nuevas unidades de oferta.

Para obtener instrucciones, consulte &quot;[Administrar palabras clave](/help/search-social-commerce/manage/keywords/keyword-manage.md)&quot;.

#### Añadir palabras clave negativas

Considere palabras clave negativas para términos de búsqueda que generan tráfico de pago pero que no conducen a conversiones. Añada un término como negativo solo cuando esté seguro de que no producirá conversiones valiosas. Si produce un pequeño número de conversiones, considere la posibilidad de retener ese tráfico con una palabra clave de coincidencia exacta.

#### Eliminar unidades de oferta

Revise las unidades de oferta con ofertas altas pero sin impresiones para su eliminación, a menos que admitan una estrategia de marca deliberada. Antes de quitar las palabras clave de bajo rendimiento, compruebe si ayudan a las conversiones de otras unidades de oferta con &quot;[[!UICONTROL Keyword Assist Report]](/help/search-social-commerce/reports/management/assist/keyword-assist-report.md)&quot;.

### Ajustar la estrategia de marca {#brand-strategy}

Revise periódicamente las rutas de conversión de búsqueda de pago para determinar si los términos de marca garantizan una mayor exposición. &quot;[[!UICONTROL Keyword Assist Report]](/help/search-social-commerce/reports/management/assist/keyword-assist-report.md)&quot; muestra patrones de palabra clave y ubicación y su contribución a las conversiones. Las rutas de conversión pueden abarcar canales de marketing y portafolios.

Utilice los patrones como evidencia para una evaluación adicional, no como prueba de que aumentar una oferta cause más conversiones:

| Ruta de conversión | Consideración |
| --- | --- |
| Palabra clave de marca seguida de una palabra clave que no es de marca, como &quot;Zapatos Acme&quot; seguida de &quot;zapatos de cuero&quot; | El término de marca puede ayudar a las conversiones posteriores y garantizar una mayor exposición, incluso sin crédito de conversión directo. |
| Palabra clave de marca seguida de otra palabra clave de marca | El patrón por sí solo no indica una necesidad de exposición adicional. |
| Palabra clave que no es de marca seguida de palabra clave de marca | Los usuarios están respondiendo inicialmente a términos que no son de marca; el patrón por sí solo no indica una necesidad de aumentar las ofertas de marca. |

Para las unidades de oferta elegibles en portafolios optimizados de nivel de palabra clave heredados, las restricciones pueden admitir una estrategia de exposición de marca. Anulan las decisiones de oferta del optimizador, por lo que debe evaluar su efecto en el rendimiento de la cartera. Consulte &quot;[Administrar restricciones](/help/search-social-commerce/goals/constraints-manage.md)&quot;.

### Ajustar segmentación geográfica {#geographical-targeting}

Use &quot;[[!UICONTROL Geo Distribution Report]](/help/search-social-commerce/reports/management/basic-advanced/geo-distribution-report.md)&quot; para identificar regiones con un rendimiento de conversión más alto. Por ejemplo, si una campaña se convierte sustancialmente mejor en California, considere fijar objetivos más específicos para esa región.

Actualice los destinos geográficos mediante la configuración de campaña y, cuando sea compatible, la configuración del grupo de publicidad. La configuración aplicable del grupo de anuncios anula la configuración de la campaña. Consulte &quot;[Administrar campañas](/help/search-social-commerce/manage/campaigns/campaign-manage.md)&quot;.

>[!CAUTION]
>
>Los cambios repentinos del mercado pueden hacer que otras regiones sean rentables. Evalúe las tendencias antes de excluir regiones y combine la segmentación geográfica con palabras clave y anuncios relevantes a nivel local.

### Ajustar direccionamiento del sitio {#site-targeting}

Use &quot;[[!UICONTROL Domain Referral Report]](/help/search-social-commerce/reports/management/basic-advanced/domain-referral-report.md)&quot; para evaluar los dominios de referencia y los datos de conversión disponibles. Si los sitios asociados de una red de publicidad o sitios web específicos generan tráfico de forma coherente sin conversiones, considere la posibilidad de excluirlos mediante la campaña aplicable o los controles de grupo de publicidad.

Tenga cuidado al excluir sitios, ya que las condiciones de contenido y de mercado pueden cambiar su valor rápidamente. Para ver la configuración disponible, consulte &quot;[Administrar campañas](/help/search-social-commerce/manage/campaigns/campaign-manage.md)&quot;.

>[!MORELIKETHIS]
>
>* [Acerca de los portafolios](portfolio-about.md)
>* [Información general sobre cómo iniciar y administrar portafolios](portfolio-launch-manage.md)
>* [Editar un portafolio](portfolio-edit.md)
>* [Ver detalles de rendimiento del portafolio](portfolio-details.md)
>* [Ejecutar y descargar simulaciones desde la vista [!UICONTROL Portfolios]](portfolio-create-simulation.md)
>* [Administrar alertas personalizadas](/help/search-social-commerce/common-tasks/alerts-manage.md)

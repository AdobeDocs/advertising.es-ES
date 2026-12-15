---
title: Información general sobre el lanzamiento y la administración de portafolios
description: Conozca la configuración inicial y las tareas de administración continuas para lanzar y optimizar portafolios.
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
source-git-commit: 18a22fe3c29c3c318a18956dab68dd26514cf0e8
workflow-type: tm+mt
source-wordcount: '786'
ht-degree: 0%
---
# Información general sobre el lanzamiento y la administración de portafolios

Adobe Advertising trabaja con cada anunciante para configurar los datos necesarios para lanzar nuevos portafolios. Después del lanzamiento, el equipo de cuenta de Adobe, el equipo de la agencia o el anunciante supervisan los portafolios y ajustan sus componentes y configuraciones según sea necesario para cumplir los objetivos del anunciante. La responsabilidad de estas tareas depende de service level agreement.

El lanzamiento de una cartera implica cambiar su estado a optimizado para que Search, Social y Commerce empiecen a optimizarlo. Las acciones realizadas dependen del tipo de portafolio y de las estrategias de oferta de la campaña; consulte &quot;[Acerca de los portafolios](portfolio-about.md#optimization-by-bid-strategy)&quot;.

Use el [flujo de trabajo del ciclo de vida del portafolio](#portfolio-workflow) para la configuración inicial y la administración continua. Para obtener instrucciones específicas para portafolios con optimización de nivel de campaña y de grupo de anuncios, consulte [consideraciones de optimización](#campaign-ad-group-optimization).

## Flujo de trabajo de ciclo vital Portfolio {#portfolio-workflow}

### Configuración e inicio iniciales {#initial-setup}

Una vez que los datos de la campaña estén disponibles en Adobe Advertising, utilice el siguiente flujo de trabajo. Los temas vinculados proporcionan instrucciones y requisitos detallados.

1. Cree un objetivo empresarial a menos que utilice uno existente. Consulte &quot;[Crear un objetivo](/help/search-social-commerce/goals/objectives/objective-create.md)&quot;.

1. Cree el portafolio, asigne su objetivo y campañas, y configure sus ajustes. Consulte &quot;[Crear un portafolio](portfolio-create.md)&quot; y &quot;[Configuración de Portfolio](portfolio-settings.md)&quot;.

   Para portafolios con optimización a nivel de campaña y de grupo de anuncios, revise también &quot;[Acerca de los portafolios](portfolio-about.md#conversion-data)&quot; para conocer los requisitos de datos de conversión y las [consideraciones sobre el inicio](#launch-considerations) que se indican a continuación.

1. (Opcional; unidades de oferta aptas en portafolios de nivel de palabra clave heredados) Configure restricciones de oferta. Consulte &quot;[Administrar restricciones](/help/search-social-commerce/goals/constraints-manage.md)&quot;.

1. Recopile datos de clics e ingresos y establezca una línea de base de rendimiento antes de la optimización. Consulte &quot;[Establecer una línea de base para el rendimiento del portafolio](portfolio-establish-baseline.md)&quot;.

1. Ajuste la configuración del portafolio si el análisis de línea de base indica que son necesarios cambios. Consulte &quot;[Editar un portafolio](portfolio-edit.md)&quot;.

1. Revise los requisitos de lanzamiento y cambie el estado del portafolio activo a **[!UICONTROL Optimized]**. Consulte &quot;[Cambiar el estado de un portafolio](portfolio-change-status.md)&quot;.

### Gestión continua {#ongoing-management}

Después del lanzamiento, siga evaluando los resultados y ajustando el portafolio según sea necesario:

* Monitorice los problemas de rendimiento diariamente mediante alertas personalizadas. Revise el rendimiento del portafolio, las entidades de campaña incluidas y los informes para evaluar las tendencias.

* Revise el rendimiento predicho y las simulaciones al menos semanalmente, e investigue las diferencias significativas entre el rendimiento real y el predicho.

* Ajustar el presupuesto de la cartera, el objetivo, los parámetros de modelado y las unidades de oferta incluidas cuando cambian los objetivos comerciales o las condiciones del mercado.

* Para portafolios de nivel de palabra clave heredados aptos, revise y ajuste las restricciones de oferta según sea necesario.

* (Opcional) Utilice grupos de portafolios para ver datos de rendimiento combinados. Los grupos afectan únicamente a la creación de informes, no a la optimización. Consulte &quot;[Administrar grupos de portafolios](portfolio-group-manage.md)&quot;.

Para supervisar la cadencia, los informes y las instrucciones para realizar estos cambios, consulte &quot;[Supervisión y administración del rendimiento del portafolio](portfolio-monitor-manage-performance.md)&quot;.

#### Cambie el estado del portafolio según sea necesario {#manage-status}

Cambie el estado del portafolio para pausar o reanudar el modelado y la optimización, o elimine un portafolio inactivo cuando ya no sea necesario.

Para obtener instrucciones, consulte &quot;[Cambiar el estado de un portafolio](portfolio-change-status.md)&quot;. Para ver las definiciones de estado completas, consulte &quot;[Acerca de los portafolios](portfolio-about.md#portfolio-status)&quot;.

#### Comprender cuándo se aplican los cambios {#execution-timing}

Para los tiempos de ejecución de ofertas, ajustes de ofertas y presupuestos de campañas, consulte &quot;[Ciclos de ofertas automatizados para portafolios](portfolio-automated-bid-cycles.md)&quot;.

## Consideraciones para portafolios con optimización de nivel de campaña y de grupo de publicidad {#campaign-ad-group-optimization}

Las siguientes consideraciones sobre el inicio y la prueba complementan la [configuración e inicio iniciales](#initial-setup) y el flujo de trabajo de [administración continua](#ongoing-management) para portafolios con optimización a nivel de campaña y de grupo de anuncios. Para obtener instrucciones sobre cuándo usar estos niveles de optimización, consulte &quot;[Acerca de los portafolios](portfolio-about.md#when-to-use)&quot;.

### Consideraciones de Launch {#launch-considerations}

Inicialmente, utilice una estrategia de gasto diaria con un objetivo de gasto basado en el gasto real reciente y un multiplicador del presupuesto de campaña de 1,5-2,0. Un multiplicador no es un límite de gasto difícil; use un valor más bajo si el mercado es volátil o el presupuesto no es flexible. Consulte &quot;[Acerca de los portafolios](portfolio-about.md#campaign-budgets)&quot; para ver cómo se calculan los límites presupuestarios de la campaña.

Dentro de la red de publicidad, deshabilite los presupuestos compartidos y las estrategias de oferta compartida para las campañas asignadas al portafolio.

Antes de habilitar la optimización, siga &quot;[Establecer una línea de base para el rendimiento del portafolio](portfolio-establish-baseline.md)&quot;.

### Optimización de pruebas {#testing}

Utilice una comparación previa y posterior a la prueba para distinguir el efecto de un cambio de estrategia de oferta del efecto de la optimización del portafolio.

#### [!DNL Google Ads] {#testing-google}

1. Pruebe a cambiar la estrategia de oferta de la campaña de CPC a oferta inteligente fuera de las carteras.

1. Compare campañas de oferta inteligente fuera de portafolios con campañas en portafolios con optimización de nivel de campaña o de grupo de anuncios.

>[!IMPORTANT]
>
>No utilice una configuración de prueba en la que las campañas de control y experimento compartan un presupuesto o al cambiar el presupuesto de una campaña se modifiquen ambos presupuestos. Search, Social y Commerce necesitan administrar los presupuestos de campaña de forma independiente para probar la optimización del portafolio.

#### [!DNL Microsoft Advertising] {#testing-microsoft}

Al probar la carga de objetivos, compare el rendimiento antes y después de que las campañas empiecen a optimizarse para las métricas de objetivos cargadas. Mida los cambios en el retorno de la inversión y la tasa de conversión de esas métricas en la red publicitaria.

Evite los períodos estacionales, los grandes cambios de presupuesto y los cambios no relacionados con la prueba, de modo que la comparación aísle el efecto del uso de las métricas cargadas.

Para configurar la carga objetiva, consulte &quot;[Habilitar la carga de objetivos en las redes de anuncios](/help/search-social-commerce/goals/objectives/objective-upload-to-networks.md)&quot;.

>[!MORELIKETHIS]
>
>* [Acerca de los portafolios](portfolio-about.md)
>* [Crear un portafolio](portfolio-create.md)
>* [Establecer una línea de base para el rendimiento del portafolio](portfolio-establish-baseline.md)
>* [Editar un portafolio](portfolio-edit.md)
>* [Cambiar el estado de un portafolio](portfolio-change-status.md)
>* [Supervisión y administración del rendimiento del portafolio](portfolio-monitor-manage-performance.md)
>* [Ciclos de oferta automatizados para portafolios](portfolio-automated-bid-cycles.md)

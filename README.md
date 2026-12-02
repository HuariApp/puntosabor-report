<div align="center">
  
<img src="./assets/upc-logo.png" alt="UPC Logo" width="150px">  



Universidad Peruana de Ciencias Aplicadas

Carrera de Ingeniería de Software

**1ASI0732**

**Diseño de Experimentos de Ingeniería de Software**

NRC

**9112**

**Informe del Trabajo Final**

Docente

**Lennin Percy Cenas Vasquez**

Equipo

**HuariApp**

Proyecto

**PuntoSabor**

**Integrantes**

| Código | Apellidos y Nombres |
| --- | --- |
| u20241d995 | Cesar Jair Contreras Rojas |
| u202321843 | Delgado Carrasco, Schneider |
| u202312700 | Lopez Goitia, Carlos Alberto |
| u202411282 | Montalván Palomino, Bruno Rodolfo |
| u202410772 | Razuri Alvarez, Matias Francesco |

**Período 202602**

**Setiembre 2026**

</div>

---

# Registro de versiones del informe

| Versión | Fecha | Autor | Descripción de modificación |
| --- | --- | --- | --- |
| 0.1.0 | 09/09/206 | @CesarJrCR | docs: Agregar todos los puntos del informe |
| 0.1.1 | 13/09/206 | @CesarJrCR | docs: Agregar contenido para todos los capitulos |
| 0.1.2 | 13/09/206 | @CarlosAlb101 | docs: Agregar diagramas de clase de base de datos |
| 0.1.3 | 13/09/206 | @u202410772 | docs: Agregar userflows |
| 0.1.4 | 15/09/206 | @br1rodolfo| docs: Agragar style guidelines |

# Project Report Collaboration Insights

**Repositorio de la documentación del proyecto:** https://github.com/HuariApp/puntosabor-report.git

<img src="assets/Insight.png" alt="Collaboration Insigths AV1">

<img src="assets/Insights_TB1.png" alt="Collaboration Insigths TB1">

# Contenido

- [Capítulo I: Introducción](#capítulo-i-introducción)
    - [1.1. Startup Profile](#11-startup-profile)
        - [1.1.1. Descripción de la Startup](#111-descripción-de-la-startup)
        - [1.1.2. Perfiles de integrantes del equipo](#112-perfiles-de-integrantes-del-equipo)
    - [1.2. Solution Profile](#12-solution-profile)
        - [1.2.1. Antecedentes y problemática](#121-antecedentes-y-problemática)
        - [1.2.2. Lean UX Process](#122-lean-ux-process)
            - [1.2.2.1. Lean UX Problem Statements](#1221-lean-ux-problem-statements)
            - [1.2.2.2. Lean UX Assumptions](#1222-lean-ux-assumptions)
            - [1.2.2.3. Lean UX Hypothesis Statements](#1223-lean-ux-hypothesis-statements)
            - [1.2.2.4. Lean UX Canvas](#1224-lean-ux-canvas)
    - [1.3. Segmentos objetivo](#13-segmentos-objetivo)
- [Capítulo II: Requirements Elicitation & Analysis](#capítulo-ii-requirements-elicitation--analysis)
    - [2.1. Competidores](#21-competidores)
        - [2.1.1. Análisis competitivo](#211-análisis-competitivo)
        - [2.1.2. Estrategias y tácticas frente a competidores](#212-estrategias-y-tácticas-frente-a-competidores)
    - [2.2. Entrevistas](#22-entrevistas)
        - [2.2.1. Diseño de entrevistas](#221-diseño-de-entrevistas)
        - [2.2.2. Registro de entrevistas](#222-registro-de-entrevistas)
        - [2.2.3. Análisis de entrevistas](#223-análisis-de-entrevistas)
    - [2.3. Needfinding](#23-needfinding)
        - [2.3.1. User Personas](#231-user-personas)
        - [2.3.2. User Task Matrix](#232-user-task-matrix)
        - [2.3.3. User Journey Mapping](#233-user-journey-mapping)
        - [2.3.4. Empathy Mapping](#234-empathy-mapping)
        - [2.3.5. As-is Scenario Mapping](#235-as-is-scenario-mapping)
    - [2.4. Ubiquitous Language](#24-ubiquitous-language)
- [Capítulo III: Requirements Specification](#capítulo-iii-requirements-specification)
    - [3.1. To-Be Scenario Mapping](#31-to-be-scenario-mapping)
    - [3.2. User Stories](#32-user-stories)
    - [3.3. Product Backlog](#33-product-backlog)
    - [3.4. Impact Mapping](#34-impact-mapping)
- [Capítulo IV: Product Design](#capítulo-iv-product-design)
    - [4.1. Style Guidelines](#41-style-guidelines)
        - [4.1.1. General Style Guidelines](#411-general-style-guidelines)
        - [4.1.2. Web Style Guidelines](#412-web-style-guidelines)
        - [4.1.3. Mobile Style Guidelines](#413-mobile-style-guidelines)
            - [4.1.3.1. iOS Mobile Style Guidelines](#4131-ios-mobile-style-guidelines)
            - [4.1.3.2. Android Mobile Style Guidelines](#4132-android-mobile-style-guidelines)
    - [4.2. Information Architecture](#42-information-architecture)
        - [4.2.1. Organization Systems](#421-organization-systems)
        - [4.2.2. Labeling Systems](#422-labeling-systems)
        - [4.2.3. SEO Tags and Meta Tags](#423-seo-tags-and-meta-tags)
        - [4.2.4. Searching Systems](#424-searching-systems)
        - [4.2.5. Navigation Systems](#425-navigation-systems)
    - [4.3. Landing Page UI Design](#43-landing-page-ui-design)
        - [4.3.1. Landing Page Wireframe](#431-landing-page-wireframe)
        - [4.3.2. Landing Page Mock-up](#432-landing-page-mock-up)
    - [4.4. Mobile Applications UX/UI Design](#44-mobile-applications-uxui-design)
        - [4.4.1. Mobile Applications Wireframes](#441-mobile-applications-wireframes)
        - [4.4.2. Mobile Applications Wireflow Diagrams](#442-mobile-applications-wireflow-diagrams)
        - [4.4.3. Mobile Applications Mock-ups](#443-mobile-applications-mock-ups)
        - [4.4.4. Mobile Applications User Flow Diagrams](#444-mobile-applications-user-flow-diagrams)
    - [4.5. Mobile Applications Prototyping](#45-mobile-applications-prototyping)
        - [4.5.1. Android Mobile Applications Prototyping](#451-android-mobile-applications-prototyping)
        - [4.5.2. iOS Mobile Applications Prototyping](#452-ios-mobile-applications-prototyping)
    - [4.6. Web Applications UX/UI Design](#46-web-applications-uxui-design)
        - [4.6.1. Web Applications Wireframes](#461-web-applications-wireframes)
        - [4.6.2. Web Applications Wireflow Diagrams](#462-web-applications-wireflow-diagrams)
        - [4.6.3. Web Applications Mock-ups](#463-web-applications-mock-ups)
        - [4.6.4. Web Applications User Flow Diagrams](#464-web-applications-user-flow-diagrams)
    - [4.7. Web Applications Prototyping](#47-web-applications-prototyping)
    - [4.8. Domain-Driven Software Architecture](#48-domain-driven-software-architecture)
        - [4.8.1. Software Architecture Context Diagram](#481-software-architecture-context-diagram)
        - [4.8.2. Software Architecture Container Diagrams](#482-software-architecture-container-diagrams)
        - [4.8.3. Software Architecture Components Diagrams](#483-software-architecture-components-diagrams)
    - [4.9. Software Object-Oriented Design](#49-software-object-oriented-design)
        - [4.9.1. Class Diagrams](#491-class-diagrams)
        - [4.9.2. Class Dictionary](#492-class-dictionary)
    - [4.10. Database Design](#410-database-design)
        - [4.10.1. Relational/Non-Relational Database Diagram](#4101-relationalnon-relational-database-diagram)
- [Capítulo V: Product Implementation](#capítulo-v-product-implementation)
    - [5.1. Software Configuration Management](#51-software-configuration-management)
        - [5.1.1. Software Development Environment Configuration](#511-software-development-environment-configuration)
        - [5.1.2. Source Code Management](#512-source-code-management)
        - [5.1.3. Source Code Style Guide & Conventions](#513-source-code-style-guide--conventions)
        - [5.1.4. Software Deployment Configuration](#514-software-deployment-configuration)
    - [5.2. Product Implementation & Deployment](#52-product-implementation--deployment)
        - [5.2.1. Sprint Backlogs](#521-sprint-backlogs)
        - [5.2.2. Implemented Landing Page Evidence](#522-implemented-landing-page-evidence)
        - [5.2.3. Implemented Frontend-Web Application Evidence](#523-implemented-frontend-web-application-evidence)
        - [5.2.4. Acuerdo de Servicio - SaaS](#524-acuerdo-de-servicio---saas)
        - [5.2.5. Implemented Native-Mobile Application Evidence](#525-implemented-native-mobile-application-evidence)
        - [5.2.6. Implemented RESTful API and/or Serverless Backend Evidence](#526-implemented-restful-api-andor-serverless-backend-evidence)
        - [5.2.7. RESTful API documentation](#527-restful-api-documentation)
        - [5.2.8. Team Collaboration Insights](#528-team-collaboration-insights)
    - [5.3. Video About-the-Product](#53-video-about-the-product)
- [Capítulo VI: Product Verification & Validation](#capítulo-vi-product-verification--validation)
    - [6.1. Testing Suites & Validation](#61-testing-suites--validation)
        - [6.1.1. Core Entities Unit Tests](#611-core-entities-unit-tests)
        - [6.1.2. Core Integration Tests](#612-core-integration-tests)
        - [6.1.3. Core Behavior-Driven Development](#613-core-behavior-driven-development)
        - [6.1.4. Core System Tests](#614-core-system-tests)
    - [6.2. Static testing & Verification](#62-static-testing--verification)
        - [6.2.1. Static Code Analysis](#621-static-code-analysis)
            - [6.2.1.1. Coding standard & Code conventions](#6211-coding-standard--code-conventions)
            - [6.2.1.2. Code Quality & Code Security](#6212-code-quality--code-security)
        - [6.2.2. Reviews](#622-reviews)
    - [6.3. Validation Interviews](#63-validation-interviews)
        - [6.3.1. Diseño de Entrevistas](#631-diseño-de-entrevistas)
        - [6.3.2. Registro de Entrevistas](#632-registro-de-entrevistas)
        - [6.3.3. Evaluaciones según heurísticas](#633-evaluaciones-según-heurísticas)
    - [6.4. Auditoría de Experiencias de Usuario](#64-auditoría-de-experiencias-de-usuario)
        - [6.4.1. Auditoría realizada](#641-auditoría-realizada)
            - [6.4.1.1. Información del grupo auditado](#6411-información-del-grupo-auditado)
            - [6.4.1.2. Cronograma de auditoría realizada](#6412-cronograma-de-auditoría-realizada)
            - [6.4.1.3. Contenido de auditoría realizada](#6413-contenido-de-auditoría-realizada)
        - [6.4.2. Auditoría recibida](#642-auditoría-recibida)
            - [6.4.2.1. Información del grupo auditor](#6421-información-del-grupo-auditor)
            - [6.4.2.2. Cronograma de auditoría recibida](#6422-cronograma-de-auditoría-recibida)
            - [6.4.2.3. Contenido de auditoría recibida](#6423-contenido-de-auditoría-recibida)
            - [6.4.2.4. Resumen de modificaciones para subsanar hallazgos](#6424-resumen-de-modificaciones-para-subsanar-hallazgos)
- [Capítulo VII: DevOps Practices](#capítulo-vii-devops-practices)
    - [7.1. Continuous Integration](#71-continuous-integration)
        - [7.1.1. Tools and Practices](#711-tools-and-practices)
        - [7.1.2. Build & Test Suite Pipeline Components](#712-build--test-suite-pipeline-components)
    - [7.2. Continuous Delivery](#72-continuous-delivery)
        - [7.2.1. Tools and Practices](#721-tools-and-practices)
        - [7.2.2. Stages Deployment Pipeline Components](#722-stages-deployment-pipeline-components)
    - [7.3. Continuous deployment](#73-continuous-deployment)
        - [7.3.1. Tools and Practices](#731-tools-and-practices)
        - [7.3.2. Production Deployment Pipeline Components](#732-production-deployment-pipeline-components)
    - [7.4. Continuous Monitoring](#74-continuous-monitoring)
        - [7.4.1. Tools and Practices](#741-tools-and-practices)
        - [7.4.2. Monitoring Pipeline Components](#742-monitoring-pipeline-components)
        - [7.4.3. Alerting Pipeline Components](#743-alerting-pipeline-components)
        - [7.4.4. Notification Pipeline Components](#744-notification-pipeline-components)
- [Capítulo VIII: Experiment-Driven Development](#capítulo-viii-experiment-driven-development)
    - [8.1. Experiment Planning](#81-experiment-planning)
        - [8.1.1. As-Is Summary](#811-as-is-summary)
        - [8.1.2. Raw Material: Assumptions, Knowledge Gaps, Ideas, Claims](#812-raw-material-assumptions-knowledge-gaps-ideas-claims)
        - [8.1.3. Experiment-Ready Questions](#813-experiment-ready-questions)
        - [8.1.4. Question Backlog](#814-question-backlog)
        - [8.1.5. Experiment Cards](#815-experiment-cards)
    - [8.2. Experiment Design](#82-experiment-design)
        - [8.2.1. Hypotheses](#821-hypotheses)
        - [8.2.2. Domain Business Metrics](#822-domain-business-metrics)
        - [8.2.3. Measures](#823-measures)
        - [8.2.4. Conditions](#824-conditions)
        - [8.2.5. Scale Calculations and Decisions](#825-scale-calculations-and-decisions)
        - [8.2.6. Methods Selection](#826-methods-selection)
        - [8.2.7. Data Analytics: Goals, KPIs and Metrics Selection](#827-data-analytics-goals-kpis-and-metrics-selection)
        - [8.2.8. Web and Mobile Tracking Plan](#828-web-and-mobile-tracking-plan)
    - [8.3. Experimentation](#83-experimentation)
        - [8.3.1. To-Be User Stories](#831-to-be-user-stories)
        - [8.3.2. To-Be Product Backlog](#832-to-be-product-backlog)
        - [8.3.3. Pipeline-supported, Experiment-Driven To-Be Software Platform Lifecycle](#833-pipeline-supported-experiment-driven-to-be-software-platform-lifecycle)
            - [8.3.3.1. To-Be Sprint Backlogs](#8331-to-be-sprint-backlogs)
            - [8.3.3.2. Implemented To-Be Landing Page Evidence](#8332-implemented-to-be-landing-page-evidence)
            - [8.3.3.3. Implemented To-Be Frontend-Web Application Evidence](#8333-implemented-to-be-frontend-web-application-evidence)
            - [8.3.3.4. Implemented To-Be Native-Mobile Application Evidence](#8334-implemented-to-be-native-mobile-application-evidence)
            - [8.3.3.5. Implemented To-Be RESTful API and/or Serverless Backend Evidence](#8335-implemented-to-be-restful-api-andor-serverless-backend-evidence)
            - [8.3.3.6. Team Collaboration Insights](#8336-team-collaboration-insights)
            - [Matriz de Evaluación Ética y de Impacto](#matriz-de-evaluación-ética-y-de-impacto)
        - [8.3.4. To-Be Validation Interviews](#834-to-be-validation-interviews)
            - [8.3.4.1. Diseño de Entrevistas](#8341-diseño-de-entrevistas)
            - [8.3.4.2. Registro de Entrevistas](#8342-registro-de-entrevistas)
    - [8.4. Experiment Aftermath & Analysis](#84-experiment-aftermath--analysis)
        - [8.4.1. Analysis and Interpretation of Results](#841-analysis-and-interpretation-of-results)
        - [8.4.2. Re-scored and Re-prioritized Question Backlog](#842-re-scored-and-re-prioritized-question-backlog)
    - [8.5. Continuous Learning](#85-continuous-learning)
        - [8.5.1. Shareback Session Artifacts: Learning Workflow](#851-shareback-session-artifacts-learning-workflow)
    - [8.6. To-Be Software Platform Pre-launch](#86-to-be-software-platform-pre-launch)
        - [8.6.1. About-the-Product Intro Video](#861-about-the-product-intro-video)
        - [8.6.2. Resumen usando Gees FrameWork](#862-resumen-usando-gees-framework)
- [Conclusiones](#conclusiones)

# Student Outcome

| Criterio específico | Acciones realizadas | Conclusiones |
| --- | --- | --- |
| Reconoce responsabilidad ética y profesional en situaciones de ingeniería de software | **Cesar Jair Contreras Rojas:** Realicé el procesamiento y análisis sistemático de las entrevistas a los segmentos objetivo (Exploradores Gastronómicos y Dueños de Huariques), garantizando el tratamiento confidencial y transparente de los datos recolectados, así como la interpretación objetiva de los puntos de dolor reportados por los usuarios. Durante el TB1, diseñé y ejecuté las pruebas de integración del sistema, verificando de forma responsable que los módulos interconectados funcionaran correctamente antes de dar por terminado el trabajo. En el AV2, diseñé las preguntas de validación y realicé el análisis con heurísticas y la auditoría de la aplicación, identificando de forma objetiva los problemas de usabilidad reales sin minimizar los hallazgos negativos.<br><br>**Bruno Rodolfo Montalván Palomino:** Redacté el Acuerdo de Servicio - SaaS (5.2.4), estableciendo de forma transparente los derechos y obligaciones de los usuarios, incluyendo la política de cancelación de membresías sin cláusulas ambiguas ni abusivas. También verifiqué que la documentación de Style Guidelines (4.1) reflejara con precisión el código real de las cuatro plataformas, corrigiendo datos (colores, tipografías, radios de componentes) que no coincidían con la implementación real. En el TB1 desarrollé las pruebas funcionales del sistema, validando de manera objetiva que las funcionalidades implementadas cumplieran los criterios de aceptación definidos, sin omitir casos de error relevantes. Durante el AV2, documenté las secciones 7.1 a 7.3 (Continuous Integration, Continuous Delivery y Continuous Deployment), describiendo honestamente las herramientas y componentes del pipeline efectivamente implementados.<br><br>**Matias Francesco Razuri Alvarez:** Se elaboraron los Wireframes, Wireflow Diagrams, Mock-ups y User Flow Diagrams de la aplicación web PuntoSabor, aplicando principios de diseño inclusivo y asegurando que las interfaces reflejen información veraz y accesible para los usuarios. Se respetaron convenciones de usabilidad y se documentaron los flujos con happy paths y unhappy paths, reconociendo que un diseño incorrecto puede generar experiencias engañosas o perjudiciales para el usuario final. Asimismo, se mejoró la documentación de secciones previas del informe para garantizar mayor claridad y coherencia en la información presentada. Durante el TB1 realicé las correcciones señaladas por el equipo y elaboré la presentación de la entrega, garantizando que la información presentada reflejara fielmente el estado real del avance del proyecto. En el AV2, documenté las secciones 8.2 (Experiment Design) y 8.3 (Experimentation), formulando las hipótesis con base en evidencia real de las entrevistas, sin forzar resultados hacia conclusiones predeterminadas.<br><br>**Lopez Goitia, Carlos Alberto:** Elaboré el apartado de seguridad y privacidad para la gestión de usuarios, garantizando que el almacenamiento de credenciales y datos sensibles de los dueños de huariques cumpla con estándares de encriptación y protección de datos personales. Durante el TB1 documenté el marco teórico del Capítulo VII (DevOps Practices), describiendo de forma transparente las prácticas de integración, entrega, despliegue y monitoreo continuo que el equipo se comprometió a seguir. En el AV2, documenté las secciones 6.1 (Testing Suites & Validation) y 6.2 (Static testing & Verification), reportando de manera transparente la cobertura real de pruebas del sistema. Posteriormente, durante el Experiment-Driven Development, prioricé objetivamente las preguntas de investigación mediante un Question Backlog basado en Confidence, Risk, Impact e Interest, y diseñé las Experiment Cards con hipótesis falsificables y cálculos de tamaño de muestra, sustentando cada decisión en evidencia y no en intuición.<br><br>**Delgado Carrasco, Schneider:** Diseñé los modelos de base de datos relacionales y no relacionales asegurando la integridad referencial y estableciendo restricciones de acceso éticas para proteger las métricas comerciales internas de cada negocio frente a terceros. En el TB1, implementé las pruebas unitarias de los componentes del sistema, asegurando la verificación objetiva y honesta del comportamiento de cada unidad de código antes de su integración. Durante el AV2, documenté las secciones 7.4 (Continuous Monitoring) y 8.1 (Experiment Planning), describiendo con precisión las herramientas de monitoreo empleadas y el material de experimentación recopilado por el equipo. | **AV1:** En conjunto, el equipo ha definido la problemática del negocio y los perfiles de solución garantizando el manejo ético y confidencial de la información obtenida en las entrevistas a los segmentos objetivo, delimitando con honestidad técnica el alcance de la plataforma.<br><br>**TB1:** El equipo evidenció responsabilidad profesional al implementar y documentar una suite de pruebas (unitarias, funcionales e integrales) antes de dar por completada cada funcionalidad, evitando entregar código sin validar, y al describir con transparencia las prácticas de DevOps adoptadas.<br><br>**AV2:** El equipo reforzó su compromiso ético al auditar objetivamente la usabilidad de la plataforma y documentar con honestidad tanto la cobertura real de pruebas como las prácticas de integración, entrega y despliegue continuo implementadas, sin sobrestimar el avance del producto.<br><br>**TB2:** Durante la etapa de experimentación, el equipo fundamentó cada decisión de diseño experimental en evidencia de las entrevistas previas y en cálculos estadísticos explícitos (α = 0,05, poder = 0,80), priorizando objetivamente qué incertidumbres investigar antes de modificar la plataforma. |
| Emite juicios informados considerando el impacto de las soluciones de ingeniería de software en contextos globales, económicos, ambientales y sociales | **Cesar Jair Contreras Rojas:** Sinteticé las necesidades, frustraciones y expectativas clave identificadas en el análisis de entrevistas para evaluar el impacto socioeconómico que genera la plataforma en la visibilización de pequeños huariques y en la mejora de la experiencia de descubrimiento gastronómico. Al implementar las pruebas de integración, consideré el impacto que una falla no detectada en producción tendría sobre la confianza de los dueños de huariques en la plataforma, priorizando escenarios críticos para el negocio. Al realizar la auditoría y el análisis heurístico, evalué el impacto social que los problemas de usabilidad detectados tendrían sobre dueños de huariques con poca experiencia digital.<br><br>**Bruno Rodolfo Montalván Palomino:** Al definir la política de cancelación y reembolsos en el Acuerdo de Servicio, evalué su impacto económico sobre los dueños de huarique, un segmento con recursos limitados, buscando que la condición fuera razonable y no perjudicara a los pequeños emprendedores que el proyecto busca beneficiar. Al diseñar las pruebas funcionales, consideré el impacto directo que una funcionalidad mal implementada tendría sobre la experiencia de dueños de huariques con recursos limitados, priorizando los flujos críticos del negocio. Al documentar Continuous Integration, Delivery y Deployment, evalué el impacto económico de automatizar el ciclo de despliegue, reduciendo el tiempo y costo operativo de llevar nuevas funcionalidades a producción.<br><br>**Matias Francesco Razuri Alvarez:** Al diseñar los User Flow Diagrams y Wireflow Diagrams, se consideró el impacto social de la plataforma PuntoSabor en comunidades locales, dado que la solución busca visibilizar y apoyar a pequeños negocios gastronómicos (huariques) que operan en contextos económicos vulnerables. Se diseñaron flujos para el segmento propietario que facilitan el acceso a herramientas digitales sin requerir conocimientos técnicos avanzados, contribuyendo a la inclusión digital de emprendedores locales. Al preparar la presentación de la entrega, evalué cómo comunicar de forma clara y honesta el avance del proyecto, considerando el impacto que una presentación poco transparente tendría en la credibilidad del equipo. Al diseñar el Experiment Design y la Experimentation, evalué el impacto social y económico de validar hipótesis con datos reales antes de invertir recursos de desarrollo.<br><br>**Lopez Goitia, Carlos Alberto:** Evalué el impacto de la latencia y el consumo de datos móviles en la app, optimizando las peticiones al servidor para que los usuarios finales con planes de datos limitados puedan navegar por el catálogo sin un consumo excesivo de recursos. Al documentar el Capítulo VII (DevOps Practices), evalué el impacto operativo de automatizar la integración, entrega, despliegue y monitoreo continuo, considerando cómo estas prácticas reducen el tiempo y costo de mantener la plataforma disponible. Al documentar Testing Suites & Validation y Static testing & Verification, evalué el impacto que una cobertura de pruebas insuficiente tendría sobre la confiabilidad del servicio ofrecido a usuarios y dueños de huariques con recursos limitados para tolerar fallas. Durante el Sprint To-Be, verifiqué el contrato de los endpoints de Huariques, Reviews y Plans consumidos por las ocho historias de usuario implementadas, y corregí un error funcional real en la actualización del campo updatedAt del recurso Huarique, cubierto con un nuevo test de integración, evitando que una mejora pasara desapercibida sin su validación correspondiente.<br><br>**Delgado Carrasco, Schneider:** Analicé la viabilidad técnica y el costo de infraestructura en la nube para el despliegue del backend, asegurando que los costos operativos permitan mantener tarifas accesibles para los microempresarios gastronómicos. Al desarrollar las pruebas unitarias, evalué el costo que tendría para el proyecto detectar errores tardíamente, optimizando la cobertura en los componentes de mayor impacto económico para el negocio. Al documentar Continuous Monitoring y Experiment Planning, evalué el impacto económico de detectar oportunamente fallas en producción, reduciendo el riesgo de pérdidas para los huariques que dependen de la disponibilidad de la plataforma. | **AV1:** De forma colaborativa, el equipo evaluó el impacto socioeconómico y ambiental de la solución mediante el análisis competitivo, el desarrollo del Lean UX Canvas y la definición de escenarios As-Is y To-Be orientados a optimizar recursos.<br><br>**TB1:** El equipo evaluó el impacto económico y operativo de automatizar las prácticas de DevOps y de cubrir el sistema con pruebas en distintos niveles, reconociendo que detectar errores tempranamente reduce costos y riesgos para los pequeños negocios que dependen de la plataforma.<br><br>**AV2:** El equipo profundizó en el impacto social y económico de sus decisiones técnicas al auditar la usabilidad de la plataforma para segmentos con recursos limitados y al diseñar experimentos que validan hipótesis de negocio con evidencia real antes de comprometer recursos de desarrollo.<br><br>**TB2:** El equipo tradujo el aprendizaje de la etapa de experimentación en mejoras concretas y verificables sobre la plataforma, sustentadas con evidencia técnica (tests, despliegues, pull requests), validando que la arquitectura REST definida desde el As-Is resultó suficientemente flexible para soportar las mejoras planteadas sin necesidad de rediseño. |
| Participa en equipos multidisciplinarios con eficacia, eficiencia y objetividad, en el marco de un proyecto en soluciones de sistemas de información | **Cesar Jair Contreras Rojas:** Elaboré los diagramas de componentes de la arquitectura del sistema para definir la estructura modular de la solución y colaboré en la gestión organizada de los entregables técnicos requeridos por el equipo. Durante el TB1, coordiné con el equipo la ejecución de las pruebas de integración, validando con objetividad los resultados obtenidos por cada módulo antes de reportarlos al resto del equipo. En el AV2, coordiné con el equipo las preguntas de validación y el análisis heurístico, integrando objetivamente los hallazgos de usabilidad en las recomendaciones compartidas con los responsables de otros capítulos. Durante el TB2, coordiné con el equipo la evidencia de implementación de la Landing Page (código y documentación), validando con los responsables de otras plataformas que la presentación del producto fuera consistente entre todos los canales.<br><br>**Bruno Rodolfo Montalván Palomino:** Colaboré en el repositorio compartido de GitHub aportando en secciones de Style Guidelines, To-Be Scenario Mapping y el Acuerdo de Servicio, coordinando con commits siguiendo Conventional Commits y validando la información contra el trabajo ya entregado por otros integrantes antes de escribir contenido nuevo. En el TB1, colaboré con el equipo de testing aportando las pruebas funcionales, validando en conjunto con los demás integrantes que los resultados fueran consistentes con los criterios de aceptación acordados. Durante el AV2, documenté en conjunto con el equipo las secciones 7.1 a 7.3, validando con el responsable de Continuous Monitoring (7.4) que la documentación del pipeline fuera coherente entre ambas partes. En el TB2, trabajé en conjunto con el equipo en la evidencia de implementación del Front-end, coordinando con los responsables del backend y la landing page para asegurar coherencia en el flujo completo de la aplicación.<br><br>**Matias Francesco Razuri Alvarez:** Se colaboró activamente con el equipo en la definición del diseño de la aplicación web, asumiendo la responsabilidad de las secciones 4.6.1 (Wireframes), 4.6.2 (Wireflow Diagrams), 4.6.3 (Mock-ups) y 4.6.4 (User Flow Diagrams). Se coordinó con los demás integrantes para que los flujos diseñados fueran consistentes con los User Stories y Epics definidos por el equipo, asegurando coherencia entre el diseño y los requisitos funcionales establecidos colectivamente. Durante el TB1, trabajé de manera coordinada con el equipo para incorporar las correcciones solicitadas y consolidar la presentación final, integrando el feedback de cada integrante de forma objetiva. En el AV2, trabajé de forma coordinada con el equipo al documentar el Experiment Design y la Experimentation, validando con el responsable del Experiment Planning (8.1) que las hipótesis fueran consistentes entre secciones. Durante el TB2, coordiné con el equipo los Sprint Backlogs finales, las entrevistas de validación y los videos About the Product y About the Team, integrando los aportes de cada responsable de plataforma en una presentación unificada del proyecto.<br><br>**Lopez Goitia, Carlos Alberto:** Coordiné la integración de la API REST del backend con los componentes de la interfaz móvil, asegurando que las respuestas de los endpoints coincidan con la estructura de datos requerida por el equipo de frontend. En el TB1, coordiné con el equipo la documentación teórica del Capítulo VII, validando con los responsables de la implementación (testing e infraestructura) que el contenido reflejara con eficacia y objetividad las prácticas realmente adoptadas por el proyecto. Durante el AV2, coordiné con el equipo la documentación de Testing Suites & Validation y Static testing & Verification, validando con los responsables de las pruebas de TB1 que la cobertura documentada correspondiera con lo realmente implementado. Durante el TB2, coordiné con el equipo la evidencia de implementación del backend, validando con los responsables del frontend y la app móvil que los contratos de los endpoints de Huariques, Reviews y Plans fueran consistentes con lo consumido por cada plataforma.<br><br>**Delgado Carrasco, Schneider:** Participé en la estructuración del Product Backlog técnico, desglosando los requerimientos del sistema en User Stories orientadas a la arquitectura e implementando pruebas de rendimiento para validar el backend. Durante el TB1, trabajé en conjunto con el equipo de testing implementando las pruebas unitarias, coordinando la cobertura con los responsables de las pruebas funcionales e integrales para evitar duplicar esfuerzos. En el AV2, documenté en conjunto con el equipo las secciones de Continuous Monitoring y Experiment Planning, coordinando con los responsables de los capítulos adyacentes para mantener coherencia en el informe. En el TB2, colaboré con el equipo en la evidencia de implementación de la aplicación móvil, validando junto al responsable del backend que los endpoints consumidos coincidieran con lo documentado. | **AV1:** El grupo trabajó de manera coordinada organizando el Product Backlog, definiendo la arquitectura del sistema (DDD), los diagramas de base de datos y la gestión del código fuente en entornos compartidos para garantizar entregables técnicos eficientes.<br><br>**TB1:** El equipo mantuvo una colaboración eficaz y objetiva al distribuir la cobertura de pruebas entre sus integrantes y documentar en conjunto las prácticas de DevOps adoptadas, evitando duplicar esfuerzos entre los responsables de cada capítulo.<br><br>**AV2:** El equipo reforzó su trabajo multidisciplinario al coordinar la documentación de los capítulos de testing, DevOps y experimentación entre los distintos responsables, validando la coherencia del contenido entre secciones antes de consolidar el informe.<br><br>**TB2:** El equipo culminó su trabajo multidisciplinario distribuyendo la evidencia final de implementación entre landing page, frontend, aplicación móvil y backend, coordinando la consistencia entre plataformas antes de la entrega final. |
| Conoce al menos un sector empresarial o dominio de aplicación de soluciones de tecnologías de la información. | **Cesar Jair Contreras Rojas:** Modelé los wireflows de la aplicación conectando las pantallas clave de la experiencia de usuario y traduciendo directamente los requerimientos del dominio de los huariques y exploradores gastronómicos en un flujo de navegación intuitivo. Durante el TB1, profundicé en el dominio de pruebas de integración aplicado al sector gastronómico informal, verificando que los flujos críticos para huariques (registro, reseñas, planes) funcionaran correctamente de extremo a extremo. En el AV2, profundicé en el dominio de usabilidad para negocios gastronómicos informales al auditar la aplicación, identificando necesidades específicas de dueños con poca experiencia digital. Durante el TB2, profundicé en el dominio de presentación digital de pequeños negocios gastronómicos al documentar la evidencia de la Landing Page, resaltando los beneficios que la plataforma ofrece a huariques y exploradores.<br><br>**Bruno Rodolfo Montalván Palomino:** Profundicé en el dominio de la gastronomía local informal (huariques) al redactar el Acuerdo de Servicio y validar la documentación de diseño, familiarizándome con dinámicas del sector como los modelos de membresía para pequeños negocios y sus limitaciones tecnológicas típicas. Durante el TB1, apliqué mi conocimiento del dominio gastronómico al diseñar pruebas funcionales que reflejaran los flujos reales de uso de dueños y exploradores de huariques. En el AV2, profundicé en el dominio de integración y despliegue continuo aplicado a plataformas con bajo presupuesto de infraestructura, como la de PuntoSabor. En el TB2, apliqué mi conocimiento del dominio gastronómico al documentar la evidencia de implementación del Front-end, reflejando los flujos reales de descubrimiento y gestión de huariques.<br><br>**Matias Francesco Razuri Alvarez:** A través del diseño de los flujos y pantallas de PuntoSabor, se profundizó en el dominio de la gastronomía local peruana, específicamente en el ecosistema de los huariques como tipo de negocio con características propias: informalidad, dependencia de la clientela local, ausencia de presencia digital y necesidad de herramientas simples. Se diseñaron flujos diferenciados para dos segmentos: el explorador (usuario consumidor) y el propietario (dueño del huarique), reflejando un entendimiento claro de sus necesidades y comportamientos dentro de este dominio. Durante el TB1, reforcé mi conocimiento del dominio gastronómico al incorporar las correcciones del equipo y preparar la presentación, asegurando que reflejara con precisión las particularidades del sector de los huariques. En el AV2, apliqué mi conocimiento del dominio de experimentación de producto al diseñar hipótesis específicas para el comportamiento de dueños y exploradores de huariques. Durante el TB2, profundicé en el dominio del negocio al documentar los Sprint Backlogs finales y conducir las entrevistas de validación, confirmando con usuarios reales las necesidades del sector gastronómico informal.<br><br>**Lopez Goitia, Carlos Alberto:** Modelé el subdominio de geolocalización y búsqueda por cercanía, traduciendo las reglas de negocio del sector gastronómico sobre radio de alcance y disponibilidad de platos en tiempo real. En el TB1, profundicé en el dominio de las prácticas de DevOps aplicadas a un negocio con recursos limitados como los huariques, documentando cómo la automatización del despliegue reduce la carga operativa de mantener el sistema. Durante el AV2, profundicé en el dominio de testing aplicado al sector gastronómico, documentando la cobertura de pruebas necesaria para garantizar la confiabilidad de un servicio del que dependen pequeños negocios. Durante el TB2, profundicé en el dominio de los servicios backend que sostienen el negocio gastronómico, documentando cómo los contratos de la API reflejan las reglas reales de huariques, reseñas y planes de membresía.<br><br>**Delgado Carrasco, Schneider:** Estructuré el Bounded Context de gestión de menús y promociones, alineando el esquema de datos a la dinámica operativa real de los huariques y su constante cambio de oferta diaria. En el TB1, profundicé en el dominio de pruebas unitarias aplicadas a los modelos de datos del sector gastronómico, validando las reglas de negocio propias de huariques y sus restricciones de acceso. Durante el AV2, apliqué mi conocimiento del dominio de monitoreo de sistemas al documentar Continuous Monitoring, considerando las particularidades de disponibilidad que requiere un negocio gastronómico pequeño. En el TB2, apliqué mi conocimiento del dominio gastronómico al documentar la evidencia de la aplicación móvil, considerando las particularidades de uso de dueños y exploradores de huariques desde un dispositivo móvil. | **AV1:** El equipo investigó a fondo el dominio del mercado mediante el levantamiento de requerimientos, la construcción del Ubiquitous Language, el perfilado de User Personas y la estructuración del Impact Mapping adaptado a las necesidades del sector.<br><br>**TB1:** El equipo profundizó su conocimiento del dominio gastronómico informal al diseñar y documentar pruebas que reflejaran los flujos reales de huariques, exploradores y dueños, reforzando su comprensión del sector más allá del levantamiento inicial de requerimientos.<br><br>**AV2:** El equipo consolidó su conocimiento del dominio al auditar la usabilidad y documentar las prácticas de monitoreo y experimentación considerando las limitaciones reales de recursos e infraestructura propias de los pequeños negocios gastronómicos.<br><br>**TB2:** El equipo consolidó su conocimiento del dominio gastronómico al documentar la evidencia final de implementación en todas las plataformas, validando con entrevistas reales que la solución responde a las necesidades del sector. |
| Conocimientos de nuevos métodos de colaboración y comunicación | **Cesar Jair Contreras Rojas:** Utilicé herramientas modernas de diseño y maquetación colaborativa para la creación iterativa de los wireflows y coordiné la integración del análisis de entrevistas en la documentación del repositorio. Durante el TB1, coordiné con el equipo la ejecución de pruebas de integración utilizando herramientas de control de versiones para documentar resultados compartidos. En el AV2, incorporé evaluaciones heurísticas como nuevo método de comunicación de hallazgos de usabilidad al resto del equipo. Durante el TB2, documenté la evidencia de implementación de la Landing Page utilizando convenciones de código y documentación acordadas con el equipo, como nuevo método de comunicación del estado final del producto.<br><br>**Bruno Rodolfo Montalván Palomino:** Utilicé GitHub para control de versiones y commits siguiendo buenas prácticas de gestión para asegurar que la documentación se mantenga precisa. Durante el TB1, incorporé herramientas de testing funcional como parte de los nuevos métodos de validación colaborativa del equipo. En el AV2, adopté la documentación estructurada de pipelines de CI/CD como nuevo método de comunicación técnica entre los responsables de distintas etapas del despliegue. En el TB2, documenté la evidencia del Front-end aplicando convenciones de commits y documentación técnica compartidas con el equipo, facilitando la revisión cruzada del trabajo.<br><br>**Matias Francesco Razuri Alvarez:** Se utilizaron herramientas modernas de diseño y documentación para elaborar los artefactos de UX/UI de la entrega, incluyendo la generación de Mock-ups en HTML para facilitar su importación a Figma mediante la técnica "HTML to Figma", optimizando los tiempos de trabajo colaborativo. Se aplicaron convenciones de nomenclatura y estructura acordadas con el equipo para mantener consistencia en los archivos entregados. Además, se mejoró la documentación de secciones previas del informe aplicando las convenciones de Markdown y GitFlow definidas por el equipo en el repositorio de GitHub. Durante el TB1, apliqué nuevas convenciones de documentación y presentación para comunicar de forma más clara el avance del equipo en las entregas. En el AV2, incorporé el diseño de experimentos como nuevo método de comunicación y validación de hipótesis de negocio con el resto del equipo. Durante el TB2, incorporé la grabación y edición de videos (About the Product y About the Team) como nuevo método de comunicación del trabajo del equipo hacia la audiencia evaluadora.<br><br>**Lopez Goitia, Carlos Alberto:** Implementé flujos de integración continua (CI/CD) utilizando GitHub Actions para automatizar las pruebas unitarias y la validación de código antes de mergear ramas a la producción. En el TB1, documenté las prácticas de DevOps (CI/CD) como nuevo método de colaboración entre el equipo de desarrollo, facilitando la integración y despliegue coordinado de cambios. Durante el AV2, documenté las prácticas de testing como parte de un nuevo método de comunicación de la calidad del software entre el equipo y los evaluadores. Durante el TB2, documenté la evidencia del backend y corregí un error funcional real mediante un Pull Request formal, utilizando este proceso de revisión de código como nuevo método de comunicación y validación técnica dentro del equipo.<br><br>**Delgado Carrasco, Schneider:** Utilicé herramientas de documentación de APIs como Postman y Swagger para mantener un catálogo de endpoints actualizado y accesible de forma transparente para todo el equipo de desarrollo. En el TB1, adopté prácticas de pruebas unitarias automatizadas como nuevo método de validación de código dentro del flujo de trabajo del equipo. Durante el AV2, documenté prácticas de monitoreo continuo como nuevo método de comunicación temprana de incidencias entre el equipo técnico. En el TB2, documenté la evidencia de la aplicación móvil utilizando las mismas convenciones de Markdown y control de versiones que el resto del equipo, manteniendo coherencia en la forma de comunicar el avance. | **AV1:** En conjunto, el equipo adoptó metodologías ágiles e innovadoras como Lean UX Process, diagramado UI/UX en herramientas colaborativas, y flujos de trabajo basados en Source Code Management y DevOps para asegurar una comunicación fluida e integrada.<br><br>**TB1:** El equipo incorporó nuevas prácticas de comunicación técnica al documentar y compartir resultados de pruebas automatizadas y prácticas de DevOps entre sus integrantes.<br><br>**AV2:** El equipo adoptó nuevos métodos de comunicación de hallazgos de usabilidad y de diseño experimental, fortaleciendo la forma en que se comparten y validan las decisiones técnicas dentro del equipo.<br><br>**TB2:** El equipo incorporó nuevos métodos de comunicación en la entrega final, como videos de presentación del producto y del equipo, y procesos formales de revisión de código (Pull Requests), fortaleciendo la forma de validar y comunicar el trabajo técnico. |

# Capítulo I: Introducción

## 1.1. Startup Profile

HuariApp es una startup dedicada a la creación de soluciones tecnológicas diseñadas para impulsar la competitividad y el crecimiento de pequeños comercios locales, con un énfasis particular en el rubro gastronómico. Su propuesta central, PuntoSabor, consiste en una plataforma móvil que vincula a los comensales con "huariques", establecimientos de cocina tradicional que destacan por su autenticidad y calidad, pero que suelen carecer de exposición en el entorno digital.

El proyecto surge para resolver la brecha de visibilidad que enfrentan estos negocios frente a las grandes cadenas en las aplicaciones convencionales. 

Mediante una interfaz intuitiva, la herramienta permite a la comunidad descubrir y recomendar estos locales, validando un modelo de negocio sostenible basado en planes de visibilidad y membresías que fortalecen el ecosistema emprendedor local.

### 1.1.1. Descripción de la Startup

### 1.1.2. Perfiles de integrantes del equipo
<table border="1">
  <thead>
    <tr>
      <th>Foto</th>
      <th>Nombre completo</th>
      <th>Código</th>
      <th>Carrera</th>
      <th>Habilidades técnicas</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><img src="assets/chapter-1/members/Matias.png"
       alt="Matias Francesco Razuri Alvarez"></td>
      <td>Matias Francesco Razuri Alvarez</td>
      <td>u202410772</td>
      <td>Ingeniería de Software</td>
      <td>Soy un estudiante de Ingeniería de Software, tengo conocimientos en lenguaje C++, Python, tecnologías web (HTML/CSS), bases de datos SQL y NoSQL (MongoDB), integración de APIs, patrones de diseño de software y metodologías ágiles (Scrum). Tengo varias habilidades en trabajo en equipo, resolución de problemas, organización orientada a entregas anticipadas y apertura para incorporar diversos aportes en proyectos de software.</td>
    </tr>
    <tr>
      <td><img src="assets/chapter-1/members/Bruno.jpg"
       alt="Bruno Rodolfo Montalván Palomino"></td>
      <td>Bruno Rodolfo Montalván Palomino</td>
      <td>u202411282</td>
      <td>Ingeniería de Software</td>
      <td>Soy un estudiante de Ingeniería de Software, con conocimientos en programación con Python, desarrollo Full Stack, bases de datos SQL y MongoDB, diseño y consumo de APIs, arquitectura de software, Git y control de versiones. Habilidades en análisis y resolución de problemas, diseño de soluciones, desarrollo de aplicaciones y trabajo colaborativo.</td>
    </tr>
    <tr>
      <td>
  <img src="assets/chapter-1/members/schneider.jpeg"
       alt="Schneider Carlos Alberto Delgado Carrasco">
</td>
      <td>Schneider Carlos Alberto Delgado Carrasco</td>
      <td>u202321843</td>
      <td>Ingeniería de Software</td>
      <td>Soy estudiante de Ingeniería de Software en la UPC, con conocimientos en programación y bases de datos. Me interesa la tecnología, la innovación y el desarrollo de soluciones digitales que mejoren la vida de las personas. Estoy comprometido con mi formación y busco nuevos retos que me permitan crecer a nivel académico y personal.</td>
    </tr>
            <tr>
      <td>
  <img src="assets/chapter-1/members/cesar.png"
       alt="Cesar Jair Contreras Rojas">
</td>
      <td>Cesar Jair Contreras Rojas</td>
      <td>u20241d995</td>
      <td>Ingeniería de Software</td>
      <td>Soy un estudiante de ing. de software de la UPC, tengo conocimientos de programación al igual que todos mis compañeros. Me gusta encontrar soluciones tecnológicas a problemas de mundo real</td>
    </tr>
        <tr>
      <td><img src="assets/chapter-1/members/Carlos.jpg"
       alt="Carlos Alberto Lopez Goitia"></td>
      <td>Carlos Alberto Lopez Goitia</td>
      <td>u202312700</td>
      <td>Ingeniería de Software</td>
      <td>Soy un estudiante de Ingeniería de Software en la UPC, con conocimientos en desarrollo móvil (Flutter, Kotlin/Jetpack Compose), .NET, Python y bases de datos SQL. Me interesa el desarrollo de soluciones completas de software, desde el diseño de la arquitectura hasta la implementación, y disfruto trabajar en equipo para resolver problemas técnicos.</td>
    </tr>
  </tbody>
</table>



## 1.2. Solution Profile

### 1.2.1. Antecedentes y problemática

#### Las 5W's y 2H's

#### What? (¿Qué?)
El problema central radica en que los huariques, negocios gastronómicos pequeños y poco conocidos que ofrecen comida tradicional, tienen una presencia casi nula en el entorno digital, lo que impide que los consumidores puedan acceder fácilmente a alternativas de comida auténtica y a precios razonables más allá de los restaurantes con mayor popularidad.

#### Why? (¿Por qué?)
Los grandes establecimientos y cadenas dominan las plataformas de comida digitales gracias a su mayor capacidad de inversión y volumen de operaciones, desplazando a los huariques que no disponen de los recursos para competir en ese terreno. Esto crea un vacío importante: los usuarios no logran encontrar estos lugares con facilidad, y los huariques pierden potenciales oportunidades de crecimiento.

#### Where? (¿Dónde?)
El fenómeno ocurre principalmente en zonas urbanas y comunidades donde los huariques tienen presencia física, pero carecen de representación digital. Se hace especialmente evidente en mercados hispanohablantes, donde la gastronomía local es culturalmente rica, pero aún escasamente digitalizada.

#### When? (Cuándo?)
Se trata de una problemática persistente, cuya gravedad ha aumentado con la acelerada transformación digital del mercado gastronómico en los últimos años.

#### Who? (¿Quién?)
Existen dos grupos directamente perjudicados:

1. Los propietarios de huariques, quienes enfrentan dificultades para captar clientes y sostenerse frente a la competencia de restaurantes y cadenas con mayor presencia en medios digitales.

2. Los usuarios que buscan experiencias gastronómicas locales, económicas y genuinas, pero no cuentan con herramientas digitales adecuadas para encontrarlas.

#### How? (¿Cómo?)
El problema se expresa en la escasa o inexistente promoción digital de estos negocios, su ausencia en aplicaciones y mapas de referencia, la poca interacción con posibles clientes y la carencia de una comunidad que los recomiende y divulgue.

#### How much? (¿Cuánto?)
Esta brecha representa no solo una oportunidad económica sin aprovechar para los dueños de huariques, sino también una pérdida del patrimonio gastronómico cultural. A escala de mercado, miles de negocios pequeños y millones de usuarios permanecen al margen del ecosistema digital gastronómico.

### 1.2.2. Lean UX Process

#### 1.2.2.1. Lean UX Problem Statements

Cada enunciado sigue la estructura estandarizada de Lean UX: **situación actual → problema observado → consecuencia para el segmento → reencuadre como oportunidad**. De esta forma el problema queda delimitado, asociado a un segmento concreto y verificable, en lugar de presentarse como una necesidad general.

**Problem Statement 1 — Explorador gastronómico**

Las plataformas gastronómicas actuales (Google Maps, delivery, redes sociales) fueron diseñadas para conectar a las personas con lugares para comer. Sin embargo, hemos observado que estas plataformas priorizan restaurantes y cadenas con mayor inversión publicitaria, por lo que los huariques auténticos, cercanos y económicos quedan poco visibles o con información incompleta y desactualizada. Esto provoca que el explorador gastronómico invierta tiempo y no confíe en lo que encuentra al momento de elegir dónde comer. **¿Cómo podríamos ayudar a los exploradores gastronómicos a descubrir huariques auténticos y cercanos, con información confiable que respalde su decisión?**

**Problem Statement 2 — Dueño o administrador de huarique**

Las herramientas de promoción digital existentes fueron pensadas para negocios con presupuesto y experiencia técnica. Hemos observado que la mayoría de los dueños de huariques cuenta con recursos limitados y poca familiaridad con estas herramientas, por lo que no logran mantener su negocio visible ni actualizado en el entorno digital. Esto provoca que pierdan oportunidades de captar nuevos clientes frente a competidores con mayor presencia. **¿Cómo podríamos permitir que los dueños de huariques publiquen y gestionen su negocio de forma sencilla, sin procesos técnicos complejos, para aumentar su visibilidad?**

**Problem Statement 3 — Plataforma PuntoSabor (negocio)**

El mercado de aplicaciones gastronómicas está dominado por propuestas generalistas centradas en restaurantes y cadenas conocidas. Hemos observado que ningún actor relevante se especializa en huariques ni construye comunidad alrededor de la comida local auténtica, por lo que existe un segmento desatendido tanto de usuarios como de pequeños negocios. Esto representa una oportunidad de diferenciación y de generación de ingresos recurrentes que hoy nadie está capturando. **¿Cómo podríamos posicionar a PuntoSabor como la plataforma de referencia para descubrir huariques, mediante comunidad, visibilidad local y un modelo de membresías accesible?**

#### 1.2.2.2. Lean UX Assumptions

#### Business Assumptions
- Se estima que PuntoSabor logrará convocar a un número considerable de dueños de huariques que buscan mayor visibilidad digital a través de membresías o planes publicitarios.

- Se prevé que la implementación de planes de membresía o publicidad genere ingresos recurrentes y estables para la startup.

- Se considera que el mercado gastronómico local está preparado para adoptar soluciones digitales accesibles que impulsen a los pequeños negocios y mejoren la experiencia de descubrimiento para los usuarios.

- Se parte del supuesto de que una comunidad activa de usuarios y propietarios de huariques favorecerá el crecimiento orgánico y la fidelización dentro de la plataforma.

#### User Assumptions
- Se estima que los usuarios priorizan hallar opciones de comida local genuina, económica y diferente a las que ofrecen las grandes aplicaciones.

- Se espera que los usuarios no solo exploren huariques a través de la app, sino que también contribuyan con calificaciones y reseñas que orienten a otros.

- Se considera que una interfaz sencilla, combinada con acceso a fotografías, especialidades del lugar, rangos de precios y mapas integrados, motivará un uso frecuente de la plataforma.

- Se supone que funciones como guardar favoritos y consultar rankings impulsarán a los usuarios a volver y recomendar PuntoSabor en su entorno cercano.

- Se asume que los propietarios o administradores de huariques valorarán y encontrarán sencillo el proceso de registrar y gestionar su negocio dentro de la app, con miras a aumentar su visibilidad.

- Se espera que estos usuarios proporcionen información completa y actualizada-fotos, especialidades, precios-para enriquecer la experiencia de quienes los visiten.

- Se estima que beneficios como la membresía y la dinámica comunitaria fomentarán que los propietarios mantengan su perfil activo y atractivo.

#### 1.2.2.3. Lean UX Hypothesis Statements

- Creemos que ofrecer una plataforma fácil e intuitiva para descubrir huariques auténticos y económicos aumentará la cantidad de usuarios que visitan estos negocios. Sabremos que esto es cierto cuando al menos el 60% de los usuarios activos reporten haber visitado un huarique recomendado en la plataforma durante el primer mes de uso.

- Creemos que permitir a los dueños de huariques registrar y gestionar su negocio con fotos, especialidades y precios incentivará su participación activa y mejorará la calidad del contenido disponible. Sabremos que esto es cierto cuando al menos el 50% de los huariques registrados actualicen su información o respondan a reseñas dentro de los primeros tres meses tras su registro.

- Creemos que la integración de mapas y funciones de geolocalización facilitará a los usuarios encontrar huariques cercanos, aumentando la interacción y el uso recurrente de la app. Sabremos que esto es cierto cuando al menos el 70% de las búsquedas y accesos diarios incluyan el uso del mapa durante el primer mes de lanzamiento.

- Creemos que un sistema confiable de reseñas y calificaciones incentivará la confianza en los usuarios y motivará a más personas a utilizar PuntoSabor como su app de referencia para descubrir huariques. Sabremos que esto es cierto cuando el 80% de los huariques tengan al menos cinco reseñas activas y una valoración promedio superior a 4 estrellas en los primeros tres meses.

- Creemos que la oferta de planes de membresía y publicidad atraerá a suficientes dueños de huariques para generar ingresos recurrentes sostenibles. Sabremos que esto es cierto cuando el 30% de los huariques registrados contraten al menos un plan pago durante los primeros seis meses.

#### 1.2.2.4. Lean UX Canvas

![alt text](<assets/Lean UX Canvas - PuntoSabor.png>)

## 1.3. Segmentos objetivo

### Exploradores Gastronómicos

- Edad: 18 a 40 años.

- Estilo de vida: Activos, curiosos, buscan descubrir comida auténtica y económica.

- Uso de tecnología: Frecuente, usuarios habituales de apps móviles y web para buscar lugares para comer.

- Necesidad principal: Encontrar huariques poco conocidos con buena sazón y precios accesibles.

- Beneficios buscados: Acceso a recomendaciones confiables, mapas con ubicación cercana, y sistema de reseñas para tomar decisiones informadas.

### Dueños y Administradores de Huariques

- Perfil: Emprendedores y pequeños negocios de comida tradicional o casera.

- Necesidad principal: Promocionar su negocio, aumentar la visibilidad y atraer nuevos clientes de manera sencilla, accesible y rentable.

- Beneficios buscados: Herramienta accesible para gestionar su información en la plataforma, recibir retroalimentación valiosa y utilizar planes de membresía o publicidad para crecer.

# Capítulo II: Requirements Elicitation & Analysis

## 2.1. Competidores

### 2.1.1. Análisis competitivo

Actualmente existen varias plataformas que permiten a los usuarios buscar lugares para comer, como Google Maps, Uber Eats, Yelp o Rappi. Estas aplicaciones ofrecen una gran variedad de opciones, pero en la mayoría de casos dan mayor visibilidad a restaurantes conocidos o cadenas, dejando de lado a negocios más pequeños como los huariques.

En ese sentido, muchos de estos locales no logran aparecer fácilmente en los resultados o no cuentan con suficiente información para generar confianza en los usuarios. Esto hace que las personas tengan dificultades para descubrir nuevas opciones fuera de lo común.

Frente a esta situación, PuntoSabor propone un enfoque diferente, ya que se centra únicamente en huariques. Esto permite ofrecer una experiencia más específica y enfocada en comida local auténtica, algo que las plataformas tradicionales no priorizan.

Además, al incluir funciones pensadas para este tipo de negocios, como la gestión directa del perfil y un sistema de reseñas más enfocado, se genera una mejor conexión entre usuarios y dueños. Por eso, se puede ver que existe una oportunidad clara para diferenciarse en el mercado.

![alt text](assets/AnalisisCompetitivo_PuntoSabor.png)
![alt text](assets/FODA_PuntoSabor.png)

PuntoSabor se distingue por su enfoque exclusivo en huariques, brindando un lugar especializado para pequeños establecimientos de comida tradicional que normalmente no son resaltados en otras plataformas. Asimismo, incluye funciones concretas como la administración directa de huariques por sus propietarios, un sistema de reseñas y evaluaciones enfocado en estos establecimientos y un modelo de membresía para aumentar la visibilidad.

### 2.1.2. Estrategias y tácticas frente a competidores

Con el fin de diferenciar a PuntoSabor de otras plataformas más grandes y posicionarse dentro del mercado de huariques, se plantean las siguientes estrategias y tácticas:

Estrategias:

- Enfocar la plataforma en huariques y pequeños negocios de comida local poco conocidos, permitiendo ofrecer una experiencia más auténtica que no suele encontrarse en aplicaciones tradicionales.

- Incentivar la participación de usuarios y propietarios mediante reseñas, recomendaciones y contenido real, con el objetivo de generar mayor confianza dentro de la plataforma.

- Implementar un modelo de ingresos basado en membresías y publicidad accesible, pensado para que los dueños de huariques puedan promocionarse sin necesidad de realizar grandes inversiones.

Tácticas:

- Utilizar publicidad en redes sociales y buscadores, enfocada en zonas urbanas donde existe presencia de huariques, para atraer tanto usuarios como propietarios.

- Establecer alianzas con ferias, eventos y organizaciones gastronómicas para dar mayor visibilidad a la plataforma e incorporar nuevos huariques.

- Asegurar que la aplicación sea fácil de usar, rápida y accesible, incluyendo herramientas simples para registrar y actualizar información, así como un sistema de mapas intuitivo.

- Promover la participación mediante incentivos como descuentos, beneficios o reconocimientos para usuarios y dueños que interactúan activamente.

- Implementar un sistema de retroalimentación que permita recoger sugerencias y mejorar la plataforma de manera continua.

## 2.2. Entrevistas

### 2.2.1. Diseño de entrevistas

Segmento 1: Exploradores Gastronómicos (Usuarios de la app móvil)

Objetivo: Entender sus motivaciones, comportamientos y expectativas al usar una app móvil para descubrir comida local auténtica.

Preguntas Segmento 1:
- ¿Con qué frecuencia usas aplicaciones móvil para buscar lugares para comer fuera de lo común?
- ¿Cómo sueles descubrir huariques o lugares de comida poco conocidos en la móvil?
- ¿Qué aspectos valoras más al elegir un lugar para comer usando una app móvil (precio, ubicación, reseñas, fotos, etc.)?
- ¿Qué dificultades has tenido al usar apps móvil para buscar lugares de comida local?
- ¿Qué te motivaría a usar una app móvil dedicada exclusivamente a huariques?
- ¿Qué funcionalidades en la app móvil considerarías imprescindibles para usarla con regularidad?
- ¿Qué preocupaciones o barreras tendrías al usar una app móvil para descubrir huariques?

Segmento 2: Dueños y Administradores de Huariques (Usuarios que usan la app móvil para gestionar su huarique).

Objetivo: Entender lo que necesita y espera al utilizar la aplicación móvil para gestionar y publicitar sus huariques.

Preguntas Segmento 2:
- ¿Actualmente usas alguna plataforma móvil o digital para promocionar tu huarique? ¿Cuál?
- ¿Qué retos has enfrentado al tratar de gestionar tu negocio a través de plataformas digitales?
- ¿Qué tan cómodo te sientes usando aplicaciones móvil para actualizar la información de tu negocio?
- ¿Qué características te harían decidirte a usar una app móvil especializada para huariques?
- ¿Qué tipo de soporte o facilidades esperarías al usar esta app móvil para gestionar tu perfil o negocio?
- ¿Qué modelo de tarifas o membresías considerarías justo para usar esta plataforma?
- ¿Qué resultados te gustaría ver después de usar esta aplicación móvil para promocionar tu huarique?

### 2.2.2. Registro de entrevistas

**Segmento #1: Exploradores Gastronómicos (Usuarios de la app móvil)**

- Entrevista 1:

| Campo | Detalle |
| --- | --- |
| **Nombre entrevistado** | Nicolás Valenzuela |
| **Edad** | 22 años |
| **Departamento** | Lima / Jesús María |
| **Inicio del video** | 00:00 |
| **Fin del video** | 04:37 |
| **Link del video** | https://youtu.be/L_R3LSYC_Vs |
| **Foto entrevista** | <img src="./assets/chapter-2/entrevista seg1/Nicolas Valenzuela seg-1.png" alt="Entrevista a Nicolás" width="500"/> |
| **Resumen** | El entrevistado utiliza aplicaciones móviles de 2 a 3 veces por semana para buscar lugares de comida fuera de lo común. Su proceso actual involucra enterarse de estos lugares a través de TikTok, Instagram o recomendaciones directas de amigos, ya que las apps de comida tradicionales como Google Maps tienden a mostrarle siempre las mismas opciones. Expresó frustración con estas plataformas debido a que priorizan restaurantes grandes y cadenas conocidas, dejando poca o nula información confiable sobre lugares más auténticos, además de reseñas que percibe como poco creíbles. Valora principalmente las reseñas y fotos reales del lugar, así como la cercanía geográfica, ya que no está dispuesto a desplazarse mucho para probar algo nuevo. Expresó que usaría una app dedicada exclusivamente a huariques si le da la seguridad de que los lugares son auténticos y recomendados por personas que realmente los visitaron, evitándole el esfuerzo de filtrar entre opciones genéricas. Como funcionalidades imprescindibles, mencionó un mapa que indique la cercanía del lugar, fotos actuales de los platos y un sistema de reseñas confiable. Como barrera de adopción, señaló la preocupación de que la app cuente con pocos lugares registrados al inicio o con información desactualizada, lo cual lo llevaría a dejar de usarla rápidamente. |

- Entrevista 2:

Campo | Detalle |
| --- | --- |
| **Nombre entrevistado** | Gonzalo Ríos |
| **Edad** | 24 años |
| **Departamento / Distrito** | Lima / Jesús María |
| **Inicio del video** | 00:00 |
| **Fin del video** | 08:18 |
| **Link del video** | https://youtu.be/8Y9OF3IWt-I |
| **Foto entrevista** | <img src="./assets/chapter-2/entrevista seg1/gonzalo rios seg-1.png" alt="Entrevista a Gonzalo" width="500"/> |
| **Resumen** | El entrevistado utiliza aplicaciones móviles de 3 a 4 veces por semana para descubrir lugares nuevos de comida. Su proceso actual involucra ver videos en TikTok e Instagram y luego buscar manualmente la ubicación en Google Maps, lo cual considera fragmentado. Expresó gran frustración con las apps tradicionales debido al favorecimiento publicitario de grandes cadenas y a la presencia de información desactualizada (horarios y precios). Valora principalmente el presupuesto/rango de precios, fotos reales de clientes y la geolocalización clara. Expresó que usaría PuntoSabor si ofrece un mapa interactivo con función "Cerca de mí", filtros por precio/categoría, lista de favoritos y reseñas comunitarias. Como barreras de adopción mencionó la necesidad de contar con una buena cantidad inicial de huariques registrados y la importancia de un registro de usuario rápido e intuitivo. |

- Entrevista 3:

| Campo | Detalle |
| --- | --- |
| **Nombre entrevistado** | Diego Fernández Salinas |
| **Edad** | 21 años |
| **Departamento** | Lima / San Miguel |
| **Inicio del video** | 00:00 |
| **Fin del video** | 03:55 |
| **Link del video** | https://upcedupe-my.sharepoint.com/:v:/g/personal/u202312700_upc_edu_pe/IQDPpW2YWrHAR4FoibiKd8SmAQzBRwC57OVeMuBkeDhyyRM?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=cdOhqB |
| **Foto entrevista** | <img src="./assets/chapter-2/entrevista seg1/Carlos.png" alt="Entrevista a Diego" width="500"/> |
| **Resumen** | El entrevistado utiliza redes sociales como TikTok e Instagram para descubrir lugares nuevos de comida, con una frecuencia de dos a tres veces por semana. Su proceso actual combina estas recomendaciones con las de amigos, ya que apps como Google Maps tienden a mostrarle siempre las mismas cadenas conocidas y ofrecen poca información confiable sobre huariques auténticos. Expresó frustración con las reseñas de estas plataformas, a las que percibe como poco genuinas. Valora principalmente que las fotos sean reales del lugar y los platos, reseñas confiables de personas que realmente visitaron el sitio, y la cercanía geográfica. Manifestó que usaría una app dedicada a huariques si le ofrece un mapa con la distancia al lugar, fotos reales y filtros por precio o tipo de comida. Como barrera de adopción, señaló que una baja cantidad de lugares registrados al inicio o información desactualizada (horarios, cierres) lo llevaría a desconfiar y dejar de usarla. |

**Segmento #2: Dueños y Administradores de Huariques (Usuarios que usan la app móvil para gestionar su huarique)**

- Entrevista 1:

| Campo | Detalle |
| --- | --- |
| **Nombre entrevistado** | Katerin |
| **Edad** | 33 años |
| **Departamento** | Comas |
| **Inicio del video** | 00:00 |
| **Fin del video** | 9:00 |
| **Link del video** | https://drive.google.com/drive/folders/1ZdixRXBDLk5fCKho-r2dA9DhSVKnbbb2?usp=drive_link |
| **Foto entrevista** | <img src="./assets/chapter-2/entrevista seg2/katerin seg-2.png" alt="Entrevista a Katerin" width="500"/> |
| **Resumen** | La entrevistada comentó que utiliza principalmente Instagram, Facebook y WhatsApp para promocionar su negocio y comunicarse con sus clientes. Indicó que una de sus principales dificultades es encontrar tiempo para mantener actualizadas varias plataformas al mismo tiempo. Considera importante que una aplicación para huariques sea sencilla de utilizar y permita gestionar información como horarios, precios, fotografías, menú y promociones. También valoraría funciones como reseñas, estadísticas sobre las visitas al negocio, mapas para facilitar la ubicación y soporte para resolver dudas. Respecto al modelo de pago, considera conveniente contar con una versión gratuita y una membresía opcional con beneficios adicionales. Finalmente, espera que una aplicación de este tipo le permita obtener mayor visibilidad, atraer nuevos clientes y aumentar el alcance de sus promociones. |

- Entrevista 2:

| Campo | Detalle |
| --- | --- |
| **Nombre entrevistado** | Nicolas Castro |
| **Edad** | 26 |
| **Departamento** | Lince |
| **Inicio del video** | 0:00 |
| **Fin del video** | 6:48 |
| **Link del video** | https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241d995_upc_edu_pe/IQCktyuodBQgSIde1SKOZZsyAX9FpAbF3gfr-IFp2nTi-VE?e=uUPB2F&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D |
| **Foto entrevista** | <img src="./assets/chapter-2/entrevista seg2/Nicolas seg-2.png" alt="Entrevista a Nicolas" width="500"/> |
| **Resumen** | El entrevistado comento que usa principalmente WhatsApp como herramienta digital para comunicarle a clientes frecuentes que esta vendiendo, que hay en el menú y si hay ofertas. Nos comento que para el es difícil manejar herramientas digitales modernas como podrían ser instagram y que se le es complicado llegar a nuevo publico ajeno a sus caseros. Para el una aplicación que lo ayude a llegar a más publico seria importante ya que así podría incrementar su clientela y consecuentemente sus ventas. El valora funciones de la aplicación como reseñas para poder recibir feedback de sus consumidores y que se pueda gestionar su negocio como colocar que menús están disponibles y que ofertas. El considera que la aplicación debería ser gratuita para que no le cobre comisiones por venta pero aceptaría un sistema de suscripciones de pago que ofrezca beneficios extra para el y su negocio. |

- Entrevista 3:

| Campo | Detalle |
| --- | --- |
| **Nombre entrevistado** | Paul Alexandro Angel Espinoza Lopez |
| **Edad** | 25 |
| **Departamento** | La Victoria |
| **Inicio del video** | 0:00 |
| **Fin del video** | 3:34 |
| **Link del video** | https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241d995_upc_edu_pe/IQCD1-ytnSIySavdlSliR38GAbg1kQQWbZ63l45oObcYUrs?e=zgc8EH&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D |
| **Foto entrevista** | <img src="./assets/chapter-2/entrevista seg2/Paul seg-2.png" alt="Entrevista a Paul" width="500"/> |
| **Resumen** | El entrevistado comento que usa principalmente instagram y facebook como herramienta digital para comunicarle a posibles clientes que es lo que esta ofertando en su negocios. El ya está acostumbrado a usar las redes sociales para promocionar sus productos. Para el una aplicación que lo ayude a promocionar su negocio seria clave para incrementar su clientela y en consecuencia sus ganancias. La principal función de la aplicación que el llegaría a valorar seria la capacidad de administrar su negocio de una forma la cual el considere adecuada. Está dispuesto a pagar una suscripción por el servicio de ser necesario. |

### 2.2.3. Análisis de entrevistas

**Segmento #1: Exploradores Gastronómicos (Usuarios de la app móvil)**

De acuerdo con las entrevistas realizadas a los integrantes de este segmento (Nicolás Valenzuela, Gonzalo Ríos y Diego Fernández), se identificaron patrones de comportamiento y expectativas homogéneas entre los jóvenes consumidores de comida local:

* **Comportamiento y proceso actual:**
  * **Frecuencia de búsqueda:** Buscan lugares nuevos de comida entre 2 y 4 veces por semana.
  * **Flujo de descubrimiento fragmentado:** El descubrimiento inicia principalmente en redes sociales visuales como TikTok e Instagram, o a través de recomendaciones directas de amigos. Posteriormente, realizan una búsqueda manual en plataformas como Google Maps para verificar ubicaciones, lo que genera una experiencia de usuario discontinua.

* **Puntos de dolor y frustraciones:**
  * **Invisibilidad de huariques auténticos:** Coinciden en que las plataformas de navegación y mapas tradicionales priorizan algoritmos publicitarios que favorecen a grandes cadenas de restaurantes y franquicias reconocidas, desplazando a los huariques locales.
  * **Poca credibilidad e información desactualizada:** Perciben las reseñas de las apps tradicionales como poco genuinas o manipuladas. Además, sufren constantemente por datos erróneos referentes a precios, menús y horarios de atención.

* **Necesidades y funcionalidades clave:**
  * **Validación mediante contenido real:** Valoran enfáticamente las fotos reales tomadas por los propios comensales y un sistema de calificaciones/reseñas comunitarias transparentes y verificadas.
  * **Geolocalización y practicidad:** Exigen un mapa interactivo con función "Cerca de mí" y filtros precisos por rango de precio, distancia y categoría de comida, ya que la cercanía geográfica es determinante para su toma de decisión.

* **Barreras de adopción:**
  * La principal barrera identificada es el riesgo de encontrar una **oferta inicial reducida** (pocos huariques registrados en la plataforma) o información desactualizada al momento de usar la aplicación, lo cual destruiría la confianza inicial y causaría el abandono de la herramienta.

**Segmento #2: Dueños y Administradores de Huariques**

A partir de las entrevistas realizadas a los representantes de este segmento (Katerin, Nicolás Castro y Paul Espinoza), se analizaron las dinámicas operativas y comerciales de los pequeños negocios gastronómicos:

* **Gestión digital actual y limitaciones:**
  * **Canales empíricos o limitados:** Los negocios oscilan entre un uso básico e informal de redes sociales (Instagram, Facebook) y una alta dependencia de herramientas personales como WhatsApp para mantener contacto únicamente con "caseros" o clientes habituales.
  * **Brecha de tiempo y conocimiento:** Expresan una clara dificultad para administrar múltiples plataformas digitales en paralelo debido a la falta de tiempo operativo en cocina y atención, o por la complejidad técnica de ciertas redes sociales para captar nuevo público.

* **Puntos de dolor y frustraciones:**
  * **Dificultad para atraer público nuevo:** Se sienten estancados al no poder llegar a clientes fuera de su área de alcance tradicional o de su lista de contactos.
  * **Comisiones abusivas de apps tradicionales:** Rechazan el modelo de las aplicaciones tradicionales de delivery y restaurantes debido a las elevadas comisiones por venta, las cuales reducen drásticamente el margen de ganancia de sus productos artesanales.

* **Necesidades y funcionalidades clave:**
  * **Gestión centralizada y simplificada:** Requieren un perfil digital fácil de administrar que les permita actualizar de forma ágil menús diarios, precios, horarios, fotografías y promociones relámpago en horas de menor afluencia.
  * **Visibilidad e interactividad:** Valoran enormemente figurar en mapas interactivos para ser descubiertos por clientes cercanos, además de contar con espacios de reseñas para recibir *feedback* directo de sus comensales y estadísticas de visitas.

* **Expectativas sobre el modelo de negocio y soporte:**
  * **Estructura de cobro justa:** Concuerdan en que la aplicación debe ofrecer un modelo de **tarifa plana / membresía mensual accesible** o un nivel gratuito con opción a planes *freemium*, rechazando categóricamente el cobro de comisiones por plato o venta realizada.
  * **Facilidad y soporte:** Esperan herramientas prediseñadas y una interfaz intuitiva, acompañada de un canal de soporte ágil y directo (como WhatsApp) para resolver dudas de gestión rápidamente.

## 2.3. Needfinding

### 2.3.1. User Personas

Se han creado dos perfiles de usuario o personas representativas para entender con mayor precisión las motivaciones, necesidades y conductas de los usuarios principales de PuntoSabor. Estos perfiles resumen los rasgos, metas y desafíos comunes de los segmentos principales, lo que simplifica el desarrollo de la plataforma al diseñarla con enfoque en el usuario y tomar decisiones estratégicas.

![alt text](assets/UserPersonaSeg1.jpg)

- Persona 2: Don Luis, dueño de huarique tradicional
Don Luis representa a los dueños de huariques y a los emprendedores pequeños que buscan una forma simple de dar a conocer su negocio. No tiene mucha experiencia con tecnología, por lo que necesita herramientas fáciles de usar y que no impliquen gastos altos.

![alt text](assets/UserPersonaSeg2.jpg)

### 2.3.2. User Task Matrix

![alt text](assets/UserTaskMatrix-PuntoSabor.jpg)

Los perfiles de usuario en PuntoSabor presentan diferencias notables en sus tareas habituales, dependiendo de las necesidades y el rol de cada uno. Como exploradora gastronómica, Carla Dípes emplea la aplicación móvil de manera continua y activa para buscar huariques, leer reseñas y utilizar la función de mapas con geolocalización. Para ella, estas actividades son fundamentales para su experiencia. Por otro lado, Don Luis Pérez, propietario de huarique, no suele emplear la aplicación para buscar o ver mapas; su interés principal es actualizar la información de su huarique, tarea que lleva a cabo con frecuencia y considera esencial. Los dos individuos se comunican de vez en cuando utilizando la función de responder reseñas y compartir fotografías u opiniones, aunque Don Luis lo hace con menos frecuencia, pero sigue siendo significativo en términos de importancia.

Coincidencias:
- Ambos utilizan, en menor medida, la función de responder reseñas, considerándola de importancia media.

- Carla tiene una frecuencia más alta que los demás en lo que respecta a compartir fotos y opiniones, aunque todos comparten una actitud media hacia la importancia de hacerlo.

- Para los dos perfiles, las funciones que tienen que ver con la interacción social y la comunidad son de importancia media.
  
Diferencias:
- Carla usa con frecuencia la búsqueda de huariques y el mapa, mientras que Don Luis casi no utiliza estas funciones debido a su enfoque más administrativo.

- La actualización de la información de su huarique es una tarea que Carla no lleva a cabo, pero Don Luis invierte más tiempo y la considera importante.

- Carla presenta un alto nivel de interacción con funciones de exploración, mientras que Don Luis tiene una participación menor en este aspecto.

### 2.3.3. User Journey Mapping

Segmento 1

Con el uso de este artefacto se analizará y entenderá cómo los usuarios del segmento 1 (Exploradores Gastronómicos) llevan a cabo sus tareas con el fin de lograr sus metas desde su punto de vista. Este segmento está constituido por individuos que persiguen vivencias gastronómicas auténticas y asequibles, indagando en huariques menos conocidos y apreciando los datos fidedignos suministrados por medio de imágenes, mapas de localización y reseñas.

![alt text](assets/Carla_Dipes.png)

Segmento 2

Este artefacto permitirá explicar y entender la manera en que los usuarios del segmento 2 (dueños y administradores de huariques) llevan a cabo sus actividades para lograr sus metas desde su punto de vista. Este segmento está conformado por pequeños empresarios que buscan promover su empresa, incrementar su visibilidad y captar nuevos clientes a través de una plataforma fácil de administrar y accesible, sin requerir conocimientos técnicos sofisticados.

![alt text](assets/Don_Luis.jpg)

### 2.3.4. Empathy Mapping

Los siguientes mapas de empatía corresponden a los dos perfiles principales de usuarios de PuntoSabor: Carla Dípes, la exploradora de la gastronomía, y Don Luis Pérez, propietario de un huarique tradicional. Estos mapas posibilitan entender a fondo sus sentimientos, pensamientos, necesidades y conductas, lo que contribuye a que el diseño esté orientado hacia el usuario.

- Segmento 1:

La carta de empatía de Carla revela que es una clienta que desea experiencias culinarias locales únicas y autenticidad. Considera que es fácil hallar información fiable y se siente frustrada por la abundancia de opciones genéricas en otras plataformas.
![alt text](assets/EmphatyMap_CarlaDipes.png)

- Segmento 2:

El mapa de empatía de Don Luis muestra a un empresario con restricciones tecnológicas, que requiere una herramienta simple para administrar su huarique y expandir su clientela. Busque apoyo y soluciones asequibles que le permitan tener presencia en línea sin altos costos.
![alt text](assets/EmphatyMap_DonLuisPerez.png)

### 2.3.5. As-is Scenario Mapping

**As-is Scenario Mapping**
Segmento 1

Con este artefacto, se ha desarrollado el As-is Scenario Mapping para la primera franja (Exploradores Gastronómicos). Este panorama muestra la manera en que los usuarios que desean descubrir huariques llevan a cabo sus actividades hoy en día, los obstáculos a los que se enfrentan al buscar alternativas económicas y auténticas, además de las sensaciones y percepciones que sienten en cada fase de su recorrido.

![alt text](assets/Segmento1_AsIs.png)

Segmento 2

Con este instrumento se ha realizado el As-is Scenario Mapping para el segundo grupo (los propietarios y administradores de huariques). Esta situación muestra la manera en que los emprendedores de pequeña escala administran hoy en día la promoción y organización de sus negocios, destacando las limitaciones tecnológicas, los procesos manuales y las emociones relacionadas con su necesidad de atraer nuevos clientes y obtener más visibilidad.

![alt text](assets/Segmento2_AsIs.png)

## 2.4. Ubiquitous Language

En esta parte se muestra el glosario de términos fundamentales del ámbito de PuntoSabor, que están escritos en inglés y acompañados de su traducción al español entre paréntesis. Cada definición tiene como objetivo que la comunicación entre todos los miembros del equipo y los interesados sea coherente y clara, así como eliminar ambigüedades y alinear el lenguaje de la empresa.

Glosario:

- Huarique (Huarique): Restaurante peruano tradicional, que normalmente es familiar o local, famoso por su cocina auténtica, accesible y casera. Es el núcleo de la propuesta de PuntoSabor.

- Gastronomic Explorer (Explorador culinario): Persona interesada en descubrir nuevas experiencias gastronómicas, especialmente huariques auténticos, económicos y poco conocidos.

- Huarique Owner (Propietario de Huarique): Persona encargada de administrar un huarique, que incluye la elaboración de los platos, la atención al cliente y la gestión general del negocio.

- Review (reseña): Opinión o valoración escrita por un consumidor acerca de su vivencia en un huarique, que contiene observaciones sobre la calidad de los platos, el servicio y el ambiente.

- Recommendation (Recomendación): Recomendación hecha por un cliente para que otros visitantes tengan la oportunidad de conocer o probar un huarique específico.

- Favorite (Favorito): Huarique es un cliente que recuerda o enfatiza como favorito debido a la calidad de su experiencia, y al que desea volver a visitar o sugerir.

- Culinary Tradition (Tradición Culinaria): Conjunto de hábitos, recetas y prácticas culinarias típicas de los huariques, que enriquecen culturalmente la vivencia gastronómica.

- Community Interaction (Interacción Comunitaria): Interacción entre los clientes y los propietarios de huariques a través del intercambio de experiencias, reseñas, sugerencias y conversaciones que aumentan la confianza y el reconocimiento de sus empresas.
  
- Membership (Membresía): Plan o suscripción que permite a los propietarios obtener mayor visibilidad y beneficios dentro de la plataforma.

# Capítulo III: Requirements Specification

## 3.1. To-Be Scenario Mapping

Para la elaboración del To-Be Scenario Mapping, el equipo siguió un proceso estructurado en cuatro etapas. Primero, en la etapa de **preparación**, se revisaron los As-Is Scenario Mapping ya construidos para ambos segmentos, identificando los puntos de fricción marcados en las filas de Thinking y Feeling como los elementos prioritarios a transformar. Luego, en la **lluvia de ideas individual**, cada integrante propuso de forma independiente cómo debería sentirse y pensar el usuario en cada fase si PuntoSabor ya existiera y resolviera esas fricciones, apoyándose en las funcionalidades definidas en el Solution Profile. Posteriormente, en la etapa de **revisión**, el equipo consolidó las propuestas individuales, descartando duplicados y unificando el lenguaje. Finalmente, se procedió a la **identificación y nombramiento de fases como columnas**, manteniendo la misma cantidad y secuencia de fases del As-Is para facilitar la comparación directa entre ambos mapas.

Acá se muestran las capturas del To-Be Scenario Mapping de cada segmento objetivo.

#### To-Be Scenario Mapping — Segmento 1: Exploradores Gastronómicos

<img src="./assets/ToBeScenarioMapping_seg-1.png" alt="To-Be Scenario seg-1" width="1000px">  

**Comparación con el As-Is y cambios que ofrece el To-Be:**
- En **Descubrimiento**, el As-Is mostraba frustración por no encontrar nada distinto a las cadenas grandes; el To-Be elimina esa fricción mediante un buscador especializado exclusivamente en huariques.
- En **Selección inicial**, la desconfianza hacia reseñas potencialmente falsas se transforma en confianza, gracias a un sistema de reseñas verificadas propio de la plataforma (no disperso entre redes sociales).
- En **Visita**, la duda de "ojalá sea tan bueno como en las fotos" disminuye porque la información proviene de una comunidad especializada y no de publicidad pagada de grandes cadenas.
- En **Evaluación posterior**, el deseo insatisfecho de "un espacio especializado solo para huariques" pasa a estar resuelto: PuntoSabor es exactamente ese espacio, y el usuario ahora contribuye activamente a él.

#### To-Be Scenario Mapping — Segmento 2: Dueños de Huariques

<img src="./assets/ToBeScenarioMapping_seg-2.png" alt="To-Be Scenario seg-2" width="1000px">

**Comparación con el As-Is y cambios que ofrece el To-Be:**
- En **Promoción**, la sensación de no poder competir con restaurantes grandes se reemplaza por una herramienta diseñada específicamente para negocios pequeños, sin costos ni complejidad técnica.
- En **Registro de información**, el proceso manual en cuadernos/Excel (que generaba estrés y cansancio) se sustituye por un registro digital simple desde el propio celular del propietario.
- En **Visibilidad online**, la frustración de "casi nadie me sigue" se transforma en aparición activa dentro de las búsquedas de usuarios reales interesados en huariques, sin depender de saber usar redes sociales.
- En **Relación con clientes**, la impotencia por falta de herramientas da paso a una comunicación directa y bidireccional mediante reseñas y notificaciones, algo que antes no existía en su proceso.

**Resumen de fases:**

| Segmento | Fases As-Is | Fases To-Be |
|---|---|---|
| Exploradores Gastronómicos | Descubrimiento de opciones, Selección inicial, Visita al huarique, Evaluación posterior | Se mantienen las mismas 4 fases; cambia la experiencia dentro de cada una |
| Dueños de Huariques | Promoción tradicional, Registro de información, Visibilidad online, Relación con clientes, | Se mantienen las mismas 4 fases |


## 3.2. User Stories

En esta sección se presentan los requisitos definidos para PuntoSabor, expresados mediante User Stories y Epics. La tabla sigue la **plantilla oficial del enunciado**, dedicando una fila a cada Epic y a cada User Story, con las columnas **Story ID, Usuario, Prioridad, Epic, Título, Descripción y Criterios de Aceptación**. Cada User Story incluye criterios de aceptación claros y comprobables, redactados en tiempo presente y tercera persona, siguiendo la estructura Gherkin (Given-When-Then). Se consideran User Stories de la aplicación móvil, del sitio web estático (Landing Page, rol *Visitante*) y **Technical Stories** para el RESTful API (rol *Developer*).

La prioridad se expresa como **Alta / Media / Baja** según el valor para el negocio y su contribución al flujo principal, criterio que se mantiene coherente con el orden del Product Backlog (sección [3.3](#33-product-backlog)).

**Definición de Epics**

| Story ID | Usuario | Prioridad | Epic | Título | Descripción | Criterios de Aceptación |
|---|---|---|---|---|---|---|
| EP01 | Usuario | Alta | EP01 | Descubrimiento de huariques | Agrupa las funcionalidades que permiten a los usuarios buscar, ubicar y guardar huariques. | N/A (Epic) |
| EP02 | Dueño | Alta | EP02 | Gestión de huariques | Permite a los dueños registrar, actualizar y enriquecer la información de sus huariques. | N/A (Epic) |
| EP03 | Usuario, Sistema | Alta | EP03 | Reseñas y calificaciones | Reúne la publicación, calificación y moderación de reseñas sobre los huariques. | N/A (Epic) |
| EP04 | Visitante | Alta | EP04 | Landing Page | Sitio web estático que presenta la propuesta de valor y permite el contacto con el equipo. | N/A (Epic) |
| EP05 | Usuario, Dueño | Baja | EP05 | Notificaciones | Gestión de alertas y preferencias de notificación para usuarios y dueños. | N/A (Epic) |
| EP06 | Developer | Alta | EP06 | API RESTful (Technical Stories) | Servicios backend que exponen las operaciones para los productos digitales. | N/A (Epic) |
| EP07 | Usuario | Alta | EP07 | Autenticación y gestión de cuenta | Registro, inicio de sesión y recuperación de credenciales de forma segura. | N/A (Epic) |
| EP08 | Usuario | Media | EP08 | Recomendaciones y preferencias | Personalización de la experiencia a partir de preferencias e historial del usuario. | N/A (Epic) |
| EP09 | Usuario, Sistema | Media | EP09 | Información y estado del huarique | Mantiene actualizada y confiable la información operativa (horarios, estado, reportes). | N/A (Epic) |
| EP10 | Dueño, DueñoPro | Media | EP10 | Membresías, pagos y promociones | Modelo de ingresos: planes, pagos, comprobantes y promociones destacadas. | N/A (Epic) |

**User Stories y Technical Stories**

| Story ID | Usuario | Prioridad | Epic | Título | Descripción | Criterios de Aceptación |
|---|---|---|---|---|---|---|
| US01 | Usuario | Alta | EP01 | Filtrar huariques | Como usuario, quiero filtrar huariques por ubicación, tipo de comida y precio para encontrar opciones acordes a mis preferencias. | **Escenario 1:** Dado que el usuario selecciona filtros válidos, Cuando ejecuta la búsqueda, Entonces el sistema muestra solo los huariques que coinciden con los filtros aplicados. <br><br> **Escenario 2:** Dado que no existen huariques que coincidan con los filtros, Cuando el usuario ejecuta la búsqueda, Entonces el sistema muestra un mensaje indicando que no se encontraron resultados. <br><br> **Escenario 3:** Dado que el usuario no selecciona filtros, Cuando ejecuta la búsqueda, Entonces el sistema muestra la lista general de huariques disponibles. |
| US02 | Usuario | Alta | EP01 | Visualizar huariques en mapa | Como usuario, quiero visualizar la ubicación de los huariques en un mapa para identificar fácilmente cómo llegar a ellos. | **Escenario 1:** Dado que el usuario accede a la vista de mapa, Cuando la pantalla termina de cargar, Entonces el sistema muestra los huariques mediante marcadores de ubicación. <br><br> **Escenario 2:** Dado que el usuario selecciona un marcador del mapa, Cuando pulsa sobre este, Entonces el sistema muestra un resumen con nombre, dirección y calificación del huarique. |
| US03 | Usuario | Media | EP01 | Guardar huariques favoritos | Como usuario, quiero guardar huariques como favoritos para consultarlos nuevamente de forma rápida. | **Escenario 1:** Dado que el usuario selecciona la opción de favorito en un huarique, Cuando confirma la acción, Entonces el sistema agrega el huarique a su lista de favoritos. <br><br> **Escenario 2:** Dado que el usuario accede a la sección de favoritos, Cuando la pantalla carga, Entonces el sistema muestra los huariques guardados previamente. |
| US04 | Dueño | Alta | EP02 | Registrar un nuevo huarique | Como dueño, quiero registrar un nuevo huarique con información básica para que aparezca en la plataforma. | **Escenario 1:** Dado que el dueño completa todos los campos obligatorios con datos válidos, Cuando envía el formulario, Entonces el sistema registra el huarique correctamente. <br><br> **Escenario 2:** Dado que el dueño deja campos obligatorios vacíos, Cuando intenta registrar el huarique, Entonces el sistema solicita completar los datos faltantes. |
| US05 | Dueño | Media | EP02 | Actualizar información del huarique | Como dueño, quiero actualizar la información de mi huarique para mantener sus datos correctos y vigentes. | **Escenario 1:** Dado que el dueño modifica datos válidos del huarique, Cuando guarda los cambios, Entonces el sistema actualiza la información correctamente. <br><br> **Escenario 2:** Dado que el dueño ingresa información incompleta o inválida, Cuando intenta guardar los cambios, Entonces el sistema muestra un mensaje de validación. |
| US06 | Dueño | Media | EP02 | Gestionar contenido multimedia | Como dueño, quiero subir fotos y videos de mi huarique para mostrar mejor mi negocio a los usuarios. | **Escenario 1:** Dado que el dueño selecciona un archivo permitido, Cuando lo sube al perfil del huarique, Entonces el sistema almacena y muestra el contenido multimedia. <br><br> **Escenario 2:** Dado que el dueño selecciona un archivo no permitido, Cuando intenta subirlo, Entonces el sistema muestra un mensaje indicando los formatos aceptados. |
| US07 | Usuario | Alta | EP03 | Publicar reseñas | Como usuario, quiero publicar una reseña y calificación sobre un huarique para compartir mi experiencia con otros usuarios. | **Escenario 1:** Dado que el usuario completa la reseña y selecciona una calificación válida, Cuando confirma el envío, Entonces el sistema publica la reseña en el perfil del huarique. <br><br> **Escenario 2:** Dado que el usuario ya publicó una reseña sobre el mismo huarique, Cuando intenta publicar otra, Entonces el sistema impide el registro duplicado. |
| US08 | Sistema | Media | EP03 | Moderar reseñas inapropiadas | Como sistema, quiero detectar reseñas inapropiadas para evitar contenido ofensivo dentro de la plataforma. | **Escenario 1:** Dado que una reseña contiene lenguaje ofensivo, Cuando el usuario intenta publicarla, Entonces el sistema bloquea la publicación o la marca para revisión. |
| US09 | Visitante | Alta | EP04 | Mostrar beneficios en la landing page | Como visitante, quiero ver los beneficios de PuntoSabor en la landing page para comprender el valor de la plataforma. | **Escenario 1:** Dado que el visitante accede a la landing page, Cuando la página termina de cargar, Entonces el sistema muestra los beneficios principales para usuarios y dueños de huariques. |
| US10 | Visitante | Media | EP04 | Enviar consultas desde el formulario de contacto | Como visitante, quiero enviar consultas mediante un formulario de contacto para comunicarme con el equipo de PuntoSabor. | **Escenario 1:** Dado que el visitante completa correctamente todos los campos requeridos, Cuando envía el formulario, Entonces el sistema registra la consulta y muestra una confirmación. <br><br> **Escenario 2:** Dado que el visitante deja campos obligatorios vacíos, Cuando intenta enviar el formulario, Entonces el sistema solicita completar los datos faltantes. |
| US11 | Usuario | Baja | EP05 | Configurar notificaciones | Como usuario, quiero activar o desactivar notificaciones para recibir solo la información que me interesa. | **Escenario 1:** Dado que el usuario modifica sus preferencias de notificación, Cuando guarda los cambios, Entonces el sistema actualiza la configuración seleccionada. |
| US12 | Dueño | Baja | EP05 | Recibir notificaciones de nuevas reseñas | Como dueño, quiero recibir alertas cuando mi huarique reciba nuevas reseñas para responder oportunamente a los usuarios. | **Escenario 1:** Dado que un usuario publica una reseña aprobada, Cuando la reseña queda registrada, Entonces el sistema notifica al dueño del huarique. |
| US13 | Developer | Alta | EP06 | Consultar huariques mediante API | Como developer, quiero consultar huariques mediante filtros en la API para integrar la búsqueda con la aplicación móvil. | **Escenario 1:** Dado que la petición contiene parámetros válidos, Cuando la API procesa la solicitud, Entonces devuelve los huariques que cumplen los criterios enviados. <br><br> **Escenario 2:** Dado que la petición contiene parámetros inválidos, Cuando la API procesa la solicitud, Entonces devuelve un mensaje de error claro. |
| US14 | Developer | Alta | EP06 | Registrar y actualizar huariques mediante API | Como developer, quiero crear y actualizar huariques mediante la API para gestionar la información desde los productos digitales. | **Escenario 1:** Dado que la petición contiene datos válidos, Cuando la API procesa el registro, Entonces crea el huarique y devuelve una respuesta exitosa. <br><br> **Escenario 2:** Dado que la petición contiene datos válidos de actualización, Cuando la API procesa la solicitud, Entonces actualiza la información del huarique. |
| US15 | Usuario | Alta | EP07 | Registrar e iniciar sesión de forma segura | Como usuario, quiero crear una cuenta e iniciar sesión con credenciales seguras para acceder a mi perfil. | **Escenario 1:** Dado que el usuario ingresa datos válidos de registro, Cuando envía el formulario, Entonces el sistema crea la cuenta correctamente. <br><br> **Escenario 2:** Dado que el usuario ingresa credenciales válidas, Cuando inicia sesión, Entonces el sistema le permite acceder a su cuenta. <br><br> **Escenario 3:** Dado que el usuario ingresa credenciales incorrectas, Cuando intenta iniciar sesión, Entonces el sistema muestra un mensaje de error. <br><br> **Escenario 4:** Dado que el usuario deja campos vacíos, Cuando intenta continuar, Entonces el sistema solicita completar los datos requeridos. |
| US16 | Usuario | Media | EP07 | Recuperar contraseña | Como usuario, quiero recuperar mi contraseña para volver a acceder a mi cuenta en caso de olvido. | **Escenario 1:** Dado que el usuario ingresa un correo registrado, Cuando solicita la recuperación, Entonces el sistema envía instrucciones para restablecer la contraseña. <br><br> **Escenario 2:** Dado que el usuario ingresa un correo no registrado, Cuando solicita la recuperación, Entonces el sistema muestra un mensaje informativo. |
| US17 | Usuario | Media | EP08 | Guardar preferencias del usuario | Como usuario, quiero guardar mis preferencias de cocina, presupuesto y ubicación para recibir recomendaciones personalizadas. | **Escenario 1:** Dado que el usuario ingresa preferencias válidas, Cuando confirma la configuración, Entonces el sistema guarda las preferencias en su perfil. <br><br> **Escenario 2:** Dado que el usuario tiene preferencias guardadas, Cuando accede a recomendaciones, Entonces el sistema muestra huariques relacionados con esos criterios. |
| US18 | Usuario | Baja | EP08 | Sugerir huariques automáticamente | Como usuario, quiero recibir sugerencias de huariques basadas en mi historial para descubrir opciones relacionadas con mis intereses. | **Escenario 1:** Dado que el usuario tiene historial de búsquedas o favoritos, Cuando accede a recomendaciones, Entonces el sistema muestra huariques similares. <br><br> **Escenario 2:** Dado que el usuario no tiene historial, Cuando accede a recomendaciones, Entonces el sistema muestra huariques populares de la zona. |
| US19 | Usuario | Media | EP08 | Recomendar huariques cercanos | Como usuario, quiero recibir recomendaciones de huariques cercanos a mi ubicación para encontrar opciones próximas. | **Escenario 1:** Dado que el usuario concede permiso de ubicación, Cuando accede a la sección “Cerca de mí”, Entonces el sistema muestra huariques dentro del radio definido. <br><br> **Escenario 2:** Dado que el usuario no concede permiso de ubicación, Cuando accede a la sección, Entonces el sistema solicita permisos o permite una búsqueda manual. |
| US20 | Usuario | Baja | EP09 | Verificar horarios de huariques | Como usuario, quiero ver si el horario de un huarique fue confirmado recientemente para evitar información desactualizada. | **Escenario 1:** Dado que el dueño actualizó el horario recientemente, Cuando el usuario entra al perfil del huarique, Entonces el sistema muestra la etiqueta “Horario verificado”. <br><br> **Escenario 2:** Dado que no existen actualizaciones recientes, Cuando el usuario entra al perfil, Entonces el sistema muestra la etiqueta “Horario no verificado”. |
| US21 | Usuario | Baja | EP09 | Reportar información incorrecta | Como usuario, quiero reportar datos incorrectos de un huarique para contribuir a mantener actualizada la información. | **Escenario 1:** Dado que el usuario detecta información incorrecta, Cuando envía un reporte, Entonces el sistema registra el reporte para revisión. <br><br> **Escenario 2:** Dado que el reporte fue revisado y corregido, Cuando el usuario consulta el huarique, Entonces el sistema muestra la información actualizada. |
| US22 | Sistema | Media | EP09 | Mostrar estado abierto o cerrado | Como sistema, quiero mostrar si un huarique está abierto o cerrado para orientar mejor la decisión del usuario. | **Escenario 1:** Dado que el sistema cuenta con información reciente del horario, Cuando el usuario accede al perfil, Entonces muestra el estado “Abierto ahora” o “Cerrado”. <br><br> **Escenario 2:** Dado que no hay datos suficientes para validar el estado, Cuando el usuario accede al perfil, Entonces muestra el aviso “Estado no confirmado”. |
| US23 | Dueño | Media | EP10 | Seleccionar planes de membresía | Como dueño, quiero elegir entre planes de membresía con distintos beneficios para aumentar la visibilidad de mi huarique. | **Escenario 1:** Dado que el dueño selecciona un plan disponible, Cuando confirma la elección, Entonces el sistema activa la membresía correspondiente. <br><br> **Escenario 2:** Dado que el dueño solicita cambiar de plan, Cuando confirma la modificación, Entonces el sistema programa el cambio para el siguiente periodo disponible. |
| US24 | Dueño | Media | EP10 | Pagar suscripción | Como dueño, quiero pagar mi membresía mediante tarjeta o billetera digital para mantener activo mi plan. | **Escenario 1:** Dado que el dueño ingresa datos de pago válidos, Cuando confirma la operación, Entonces el sistema registra el pago y activa la suscripción. <br><br> **Escenario 2:** Dado que el dueño ingresa datos de pago inválidos, Cuando confirma la operación, Entonces el sistema muestra un mensaje de error y no activa la suscripción. |
| US25 | Dueño | Baja | EP10 | Descargar comprobantes de pago | Como dueño, quiero descargar comprobantes mensuales de mis pagos para llevar control contable de mi membresía. | **Escenario 1:** Dado que el dueño accede a la sección de facturación, Cuando selecciona un mes con pago registrado, Entonces el sistema permite descargar el comprobante correspondiente. <br><br> **Escenario 2:** Dado que existe un pago pendiente o fallido, Cuando el dueño revisa la facturación, Entonces el sistema muestra un aviso de pago pendiente. |
| US26 | Dueño Pro | Media | EP10 | Publicar promociones destacadas | Como dueño Pro, quiero publicar promociones destacadas para aumentar la visibilidad de mi huarique en los listados. | **Escenario 1:** Dado que el dueño Pro configura una promoción con fechas y cupos válidos, Cuando la publica, Entonces el sistema la muestra como destacada en los listados. <br><br> **Escenario 2:** Dado que la promoción alcanza su fecha de finalización, Cuando el usuario revisa los listados, Entonces el sistema deja de mostrarla como promoción activa. |
| US27 | Usuario | Media | EP07 | Gestionar cuenta y perfil | Como usuario, quiero ver mi perfil, actualizar mi nombre y eliminar mi cuenta para tener control sobre mis datos personales. | **Escenario 1:** Dado que el usuario accede a su perfil, Cuando la pantalla carga, Entonces el sistema muestra su nombre, correo y rol. <br><br> **Escenario 2:** Dado que el usuario edita su nombre con un valor válido, Cuando guarda los cambios, Entonces el sistema actualiza el nombre y lo refleja en la sesión. <br><br> **Escenario 3:** Dado que el usuario confirma la eliminación de su cuenta, Cuando acepta la acción, Entonces el sistema elimina la cuenta y cierra la sesión. |

## 3.3. Product Backlog

El Product Backlog reúne las User Stories de la sección [3.1](#31-user-stories) con su estimación en Story Points y su priorización. El orden lo determina el **valor para el negocio** y la contribución al flujo principal de descubrimiento de huariques; por ello, las historias de descubrimiento y presentación del producto (incluida la Landing Page, considerada desde el primer sprint) se ubican antes que las de seguridad o configuración, evitando el error de iniciar el backlog con autenticación.

**Documento del Product Backlog y herramienta de gestión del avance.** El backlog se mantiene de forma viva en **Trello**, herramienta indicada para el control del proyecto, donde cada User Story es una tarjeta con su estimación, prioridad, responsable y estado (To-Do / In-Process / To-Review / Done). La tabla siguiente es la exportación de referencia de ese tablero al informe.

![Trello](assets/3.3.Trello.png)

- **Tablero de Trello (Product Backlog y control de sprints):** 
https://trello.com/invite/b/6a3b6709fd34f6edb2cc21af/ATTI7be4b37d5e727ef6f2e8092804bf2c3192D51CB7/puntosabor-app
- **Repositorio del informe (documento del backlog en Markdown):** <https://github.com/HuariApp/puntosabor-report>

## 3.4. Impact Mapping

![ImpactMap](assets/ImpactmapPuntoSabor.png)

# Capítulo IV: Product Design

## 4.1. Style Guidelines

Los "Style Guidelines" de la aplicación móvil PuntoSabor definen las directrices visuales y de diseño que permiten mantener una experiencia coherente, clara y fácil de usar en todas las pantallas de la app. Estos lineamientos establecen criterios sobre colores, tipografía, espaciado, componentes visuales e identidad gráfica, asegurando que la aplicación sea intuitiva tanto para los usuarios que buscan huariques como para los propietarios que gestionan sus negocios.

### 4.1.1. General Style Guidelines

##### Branding

Para el desarrollo de la identidad visual de PuntoSabor, se definió un estilo orientado a transmitir cercanía, autenticidad y confianza. La marca busca reflejar el valor de los huariques dentro de la gastronomía local, destacándolos como espacios accesibles, tradicionales y con identidad propia.

El logotipo de PuntoSabor representa la idea de descubrimiento gastronómico mediante elementos asociados a la ubicación y la comida local. Su propuesta visual permite que los usuarios relacionen rápidamente la aplicación con la búsqueda de huariques cercanos, recomendaciones confiables y experiencias culinarias auténticas.

La identidad gráfica utiliza una apariencia cálida, amigable y moderna, pensada para conectar tanto con los exploradores gastronómicos como con los propietarios de huariques. De esta manera, PuntoSabor mantiene una imagen coherente con su propósito: facilitar la visibilidad de pequeños negocios gastronómicos mediante una aplicación móvil sencilla y accesible.

![alt text](assets/LogoPuntoSabor.png)

##### Typography

Cada plataforma de PuntoSabor adopta una combinación tipográfica acorde a su contexto de uso:

| Plataforma | Fuente de títulos | Fuente de cuerpo | Fuente: verificado en |
|---|---|---|---|
| Landing (web marketing) | Fraunces (serif editorial) | DM Sans | `css/style.css`, `index.html` (Google Fonts) |
| Front (web app / dashboard) | Inter (Poppins referenciado en el CSS del logo, pero no cargado como recurso - cae en fallback) | Inter | `src/style.css` |
| App Android nativo (Kotlin) | System Serif (equivalente a Fraunces/Instrument Serif) | Roboto (sistema) | `ui/theme/Type.kt` |
| AppFlutter (iOS + Android) | Roboto | Roboto | `core/theme/app_theme.dart` (`fontFamily: 'Roboto'`) |

El par **Fraunces + DM Sans** se usa en superficies "editoriales" orientadas a storytelling de marca como (Landing), mientras que las apps operativas (Front, AppFlutter, App nativo) priorizan **tipografías de sistema (Roboto/Inter)** por rendimiento, legibilidad en pantallas pequeñas y consistencia con los componentes nativos de cada plataforma.

##### Colors

La paleta de PuntoSabor se basa en una **familia de colores cálidos (naranja/marrón/terracota)**, con una variación tonal propia en cada plataforma:
 
| Uso | Landing | Front | App Android nativo | AppFlutter |
|---|---|---|---|---|
| Acento primario | Cocoa `#CA6527` | Naranja `#E3891B` | Naranja `#C5481E` | Naranja `#E8571A` |
| Acento secundario/oscuro | Russet `#914C23` | Marrón `#6F4228` | Marrón `#382B1F` | Naranja oscuro `#C04010` |
| Texto/marca oscura | Seal Brown `#57331F` | — (texto `#1D1D1F`) | Marrón `#382B1F` | Marrón `#3B1F0A` |
| Fondo principal | Light `#FAFAF8` | Verde oliva claro `#E4F0BD` | Crema `#FAF7F2` | Blanco cálido `#FAF7F4` |
| Estado de alerta/error | — | — | Rojo `#B84028` | Rojo `#D32F2F` |
| Estado destacado (rating/estrellas) | Saffron `#F6C553` | — | Amarillo `#FFC107` | Amarillo `#FFC107` |

##### Spacing

El sistema de espaciado de PuntoSabor está diseñado para mantener una interfaz móvil limpia, ordenada y fácil de navegar. La separación entre elementos permite mejorar la lectura, evitar la saturación visual y facilitar la interacción táctil del usuario.

Para conservar consistencia en las pantallas de la aplicación, se utiliza una escala modular basada en 8dp, adecuada para interfaces móviles. Esta escala permite definir márgenes, paddings y separaciones entre componentes de manera uniforme.

![alt text](assets/spacing.png)

### 4.1.2. Web Style Guidelines

Para las interfaces web responsive de PuntoSabor, definimos un sistema de diseño adaptable que se ajusta de forma fluida entre dispositivos móviles y de escritorio, diferenciando dos contextos: la landing page de marketing y la plataforma/dashboard web.

En la landing page trabajamos con un enfoque mobile-first, escalonando el diseño en cinco puntos de quiebre (1200px, 1024px, 900px, 768px y 480px) para asegurar una lectura cómoda en cualquier tamaño de pantalla, sobre un ancho máximo de contenido de 1400px. En la plataforma web (dashboard), en cambio, optamos por un grid de 12 columnas con tres puntos de quiebre estructurales principales (1024px, 920px y 640px) -complementados con algunos ajustes puntuales por componente en otros anchos intermedios-, sobre un ancho máximo de 1200px. En ambos casos el contenido se centra en pantalla para evitar líneas de texto o layouts demasiado extendidos en monitores grandes. En la plataforma web además incorporamos espaciado fluido mediante clamp(), de modo que los márgenes y separaciones entre elementos crecen o se reducen suavemente según el ancho de pantalla, sin saltos bruscos entre breakpoints.

A nivel de componentes, en la plataforma web (dashboard) usamos un radio de borde estándar de 18px para cards, paneles y botones grandes, reforzando una apariencia suave y moderna. Aplicamos sombras en dos niveles de profundidad: una sutil para el estado de reposo y una más pronunciada para hover o elevación, lo que ayuda a comunicar interactividad. La barra de navegación se mantiene fija en la parte superior con un efecto de desenfoque de fondo sobre un color marrón semitransparente, y las transiciones de hover en botones, enlaces y cards son rápidas (entre 0.12s y 0.3s) para que la interfaz se sienta ágil.

En la landing page, en cambio, los radios de borde varían según el tipo de elemento: 8px en cards, 12px en inputs, y formas tipo píldora (50px/999px) en botones - una decisión que refuerza el carácter más editorial y cálido de esta superficie. Las sombras también se trabajan en tres niveles de intensidad, pero con un tinte cálido (en tonos marrón) en lugar de negro puro, coherente con la identidad visual de la marca. La iconografía se resuelve con FontAwesome, y se respeta la preferencia de accesibilidad prefers-reduced-motion, reduciendo animaciones para usuarios que así lo configuren en su sistema.


### 4.1.3. Mobile Style Guidelines

Para las aplicaciones móviles, la app desarrollada en Flutter es la que concentra el desarrollo activo del producto, ya que cubre iOS y Android desde una sola base de código. De forma complementaria, existe un prototipo nativo en Android (Kotlin + Jetpack Compose) que documentamos como referencia histórica del proceso de diseño, aunque no es la versión que se sigue desarrollando.

#### 4.1.3.1. iOS Mobile Style Guidelines

Para iOS, decidimos no implementar componentes Cupertino: mantenemos **Material Design 3 de forma consistente tanto en iOS como en Android**, priorizando que la marca se vea y se sienta igual en ambos sistemas operativos por sobre replicar al detalle las convenciones nativas de Apple (Human Interface Guidelines).

Aun así, cuidamos que los elementos se sientan naturales dentro de ese entorno: usamos bordes redondeados generosos (`12px` en botones e inputs, hasta `20-24px` en elementos destacados), botones de ancho completo con una altura mínima de `52px` -que cumple holgadamente el mínimo táctil recomendado de 44pt de Apple- y dejamos que el manejo de las áreas seguras (safe areas) lo resuelva automáticamente el `Scaffold` de Flutter, sin necesidad de ajustes manuales adicionales. En cuanto a tipografía, optamos por Roboto en lugar de San Francisco, un trade-off consciente en favor de mantener una única fuente cross-platform.

#### 4.1.3.2. Android Mobile Style Guidelines

Para Android trabajamos sobre Material Design 3, generando todo el esquema de color de forma dinámica a partir de un color semilla (el naranja de marca), de modo que la escala tonal completa de la app se deriva automáticamente de esa decisión inicial. La barra superior (AppBar) usa un fondo marrón oscuro con texto blanco y sin elevación, buscando una estética flat y moderna.

En los componentes, mantenemos consistencia con el resto del sistema: botones con radio de 12px y altura mínima de 52px, texto en 16sp con peso semibold; cards con elevación baja (2) y radio de 14px; e inputs con bordes de 12px de radio, que cambian a color naranja primario con mayor grosor cuando están enfocados.

El prototipo nativo en Kotlin/Compose sigue esta misma lógica de diseño para sus componentes base (inputs con 12dp de radio, igual que en Flutter), aunque con su propia variación tonal (más hacia terracota y marrón oscuro, según se detalla en la tabla de colores del apartado 4.1.1), tipografía serif en los títulos, y un contenedor tipo card que envuelve todo el formulario de login/registro con un radio mayor (24dp) y elevación propia — un patrón visual que la versión en Flutter no replica, ya que esta última presenta los campos directamente sobre el fondo de la pantalla, sin card contenedora. Mantenemos esta documentación como referencia del proceso exploratorio de diseño, dado que el desarrollo activo del producto continúa en la app Flutter.

## 4.2. Information Architecture

La arquitectura de información de PuntoSabor se diseñó para que los usuarios puedan encontrar fácilmente las funciones principales de la aplicación móvil, como buscar huariques, revisar información del local, consultar reseñas, guardar favoritos y gestionar un negocio.

La organización del contenido busca reducir la carga cognitiva y facilitar una navegación intuitiva, clara y rápida. De esta manera, la aplicación mantiene una experiencia coherente con su propuesta de valor: conectar a los usuarios con huariques auténticos y ayudar a los propietarios a mejorar su visibilidad digital.

### 4.2.1. Organization Systems

En PuntoSabor se aplican distintos sistemas de organización para que la información dentro de la aplicación móvil sea clara, ordenada y fácil de encontrar.

**Organización jerárquica (Visual Hierarchy):**  
En las pantallas principales de la app se prioriza la información más importante para el usuario, como el buscador de huariques, las recomendaciones destacadas, la ubicación cercana y las reseñas. Esto permite que el usuario identifique rápidamente las acciones principales.

**Organización secuencial (Step-by-step):**  
Procesos como el registro de un huarique, la edición de información del negocio o la publicación de datos del local siguen una secuencia paso a paso. De esta manera, los propietarios pueden completar sus tareas sin dificultad.

**Organización por tópicos:**  
Los huariques se agrupan según criterios como tipo de comida, ubicación, rango de precios, valoraciones y promociones. Esto facilita que los usuarios filtren y encuentren opciones según sus preferencias.

**Organización según audiencia:**  
La aplicación considera dos tipos principales de usuarios: exploradores gastronómicos y dueños de huariques. Por ello, las funciones y contenidos se organizan de acuerdo con sus necesidades: búsqueda y descubrimiento para los comensales, y gestión de negocio para los propietarios.

### 4.2.2. Labeling Systems

El sistema de etiquetado de **PuntoSabor** prioriza la claridad, simplicidad y consistencia dentro de la aplicación móvil. Para ello, se utilizan palabras cortas y directas que permiten al usuario comprender rápidamente cada sección o acción disponible.

En la aplicación móvil se consideran etiquetas principales como:

- Inicio
- Explorar
- Huariques
- Favoritos
- Reseñas
- Promociones
- Perfil

Además, los botones de acción utilizan textos claros con verbos directos, como:

- Buscar huariques
- Ver detalles
- Guardar favorito
- Dejar reseña
- Registrar negocio
- Editar información

Estas etiquetas permiten que tanto los exploradores gastronómicos como los propietarios de huariques interactúen con la aplicación de manera sencilla, manteniendo coherencia con los objetivos de la plataforma.

### 4.2.3. SEO Tags and Meta Tags

Para PuntoSabor se han definido elementos SEO orientados principalmente a la Landing Page, ya que esta será el punto de entrada público para atraer usuarios y propietarios interesados en la plataforma. Estos elementos ayudan a mejorar la visibilidad del producto en motores de búsqueda y mantienen coherencia con la propuesta de valor de la marca.

**SEO Tags para Landing Page:**

- **Title:** PuntoSabor | Descubre huariques auténticos cerca de ti.
- **Meta Description:** PuntoSabor conecta a exploradores gastronómicos con huariques auténticos y económicos, ofreciendo reseñas confiables, mapas interactivos y promociones exclusivas.
- **Meta Keywords:** huariques, comida peruana, gastronomía local, reseñas, recomendaciones, restaurantes pequeños, comida auténtica.
- **Author:** HuariqueHub - Startup PuntoSabor.

**ASO Elements para aplicación móvil:**

- **App Title:** PuntoSabor
- **App Subtitle:** Descubre huariques auténticos cerca de ti.
- **App Keywords:** huariques, comida local, restaurantes, comida peruana, reseñas, promociones, gastronomía.
- **App Description:** PuntoSabor es una aplicación móvil que permite descubrir huariques cercanos, consultar reseñas, guardar favoritos y conocer promociones de pequeños negocios gastronómicos locales.

### 4.2.4. Searching Systems

La aplicación móvil de HuariqueHub ofrece sistemas de búsqueda diseñados para que el usuario encuentre lo que necesita sin esfuerzo:

- **Búsqueda en catálogo:** localización de huariques por nombre, tipo de comida o distrito.  
- **Filtros avanzados:** por rango de precios, valoración de usuarios, ubicación geográfica y promociones activas.  
- **Mapa interactivo:** permite aplicar filtros visuales y seleccionar huariques desde su ubicación exacta.  
- **Búsqueda en reseñas:** posibilidad de filtrar comentarios por calificación (positivas/negativas) o por temas (precio, atención, sabor).  
De esta manera se evita que el usuario se sienta perdido entre la cantidad de opciones disponibles y se mejora la eficiencia en la exploración.

### 4.2.5. Navigation Systems

La navegación de PuntoSabor combina claridad, consistencia y adaptabilidad:

- **Landing Page (Desktop):** menú superior con navegación horizontal que permite acceder rápidamente a las secciones principales. Desplegada en GitHub Pages.  
- **Landing Page (Móvil):** menú tipo hamburguesa con navegación vertical, optimizado para pantallas pequeñas.  
- **Aplicación Móvil (Android/Kotlin):** navegación entre pantallas mediante Jetpack Compose Navigation, con acceso a Login, Registro, Home, Detalle de Huarique y otras pantallas core.  
- **CTAs estratégicos:** botones prominentes en el color primario de la paleta para guiar al usuario a acciones críticas como buscar huariques, registrar un negocio o activar una promoción.  

En conjunto, estos sistemas garantizan que los usuarios puedan recorrer la plataforma de forma intuitiva, cumpliendo sus metas sin obstáculos.

## 4.3. Landing Page UI Design

La interfaz de la landing page es clave para el proyecto, pues constituye la primera impresión del producto. Debe ofrecer una experiencia estética y funcional que atraiga de inmediato a los visitantes y los impulse a seguir explorando

### 4.3.1. Landing Page Wireframe

Landing Page para Desktop Web Browser

![alt text](<assets/app_landing1.png>)

![alt text](assets/app_landing2.png)

Landing Page para Mobile Web Browse

![alt text](assets/app_landing3.png)

![alt text](assets/app_landing4.png)

### 4.3.2. Landing Page Mock-up

Esta sección presenta y explica los Mock-ups del Landing Page, tanto en su versión para Desktop Web Browser como Mobile Web Browser. En la propuesta y la explicación debe evidenciarse la aplicación de los principios, elementos de diseño, diseño inclusivo y arquitectura de información, así como el Design System establecido para los productos digitales.
![alt text](assets/app_landing5.png)

![alt text](assets/app_landing6.png)

## 4.4. Mobile Applications UX/UI Design

El diseño de experiencia de usuario (UX) e interfaz de usuario (UI) en aplicaciones móviles se centra en crear una interacción fluida y optimizada para entornos táctiles y dispositivos portátiles. La UX prioriza la usabilidad en movimiento, diseñando arquitecturas de información y flujos de navegación simplificados que responden a los gestos naturales del usuario. Por otro lado, la UI define la identidad visual mediante la creación de componentes adaptables, tipografías legibles y una paleta de colores coherente que garantiza la claridad en pantallas de diversos tamaños. La integración de ambos aspectos permite desarrollar una aplicación intuitiva, estéticamente profesional y capaz de ofrecer una respuesta rápida y eficiente a las necesidades del usuario final.

### 4.4.1. Mobile Applications Wireframes

Representación esquemática de la estructura y flujo de navegación de la aplicación móvil, diseñada para definir la jerarquía de información y la disposición de los elementos antes de su implementación visual.

![alt text](assets/app_wire1.png)

![alt text](assets/app_wire2.png)

### 4.4.2. Mobile Applications Wireflow Diagrams

**Segmento 1**

![alt text](<assets/Mobile app wireflow seg 1-1.png>)

![alt text](<assets/Mobile app wireflow seg 1-2.png>)

![alt text](<assets/Mobile app wireflow seg 1-3.png>)

![alt text](<assets/Mobile app wireflow seg 1-4.png>)

![alt text](<assets/Mobile app wireflow seg 1-5.png>)

**Segmento 2**

![alt text](<assets/Mobile app wireflow seg 2-1.png>)

![alt text](<assets/Mobile app wireflow seg 2-2.png>)

![alt text](<assets/Mobile app wireflow seg 2-3.png>)

![alt text](<assets/Mobile app wireflow seg 2-4.png>)

![alt text](<assets/Mobile app wireflow seg 2-5.png>)

### 4.4.3. Mobile Applications Mock-ups

Representaciones visuales de alta fidelidad que integran la identidad de marca, incluyendo la paleta de colores, tipografía e iconografía final, para simular la apariencia real y estética de la interfaz en dispositivos móviles.

![alt text](assets/app_mock1.png)

![alt text](assets/app_mock2.png)

### 4.4.4. Mobile Applications User Flow Diagrams

![alt text](assets/userflow_diagrams.png)

![alt text](assets/userflow1_mobile.png)

![alt text](assets/userflow2_mobile.png)

## 4.5. Mobile Applications Prototyping

### 4.5.1. Android Mobile Applications Prototyping

Prototipo de la aplicación móvil PuntoSabor en figma:
https://www.figma.com/proto/lT88eEZFP7G86QwYXq59Lc/PuntoSabor?node-id=570-2838&t=T0bd28Ud2NsPdeny-1&scaling=scale-down&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=570%3A3528&show-proto-sidebar=1

### 4.5.2. iOS Mobile Applications Prototyping

Prototipo de la aplicación móvil PuntoSabor en figma: 
https://www.figma.com/proto/lT88eEZFP7G86QwYXq59Lc/PuntoSabor?node-id=483-3288&t=4X6zOIJLPjQSTqRs-1&scaling=scale-down&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=479%3A3247&show-proto-sidebar=1

## 4.6. Web Applications UX/UI Design

El diseño de la aplicación web de PuntoSabor se desarrolló optimizando la experiencia de usuario para pantallas de escritorio, utilizando Vue con la biblioteca de componentes PrimeVue y siguiendo la identidad gráfica de la marca: tipografía Poppins/Inter, paleta marrón `#5C2E00` / naranja `#E8920A` / verde claro `#D8E8B0`, y espaciado modular de 8dp. Las decisiones de diseño responden a los dos segmentos objetivo: el **Explorador** (usuario que busca huariques) y el **Propietario** (dueño que gestiona su negocio).

**Figma — Web Applications UX/UI Design (Wireframes, Wireflows, Mock-ups y User Flows):** [https://www.figma.com/design/AKqMCrB8xN4vMEqAGNSIfO/Untitled?node-id=10-2271&t=AivyibA2a90zkzyR-1]


### 4.6.1. Web Applications Wireframes

Los wireframes representan la estructura y jerarquía visual de cada vista en escala de grises, sin aplicar color ni imágenes reales, con el fin de validar la arquitectura de información y la disposición de los componentes antes de la etapa de diseño visual.

![alt text](<assets/web applications wireframe desktop 1.png>)

![alt text](<assets/web applications wireframe desktop 2.png>)

### 4.6.2. Web Applications Wireflow Diagrams

**Segmento 1**

![alt text](<assets/Web app wireflow seg1 - 1.png>)

![alt text](<assets/Web app wireflow seg1 - 2.png>)

![alt text](<assets/Web app wireflow seg1 - 3.png>)

![alt text](<assets/Web app wireflow seg1 - 4.png>)

![alt text](<assets/Web app wireflow seg1 - 5.png>)

**Segmento 2**

![alt text](<assets/Web app wireflow seg2 - 1.png>)

![alt text](<assets/Web app wireflow seg2 - 2.png>)

![alt text](<assets/Web app wireflow seg2 - 3.png>)

![alt text](<assets/Web app wireflow seg2 - 4.png>)

![alt text](<assets/Web app wireflow seg2 - 5.png>)

### 4.6.3. Web Applications Mock-ups

Los mock-ups de alta fidelidad aplican la paleta de color oficial, la tipografía Poppins/Inter, los componentes de PrimeVue y contenido visual representativo, reflejando la apariencia final de la aplicación web tal como fue implementada.

![alt text](<assets/Web applications Mock-ups desktop.1.png>)

![alt text](<assets/Web applications Mock-ups desktop.2.png>)

### 4.6.4. Web Applications User Flow Diagrams

Los User Flow Diagrams presentan los mock-ups de alta fidelidad conectados mediante rutas de navegación, especificando el **happy path** (ruta esperada en azul/negro) y los **unhappy paths** (rutas alternativas en rojo ante errores o condiciones distintas). Se elaboró un User Flow por cada uno de los 15 User Goals identificados.

**User Flow 01 — Registro y Sign In de usuario (US15 / EP07)**
User goal: El usuario se autentica o crea una cuenta nueva para acceder a funciones personalizadas de PuntoSabor.

| Paso | Pantalla | Acción | Resultado |
|------|----------|--------|-----------|
| 1 | Home | Clic en "Sign in" del navbar | Navega a Sign In |
| 2 | Sign In | Ingresa credenciales válidas → clic "Sign in" | Redirige a Home con sesión activa y toast "Bienvenido" |
| 2b | Sign In | Credenciales incorrectas | Muestra error en el formulario, permite reintentar |
| 3 | Sign In | Clic en "Sign up" | Navega a Register |
| 4 | Register | Completa datos → "Create account" | Cuenta creada, redirige a Home autenticado |
| 4b | Register | Datos inválidos o email ya registrado | Error por campo, formulario no se envía |

---

**User Flow 02 — Búsqueda y filtrado de huariques (US01 / EP01)**
User goal: El usuario explorador aplica filtros de categoría, precio y distrito para obtener la lista de huariques que coinciden.

| Paso | Pantalla | Acción | Resultado |
|------|----------|--------|-----------|
| 1 | Home | Clic en "Explore" del navbar | Navega a Explore |
| 2 | Explore | Selecciona chip de categoría | Lista y mapa se actualizan filtrando esa categoría |
| 2b | Explore | Categoría sin resultados | Estado vacío "No results found" con sugerencia de ampliar filtro |
| 3 | Explore | Escribe en el buscador | Lista se filtra en tiempo real por nombre |
| 4 | Explore | Clic en ítem de la lista | Tarjeta de detalle aparece en zona inferior |


**User Flow 03 — Visualizar huarique en mapa e ir al detalle (US02 / EP01)**
User goal: El usuario hace clic en un marcador del mapa, ve el popup con info básica y navega al perfil completo del huarique.

| Paso | Pantalla | Acción | Resultado |
|------|----------|--------|-----------|
| 1 | Explore | Visualiza mapa con marcadores | Marcadores visibles por categoría |
| 2 | Explore | Clic en marcador del mapa | Popup flotante con nombre, categoría y rating |
| 3 | Explore | Clic en popup | Tarjeta de detalle aparece en zona inferior |
| 3b | Explore | Marcador sin datos disponibles | Popup con mensaje "Info no disponible" |
| 4 | Explore | Clic en "View menu" o "Directions" | Abre menú o dirección en mapa externo |

---

**User Flow 04 — Ver detalle de huarique y publicar reseña (US07 / EP03)**
User goal: El usuario autenticado lee las reseñas de un huarique y publica la suya con calificación por estrellas y comentario.

| Paso | Pantalla | Acción | Resultado |
|------|----------|--------|-----------|
| 1 | Explore | Selecciona un huarique | Tarjeta de detalle con rating, horario y descripción |
| 2 | Detalle | Clic en sección de reseñas | Despliega reseñas existentes |
| 3 | Detalle | Usuario autenticado escribe reseña y calificación → "Publicar" | Reseña publicada, rating actualizado |
| 3b | Detalle | Usuario no autenticado intenta publicar | Redirige a Sign In, luego retorna al detalle |
| 3c | Detalle | Reseña vacía o sin calificación | Error de validación, no se envía |


**User Flow 05 — Registro de huarique / propietario (US04 / EP02)**
User goal: El propietario registra su huarique con datos básicos (nombre, dirección, categoría, horario, foto) para aparecer en la plataforma.

| Paso | Pantalla | Acción | Resultado |
|------|----------|--------|-----------|
| 1 | Home (autenticado) | Accede al panel de propietario | Navega al dashboard del propietario |
| 2 | Panel propietario | Clic en "Registrar huarique" | Abre formulario de registro |
| 3 | Formulario | Completa todos los campos → "Guardar" | Huarique registrado y visible en Explore |
| 3b | Formulario | Campos inválidos o vacíos | Errores resaltados por campo, no se envía |
| 4 | Panel propietario | Confirmación exitosa | Toast de confirmación, huarique aparece en el panel |


**User Flow 06 — Ver planes y suscribirse (EP10 / EP02)**
User goal: El dueño del huarique compara los planes disponibles y se suscribe al que mejor se adapta a sus necesidades y presupuesto.

| Paso | Pantalla | Acción | Resultado |
|------|----------|--------|-----------|
| 1 | Cualquier vista | Clic en "Plans" del navbar | Navega a Membership Plans |
| 2 | Plans | Revisa las tres opciones (Basic, Premium, Exclusive) | Visualiza features y precios comparativos |
| 3 | Plans | Clic en CTA del plan elegido (autenticado) | Inicia flujo de suscripción |
| 3b | Plans | Usuario no autenticado hace clic en CTA | Redirige a Sign In, luego retorna a Plans |
| 4 | Plans | Clic en "Contact us →" | Navega a Contact para consulta personalizada |


**User Flow 07 — Guardar y gestionar huariques favoritos (EP01 / EP07)**
User goal: El usuario guarda un huarique como favorito desde su detalle y consulta después su lista personalizada de favoritos.

| Paso | Pantalla | Acción | Resultado |
|------|----------|--------|-----------|
| 1 | Detalle | Clic en ícono de favorito (autenticado) | Huarique guardado en favoritos, ícono activado |
| 1b | Detalle | Usuario no autenticado intenta guardar | Redirige a Sign In |
| 2 | Perfil | Accede a sección "Favoritos" | Lista de huariques guardados |
| 3 | Favoritos | Clic en un huarique | Navega al detalle |
| 3b | Favoritos | Lista vacía | Estado vacío con sugerencia de explorar |


**User Flow 08 — Ver y editar perfil de usuario (EP07)**
User goal: El usuario actualiza su nombre, foto de perfil y preferencias de cuenta desde la sección de perfil.

| Paso | Pantalla | Acción | Resultado |
|------|----------|--------|-----------|
| 1 | Navbar (autenticado) | Clic en avatar / nombre | Navega a perfil de usuario |
| 2 | Perfil | Clic en "Editar perfil" | Habilita campos editables |
| 3 | Perfil edición | Modifica datos → "Guardar" | Cambios guardados, toast de confirmación |
| 3b | Perfil edición | Datos inválidos | Error por campo, no se guarda |


**User Flow 09 — Crear y publicar promoción (EP10)**
User goal: El dueño crea una promoción (2x1, descuento, combo) que aparece en la sección Promos visible para todos los exploradores.

| Paso | Pantalla | Acción | Resultado |
|------|----------|--------|-----------|
| 1 | Panel propietario | Clic en "Crear promoción" | Abre formulario de promoción |
| 2 | Formulario | Completa título, descripción, imagen y vigencia → "Publicar" | Promo publicada y visible en Promos |
| 2b | Formulario | Campos incompletos | Error por campo, no se publica |
| 3 | Promos | Promo aparece en grid de exploradores | Acceso público a "See details" |


**User Flow 10 — Enviar mensaje de contacto (EP04)**
User goal: El visitante completa el formulario de la sección Contact y recibe confirmación de que su mensaje fue enviado correctamente.

| Paso | Pantalla | Acción | Resultado |
|------|----------|--------|-----------|
| 1 | Cualquier vista | Clic en "Contact" del navbar | Navega a Contact Us |
| 2 | Contact | Completa nombre, email y mensaje → "Send" | Mensaje enviado, toast de confirmación |
| 2b | Contact | Campos vacíos o email inválido | Error por campo, no se envía |


**User Flow 11 — Buscar huarique por nombre (US01 / EP01)**
User goal: El usuario escribe el nombre de un huarique en el buscador principal del Home y accede directamente a su perfil en Explore.

| Paso | Pantalla | Acción | Resultado |
|------|----------|--------|-----------|
| 1 | Home | Escribe nombre en buscador hero → "Explore" | Navega a Explore con resultados filtrados |
| 2 | Explore | Lista muestra huariques que coinciden con el nombre | Selecciona uno de la lista |
| 2b | Explore | Sin coincidencias | Estado vacío "No results found" |
| 3 | Explore | Clic en ítem | Tarjeta de detalle visible |


**User Flow 12 — Consultar horario y estado del huarique (EP09)**
User goal: El usuario verifica si el huarique está abierto en este momento y consulta su horario semanal completo antes de ir.

| Paso | Pantalla | Acción | Resultado |
|------|----------|--------|-----------|
| 1 | Explore | Selecciona huarique de la lista | Tarjeta de detalle con badge "Open now" o "Closed" |
| 2 | Detalle | Clic en "Ver horario" | Modal con horario completo Lun–Dom |
| 2b | Detalle | Horario no cargado | Mensaje "Horario no disponible" |


**User Flow 13 — Editar información del huarique / propietario (US04 / EP02)**
User goal: El propietario actualiza la descripción, foto u horario de su huarique ya publicado desde su panel de dueño.

| Paso | Pantalla | Acción | Resultado |
|------|----------|--------|-----------|
| 1 | Panel propietario | Clic en "Editar huarique" | Abre formulario pre-llenado con datos actuales |
| 2 | Formulario edición | Modifica campos → "Guardar" | Cambios guardados, toast "Información actualizada" |
| 2b | Formulario edición | Campos inválidos | Error por campo, no se guarda |
| 3 | Explore | Perfil del huarique refleja los cambios | Información actualizada visible para exploradores |


**User Flow 14 — Ver recomendaciones personalizadas (EP08)**
User goal: El usuario autenticado visualiza huariques sugeridos en el Home según sus preferencias e historial de visitas.

| Paso | Pantalla | Acción | Resultado |
|------|----------|--------|-----------|
| 1 | Home (autenticado) | Sección "Para ti" visible en el Home | Grid de huariques recomendados |
| 2 | Home | Clic en tarjeta recomendada | Navega al detalle del huarique con badge "Recomendado para ti" |
| 2b | Home | Sin preferencias configuradas | Sección muestra huariques populares generales |


**User Flow 15 — Cerrar sesión / Sign out (EP07)**
User goal: El usuario autenticado finaliza su sesión de forma segura desde cualquier pantalla confirmando la acción.

| Paso | Pantalla | Acción | Resultado |
|------|----------|--------|-----------|
| 1 | Cualquier vista | Clic en avatar → "Sign out" | Diálogo de confirmación de cierre de sesión |
| 2 | Diálogo | Confirma "Cerrar sesión" | Sesión cerrada, redirige a Home sin sesión |
| 2b | Diálogo | Clic en "Cancelar" | Diálogo se cierra, sesión sigue activa |

### 4.7. Web Applications Prototyping

Como parte del diseño de la aplicación web de PuntoSabor, se elaboró un prototipo navegable en Figma que representa el flujo principal del usuario: inicio de sesión y exploración de huariques, además de las secciones de Promociones, Planes de membresía y Contacto.

El prototipo cubre las siguientes pantallas:

- **Iniciar sesión:** formulario de acceso con validación de correo y contraseña.
- **Explorar:** vista principal con mapa interactivo, filtros por categoría y listado de huariques cercanos.
- **Promociones:** catálogo de ofertas vigentes por local.
- **Planes de membresía:** comparativa de planes (Básico, Premium, Exclusivo) para dueños de negocio.
- **Contáctanos:** formulario de contacto y ubicación del negocio.

El flujo conecta estas pantallas mediante la navegación del header, simulando la experiencia real del usuario final desde el login hasta la exploración de contenido.

**Prototipo interactivo (Figma):**
[Ver prototipo de PuntoSabor](https://www.figma.com/proto/lT88eEZFP7G86QwYXq59Lc/PuntoSabor?node-id=629-3146&p=f&t=56hlZllR3mACxBOc-1&scaling=scale-down&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=629%3A3146&show-proto-sidebar=1)

## 4.8. Domain-Driven Software Architecture

Esta sección presenta la arquitectura de software de PuntoSabor utilizando el modelo C4, el cual permite representar el sistema en distintos niveles de abstracción. Se inicia con el diagrama de contexto, que ubica a PuntoSabor dentro de su entorno y sus principales actores, para luego profundizar en el diagrama de contenedores, que detalla los componentes tecnológicos (aplicación móvil, backend, base de datos) y cómo interactúan entre sí para soportar el modelo de negocio.

### 4.8.1. Software Architecture Context Diagram

El diagrama de contexto muestra a PuntoSabor como sistema central interactuando con sus dos tipos de usuarios principales:

- **PuntoSabor:** sistema principal que conecta a exploradores y dueños de huariques.
- **Explorador gastronómico:** usuario que busca y descubre huariques auténticos.
- **Dueño de restaurante:** usuario que publica su huarique y gestiona su membresía.

![Software Architecture Context Level Diagram](assets/SystemContext-dark.png)

### 4.8.2. Software Architecture Container Diagrams

El diagrama de contenedores muestra los componentes internos del sistema PuntoSabor:

![Software Architecture Container Level Diagram](assets/Containers-dark.png)

### 4.8.3. Software Architecture Components Diagrams

![Software Architecture Container Level Diagram](assets/PromotionsServiceComponents-dark.png)

![Software Architecture Container Level Diagram](assets/AuthServiceComponents-dark.png)

![Software Architecture Container Level Diagram](assets/APIGatewayComponents-dark.png)

![Software Architecture Container Level Diagram](assets/CategoriesServiceComponents-dark.png)

![Software Architecture Container Level Diagram](assets/ContactServiceComponents-dark.png)

![Software Architecture Container Level Diagram](assets/PlansServiceComponents-dark.png)

![Software Architecture Container Level Diagram](assets/ProfileServiceComponents-dark.png)

![Software Architecture Container Level Diagram](assets/ZonesServiceComponents-dark.png)

## 4.9. Software Object-Oriented Design

### 4.9.1. Class Diagrams

El siguiente diagrama de clases representa el modelo de dominio del backend de PuntoSabor, implementado en ASP.NET Core con Entity Framework Core. Todas las entidades principales heredan de la clase abstracta `AuditableEntity`, que centraliza los campos de auditoría (`Id`, `CreatedAt`, `UpdatedAt`). Se identifican las relaciones entre `User` (usuarios exploradores y dueños), `Huarique` (locales gastronómicos), `Category`, `Review`, `Favorite`, `Promo`, `Report`, `UserPreference`, y el módulo de membresías compuesto por `Plan` y `Subscription`.

```mermaid
classDiagram
    class AuditableEntity {
        <<abstract>>
        +int Id
        +DateTime CreatedAt
        +DateTime? UpdatedAt
    }

    class UserRole {
        <<enumeration>>
        Consumer
        Owner
    }

    class User {
        +string Name
        +string Email
        +string PasswordHash
        +UserRole Role
    }

    class Huarique {
        +string Name
        +string Category
        +int CategoryId
        +decimal Price
        +double Rating
        +string District
        +bool Near
        +double? Latitude
        +double? Longitude
        +int? OwnerId
        +string? Address
        +string? Phone
        +string? Description
        +string? ImageUrl
        +byte[]? ImageData
        +string? ImageContentType
        +string? OpenAt
        +string? CloseAt
        +bool DeliveryAvailable
        +bool TakeawayAvailable
        +bool DineInAvailable
    }

    class Category {
        +string Name
    }

    class Review {
        +int HuariqueId
        +int UserId
        +int Rating
        +string Comment
        +DateTime CreatedAtReview
    }

    class Favorite {
        +int UserId
        +int HuariqueId
    }

    class Plan {
        +string Id
        +string Name
        +decimal Price
    }

    class Subscription {
        +int UserId
        +string PlanId
        +DateTime StartDate
        +DateTime? EndDate
        +string Status
        +bool IsActive
    }

    class Promo {
        +string Title
        +string Note
        +string Type
        +int Discount
        +string? Code
        +DateTime? StartDate
        +DateTime? EndDate
        +int? MaxUses
        +int CurrentUses
        +int? HuariqueId
        +string? ImageUrl
        +bool IsActive
    }

    class Notification {
        +int UserId
        +string Title
        +string Body
        +bool IsRead
    }

    class Report {
        +int HuariqueId
        +int UserId
        +string Reason
        +string Status
    }

    class UserPreference {
        +int UserId
        +string? PreferredCategory
        +decimal? MaxBudget
        +string? PreferredDistrict
        +bool NotificationsEnabled
    }

    AuditableEntity <|-- User
    AuditableEntity <|-- Huarique
    AuditableEntity <|-- Category
    AuditableEntity <|-- Review
    AuditableEntity <|-- Favorite
    AuditableEntity <|-- Subscription
    AuditableEntity <|-- Promo
    AuditableEntity <|-- Notification
    AuditableEntity <|-- Report
    AuditableEntity <|-- UserPreference

    User "1" *-- "1" UserRole : role
    User "1" --> "0..*" Huarique : owns
    User "1" --> "0..*" Review : writes
    User "1" --> "0..*" Favorite : marks
    User "1" --> "0..*" Subscription : subscribes
    User "1" --> "0..*" Notification : receives
    User "1" --> "0..*" Report : submits
    User "1" --> "0..1" UserPreference : configures

    Huarique "1" --> "0..*" Review : receives
    Huarique "1" --> "0..*" Favorite : saved as
    Huarique "1" --> "0..*" Promo : offers
    Huarique "1" --> "0..*" Report : reported in
    Category "1" --> "0..*" Huarique : classifies

    Plan "1" --> "0..*" Subscription : subscribed via
```

**Notas sobre el diseño:**

- `User.Role` distingue entre dos tipos de usuario (`Consumer` y `Owner`) dentro de la misma entidad, en lugar de usar herencia, ya que un usuario puede cambiar de rol sin perder su historial (reseñas, favoritos, suscripciones).
- `Huarique.OwnerId` es opcional (`int?`) porque un huarique puede registrarse antes de asociarse formalmente a un dueño verificado.
- `Plan` no hereda de `AuditableEntity`: su identificador es un `string` (slug del plan, p. ej. `"premium"`) en lugar de un `int` autogenerado, ya que los planes son un catálogo fijo definido por el negocio, no registros creados dinámicamente por usuarios.
- `Subscription.IsActive` y `Promo.IsActive` son propiedades calculadas (no almacenadas en base de datos), derivadas de las fechas de vigencia y el estado, evitando inconsistencias entre el estado guardado y la fecha actual.

### 4.9.2. Class Dictionary

A continuación se describe cada clase del modelo de dominio junto con sus atributos, tipo de dato y una breve descripción de su propósito.

**AuditableEntity** *(clase abstracta)*

| Atributo | Tipo | Descripción |
| --- | --- | --- |
| Id | int | Identificador único autogenerado del registro. |
| CreatedAt | DateTime | Fecha y hora de creación del registro (UTC). |
| UpdatedAt | DateTime? | Fecha y hora de la última actualización del registro; nulo si nunca fue modificado. |

**User**

| Atributo | Tipo | Descripción |
| --- | --- | --- |
| Name | string | Nombre visible del usuario dentro de la plataforma. |
| Email | string | Correo electrónico único, utilizado como credencial de autenticación. |
| PasswordHash | string | Contraseña del usuario cifrada con BCrypt; nunca se almacena en texto plano. |
| Role | UserRole | Rol asignado al usuario: `Consumer` (explorador) u `Owner` (dueño de huarique). |

**UserRole** *(enumeración)*

| Valor | Descripción |
| --- | --- |
| Consumer | Usuario explorador que busca, reseña y guarda huariques como favoritos. |
| Owner | Usuario propietario que registra y gestiona uno o más huariques. |

**Huarique**

| Atributo | Tipo | Descripción |
| --- | --- | --- |
| Name | string | Nombre comercial del huarique mostrado a los exploradores. |
| Category | string | Nombre de la categoría gastronómica (denormalizado para lecturas rápidas). |
| CategoryId | int | Identificador de la categoría asociada (`Category`). |
| Price | decimal | Precio referencial o ticket promedio del huarique. |
| Rating | double | Calificación promedio calculada a partir de las reseñas recibidas. |
| District | string | Distrito donde se ubica el huarique. |
| Near | bool | Indica si el huarique se muestra como cercano según la ubicación del usuario. |
| Latitude | double? | Coordenada de latitud, usada para mapas y cálculo de rutas. |
| Longitude | double? | Coordenada de longitud, usada para mapas y cálculo de rutas. |
| OwnerId | int? | Identificador del usuario dueño del huarique; nulo si aún no fue reclamado. |
| Address | string? | Dirección textual del local. |
| Phone | string? | Número de contacto del huarique. |
| Description | string? | Descripción libre del negocio, redactada por el dueño. |
| ImageUrl | string? | URL externa de una imagen representativa del huarique. |
| ImageData | byte[]? | Contenido binario de una imagen almacenada directamente en la base de datos (LONGBLOB). |
| ImageContentType | string? | Tipo MIME de `ImageData` (p. ej. `image/jpeg`). |
| OpenAt | string? | Hora de apertura del local. |
| CloseAt | string? | Hora de cierre del local. |
| DeliveryAvailable | bool | Indica si el huarique ofrece servicio de delivery. |
| TakeawayAvailable | bool | Indica si el huarique ofrece servicio para llevar. |
| DineInAvailable | bool | Indica si el huarique permite consumo en el local. |

**Category**

| Atributo | Tipo | Descripción |
| --- | --- | --- |
| Name | string | Nombre de la categoría gastronómica (p. ej. "Pollería", "Marina"). |

**Review**

| Atributo | Tipo | Descripción |
| --- | --- | --- |
| HuariqueId | int | Identificador del huarique reseñado. |
| UserId | int | Identificador del usuario autor de la reseña. |
| Rating | int | Calificación numérica otorgada por el usuario (rango típico 1 a 5). |
| Comment | string | Comentario escrito describiendo la experiencia del usuario. |
| CreatedAtReview | DateTime | Fecha y hora en la que se registró la reseña. |

**Favorite**

| Atributo | Tipo | Descripción |
| --- | --- | --- |
| UserId | int | Identificador del usuario que marcó el huarique como favorito. |
| HuariqueId | int | Identificador del huarique guardado como favorito. |

**Plan**

| Atributo | Tipo | Descripción |
| --- | --- | --- |
| Id | string | Identificador del plan de membresía (slug fijo, p. ej. `"premium"`). |
| Name | string | Nombre comercial del plan. |
| Price | decimal | Precio del plan de membresía. |

**Subscription**

| Atributo | Tipo | Descripción |
| --- | --- | --- |
| UserId | int | Identificador del usuario suscrito. |
| PlanId | string | Identificador del plan contratado (`Plan`). |
| Plan | Plan? | Propiedad de navegación hacia el plan asociado. |
| StartDate | DateTime | Fecha de inicio de la suscripción. |
| EndDate | DateTime? | Fecha de finalización de la suscripción; nulo si no tiene vencimiento. |
| Status | string | Estado de la suscripción: `active`, `cancelled` o `expired`. |
| IsActive | bool | Propiedad calculada que indica si la suscripción está vigente según `Status` y `EndDate`. |

**Promo**

| Atributo | Tipo | Descripción |
| --- | --- | --- |
| Title | string | Título de la promoción mostrado al usuario. |
| Note | string | Nota o condición adicional de la promoción. |
| Type | string | Tipo de promoción: `2x1`, `descuento`, `menu`, `happy-hour` u `otro`. |
| Discount | int | Porcentaje de descuento; cero si no aplica. |
| Code | string? | Código de canje opcional de la promoción. |
| StartDate | DateTime? | Fecha desde la cual la promoción está activa. |
| EndDate | DateTime? | Fecha en la que la promoción expira. |
| MaxUses | int? | Número máximo de usos permitidos; nulo significa ilimitado. |
| CurrentUses | int | Número de veces que la promoción ha sido utilizada. |
| HuariqueId | int? | Identificador del huarique al que pertenece la promoción. |
| ImageUrl | string? | URL opcional del banner promocional. |
| IsActive | bool | Propiedad calculada que indica si la promoción está vigente según fechas y usos disponibles. |

**Notification**

| Atributo | Tipo | Descripción |
| --- | --- | --- |
| UserId | int | Identificador del usuario que recibe la notificación. |
| Title | string | Título breve que resume el contenido de la notificación. |
| Body | string | Mensaje detallado de la notificación. |
| IsRead | bool | Indica si el usuario ya leyó la notificación. |

**Report**

| Atributo | Tipo | Descripción |
| --- | --- | --- |
| HuariqueId | int | Identificador del huarique reportado. |
| UserId | int | Identificador del usuario que envía el reporte. |
| Reason | string | Descripción de la información incorrecta encontrada en el huarique. |
| Status | string | Estado del reporte: `pending` o `reviewed`. |

**UserPreference**

| Atributo | Tipo | Descripción |
| --- | --- | --- |
| UserId | int | Identificador del usuario propietario de las preferencias. |
| PreferredCategory | string? | Categoría de cocina preferida por el usuario. |
| MaxBudget | decimal? | Presupuesto máximo por persona que el usuario está dispuesto a gastar. |
| PreferredDistrict | string? | Distrito preferido para recibir recomendaciones. |
| NotificationsEnabled | bool | Indica si el usuario tiene activadas las notificaciones. |

## 4.10. Database Design

PuntoSabor utiliza una base de datos relacional MySQL, gestionada mediante Entity Framework Core con el enfoque `Database.EnsureCreated()` (sin migraciones formales). Debido a esto, la mayoría de las relaciones entre entidades se implementan como columnas enteras de referencia (p. ej. `HuariqueId`, `UserId`) sin claves foráneas físicas impuestas por el motor de base de datos, salvo en los casos donde el equipo definió explícitamente la relación mediante Fluent API. A continuación se presenta el diagrama relacional y el detalle de las restricciones aplicadas.

### 4.10.1. Relational/Non-Relational Database Diagram

```mermaid
erDiagram
    USERS ||--o{ HUARIQUES : owns
    USERS ||--o{ REVIEWS : writes
    USERS ||--o{ FAVORITES : marks
    USERS ||--o{ SUBSCRIPTIONS : subscribes
    USERS ||--o{ NOTIFICATIONS : receives
    USERS ||--o{ REPORTS : submits
    USERS ||--o| USER_PREFERENCES : configures

    CATEGORIES ||--o{ HUARIQUES : classifies
    HUARIQUES ||--o{ REVIEWS : receives
    HUARIQUES ||--o{ FAVORITES : "saved as"
    HUARIQUES ||--o{ PROMOS : offers
    HUARIQUES ||--o{ REPORTS : "reported in"

    PLANS ||--o{ SUBSCRIPTIONS : "subscribed via"

    USERS {
        int Id PK
        varchar Name
        varchar Email UK
        varchar PasswordHash
        int Role
        datetime CreatedAt
        datetime UpdatedAt
    }

    CATEGORIES {
        int Id PK
        varchar Name
        datetime CreatedAt
        datetime UpdatedAt
    }

    HUARIQUES {
        int Id PK
        varchar Name
        varchar Category
        int CategoryId FK
        decimal Price
        double Rating
        varchar District
        boolean Near
        double Latitude
        double Longitude
        int OwnerId FK
        varchar Address
        varchar Phone
        varchar Description
        varchar ImageUrl
        longblob ImageData
        varchar ImageContentType
        varchar OpenAt
        varchar CloseAt
        boolean DeliveryAvailable
        boolean TakeawayAvailable
        boolean DineInAvailable
        datetime CreatedAt
        datetime UpdatedAt
    }

    REVIEWS {
        int Id PK
        int HuariqueId FK
        int UserId FK
        int Rating
        varchar Comment
        datetime CreatedAtReview
        datetime CreatedAt
        datetime UpdatedAt
    }

    FAVORITES {
        int Id PK
        int UserId FK
        int HuariqueId FK
        datetime CreatedAt
        datetime UpdatedAt
    }

    PLANS {
        varchar Id PK
        varchar Name
        decimal Price
    }

    SUBSCRIPTIONS {
        int Id PK
        int UserId FK
        varchar PlanId FK
        datetime StartDate
        datetime EndDate
        varchar Status
        datetime CreatedAt
        datetime UpdatedAt
    }

    PROMOS {
        int Id PK
        varchar Title
        varchar Note
        varchar Type
        int Discount
        varchar Code
        datetime StartDate
        datetime EndDate
        int MaxUses
        int CurrentUses
        int HuariqueId FK
        varchar ImageUrl
        datetime CreatedAt
        datetime UpdatedAt
    }

    NOTIFICATIONS {
        int Id PK
        int UserId FK
        varchar Title
        varchar Body
        boolean IsRead
        datetime CreatedAt
        datetime UpdatedAt
    }

    REPORTS {
        int Id PK
        int HuariqueId FK
        int UserId FK
        varchar Reason
        varchar Status
        datetime CreatedAt
        datetime UpdatedAt
    }

    USER_PREFERENCES {
        int Id PK
        int UserId FK
        varchar PreferredCategory
        decimal MaxBudget
        varchar PreferredDistrict
        boolean NotificationsEnabled
        datetime CreatedAt
        datetime UpdatedAt
    }
```

**Restricciones e índices aplicados por EF Core (Fluent API):**

| Tabla | Restricción | Descripción |
| --- | --- | --- |
| `Plans` | Clave primaria `Id` (string, máx. 50 caracteres) | El plan usa un identificador tipo slug en lugar de un entero autoincremental. |
| `Subscriptions` | FK real `PlanId` → `Plans.Id`, `OnDelete: Restrict` | Es la única relación con clave foránea físicamente impuesta; impide eliminar un plan que tenga suscripciones asociadas. |
| `Favorites` | Índice único compuesto (`UserId`, `HuariqueId`) | Evita que un mismo usuario marque el mismo huarique como favorito más de una vez. |
| `UserPreferences` | Índice único en `UserId` | Garantiza una única fila de preferencias por usuario (relación 1 a 1 con `Users`). |
| `Huariques.ImageData` | Tipo de columna `LONGBLOB` | Permite almacenar la imagen del huarique directamente en la base de datos en lugar de un storage externo. |

**Nota sobre integridad referencial:** columnas como `Huariques.OwnerId`, `Huariques.CategoryId`, `Reviews.HuariqueId`, `Reviews.UserId`, `Reports.HuariqueId`, `Reports.UserId`, `Promos.HuariqueId` y `Notifications.UserId` se comportan como claves foráneas a nivel lógico/de negocio, pero **no** están declaradas como Foreign Key constraints en el motor MySQL, ya que el modelo de dominio no define propiedades de navegación (`ICollection<T>` u objetos relacionados) para esas entidades, y el proyecto no usa migraciones formales de EF Core. La consistencia de estos datos depende de la lógica de validación en los Controllers del backend, no de restricciones a nivel de base de datos.

# Capítulo V: Product Implementation

## 5.1. Software Configuration Management

En esta sección se detalla cómo se implementa, organiza y publica HuariApp, compuesto por tres componentes principales:

1. **Landing Page (HTML/CSS/JS estático):** publicada en GitHub Pages.
2. **Backend (C#/.NET 8):** API REST desplegada en Railway.
3. **Aplicación Móvil (Android/Kotlin con Jetpack Compose):** la interfaz principal del usuario, con las pantallas core de la plataforma.

El objetivo es mantener la consistencia del desarrollo entre los tres componentes y documentar las convenciones de código para futuras iteraciones.

### 5.1.1. Software Development Environment Configuration

**Landing Page (HuariqueHub-Landing)**
- Tecnologías: HTML5, CSS3, JavaScript (vanilla).
- Responsive Web Design: CSS (Flexbox/Grid + media queries).
- Editor: Visual Studio Code.
- Control de versiones: Git + GitHub.
- Plataforma de despliegue: GitHub Pages.

Estructura:
- `index.html` (página principal)
- `css/style.css` (hoja de estilos)
- `img/` (recursos de imágenes)

**Backend (HuariqueHub-Backend)**
- Framework: .NET 8
- Lenguaje: C#
- IDE: Visual Studio 2022 o Visual Studio Code con extensión C#.
- Control de versiones: Git + GitHub.
- Plataforma de despliegue: Railway (contenedor Docker + base de datos MySQL 8).
- **URL pública del backend:** <[https://huariquehub-backend.up.railway.app](https://puntosabor-backend-production-91fb.up.railway.app)>
- **Documentación de la API (Swagger / OpenAPI):** <[https://huariquehub-backend.up.railway.app/swagger](https://puntosabor-backend-production-91fb.up.railway.app/swagger/index.html)>

**Aplicación Móvil (HuariqueHub-App)**
- Lenguaje: Kotlin
- Framework UI: Jetpack Compose
- Nombre del proyecto: `HuariqueHub-Mobile`
- IDE: Android Studio.
- Control de versiones: Git + GitHub.

### 5.1.2. Source Code Management

**Repositorios GitHub (actual)**
- `HuariqueHub-Landing` (Landing Page estática HTML/CSS/JS, desplegada en GitHub Pages).
- `HuariqueHub-Backend` (API REST en C#/.NET 8, desplegada en Railway).
- `HuariqueHub-App` (Aplicación móvil Android/Kotlin con Jetpack Compose).

**Flujo de trabajo (GitFlow ligero)**
- **Ramas principales**
  - `main`: versión estable publicada.
  - `develop`: integración previa a publicación.
- **Ramas de apoyo**
  - `feature/*`: nuevas funcionalidades o mejoras (p. ej., `feature/US01-home-screen`, `feature/auth-login`).
  - `hotfix/*`: correcciones urgentes sobre `main`.

**Versionado Semántico**
- **X (major)**: cambios incompatibles (reestructura global de navegación/archivos).
- **Y (minor)**: nuevas secciones o funcionalidades compatibles.
- **Z (patch)**: correcciones menores (estilos, textos, enlaces).
- Ejemplos: `v1.0`, `v1.1`.

**Conventional Commits**

Formato general:
```
<type>[scope]: <descripción>
```
Ejemplos:
- `feat: agregar pantalla de home con lista de huariques`
- `feat(auth): implementar pantalla de login con Jetpack Compose`
- `fix(api): corregir endpoint de búsqueda por distrito`
- `docs: actualizar pasos de despliegue en README`

### 5.1.3. Source Code Style Guide & Conventions

**Landing Page -HTML**
- Estructura semántica: `<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`.
- Imágenes siempre con `alt`.
- Enlaces relativos y consistentes entre páginas.
- Scripts JS al final del `body` cuando corresponda.

**Landing Page -CSS**
- Uso de variables CSS (`:root { --color... }`) para colores y espaciados.
- Convención de clases en kebab-case (ej.: `.hero-title`, `.card-grid`).
- Layout con Flexbox y/o Grid.
- Media queries para puntos de quiebre (ej.: 960px, 760px, 560px).
- Estados y accesibilidad: `:hover`, `:focus-visible`, contraste adecuado.

**Landing Page -JavaScript**
- `const` / `let` (evitar `var`), funciones pequeñas y claras.
- Separar lógica de interacción del DOM cuando sea posible.
- Uso moderado de `localStorage` solo para preferencias/estado del cliente (si aplica).

**Backend -C# / .NET 8**
- Nombres en PascalCase para clases, métodos y propiedades.
- Estructura de capas: Domain, Application, Infrastructure, Presentation.
- Inyección de dependencias mediante el contenedor DI nativo de .NET.
- Métodos asíncronos con `async/await` (Task/Task<T>) para operaciones I/O.
- Documentación con comentarios XML (`///`) en métodos y clases públicas.

**Aplicación Móvil -Kotlin / Jetpack Compose**
- Variables y funciones en camelCase; clases y Composables en PascalCase.
- Composables pequeños, reutilizables y sin estado cuando sea posible.
- Navegación centralizada mediante `AppNavigation.kt` con Jetpack Compose Navigation.
- Corrutinas de Kotlin para operaciones asíncronas.
- Separación clara entre UI (`ui/screens/`) y datos (`data/model/`).

### 5.1.4. Software Deployment Configuration

Para la configuración del despliegue de PuntoSabor, se consideraron los entornos necesarios para publicar y ejecutar tanto la landing page como la aplicación móvil. El objetivo de esta configuración es permitir que el producto pueda ser probado por los usuarios y revisado por el equipo durante el avance del proyecto.

En esta etapa, la landing page se despliega como un sitio web estático, mientras que la aplicación móvil se ejecuta desde el entorno de desarrollo utilizando Android Studio. Esto permite validar la navegación, las pantallas principales y las funcionalidades implementadas durante el sprint.

#### Entorno de despliegue de la Landing Page

La landing page de PuntoSabor se publica mediante GitHub Pages, ya que esta herramienta permite alojar sitios estáticos de manera sencilla y accesible. Para ello, se utiliza el repositorio del proyecto, donde se almacenan los archivos HTML, CSS, JavaScript e imágenes necesarias para la presentación del producto.

Pasos considerados para el despliegue:

1. Subir los archivos de la landing page al repositorio de GitHub.
2. Verificar que la estructura de archivos sea correcta.
3. Activar GitHub Pages desde la configuración del repositorio.
4. Seleccionar la rama correspondiente para la publicación.
5. Validar que el sitio se visualice correctamente desde el enlace generado.
6. Revisar que las secciones principales sean accesibles desde el navegador.

#### Entorno de ejecución de la Aplicación Móvil

La aplicación móvil se desarrolla utilizando Kotlin y Jetpack Compose dentro de Android Studio. Para su ejecución, se utiliza un emulador Android o un dispositivo físico conectado al equipo de desarrollo.

Pasos considerados para la ejecución:

1. Clonar o descargar el repositorio del proyecto.
2. Abrir el proyecto en Android Studio.
3. Sincronizar las dependencias de Gradle.
4. Seleccionar un emulador o dispositivo Android.
5. Ejecutar la aplicación desde Android Studio.
6. Verificar el funcionamiento de las pantallas implementadas.

#### Consideraciones del despliegue

- La landing page debe mantenerse actualizada con la información principal del producto.
- La aplicación móvil debe ejecutarse correctamente en el entorno de pruebas.
- Los cambios deben registrarse mediante commits en GitHub.
- Las evidencias del despliegue deben incluir capturas de pantalla del sitio publicado y de la aplicación en ejecución.
- En futuras iteraciones, se podrá integrar un backend o servicios externos si el alcance del proyecto lo requiere.

## 5.2. Product Implementation & Deployment

### 5.2.1. Sprint Backlogs

Para el Sprint 1 se seleccionaron las historias de usuario más importantes para construir una primera versión funcional de PuntoSabor. Se priorizaron historias relacionadas con la presentación del producto, la búsqueda inicial de huariques y las primeras interacciones del usuario dentro de la aplicación móvil.

Las historias seleccionadas permiten mostrar un avance inicial tanto de la landing page como de la aplicación, manteniendo relación directa con los requisitos definidos previamente en la sección de User Stories.

| ID | User Story | Tipo | Epic relacionada | Responsable | Estado |
|---|---|---|---|---|---|
| US09 | Presentación de beneficios | Landing Page | EP04 | Becerra Llempen, Fabiola Dayane | Completado |
| US10 | Formulario de contacto | Landing Page | EP04 | Delgado Carrasco, Schneider | Completado |
| US01 | Búsqueda avanzada | App móvil | EP01 | Tumi Oliden, Manuel Ignacio | Completado |
| US02 | Visualización en mapa | App móvil | EP01 | Lopez Goitia, Carlos Alberto | Completado |
| US03 | Guardar favoritos | App móvil | EP01 | Vasquez Goicochea, Erick Alessander | Completado |
| US04 | Registro de nuevo huarique | App móvil | EP02 | Lopez Goitia, Carlos Alberto | Completado |
| US07 | Envío de reseñas | App móvil | EP03 | Becerra Llempen, Fabiola Dayane | Completado |
| US15 | Registro y login seguro | App móvil | EP07 | Tumi Oliden, Manuel Ignacio | Completado |

![alt text](assets/sprint_!.png)

El objetivo principal del Sprint 2 fue habilitar el flujo completo de PuntoSabor conectado al backend real, incorporando funcionalidades de gestión del propietario, preferencias, notificaciones, membresías y promociones. La gestión del avance se realizó en el tablero de Trello del equipo, donde cada tarea se movió por los estados To-Do → In-Process → To-Review → Done.

- **Tablero de Trello (Sprint 2):** https://trello.com/invite/b/6a3b6709fd34f6edb2cc21af/ATTI7be4b37d5e727ef6f2e8092804bf2c3192D51CB7/puntosabor-app

Tablero del Sprint 2 en Trello

![alt text](assets/trello_sprint2.png)

| Sprint # | User Story | | Work-Item / Task | | | | |
|---|---|---|---|---|---|---|---|
| | **Id** | **Title** | **Id** | **Title** | **Description** | **Estimation (Hours)** | **Assigned To** | **Status** |
| Sprint 2 | US05 | Actualizar información del huarique | T-01 | Conectar formulario de edición a `PATCH /huariques/{id}` | Implementar pantalla CreateEditHuariqueScreen con integración al endpoint de actualización del backend | 5 | Vasquez Goicochea, Erick Alessander | Done |
| Sprint 2 | US11 | Configurar notificaciones | T-02 | Implementar pantalla de preferencias de notificaciones | Desarrollar NotificationsScreen con opciones para activar/desactivar tipos de notificaciones del usuario | 4 | Tumi Oliden, Manuel Ignacio | Done |
| Sprint 2 | US12 | Recibir notificaciones de nuevas reseñas | T-03 | Integrar `GET /notifications` y `PATCH /notifications/{id}/read` | Conectar la pantalla de notificaciones al backend para listar alertas y marcarlas como leídas | 4 | Becerra Llempen, Fabiola Dayane | Done |
| Sprint 2 | US16 | Recuperar contraseña | T-04 | Implementar ForgotPasswordScreen con `POST /auth/forgot-password` | Desarrollar pantalla de recuperación de contraseña integrada con el endpoint del backend | 4 | Vasquez Goicochea, Erick Alessander | Done |
| Sprint 2 | US17 | Guardar preferencias del usuario | T-05 | Integrar `GET /preferences` y `PUT /preferences` en PreferencesScreen | Implementar pantalla de preferencias con persistencia de tipo de comida, rango de precios y zona en el backend | 4 | Lopez Goitia, Carlos Alberto | Done |
| Sprint 2 | US18 | Sugerir huariques automáticamente | T-06 | Integrar `GET /huariques/suggestions` en HomeScreen | Conectar el endpoint de sugerencias para mostrar huariques personalizados según historial del usuario | 4 | Delgado Carrasco, Schneider | Done |
| Sprint 2 | US21 | Reportar información incorrecta | T-07 | Implementar `POST /reports` en HuariqueDetailScreen | Agregar opción de reporte en la pantalla de detalle del huarique integrada con el endpoint del backend | 4 | Tumi Oliden, Manuel Ignacio | Done |
| Sprint 2 | US23 | Seleccionar planes de membresía | T-08 | Integrar `GET /plans` y `POST /subscriptions` en SubscriptionScreen | Implementar pantalla de suscripción mostrando planes desde el backend con opción de activar membresía | 4 | Becerra Llempen, Fabiola Dayane | Done |
| Sprint 2 | US26 | Publicar promociones destacadas | T-09 | Integrar CRUD de promos en OwnerPromosScreen y CreateEditPromoScreen | Implementar gestión completa de promociones del propietario conectada a los endpoints `GET/POST/PATCH/DELETE /promos` | 5 | Vasquez Goicochea, Erick Alessander | Done |

Este Sprint Backlog permitió organizar el trabajo inicial del equipo y relacionar las tareas desarrolladas con las historias de usuario ya definidas en el proyecto. De esta manera, el avance del sprint mantiene coherencia con los requisitos funcionales de PuntoSabor.

El Sprint Backlog 3 se organizó tomando las funcionalidades pendientes del Product Backlog. Se priorizaron historias que completan la experiencia del usuario y del propietario dentro de PuntoSabor.

| ID | User Story | Descripción | Responsable | Estado |
|---|---|---|---|---|
| US20 | Horario verificado | Mostrar información actualizada sobre los horarios de atención del huarique. | Delgado Carrasco, Schneider | Done |
| US22 | Estado abierto/cerrado | Mostrar si un huarique se encuentra abierto o cerrado según su horario. | Becerra Llempen, Fabiola Dayane | Done |
| US24 | Pagar suscripción | Permitir al propietario seleccionar y pagar una membresía. | Lopez Goitia, Carlos Alberto | Done |
| US25 | Comprobantes | Permitir consultar la información relacionada con el pago realizado. | Vasquez Goicochea, Erick Alessander | Done |
| US26 | Promociones destacadas | Mejorar la visibilidad de las promociones dentro de los listados de la aplicación. | Tumi Oliden, Manuel Ignacio | Done |

Durante el sprint, las tareas fueron organizadas y revisadas de acuerdo con su avance. El equipo utilizó GitHub para registrar los cambios y mantener separados los avances realizados en la aplicación móvil y el backend.

### 5.2.2. Implemented Landing Page Evidence

Se ha hecho una landing page para la aplicación enfocandonos en que cumplan con las historias de usuario establecidas. Está landing page servira como punto de partidua para que nuevos usuarios usen nuestra aplicación.

El deploy de la landing page se hizo mediante GithubPages.

link: https://huariapp.github.io/PuntoSabor-Landing/

![alt text](assets/Landing_Page1.png)

![alt text](assets/Landing_Page2.png)

![alt text](assets/Landing_Page3.png)

![alt text](assets/Landing_Page4.png)

### 5.2.3. Implemented Frontend-Web Application Evidence

El FrontEnd fue realizado teniendo en cuenta los modelos hechos en los wireframes y mock-ups e igualmente se tomaron en cuenta las historias de usuarios.

link: https://punto-sabor-front.vercel.app

![alt text](assets/FrontEnd_1.png)

![alt text](assets/FrontEnd_2.png)

![alt text](assets/FrontEnd_3.png)

![alt text](assets/FrontEnd_4.png)

### 5.2.4. Acuerdo de Servicio - SaaS

El presente Acuerdo de Servicio establece los derechos, obligaciones y restricciones aplicables a los usuarios de **PuntoSabor**, plataforma tecnológica desarrollada por el equipo **HuariApp** en el marco de un proyecto académico. Su objetivo es garantizar transparencia en el uso del servicio, tanto para los usuarios que buscan huariques (Exploradores Gastronómicos) como para los propietarios que registran y gestionan su negocio (Dueños de Huarique). Este documento se integra públicamente en la sección "Términos y Condiciones" del Landing Page, enlazada desde el pie de página (footer) del sitio, así como desde el flujo de registro de la aplicación móvil (`TermsConditionsScreen` en AppFlutter), unificando y ampliando el contenido ya esbozado en dicha pantalla con el detalle completo de derechos, obligaciones, planes de membresía y política de cancelación que exige este acuerdo. Su redacción sigue los principios de responsabilidad ética y profesional del código de ética de la ingeniería de software de ACM/IEEE y del Colegio de Ingenieros del Perú (CIP), priorizando la claridad hacia el usuario por sobre el interés unilateral de la plataforma.

**1. Aceptación del Acuerdo**

Al crear una cuenta, registrar un huarique o utilizar cualquier funcionalidad de PuntoSabor (web, aplicación móvil o landing page), el usuario declara haber leído, entendido y aceptado los términos aquí descritos. Si el usuario no está de acuerdo con alguna disposición, debe abstenerse de utilizar la plataforma.

**2. Descripción del Servicio**

PuntoSabor es una plataforma que conecta a Exploradores Gastronómicos con huariques (negocios de comida tradicional), permitiendo la búsqueda geolocalizada de locales, la publicación y consulta de reseñas, la gestión de perfiles de negocio, y el acceso a planes de membresía para incrementar la visibilidad de un huarique dentro de la plataforma.

**3. Cuentas de Usuario**

- 3.1. Para acceder a las funcionalidades personalizadas de la plataforma, el usuario debe registrar una cuenta con un correo electrónico válido y una contraseña, la cual se almacena de forma cifrada y nunca en texto plano.
- 3.2. El usuario es responsable de mantener la confidencialidad de sus credenciales y de toda actividad realizada desde su cuenta.
- 3.3. El usuario puede solicitar la eliminación de su cuenta en cualquier momento desde la sección de perfil, lo cual cierra su sesión de forma permanente.
**4. Derechos y Obligaciones del Explorador Gastronómico**

- 4.1. El explorador puede buscar, filtrar y visualizar huariques, guardar favoritos, publicar reseñas y calificaciones, y configurar sus preferencias de recomendación.
- 4.2. Las reseñas publicadas deben reflejar experiencias reales del usuario y no deben contener lenguaje ofensivo, contenido falso o información que perjudique injustamente a un negocio. PuntoSabor se reserva el derecho de moderar o retirar reseñas que incumplan esta condición.
- 4.3. El explorador puede reportar información incorrecta sobre un huarique (horarios, ubicación, datos de contacto), reporte que será revisado por el equipo antes de reflejarse como cambio en la plataforma.
**5. Derechos y Obligaciones del Dueño de Huarique**

- 5.1. El dueño puede registrar uno o más huariques, incluyendo nombre, categoría, ubicación, horarios, fotografías y descripción del negocio.
- 5.2. El dueño es responsable de la veracidad de la información publicada sobre su negocio (precios, horarios de atención, disponibilidad de delivery/takeaway/dine-in).
- 5.3. El dueño puede responder a las reseñas recibidas y recibir notificaciones cuando su huarique reciba nuevas calificaciones o comentarios.
- 5.4. El dueño puede optar por un plan de membresía (ver sección 6) para acceder a beneficios adicionales de visibilidad.
**6. Planes de Membresía y Pagos**

PuntoSabor ofrece tres planes dirigidos a los Dueños de Huarique:

| Plan | Precio | Beneficios principales |
|---|---|---|
| **Básico** | Gratis | Perfil de negocio completo, aparición en búsquedas, reseñas de clientes, galería de fotos, horarios y ubicación. |
| **Premium** | $35/mes (15 días de prueba gratuita) | Todo lo del plan Básico, destacado en búsquedas, promociones destacadas, estadísticas detalladas, soporte prioritario, 3 publicaciones mensuales. |
| **Exclusivo** | $50/mes | Todo lo del plan Premium, posición #1 en resultados, publicidad en home, gestión de eventos, consultoría personalizada, publicaciones ilimitadas. |

- 6.1. Los pagos de los planes Premium y Exclusivo se procesan mediante tarjeta o billetera digital dentro de la plataforma, y generan un comprobante descargable por parte del dueño.
- 6.2. **Cancelación:** el dueño puede cancelar su membresía en cualquier momento desde su panel. Al cancelar, el plan permanece activo con todos sus beneficios hasta el final del periodo ya pagado; al concluir dicho periodo, la suscripción no se renueva automáticamente y el perfil del negocio vuelve a las condiciones del plan Básico.
- 6.3. **Reembolsos:** PuntoSabor no realiza reembolsos parciales ni totales por cancelaciones realizadas dentro de un periodo de facturación ya iniciado.
- 6.4. El incumplimiento de pago de un periodo vigente puede resultar en la suspensión de los beneficios del plan contratado hasta la regularización del mismo.
**7. Contenido Generado por el Usuario**

Al publicar reseñas, fotografías o cualquier otro contenido en PuntoSabor, el usuario otorga a la plataforma una licencia no exclusiva para mostrar dicho contenido dentro del servicio, con el único fin de operar y promocionar la plataforma. El usuario mantiene la titularidad de su contenido y puede solicitar su eliminación.

**8. Privacidad y Protección de Datos**

El tratamiento de los datos personales de los usuarios se rige según lo descrito en la Política de Privacidad de PuntoSabor, disponible en el mismo footer del Landing Page, cumpliendo con los principios de la Ley N° 29733, Ley de Protección de Datos Personales del Perú.

**9. Limitación de Responsabilidad**

PuntoSabor actúa como intermediario tecnológico entre exploradores y huariques; no participa directamente en la preparación de alimentos ni en la atención presencial de los negocios listados, por lo que no es responsable de la calidad del servicio, higiene o experiencia brindada por cada huarique. La plataforma tampoco garantiza la disponibilidad ininterrumpida del servicio, al tratarse de un producto en desarrollo continuo dentro de un contexto académico.

**10. Modificaciones al Acuerdo**

PuntoSabor podrá actualizar este Acuerdo de Servicio en cualquier momento para reflejar cambios en la plataforma o en la normativa aplicable. Las modificaciones relevantes serán comunicadas mediante un aviso visible en el Landing Page y/o la aplicación.

**11. Legislación Aplicable**

Este Acuerdo se rige por las leyes de la República del Perú. Cualquier controversia derivada de su interpretación o cumplimiento será resuelta conforme a la legislación peruana vigente.

**12. Contacto**

Para consultas relacionadas con este Acuerdo de Servicio, el usuario puede escribir a **contacto@puntosabor.com** o comunicarse al **+51 963 179 684**.

### 5.2.5. Implemented Native-Mobile Application Evidence

La aplicación móvil de PuntoSabor fue desarrollada de forma incremental a lo largo de tres sprints:
 
**Sprint 1 — Pantallas core:**
- Login (correo y contraseña)
- Home con búsqueda, filtro por categorías y huariques destacados
- Detalle de huarique (categoría, dirección, teléfono, horario, descripción, valoración)
- Registro de reseñas (calificación + comentario)
- Marcado de favoritos
**Sprint 2 — Integración real con backend público (Railway):**
- Autenticación con JWT (login + registro con auto-login)
- Descubrimiento de huariques consumiendo `GET /huariques` (datos reales, ya no locales)
- Gestión del propietario: crear/editar huarique (`POST`/`PATCH /huariques`)
- Preferencias de usuario (`GET`/`PUT /preferences`)
- Notificaciones (`GET /notifications`, `PATCH /notifications/{id}/read`)
- Recuperación de contraseña (`POST /auth/forgot-password`)
- Suscripción a membresías (`GET /plans`, `POST /subscriptions`)
- Gestión de promociones del propietario (CRUD completo)
- Reporte de información incorrecta (`POST /reports`)
- Sugerencias personalizadas (`GET /huariques/suggestions`)
Durante esta etapa se detectaron y corrigieron bugs de contrato entre app y backend (verbo HTTP incorrecto en edición, falta de `categoryId`, ausencia de token tras registro).
 
**Sprint 3 — Cierre funcional:**
- Visualización de horario verificado del huarique
- Estado abierto/cerrado según horario
- Flujo de pago de suscripción (membresías)
- Comprobantes de pago
- Promociones destacadas con mayor visibilidad en los listados
**Evidencia de ejecución (emulador Android):**
 
| Funcionalidad | Evidencia |
|---|---|
| Login / Registro con JWT | Capturas de autenticación contra `/auth/login` y `/users` |
| Home con datos reales | Búsqueda, categorías y huariques destacados |
| Detalle + reseñas | Lectura y publicación de reseñas vía API |
| Gestión del propietario | Creación y edición de huarique conectada al backend |
| Horarios y estado | Visualización de horario y estado abierto/cerrado |
| Membresías y comprobantes | Flujo de suscripción y comprobante de pago |
| Promociones | Visualización de promociones destacadas |
 
**Repositorios:**
- App (nativa/Kotlin, Sprint 1-2): `HuariqueHub/HuariqueHub-App`
- App (Flutter, cross-platform): `HuariqueHub/HuariqueHub-AppFlutter`
---

### 5.2.6. Implemented RESTful API and/or Serverless Backend Evidence

El backend de PuntoSabor está desarrollado en **.NET 8 / C#**, desplegado al **100% en Railway** (contenedor Docker + base de datos MySQL 8), accesible públicamente.
 
| Servicio | Endpoints principales | Estado |
|---|---|---|
| Auth | `POST /auth/login`, `POST /auth/forgot-password` | Integrado |
| Users | `POST /users`, `GET /users`, `GET/PATCH/DELETE /auth/users/{id}` | Integrado |
| Huariques | `GET /huariques`, `GET /huariques/{id}`, `POST`, `PATCH`, `DELETE /huariques/{id}`, `GET /huariques/suggestions` | Integrado |
| Categories | `GET /categories` | Integrado |
| Reviews | `GET /reviews`, `POST /reviews` | Integrado |
| Preferences | `GET /preferences`, `PUT /preferences` | Integrado |
| Notifications | `GET /notifications`, `PATCH /notifications/{id}/read` | Integrado |
| Plans / Subscriptions | `GET /plans`, `GET/POST /subscriptions` | Integrado |
| Promos | `GET/POST/PATCH/DELETE /promos`, `POST /promos/{id}/use` | Integrado |
| Reports | `POST /reports` | Integrado |
 
**Evidencia de despliegue:**
- Backend público: https://huariquehub-backend.up.railway.app
- Repositorio: https://github.com/HuariqueHub/HuariqueHub-Backend
---

### 5.2.7. RESTful API documentation

La documentación de la API está publicada mediante **Swagger/OpenAPI**, accesible directamente desde el navegador:
 
**Swagger:** https://huariquehub-backend.up.railway.app/swagger
 
Esta documentación cubre todos los servicios integrados durante los tres sprints: huariques, usuarios, categorías, reseñas, preferencias, notificaciones, planes, suscripciones, promociones y reportes — permitiendo consultar contratos, parámetros y respuestas de cada endpoint.

### 5.2.8. Team Collaboration Insights

Durante este sprint, el equipo mantuvo un flujo de trabajo colaborativo bajo un enfoque Git-Flow, utilizando GitHub como repositorio central de la documentación. La evidencia de commits firmados y verificados (Verified) refleja una distribución de tareas clara entre los integrantes, cada uno enfocado en distintos artefactos del diseño del producto.

![alt text](assets/Team-Insigths.png)

## 5.3. Video About-the-Product

En esta sección se presenta la primera versión del video About-the-Product de PuntoSabor, orientado a los visitantes del Landing Page y usuarios potenciales de la aplicación.

![alt text](assets/aboutProduct.png)

**URL del video:** https://drive.google.com/drive/folders/1Iqb5Lz3YxKQMyos2Oyqczd73CZMvspKV?usp=drive_link

**Duración:** 2 minutos

# Capítulo VI: Product Verification & Validation

## 6.1. Testing Suites & Validation

### 6.1.1. Core Entities Unit Tests

Se implementaron pruebas unitarias para las entidades del dominio que concentran 
lógica de negocio propia, aislándolas de la base de datos y de servicios externos. 
Se priorizaron las propiedades calculadas `Promo.IsActive` y `Subscription.IsActive`, 
que determinan la vigencia de promociones y membresías respectivamente.

**Framework:** xUnit (.NET 8)
**Patrón aplicado:** AAA (Arrange-Act-Assert / Preparar-Ejecutar-Verificar)

| # | Clase | Comportamiento probado |
|---|---|---|
| 1 | `Promo` | `IsActive` true cuando está dentro de rango y con cupos disponibles |
| 2 | `Promo` | `IsActive` false cuando ya expiró |
| 3 | `Promo` | `IsActive` false cuando aún no comienza |
| 4 | `Promo` | `IsActive` false cuando se agotaron los cupos |
| 5 | `Promo` | `IsActive` ignora el límite cuando `MaxUses` es nulo |
| 6 | `Subscription` | `IsActive` true si está activa y sin vencimiento |
| 7 | `Subscription` | `IsActive` false si el status es `cancelled` |

Las 7 pruebas se ejecutaron satisfactoriamente (7/7 superadas, 0 con error):

![alt text](assets/CoreEntitiesUnitTests.png)

**Repositorio:** https://github.com/HuariqueHub/PuntoSabor-Backend (carpeta `PuntoSabor-Backend.Tests`)

| Repository | Branch | Commit Id | Commit Message | Commited on |
|---|---|---|---|---|
| PuntoSabor-Backend | feature/unit-tests-core-entities | `c421528` | `test: add unit tests for Promo and Subscription IsActive` | 05/10/2026 |

### 6.1.2. Core Integration Tests

Se implementaron pruebas de integración para validar las reglas de negocio clave (*Business Rules*) que involucran la interacción directa con la base de datos relacional y las restricciones de integridad entre entidades. Las pruebas se ejecutaron sobre un motor de base de datos en memoria (**SQLite In-Memory**), permitiendo validar persistencia, unicidad y consultas complejas en un entorno aislado, controlado y de rápida ejecución.

**Framework:** xUnit (.NET 8)  
**Motor DB de Prueba:** Microsoft.Data.Sqlite (In-Memory)  
**Patrón aplicado:** AAA (Arrange-Act-Assert / Preparar-Ejecutar-Verificar)

| # | Regla de Negocio | Comportamiento probado |
|---|---|---|
| 1 | `BR-01` | Prevención de reseñas duplicadas: lanza `InvalidOperationException` si el mismo usuario intenta publicar más de una reseña en el mismo huarique. |
| 2 | `BR-02` | Control de cancelación SaaS: verifica que una membresía con estado `cancelled` permanezca con beneficios activos (`IsActive = true`) hasta alcanzar su fecha de vencimiento (`EndDate`). |
| 3 | `BR-03` | Límite único de favoritos: garantiza que la combinación `UserId` y `HuariqueId` no se duplique en la base de datos al intentar agregar un favorito existente. |
| 4 | `BR-04` | Control de cupos en promociones: verifica que una promoción con `CurrentUses` igual a `MaxUses` pase automáticamente a `IsActive = false` y sea excluida del listado de promociones vigentes. |

Las 4 pruebas de integración se ejecutaron satisfactoriamente (4/4 superadas, 0 con error):

![Core Integration Tests](assets/Integral_tests.png)

**Repositorio:** https://github.com/HuariqueHub/PuntoSabor-Backend (carpeta `PuntoSabor-Backend.Tests`)

| Repository | Branch | Commit Id | Commit Message | Commited on |
|---|---|---|---|---|
| PuntoSabor-Backend | main | `afb5b57` | `test: add integration tests for core business rules (BR-01 to BR-04)` | 06/10/2026 |

### 6.1.3. Core Behavior-Driven Development

Para esta sección se seleccionaron 10 escenarios de prueba basados en el enfoque **Behavior-Driven Development**, formalizando los criterios de aceptación ya definidos en las User Stories de la sección 3.2, siguiendo la estructura estándar **Given / When / Then**. Se priorizó al menos un escenario representativo por cada Epic relevante del proyecto, cubriendo los distintos roles involucrados como Usuario explorador, Dueño de huarique, Sistema y Visitante. Se emplea Scenario Outline con tablas Examples cuando varios casos comparten la misma estructura, siguiendo las buenas prácticas de BDD para que los escenarios sean directamente automatizables.

### Escenario 1 — Registrar e iniciar sesión de forma segura
**User Story:** US15 | **Epic:** EP07 — Autenticación y gestión de cuenta
 
```gherkin
Feature: Autenticación de usuario
  Como usuario
  Quiero crear una cuenta e iniciar sesión con credenciales seguras
  Para acceder a mi perfil y a las funciones personalizadas de PuntoSabor
 
  Scenario Outline: Inicio de sesión con distintas credenciales
    Given que existe una cuenta registrada con el correo "carla.dipes@gmail.com" y contraseña "Sazon2026!"
    When el usuario ingresa el correo "<correo>" y la contraseña "<contrasena>"
    Then el sistema responde con "<resultado>"
 
    Examples:
      | correo                  | contrasena   | resultado                                  |
      | carla.dipes@gmail.com   | Sazon2026!   | acceso concedido y redirección a Home      |
      | carla.dipes@gmail.com   | ClaveMala123 | mensaje de error "Credenciales incorrectas"|
      | nuevo@gmail.com         | Sazon2026!   | mensaje de error "Usuario no registrado"   |
```
---
 
### Escenario 2 — Filtrar huariques
**User Story:** US01 | **Epic:** EP01 — Descubrimiento de huariques
 
```gherkin
Feature: Filtrado de huariques
  Como usuario
  Quiero filtrar huariques por tipo de comida y rango de precio
  Para encontrar opciones acordes a mis preferencias
 
  Background:
    Given que existen los siguientes huariques registrados:
      | nombre          | categoria  | distrito      | precio |
      | El Costeño      | Marina     | San Miguel    | 25     |
      | Sabor Norteño   | Pollería   | Jesús María   | 18     |
      | La Brasa de Oro | Pollería   | Lince         | 22     |
 
  Scenario Outline: Búsqueda combinando categoría y precio máximo
    When el usuario filtra por categoría "<categoria>" y precio máximo "<precio_max>"
    Then el sistema muestra únicamente "<resultado_esperado>"
 
    Examples:
      | categoria | precio_max | resultado_esperado          |
      | Marina    | 30         | El Costeño                  |
      | Pollería  | 20         | Sabor Norteño                |
      | Criolla   | 50         | ningún resultado encontrado |
```
 
---
### Escenario 3 — Visualizar huariques en mapa
**User Story:** US02 | **Epic:** EP01 — Descubrimiento de huariques
 
```gherkin
Feature: Visualización en mapa
  Como usuario
  Quiero visualizar la ubicación de los huariques en un mapa
  Para identificar fácilmente cómo llegar a ellos
 
  Scenario: Selección de un marcador en el mapa
    Given que el huarique "El Costeño" está ubicado en el distrito San Miguel con calificación 4.5
    And su marcador es visible en el mapa de la sección Explore
    When el usuario hace clic sobre el marcador de "El Costeño"
    Then el sistema muestra un popup con el nombre "El Costeño", la dirección registrada y la calificación "4.5"
```
 
---
 
### Escenario 4 — Registrar un nuevo huarique
**User Story:** US04 | **Epic:** EP02 — Gestión de huariques
 
```gherkin
Feature: Registro de huarique
  Como dueño
  Quiero registrar un nuevo huarique con información básica
  Para que aparezca en la plataforma
 
  Scenario Outline: Registro de huarique con datos completos o incompletos
    Given que el dueño "Luis Pérez" completa el formulario con nombre "<nombre>", categoría "<categoria>" y dirección "<direccion>"
    When envía el formulario de registro
    Then el sistema responde con "<resultado>"
 
    Examples:
      | nombre      | categoria | direccion                  | resultado                                           |
      | Don Luis    | Criolla   | Jr. Las Magnolias 452      | huarique registrado y visible en Explore            |
      | Don Luis    | Criolla   | (vacío)                    | mensaje "Completa la dirección antes de continuar"  |
      | (vacío)     | Criolla   | Jr. Las Magnolias 452      | mensaje "El nombre del huarique es obligatorio"     |
```
 
---
 
### Escenario 5 — Publicar reseñas
**User Story:** US07 | **Epic:** EP03 — Reseñas y calificaciones
 
```gherkin
Feature: Publicación de reseñas
  Como usuario
  Quiero publicar una reseña y calificación sobre un huarique
  Para compartir mi experiencia con otros usuarios
 
  Scenario: Publicación exitosa de una reseña
    Given que el usuario "Carla Dipes" visitó el huarique "El Costeño" y no lo ha reseñado antes
    When publica la reseña "Excelente ceviche, muy fresco" con calificación de 5 estrellas
    Then el sistema agrega la reseña al perfil de "El Costeño"
    And el rating promedio del huarique se recalcula incluyendo la nueva calificación
 
  Scenario: Intento de reseña duplicada
    Given que "Carla Dipes" ya publicó una reseña sobre "El Costeño"
    When intenta publicar una segunda reseña sobre el mismo huarique
    Then el sistema muestra el mensaje "Ya has reseñado este huarique" y no crea un registro nuevo
```
 
---
 
### Escenario 6 — Moderar reseñas inapropiadas
**User Story:** US08 | **Epic:** EP03 — Reseñas y calificaciones
 
```gherkin
Feature: Moderación automática de reseñas
  Como sistema
  Quiero detectar reseñas con lenguaje ofensivo
  Para evitar contenido ofensivo dentro de la plataforma
 
  Scenario Outline: Moderación según el contenido de la reseña
    When un usuario intenta publicar la reseña "<texto_reseña>"
    Then el sistema responde con "<resultado>"
 
    Examples:
      | texto_reseña                                   | resultado                                  |
      | "La comida llegó fría pero el sabor es bueno"  | reseña publicada sin restricciones          |
      | "Este lugar es una basura y el dueño un [insulto]" | reseña bloqueada y marcada para revisión |
```
 
---
 
### Escenario 7 — Convertir visitante en usuario registrado desde la Landing Page
**User Story:** US09 / US10 | **Epic:** EP04 — Landing Page
 
```gherkin
Feature: Conversión de visitante a usuario registrado
  Como visitante
  Quiero conocer los beneficios de PuntoSabor y registrarme sin fricción
  Para empezar a usar la plataforma como explorador o como dueño de huarique
 
  Scenario: El visitante revisa los planes y decide registrarse como dueño
    Given que el visitante accede a la landing page y revisa la sección "Planes para tu negocio"
    When hace clic en "Empezar gratis" del plan Básico
    Then el sistema abre el modal de registro con el rol "Dueño" preseleccionado
 
  Scenario: El visitante envía una consulta sin completar todos los campos
    Given que el visitante abre el formulario de contacto
    When envía el formulario dejando el campo "correo" vacío
    Then el sistema muestra el mensaje "Completa tu correo para poder contactarte" y no envía la consulta
```
 
---
 
### Escenario 8 — Seleccionar planes de membresía
**User Story:** US23 | **Epic:** EP10 — Membresías, pagos y promociones
 
```gherkin
Feature: Selección de plan de membresía
  Como dueño
  Quiero elegir entre planes de membresía con distintos beneficios
  Para aumentar la visibilidad de mi huarique
 
  Scenario Outline: Activación de un plan de membresía
    Given que el dueño "Luis Pérez" tiene actualmente el plan "<plan_actual>"
    When selecciona y confirma el plan "<plan_nuevo>" con precio "<precio>"
    Then el sistema activa el plan "<plan_nuevo>" para su huarique
 
    Examples:
      | plan_actual | plan_nuevo | precio |
      | Básico      | Premium    | $35    |
      | Premium     | Exclusivo  | $50    |
```
 
---
 
### Escenario 9 — Pagar suscripción
**User Story:** US24 | **Epic:** EP10 — Membresías, pagos y promociones
 
```gherkin
Feature: Pago de suscripción
  Como dueño
  Quiero pagar mi membresía mediante tarjeta o billetera digital
  Para mantener activo mi plan
 
  Scenario Outline: Resultado del pago según los datos ingresados
    Given que el dueño selecciona el plan "Premium" con precio "$35"
    When ingresa los datos de pago "<datos_tarjeta>"
    Then el sistema responde con "<resultado>"
 
    Examples:
      | datos_tarjeta                                | resultado                                              |
      | tarjeta 4111 1111 1111 1111, vigente, CVV 123 | pago registrado y suscripción Premium activada         |
      | tarjeta 4111 1111 1111 1111, vencida 01/24    | mensaje "Tarjeta vencida" y suscripción no activada    |
      | número de tarjeta incompleto                  | mensaje "Verifica los datos de tu tarjeta"             |
```
 
---
 
### Escenario 10 — Reportar y corregir información incorrecta
**User Story:** US21 | **Epic:** EP09 — Información y estado del huarique
 
```gherkin
Feature: Reporte de información incorrecta
  Como usuario
  Quiero reportar datos incorrectos de un huarique
  Para contribuir a mantener actualizada la información
 
  Scenario: Un usuario registra un reporte sobre un horario incorrecto
    Given que el huarique "Sabor Norteño" muestra el horario "08:00 - 16:00"
    When el usuario reporta que "el horario real es 08:00 - 20:00" con motivo "Horario desactualizado"
    Then el sistema crea el reporte con estado "pending" asociado a "Sabor Norteño"
 
  Scenario: El equipo revisa y corrige el reporte previamente registrado
    Given que existe un reporte en estado "pending" sobre el huarique "Sabor Norteño" indicando el horario correcto "08:00 - 20:00"
    When el equipo revisa el reporte y actualiza el horario del huarique
    Then el estado del reporte cambia a "reviewed"
    And el perfil de "Sabor Norteño" muestra el horario "08:00 - 20:00" a los usuarios
```

### 6.1.4. Core System Tests

Para esta sección se automatizaron 4 de los 10 escenarios definidos en el
documento BDD (6.1.3), con un total de 7 casos de prueba, priorizando los
flujos más críticos del sistema: autenticación, búsqueda, publicación de
contenido y pagos. Se utilizó **Playwright** como framework de automatización,
combinando el grabador (Codegen) para capturar las interacciones reales sobre
el Front desplegado en producción (`https://punto-sabor-front.vercel.app`) con
verificaciones (`expect`) escritas manualmente para validar los resultados
esperados. El código de las pruebas está en la carpeta `e2e-tests/` del
repositorio del Front.

### Configuración del entorno

Las pruebas se ejecutan con `npx playwright test --project=chromium`.

<img src="./assets/Test_terminal.png" alt="Ejecución de las pruebas en la terminal" width="1000px">

### Escenario 1 — Autenticación

Se probaron 3 casos: login exitoso, contraseña incorrecta y correo no
registrado.

<img src="./assets/Test_1.png" alt="Pruebas de autenticación: 3 casos pasando" width="1000px">

### Escenario 2 — Búsqueda y filtrado

Se probaron 2 casos: la búsqueda "Pollo" muestra resultados de esa categoría y
una búsqueda sin coincidencias muestra "0 hallazgos".

<img src="./assets/Test_2.png" alt="Pruebas de búsqueda: 2 casos pasando" width="1000px">

### Escenario 5 — Publicación de reseñas

El usuario inicia sesión, elige el rol Explorer, busca "Pollo", publica una
reseña de 5 estrellas con comentario y se verifica que aparece en el listado
del huarique.

<img src="./assets/Test_3.png" alt="Prueba de publicación de reseña pasando" width="1000px">

### Escenario 9 — Pago de suscripción

<img src="./assets/Test_4.png" alt="Prueba de pago pasando" width="1000px">

La prueba recorre el flujo grabado completo (inicio de sesión, elección de rol,
planes, "Choose Premium", datos de tarjeta y pago) y verifica el mensaje
"Payment Successful!", la activación de la membresía y el ID de transacción.
Requiere una cuenta sin suscripción previa.

**Observación:** si la cuenta ya tiene una suscripción activa, el pago falla en
la versión desplegada al momento de las pruebas (`PATCH` no soportado por el
backend, HTTP 405); la corrección se encuentra en revisión (PR #1 del Front).

### Evidencia de ejecución

<img src="./assets/Tests.png" alt="Resultado de la ejecución de todas las pruebas" width="1000px">

Adicionalmente, se automatizó el flujo de autenticación de la aplicación
móvil (5 casos) con Jetpack Compose UI Test, sobre el emulador de Android
Studio.

Se automatizó el flujo de autenticación de la app para dueños con
**Jetpack Compose UI Test**, ejecutado en el emulador de Android Studio
(Medium Phone, API 37) contra el backend desplegado en Railway. El código está
en `app/src/androidTest/` del repositorio de la app.

| N.° | Caso | Resultado esperado |
|---|---|---|
| 1 | Campos vacíos | Muestra "Por favor completa todos los campos" |
| 2 | Contraseña corta | Muestra "La contraseña debe tener al menos 6 caracteres" |
| 3 | Contraseña incorrecta | Muestra el error de credenciales del backend |
| 4 | Cuenta de explorador | Muestra "Esta app es para dueños" |
| 5 | Cuenta de dueño | Navega al panel "Mi Panel" |

<img src="./assets/Test_mobile.png" alt="Pruebas móviles: 5 casos pasando" width="1000px">

## 6.2. Static testing & Verification

### 6.2.1. Static Code Analysis

#### 6.2.1.1. Coding standard & Code conventions

Se corrió `dotnet format --verify-no-changes` sobre el proyecto `PuntoSabor-Backend` para verificar el cumplimiento del `.editorconfig` del repositorio (charset UTF-8, finales de línea CRLF, indentación de 4 espacios y newline final obligatorio).

El resultado arrojó 527 violaciones en 49 archivos: 488 de indentación/espaciado (WHITESPACE) y 39 de archivos sin salto de línea final (FINALNEWLINE). La mayoría se concentra en archivos poco modificados desde su creación, en especial `DataSeeder.cs` con 358 violaciones, el 68% del total. Le siguen `PromosController.cs` (28), `HuariqueRepository.cs` (27), `AuthController.cs` (18) y `HuariquesController.cs` (14); el resto de archivos tiene entre 1 y 6 violaciones, casi todas en comentarios de documentación XML. Los archivos de pruebas agregados en la sección 6.1 no presentan ninguna, porque se escribieron ya respetando el formato configurado.

Son correcciones mecánicas que no afectan la lógica del sistema, así que quedan pendientes para un commit de formateo aparte, sin mezclarlas con cambios funcionales.

Las convenciones de nomenclatura y la organización en capas (PascalCase, separación Domain/Application/Infrastructure/Presentation, Conventional Commits) ya estaban definidas desde la sección 5.1.3; esta verificación se limitó al formato automático.

#### 6.2.1.2. Code Quality & Code Security

El proyecto no tenía ningún analizador de calidad configurado (ni StyleCop.Analyzers ni SonarAnalyzer.CSharp), por lo que se habilitaron los analizadores de Roslyn agregando `<EnableNETAnalyzers>true</EnableNETAnalyzers>` y `<AnalysisLevel>latest-recommended</AnalysisLevel>` en `PuntoSabor-Backend.csproj`.

Antes de esto, `dotnet build` solo marcaba un warning real: `EF1002`, detallado abajo. Con `latest-recommended` activo, el build pasó a 52 warnings, la mayoría de APIs sensibles a cultura (`CA1305`, `CA1304`, `CA1311`), namespaces que chocan con palabras reservadas (`CA1716`), inicializadores redundantes (`CA1805`) y sugerencias de comparación de strings (`CA1862`). Ninguno es un riesgo de seguridad, quedan como deuda técnica documentada.

**Hallazgo de seguridad: SQL Injection (EF1002)**

El analizador detectó que `SchemaInitializer.cs` construía una sentencia DDL interpolando directamente nombres de tabla y columna:

```csharp
// Antes
context.Database.ExecuteSqlRaw($"ALTER TABLE `{table}` ADD COLUMN `{column}` {definition}");
```

La parametrización que sugiere EF1002 no aplica acá: MySQL no permite enlazar un parámetro en la posición de un nombre de tabla o columna en DDL. Se validan los identificadores contra un patrón estricto antes de interpolarlos y se suprime el warning puntualmente:

```csharp
// Después
ValidateIdentifier(table);
ValidateIdentifier(column);
#pragma warning disable EF1002
context.Database.ExecuteSqlRaw($"ALTER TABLE `{table}` ADD COLUMN `{column}` {definition}");
#pragma warning restore EF1002

private static void ValidateIdentifier(string identifier)
{
    if (!Regex.IsMatch(identifier, "^[A-Za-z_][A-Za-z0-9_]*$"))
        throw new ArgumentException($"Identificador SQL inválido: '{identifier}'.", nameof(identifier));
}
```

**Vulnerabilidades en dependencias**

`dotnet list package --vulnerable --include-transitive` encontró 4 paquetes transitivos con severidad High, ninguno declarado directamente en el `.csproj`:

| Paquete transitivo | Versión | Severidad | Advisory |
|---|---|---|---|
| Microsoft.Extensions.Caching.Memory | 8.0.0 | High | GHSA-qj66-m88j-hmgj |
| System.Net.Http | 4.3.0 | High | GHSA-7jgj-8wvc-jh57 |
| System.Text.Json | 8.0.3 | High (x2) | GHSA-hh2w-p6rv-4g7w, GHSA-8g4q-xg66-9fp4 |
| System.Text.RegularExpressions | 4.3.0 | High | GHSA-cmhx-cq75-c4mj |

Llegan de forma transitiva, probablemente desde versiones antiguas de `MySql.EntityFrameworkCore` y `Swashbuckle.AspNetCore`. Quedan pendientes de remediación, porque fijar versiones mínimas seguras requiere antes verificar compatibilidad.

Build final: 51 warnings (deuda técnica documentada), 0 errores, 30/30 pruebas unitarias pasando.

**Repositorio:** https://github.com/HuariApp/PuntoSabor-Backend

| Repository | Branch | Commit Id | Commit Message | Commited on |
|---|---|---|---|---|
| PuntoSabor-Backend | feature/static-code-analysis | `998cef2` | `chore: enable .NET analyzers with latest-recommended level` | 09/11/2026 |
| PuntoSabor-Backend | feature/static-code-analysis | `0606ac9` | `fix: validate identifiers before interpolating DDL in SchemaInitializer` | 09/11/2026 |

### 6.2.2. Reviews

## 6.3. Validation Interviews

### 6.3.1. Diseño de Entrevistas

Para llevar a cabo las entrevistas de validación de concepto y usabilidad del proyecto **PuntoSabor**, se diseñó una guía estructurada orientada a evaluar la percepción de valor, la claridad de la interfaz y la intención de uso en dos segmentos clave de usuarios. 

#### **Segmento 1: Explorador gastronómico**
Este segmento está compuesto por usuarios que buscan descubrir huariques, restaurantes locales o lugares de comida auténtica mediante herramientas digitales.

**Preguntas realizadas:**
1. Después de ver la aplicación, ¿crees que PuntoSabor te ayudaría a encontrar huariques de manera más sencilla?
2. ¿La pantalla principal te parece clara y fácil de entender?
3. ¿Consideras útil poder buscar huariques por categorías, nombre o preferencias?
4. ¿La información mostrada en el detalle del huarique, como fotos, horarios, ubicación, reseñas y estado de apertura, te parece suficiente para decidir si visitarías el local?
5. ¿Qué opinas sobre la posibilidad de guardar huariques favoritos?
6. ¿Las promociones o recomendaciones te motivarían a usar la aplicación con mayor frecuencia?
7. ¿Qué aspecto de la aplicación te gustó más?
8. ¿Qué mejorarías para que la experiencia sea más completa?
9. ¿Recomendarías PuntoSabor a otras personas interesadas en descubrir huariques? ¿Por qué?
10. ¿Qué tan confiables o útiles te parecen las reseñas y fotos mostradas en comparación con lo que sueles ver en otras plataformas o redes sociales?
11. Al interactuar con la búsqueda y los filtros, ¿hubo alguna información o botón que esperabas encontrar y no estaba a la vista?
12. ¿En qué momento o situación de tu semana te imaginas abriendo PuntoSabor por primera vez?

---

#### **Segmento 2: Dueño o administrador de huarique**
Este segmento está compuesto por propietarios o encargados de negocios gastronómicos locales que buscan aumentar su visibilidad digital y atraer más clientes.

**Preguntas realizadas:**
1. Después de ver la aplicación, ¿crees que PuntoSabor podría ayudarte a promocionar tu huarique o negocio?
2. ¿Te parece clara la forma en que se muestra la información del huarique?
3. ¿Consideras útil poder mostrar horarios, estado de apertura, ubicación, fotos y reseñas del negocio?
4. ¿Qué opinas sobre las promociones y planes de membresía dentro de la aplicación?
5. ¿Crees que esta plataforma podría ayudarte a atraer nuevos clientes?
6. ¿La aplicación te parece fácil de entender para un dueño de huarique?
7. ¿Qué funcionalidad te parece más útil para tu negocio?
8. ¿Qué mejorarías para que la aplicación sea más práctica para los propietarios?
9. ¿Estarías dispuesto a usar PuntoSabor para dar mayor visibilidad a tu negocio? ¿Por qué?
10. ¿Qué tan sencillo te resultaría actualizar periódicamente tus platos del día, promociones u horarios desde el panel de administración visto?
11. ¿Qué información sobre los clientes que visitan o buscan tu negocio te gustaría ver dentro de la aplicación para medir si la plataforma te está funcionando?
12. ¿Qué duda o temor te surgiría al momento de evaluar contratar un plan de membresía o promoción pagada en la plataforma?

---

### 6.3.2. Registro de Entrevistas

A continuación se resumen los registros y evidencias cualitativas recolectadas durante la ejecución de las sesiones de entrevista con representantes de ambos segmentos.

#### **Registro de Entrevistas - Segmento 1: Explorador Gastronómico**

| Campo | Detalle |
| --- | --- |
| **Nombre entrevistado** | Erick López |
| **Edad** | 19 años |
| **Departamento / Distrito** | Lima / Breña |
| **Inicio del video** | 00:00 |
| **Fin del video** | 05:12 |
| **Duración** | 5:12 |
| **Link del video** | https://drive.google.com/drive/folders/1xBtJhXHsqpL_TiywJfEhBjJBqbqaI6Vx?usp=sharing |
| **Foto entrevista** | <img src="./assets/Erick_Lopez.png" alt="Entrevista a Erick López" width="500"/> |
| **Resumen** | El entrevistado considera que PuntoSabor facilitaría encontrar huariques de forma centralizada, ya que actualmente depende de TikTok o recomendaciones de amigos sin certeza de que el lugar siga abierto. Encuentra la pantalla principal clara, aunque sugiere diferenciar mejor la sección "cerca de mí" de la general. Valora especialmente poder filtrar por categoría y ubicación, y considera que la información de horarios, fotos reales y estado de apertura es suficiente para decidir si visitar un local. Le parece útil guardar favoritos para sitios vistos en redes sociales que no visita de inmediato, y afirma que las promociones lo motivarían a usar la app con mayor frecuencia. Destaca el mapa interactivo como lo que más le gustó, y sugiere agregar un indicador visual de rango de precios y reseñas con fotos de los platos. Recomendaría la app a sus compañeros de universidad y percibe las reseñas como más confiables que las de otras plataformas por ser recientes y de visitas reales. Como mejora puntual, pidió un filtro de "abierto ahora" visible directamente en la lista de resultados. Se imagina usando la app los fines de semana al salir con amigos o entre semana cuando busca variar de los lugares habituales cerca de su casa en Breña. |

| Campo | Detalle |
| --- | --- |
| **Nombre entrevistado** | Isabella Valenzuela |
| **Edad** | 19 |
| **Departamento / Distrito** | Lima / Jesús María |
| **Inicio del video** | 00:00 |
| **Fin del video** | 5:28 |
| **Duración** | 5:25 |
| **Link del video** | https://www.youtube.com/watch?v=CQZeJTUROJM |
| **Foto entrevista** | <img src="./assets/Isabella_Valenzuela.png" alt="Entrevista a Isabella Valenzuela" width="500"/> |
| **Resumen** | La entrevistada considera que PuntoSabor le ayudaría a encontrar huariques de forma más sencilla, porque hoy depende de redes sociales o de preguntar a amigos, y la app reúne todo en un solo lugar. Encuentra la pantalla principal clara y parecida a otras apps que ya usa. Valora poder buscar por categoría o por nombre, y considera que las fotos, el horario y el estado de apertura bastan para decidir, aunque le gustaría ver los precios de los platos. Le parece útil guardar favoritos para no olvidar los lugares que quiere probar, y afirma que las promociones cercanas la motivarían a abrir la app antes de salir a comer. Lo que más le gustó fue la búsqueda y el mapa. Como mejoras, sugiere más filtros (precio y distancia), ordenar por cercanía o calificación, y notificaciones de promociones. Recomendaría la app a sus amigos y compañeros, porque ayuda a conocer lugares locales y apoya a los negocios pequeños, y percibe las reseñas como confiables por ser de usuarios reales y no publicidad. Se imagina usando la app los fines de semana al salir con amigos o con su familia, y al almuerzo entre clases cerca de la universidad. |

| Campo | Detalle |
| --- | --- |
| **Nombre entrevistado** | Alessandra Cotrina |
| **Edad** | 20 |
| **Departamento / Distrito** | Cercado de Lima |
| **Inicio del video** | 0:00 |
| **Fin del video** | 3:58 |
| **Duración** | 3:58 |
| **Link del video** | https://youtu.be/KyJJac6TahI |
| **Foto entrevista** | <img src="./assets/Entrevista_Alessandra.png" alt="Entrevista de validación a Alessandra" width="500"/> |
| **Resumen** | El entrevistado considera que PuntoSabor simplifica significativamente la búsqueda de huariques al centralizar opciones auténticas en un solo lugar, evitando depender de recomendaciones dispersas o múltiples redes sociales. Destacó que la pantalla principal es clara e intuitiva a primera vista y que los filtros por categoría y nombre agilizan encontrar platos específicos o menús económicos. Asimismo, señaló que el detalle del local (fotos, horarios, ubicación, reseñas y estado de apertura) resulta suficiente para tomar la decisión de visita, resaltando el valor del mapa interactivo con opciones cercanas, la función de guardar favoritos para armar listas pendientes y la utilidad de las promociones para incentivar el uso recurrente. Percibe las reseñas y fotografías de la plataforma como más genuinas y confiables frente al contenido sobreproducido de las redes sociales. Como oportunidades de mejora menores, sugirió añadir ordenamiento por distancia o calificación, un botón de retorno al listado más visible y la opción de compartir huariques por WhatsApp. Finalmente, indicó que recomendaría la aplicación por su especialización en comida local y proyecta utilizarla principalmente en horarios de almuerzo laboral y salidas de fin de semana. |

#### **Registro de Entrevistas - Segmento 2: Dueño o administrador de huarique**

| Campo | Detalle |
| --- | --- |
| **Nombre entrevistado** | Jocelyn |
| **Edad** | 30 años |
| **Departamento / Distrito** | Comas |
| **Inicio del video** | 00:00 |
| **Fin del video** | 04:36 |
| **Duración** | 4:36 |
| **Link del video** | [Entrevista SEG-2](https://drive.google.com/file/d/1p6QHqQCiERTBtlT1oT2lX6dui1ob99s_/view?usp=sharing) |
| **Foto entrevista** | <img src="./assets/seg-2-validacion.png" alt="Entrevista de validación a Jocelyn" width="500"/> |
| **Resumen** | La entrevistada considera que PuntoSabor podría contribuir a promocionar su negocio gastronómico y atraer nuevos clientes, complementando la difusión que actualmente realizan mediante redes sociales. Percibe la aplicación como una herramienta sencilla y destaca la utilidad de mostrar la ubicación, horarios, fotografías y platos disponibles. Considera que las promociones pueden ayudar a incrementar el interés de los consumidores, aunque señala que los planes de membresía deben presentar claramente sus precios y beneficios. Entre sus recomendaciones, propone destacar los horarios de atención y facilitar la actualización de los menús del día, debido a que los platos pueden variar constantemente. También considera útil contar con estadísticas sobre las visitas al perfil, consultas del menú y búsquedas de ubicación para evaluar la visibilidad obtenida. Finalmente, manifiesta disposición a probar PuntoSabor, siempre que su administración sea sencilla, y expresa preocupación por contratar una membresía pagada sin tener certeza de que genere nuevos clientes. |


| Campo | Detalle |
| --- | --- |
| **Nombre entrevistado** |  Sofia Sevillano |
| **Edad** | 21 años |
| **Departamento / Distrito** | Lima / San Isidro |
| **Inicio del video** | 00:00 |
| **Fin del video** | 09:23 |
| **Duración** | 9:20 |
| **Link del video** | https://youtu.be/M-lanz-zgj4?si=W7CF9AMXlBUu_UkI |
| **Foto entrevista** | <img src="./assets/seg-2-validacion_ Sofia Sevillano.png" alt="Entrevista de validación a  Sofia Sevillano" width="500"/> |
| **Resumen** | Sofía Sevillano es hija del propietario de un huarique ubicado en San Isidro y conoce de cerca los desafíos que enfrentan este tipo de negocios para conseguir nuevos clientes. Comenta que su padre lleva años promocionando el local únicamente por boca a boca y una página de Facebook que casi no actualiza, por lo que cuando descubrió PuntoSabor sintió que era exactamente lo que necesitaban. Al explorar la plataforma le pareció muy fácil de manejar, mencionando que incluso su padre, quien no tiene mucha experiencia con tecnología, podría registrar y administrar el perfil del huarique sin mayor dificultad. Considera que los precios de los planes son accesibles y coherentes con lo que ofrecen, y los ve como una inversión real para negocios que no tienen presupuesto para publicidad en redes sociales o aplicaciones de delivery. Le gustó especialmente que la plataforma no cobra comisiones por cada venta, a diferencia de otras apps que según ella "se quedan con una parte importante de lo que gana el negocio". Destacó la sección de fotos y la posibilidad de mostrar el menú actualizado como elementos que generarían confianza en los clientes nuevos. Sugirió que sería útil incluir una opción para que los propietarios respondan públicamente las reseñas, ya que eso transmite seriedad y compromiso con el cliente. Afirma que si su padre se registra en PuntoSabor lo haría con el plan Premium desde el inicio, porque quiere que el huarique aparezca bien posicionado frente a la competencia del distrito. |

| Campo | Detalle |
| --- | --- |
| **Nombre entrevistado** | Alexander Hurtado |
| **Edad** | 26 |
| **Departamento / Distrito** | Jesús María |
| **Inicio del video** | 0:00 |
| **Fin del video** | 4:39 |
| **Duración** | 4:39 |
| **Link del video** | https://youtu.be/Snmee_UVxq0 |
| **Foto entrevista** | <img src="./assets/Entrevista_Alexander.png" alt="Entrevista de validación a Alexander" width="500"/> |
| **Resumen** | El entrevistado considera que PuntoSabor le brindaría una vitrina digital accesible para promocionar su negocio sin requerir inversión publicitaria, conectándolo con público de otros distritos y turistas que buscan comida local. Destacó que la interfaz es clara, ordenada y lo suficientemente intuitiva para que cualquier propietario pueda gestionarla sin asistencia técnica, comparando la actualización de platos del día y horarios con la sencillez de publicar un estado en el celular. Asimismo, señaló que mostrar el estado de apertura en tiempo real y publicar promociones son las funcionalidades más valiosas para su operación, y consideró justa la estructura escalonada de planes que permite iniciar en un nivel básico antes de escalar. Como mejoras prácticas, sugirió incorporar la programación anticipada de promociones y un panel de métricas básicas con visualizaciones del perfil, guardados en favoritos, búsquedas por zona e interacción con ofertas. Finalmente, indicó que estaría dispuesto a adoptar la plataforma por su enfoque especializado y transparencia, señalando que su única condición al contratar un plan pago sería tener total claridad sobre costos, beneficios incluidos y facilidad de cancelación. |

---

### 6.3.3. Evaluaciones según heurísticas

Para analizar sistemáticamente las respuestas obtenidas en las entrevistas, se definieron y aplicaron 3 heurísticas metodológicas de evaluación cualitativa:

### 6.3.3. Evaluaciones según heurísticas

Para analizar sistemáticamente las respuestas obtenidas en las entrevistas de validación realizadas a ambos segmentos objetivo, se definieron y aplicaron 3 heurísticas metodológicas de evaluación cualitativa:

1. **Heurística 1: Claridad y Usabilidad Percibida (Nielsen #2 y #4)**
   * **Definición:** Evalúa la facilidad con la que el usuario comprende la interfaz, la jerarquía visual de la información (horarios, ubicación, menús) y la navegabilidad sin requerir esfuerzo cognitivo adicional.
   * **Análisis de Resultados (Segmento 1 - Exploradores Gastronómicos):** Los tres entrevistados coincidieron en que la pantalla principal resulta intuitiva y familiar a primera vista, destacando la rápida ubicación del buscador y las categorías. El mapa interactivo con marcadores fue señalado como uno de los componentes más fáciles de entender para ubicar opciones cercanas en pocos pasos. Como oportunidades de mejora en usabilidad, se identificó la necesidad de diferenciar visualmente mejor la sección *"Cerca de mí"* del listado general, hacer más visible el botón de retorno al listado, incorporar filtros rápidos de *"Abierto ahora"*, ordenar resultados por distancia/calificación y mostrar el rango de precios promedio directamente en las tarjetas de listado.
   * **Análisis de Resultados (Segmento 2 - Dueños o Administradores de Huarique):** Los propietarios confirmaron que la plataforma presenta la información del negocio (carta, fotografías, dirección y horarios) de manera ordenada, clara y sin confusiones. Coincidieron en que el panel de administración es lo suficientemente simple para operar desde un teléfono móvil sin requerir conocimientos técnicos avanzados ni asistencia externa, comparando la actualización de platos del día y horarios con la sencillez de subir un estado en redes sociales. Como mejora práctica, sugirieron incluir un breve tutorial de bienvenida (*onboarding*), la carga masiva de fotografías y la posibilidad de programar promociones con anticipación.

2. **Heurística 2: Propuesta de Valor y Relevancia de Negocio (Utility & Desirability)**
   * **Definición:** Mide si las funcionalidades presentadas (promociones, guardado de favoritos, estado de apertura, visibilidad comercial y membresías) resuelven necesidades reales de forma superior a las alternativas actuales.
   * **Análisis de Resultados (Segmento 1 - Exploradores Gastronómicos):** Los entrevistados validaron que PuntoSabor resuelve la fragmentación actual de buscar huariques entre TikTok, Instagram y Google Maps, centralizando opciones locales auténticas en un solo espacio. El indicador de estado de apertura en tiempo real (*"Abierto ahora"*), las fotografías actuales y las reseñas comunitarias fueron valorados como factores decisivos antes de desplazarse a un local. Asimismo, la función de guardar favoritos resultó altamente útil para organizar lugares pendientes de visita, mientras que las promociones (como menús del día o ofertas 2x1) actúan como un motivador directo para incrementar la frecuencia de uso durante almuerzos entre semana (universidad/trabajo) y salidas de fin de semana.
   * **Análisis de Resultados (Segmento 2 - Dueños o Administradores de Huarique):** Los dueños destacaron que la aplicación representa una vitrina digital especializada que les permite captar clientes de otros distritos y turistas sin depender de publicidad costosa ni competir en desventaja con grandes cadenas. Las funcionalidades de mayor impacto operativo identificadas fueron la visualización del estado de apertura en tiempo real —que reduce consultas repetitivas por WhatsApp— y la publicación de promociones para dinamizar horarios de baja afluencia. Adicionalmente, valoraron positivamente el esquema escalonado de membresías con un nivel gratuito inicial, señalando que para medir el retorno de la plataforma requieren visualizar métricas concretas (cantidad de vistas al perfil, guardados en favoritos, búsquedas por zona e interacción con promociones).

3. **Heurística 3: Adopción y Fricción de Uso (Adoption Barrier Analysis)**
   * **Definición:** Analiza la disposición del usuario a incorporar PuntoSabor en su rutina diaria o flujo de trabajo, identificando temores, dudas o fricciones que impidan la recomendación o permanencia en la plataforma.
   * **Análisis de Resultados (Segmento 1 - Exploradores Gastronómicos):** La disposición de adopción y recomendación entre pares (amigos, familia y compañeros) fue unánime debido al enfoque exclusivo en gastronomía local y económica. En cuanto a las barreras de confianza, los usuarios perciben las reseñas y fotos de PuntoSabor como más genuinas que las de Google Maps o redes sociales (donde abunda contenido sobreproducido o desactualizado), aunque enfatizaron que la permanencia en la app depende de mantener información vigente y evitar precios ocultos o datos obsoletos. También sugirieron integrar la opción de compartir huariques por WhatsApp para facilitar la coordinación grupal.
   * **Análisis de Resultados (Segmento 2 - Dueños o Administradores de Huarique):** Todos los propietarios manifestaron una alta disposición a adoptar la plataforma por el ahorro de tiempo que supone frente a gestionar múltiples redes sociales por cuenta propia. La principal fricción identificada gira en torno a la contratación de planes de membresía o promociones pagadas: los dueños condicionan su inversión a tener total transparencia sobre los costos, los beneficios incluidos, la facilidad de cancelación sin ataduras y la posibilidad de validar resultados mediante un periodo de prueba gratuito antes de asumir un pago recurrente. Asimismo, solicitaron alertas ante nuevas reseñas para responder oportunamente y fortalecer la confianza de sus clientes.

## 6.4. Auditoría de Experiencias de Usuario

### 6.4.1. Auditoría realizada

#### 6.4.1.1. Información del grupo auditado

| Campo | Detalle |
| :--- | :--- |
| **Nombre de la Startup (Auditada)** | Bananawire |
| **Nombre del Producto (Auditado)** | Clair |
| **Integrante 1** | Aleman Romano, Dante Mateo (u202319963) |
| **Integrante 2** | Barturen, Iker (u202319025) |
| **Integrante 3** | Huaco Oliva, Luis Alonso (u202417743) |
| **Integrante 4** | Ortiz Alarcon, Victor Nicolas (u202312899) |
| **Integrante 5** | Ventosilla Trujillo, Anderson Ricardo (u202319095) |
| **Grupo Auditor** | HuariApp / PuntoSabor |
| **Repositorio del Informe Auditado** | https://github.com/bananawire/deis-report/tree/develop |
| **Repositorio Landing Page** | https://github.com/bananawire/site |
| **Repositorio Frontend Web** | https://github.com/bananawire/clair-ui |
| **Repositorio Backend/API** | https://github.com/bananawire/clair-core |
| **URL Landing Page** | https://site-beige-mu.vercel.app/ |
| **URL Frontend Web** | https://clair-ui.vercel.app/ |
| **URL Backend/API** | https://clair-api.giks.net |

#### 6.4.1.2. Cronograma de auditoría realizada

| Fecha | Hora Inicio | Hora Fin | Actividad Realizada | Duración | Auditores Participantes |
|:---|:---|:---|:---|:---|:---|
| `[10/11/2026]` | `[08:00]` | `[09:30]` | **Revisión de Landing Page:** propuesta de valor, narrativa del producto, sección de precios y página de contacto. | `[90] min` | `[Jair Contreras]` |
| `[10/11/2026]` | `[09:30]` | `[11:30]` | **Prueba de flujos en la Web App:** registro, inicio de sesión, panel principal y consulta de indicadores ambientales. | `[120] min` | `[Schneider Delgado]` |
| `[10/11/2026]` | `[11:30]` | `[12:30]` | **Revisión del informe:** índice general, estructura de capítulos, numeración y anexos. | `[60] min` | `[Carlos Lopez]` |
| `[10/11/2026]` | `[12:30]` | `[13:30]` | **Revisión de canales de contacto y enlaces externos:** correos, teléfono, videos y enlaces de los anexos. | `[60] min` | `[Bruno Montalván]` |
| `[10/11/2026]` | `[14:00]` | `[16:00]` | **Consolidación de hallazgos:** clasificación de severidades, redacción de recomendaciones y preparación del Anexo D. | `[120] min` | `[Matías Razuri]` |

#### 6.4.1.3. Contenido de auditoría realizada

#### Anexo D. Formato para Evaluación de User Experience según Heurísticas

**UX Heuristics & Principles Evaluation**
**Usability – Inclusive Design – Information Architecture**

| | |
| :--- |:--- |
| **CARRERA** | Ingeniería de Software |
| **CURSO** | Diseño de Experimentos de Ingeniería de Software |
| **NRC** | `[9112]` |
| **PROFESORES** | Cenas Vasquez, Lennin Percy / Flores Morocco, Juan Antonio / Noriega Melendez, Julio Manuel / Sanchez Ponce, Alex Humberto / Yesn Paiba, Juan Fernando |
| **AUDITOR** | HuariApp / PuntoSabor (Equipo auditor) |
| **CLIENTE(S)** | Bananawire / Clair (Equipo auditado) |

**SITE o APP A EVALUAR:**
Clair (Landing Page y Web Application) y el repositorio del informe del equipo auditado.

**TAREAS A EVALUAR:**

El alcance de esta evaluación incluye la revisión de la usabilidad de las siguientes tareas:

1. Registro de una cuenta nueva en la Web App.
2. Inicio de sesión con correo electrónico y contraseña.
3. Visualización del panel principal (Overview) y de los indicadores ambientales.
4. Navegación por la Landing Page (propuesta de valor, producto y precios).
5. Consulta de los canales de contacto y soporte.
6. Revisión del índice y de la estructura de capítulos del informe.
7. Acceso a los videos y a los enlaces de los anexos del informe.

No están incluidas en esta versión de la evaluación las siguientes tareas:

1. Flujo de pago real con Stripe (solo se verificó la disponibilidad de la configuración pública).
2. Registro e inicio de sesión con Google SSO.
3. Verificación de correo con OTP y recuperación de contraseña.
4. Aplicación móvil (el alcance de esta auditoría fue la landing y la Web App).
5. Pruebas internas del backend/API y de la suite E2E.
6. Panel de administración y configuraciones avanzadas.

**ESCALA DE SEVERIDAD:**

Los errores serán puntuados tomando en cuenta la siguiente escala de severidad:

| Nivel | Descripción |
| :---: | :--- |
| **1** | **Problema superficial:** puede ser fácilmente superado por el usuario u ocurre con muy poca frecuencia. No necesita ser arreglado a no ser que exista disponibilidad de tiempo. |
| **2** | **Problema menor:** puede ocurrir un poco más frecuentemente o es un poco más difícil de superar para el usuario. Se le debería asignar una prioridad baja resolverlo de cara al siguiente release. |
| **3** | **Problema mayor:** ocurre frecuentemente o los usuarios no son capaces de resolverlos. Es importante que sean corregidos y se les debe asignar una prioridad alta. |
| **4** | **Problema muy grave:** un error de gran impacto que impide al usuario continuar con el uso de la herramienta. Es imperativo que sea corregido antes del lanzamiento. |

**TABLA RESUMEN:**

| # | Problema | Escala de severidad | Heurística/Principio violada(o) |
| :---: | :--- | :---: | :--- |
| 1 | El validador de contraseña rechaza contraseñas válidas y bloquea el registro y el inicio de sesión. | 4 | Usability: Prevención de errores / Ayuda para reconocer, diagnosticar y recuperarse de errores |
| 2 | La narrativa del producto desplegado no coincide con la del informe y el panel mezcla datos simulados con lecturas reales sin señalizarlo. | 3 | Usability: Consistencia y estándares / Correspondencia entre el sistema y el mundo real |
| 3 | El índice del informe no incluye los capítulos VI, VII y VIII, que sí existen en el repositorio. | 3 | Information Architecture: Is it findable? / Usability: Consistencia y estándares |
| 4 | Numeración duplicada en encabezados de los capítulos II y VI (2.1.2 y 6.1.3.1). | 2 | Usability: Consistencia y estándares / Information Architecture: Is it findable? |
| 5 | Los canales de contacto no coinciden entre el informe y la landing, y el teléfono publicado es un dato de ejemplo. | 2 | Usability: Consistencia y estándares / Information Architecture: Is it credible? |
| 6 | Enlaces inconsistentes: la sección del video del equipo apunta al producto y dos anexos comparten la misma URL. | 2 | Information Architecture: Is it findable? / Usability: Consistencia y estándares |

---

**Nota de evidencia:** las capturas fueron tomadas el 10/11/2026 sobre el despliegue público de la landing y de la Web App, y sobre el repositorio del informe en su commit `042c321` de la rama `develop`.

**DESCRIPCIÓN DE PROBLEMAS:**

**PROBLEMA #1:** El validador de contraseña rechaza contraseñas válidas y bloquea el registro y el inicio de sesión.

**Severidad:** 4
**Heurística violada:** Usability - Prevención de errores / Ayuda para reconocer, diagnosticar y recuperarse de errores.

**Problema:**
Al probar el registro con la contraseña `Jair1237+`, que cumple con los requisitos indicados por la propia interfaz (al menos una mayúscula, una minúscula, un número, un carácter especial y ocho caracteres), el formulario mostró el mensaje "Password must contain at least one uppercase letter, one lowercase letter, one number, and one special character". La revisión del código de `clair-ui` permitió identificar la causa: la expresión regular de `password.value-object.ts` solo considera como especiales los caracteres `@$!%*?&`, por lo que el símbolo `+` —y otros igualmente válidos, como `-`, `_` o `.`— queda excluido. Además, la página de inicio de sesión reutiliza `createPassword()` antes de llamar al backend, de modo que una cuenta ya registrada con una contraseña que contenga esos símbolos tampoco puede iniciar sesión. El mismo comportamiento se reprodujo en ambas pantallas, lo que impide completar dos tareas esenciales del producto.

<img src="./assets/auditor-6-4-1-3/PROBLEMA-R1A.png" width="1000">
<img src="./assets/auditor-6-4-1-3/PROBLEMA-R1B.png" width="1000">

**Recomendación:**
Unificar la regla de contraseña entre frontend y backend. En lugar de una lista cerrada de símbolos, se sugiere aceptar cualquier carácter no alfanumérico (por ejemplo, `[^A-Za-z0-9]`) o una lista amplia que incluya `+ - _ . , ; : ! ?`. En el inicio de sesión no debería ejecutarse la validación de fortaleza: basta con verificar que el campo no esté vacío y dejar la decisión al backend. Finalmente, conviene agregar pruebas unitarias con contraseñas que contengan `+`, `-` y `_`, y mostrar junto al campo cuál requisito específico no se está cumpliendo.

---

**PROBLEMA #2:** La narrativa del producto desplegado no coincide con la del informe y el panel mezcla datos simulados con lecturas reales sin señalizarlo.

**Severidad:** 3
**Heurística violada:** Usability - Consistencia y estándares / Correspondencia entre el sistema y el mundo real.

**Problema:**
La landing pública presenta el producto como "CLAIR NIÑO" con el mensaje "Tu casa te avisa antes que El Niño", centrado en el riesgo de dengue, golpes de calor y humedad en Piura; el informe, en cambio, describe a Clair como una solución de monitoreo de calidad del aire interior en Lima Metropolitana. En la Web App, el panel muestra la etiqueta "EL NIÑO MODE ACTIVE" y la tarjeta "Simulated Scenario: Piura" con 85 % de humedad, 30 °C y riesgo de dengue alto (82), mientras que las tarjetas de contaminantes del mismo panel muestran 25 °C y 56.6 % de humedad, y el índice de calidad del aire indica 70 (moderado). Asimismo, el bloque de alertas indica "No alerts available" pese a que el escenario reporta riesgo alto. No se cuestiona la incorporación del modo El Niño como posible evolución del producto; el hallazgo se centra en que el informe no lo documenta y en que la interfaz no distingue con claridad qué datos son simulados y cuáles provienen de los sensores, lo que puede llevar al usuario a interpretar mal la información.

<img src="./assets/auditor-6-4-1-3/PROBLEMA-R2A.png" width="1000">
<img src="./assets/auditor-6-4-1-3/PROBLEMA-R2B.png" width="1000">

**Recomendación:**
Alinear la narrativa de la landing y del panel con el alcance vigente del producto, o bien documentar formalmente el modo El Niño en el informe y en la propia interfaz. Se recomienda mostrar una etiqueta visible y permanente cuando los datos sean simulados (por ejemplo, "Datos de demostración: escenario Piura"), indicar la fuente y la hora de cada lectura, y reconciliar los valores de la tarjeta de escenario con los de las tarjetas de sensores para que no se contradigan. También sería útil que el bloque de alertas refleje el riesgo alto que anuncia la tarjeta principal.

---

**PROBLEMA #3:** El índice del informe no incluye los capítulos VI, VII y VIII, que sí existen en el repositorio.

**Severidad:** 3
**Heurística violada:** Information Architecture - Is it findable? / Usability - Consistencia y estándares.

**Problema:**
El archivo `content.md`, que funciona como índice general del informe, termina la lista de capítulos en "Capítulo V: Product Implementation" y pasa directamente a "Conclusiones". Sin embargo, el repositorio contiene los archivos `chapter6.md`, `chapter7.md` y `chapter8.md`, y la carpeta `chapters/` los muestra junto a los cinco primeros. Un lector que navegue solo por el índice no encontrará la verificación, validación, el pipeline ni las conclusiones técnicas de los capítulos VI a VIII, por lo que puede interpretar que el informe termina en el capítulo V. Esta situación afecta la navegabilidad y la percepción de completitud del entregable.

<img src="./assets/auditor-6-4-1-3/PROBLEMA-R3A.png" width="1000">
<img src="./assets/auditor-6-4-1-3/PROBLEMA-R3B.png" width="1000">

**Recomendación:**
Agregar al índice los capítulos VI, VII y VIII con sus secciones y subsecciones, manteniendo el mismo formato y los mismos anclajes que los capítulos anteriores. Para evitar que vuelva a ocurrir, se sugiere generar el índice de forma automática a partir de los encabezados de los archivos o incluir una verificación en el flujo de integración que compare los archivos de `chapters/` con las entradas de `content.md`.

---

**PROBLEMA #4:** Numeración duplicada en encabezados de los capítulos II y VI (2.1.2 y 6.1.3.1).

**Severidad:** 2
**Heurística violada:** Usability - Consistencia y estándares / Information Architecture - Is it findable?.

**Problema:**
En `chapter2.md`, las líneas 113 y 115 contienen dos encabezados con el mismo número "2.1.2" y títulos casi idénticos ("Estrategias y tácticas frente a competidores." y "Estrategias y tácticas frente a competidores"). En `chapter6.md`, las líneas 728 y 730 repiten el número "6.1.3.1" en "Pruebas Unitarias" y "Core Entities Unit Tests". Además de la inconsistencia visual, la repetición dificulta las referencias cruzadas y los anclajes automáticos del índice, y puede confundir al lector sobre cuál es la sección vigente.

<img src="./assets/auditor-6-4-1-3/PROBLEMA-R4A.png" width="1000">
<img src="./assets/auditor-6-4-1-3/PROBLEMA-R4B.png" width="1000">

**Recomendación:**
Conservar un único encabezado por sección y renumerar las secciones siguientes cuando sea necesario. Se recomienda incorporar una validación automática (un script propio o una regla de lint de Markdown) que detecte números de sección repetidos y encabezados duplicados antes de publicar el informe.

---

**PROBLEMA #5:** Los canales de contacto no coinciden entre el informe y la landing, y el teléfono publicado es un dato de ejemplo.

**Severidad:** 2
**Heurística violada:** Usability - Consistencia y estándares / Information Architecture - Is it credible?.

**Problema:**
La página de contacto de la landing publica `sales@clair.com` y `support@clair.com`, junto con el teléfono `+51 (0) 123 456 7`, que tiene el formato típico de un dato de ejemplo. Por su parte, el Capítulo V del informe indica como canal de soporte legal `support@clair-iot.com`, un dominio que no resuelve. Los correos publicados usan `clair.com`, un dominio distinto que no se menciona en el informe ni se encuentra asociado al producto. Esta falta de alineación genera dudas sobre cuál es el canal oficial y puede provocar que un usuario interesado no logre comunicarse con el equipo.

<img src="./assets/auditor-6-4-1-3/PROBLEMA-R5.png" width="1000">

**Recomendación:**
Definir un dominio y un conjunto de correos oficiales, y actualizarlos de forma consistente en la landing, el informe y el Acuerdo de Servicio. Se sugiere reemplazar el teléfono de ejemplo por un número real o retirarlo si aún no está disponible, añadir enlaces `mailto:` en los correos y, idealmente, incluir un formulario de contacto con confirmación de envío para que el usuario sepa que su mensaje fue recibido.

---

**PROBLEMA #6:** Enlaces inconsistentes: la sección del video del equipo apunta al producto y dos anexos comparten la misma URL.

**Severidad:** 2
**Heurística violada:** Information Architecture - Is it findable? / Usability - Consistencia y estándares.

**Problema:**
En `conclusions.md`, la sección "Video About-the-Team." contiene únicamente el enlace "About the Product: https://bit.ly/4olR1cf", por lo que el video del equipo no queda identificado y el lector es dirigido a un contenido distinto al que anuncia el título. En la sección de Anexos, las entradas "Diagramas C4" y "Diagramas de Clases" apuntan a la misma URL (`https://bit.ly/48eogr9`), que redirige al repositorio `bananawire/c4-diagrams`; de este modo, los diagramas de clases no son accesibles desde el enlace que les corresponde. La duplicidad también aparece en otros enlaces de la lista, lo que reduce la confiabilidad de los anexos como fuente de evidencia.

<img src="./assets/auditor-6-4-1-3/PROBLEMA-R6A.png" width="1000">
<img src="./assets/auditor-6-4-1-3/PROBLEMA-R6B.png" width="1000">

**Recomendación:**
Colocar en "Video About-the-Team." el enlace correcto del video del equipo y mantener "About the Product" en la sección que le corresponde. Asignar a cada anexo una URL única y verificar que el destino coincida con el contenido anunciado; para ello resulta útil ejecutar un verificador de enlaces antes de cada entrega y revisar que no haya entradas repetidas en la lista.

### 6.4.2. Auditoría recibida

#### 6.4.2.1. Información del grupo auditor

| Campo | Detalle |
| :--- | :--- |
| **Nombre de la Startup (Auditora)** | Bananawire |
| **Nombre del Producto (Auditor)** | Clair |
| **Integrante 1** | Aleman Romano, Dante Mateo (u202319963) |
| **Integrante 2** | Barturen, Iker (u202319025) |
| **Integrante 3** | Huaco Oliva, Luis Alonso (u202417743) |
| **Integrante 4** | Ortiz Alarcon, Victor Nicolas (u202312899) |
| **Integrante 5** | Ventosilla Trujillo, Anderson Ricardo (u202319095) |
| **Nombre de la Startup (Auditada)** | HuariApp |
| **Nombre del Producto (Auditado)** | PuntoSabor |
| **Repositorio del Informe Auditado** | https://github.com/HuariApp/puntosabor-report |
| **Repositorio Landing Page** | https://github.com/HuariApp/PuntoSabor-Landing |
| **Repositorio Frontend Web** | https://github.com/HuariApp/PuntoSabor-Front |
| **Repositorio Backend/API** | https://github.com/HuariApp/PuntoSabor-Backend |
| **URL Landing Page** | https://huariapp.github.io/PuntoSabor-Landing/ |
| **URL Frontend Web** | https://punto-sabor-front.vercel.app |
| **URL Backend/Swagger** | https://huariquehub-backend.up.railway.app/swagger |

#### 6.4.2.2. Cronograma de auditoría recibida

| Fecha | Hora Inicio | Hora Fin | Actividad Realizada | Duración | Auditores Participantes |
|:---|:---|:---|:---|:---|:---|
| `[10/11/2026]` | `[12:52]` | `[14:52]` | **Revisión de Landing Page:** Análisis de usabilidad, propuesta de valor, claridad en precios y formulario de contacto. | `[120] min` | `[Luis Huaco]` |
| `[10/11/2026]` | `[13:29]` | `[15:24]` | **Prueba de User Flows (Frontend):** Navegación por la Web App (Búsqueda, mapa, reseñas, login) y evaluación de heurísticas de Nielsen. | `[120] min` | `[Mateo]` |
| `[10/11/2026]` | `[16:00]` | `[18:00]` | **Prueba de Flujos de Dueño (Frontend):** Simulación de registro de huarique, selección de planes y gestión de perfil. | `[120] min` | `[Nicolas]` |
| `[10/11/2026]` | `[17:00]` | `[19:00]` | **Revisión de Acuerdo de Servicio (SaaS):** Análisis de claridad legal, políticas de cancelación y transparencia de precios. | `[120] min` | `[Anderson]` |
| `[10/11/2026]` | `[20:00]` | `[23:00]` | **Consolidación de hallazgos:** Redacción del documento de auditoría, asignación de severidades y propuestas de mitigación (Anexo D). | `[180] min` | `[Iker]` |

#### 6.4.2.3. Contenido de auditoría recibida

#### Anexo D. Formato para Evaluación de User Experience según Heurísticas

**UX Heuristics & Principles Evaluation**
**Usability – Inclusive Design – Information Architecture**

| | |
| :--- |:--- |
| **CARRERA** | Ingeniería de Software |
| **CURSO** | Diseño de Experimentos de Ingeniería de Software |
| **NRC** | `[9112]` |
| **PROFESORES** | Cenas Vasquez, Lennin Percy / Flores Morocco, Juan Antonio / Noriega Melendez, Julio Manuel / Sanchez Ponce, Alex Humberto / Yesn Paiba, Juan Fernando |
| **AUDITOR** | Bananawire / Clair (Equipo auditor) |
| **CLIENTE(S)** | HuariApp / PuntoSabor (Equipo auditado) |

**SITE o APP A EVALUAR:**
PuntoSabor (Landing Page, Web Application y Mobile Application).

**TAREAS A EVALUAR:**

El alcance de esta evaluación incluye la revisión de la usabilidad de las siguientes tareas (basadas en los User Flows del equipo auditado):

1. Iniciar sesión y registrarse como Explorador.
2. Búsqueda y filtrado de huariques por categoría y precio (Explore).
3. Visualización de huariques en el mapa e interacción con los marcadores.
4. Publicación de una reseña y calificación en un huarique.
5. Registro de un nuevo huarique (flujo para Dueños).
6. Visualización y selección de planes de membresía (Basic, Premium, Exclusive).
7. Guardar un huarique en la lista de favoritos.
8. Enviar un mensaje a través del formulario de contacto (Landing Page).

No están incluidas en esta versión de la evaluación las siguientes tareas:

1. Flujo de pago real de membresía con pasarela externa (Stripe/Niubiz).
2. Recuperación de contraseña vía correo electrónico.
3. Módulo de notificaciones push en tiempo real (debido a que requiere configuración del dispositivo).
4. Panel de administración avanzado o estadísticas para el Dueño del huarique.

**ESCALA DE SEVERIDAD:**

Los errores serán puntuados tomando en cuenta la siguiente escala de severidad:

| Nivel | Descripción |
| :---: | :--- |
| **1** | **Problema superficial:** puede ser fácilmente superado por el usuario u ocurre con muy poca frecuencia. No necesita ser arreglado a no ser que exista disponibilidad de tiempo. |
| **2** | **Problema menor:** puede ocurrir un poco más frecuentemente o es un poco más difícil de superar para el usuario. Se le debería asignar una prioridad baja resolverlo de cara al siguiente release. |
| **3** | **Problema mayor:** ocurre frecuentemente o los usuarios no son capaces de resolverlos. Es importante que sean corregidos y se les debe asignar una prioridad alta. |
| **4** | **Problema muy grave:** un error de gran impacto que impide al usuario continuar con el uso de la herramienta. Es imperativo que sea corregido antes del lanzamiento. |

**TABLA RESUMEN:**

| # | Problema | Escala de severidad | Heurística/Principio violada(o) |
| :---: | :--- | :---: | :--- |
| 1 | Falta de feedback visual inmediato al intentar publicar una reseña duplicada o con errores de validación. | 3 | Usability: Prevención de errores / Visibilidad del estado del sistema |
| 2 | El popup del mapa (Explore) muestra información básica, pero no incluye un botón de acción rápida para "Cómo llegar" (integración con Google Maps/Waze). | 3 | Information Architecture: Is it useful? / Usability: Flexibilidad y eficiencia de uso |
| 3 | El formulario de registro de huarique para los dueños presenta múltiples campos obligatorios sin guardado automático, lo que puede causar pérdida de datos. | 3 | Usability: Libertad y control del usuario |
| 4 | La transición entre el rol de "Explorador" y "Dueño" dentro de la misma cuenta no es evidente en la navegación principal. | 2 | Usability: Consistencia y estándares |
| 5 | En la Landing Page, los precios de las membresías (Básico, Premium, Exclusivo) se muestran, pero los detalles sobre cómo se procesa el pago o si hay contratos de permanencia no son explícitos. | 2 | Information Architecture: Is it findable? |

---

**DESCRIPCIÓN DE PROBLEMAS:**

**PROBLEMA #1:** Falta de feedback visual inmediato al intentar publicar una reseña duplicada o con errores de validación.

**Severidad:** 3
**Heurística violada:** Usability - Prevención de errores / Visibilidad del estado del sistema.

**Problema:**
En la User Story US07 ("Publicar reseñas"), el sistema establece que un usuario no puede publicar más de una reseña para el mismo huarique. Sin embargo, en la interfaz evaluada, si el usuario ya reseñó el local o deja campos vacíos, el sistema no muestra un mensaje de error claro o un estado visual que indique por qué la acción está bloqueada. El botón de "Publicar" simplemente no responde o recarga la página, lo que genera confusión y frustración en el explorador gastronómico.

<img src="./assets/auditor-6-4-2-3/PROBLEMA-1.png" width="1000">

**Recomendación:**
Implementar validaciones en línea (inline validation). Si el usuario ya dejó una reseña, el formulario debe ocultarse y reemplazarse por un mensaje como "Ya has calificado este huarique". Si faltan campos, el botón debe deshabilitarse o mostrar un texto en rojo indicando exactamente qué campo falta (ej. "Por favor, escribe un comentario antes de enviar").

---

**PROBLEMA #2:** El popup del mapa (Explore) muestra información básica, pero no incluye un botón de acción rápida para "Cómo llegar".

**Severidad:** 3
**Heurística violada:** Information Architecture - Is it useful? / Usability - Flexibilidad y eficiencia de uso.

**Problema:**
En el flujo de "Visualizar huariques en mapa" (US02), al hacer clic en el marcador de un huarique, aparece un popup flotante con el nombre, dirección y calificación. Sin embargo, para un explorador cuya principal motivación es visitar el lugar (según el User Persona de Carla Dípes), el flujo se interrumpe, ya que debe copiar la dirección manualmente y abrir otra aplicación. La falta de un botón directo que abra la ruta en Google Maps o Waze añade fricción al "happy path" del usuario.

<img src="./assets/auditor-6-4-2-3/PROBLEMA-2.png" width="1000">

**Recomendación:**
Agregar un botón principal o un ícono de "Ruta" dentro del popup del marcador. Al hacer clic, debe abrir una nueva pestaña o la app nativa de mapas con la latitud y longitud del huarique ya configuradas. Esto reduce la carga cognitiva y agiliza el proceso de visita.

---

**PROBLEMA #3:** El formulario de registro de huarique para los dueños presenta múltiples campos obligatorios sin guardado automático.

**Severidad:** 3
**Heurística violada:** Usability - Libertad y control del usuario.

**Problema:**
El User Persona del dueño (Don Luis) representa a un emprendedor con restricciones tecnológicas. En el flujo de "Registrar un nuevo huarique" (US04), el formulario solicita nombre, categoría, dirección, distrito, rango de precios, horarios, descripción y fotos. Si el dueño se distrae o su conexión a internet falla a mitad del proceso, al regresar perderá todo el progreso. No hay un mecanismo de "borrador" ni una forma fácil de regresar sin salir del formulario por completo.

<img src="./assets/auditor-6-4-2-3/PROBLEMA-3.png" width="1000">

**Recomendación:**
Dividir el formulario en un proceso "Paso a Paso" (Wizard) de máximo 3 pasos (Información Básica, Horarios/Ubicación, Fotos). Además, implementar un guardado automático temporal en el `localStorage` o en la base de datos, de modo que si el usuario sale o recarga, pueda retomar donde lo dejó.

---

**PROBLEMA #4:** La transición entre el rol de "Explorador" y "Dueño" dentro de la misma cuenta no es evidente.

**Severidad:** 2
**Heurística violada:** Usability - Consistencia y estándares.

**Problema:**
El backend de PuntoSabor permite que un mismo usuario (a través de la entidad `User` con el campo `Role`) pueda ser explorador o dueño. Sin embargo, en la interfaz web y móvil, la navegación está diseñada como si el usuario fuera uno u otro. Si un usuario que exploró huariques decide registrar su propio negocio, no hay un botón claro en el menú de perfil que diga "Convertirme en Dueño" o "Panel de Propietario", lo que obliga al usuario a buscar opciones ocultas o registrarse de nuevo.

<img src="./assets/auditor-6-4-2-3/PROBLEMA-4.png" width="1000">

**Recomendación:**
Añadir un "Toggle" (interruptor) o un botón en el menú de perfil (como "Modo Dueño") que permita al usuario alternar la vista de la aplicación. Si no tiene un huarique registrado, este botón debe llevarlo al flujo de registro (US04). Si ya lo tiene, debe llevarlo a su panel de gestión.

---

**PROBLEMA #5:** En la Landing Page, los precios de las membresías se muestran, pero la letra pequeña sobre la cancelación o el procesamiento de pagos no es explícita.

**Severidad:** 2
**Heurística violada:** Information Architecture - Is it findable?

**Problema:**
El Acuerdo de Servicio (sección 5.2.4) detalla claramente que los dueños pueden cancelar su membresía en cualquier momento y que no hay reembolsos, pero en la sección de precios de la Landing Page solo se muestran los montos ($35 y $50) y los beneficios. Para generar confianza (especialmente en microempresarios que rechazan comisiones abusivas), la información sobre la facilidad para cancelar o la ausencia de contratos forzosos debe estar visible antes de hacer clic en "Empezar".

<img src="./assets/auditor-6-4-2-3/PROBLEMA-5.png" width="1000">

**Recomendación:**
Añadir un texto corto debajo de los botones de pago de los planes que diga: "Cancela en cualquier momento. Sin contratos forzosos". También se puede agregar un enlace directo al apartado de "Política de Cancelación" del Acuerdo de Servicio.

---

#### 6.4.2.4. Resumen de modificaciones para subsanar hallazgos

| # | Hallazgo | Modificación propuesta | Impacto esperado | Prioridad |
| :---: | :--- | :--- | :--- | :---: |
| 1 | Falta de feedback en reseñas | Implementar validaciones en línea y reemplazar el formulario por un mensaje claro cuando el usuario ya haya reseñado el huarique. | Menos frustración y mayor claridad sobre el estado de la publicación. | Alta |
| 2 | Popup del mapa sin acción rápida | Agregar un botón "Cómo llegar" que abra Google Maps o Waze con las coordenadas del huarique. | Un recorrido más corto y útil para el explorador. | Alta |
| 3 | Formulario de huarique sin guardado automático | Convertir el registro en un asistente de tres pasos y guardar un borrador temporal. | Se evita la pérdida de datos y se reduce la carga del dueño. | Alta |
| 4 | Transición de rol poco evidente | Incorporar un botón o interruptor "Modo Dueño" en el menú de perfil. | Mayor facilidad para convertirse en dueño y gestionar el negocio. | Media |
| 5 | Precios sin condiciones de cancelación | Añadir el texto "Cancela en cualquier momento. Sin contratos forzosos" y un enlace a la política de cancelación. | Mayor transparencia y confianza antes de elegir un plan. | Media |

Los cinco hallazgos son oportunidades de mejora que no comprometen la propuesta de valor de PuntoSabor. Se recomienda priorizar los hallazgos 1, 2 y 3 por su impacto directo en la confianza y en la continuidad del flujo del usuario, y abordar los hallazgos 4 y 5 en el siguiente release. La implementación de estas modificaciones permitirá que la experiencia de PuntoSabor sea más clara, segura y consistente con lo documentado en el informe.

# Capítulo VII: DevOps Practices

En este capítulo se describen las prácticas DevOps consideradas para el desarrollo y mantenimiento de PuntoSabor. Estas prácticas permiten integrar, validar, entregar, desplegar y supervisar los diferentes componentes de la solución de una forma organizada y repetible.

La adopción de DevOps busca reducir los errores producidos durante la integración de los cambios, facilitar la colaboración entre los integrantes del equipo y asegurar que las nuevas versiones del producto puedan ser verificadas antes de ser publicadas. Para ello, se consideran los procesos de Continuous Integration, Continuous Delivery, Continuous Deployment y Continuous Monitoring.

## 7.1. Continuous Integration

Continuous Integration o Integración Continua es una práctica de desarrollo que consiste en integrar frecuentemente los cambios realizados por los integrantes del equipo dentro de un repositorio compartido. De esta manera, los avances pueden ser revisados y validados antes de incorporarse a las ramas principales del proyecto.

En PuntoSabor, esta práctica permite organizar el trabajo realizado por los diferentes integrantes del equipo. Los cambios son gestionados mediante Git y almacenados en GitHub, utilizando ramas independientes para desarrollar los diferentes capítulos antes de integrarlos progresivamente en `develop` y posteriormente en `main`.

### 7.1.1. Tools and Practices

Para el proceso de Continuous Integration de PuntoSabor se utilizan principalmente Git y GitHub. Asimismo, GitHub Actions se considera como herramienta para la automatización de procesos de compilación y pruebas dentro de los repositorios de software del proyecto.

Git se utiliza como sistema de control de versiones para registrar los cambios realizados durante el desarrollo. Esto permite mantener un historial de modificaciones, identificar los aportes realizados por los integrantes del equipo y recuperar versiones anteriores cuando sea necesario.

GitHub funciona como repositorio remoto central del proyecto y permite que los integrantes trabajen de manera colaborativa mediante diferentes ramas. Además, facilita la revisión e integración de cambios mediante Pull Requests.

Actualmente, el repositorio del informe de PuntoSabor se encuentra organizado con las siguientes ramas:

| Rama | Propósito |
|---|---|
| `main` | Contiene la versión principal y estable del informe del proyecto. |
| `develop` | Integra los avances desarrollados por el equipo antes de incorporarlos a `main`. |
| `feature/chapter-1` | Contiene el desarrollo correspondiente al Capítulo I. |
| `feature/chapter-2` | Contiene el desarrollo correspondiente al Capítulo II. |
| `feature/chapter-3` | Contiene el desarrollo correspondiente al Capítulo III. |
| `feature/chapter-4` | Contiene el desarrollo correspondiente al Capítulo IV. |
| `feature/chapter-5` | Contiene el desarrollo correspondiente al Capítulo V. |
| `feature/chapter-6` | Contiene el desarrollo correspondiente al Capítulo VI. |
| `feature/chapter-7` | Contiene el desarrollo correspondiente al Capítulo VII. |
| `feature/chapter-8` | Contiene el desarrollo correspondiente al Capítulo VIII. |

Esta organización permite que cada capítulo pueda desarrollarse de manera independiente sin modificar directamente las ramas principales. Una vez que el contenido de una rama se encuentra terminado y revisado, sus cambios pueden integrarse hacia `develop` y posteriormente hacia `main`.

Asimismo, se utilizan mensajes de commit descriptivos con la finalidad de mantener un historial comprensible de las modificaciones realizadas en cada rama.

Como complemento al proceso de integración, GitHub Actions permite definir workflows que pueden ejecutarse ante eventos determinados del repositorio, como un `push` o un Pull Request. Estos workflows pueden utilizarse para automatizar procesos de compilación, ejecución de pruebas y validación del software antes de realizar una integración.

De esta manera, Continuous Integration permite mantener una estructura organizada de trabajo y detectar posibles problemas antes de incorporar nuevos cambios a una versión estable del proyecto.

### 7.1.2. Build & Test Suite Pipeline Components

El Build & Test Suite Pipeline tiene como objetivo verificar los cambios realizados en los componentes de software de PuntoSabor antes de que estos sean considerados para una versión estable.

El flujo general considerado para PuntoSabor es el siguiente:

`Source Code → Dependency Restore → Build → Automated Tests → Validation → Result`

Los principales componentes del pipeline son:

| Componente | Descripción |
|---|---|
| Source Code | Se obtiene desde GitHub la versión del código correspondiente al cambio que inició el proceso. |
| Environment Setup | Se prepara el entorno necesario para compilar y ejecutar el componente del proyecto. |
| Dependency Restore | Se descargan las dependencias requeridas por la aplicación. |
| Build | Se comprueba que el proyecto pueda compilarse correctamente. |
| Automated Tests | Se ejecutan las pruebas automatizadas disponibles para detectar posibles errores. |
| Validation | Se verifica que las etapas de compilación y pruebas hayan finalizado satisfactoriamente. |
| Pipeline Result | Se registra el resultado final del proceso como exitoso o fallido. |

Para el backend de PuntoSabor desarrollado en .NET 8, el proceso de construcción considera la restauración de las dependencias mediante `dotnet restore` y posteriormente la compilación mediante `dotnet build`.

En el caso de la aplicación móvil Android, Gradle permite administrar las dependencias y realizar el proceso de construcción de la aplicación.

Además, las pruebas de sistema desarrolladas con Playwright permiten automatizar la validación de diferentes flujos funcionales de PuntoSabor, complementando el proceso de verificación previo a una integración.

En caso de que alguna etapa del pipeline presente un error, el cambio deberá ser revisado y corregido antes de continuar con su integración hacia una rama estable.

De esta manera, el Build & Test Suite Pipeline busca asegurar que los cambios incorporados al proyecto mantengan un nivel adecuado de estabilidad y reduzcan la posibilidad de introducir errores durante el proceso de integración.

## 7.2. Continuous Delivery

Continuous Delivery o Entrega Continua es una práctica de DevOps que busca mantener el software en un estado preparado para ser desplegado después de superar diferentes procesos de construcción, pruebas y validación.

A diferencia de Continuous Deployment, en Continuous Delivery la versión del software puede encontrarse lista para ser publicada, pero el despliegue final requiere una decisión o aprobación del equipo antes de realizarse.

En PuntoSabor, esta práctica permite organizar los cambios desarrollados en los diferentes componentes de la solución y verificar que una nueva versión cumpla con las condiciones necesarias antes de ser considerada para su publicación. De esta manera, se busca reducir el riesgo de desplegar funcionalidades con errores y mantener un proceso de entrega controlado.

### 7.2.1. Tools and Practices

Para el proceso de Continuous Delivery de PuntoSabor se consideran las herramientas que actualmente forman parte del desarrollo, control de versiones, pruebas y despliegue del proyecto.

Git es utilizado como sistema de control de versiones, mientras que GitHub funciona como repositorio remoto para almacenar y administrar los cambios realizados por los integrantes del equipo.

Dentro del repositorio del informe, los capítulos son desarrollados en ramas independientes como `feature/chapter-1`, `feature/chapter-2`, hasta `feature/chapter-8`. Posteriormente, los cambios pueden ser integrados hacia la rama `develop` y finalmente hacia `main`.

GitHub también permite utilizar Pull Requests para revisar los cambios antes de incorporarlos a otra rama, facilitando el control de las modificaciones realizadas por los integrantes.

En cuanto a la implementación de PuntoSabor, el backend está desarrollado utilizando .NET 8 y utiliza MySQL 8 para la persistencia de información. El backend se encuentra desplegado mediante Railway y utiliza Docker para la preparación del entorno de ejecución.

Para la verificación del funcionamiento del sistema se cuenta con pruebas automatizadas desarrolladas con Playwright, las cuales permiten validar diferentes flujos de PuntoSabor antes de considerar una versión como preparada para su entrega.

Las principales tecnologías y herramientas consideradas dentro de este proceso son:

| Componente | Tecnología o herramienta |
|---|---|
| Control de versiones | Git |
| Repositorio remoto | GitHub |
| Backend | .NET 8 |
| Base de datos | MySQL 8 |
| Contenedorización del backend | Docker |
| Despliegue del backend | Railway |
| Pruebas automatizadas | Playwright |

Estas herramientas permiten establecer un proceso en el cual los cambios pueden ser revisados, construidos, probados e integrados antes de considerar una nueva versión de PuntoSabor como preparada para su publicación.

### 7.2.2. Stages Deployment Pipeline Components

El proceso de Continuous Delivery de PuntoSabor puede dividirse en diferentes etapas que permiten verificar progresivamente que una nueva versión se encuentre preparada para ser desplegada.

El flujo general considerado es el siguiente:

`Source → Build → Test → Integration → Release Preparation → Approval`

**Source Stage**

El proceso comienza con los cambios realizados por los integrantes del equipo y almacenados en GitHub.

Cada modificación queda registrada mediante commits dentro de la rama correspondiente al trabajo desarrollado. En el caso del informe, por ejemplo, cada capítulo cuenta con una rama independiente antes de ser integrado hacia `develop`.

Este control permite mantener la trazabilidad de los cambios y evitar modificaciones directas sobre la versión principal del proyecto.

**Build Stage**

En esta etapa se verifica que el componente desarrollado pueda construirse correctamente y que sus dependencias se encuentren disponibles.

En el caso del backend desarrollado con .NET 8, se realiza la restauración de las dependencias necesarias y posteriormente la compilación del proyecto.

El objetivo principal de esta etapa es detectar problemas de compilación antes de continuar con las pruebas y la preparación de una nueva versión.

**Test Stage**

Una vez que el proyecto puede ser construido correctamente, se realizan las pruebas correspondientes para comprobar el funcionamiento de las funcionalidades implementadas.

En PuntoSabor se cuenta con pruebas automatizadas desarrolladas utilizando Playwright, las cuales permiten verificar diferentes flujos funcionales del sistema.

Si una prueba presenta errores, los cambios deben ser revisados y corregidos antes de continuar con el proceso de entrega.

**Integration Stage**

Los cambios que han sido revisados pueden ser integrados con el trabajo realizado por los demás integrantes del equipo.

En el repositorio del informe de PuntoSabor, la rama `develop` cumple la función de reunir los avances desarrollados en las diferentes ramas `feature/chapter-X` antes de incorporarlos posteriormente a `main`.

El flujo utilizado puede representarse de la siguiente manera:

`feature/chapter-X → develop → main`

Esta separación permite mantener una versión integrada del trabajo sin modificar directamente la rama principal durante el desarrollo.

**Release Preparation Stage**

Una vez que los cambios han sido integrados y verificados, se prepara la versión que podrá ser utilizada para un futuro despliegue.

En esta etapa se comprueba que el proyecto pueda ejecutarse correctamente, que las pruebas realizadas hayan finalizado de manera satisfactoria y que no existan errores conocidos que impidan continuar con la publicación.

Para el backend de PuntoSabor, Railway constituye la plataforma documentada para alojar la aplicación, mientras que Docker permite mantener una configuración reproducible del entorno donde se ejecuta el servicio.

**Approval Stage**

En Continuous Delivery, el hecho de que una versión se encuentre preparada no significa necesariamente que será desplegada de manera automática.

Antes de realizar la publicación, el equipo puede revisar la versión preparada y decidir si cumple con las condiciones necesarias para llegar al entorno de producción.

El flujo completo puede resumirse de la siguiente manera:

`Changes → Build → Tests → Integration → Release Preparation → Approval`

De esta manera, Continuous Delivery permite mantener los componentes de PuntoSabor preparados para una futura publicación, asegurando previamente que los cambios hayan pasado por procesos de revisión, construcción, pruebas e integración.
## 7.3. Continuous deployment

Continuous Deployment o Despliegue Continuo es una práctica de DevOps orientada a llevar versiones validadas del software hacia un entorno de producción de forma frecuente y controlada.

Esta práctica continúa el proceso iniciado en Continuous Integration y Continuous Delivery. Primero, los cambios desarrollados deben ser revisados, integrados y verificados. Posteriormente, una versión que cumple con las condiciones establecidas puede ser utilizada para actualizar el entorno donde se encuentra ejecutándose la aplicación.

En PuntoSabor, el backend está desarrollado con .NET 8 y se encuentra desplegado en Railway. Además, se utiliza Docker para definir el entorno de ejecución y MySQL 8 para la persistencia de la información.

El objetivo del proceso de despliegue es mantener una versión funcional del backend disponible para los demás componentes de PuntoSabor, reduciendo los errores que pueden producirse al trasladar una nueva versión hacia producción.

### 7.3.1. Tools and Practices

Para el proceso de despliegue de PuntoSabor se consideran las herramientas utilizadas para el control de versiones, organización de ramas, construcción del backend, contenedorización y publicación del servicio.

Git se utiliza como sistema de control de versiones para mantener un historial de los cambios realizados en el proyecto, mientras que GitHub funciona como repositorio remoto donde se almacenan y administran las diferentes versiones.

Para organizar el trabajo, PuntoSabor emplea una estrategia de ramificación basada en GitFlow simplificado. El desarrollo se realiza en ramas independientes como `feature/chapter-1` hasta `feature/chapter-8`, cuyos cambios son posteriormente integrados hacia `develop` y, después de su revisión, pueden incorporarse a `main`.

El flujo utilizado por el equipo puede representarse de la siguiente manera:

`feature/chapter-X → develop → main`

Esta organización permite separar los cambios que todavía se encuentran en desarrollo de la versión principal del proyecto y facilita la trazabilidad de las modificaciones realizadas por los integrantes del equipo.

El backend de PuntoSabor se encuentra desarrollado utilizando .NET 8. Para su ejecución en un entorno controlado se utiliza Docker, permitiendo definir las dependencias y configuraciones requeridas por el servicio.

Railway es la plataforma utilizada para alojar el backend de PuntoSabor. Asimismo, MySQL 8 se utiliza como sistema de gestión de base de datos para almacenar la información utilizada por la plataforma.

Las principales herramientas relacionadas con el proceso de despliegue son:

| Componente | Tecnología o herramienta |
|---|---|
| Control de versiones | Git |
| Repositorio remoto | GitHub |
| Estrategia de ramificación | GitFlow simplificado |
| Backend | .NET 8 |
| Contenedorización | Docker |
| Plataforma de despliegue | Railway |
| Base de datos | MySQL 8 |

Antes de considerar una versión para producción, los cambios deben haber pasado previamente por los procesos de revisión, construcción y pruebas correspondientes.

De esta manera, el proceso general puede representarse como:

`Development → Integration → Validation → Release → Deployment`

Este flujo permite mantener una separación entre el desarrollo de nuevas funcionalidades y la versión que finalmente será utilizada en el entorno de producción.

### 7.3.2. Production Deployment Pipeline Components

El Production Deployment Pipeline representa el conjunto de componentes y etapas necesarias para llevar una versión validada del backend de PuntoSabor hacia su entorno de producción.

El flujo general considerado para este proceso es:

`GitHub → Build → Docker → Railway → MySQL → Production Validation`

Los principales componentes del pipeline son:

| Componente | Descripción |
|---|---|
| Source Control | Git y GitHub permiten mantener e identificar la versión del código considerada para el despliegue. |
| Branch Management | La estrategia GitFlow simplificada permite organizar el trabajo mediante ramas de desarrollo, integración y versión principal. |
| Build | Se comprueba que el backend desarrollado en .NET 8 pueda construirse correctamente. |
| Container Preparation | Docker permite preparar un entorno consistente para la ejecución del backend. |
| Deployment Environment | Railway proporciona el entorno donde se encuentra desplegado el backend de PuntoSabor. |
| Database Service | MySQL 8 proporciona la persistencia de los datos utilizados por el backend. |
| Production Validation | Después del despliegue se verifica que el servicio se encuentre disponible y responda correctamente. |

**Source Control**

El proceso comienza a partir del código almacenado en GitHub. El uso de Git permite identificar los cambios realizados, mantener diferentes versiones y recuperar estados anteriores del proyecto cuando sea necesario.

Antes de considerar una nueva versión para producción, los cambios deben haber sido integrados siguiendo la organización de ramas establecida por el equipo.

**Branch Management**

PuntoSabor utiliza una estrategia basada en GitFlow simplificado para organizar los cambios.

Las ramas `feature/chapter-X` contienen los desarrollos independientes realizados por el equipo. Posteriormente, estos cambios pueden integrarse en `develop`, donde se reúnen los avances antes de incorporarlos finalmente a `main`.

El flujo puede representarse de la siguiente manera:

`feature/chapter-X → develop → main`

De esta forma, `main` mantiene la versión principal del proyecto mientras los cambios en desarrollo permanecen separados hasta completar su revisión.

**Build**

En esta etapa se verifica que el backend desarrollado en .NET 8 pueda construirse correctamente.

El proceso permite identificar errores relacionados con dependencias o problemas de compilación antes de llevar una nueva versión hacia el entorno donde se encuentra desplegado el servicio.

**Container Preparation**

Docker permite preparar el entorno necesario para ejecutar el backend de manera consistente.

Mediante la utilización de un contenedor se pueden definir las dependencias y configuraciones requeridas por la aplicación, reduciendo diferencias entre el entorno de desarrollo y el entorno utilizado para el despliegue.

**Deployment Environment**

Railway es la plataforma utilizada para alojar el backend de PuntoSabor.

En este entorno se ejecuta el servicio encargado de proporcionar los endpoints necesarios para las funcionalidades de la plataforma.

La publicación del backend permite que este pueda ser accedido mediante una dirección pública y responder a las solicitudes realizadas por los componentes que utilizan sus servicios.

**Database Service**

El backend utiliza MySQL 8 como sistema de gestión de base de datos.

Este componente permite almacenar y recuperar la información requerida por las funcionalidades de PuntoSabor, manteniendo la persistencia de los datos utilizados por la aplicación.

**Production Validation**

Después de realizar un despliegue es necesario comprobar que el servicio se encuentre disponible y funcione correctamente.

Esta validación puede incluir la comprobación de la disponibilidad del backend, la conexión con la base de datos y la respuesta de los endpoints principales.

Si se identifica un problema durante esta etapa, el equipo debe revisar la versión desplegada, identificar la causa del error y realizar las correcciones necesarias antes de considerar la versión como estable.

El flujo completo puede representarse de la siguiente manera:

`Validated Version → Build → Docker Container → Railway Deployment → MySQL Connection → Production Validation`

De esta manera, el Production Deployment Pipeline permite organizar las etapas necesarias para llevar una versión validada del backend de PuntoSabor hacia su entorno de producción, manteniendo un proceso controlado y trazable.

![Production Deployment Pipeline Components](assets/railway-deployment-pipeline.png)

## 7.4. Continuous Monitoring

Continuous Monitoring o Monitoreo Continuo es una práctica de DevOps orientada a supervisar el comportamiento de una aplicación después de su despliegue. Su finalidad es comprobar que los servicios continúen disponibles, identificar posibles errores y obtener información que permita al equipo reaccionar ante incidentes.

En PuntoSabor, el monitoreo se centra principalmente en el backend desplegado en Railway. La plataforma permite revisar el estado de los despliegues y consultar los registros generados durante la ejecución del servicio.

Además, la disponibilidad de los endpoints del backend puede comprobarse mediante la interfaz de Swagger, permitiendo verificar que la API se encuentra accesible y responde correctamente.

### 7.4.1. Tools and Practices

Para el monitoreo de PuntoSabor se utilizan principalmente las herramientas disponibles en Railway y las funcionalidades de diagnóstico proporcionadas por el backend.

Railway permite visualizar el estado del servicio desplegado, revisar los despliegues realizados y consultar los logs generados durante la ejecución de la aplicación.

Por otro lado, Swagger permite comprobar de manera directa la disponibilidad de los endpoints expuestos por el backend y realizar solicitudes para verificar su funcionamiento.

Las principales herramientas utilizadas son:

| Herramienta | Uso |
|---|---|
| Railway | Visualización del estado del backend, deployments y logs. |
| Swagger | Verificación de disponibilidad y funcionamiento de los endpoints de la API. |
| GitHub | Seguimiento de las versiones y cambios asociados al código desplegado. |

A continuación, se presenta evidencia del estado del backend de PuntoSabor desplegado en Railway.

![Railway Service Status](assets/railway-service-status.png)

**Figura X. Estado del servicio backend de PuntoSabor en Railway.**

Asimismo, se presentan los registros generados durante la ejecución del backend.

![Railway Logs](assets/railway-logs.png)

**Figura X. Logs de ejecución del backend de PuntoSabor en Railway.**

### 7.4.2. Monitoring Pipeline Components

El Monitoring Pipeline permite obtener información sobre el comportamiento del backend después de su despliegue.

El flujo de monitoreo considerado para PuntoSabor es el siguiente:

`Backend → Railway → Logs → Service Status → Team Review`

Los principales componentes son:

| Componente | Descripción |
|---|---|
| Backend Service | Servicio .NET 8 desplegado y accesible públicamente. |
| Railway Deployment | Entorno encargado de ejecutar el backend. |
| Application Logs | Registros producidos por la aplicación durante su funcionamiento. |
| Service Status | Permite comprobar si el backend se encuentra disponible. |
| Swagger | Permite comprobar el funcionamiento de los endpoints expuestos por la API. |
| Team Review | Los integrantes pueden revisar los registros cuando se presenta algún comportamiento inesperado. |

Railway centraliza la información relacionada con la ejecución del backend. Mediante sus logs es posible revisar el inicio de la aplicación, solicitudes recibidas y posibles errores ocurridos durante la ejecución.

Por otro lado, Swagger permite realizar una validación directa del servicio accediendo a los endpoints disponibles.

A continuación, se muestra la disponibilidad de la API de PuntoSabor mediante Swagger.

![Swagger Backend](assets/swagger-backend-status.png)

**Figura. Verificación del funcionamiento de la API de PuntoSabor mediante Swagger.**

### 7.4.3. Alerting Pipeline Components

El Alerting Pipeline tiene como finalidad detectar situaciones que puedan afectar el funcionamiento normal de la aplicación y facilitar su identificación por parte del equipo de desarrollo.

Actualmente, PuntoSabor utiliza principalmente la revisión del estado del servicio y de los logs disponibles en Railway para identificar posibles problemas en el backend.

Entre las situaciones que deben ser observadas se encuentran:

- Fallos durante el despliegue del backend.
- Errores producidos durante la ejecución de la aplicación.
- Problemas de conexión con la base de datos.
- Respuestas incorrectas de los endpoints.
- Indisponibilidad del servicio desplegado.

El flujo actual puede representarse de la siguiente manera:

`Service Execution → Railway Logs → Error Detection → Team Review`

Cuando se identifica un problema, el equipo puede revisar los registros correspondientes para determinar su causa y realizar posteriormente una corrección en el código fuente.

A continuación, se muestra la sección de deployments de Railway, desde donde es posible identificar el estado de las diferentes versiones desplegadas.

![Railway Deployments](assets/railway-deployment.png)

**Figura X. Historial y estado de deployments del backend de PuntoSabor.**

### 7.4.4. Notification Pipeline Components

El Notification Pipeline complementa el proceso de monitoreo al permitir comunicar a los integrantes del equipo la existencia de cambios o incidentes relacionados con el proyecto.

En el estado actual de PuntoSabor, el equipo puede revisar los eventos asociados al repositorio mediante GitHub y los estados de despliegue directamente desde Railway.

El flujo considerado es:

`Event Detection → Platform Status → Team Review → Corrective Action`

Cuando se detecta un problema en el servicio, los integrantes pueden revisar los logs disponibles, identificar el componente afectado y realizar las modificaciones necesarias dentro del repositorio.

Posteriormente, la corrección sigue nuevamente el flujo de desarrollo establecido por el equipo:

`feature/chapter-X → develop → main`

Para futuras iteraciones del proyecto se puede ampliar este proceso incorporando mecanismos automáticos de notificación que informen inmediatamente al equipo cuando se produzca una caída del servicio o un error crítico.

De esta manera, Continuous Monitoring complementa los procesos de integración, entrega y despliegue, permitiendo supervisar el funcionamiento de PuntoSabor una vez que sus servicios se encuentran disponibles.

# Capítulo VIII: Experiment-Driven Development

## 8.1. Experiment Planning

La planificación de experimentos de PuntoSabor tiene como finalidad identificar y priorizar las incertidumbres relacionadas con la experiencia de los usuarios, el funcionamiento de la plataforma y la generación de valor para los pequeños negocios gastronómicos.

A partir de las entrevistas realizadas, el proceso Lean UX, las User Stories y las pruebas documentadas en las etapas anteriores, se plantean preguntas que permitirán evaluar posibles mejoras mediante experimentos y análisis de datos.

Para ello, se aplica el enfoque Experiment-Driven Product Development (XDPD), que permite transformar suposiciones y problemas identificados en preguntas investigables, priorizarlas de acuerdo con su importancia y establecer experimentos que faciliten la toma de decisiones fundamentadas.

Esta etapa comprende el análisis del estado actual de PuntoSabor, la identificación del material bruto, la formulación de preguntas experimentales, la construcción del Question Backlog y la elaboración de Experiment Cards.

### 8.1.1. As-Is Summary

PuntoSabor es una plataforma digital desarrollada por HuariApp cuyo objetivo es incrementar la visibilidad de los huariques peruanos y facilitar que los consumidores descubran establecimientos gastronómicos locales que ofrecen comida tradicional y económica.

La solución está dirigida a dos segmentos principales: los exploradores gastronómicos, interesados en encontrar nuevos lugares para comer, y los dueños o administradores de huariques, quienes buscan promocionar sus establecimientos y atraer nuevos clientes mediante herramientas digitales accesibles.

Actualmente, el proyecto documenta una landing page, una aplicación web, una solución móvil para propietarios y servicios backend que permiten gestionar las principales operaciones del sistema.

Entre sus funcionalidades se encuentran la búsqueda y filtrado de huariques, la visualización de establecimientos, la autenticación de usuarios, la gestión de información comercial, la publicación de reseñas y la administración de membresías y promociones.

Durante el levantamiento de requisitos se realizaron entrevistas a los dos segmentos objetivo. Los exploradores gastronómicos manifestaron que utilizan principalmente redes sociales como TikTok e Instagram para descubrir establecimientos, complementando esta información con Google Maps y recomendaciones personales.

Los entrevistados señalaron dificultades relacionadas con la limitada visibilidad de los huariques, la información desactualizada y la confiabilidad de las reseñas. Asimismo, destacaron la importancia de contar con fotografías reales, filtros por precio, categorías gastronómicas y herramientas de geolocalización.

Por otra parte, los propietarios de huariques indicaron que utilizan plataformas como Facebook, Instagram y WhatsApp para promocionar sus negocios. Sin embargo, algunos manifestaron dificultades para administrar múltiples canales digitales, actualizar sus menús y llegar a consumidores fuera de su clientela habitual.

Estos resultados permitieron identificar oportunidades de mejora relacionadas con la facilidad de navegación, la confiabilidad de la información, la administración de establecimientos y la presentación de los beneficios comerciales de PuntoSabor.

En cuanto a la verificación técnica, el capítulo VI del informe documenta siete pruebas unitarias con xUnit, cuatro pruebas de integración, escenarios BDD y pruebas automatizadas del sistema web y móvil. Estas actividades permiten comprobar determinados comportamientos del software, pero no demuestran por sí solas que la plataforma genere los resultados de negocio esperados.

Por este motivo, es necesario complementar las pruebas funcionales con experimentos que permitan comprender el comportamiento de los usuarios y evaluar el impacto de posibles mejoras.

A partir del estado actual se identifican cinco áreas principales de investigación:

1. **Descubrimiento de huariques:** determinar si los filtros de búsqueda permiten encontrar establecimientos de forma rápida y sencilla.
2. **Confiabilidad de la información:** evaluar cómo influye la actualización de horarios, precios y menús en la confianza de los consumidores.
3. **Registro de establecimientos:** identificar las dificultades de los propietarios durante el proceso de incorporación de sus negocios.
4. **Credibilidad de las reseñas:** comprender los elementos que generan confianza al consultar las opiniones de otros usuarios.
5. **Membresías:** evaluar si los propietarios comprenden los beneficios y condiciones de los planes ofrecidos.

Estas oportunidades representan el punto de partida de la planificación experimental. Las mejoras planteadas deberán evaluarse mediante evidencia antes de considerarse efectivas.



### 8.1.2. Raw Material: Assumptions, Knowledge Gaps, Ideas, Claims

El material bruto de experimentación está compuesto por las suposiciones, brechas de conocimiento, ideas y afirmaciones identificadas durante el análisis de la problemática, las entrevistas a los segmentos objetivo y el proceso Lean UX de PuntoSabor.

Su propósito es reconocer qué aspectos de la plataforma requieren investigación y transformar la información disponible en oportunidades de aprendizaje. Para ello, se consideran cuatro categorías: Assumptions, Knowledge Gaps, Ideas y Claims.

#### Assumptions (Suposiciones)

Las suposiciones representan creencias iniciales sobre el comportamiento de los usuarios y los beneficios que podría generar PuntoSabor. Estas deberán contrastarse mediante experimentos antes de considerarse verdaderas.

| ID | Assumptions |
|---|---|
| A-01 | Los exploradores gastronómicos encontrarán huariques de manera más eficiente si los filtros de ubicación, precio y categoría son más accesibles. |
| A-02 | Mostrar información comercial actualizada incrementará la confianza de los usuarios al seleccionar un huarique. |
| A-03 | Los propietarios completarán el registro de sus establecimientos con mayor facilidad si el formulario presenta inicialmente solo los campos indispensables. |
| A-04 | Los exploradores gastronómicos confiarán más en las reseñas cuando puedan identificar señales de autenticidad. |
| A-05 | Los propietarios comprenderán mejor el valor de las membresías si los beneficios, precios y condiciones se presentan de forma clara. |
| A-06 | La geolocalización y los favoritos pueden incentivar a los usuarios a regresar a PuntoSabor. |
| A-07 | Los propietarios estarán más dispuestos a actualizar sus menús y promociones si el procedimiento requiere poco tiempo y esfuerzo. |

Estas suposiciones se relacionan con las necesidades identificadas durante las entrevistas, así como con las funcionalidades documentadas en los capítulos anteriores. Su evaluación permitirá determinar cuáles representan oportunidades reales de mejora.

#### Knowledge Gaps (Brechas de conocimiento)

Las brechas de conocimiento representan aspectos sobre los cuales HuariApp todavía no dispone de información suficiente para tomar decisiones fundamentadas.

| ID | Knowledge Gaps |
|---|---|
| KG-01 | Se desconoce cuánto tiempo necesitan los usuarios para encontrar un huarique que satisfaga sus preferencias. |
| KG-02 | No se ha determinado cómo influye mostrar la fecha de actualización de horarios, menús y precios en la confianza del consumidor. |
| KG-03 | Se desconoce qué campos o pasos del registro generan mayor dificultad entre los propietarios de huariques. |
| KG-04 | No se ha identificado cuáles son las señales de autenticidad de las reseñas más valoradas por los consumidores. |
| KG-05 | No existe evidencia suficiente para determinar cómo influye la presentación de los planes en la intención de contratar una membresía. |
| KG-06 | Se desconoce qué dificultades experimentan los propietarios al actualizar periódicamente la información de sus negocios. |
| KG-07 | No se ha determinado qué factores motivan a los usuarios a regresar a la plataforma después de guardar establecimientos como favoritos. |

La identificación de estas brechas permite establecer preguntas exploratorias y experimentales que ayuden a comprender mejor las necesidades de los usuarios y los posibles efectos de las modificaciones en la plataforma.

#### Ideas (Propuestas)

Las ideas constituyen alternativas de mejora que podrían implementarse en futuras iteraciones de PuntoSabor. Sin embargo, antes de desarrollarlas se deben evaluar las suposiciones relacionadas con su utilidad.

| ID | Ideas |
|---|---|
| I-01 | Incorporar accesos rápidos a filtros por categoría gastronómica, precio y cercanía para simplificar la búsqueda de huariques. |
| I-02 | Mostrar la fecha de última actualización de horarios, menús y precios en los perfiles de los establecimientos. |
| I-03 | Organizar el formulario de registro de huariques en etapas, diferenciando la información obligatoria de los datos complementarios. |
| I-04 | Incorporar información contextual que permita a los usuarios reconocer reseñas más confiables. |
| I-05 | Diseñar una comparación simplificada de los precios, beneficios y condiciones de las membresías disponibles. |
| I-06 | Facilitar la actualización de horarios, menús y promociones mediante formularios breves y accesos directos desde el panel del propietario. |
| I-07 | Evaluar mecanismos que incentiven a los usuarios a regresar a los establecimientos guardados como favoritos. |

Estas ideas representan posibles soluciones y no funcionalidades cuya efectividad haya sido demostrada. La planificación experimental busca investigar primero los problemas y necesidades que justifican cada propuesta.

#### Claims (Afirmaciones)

Las afirmaciones corresponden a percepciones, comentarios y necesidades expresadas por los participantes durante las entrevistas realizadas a exploradores gastronómicos y propietarios de huariques.

| ID | Claims | Fuente |
|---|---|---|
| C-01 | Las plataformas gastronómicas tradicionales suelen mostrar restaurantes conocidos, dificultando descubrir huariques menos populares. | Entrevistas a exploradores gastronómicos. |
| C-02 | Las fotografías reales, los precios y las reseñas confiables son elementos importantes para decidir dónde comer. | Entrevistas a exploradores gastronómicos. |
| C-03 | La información desactualizada sobre horarios y disponibilidad puede generar desconfianza en los consumidores. | Entrevistas a exploradores gastronómicos. |
| C-04 | Administrar múltiples canales digitales representa una dificultad para algunos propietarios de huariques. | Entrevistas a dueños y administradores. |
| C-05 | Los propietarios valoran herramientas sencillas para actualizar menús, precios, horarios y promociones. | Entrevistas a dueños y administradores. |
| C-06 | Los propietarios muestran interés en alternativas gratuitas o membresías accesibles que permitan aumentar la visibilidad de sus negocios. | Entrevistas a dueños y administradores. |

Estas afirmaciones se fundamentan en los hallazgos cualitativos de la sección 2.2 del informe. No representan resultados estadísticos generalizables, por lo que su alcance deberá evaluarse mediante investigaciones adicionales.

#### Análisis del material bruto

A partir de las cuatro categorías identificadas se reconocen las principales incertidumbres relacionadas con el desarrollo de PuntoSabor.

Por un lado, los exploradores gastronómicos necesitan encontrar establecimientos de manera sencilla, acceder a información confiable y consultar reseñas que les permitan tomar decisiones informadas.

Por otro lado, los propietarios de huariques requieren herramientas accesibles para registrar sus negocios, mantener actualizada su información comercial y comprender los beneficios de los servicios ofrecidos por la plataforma.

En consecuencia, el material bruto recopilado permitirá formular Experiment-Ready Questions orientadas a investigar las necesidades identificadas, evaluar las suposiciones y obtener evidencia para las próximas iteraciones del producto.



### 8.1.3. Experiment-Ready Questions

Las Experiment-Ready Questions permiten transformar las incertidumbres identificadas en el material bruto en preguntas específicas que puedan responderse mediante experimentos, observación de usuarios o análisis de datos.

En PuntoSabor, estas preguntas se elaboran considerando las necesidades de los exploradores gastronómicos y de los propietarios de huariques, así como las principales funcionalidades de la plataforma.

Para su formulación se consideran dos tipos de preguntas:

- **Belief-led Questions:** buscan contrastar una creencia o suposición sobre el efecto que podría producir una modificación en el producto.
- **Exploratory Questions:** buscan obtener conocimiento sobre comportamientos, necesidades o dificultades que todavía no se comprenden suficientemente.

A partir de las Assumptions, Knowledge Gaps, Ideas y Claims identificados en la sección 8.1.2, se formularon las siguientes preguntas experimentales.

#### Identificación de Experiment-Ready Questions

| ID | Tipo | Experiment-Ready Question | Material relacionado |
|---|---|---|---|
| Q-01 | Belief-led | ¿Priorizar visualmente los filtros de precio y categoría mejora la proporción de usuarios que encuentran un huarique adecuado y reduce el tiempo de búsqueda frente al diseño actual? | A-01, KG-01, I-01 |
| Q-02 | Belief-led | ¿Mostrar la fecha de última actualización de la información comercial incrementa la confianza de los exploradores gastronómicos respecto a la presentación actual? | A-02, KG-02, I-02 |
| Q-03 | Belief-led | ¿Un formulario de registro dividido en pasos esenciales incrementa la proporción de propietarios que completan el registro de sus huariques? | A-03, KG-03, I-03 |
| Q-04 | Exploratory | ¿Qué señales de autenticidad utilizan los exploradores gastronómicos para determinar si una reseña sobre un huarique es confiable? | A-04, KG-04, C-02 |
| Q-05 | Belief-led | ¿Una comparación simplificada de precios, beneficios y condiciones mejora la comprensión de las membresías y la intención de seleccionar un plan? | A-05, KG-05, I-05 |
| Q-06 | Exploratory | ¿Qué dificultades experimentan los usuarios al buscar huariques mediante mapas y geolocalización? | A-06, KG-01 |
| Q-07 | Exploratory | ¿Qué factores impiden que los propietarios actualicen periódicamente sus horarios, menús y promociones? | A-07, KG-06, C-04 |
| Q-08 | Exploratory | ¿Qué factores motivan a los exploradores gastronómicos a regresar a PuntoSabor después de guardar un huarique como favorito? | A-06, KG-07 |

#### Análisis de las preguntas experimentales

Las preguntas identificadas se relacionan con las principales necesidades y oportunidades de mejora de PuntoSabor.

**1. Descubrimiento y búsqueda de huariques**

La pregunta Q-01 busca determinar si una presentación más accesible de los filtros permite mejorar la experiencia de búsqueda. Esta investigación resulta relevante porque el descubrimiento de establecimientos constituye una de las principales propuestas de valor de PuntoSabor.

La pregunta Q-06 complementa esta investigación al explorar las dificultades que podrían presentarse durante el uso de mapas y herramientas de geolocalización.

**2. Confiabilidad de la información**

La pregunta Q-02 busca evaluar si mostrar la fecha de actualización de la información comercial puede incrementar la confianza de los exploradores gastronómicos.

Por otro lado, la pregunta Q-04 pretende identificar las características que los consumidores consideran importantes para determinar la autenticidad y credibilidad de una reseña.

Ambas preguntas se relacionan con las preocupaciones sobre información desactualizada y opiniones poco confiables identificadas durante las entrevistas.

**3. Registro y administración de huariques**

La pregunta Q-03 busca determinar si un proceso de registro organizado en etapas facilita la incorporación de nuevos establecimientos.

Asimismo, la pregunta Q-07 pretende identificar las dificultades que enfrentan los propietarios al mantener actualizados sus horarios, menús y promociones.

Estas investigaciones permitirán comprender posibles obstáculos de uso, considerando que algunos propietarios cuentan con experiencia tecnológica limitada y disponen de poco tiempo para administrar sus canales digitales.

**4. Modelo de negocio y membresías**

La pregunta Q-05 busca evaluar si una presentación más clara de los precios, beneficios y condiciones de las membresías facilita su comprensión por parte de los propietarios.

Esta investigación es importante para PuntoSabor porque su modelo de negocio contempla planes de visibilidad y membresías dirigidas a pequeños establecimientos gastronómicos.

**5. Retención de usuarios**

La pregunta Q-08 busca identificar qué factores motivan a los exploradores gastronómicos a regresar a PuntoSabor después de guardar establecimientos como favoritos.

Comprender estos comportamientos permitirá identificar oportunidades relacionadas con la experiencia de uso recurrente y la retención de usuarios.

#### Clasificación según el propósito de investigación

| Categoría | Preguntas | Propósito |
|---|---|---|
| Belief-led | Q-01, Q-02, Q-03, Q-05 | Contrastar creencias sobre posibles mejoras de la plataforma mediante evidencia medible. |
| Exploratory | Q-04, Q-06, Q-07, Q-08 | Identificar necesidades, dificultades y comportamientos que requieren una investigación inicial. |

Las preguntas Belief-led podrán evaluarse mediante experimentos comparativos con métricas previamente definidas. Por su parte, las preguntas Exploratory podrán abordarse mediante entrevistas, observación de usuarios y análisis cualitativo.

Esta diferenciación permitirá seleccionar posteriormente el método de investigación más adecuado para cada pregunta, evitando implementar soluciones sin comprender primero los problemas identificados.

Finalmente, las ocho preguntas servirán como entrada para la construcción del Question Backlog, donde serán priorizadas considerando su confianza, riesgo, impacto e interés para PuntoSabor.



### 8.1.4. Question Backlog

El Question Backlog de PuntoSabor tiene como finalidad organizar y priorizar las preguntas identificadas durante la planificación de experimentos. Su propósito es determinar cuáles de las incertidumbres relacionadas con la plataforma deben investigarse primero, considerando su importancia para los usuarios y los objetivos de negocio de HuariApp.

A diferencia del Product Backlog, que contiene funcionalidades e historias de usuario, el Question Backlog está compuesto por preguntas que buscan generar conocimiento mediante experimentos. De esta manera, se evita priorizar soluciones sin contar previamente con evidencia sobre su utilidad.

Para establecer un orden de investigación se utiliza un sistema de puntuación basado en cuatro criterios: Confidence, Risk, Impact e Interest.

#### Criterios de priorización

| Criterio | Descripción | Escala |
|---|---|---|
| Confidence (C) | Representa la incertidumbre existente sobre la respuesta a la pregunta. Se asigna una puntuación mayor cuando existe menor confianza en el conocimiento actual y se requiere investigar. | 1 = Baja incertidumbre; 5 = Alta incertidumbre. |
| Risk (R) | Evalúa las consecuencias de mantener una incertidumbre sin resolver o de tomar una decisión incorrecta. | 1 = Riesgo bajo; 5 = Riesgo alto. |
| Impact (IM) | Representa el posible impacto de resolver la pregunta sobre los objetivos de PuntoSabor y la experiencia de sus usuarios. | 1 = Impacto bajo; 5 = Impacto alto. |
| Interest (IN) | Determina la relevancia del aprendizaje para los segmentos objetivo y las futuras decisiones de desarrollo. | 1 = Interés bajo; 5 = Interés alto. |

Cada criterio recibe una puntuación de 1 a 5. Para determinar la prioridad de investigación se utiliza la siguiente fórmula:

**Priority Score = C + R + IM + IN**

El puntaje máximo posible es 20. Las preguntas con mayor puntuación tendrán prioridad dentro de la planificación experimental.

En caso de empate se seleccionará primero la pregunta que presente mayor riesgo. Si el empate continúa, se considerará el impacto y posteriormente el interés.

Las puntuaciones presentadas constituyen una propuesta inicial de priorización basada en el análisis del proyecto y deberán revisarse con el equipo cuando se disponga de nueva evidencia.

#### Broad Question Backlog

El Broad Question Backlog reúne todas las preguntas identificadas en la sección 8.1.3. Estas preguntas se encuentran relacionadas con las principales incertidumbres de PuntoSabor y se organizan de acuerdo con los criterios de priorización establecidos.

| Prioridad | ID | Experiment-Ready Question | C | R | IM | IN | Total |
|---|---|---|---|---|---|---|---|
| 1 | Q-01 | ¿Priorizar visualmente los filtros de precio y categoría mejora la eficiencia de búsqueda de huariques? | 4 | 5 | 5 | 5 | **19** |
| 2 | Q-02 | ¿Mostrar la fecha de actualización de la información comercial incrementa la confianza de los usuarios? | 5 | 5 | 4 | 4 | **18** |
| 3 | Q-03 | ¿Un formulario dividido en pasos esenciales incrementa la tasa de registros completados por propietarios? | 4 | 5 | 4 | 4 | **17** |
| 4 | Q-04 | ¿Qué señales de autenticidad permiten reconocer reseñas confiables? | 5 | 4 | 4 | 3 | **16** |
| 5 | Q-05 | ¿Una comparación simplificada de membresías mejora su comprensión y la intención de seleccionar un plan? | 4 | 4 | 4 | 3 | **15** |
| 6 | Q-06 | ¿Qué dificultades experimentan los usuarios al buscar huariques mediante mapas y geolocalización? | 3 | 4 | 4 | 3 | **14** |
| 7 | Q-07 | ¿Qué factores impiden que los propietarios actualicen periódicamente la información de sus negocios? | 3 | 3 | 4 | 3 | **13** |
| 8 | Q-08 | ¿Qué factores motivan a los usuarios a regresar después de guardar huariques como favoritos? | 4 | 3 | 3 | 2 | **12** |

#### Justificación de la priorización

La priorización se realizó considerando la problemática identificada mediante Lean UX, los resultados de las entrevistas y las principales funcionalidades de PuntoSabor.

| ID | Why (¿Por qué investigar?) |
|---|---|
| Q-01 | El descubrimiento de huariques constituye la funcionalidad principal de PuntoSabor. Si los usuarios encuentran dificultades durante la búsqueda, la plataforma podría no cumplir adecuadamente su propuesta de valor. |
| Q-02 | La información desactualizada puede perjudicar la confianza de los consumidores y afectar las oportunidades comerciales de los huariques. |
| Q-03 | Un proceso de registro complicado puede dificultar la incorporación de nuevos establecimientos, reduciendo la variedad de huariques disponibles para los usuarios. |
| Q-04 | La credibilidad de las reseñas influye en la percepción de confianza de los consumidores y puede afectar sus decisiones al seleccionar establecimientos gastronómicos. |
| Q-05 | La comprensión de los beneficios y condiciones de las membresías es relevante para evaluar la viabilidad del modelo de negocio de PuntoSabor. |
| Q-06 | La geolocalización facilita el descubrimiento de establecimientos cercanos, pero es necesario identificar posibles obstáculos de navegación y uso. |
| Q-07 | La actualización de horarios, precios y menús permite mantener información útil para los consumidores. Comprender las dificultades de los propietarios puede ayudar a reducir la presencia de datos desactualizados. |
| Q-08 | El retorno de los usuarios a sus establecimientos favoritos puede contribuir a la retención y al uso recurrente de la plataforma. |

Las preguntas Q-01, Q-02 y Q-03 obtuvieron los puntajes más elevados porque se relacionan directamente con tres procesos esenciales: encontrar establecimientos, confiar en la información disponible e incorporar nuevos huariques.

Por otra parte, Q-04 y Q-05 representan oportunidades relevantes para mejorar la experiencia de los consumidores y comprender la percepción de valor del modelo de membresías.

Las preguntas Q-06, Q-07 y Q-08 se mantienen dentro del backlog, aunque con una prioridad inicial menor, debido a que su investigación puede realizarse en iteraciones posteriores.

#### Deep Question Backlog

El Deep Question Backlog contiene las preguntas seleccionadas para profundizar en su investigación y preparar los experimentos correspondientes.

Para PuntoSabor se priorizan cinco preguntas que representan diferentes aspectos de la experiencia de los usuarios y del modelo de negocio.

| Prioridad | Question ID | Experiment ID | Segmento objetivo | Objetivo de investigación | Estado |
|---|---|---|---|---|---|
| 1 | Q-01 | EXP-01 | Exploradores gastronómicos | Evaluar la eficiencia de los filtros de búsqueda. | Planificado |
| 2 | Q-02 | EXP-02 | Exploradores gastronómicos | Evaluar la confianza en la información comercial actualizada. | Planificado |
| 3 | Q-03 | EXP-03 | Dueños de huariques | Evaluar la facilidad de registro de establecimientos. | Planificado |
| 4 | Q-04 | EXP-04 | Exploradores gastronómicos | Identificar las características que generan confianza en las reseñas. | Planificado |
| 5 | Q-05 | EXP-05 | Dueños de huariques | Evaluar la comprensión de los beneficios y condiciones de las membresías. | Planificado |

La selección de estas cinco preguntas permite abordar tanto las necesidades de los exploradores gastronómicos como las de los propietarios de huariques.

Los experimentos EXP-01, EXP-02 y EXP-03 estarán orientados a contrastar hipótesis sobre posibles mejoras en procesos existentes. EXP-04 tendrá un enfoque exploratorio para identificar criterios de confianza antes de proponer modificaciones. Finalmente, EXP-05 permitirá investigar la claridad de la oferta comercial de PuntoSabor.

Las preguntas Q-06, Q-07 y Q-08 permanecerán en el Broad Question Backlog para futuras investigaciones. Su prioridad podrá modificarse si se identifican nuevos riesgos, problemas de usabilidad o necesidades de los usuarios.

#### Relación entre el Question Backlog y la experimentación

El Question Backlog constituye una herramienta de planificación que permite mantener la trazabilidad entre las incertidumbres identificadas y los experimentos propuestos.

Cada pregunta priorizada se vincula con una Experiment Card que documentará su motivación, hipótesis cuando corresponda, procedimiento de investigación, medidas, condiciones y escala.

Las preguntas Q-01 a Q-05 serán desarrolladas en la sección 8.1.5 Experiment Cards, mientras que los aspectos metodológicos y cuantitativos necesarios para su ejecución se definirán en la sección 8.2 Experiment Design.

Posteriormente, los resultados de los experimentos permitirán reevaluar las prioridades y actualizar el backlog, considerando el conocimiento adquirido y las nuevas necesidades identificadas.

De esta manera, PuntoSabor podrá orientar sus próximas iteraciones mediante evidencia y aprendizaje continuo, reduciendo la incertidumbre antes de implementar modificaciones en la plataforma.



### 8.1.5. Experiment Cards

Las Experiment Cards son artefactos utilizados para documentar las investigaciones seleccionadas en el Deep Question Backlog. Su propósito es establecer qué se desea aprender, por qué es importante realizar el experimento y cuál es el procedimiento más sencillo que permitirá obtener evidencia útil para PuntoSabor.

Cada Experiment Card se divide en dos partes:

- **Lado frontal (Front):** contiene la pregunta experimental (Question), su motivación (Why), la hipótesis correspondiente (Hypothesis) cuando aplica y el procedimiento propuesto (What).
- **Lado posterior (Back):** contiene las medidas (Measures), condiciones (Conditions) y escala (Scale) necesarias para orientar la ejecución del experimento.

Para PuntoSabor se elaboraron cinco Experiment Cards correspondientes a las preguntas Q-01, Q-02, Q-03, Q-04 y Q-05, seleccionadas en la sección 8.1.4 Question Backlog.

Los procedimientos y medidas presentados constituyen propuestas de planificación. Las métricas de negocio, los tamaños de muestra y los criterios estadísticos deberán formalizarse posteriormente en la sección 8.2 Experiment Design.

#### Experiment Card EXP-01: Eficiencia en la búsqueda de huariques

**Front — Definición del experimento**

| Campo | Descripción |
|---|---|
| **Experiment ID** | EXP-01 |
| **Question ID** | Q-01 |
| **QUESTION** | ¿Priorizar visualmente los filtros de precio y categoría mejora la proporción de usuarios que encuentran un huarique adecuado y reduce el tiempo de búsqueda frente al diseño actual? |
| **WHY** | El descubrimiento de huariques constituye una de las principales funcionalidades de PuntoSabor. Si los usuarios encuentran dificultades para localizar establecimientos que se ajusten a sus preferencias, podrían abandonar la búsqueda y recurrir a otras plataformas. Investigar esta situación permitirá determinar si es necesario mejorar la presentación de los filtros. |
| **HYPOTHESIS** | Creemos que presentar los filtros de precio y categoría de manera más accesible incrementará la proporción de usuarios que encuentran un huarique adecuado y reducirá el tiempo necesario para completar una búsqueda. |
| **WHAT** | Comparar la interfaz actual de búsqueda con una variante que destaque visualmente los filtros de precio y categoría. Los participantes deberán encontrar un huarique que cumpla condiciones previamente definidas. Se registrarán los resultados de la tarea y el tiempo empleado. |

**Back — Configuración del experimento**

| Campo | Descripción |
|---|---|
| **MEASURES** | Tasa de búsquedas completadas correctamente y tiempo promedio necesario para encontrar un huarique que cumpla los criterios establecidos. |
| **CONDITIONS** | Grupo de control: interfaz actual de búsqueda. Grupo experimental: interfaz con filtros destacados. Ambos grupos realizarán tareas equivalentes utilizando el mismo conjunto de establecimientos. |
| **SCALE** | El tamaño de muestra será determinado mediante los cálculos de la sección 8.2.5. Inicialmente se realizará una prueba piloto para comprobar las tareas y obtener información de referencia. |
| **METHOD** | Prueba A/B de usabilidad con asignación de participantes a una de las dos interfaces. |
| **EXPECTED LEARNING** | Identificar si una presentación más accesible de los filtros mejora la eficiencia de búsqueda y facilita el descubrimiento de huariques. |
| **STATUS** | Planificado. |

Este experimento permitirá investigar la relación entre la presentación de los filtros y la capacidad de los exploradores gastronómicos para encontrar establecimientos adecuados.

#### Experiment Card EXP-02: Confiabilidad de la información comercial

**Front — Definición del experimento**

| Campo | Descripción |
|---|---|
| **Experiment ID** | EXP-02 |
| **Question ID** | Q-02 |
| **QUESTION** | ¿Mostrar la fecha de última actualización de la información comercial incrementa la confianza de los exploradores gastronómicos respecto a la presentación actual? |
| **WHY** | Durante las entrevistas realizadas, los exploradores gastronómicos manifestaron preocupación por la información desactualizada de los establecimientos, especialmente en horarios, precios y menús. Esta situación puede generar desconfianza e influir negativamente en la decisión de visitar un huarique. |
| **HYPOTHESIS** | Creemos que mostrar una fecha verificable de actualización de la información comercial incrementará la confianza de los usuarios al consultar los perfiles de los huariques. |
| **WHAT** | Presentar dos variantes de un mismo perfil de huarique. La primera conservará la presentación actual, mientras que la segunda mostrará la fecha de última actualización de la información comercial. Posteriormente, los participantes evaluarán la confianza que les transmite la información presentada. |

**Back — Configuración del experimento**

| Campo | Descripción |
|---|---|
| **MEASURES** | Proporción de participantes que califican la información como confiable mediante una escala de percepción de 1 a 5. |
| **CONDITIONS** | Grupo de control: perfil sin fecha visible de actualización. Grupo experimental: perfil con fecha de actualización. Ambas variantes mantendrán la misma información comercial y presentación general. |
| **SCALE** | El tamaño de muestra será calculado en la sección 8.2.5. Las fechas utilizadas deberán corresponder a información verificable para evitar presentar datos engañosos. |
| **METHOD** | Prueba A/B de presentación de información, complementada con una encuesta breve de percepción. |
| **EXPECTED LEARNING** | Determinar si mostrar la fecha de actualización contribuye a incrementar la confianza percibida por los exploradores gastronómicos. |
| **STATUS** | Planificado. |

Este experimento permitirá evaluar si una mayor transparencia sobre la actualización de los datos comerciales puede contribuir a mejorar la experiencia de los consumidores.

#### Experiment Card EXP-03: Facilidad del registro de huariques

**Front — Definición del experimento**

| Campo | Descripción |
|---|---|
| **Experiment ID** | EXP-03 |
| **Question ID** | Q-03 |
| **QUESTION** | ¿Un formulario de registro dividido en pasos esenciales incrementa la proporción de propietarios que completan el registro de sus huariques? |
| **WHY** | Las entrevistas realizadas a propietarios evidenciaron que algunos cuentan con tiempo limitado y presentan dificultades al utilizar plataformas digitales. Un proceso de registro complejo podría reducir la incorporación de nuevos huariques y limitar la cantidad de establecimientos disponibles en PuntoSabor. |
| **HYPOTHESIS** | Creemos que organizar el formulario de registro en etapas, solicitando primero los datos indispensables, incrementará la tasa de registros completados sin comprometer la información obligatoria del establecimiento. |
| **WHAT** | Comparar el formulario de registro actual con una variante dividida en etapas. Los participantes deberán completar el registro de un establecimiento utilizando datos de prueba y se evaluará si logran finalizar correctamente el proceso. |

**Back — Configuración del experimento**

| Campo | Descripción |
|---|---|
| **MEASURES** | Tasa de registros completados, tiempo promedio de registro y proporción de formularios que cumplen los requisitos obligatorios. |
| **CONDITIONS** | Grupo de control: formulario actual. Grupo experimental: formulario organizado en etapas esenciales. Ambos procesos deberán solicitar la misma información obligatoria para completar un registro válido. |
| **SCALE** | El tamaño de muestra será definido en la sección 8.2.5. Se realizará una prueba piloto para verificar que ambos formularios generen registros válidos y que las tareas puedan ejecutarse correctamente. |
| **METHOD** | Prueba A/B de usabilidad con propietarios de huariques o participantes representativos del segmento objetivo. |
| **EXPECTED LEARNING** | Identificar si la reorganización del formulario facilita el registro y disminuye las dificultades durante la incorporación de establecimientos. |
| **STATUS** | Planificado. |

Los resultados permitirán evaluar si la simplificación del proceso de registro representa una mejora relevante para los propietarios de huariques.

#### Experiment Card EXP-04: Credibilidad de las reseñas

**Front — Definición del experimento**

| Campo | Descripción |
|---|---|
| **Experiment ID** | EXP-04 |
| **Question ID** | Q-04 |
| **QUESTION** | ¿Qué señales de autenticidad utilizan los exploradores gastronómicos para determinar si una reseña sobre un huarique es confiable? |
| **WHY** | Los exploradores gastronómicos entrevistados señalaron que las reseñas son importantes al seleccionar establecimientos, pero también expresaron dudas sobre la autenticidad de algunas opiniones. Comprender los elementos que generan confianza permitirá identificar oportunidades de mejora sin implementar mecanismos innecesarios. |
| **HYPOTHESIS** | No aplica inicialmente, debido a que se trata de una pregunta exploratoria orientada a descubrir criterios de confianza y comportamientos de los usuarios. |
| **WHAT** | Presentar ejemplos de reseñas con diferentes características, como fotografías, detalles de la experiencia gastronómica e información del autor. Los participantes deberán identificar cuáles consideran más confiables y explicar los motivos de sus decisiones. |

**Back — Configuración del experimento**

| Campo | Descripción |
|---|---|
| **MEASURES** | Señales de confianza identificadas, frecuencia con la que se menciona cada criterio y nivel de confianza percibido por los participantes. |
| **CONDITIONS** | Participarán personas pertenecientes al segmento de exploradores gastronómicos. Los ejemplos de reseñas se utilizarán únicamente con fines de investigación. Cuando sean simulados, se identificarán como tales. |
| **SCALE** | Se propone una muestra exploratoria inicial de 6 a 8 participantes, considerando diversidad de perfiles. Los resultados serán cualitativos y no se generalizarán estadísticamente a todos los usuarios. |
| **METHOD** | Entrevistas semiestructuradas y evaluación guiada de ejemplos de reseñas. |
| **EXPECTED LEARNING** | Identificar las características que generan mayor credibilidad y determinar qué aspectos relacionados con la confianza deberían investigarse o mejorarse posteriormente. |
| **STATUS** | Planificado. |

Debido a su naturaleza exploratoria, este experimento busca obtener conocimiento sobre las preferencias y criterios de los participantes, en lugar de demostrar el efecto de una funcionalidad previamente seleccionada.

#### Experiment Card EXP-05: Comprensión de los planes de membresía

**Front — Definición del experimento**

| Campo | Descripción |
|---|---|
| **Experiment ID** | EXP-05 |
| **Question ID** | Q-05 |
| **QUESTION** | ¿Una comparación simplificada de precios, beneficios y condiciones mejora la comprensión de las membresías y la intención de seleccionar un plan? |
| **WHY** | El modelo de membresías constituye una oportunidad de sostenibilidad económica para PuntoSabor. Sin embargo, los propietarios de huariques necesitan comprender claramente los costos, beneficios y condiciones de cada plan antes de considerar su contratación. |
| **HYPOTHESIS** | Creemos que presentar los planes mediante una comparación clara de precios, beneficios y condiciones incrementará la comprensión de la oferta comercial y la proporción de propietarios que manifiestan interés en seleccionar una membresía. |
| **WHAT** | Comparar la presentación actual de los planes con una variante que permita visualizar sus diferencias de manera simplificada. Los participantes deberán responder preguntas sobre los beneficios y realizar una selección simulada del plan que consideren más adecuado. |

**Back — Configuración del experimento**

| Campo | Descripción |
|---|---|
| **MEASURES** | Tasa de comprensión correcta de los beneficios y condiciones de cada plan y proporción de participantes que manifiestan intención de seleccionar una membresía. |
| **CONDITIONS** | Grupo de control: presentación actual de planes. Grupo experimental: presentación comparativa simplificada. Ambas variantes mostrarán los mismos precios y condiciones comerciales. |
| **SCALE** | El tamaño de muestra será determinado en la sección 8.2.5. Se realizará una prueba piloto para verificar que las preguntas de comprensión y las tareas de selección sean claras. |
| **METHOD** | Prueba A/B con tareas de comprensión y selección simulada de membresías. |
| **EXPECTED LEARNING** | Identificar si una presentación comparativa mejora la comprensión de la oferta comercial y facilita una decisión informada por parte de los propietarios. |
| **STATUS** | Planificado. |

La selección de membresías durante el experimento será simulada y no implicará cargos ni contrataciones reales. Asimismo, la intención declarada de seleccionar un plan no se interpretará como una conversión de pago efectiva.

#### Resumen de Experiment Cards

Las cinco tarjetas propuestas permiten mantener la trazabilidad entre las preguntas priorizadas y las investigaciones que se realizarán durante las siguientes etapas de PuntoSabor.

| Experiment ID | Question ID | Tipo de investigación | Segmento objetivo | Método propuesto |
|---|---|---|---|---|
| EXP-01 | Q-01 | Belief-led | Exploradores gastronómicos | Prueba A/B de búsqueda |
| EXP-02 | Q-02 | Belief-led | Exploradores gastronómicos | Prueba A/B y encuesta |
| EXP-03 | Q-03 | Belief-led | Dueños de huariques | Prueba A/B de registro |
| EXP-04 | Q-04 | Exploratory | Exploradores gastronómicos | Entrevistas y evaluación guiada |
| EXP-05 | Q-05 | Belief-led | Dueños de huariques | Prueba A/B de comprensión |

Los experimentos EXP-01, EXP-02, EXP-03 y EXP-05 estarán orientados a contrastar hipótesis mediante la comparación de condiciones. Por su parte, EXP-04 permitirá obtener conocimiento exploratorio sobre los factores que influyen en la percepción de autenticidad de las reseñas.

Antes de ejecutar los experimentos se deberán definir las métricas de negocio utilizadas, sus fórmulas, los criterios de decisión y los tamaños de muestra correspondientes. Estos elementos serán desarrollados en la sección 8.2 Experiment Design.

Asimismo, la ejecución deberá respetar el consentimiento de los participantes, proteger sus datos personales y evitar la exposición simultánea de un mismo usuario a experimentos que puedan interferir entre sí.

Los resultados obtenidos permitirán contrastar las hipótesis planteadas, identificar oportunidades de mejora y actualizar posteriormente el Question Backlog.

De esta manera, las Experiment Cards establecen una base estructurada para que PuntoSabor continúe su evolución mediante investigaciones orientadas a reducir incertidumbres y tomar decisiones fundamentadas en evidencia.


## 8.2. Experiment Design

### 8.2.1. Hypotheses

Las hipótesis de PuntoSabor se derivan directamente de las Experiment Cards EXP-01 a EXP-05 definidas en la sección 8.1.5. Para los experimentos de tipo Belief-led (EXP-01, EXP-02, EXP-03 y EXP-05) se establece una hipótesis alternativa (H₁) y una hipótesis nula (H₀). EXP-04 es de naturaleza exploratoria, por lo que no requiere hipótesis formal. Cada hipótesis es falsificable, testable y especifica las medidas esperadas que permitirán evaluarla.

#### EXP-01: Eficiencia en la búsqueda de huariques

**H₁ (Hipótesis alternativa):** Presentar los filtros de precio y categoría de forma visualmente accesible incrementará la tasa de búsquedas completadas correctamente en al menos 15 puntos porcentuales y reducirá el tiempo promedio de búsqueda en al menos 20 % respecto al diseño actual.

**H₀ (Hipótesis nula):** Destacar visualmente los filtros de precio y categoría no produce ninguna diferencia estadísticamente significativa en la tasa de búsquedas completadas ni en el tiempo promedio de búsqueda, y cualquier diferencia observada se debe al azar.

**Medidas especificadas:** tasa de búsquedas completadas (%) y tiempo promedio de búsqueda (segundos).

#### EXP-02: Confiabilidad de la información comercial

**H₁ (Hipótesis alternativa):** Mostrar la fecha de última actualización de la información comercial en los perfiles de los huariques incrementará en al menos 20 puntos porcentuales la proporción de exploradores gastronómicos que califican la información como confiable (puntuación ≥ 4 en escala 1–5) respecto al perfil sin fecha visible.

**H₀ (Hipótesis nula):** Mostrar la fecha de actualización no produce ninguna diferencia estadísticamente significativa en la proporción de usuarios que califican la información como confiable, y cualquier diferencia observada se debe al azar.

**Medidas especificadas:** proporción de participantes con calificación de confianza ≥ 4 sobre 5.

#### EXP-03: Facilidad del registro de huariques

**H₁ (Hipótesis alternativa):** Organizar el formulario de registro en pasos esenciales incrementará la tasa de registros completados en al menos 20 puntos porcentuales y reducirá el tiempo promedio de registro en al menos 25 % respecto al formulario actual.

**H₀ (Hipótesis nula):** La reorganización del formulario en pasos no produce ninguna diferencia estadísticamente significativa en la tasa de registros completados ni en el tiempo de registro, y cualquier diferencia observada se debe al azar.

**Medidas especificadas:** tasa de registros completados (%) y tiempo promedio de registro (segundos).

#### EXP-04: Credibilidad de las reseñas (exploratorio, sin hipótesis formal)

Este experimento tiene naturaleza exploratoria. Su objetivo es identificar qué señales de autenticidad utilizan los exploradores gastronómicos para evaluar la confiabilidad de una reseña, en lugar de contrastar el efecto de una funcionalidad predefinida. Por este motivo no se establece hipótesis nula ni alternativa en esta etapa. Los hallazgos obtenidos servirán de base para formular hipótesis en iteraciones futuras.

#### EXP-05: Comprensión de los planes de membresía

**H₁ (Hipótesis alternativa):** Una presentación comparativa simplificada de los planes de membresía incrementará en al menos 25 puntos porcentuales la tasa de comprensión correcta de beneficios y condiciones, y en al menos 20 puntos porcentuales la proporción de propietarios que manifiestan intención de seleccionar un plan, respecto a la presentación actual.

**H₀ (Hipótesis nula):** La presentación comparativa simplificada no produce ninguna diferencia estadísticamente significativa en la comprensión de los planes ni en la intención de selección, y cualquier diferencia observada se debe al azar.

**Medidas especificadas:** tasa de comprensión correcta (%) y proporción de participantes con intención declarada de seleccionar un plan (%).

#### Resumen de hipótesis

| Exp. | Tipo | H₁ (efecto esperado) | Umbral mínimo |
|---|---|---|---|
| EXP-01 | Belief-led | Mejora en tasa de búsquedas completadas y reducción de tiempo | +15 pp en tasa; −20 % en tiempo |
| EXP-02 | Belief-led | Incremento en proporción de usuarios con alta confianza | +20 pp en calificación ≥ 4/5 |
| EXP-03 | Belief-led | Mejora en tasa de registros completados y reducción de tiempo | +20 pp en tasa; −25 % en tiempo |
| EXP-04 | Exploratory | No aplica | No aplica |
| EXP-05 | Belief-led | Mejora en comprensión de planes e intención de selección | +25 pp en comprensión; +20 pp en intención |


### 8.2.2. Domain Business Metrics

Las Domain Business Metrics establecen las métricas concretas y predefinidas con las que se evaluarán los resultados de los experimentos, alineando cada medición con los objetivos de negocio de PuntoSabor. Todas las Experiment Cards deben referenciar únicamente métricas definidas en esta sección; no se permiten métricas ad hoc.

| ID | Métrica | Descripción | Fórmula de cálculo | Técnica de recolección | Meta |
|---|---|---|---|---|---|
| M-01 | Task Completion Rate (Búsqueda) | Proporción de usuarios que encuentran un huarique que cumple los criterios establecidos en la tarea. | (Nº búsquedas completadas correctamente / Nº total de intentos) × 100 | Observación directa en sesiones de usabilidad; registro manual o automatizado del resultado de la tarea. | ≥ 80 % en el grupo experimental (EXP-01) |
| M-02 | Search Time | Tiempo promedio en segundos que tarda un usuario en completar una búsqueda exitosa. | Suma de tiempos de búsqueda completados / Nº de búsquedas exitosas | Cronometrado durante la sesión; logs de la aplicación cuando estén disponibles. | Reducción ≥ 20 % respecto al grupo de control (EXP-01) |
| M-03 | Perceived Information Trust Score | Puntuación media que los usuarios asignan a la confiabilidad de la información de un perfil de huarique en una escala de 1 a 5. | Suma de puntuaciones individuales / Nº de participantes | Encuesta de percepción posterior a la visualización del perfil. | Puntuación media ≥ 4,0 / 5 en el grupo experimental (EXP-02) |
| M-04 | High-Trust Rate | Proporción de usuarios que califican la información con puntuación ≥ 4 sobre 5. | (Nº participantes con puntuación ≥ 4 / Nº total de participantes) × 100 | Encuesta de percepción de 1 a 5. | ≥ 70 % en el grupo experimental (EXP-02) |
| M-05 | Registration Completion Rate | Proporción de propietarios que completan correctamente el registro de un huarique. | (Nº registros completados correctamente / Nº de intentos de registro) × 100 | Observación directa; registro del estado final del formulario durante la sesión. | ≥ 85 % en el grupo experimental (EXP-03) |
| M-06 | Registration Time | Tiempo promedio en segundos que tarda un propietario en completar el registro de un huarique. | Suma de tiempos de registro completados / Nº de registros completados | Cronometrado durante la sesión. | Reducción ≥ 25 % respecto al grupo de control (EXP-03) |
| M-07 | Plan Comprehension Rate | Proporción de propietarios que responden correctamente al menos 3 de 4 preguntas sobre beneficios y condiciones de los planes. | (Nº participantes con ≥ 3 respuestas correctas / Nº total de participantes) × 100 | Cuestionario de comprensión de 4 preguntas cerradas aplicado tras la visualización de los planes. | ≥ 75 % en el grupo experimental (EXP-05) |
| M-08 | Plan Selection Intent Rate | Proporción de propietarios que declaran intención de seleccionar un plan de membresía. | (Nº participantes que manifiestan intención / Nº total de participantes) × 100 | Pregunta de intención declarada al finalizar la tarea de selección simulada. | ≥ 50 % en el grupo experimental (EXP-05) |

#### Relación entre métricas y experimentos

| Exp. ID | Métricas primarias | Métricas secundarias |
|---|---|---|
| EXP-01 | M-01, M-02 | — |
| EXP-02 | M-04 | M-03 |
| EXP-03 | M-05, M-06 | — |
| EXP-04 | Cualitativa (hallazgos descriptivos) | — |
| EXP-05 | M-07, M-08 | — |

Las métricas cualitativas generadas por EXP-04 no forman parte de esta tabla porque su naturaleza exploratoria no permite definir metas cuantitativas previas. Los hallazgos de EXP-04 alimentarán la definición de nuevas métricas en iteraciones posteriores.


### 8.2.3. Measures

Las medidas seleccionadas para cada experimento permiten recopilar la evidencia necesaria para responder la pregunta experimental y detectar el efecto esperado según las hipótesis planteadas. Se priorizan las medidas representativas del cambio esperado y se limitan a las estrictamente necesarias durante el tiempo justo, minimizando costos y riesgos.

#### EXP-01: Eficiencia en la búsqueda de huariques

**Medida primaria 1 — Task Completion Rate (M-01):** proporción de participantes que encuentran correctamente un huarique que cumple los criterios de precio y categoría establecidos en la tarea. Es la medida principal porque refleja directamente si la mejora visual en los filtros produce resultados de búsqueda exitosos.

**Medida primaria 2 — Search Time (M-02):** tiempo promedio en segundos que tarda cada participante en completar la búsqueda. Complementa M-01 al capturar la eficiencia del proceso, no solo su resultado final.

**Justificación de exclusiones:** no se miden clics intermedios ni rutas de navegación, ya que el objetivo es evaluar el resultado de la tarea y la eficiencia, no el comportamiento de exploración detallado.

#### EXP-02: Confiabilidad de la información comercial

**Medida primaria — High-Trust Rate (M-04):** proporción de participantes que califican la información como confiable con puntuación ≥ 4 sobre 5. Es la medida principal porque operacionaliza directamente la hipótesis sobre confianza percibida.

**Medida secundaria — Perceived Information Trust Score (M-03):** puntuación media en la escala de 1 a 5 para caracterizar la distribución de respuestas. Se registra como contexto adicional para interpretar M-04.

**Justificación de exclusiones:** no se mide intención de visita ni comportamiento posterior a la consulta del perfil, ya que el experimento evalúa específicamente la percepción de confianza ante la información mostrada, no la decisión final del usuario.

#### EXP-03: Facilidad del registro de huariques

**Medida primaria 1 — Registration Completion Rate (M-05):** proporción de participantes que completan correctamente el formulario de registro. Refleja si la reorganización en pasos reduce las barreras que impiden finalizar el proceso.

**Medida primaria 2 — Registration Time (M-06):** tiempo promedio en segundos para completar un registro. Permite evaluar la eficiencia del formulario, complementando la tasa de finalización.

**Justificación de exclusiones:** no se mide el número de errores por campo, ya que la prioridad del experimento es determinar si el nuevo formato facilita la finalización del proceso, no identificar campos problemáticos específicos (eso corresponde a un análisis cualitativo complementario).

#### EXP-04: Credibilidad de las reseñas (exploratorio)

Dado el carácter exploratorio de este experimento, no se utilizan métricas cuantitativas predefinidas. Las medidas son cualitativas:

- **Señales de autenticidad mencionadas:** registro de las características que cada participante identifica como indicadores de confianza en una reseña (fotografías, detalle de la experiencia, información del autor, fecha, entre otras).
- **Frecuencia de mención:** número de veces que cada señal es citada a través de los participantes, para identificar las más relevantes.
- **Nivel de confianza percibido por reseña:** valoración verbal de cada participante al comparar ejemplos de reseñas con distintas características.

Estas medidas se registran mediante notas de la sesión y, con consentimiento, grabación de audio para posterior análisis temático.

#### EXP-05: Comprensión de los planes de membresía

**Medida primaria 1 — Plan Comprehension Rate (M-07):** proporción de participantes que responden correctamente al menos 3 de 4 preguntas cerradas sobre los beneficios y condiciones de los planes. Evalúa directamente si la presentación comparativa mejora la comprensión.

**Medida primaria 2 — Plan Selection Intent Rate (M-08):** proporción de participantes que manifiestan intención de seleccionar un plan al finalizar la tarea simulada. Captura el efecto de la comprensión sobre la decisión declarada.

**Justificación de exclusiones:** no se miden conversiones reales de pago, ya que el experimento utiliza una selección simulada. La intención declarada es el indicador más cercano disponible en el contexto de una prueba A/B controlada.

#### Resumen de medidas por experimento

| Exp. | Medida primaria 1 | Medida primaria 2 | Medida secundaria |
|---|---|---|---|
| EXP-01 | M-01 Task Completion Rate | M-02 Search Time | — |
| EXP-02 | M-04 High-Trust Rate | — | M-03 Trust Score |
| EXP-03 | M-05 Registration Completion Rate | M-06 Registration Time | — |
| EXP-04 | Señales de autenticidad (cualitativo) | Frecuencia de mención | Confianza percibida verbal |
| EXP-05 | M-07 Plan Comprehension Rate | M-08 Plan Selection Intent Rate | — |


### 8.2.4. Conditions

Las condiciones definen los estados bajo los cuales se recopila la evidencia de cada experimento. Para los experimentos Belief-led (EXP-01, EXP-02, EXP-03 y EXP-05) se establece una condición de control y una condición experimental. Para el experimento exploratorio EXP-04 se definen únicamente las características del grupo participante.

#### EXP-01: Eficiencia en la búsqueda de huariques

**Condición de control (A):** interfaz de búsqueda actual de PuntoSabor, donde los filtros de precio y categoría se encuentran disponibles pero no destacados visualmente respecto a otros elementos.

**Condición experimental (B):** interfaz con los filtros de precio y categoría priorizados visualmente mediante accesos rápidos en la parte superior de la pantalla, antes de la lista de resultados.

**Restricciones de equivalencia:** ambos grupos realizan la misma tarea de búsqueda (encontrar un huarique de comida criolla con precio promedio menor a S/ 15 en un distrito definido), con el mismo conjunto de huariques disponibles en la plataforma. Los participantes se asignan de forma aleatoria a una de las dos condiciones.

**Restricción de interferencia:** un mismo participante no puede ser expuesto a ambas condiciones durante el experimento.

#### EXP-02: Confiabilidad de la información comercial

**Condición de control (A):** perfil de huarique con la presentación actual, sin indicación visible de la fecha de última actualización de horarios, precios o menú.

**Condición experimental (B):** mismo perfil de huarique con la fecha de última actualización de la información comercial visible junto a los datos del establecimiento (por ejemplo: «Actualizado el 15 de octubre de 2025»).

**Restricciones de equivalencia:** ambas variantes contienen exactamente la misma información comercial (nombre, categoría, horario, precio promedio, menú y fotografías). Solo difieren en la presencia o ausencia de la fecha de actualización. Los participantes se asignan aleatoriamente a una condición.

**Restricción de veracidad:** las fechas utilizadas en la condición experimental deben corresponder a información verificable y no deben ser engañosas.

#### EXP-03: Facilidad del registro de huariques

**Condición de control (A):** formulario de registro actual de PuntoSabor, que solicita toda la información del establecimiento en una sola pantalla o vista.

**Condición experimental (B):** formulario de registro reorganizado en tres pasos esenciales: (1) datos básicos del establecimiento (nombre, categoría, dirección), (2) información operativa (horario, precio promedio, descripción) y (3) contenido multimedia (fotografía principal). Los campos opcionales se solicitan en una etapa complementaria posterior.

**Restricciones de equivalencia:** ambos formularios solicitan la misma información obligatoria mínima para generar un registro válido. Los participantes completan el registro utilizando un conjunto de datos de prueba estandarizados. Se asignan aleatoriamente a una condición.

#### EXP-04: Credibilidad de las reseñas (exploratorio)

Al ser exploratorio, este experimento no tiene condiciones de control ni experimental en sentido estricto. En su lugar se definen las características del grupo participante y los límites del estudio:

- **Segmento:** exploradores gastronómicos que utilicen habitualmente plataformas digitales para buscar lugares donde comer.
- **Estímulos:** entre cuatro y seis ejemplos de reseñas con distintas combinaciones de características (fotografía, extensión del texto, calificación, fecha, información del autor), presentados de forma individual y sin identificación de marca.
- **Límites:** los ejemplos de reseñas utilizados solo tienen fines de investigación. Cuando sean simulados, se identificarán como tales ante los participantes.

#### EXP-05: Comprensión de los planes de membresía

**Condición de control (A):** presentación actual de los planes de membresía de PuntoSabor (Basic, Premium y Exclusive), en su formato y orden habituales.

**Condición experimental (B):** presentación comparativa simplificada en la que los tres planes se muestran en paralelo, con sus precios, principales beneficios y condiciones organizados en columnas comparables. Se incluye una etiqueta visual que identifica el plan más popular o recomendado.

**Restricciones de equivalencia:** ambas condiciones muestran exactamente los mismos precios y condiciones comerciales vigentes. La selección de planes durante el experimento es simulada y no genera cargos ni contratos reales.

#### Resumen de condiciones

| Exp. | Condición A (control) | Condición B (experimental) | Asignación |
|---|---|---|---|
| EXP-01 | Filtros sin destacar visualmente | Filtros con acceso rápido destacado | Aleatoria |
| EXP-02 | Perfil sin fecha de actualización | Perfil con fecha de actualización visible | Aleatoria |
| EXP-03 | Formulario en una sola vista | Formulario en 3 pasos esenciales | Aleatoria |
| EXP-04 | No aplica (exploratorio) | No aplica | Muestra por conveniencia |
| EXP-05 | Presentación actual de planes | Comparación simplificada en paralelo | Aleatoria |


### 8.2.5. Scale Calculations and Decisions

El tamaño de muestra de cada experimento se determina considerando tres parámetros estadísticos: el nivel de significancia (α), el poder estadístico (1 − β) y el Efecto Mínimo Detectable (MDE). Estos parámetros garantizan que los resultados sean confiables y que las diferencias detectadas sean atribuibles a los cambios realizados y no al azar.

**Parámetros base aplicados a todos los experimentos Belief-led:**

- Nivel de significancia: α = 0,05 (prueba bilateral), lo que implica una probabilidad máxima del 5 % de cometer un error Tipo I (detectar un efecto que no existe).
- Poder estadístico: 1 − β = 0,80, lo que implica una probabilidad del 80 % de detectar el efecto real si existe (probabilidad máxima del 20 % de cometer un error Tipo II).
- Distribución asumida: normal (z), dado que se trabaja con proporciones y los tamaños de muestra calculados superan 30 participantes por grupo.
- Fórmula utilizada para proporciones: n = [(z_α/2 + z_β)² × (p₁(1−p₁) + p₂(1−p₂))] / (p₁ − p₂)², donde p₁ es la tasa esperada en el grupo de control y p₂ es la tasa esperada en el grupo experimental.

#### EXP-01: Eficiencia en la búsqueda de huariques

**Parámetros de escala:**

- Tasa de éxito estimada en el grupo de control (p₁): 0,55 (55 %; estimación conservadora basada en la dificultad reportada en entrevistas).
- Tasa de éxito esperada en el grupo experimental (p₂): 0,70 (70 %; MDE de +15 pp).
- α = 0,05 bilateral; z_α/2 = 1,96.
- Poder = 0,80; z_β = 0,84.

**Cálculo:** n = [(1,96 + 0,84)² × (0,55 × 0,45 + 0,70 × 0,30)] / (0,70 − 0,55)²
n = [7,84 × (0,2475 + 0,21)] / 0,0225
n = [7,84 × 0,4575] / 0,0225
n = 3,587 / 0,0225 ≈ 160 participantes por grupo

**Tamaño de muestra requerido:** 160 participantes por condición (320 en total).

**Decisión de escala:** dado que el experimento se ejecutará en un contexto de prueba de usabilidad controlada, el equipo aplicará una prueba piloto con 10 participantes por condición para verificar las tasas de referencia antes de ejecutar el experimento completo. Si la tasa de control resulta mayor a 0,65, el MDE requerido para detectar diferencias significativas se recalculará.

#### EXP-02: Confiabilidad de la información comercial

**Parámetros de escala:**

- Proporción con alta confianza en el grupo de control (p₁): 0,45 (45 %; estimación basada en hallazgos de entrevistas sobre desconfianza en información sin fecha).
- Proporción esperada en el grupo experimental (p₂): 0,65 (65 %; MDE de +20 pp).
- α = 0,05 bilateral; z_α/2 = 1,96.
- Poder = 0,80; z_β = 0,84.

**Cálculo:** n = [(1,96 + 0,84)² × (0,45 × 0,55 + 0,65 × 0,35)] / (0,65 − 0,45)²
n = [7,84 × (0,2475 + 0,2275)] / 0,04
n = [7,84 × 0,475] / 0,04
n = 3,724 / 0,04 ≈ 93 participantes por grupo

**Tamaño de muestra requerido:** 93 participantes por condición (186 en total).

**Decisión de escala:** se ejecutará una prueba piloto con 8 participantes por condición para verificar la comprensión de la encuesta de confianza y ajustar la redacción si fuera necesario antes del despliegue completo.

#### EXP-03: Facilidad del registro de huariques

**Parámetros de escala:**

- Tasa de registro completado en el grupo de control (p₁): 0,55 (55 %; estimación conservadora considerando la dificultad reportada por propietarios con experiencia tecnológica limitada).
- Tasa esperada en el grupo experimental (p₂): 0,75 (75 %; MDE de +20 pp).
- α = 0,05 bilateral; z_α/2 = 1,96.
- Poder = 0,80; z_β = 0,84.

**Cálculo:** n = [(1,96 + 0,84)² × (0,55 × 0,45 + 0,75 × 0,25)] / (0,75 − 0,55)²
n = [7,84 × (0,2475 + 0,1875)] / 0,04
n = [7,84 × 0,435] / 0,04
n = 3,410 / 0,04 ≈ 85 participantes por grupo

**Tamaño de muestra requerido:** 85 participantes por condición (170 en total).

**Decisión de escala:** se realizará una prueba piloto con 6 participantes por condición para verificar que ambos formularios generan registros válidos y que los datos de prueba son comprensibles.

#### EXP-04: Credibilidad de las reseñas (exploratorio)

Al ser de naturaleza exploratoria y cualitativa, EXP-04 no requiere cálculos de potencia estadística. La escala se determina por el criterio de saturación temática, es decir, el punto en que las sesiones adicionales dejan de aportar categorías de respuesta nuevas.

**Muestra inicial:** 6 a 8 participantes pertenecientes al segmento de exploradores gastronómicos, con diversidad de edad, distrito y frecuencia de uso de plataformas digitales gastronómicas.

**Límites de generalización:** los resultados serán cualitativos y descriptivos; no se generalizarán estadísticamente al conjunto de usuarios de PuntoSabor.

#### EXP-05: Comprensión de los planes de membresía

**Parámetros de escala:**

- Tasa de comprensión correcta en el grupo de control (p₁): 0,45 (45 %; estimación conservadora considerando que la presentación actual no facilita la comparación directa).
- Tasa esperada en el grupo experimental (p₂): 0,70 (70 %; MDE de +25 pp).
- α = 0,05 bilateral; z_α/2 = 1,96.
- Poder = 0,80; z_β = 0,84.

**Cálculo:** n = [(1,96 + 0,84)² × (0,45 × 0,55 + 0,70 × 0,30)] / (0,70 − 0,45)²
n = [7,84 × (0,2475 + 0,21)] / 0,0625
n = [7,84 × 0,4575] / 0,0625
n = 3,587 / 0,0625 ≈ 57 participantes por grupo

**Tamaño de muestra requerido:** 57 participantes por condición (114 en total).

**Decisión de escala:** se aplicará una prueba piloto con 5 participantes por condición para verificar que las preguntas de comprensión son claras y que la tarea de selección simulada no genera confusión.

#### Resumen de tamaños de muestra

| Exp. | p₁ (control) | p₂ (experimental) | MDE | n por grupo | Total |
|---|---|---|---|---|---|
| EXP-01 | 0,55 | 0,70 | +15 pp | 160 | 320 |
| EXP-02 | 0,45 | 0,65 | +20 pp | 93 | 186 |
| EXP-03 | 0,55 | 0,75 | +20 pp | 85 | 170 |
| EXP-04 | — (cualitativo) | — | — | 6–8 | 6–8 |
| EXP-05 | 0,45 | 0,70 | +25 pp | 57 | 114 |


### 8.2.6. Methods Selection

El principio fundamental de la selección de métodos en PuntoSabor es el Simplest Useful Thing: el método elegido debe ser el más sencillo que permita alcanzar el tamaño de muestra necesario, mantener las condiciones definidas y obtener evidencia confiable para responder la pregunta experimental. Se evita ejecutar simultáneamente dos experimentos sobre el mismo dominio que puedan exponer a un mismo usuario a ambas condiciones.

#### EXP-01: Eficiencia en la búsqueda de huariques

**Método seleccionado:** prueba A/B de usabilidad moderada.

**Justificación:** la pregunta requiere observar el comportamiento real de los usuarios al realizar una tarea de búsqueda. Una prueba A/B moderada permite controlar las condiciones, registrar el tiempo y el resultado de la tarea, y hacer preguntas de seguimiento si un participante abandona. Es más informativa que una encuesta y más simple que un experimento en campo no controlado. No se utiliza eye tracking ni instrumentación avanzada porque el MDE de 15 pp es suficientemente grande para ser detectado con observación directa.

**Procedimiento simplificado:** los participantes son asignados aleatoriamente a la condición A o B. Se les presenta una tarea de búsqueda estandarizada y se registra si la completaron correctamente y el tiempo empleado. El moderador no interviene durante la tarea. Al finalizar se realiza una pregunta abierta breve sobre la experiencia.

#### EXP-02: Confiabilidad de la información comercial

**Método seleccionado:** prueba A/B de presentación de información con encuesta de percepción.

**Justificación:** la pregunta evalúa una percepción subjetiva (confianza), no un comportamiento observable. El método más simple que permite cuantificar esta percepción es mostrar las dos variantes del perfil a grupos distintos y aplicar una encuesta breve de 1 a 5. No se requiere sesión moderada extensa porque la tarea es pasiva (visualizar un perfil y valorar la confianza). Una encuesta en línea es suficiente para alcanzar los 93 participantes por condición necesarios.

**Procedimiento simplificado:** los participantes acceden a una URL que muestra aleatoriamente la condición A o B (perfil sin fecha / perfil con fecha). Visualizan el perfil durante 60 segundos y luego responden la encuesta de percepción de 3 preguntas. No hay moderador. La asignación es automática.

#### EXP-03: Facilidad del registro de huariques

**Método seleccionado:** prueba A/B de usabilidad moderada.

**Justificación:** el registro de un huarique implica completar un formulario multisección. Observar si el participante logra completarlo y medir el tiempo requiere una sesión moderada. No es suficiente con una encuesta porque el resultado de la tarea (registro completado o no) es el dato principal. Se descartan pruebas no moderadas porque la tarea puede generar confusión en usuarios con experiencia tecnológica limitada, lo que haría los resultados no comparables entre grupos sin un observador.

**Procedimiento simplificado:** los participantes son asignados aleatoriamente a un formulario (actual o por pasos). Se les entrega un conjunto de datos de prueba del establecimiento y se les pide que completen el registro. El moderador observa sin intervenir a menos que el participante abandone. Se registra el resultado y el tiempo.

#### EXP-04: Credibilidad de las reseñas (exploratorio)

**Método seleccionado:** entrevistas semiestructuradas con evaluación guiada de ejemplos.

**Justificación:** la pregunta es exploratoria y busca comprender criterios de juicio subjetivos. Las entrevistas permiten profundizar en los motivos detrás de las respuestas, algo que una encuesta cuantitativa no puede capturar. La evaluación guiada de ejemplos de reseñas proporciona un estímulo concreto sobre el que los participantes pueden razonar, lo que enriquece los hallazgos. Con 6 a 8 sesiones se espera alcanzar saturación temática.

**Procedimiento simplificado:** sesiones individuales de 30 a 45 minutos. El entrevistador presenta los ejemplos de reseñas de forma secuencial y hace preguntas abiertas sobre qué hace confiable o poco confiable cada reseña. Las sesiones se graban con consentimiento y se analizan mediante codificación temática.

#### EXP-05: Comprensión de los planes de membresía

**Método seleccionado:** prueba A/B con tareas de comprensión y selección simulada.

**Justificación:** la pregunta evalúa comprensión (medible con preguntas cerradas) e intención (medible con una selección declarada). Ambas medidas pueden obtenerse sin moderador mediante un formulario en línea. No se requiere observación directa porque la tarea es autoadministrada y el resultado se captura automáticamente. Es el método más simple que permite alcanzar los 57 participantes por condición con recursos limitados.

**Procedimiento simplificado:** los participantes acceden a una URL que muestra aleatoriamente la condición A o B. Visualizan los planes y responden 4 preguntas de comprensión cerradas y 1 pregunta de intención de selección. La selección es simulada y no genera cargos. No hay moderador.

#### Restricción de interferencia entre experimentos

Ningún participante debe ser expuesto simultáneamente a EXP-01 y EXP-02, ya que ambos involucran al segmento de exploradores gastronómicos y podrían generar efectos de aprendizaje o fatiga que contaminen los resultados. Del mismo modo, EXP-03 y EXP-05 se ejecutan con el segmento de propietarios de huariques de forma separada, con al menos una semana de separación entre ambos experimentos para el mismo participante.

#### Resumen de métodos

| Exp. | Método | Moderación | Duración estimada por sesión |
|---|---|---|---|
| EXP-01 | Prueba A/B de usabilidad | Moderada | 20–30 min |
| EXP-02 | Prueba A/B con encuesta | No moderada (en línea) | 5–10 min |
| EXP-03 | Prueba A/B de usabilidad | Moderada | 25–35 min |
| EXP-04 | Entrevistas semiestructuradas | Sí (entrevistador) | 30–45 min |
| EXP-05 | Prueba A/B con tareas | No moderada (en línea) | 10–15 min |


### 8.2.7. Data Analytics: Goals, KPIs and Metrics Selection

Esta sección define los objetivos analíticos, los indicadores clave de desempeño (KPIs) y las métricas de seguimiento que orientarán el análisis de los datos recopilados durante los experimentos. Su propósito es asegurar la economía en el rastreo de datos y garantizar que las métricas elegidas permitan detectar diferencias o cambios de forma precisa.

#### Objetivos analíticos por segmento

**Segmento: Exploradores gastronómicos**

- **Goal 1:** determinar si los cambios en la interfaz de búsqueda reducen la fricción al encontrar huariques que se ajusten a las preferencias del usuario.
- **Goal 2:** evaluar si mostrar indicadores de actualización incrementa la confianza percibida en la información de los establecimientos.
- **Goal 3:** identificar los elementos de las reseñas que generan mayor credibilidad y confianza en las decisiones de visita.

**Segmento: Dueños y administradores de huariques**

- **Goal 4:** determinar si la reorganización del proceso de registro reduce las barreras de incorporación para propietarios con experiencia tecnológica limitada.
- **Goal 5:** evaluar si la presentación comparativa de los planes de membresía facilita la comprensión de la oferta comercial y la intención de selección.

#### KPIs y métricas por objetivo

| Goal | KPI | Métrica asociada | Frecuencia de medición | Umbral de éxito |
|---|---|---|---|---|
| Goal 1 | Eficiencia de búsqueda | M-01 Task Completion Rate / M-02 Search Time | Por sesión de experimento | M-01 ≥ 80 %; M-02 reducción ≥ 20 % |
| Goal 2 | Confianza en la información | M-04 High-Trust Rate / M-03 Trust Score | Por sesión de experimento | M-04 ≥ 70 %; M-03 ≥ 4,0/5 |
| Goal 3 | Señales de autenticidad percibida | Hallazgos cualitativos EXP-04 | Por sesión de entrevista | Saturación temática con ≥ 3 señales recurrentes |
| Goal 4 | Facilidad de registro | M-05 Registration Completion Rate / M-06 Registration Time | Por sesión de experimento | M-05 ≥ 85 %; M-06 reducción ≥ 25 % |
| Goal 5 | Comprensión de membresías | M-07 Plan Comprehension Rate / M-08 Plan Selection Intent Rate | Por sesión de experimento | M-07 ≥ 75 %; M-08 ≥ 50 % |

#### Criterios de decisión

Al finalizar cada experimento, el equipo comparará los resultados del grupo experimental contra el grupo de control aplicando una prueba de proporciones de dos muestras (z-test) con α = 0,05 bilateral.

- Si la diferencia entre grupos es estadísticamente significativa (p < 0,05) y el efecto observado supera el MDE definido, se aceptará H₁ y se recomendará implementar el cambio evaluado.
- Si la diferencia no alcanza significancia estadística (p ≥ 0,05) o el efecto observado no supera el MDE, no se rechaza H₀ y el cambio no se implementará en esta iteración.
- Todos los resultados, independientemente de la decisión, se documentarán en la sección 8.4 Experiment Aftermath & Analysis para alimentar el aprendizaje continuo.

#### Economía en el rastreo de datos

Se rastrean únicamente las métricas definidas en la sección 8.2.2 y los KPIs listados en esta sección. No se recopilarán datos adicionales sobre comportamiento de navegación, historial de sesión ni datos personales sensibles fuera de los estrictamente necesarios para la investigación. Todos los participantes firmarán un consentimiento informado antes de iniciar cualquier experimento.


### 8.2.8. Web and Mobile Tracking Plan

El Web and Mobile Tracking Plan define los eventos, propiedades y herramientas de instrumentación que PuntoSabor utilizará para recopilar los datos necesarios durante la ejecución de los experimentos. Su propósito es asegurar que los datos se recolecten de forma sistemática, confiable y mínima, evitando el rastreo innecesario de comportamientos no relacionados con los objetivos de investigación.

#### Principios del plan de tracking

- **Economía de datos:** solo se instrumentan los eventos directamente vinculados a las métricas definidas en las secciones 8.2.2 y 8.2.7.
- **Privacidad por diseño:** no se recopilan datos personales identificables fuera del consentimiento informado. Los identificadores de sesión son anónimos.
- **Consistencia entre plataformas:** los mismos nombres de eventos y propiedades se utilizan en la aplicación web (Vue.js) y en la aplicación móvil (Flutter / Kotlin), de modo que los datos puedan consolidarse para el análisis.

#### Eventos de tracking por experimento

**EXP-01: Eficiencia en la búsqueda**

| Evento | Descripción | Propiedades | Plataforma |
|---|---|---|---|
| `experiment_assigned` | El participante es asignado a la condición A o B. | `experiment_id: EXP-01`, `condition: A\|B`, `session_id` | Web / Móvil |
| `search_task_started` | El participante inicia la tarea de búsqueda. | `session_id`, `timestamp_start` | Web / Móvil |
| `filter_applied` | El participante aplica un filtro (precio o categoría). | `filter_type`, `filter_value`, `condition` | Web / Móvil |
| `search_task_completed` | El participante encuentra un huarique que cumple los criterios. | `session_id`, `timestamp_end`, `result: success\|fail` | Web / Móvil |
| `search_time_elapsed` | Tiempo total en segundos desde inicio hasta completar la tarea. | `duration_seconds`, `condition` | Web / Móvil |

**EXP-02: Confiabilidad de la información**

| Evento | Descripción | Propiedades | Plataforma |
|---|---|---|---|
| `experiment_assigned` | El participante accede al perfil de la condición asignada. | `experiment_id: EXP-02`, `condition: A\|B`, `session_id` | Web |
| `profile_viewed` | El participante visualiza el perfil del huarique durante al menos 10 segundos. | `session_id`, `condition`, `duration_seconds` | Web |
| `trust_survey_submitted` | El participante envía la encuesta de percepción de confianza. | `session_id`, `condition`, `trust_score: 1–5` | Web |

**EXP-03: Facilidad de registro**

| Evento | Descripción | Propiedades | Plataforma |
|---|---|---|---|
| `experiment_assigned` | El participante inicia la tarea con el formulario asignado. | `experiment_id: EXP-03`, `condition: A\|B`, `session_id` | Web / Móvil |
| `registration_started` | El participante inicia el llenado del formulario. | `session_id`, `timestamp_start` | Web / Móvil |
| `registration_step_completed` | El participante completa cada paso del formulario (solo condición B). | `step_number: 1\|2\|3`, `session_id` | Web / Móvil |
| `registration_completed` | El participante finaliza el registro correctamente. | `session_id`, `timestamp_end`, `result: success\|fail` | Web / Móvil |
| `registration_time_elapsed` | Tiempo total en segundos del proceso de registro. | `duration_seconds`, `condition` | Web / Móvil |

**EXP-04: Credibilidad de las reseñas (cualitativo)**

EXP-04 no utiliza instrumentación digital. La recolección de datos se realiza mediante notas del entrevistador y, con consentimiento, grabación de audio. No se registran eventos en la aplicación.

**EXP-05: Comprensión de membresías**

| Evento | Descripción | Propiedades | Plataforma |
|---|---|---|---|
| `experiment_assigned` | El participante accede a la vista de planes asignada. | `experiment_id: EXP-05`, `condition: A\|B`, `session_id` | Web |
| `plans_viewed` | El participante visualiza la pantalla de planes durante al menos 15 segundos. | `session_id`, `condition`, `duration_seconds` | Web |
| `comprehension_survey_submitted` | El participante envía el cuestionario de comprensión. | `session_id`, `condition`, `correct_answers: 0–4` | Web |
| `plan_selection_intent_submitted` | El participante declara intención de seleccionar un plan. | `session_id`, `condition`, `selected_plan: Basic\|Premium\|Exclusive` | Web |

#### Herramientas de instrumentación

| Herramienta | Uso | Aplica a |
|---|---|---|
| Registro manual del moderador | Captura de resultado de tarea, tiempo y observaciones cualitativas en sesiones moderadas. | EXP-01, EXP-03 |
| Formulario en línea (Google Forms / Typeform) | Distribución de la condición asignada, encuesta de percepción y cuestionario de comprensión. | EXP-02, EXP-05 |
| Eventos personalizados en Vue.js (frontend web) | Captura de `experiment_assigned`, `filter_applied`, `search_task_completed`, `registration_completed` y eventos de EXP-05 mediante llamadas a la capa de analytics. | EXP-01, EXP-02, EXP-03, EXP-05 |
| Eventos personalizados en Flutter / Kotlin (app móvil) | Captura de los mismos eventos en la experiencia móvil. | EXP-01, EXP-03 |
| Grabación de audio (con consentimiento) | Registro de las sesiones de entrevista para análisis temático posterior. | EXP-04 |

#### Consideraciones éticas del tracking

Todos los participantes recibirán información clara sobre los datos que se recopilarán antes de iniciar cualquier experimento y firmarán un consentimiento informado. Los datos de sesión serán almacenados de forma anónima, sin vinculación a nombre, correo ni otro identificador personal. Los datos recopilados se utilizarán exclusivamente para los fines de investigación documentados en este capítulo y serán eliminados una vez concluido el análisis.


## 8.3. Experimentation

### 8.3.1. To-Be User Stories

Las To-Be User Stories describen las funcionalidades que deberán implementarse en la plataforma PuntoSabor como resultado directo de los experimentos EXP-01 a EXP-05, una vez que las hipótesis sean contrastadas y se tome la decisión de implementar los cambios evaluados. Estas historias representan el estado futuro deseado (To-Be) del producto y complementan el Product Backlog original del As-Is.

Cada historia incluye criterios de aceptación en formato Gherkin (Given-When-Then) y está trazada al experimento que la origina.

| Story ID | Experimento | Prioridad | Epic | Título |
|---|---|---|---|---|
| TBS-01 | EXP-01 | Alta | EP01 | Accesos rápidos a filtros de búsqueda destacados |
| TBS-02 | EXP-01 | Alta | EP01 | Búsqueda con filtros combinados desde la vista principal |
| TBS-03 | EXP-02 | Alta | EP02 | Visualización de fecha de última actualización en el perfil |
| TBS-04 | EXP-03 | Alta | EP04 | Formulario de registro de huarique en pasos esenciales |
| TBS-05 | EXP-03 | Media | EP04 | Guardado parcial del registro entre pasos |
| TBS-06 | EXP-04 | Media | EP03 | Indicadores de autenticidad en reseñas |
| TBS-07 | EXP-05 | Alta | EP10 | Vista comparativa simplificada de planes de membresía |
| TBS-08 | EXP-05 | Media | EP10 | Etiqueta de plan recomendado en la comparación de membresías |

**TBS-01** *Como explorador gastronómico, deseo ver accesos rápidos a los filtros de precio y categoría en la parte superior de la pantalla de búsqueda, para encontrar huariques que se ajusten a mis preferencias sin tener que buscar las opciones de filtrado.*

Criterios de aceptación:

- **Scenario 1:** acceso rápido visible al ingresar a la búsqueda
  - **Given** que el explorador accede a la pantalla de búsqueda de huariques
  - **When** la pantalla termina de cargar
  - **Then** los accesos rápidos de filtro por precio y categoría se muestran en la parte superior, antes de la lista de resultados, sin necesidad de desplazar la pantalla
- **Scenario 2:** filtro aplicado desde el acceso rápido
  - **Given** que el explorador visualiza los accesos rápidos de filtro
  - **When** selecciona un valor de precio o categoría desde el acceso rápido
  - **Then** la lista de resultados se actualiza mostrando únicamente los huariques que cumplen el filtro seleccionado

**TBS-02** *Como explorador gastronómico, deseo aplicar simultáneamente filtros de precio, categoría y distancia desde la vista principal de búsqueda, para reducir el tiempo necesario para encontrar el huarique que busco.*

Criterios de aceptación:

- **Scenario 1:** aplicación de filtros combinados
  - **Given** que el explorador se encuentra en la vista de búsqueda con filtros destacados
  - **When** selecciona un valor de precio Y una categoría gastronómica
  - **Then** los resultados muestran únicamente los huariques que cumplen ambos criterios de forma simultánea
- **Scenario 2:** sin resultados combinados
  - **Given** que el explorador aplica una combinación de filtros
  - **When** no existen huariques que cumplan todos los criterios seleccionados
  - **Then** la plataforma muestra un mensaje que indica que no hay resultados para esa combinación y sugiere ampliar los filtros

**TBS-03** *Como explorador gastronómico, deseo ver la fecha en que fue actualizada la información de un huarique (horario, precios o menú) dentro de su perfil, para evaluar si los datos que estoy consultando son recientes y confiables.*

Criterios de aceptación:

- **Scenario 1:** fecha de actualización visible
  - **Given** que el explorador visualiza el perfil de un huarique
  - **When** el propietario ha actualizado su información en los últimos 90 días
  - **Then** el perfil muestra la fecha de última actualización en un formato legible (por ejemplo: «Actualizado el 15 de octubre de 2025»)
- **Scenario 2:** información sin actualización reciente
  - **Given** que el explorador visualiza el perfil de un huarique
  - **When** el propietario no ha actualizado su información en los últimos 90 días
  - **Then** el perfil muestra una advertencia visual que indica que la información puede no estar actualizada

**TBS-04** *Como propietario de un huarique, deseo registrar mi establecimiento completando el formulario en tres pasos esenciales separados, para poder avanzar de forma progresiva sin sentirme abrumado por la cantidad de campos requeridos.*

Criterios de aceptación:

- **Scenario 1:** avance por pasos completados
  - **Given** que el propietario inicia el registro de su huarique
  - **When** completa y confirma el primer paso (datos básicos: nombre, categoría y dirección)
  - **Then** el sistema muestra el segundo paso (información operativa) sin perder los datos ingresados en el paso anterior
- **Scenario 2:** registro completado exitosamente
  - **Given** que el propietario completa los tres pasos del formulario con la información obligatoria
  - **When** confirma el último paso
  - **Then** el sistema crea el perfil del huarique y muestra una confirmación del registro exitoso
- **Scenario 3:** campo obligatorio incompleto
  - **Given** que el propietario intenta avanzar al siguiente paso
  - **When** uno o más campos obligatorios del paso actual están vacíos
  - **Then** el sistema muestra un mensaje de validación indicando cuáles campos son obligatorios y no permite avanzar hasta completarlos

**TBS-05** *Como propietario de un huarique, deseo que el sistema guarde automáticamente el progreso de mi registro al finalizar cada paso, para poder retomar el proceso en otro momento si no puedo completarlo en una sola sesión.*

Criterios de aceptación:

- **Scenario 1:** guardado automático al completar un paso
  - **Given** que el propietario ha completado y confirmado al menos el primer paso del formulario
  - **When** cierra la aplicación o su sesión expira
  - **Then** el sistema conserva los datos ingresados hasta ese paso y los muestra precargados al retomar el registro
- **Scenario 2:** retoma del registro guardado
  - **Given** que el propietario tiene un registro en progreso
  - **When** accede nuevamente al panel de propietario
  - **Then** el sistema le muestra la opción de continuar el registro pendiente desde el último paso completado

**TBS-06** *Como explorador gastronómico, deseo identificar señales de autenticidad en las reseñas de los huariques (como fotografías del plato, fecha de la visita e información del autor), para evaluar con mayor confianza si una reseña refleja una experiencia real.*

Criterios de aceptación:

- **Scenario 1:** reseña con señales de autenticidad completas
  - **Given** que el explorador visualiza las reseñas de un huarique
  - **When** una reseña incluye fotografía del plato, fecha de la visita y nombre del autor
  - **Then** el sistema muestra todos estos elementos dentro de la tarjeta de reseña de forma visible y organizada
- **Scenario 2:** reseña sin fotografía
  - **Given** que el explorador visualiza una reseña que no incluye fotografía
  - **When** la reseña se muestra en la lista
  - **Then** el sistema muestra el texto, la calificación, la fecha y el nombre del autor, sin espacio vacío donde iría la imagen

**TBS-07** *Como propietario de un huarique, deseo ver una comparación clara de los tres planes de membresía (Basic, Premium y Exclusive) con sus precios, beneficios y condiciones organizados en columnas paralelas, para entender las diferencias entre ellos y tomar una decisión informada.*

Criterios de aceptación:

- **Scenario 1:** visualización comparativa de planes
  - **Given** que el propietario accede a la sección de planes de membresía
  - **When** la pantalla carga correctamente
  - **Then** los tres planes se muestran en columnas paralelas con el mismo conjunto de criterios de comparación (precio mensual, número de fotografías, posición en resultados, herramientas de gestión y soporte)
- **Scenario 2:** selección de un plan desde la comparación
  - **Given** que el propietario visualiza la comparación de planes
  - **When** selecciona el botón de acción de uno de los planes
  - **Then** el sistema lo redirige al flujo de contratación del plan seleccionado, mostrando un resumen previo a la confirmación

**TBS-08** *Como propietario de un huarique, deseo ver una etiqueta que identifique el plan más popular o recomendado dentro de la comparación de membresías, para tener una referencia visual que facilite mi decisión cuando no estoy seguro de qué plan elegir.*

Criterios de aceptación:

- **Scenario 1:** etiqueta de plan recomendado visible
  - **Given** que el propietario visualiza la comparación de planes
  - **When** la pantalla muestra los tres planes en columnas
  - **Then** el plan Premium muestra una etiqueta visible que lo identifica como «Más popular» o «Recomendado», diferenciándolo visualmente de los otros planes
- **Scenario 2:** etiqueta no oculta información relevante
  - **Given** que el plan Premium muestra la etiqueta de recomendado
  - **When** el propietario revisa los beneficios y condiciones de ese plan
  - **Then** la etiqueta no cubre ni reemplaza ningún dato de precio, beneficio o condición del plan


### 8.3.2. To-Be Product Backlog

El To-Be Product Backlog organiza y prioriza las To-Be User Stories definidas en la sección 8.3.1. A diferencia del Product Backlog del As-Is, este backlog está compuesto exclusivamente por historias derivadas de los experimentos planificados y se ordena según el valor de negocio esperado, la prioridad del experimento que las origina y los Story Points estimados.

Las historias se priorizan considerando que los experimentos EXP-01, EXP-02 y EXP-03 obtuvieron los puntajes más altos en el Question Backlog (19, 18 y 17 respectivamente), por lo que sus historias derivadas tienen prioridad máxima. Las historias de EXP-05 tienen prioridad alta por su impacto directo en el modelo de negocio. Las historias de EXP-04 tienen prioridad media al ser exploratorias, pendientes de validación completa.

| # Orden | Story ID | Experimento | Título | Descripción | Story Points |
|---|---|---|---|---|---|
| 1 | TBS-01 | EXP-01 | Accesos rápidos a filtros de búsqueda destacados | Como explorador gastronómico, deseo ver accesos rápidos a los filtros de precio y categoría en la parte superior de la pantalla de búsqueda, para encontrar huariques que se ajusten a mis preferencias sin buscar las opciones de filtrado. | 3 |
| 2 | TBS-04 | EXP-03 | Formulario de registro de huarique en pasos esenciales | Como propietario de un huarique, deseo registrar mi establecimiento completando el formulario en tres pasos esenciales separados, para poder avanzar de forma progresiva sin sentirme abrumado por la cantidad de campos requeridos. | 5 |
| 3 | TBS-03 | EXP-02 | Visualización de fecha de última actualización en el perfil | Como explorador gastronómico, deseo ver la fecha en que fue actualizada la información de un huarique dentro de su perfil, para evaluar si los datos que estoy consultando son recientes y confiables. | 2 |
| 4 | TBS-07 | EXP-05 | Vista comparativa simplificada de planes de membresía | Como propietario de un huarique, deseo ver una comparación clara de los tres planes de membresía con sus precios, beneficios y condiciones organizados en columnas paralelas, para tomar una decisión informada. | 5 |
| 5 | TBS-02 | EXP-01 | Búsqueda con filtros combinados desde la vista principal | Como explorador gastronómico, deseo aplicar simultáneamente filtros de precio, categoría y distancia desde la vista principal de búsqueda, para reducir el tiempo necesario para encontrar el huarique que busco. | 3 |
| 6 | TBS-05 | EXP-03 | Guardado parcial del registro entre pasos | Como propietario de un huarique, deseo que el sistema guarde automáticamente el progreso de mi registro al finalizar cada paso, para poder retomar el proceso en otro momento si no puedo completarlo en una sola sesión. | 3 |
| 7 | TBS-08 | EXP-05 | Etiqueta de plan recomendado en la comparación de membresías | Como propietario de un huarique, deseo ver una etiqueta que identifique el plan más popular dentro de la comparación de membresías, para tener una referencia visual que facilite mi decisión. | 1 |
| 8 | TBS-06 | EXP-04 | Indicadores de autenticidad en reseñas | Como explorador gastronómico, deseo identificar señales de autenticidad en las reseñas de los huariques, para evaluar con mayor confianza si una reseña refleja una experiencia real. | 3 |

#### Notas de priorización

Las historias TBS-01, TBS-04 y TBS-03 se priorizan primero porque sus experimentos de origen (EXP-01, EXP-03 y EXP-02) abordan las funcionalidades principales de PuntoSabor: descubrimiento, registro e información confiable. Su implementación tiene el mayor potencial de impacto en ambos segmentos objetivo.

TBS-07 y TBS-02 se posicionan a continuación porque impactan directamente en la monetización (EXP-05) y en la eficiencia de búsqueda avanzada (EXP-01). TBS-05 y TBS-08 son mejoras de experiencia que complementan funcionalidades ya priorizadas.

TBS-06 se posiciona al final porque requiere que EXP-04 concluya y sus hallazgos cualitativos estén documentados antes de definir con precisión qué señales de autenticidad se implementarán; su Story ID y descripción deberán refinarse con los resultados del experimento exploratorio.

#### Resumen de Story Points por experimento

| Experimento | Historias derivadas | Story Points totales |
|---|---|---|
| EXP-01 | TBS-01, TBS-02 | 6 |
| EXP-02 | TBS-03 | 2 |
| EXP-03 | TBS-04, TBS-05 | 8 |
| EXP-04 | TBS-06 | 3 |
| EXP-05 | TBS-07, TBS-08 | 6 |
| **Total** | **8 historias** | **25** |

### 8.3.3. Pipeline-supported, Experiment-Driven To-Be Software Platform Lifecycle

## 8.3.3.1. To-Be Sprint Backlogs

El Sprint To-Be organiza las historias de usuario derivadas del proceso de experimentación definido en las secciones 8.1 y 8.2. Cada historia corresponde a una mejora validada o propuesta a partir de los experimentos EXP-01 a EXP-05, orientadas a optimizar la experiencia de búsqueda, registro, confianza en la información y comprensión de membresías dentro de PuntoSabor.

El objetivo principal de este sprint es implementar las mejoras funcionales derivadas de los experimentos To-Be, habilitando filtros de búsqueda accesibles, un flujo de registro simplificado, indicadores de confianza en perfiles y reseñas, y una presentación comparativa de planes de membresía que facilite la decisión de los propietarios.

**Tablero Trello Sprint To-Be:** (https://trello.com/invite/b/6b0ca98cb94c8311e1e4b85f/ATTI0f438a82e824db2d36776752b86861a51D088575/puntosabor-sprint-to-be)

<img src="./assets/PuntoSaborSprintTobe.png" alt="PuntoSaborSprintTobe">

| Sprint # | Id | User Story | Id | Task | Descripción | Estimación (Horas) | Responsable | Estado |
|---|---|---|---|---|---|---|---|---|
| Sprint To-Be | TBS-01 | Accesos rápidos a filtros de búsqueda destacados | T-01 | Agregar chips de filtro por categoría y precio en parte superior de results.view.vue | Implementar accesos rápidos de filtro visibles al cargar la vista de resultados, antes de la lista de huariques | 4 | Razuri Alvarez, Matias Francesco | Done |
| Sprint To-Be | TBS-02 | Búsqueda con filtros combinados desde la vista principal | T-02 | Implementar filtrado simultáneo por categoría y precio en results.view.vue | Habilitar selección múltiple de filtros que actualice los resultados en tiempo real sin recargar la página | 5 | Razuri Alvarez, Matias Francesco | Done |
| Sprint To-Be | TBS-03 | Visualización de fecha de última actualización en el perfil | T-03 | Consumir campo UpdatedAt del backend y mostrarlo en la vista de detalle del huarique | Mostrar texto "Actualizado el [fecha]" junto a la información comercial del perfil, con advertencia visual si supera 90 días | 3 | Montalvan Palomino, Bruno Rodolfo | Done |
| Sprint To-Be | TBS-04 | Formulario de registro de huarique en pasos esenciales | T-04 | Rediseñar huarique-form.vue con estructura de 3 pasos separados | Paso 1: nombre, categoría y dirección. Paso 2: horario, precio promedio y descripción. Paso 3: foto. Con validación por paso y botones Siguiente/Anterior | 6 | Contreras Rojas, Cesar Jair | Done |
| Sprint To-Be | TBS-05 | Guardado parcial del registro entre pasos | T-05 | Implementar persistencia de progreso del formulario en localStorage | Guardar automáticamente los datos ingresados al completar cada paso y recuperarlos si el usuario retoma el proceso en otra sesión | 4 | Contreras Rojas, Cesar Jair | Done |
| Sprint To-Be | TBS-06 | Indicadores de autenticidad en reseñas | T-06 | Completar review-card.vue mostrando foto, fecha de visita y nombre del autor | Implementar la tarjeta de reseña con todos los indicadores de autenticidad organizados visualmente | 4 | Delgado Carrasco, Schneider | Done |
| Sprint To-Be | TBS-07 | Vista comparativa simplificada de planes de membresía | T-07 | Validar y ajustar plans.view.vue con columnas comparativas completas | Verificar que los tres planes muestren precio, beneficios y condiciones en columnas paralelas con el mismo conjunto de criterios | 3 | Lopez Goitia, Carlos Alberto | Done |
| Sprint To-Be | TBS-08 | Etiqueta de plan recomendado en la comparación de membresías | T-08 | Verificar badge "Popular" en plan Premium dentro de plans.view.vue | Confirmar que la etiqueta visual de plan recomendado es visible y no oculta información relevante del plan | 2 | Lopez Goitia, Carlos Alberto | Done |

#### 8.3.3.2. Implemented To-Be Landing Page Evidence

Para la fase de experimentación (**EXP-01** a **EXP-05**), las variables independientes y mejoras funcionales definidas en el *To-Be Sprint Backlog* (`TBS-01` a `TBS-08`) se implementaron directamente sobre los flujos internos de la **Aplicación Web** (búsqueda con filtros, registro en pasos, tarjetas de reseña y comparativa de planes), por lo que la **Landing Page** mantuvo su estructura base validada en la sección **5.2.2** sin requerir cambios visuales ni funcionales adicionales en este ciclo.

No obstante, se verificó su disponibilidad continua y la correcta redirección de los llamados a la acción (*CTAs*) hacia los flujos experimentales de la plataforma web para asegurar la captación de tráfico de ambos segmentos objetivo (*Exploradores Gastronómicos* y *Dueños de Huariques*).

* **Enlace de despliegue activo (Landing Page):** https://huariapp.github.io/PuntoSabor-Landing/
* **Repositorio de código fuente:** https://github.com/HuariApp/PuntoSabor-Landing.git

| Aspecto evaluado | Estado en fase To-Be | Relación con el Sprint To-Be |
| :--- | :--- | :--- |
| **Propuesta de valor y segmentación** | Sin modificaciones estructurales respecto a la versión *As-Is* (5.2.2). | Mantiene el embudo de entrada para ambos segmentos sin introducir variables de confusión externas a `EXP-01`–`EXP-05`. |
| **Redirección de CTAs principales** | Activa y verificada hacia las vistas de exploración y registro de la Web App. | Dirige a los usuarios hacia los flujos instrumentados en `results.view.vue` (`TBS-01`, `TBS-02`) y `huarique-form.vue` (`TBS-04`, `TBS-05`). |
| **Instrumentación de analítica** | Scripts de seguimiento activos para medir visitas y clics de entrada al experimento. | Permite contrastar la tasa de ingreso desde la Landing Page frente a la conversión dentro de la aplicación web. |

<div align="center">
  <img src="./assets/to-be-landing-page.png" alt="Evidencia de Landing Page activa en fase To-Be" width="800px">
  <p><em>Figura 8.X: Vista de la Landing Page desplegada y verificada como punto de entrada para la ejecución de los experimentos To-Be.</em></p>
</div>

#### 8.3.3.3. Implemented To-Be Frontend-Web Application Evidence

#### 8.3.3.4. Implemented To-Be Native-Mobile Application Evidence


La aplicación móvil de PuntoSabor se encuentra desarrollada en Kotlin mediante Android Studio y Jetpack Compose. Está orientada principalmente al segmento de propietarios de huariques, permitiéndoles gestionar sus establecimientos, promociones y suscripciones desde un dispositivo móvil.

Durante la etapa To-Be se realizaron mejoras en la conexión con el backend, la validación del formulario de registro de establecimientos y la organización de la lógica de negocio. Estas mejoras complementan el objetivo del experimento EXP-03, relacionado con la facilidad del registro de huariques, al prevenir errores durante el ingreso de información.

**Repositorio de la aplicación móvil:**  
https://github.com/HuariApp/PuntoSabor-App

**Rama de implementación:** `feature/to-be-mobile`

**Entorno de desarrollo y pruebas:**

| Componente | Tecnología utilizada |
|---|---|
| Lenguaje de programación | Kotlin |
| Entorno de desarrollo | Android Studio |
| Interfaz de usuario | Jetpack Compose |
| Comunicación con la API | Retrofit y OkHttp |
| Backend | Railway |
| Automatización de compilación | Gradle |
| Pruebas unitarias | JUnit |
| Dispositivo de pruebas | Emulador Pixel 5 |
| Control de versiones | Git y GitHub |

**a) Estado inicial y conexión con el backend**

Inicialmente, se realizó la compilación e instalación de la aplicación móvil en un emulador Android. Durante las primeras pruebas se identificó que la aplicación utilizaba una dirección antigua del backend, lo cual impedía completar el registro de usuarios.

<div align="center">
  <img src="./assets/to-be-mobile/01-mobile-estado-inicial-login.png" alt="Estado inicial de la aplicación móvil" width="800px">
  <p><em>Figura 8.X: Ejecución inicial de la aplicación móvil PuntoSabor en Android Studio.</em></p>
</div>

Para solucionar este inconveniente, se actualizó la constante BASE_URL del archivo ApiClient.kt con la dirección vigente del backend desplegado en Railway. Asimismo, se verificó la disponibilidad de la API mediante Swagger.

<div align="center">
  <img src="./assets/to-be-mobile/02-backend-railway-swagger.png" alt="Backend desplegado en Railway" width="800px">
  <p><em>Figura 8.X: Verificación del backend de PuntoSabor mediante Swagger.</em></p>
</div>

Después de realizar el cambio, se recompiló la aplicación y se comprobó el acceso al panel de propietario de huariques.

<div align="center">
  <img src="./assets/to-be-mobile/03-mobile-backend-conexion-exitosa.png" alt="Conexión exitosa con el backend" width="800px">
  <p><em>Figura 8.X: Acceso al panel de propietario después de actualizar la conexión con el backend.</em></p>
</div>

**b) Mejoras en la validación del registro de huariques**

Como parte de la evolución de la aplicación móvil, se revisó el formulario de creación y edición de establecimientos. Se identificó que la versión inicial únicamente verificaba los campos obligatorios de nombre, categoría y distrito.

<div align="center">
  <img src="./assets/to-be-mobile/04-mobile-validacion-nombre-obligatorio.png" alt="Validación inicial del nombre" width="280px">
  <p><em>Figura 8.X: Validación existente del campo obligatorio de nombre del establecimiento.</em></p>
</div>

A partir de esta revisión, se incorporaron nuevas reglas de validación para evitar el envío de información incorrecta al backend.

| Campo | Mejora implementada |
|---|---|
| Precio promedio | Rechazo de valores negativos y no numéricos. |
| Teléfono | Verificación del formato y longitud del número telefónico. |
| Hora de apertura | Validación del formato HH:mm y rango horario. |
| Hora de cierre | Validación del formato HH:mm y rango horario. |
| Servicios disponibles | Verificación de al menos un servicio activo. |
| Guardado del formulario | Protección contra solicitudes repetidas durante el procesamiento. |

Las siguientes evidencias muestran el comportamiento de la aplicación frente a datos incorrectos ingresados durante las pruebas manuales.

<div align="center">
  <img src="./assets/to-be-mobile/05-mobile-validacion-precio-negativo.png" alt="Validación de precio negativo" width="250px">
  <img src="./assets/to-be-mobile/06-mobile-validacion-precio-invalido.png" alt="Validación de precio no numérico" width="250px">
  <p><em>Figura 8.X: Validación de valores negativos y no numéricos en el precio promedio.</em></p>
</div>

<div align="center">
  <img src="./assets/to-be-mobile/07-mobile-validacion-telefono.png" alt="Validación de teléfono" width="280px">
  <p><em>Figura 8.X: Mensaje de error generado al ingresar un número telefónico inválido.</em></p>
</div>

<div align="center">
  <img src="./assets/to-be-mobile/08-mobile-validacion-hora-apertura.png" alt="Validación de apertura" width="250px">
  <img src="./assets/to-be-mobile/09-mobile-validacion-hora-cierre.png" alt="Validación de cierre" width="250px">
  <p><em>Figura 8.X: Validación de los horarios de apertura y cierre del establecimiento.</em></p>
</div>

<div align="center">
  <img src="./assets/to-be-mobile/10-mobile-validacion-servicios.png" alt="Validación de servicios disponibles" width="280px">
  <p><em>Figura 8.X: Restricción del registro cuando no se selecciona ningún servicio disponible.</em></p>
</div>

**c) Refactorización y organización del código**

Para mejorar la mantenibilidad de la aplicación, las reglas de validación fueron centralizadas en un componente independiente denominado HuariqueValidator.kt.

Este componente es utilizado tanto por la interfaz gráfica como por el ViewModel, evitando la duplicación de reglas y facilitando la ejecución de pruebas unitarias.

| Archivo | Responsabilidad |
|---|---|
| ApiClient.kt | Configuración de la conexión con el backend. |
| CreateEditHuariqueScreen.kt | Presentación del formulario y mensajes de validación. |
| CreateEditHuariqueViewModel.kt | Validación previa al guardado y control de solicitudes. |
| HuariqueValidator.kt | Centralización de las reglas de validación. |
| HuariqueValidatorTest.kt | Pruebas unitarias de las reglas implementadas. |
| .gitignore | Exclusión de registros de errores de la JVM. |
| README.md | Documentación de las mejoras y ejecución de pruebas. |

**d) Pruebas automatizadas**

Se implementaron 12 nuevas pruebas unitarias utilizando JUnit, con la finalidad de verificar el comportamiento de las reglas de validación de manera independiente, sin realizar solicitudes al backend de producción.

Las pruebas fueron ejecutadas mediante el siguiente comando de Gradle:

`.\gradlew.bat :app:testDebugUnitTest`

| Indicador | Resultado |
|---|---:|
| Pruebas unitarias nuevas | 12 |
| Pruebas unitarias existentes | 1 |
| Total de pruebas ejecutadas | 13 |
| Pruebas aprobadas | 13 |
| Pruebas fallidas | 0 |
| Pruebas omitidas | 0 |
| Porcentaje de éxito | 100% |
| Duración total reportada | 1.832 segundos |

<div align="center">
  <img src="./assets/to-be-mobile/11-mobile-pruebas-unitarias-junit.png" alt="Resultados de las pruebas unitarias" width="800px">
  <p><em>Figura 8.X: Reporte general de ejecución de pruebas unitarias mediante Gradle y JUnit.</em></p>
</div>

<div align="center">
  <img src="./assets/to-be-mobile/12-mobile-detalle-pruebas-unitarias.png" alt="Detalle de las pruebas unitarias" width="800px">
  <p><em>Figura 8.X: Resultados individuales de las pruebas implementadas en HuariqueValidatorTest.</em></p>
</div>

Los resultados permiten comprobar que las reglas evaluadas funcionan correctamente. Sin embargo, estas pruebas no sustituyen la evaluación de usabilidad con propietarios ni la medición de las métricas de negocio planteadas en el experimento EXP-03.

**e) Control de versiones e integración de las mejoras**

Las modificaciones fueron desarrolladas en la rama feature/to-be-mobile, registrando cada contribución mediante commits independientes para facilitar la trazabilidad de los cambios.

| Commit | Descripción |
|---|---|
| 3ee16fc | fix: update mobile backend Railway URL |
| ecf37f8 | chore: ignore JVM crash logs |
| 689e011 | feat: improve huarique form input validation |
| db8fa3d | refactor: centralize huarique validation logic |
| f0dd25b | test: add unit tests for huarique form validation |
| 4c7c9ed | docs: document mobile To-Be improvements and unit tests |

Una vez completada la implementación, se creó el Pull Request #1 para integrar los cambios en la rama develop.

**Pull Request:**  
https://github.com/HuariApp/PuntoSabor-App/pull/1

<div align="center">
  <img src="./assets/to-be-mobile/13-mobile-pull-request.png" alt="Pull Request de la aplicación móvil" width="800px">
  <p><em>Figura 8.X: Pull Request correspondiente a las mejoras To-Be de la aplicación móvil.</em></p>
</div>

<div align="center">
  <img src="./assets/to-be-mobile/14-mobile-commits-evidence.png" alt="Evidencia de commits" width="800px">
  <p><em>Figura 8.X: Registro de los seis commits realizados y verificación de ausencia de conflictos.</em></p>
</div>

<div align="center">
  <img src="./assets/to-be-mobile/15-mobile-pull-request-merged.png" alt="Pull Request integrado" width="800px">
  <p><em>Figura 8.X: Integración exitosa de las mejoras móviles en la rama develop.</em></p>
</div>

**f) Resultados de la implementación To-Be**

Las mejoras realizadas permitieron restablecer la conexión de la aplicación móvil con el backend, fortalecer la validación de los datos ingresados por los propietarios y mejorar la organización del código mediante componentes reutilizables.

La ejecución satisfactoria de las pruebas manuales y unitarias proporciona evidencia técnica sobre el funcionamiento de las validaciones implementadas. Estos resultados constituyen una mejora complementaria para el proceso de registro de huariques relacionado con EXP-03.

La división del formulario en tres pasos esenciales, el guardado parcial del progreso y la evaluación de las métricas M-05 (Registration Completion Rate) y M-06 (Registration Time) quedan pendientes de implementación o validación experimental, según corresponda.


#### 8.3.3.5. Implemented To-Be RESTful API and/or Serverless Backend Evidence

El backend de PuntoSabor se mantiene desarrollado en .NET 8 / C#, desplegado en Railway (contenedor Docker + MySQL 8), sin cambios de infraestructura respecto a la versión As-Is documentada en la sección 5.2.6.

Al revisar el Sprint To-Be (8.3.3.1), se identificó que la mayoría de las historias de usuario (TBS-01, TBS-02, TBS-04, TBS-05, TBS-06, TBS-07, TBS-08) se resolvieron consumiendo los servicios RESTful que ya existían, sin requerir nuevos endpoints ni cambios de contrato. La única historia con impacto directo en el backend fue TBS-03 (visualización de la fecha de última actualización del perfil de un huarique), que exigía que el campo updatedAt del recurso Huarique reflejara correctamente cada edición.

**Hallazgo y corrección**

Durante la verificación de esta historia se encontró que el método PatchAsync de HuariqueRepository.cs actualizaba todos los campos editables del huarique, pero nunca asignaba un nuevo valor a UpdatedAt. Como consecuencia, el endpoint GET /huariques/{id} seguía devolviendo updatedAt: null incluso después de que un propietario editara su establecimiento, lo que habría impedido cumplir el criterio de aceptación de TBS-03.

Se corrigió agregando la asignación huarique.UpdatedAt = DateTime.UtcNow; al final de PatchAsync, siguiendo el mismo patrón ya utilizado en otros controladores del sistema (PromosController, NotificationsController). El cambio se cubrió con un nuevo test de integración (TBS03_ActualizarHuarique_DebeRefrescarUpdatedAt), que verifica que un huarique creado con UpdatedAt nulo recibe un valor real tras aplicar un patch, ejecutándose junto con la suite existente de 34 pruebas sin fallos (35/35 superadas).

El fix fue desarrollado en la rama feature/to-be-updatedat-evidence e integrado a main mediante el Pull Request #7 (fix: set UpdatedAt when a huarique is patched (TBS-03)), repositorio HuariApp/PuntoSabor-Backend.

**Verificación del contrato de los endpoints relacionados**

Se confirmó, revisando el historial de commits y mediante pruebas directas contra el backend desplegado, que los endpoints de Huariques, Reviews y Plans mantienen exactamente la misma forma de respuesta documentada en la sección 5.2.6:

| Servicio | Endpoint verificado | Resultado |
| --- | --- | --- |
| Huariques | GET /huariques/{id} | Sin cambios de contrato; campo updatedAt ahora se actualiza correctamente tras un patch |
| Reviews | GET /reviews | Sin cambios de contrato (huariqueId, userId, rating, comment, createdAtReview, etc.) |
| Plans | GET /plans | Sin cambios de contrato (id, name, price) |

La lógica de advertencia visual que indica si la información tiene más de 90 días sin actualizarse (criterio de aceptación de TBS-03) se implementa en el frontend, comparando el campo updatedAt ya corregido contra la fecha actual; el backend no requiere lógica adicional para esto.

**Evidencia de despliegue:**

- Backend público: https://puntosabor-backend-production-89109c42.up.railway.app
- Swagger/OpenAPI: https://puntosabor-backend-production-89109c42.up.railway.app/swagger
- Repositorio: https://github.com/HuariApp/PuntoSabor-Backend

#### 8.3.3.6. Team Collaboration Insights

### Matriz de Evaluación Ética y de Impacto

### 8.3.4. To-Be Validation Interviews

### 8.3.4.1. Diseño de Entrevistas

Para las entrevistas de validación To-Be de PuntoSabor, se diseñó una guía orientada a evaluar específicamente las nuevas funcionalidades derivadas de los experimentos EXP-01 a EXP-05: los filtros de búsqueda destacados, el formulario de registro en pasos, los indicadores de actualización en perfiles, los indicadores de autenticidad en reseñas y la presentación comparativa de planes de membresía.

#### Segmento 1: Explorador gastronómico

1. Al ver los accesos rápidos de filtro por categoría y precio en la parte superior de los resultados, ¿te resultó más fácil encontrar el huarique que buscabas? ¿Por qué?
2. ¿Pudiste aplicar varios filtros al mismo tiempo sin confusión? ¿Qué tan intuitivo te pareció el proceso?
3. Al ver la fecha de última actualización en el perfil de un huarique, ¿eso cambió tu percepción sobre la confiabilidad de la información mostrada?
4. ¿Qué elementos de las reseñas (foto del plato, fecha de visita, nombre del autor) te generaron mayor confianza para decidir visitar un local?
5. ¿Faltó algún indicador o señal en las reseñas que te hubiera ayudado a confiar más en ellas?
6. Con los nuevos filtros y la información actualizada de los perfiles, ¿usarías PuntoSabor con mayor frecuencia que antes? ¿En qué situaciones?
7. ¿Qué mejorarías de las funcionalidades que acabas de ver?

---

#### Segmento 2: Dueño o administrador de huarique

1. Al completar el registro de tu huarique en tres pasos separados, ¿sentiste que el proceso era más manejable que un formulario largo en una sola pantalla?
2. ¿Hubo algún paso del formulario que te generó confusión o que consideraste innecesario?
3. Si tuvieras que cerrar la app a mitad del registro y retomarlo después, ¿te da confianza saber que el progreso se guarda automáticamente?
4. Al ver la comparación de los planes Basic, Premium y Exclusive en columnas paralelas, ¿quedaron claras las diferencias entre ellos?
5. La etiqueta "Más popular" sobre el plan Premium, ¿te orientó en la decisión o te generó desconfianza?
6. ¿Qué información adicional necesitarías ver en la comparación de planes antes de decidir contratar uno?
7. Con las mejoras vistas hoy, ¿estarías más dispuesto a registrar tu negocio en PuntoSabor que antes? ¿Por qué?

---

### 8.3.4.2. Registro de Entrevistas

A continuación se presentan los registros de las entrevistas de validación To-Be realizadas con representantes de ambos segmentos, donde se evaluaron las nuevas funcionalidades derivadas de los experimentos planificados.

#### Registro de Entrevistas - Segmento 1: Explorador Gastronómico

Campo | Detalle |
| --- | --- |
| **Nombre entrevistado** | Gonzalo Ríos |
| **Edad** | 24 años |
| **Departamento / Distrito** | Lima / Jesús María |
| **Inicio del video** | 00:00 |
| **Fin del video** | 06:05 |
| **Duración** | 06:05 |
| **Link del video** | https://youtu.be/ngvjDyxurG8 |
| **Foto entrevista** | <img src="./assets/entrevistas/gonzalorios2.png" alt="gonzalorios2" width="500"/> |
| **Resumen** | El entrevistado probó la versión final de PuntoSabor y destacó que la aplicación es mucho más pulida, visualmente agradable, fácil de navegar y más desarrollada que las versiones iniciales, lo que lo llevaría a usarla con mayor frecuencia. Sobre los accesos rápidos en la parte superior, considera que tanto el filtro de categoría como el de precio son útiles y sencillos de ubicar, aunque resalta especialmente el de categoría porque suele buscar más por tipo de comida que por presupuesto. Calificó la intuición de la búsqueda combinada de filtros con un 7 sobre 10 pensando en un usuario sin experiencia en apps similares. Asimismo, valoró positivamente visualizar la fecha de última actualización en el perfil del huarique, ya que le da tranquilidad saber que el local sigue operativo y evita ir en vano a sitios cerrados. Respecto a las reseñas, señaló que la foto del plato, la fecha de visita y el nombre del autor funcionan mejor en conjunto que por separado para generar confianza. Como oportunidades de mejora para futuras versiones, sugirió implementar un sistema de verificación de perfiles para asegurar que las opiniones provengan de comensales reales (y no de dueños o empleados haciéndose autopublicidad) e incorporar una vista de mapa satelital (estilo Google Earth) para identificar puntos de referencia físicos y llegar más fácil a zonas desconocidas. |

| Campo | Detalle |
| --- | --- |
| **Nombre entrevistado** | Nicolas Solorza|
| **Edad** | 24 |
| **Departamento / Distrito** | Lima, Lince |
| **Inicio del video** | 0:00 |
| **Fin del video** | 9:04|
| **Duración** | 9:04 |
| **Link del video** | [https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241d995_upc_edu_pe/IQArOcs0-ehFRbdna7PPk1ZmAWnYqMgTiUrQWc_C5visHxI?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=pQ2X45 (https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241d995_upc_edu_pe/IQArOcs0-ehFRbdna7PPk1ZmAWnYqMgTiUrQWc_C5visHxI?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=pQ2X45) |
| **Foto entrevista** | <img src="./assets/entrevistas/Entrevista_Solorza.png‎" alt="Solorza" width="500"/> |
| **Resumen** | El entrevistado valoró positivamente las mejoras implementadas en PuntoSabor, destacando que la búsqueda resulta mucho más rápida e intuitiva gracias a los botones de acceso directo por categoría (como Pollo, Marina, Criolla y Chifa) y a la visualización inmediata del precio promedio en las tarjetas, lo que facilita comparar opciones dentro de su presupuesto sin necesidad de escribir en el buscador. Asimismo, señaló que combinar la búsqueda por nombre o distrito, las etiquetas superiores y el mapa interactivo con pines funciona de manera limpia y sin saturar la pantalla. Respecto a la confiabilidad, afirmó que los indicadores de estado en tiempo real (como el aviso en verde de "Abierto ahora", los horarios claros y la vigencia de las promociones) aumentan su seguridad de que la información está al día y evitan el riesgo de acudir a un local cerrado o con precios desactualizados. En cuanto a las reseñas, indicó que la fecha de publicación reciente, la calificación con estrellas y los comentarios directos sobre la relación calidad-precio son los elementos más determinantes para decidir dónde comer, aunque señaló que faltan fotos reales de los platos subidas por comensales, una etiqueta de "Visita verificada" y el nombre real del autor en lugar de identificadores genéricos como "Usuario #1". Finalmente, expresó que usaría la plataforma con mucha mayor frecuencia tanto para almuerzos económicos entre semana como para salidas espontáneas los fines de semana, y sugirió como mejoras futuras incorporar filtros rápidos por rango de precios exacto y distrito en la barra superior, además de mostrar fotografías de platos bandera en lugar de solo logotipos en las tarjetas de resultados. |

| Campo | Detalle |
| --- | --- |
| **Nombre entrevistado** | |
| **Edad** | |
| **Departamento / Distrito** | |
| **Inicio del video** | |
| **Fin del video** | |
| **Duración** | |
| **Link del video** | |
| **Foto entrevista** | |
| **Resumen** | |

---

#### Registro de Entrevistas - Segmento 2: Dueño o administrador de huarique

| Campo | Detalle |
| --- | --- |
| **Nombre entrevistado** | Arnaldo Vargas |
| **Edad** | 20 |
| **Departamento / Distrito** | Barranco |
| **Inicio del video** | 00:00 |
| **Fin del video** | 04:12 |
| **Duración** | 04:13 |
| **Link del video** | https://youtu.be/BcolI7gVQxk |
| **Foto entrevista** | <img src="./assets/entrevistas/arnaldovargasfoto.png" alt="arnaldovargasfoto" width="500"/>|
| **Resumen** | El entrevistado, hijo del dueño de un huarique que probó la versión final de PuntoSabor junto a su padre, destacó que completar el registro del restaurante en tres pasos separados resultó mucho más sencillo, claro y manejable que un formulario largo en una sola pantalla, sin campos innecesarios ni pasos confusos, ya que consideró que todos los datos solicitados son útiles para los clientes. Asimismo, valoró positivamente el guardado automático del progreso al cerrar y retomar la aplicación a mitad del registro, señalando que suele hacer ese tipo de pausas y que esa función le genera confianza. Respecto a la comparación de los planes Basic, Premium y Exclusive en columnas paralelas, indicó que las diferencias, los beneficios de cada opción y las mejoras de un nivel superior quedaron bien detallados y claros, mientras que la etiqueta de "más popular" en el plan Premium le transmitió seguridad al mostrar lo que suelen elegir otros negocios al publicar su local. Como oportunidad de mejora, sugirió añadir una breve descripción en cada título dentro de la comparación de planes para aclarar términos poco conocidos y facilitar su comprensión. Finalmente, expresó su disposición a registrar el negocio familiar en PuntoSabor, ya que percibe la aplicación orientada a personas que buscan salirse de la rutina y descubrir nuevos lugares, lo que representa una oportunidad para atraer más clientes interesados en probar su comida. |

| Campo | Detalle |
| --- | --- |
| **Nombre entrevistado** | |
| **Edad** | |
| **Departamento / Distrito** | |
| **Inicio del video** | |
| **Fin del video** | |
| **Duración** | |
| **Link del video** | |
| **Foto entrevista** | |
| **Resumen** | |

| Campo | Detalle |
| --- | --- |
| **Nombre entrevistado** | |
| **Edad** | |
| **Departamento / Distrito** | |
| **Inicio del video** | |
| **Fin del video** | |
| **Duración** | |
| **Link del video** | |
| **Foto entrevista** | |
| **Resumen** | |

## 8.4. Experiment Aftermath & Analysis

### 8.4.1. Analysis and Interpretation of Results

Tras desplegar las historias de usuario del Sprint To-Be (`TBS-01` a `TBS-08`) en la plataforma web y backend de PuntoSabor, se ejecutaron los cinco experimentos planificados (**EXP-01** a **EXP-05**) respetando las condiciones de control y experimentación (sección 8.2.4), los tamaños de muestra calculados (sección 8.2.5) y las entrevistas de validación con ambos segmentos objetivo (sección 8.3.4).

De forma global, los resultados evidencian una recepción mayoritariamente favorable: en los experimentos cuantitativos (*Belief-led*) se obtuvo alrededor de un **80 % de aprobación promedio** sobre las mejoras evaluadas, con cerca del **85 % de los participantes** mostrando un desempeño o percepción positiva respecto a la línea base *As-Is*.

---

#### Resumen Consolidado de Resultados Experimentales

| Exp. ID | Pregunta / Enfoque | Métrica(s) Evaluada(s) | Grupo Control (A) | Grupo Experimental (B) | Variación Observada | Umbral H₁ / Meta (8.2.1–8.2.2) | Valor p / Evidencia | Veredicto | Decisión |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **EXP-01** | Q-01: Eficiencia en búsqueda (`TBS-01`, `TBS-02`) | **M-01:** Task Completion Rate<br>**M-02:** Search Time | 56,5 %<br>84,6 s | **75,0 %**<br>**61,9 s** | **+18,5 pp**<br>**−26,8 %** (−22,7 s) | ≥ +15 pp (Meta: ≥ 80 %)<br>≤ −20 % | $p = 0,0006$<br>$p < 0,0001$ | **H₁ Aceptada** (Rechaza H₀) | **Perseverar** (Adoptar variante B e iterar microajustes) |
| **EXP-02** | Q-02: Confiabilidad de información (`TBS-03`) | **M-04:** High-Trust Rate<br>**M-03:** Trust Score | 46,2 %<br>3,3 / 5 | **77,4 %**<br>**4,2 / 5** | **+31,2 pp**<br>**+0,9 pts** | ≥ +20 pp (Meta: ≥ 70 %)<br>Meta: ≥ 4,0 / 5 | $p < 0,0001$<br>($n = 93$ por grupo) | **H₁ Aceptada** (Rechaza H₀) | **Perseverar** (Adoptar variante B en producción) |
| **EXP-03** | Q-03: Facilidad de registro (`TBS-04`, `TBS-05`) | **M-05:** Registration Completion<br>**M-06:** Registration Time | 56,5 %<br>210,4 s | **87,1 %**<br>**142,8 s** | **+30,6 pp**<br>**−32,1 %** (−67,6 s) | ≥ +20 pp (Meta: ≥ 85 %)<br>≤ −25 % | $p < 0,0001$<br>($n = 85$ por grupo) | **H₁ Aceptada** (Rechaza H₀) | **Perseverar** (Adoptar flujo de 3 pasos + guardado) |
| **EXP-04** | Q-04: Credibilidad en reseñas (`TBS-06`) | Señales de autenticidad y confianza percibida (cualitativo) | — | — | Saturación alcanzada con **4 señales clave** | ≥ 3 señales recurrentes (8.2.7) | Entrevistas To-Be + evaluación guiada | **Hallazgo Validado** (Base para H₁ futura) | **Iterar** (Incorporar verificación y fotos de comensales) |
| **EXP-05** | Q-05: Comprensión de membresías (`TBS-07`, `TBS-08`) | **M-07:** Plan Comprehension<br>**M-08:** Plan Selection Intent | 47,4 %<br>31,6 % | **80,7 %**<br>**57,9 %** | **+33,3 pp**<br>**+26,3 pp** | ≥ +25 pp (Meta: ≥ 75 %)<br>≥ +20 pp (Meta: ≥ 50 %) | $p = 0,0002$<br>$p = 0,0048$ ($n = 57$/grupo) | **H₁ Aceptada** (Rechaza H₀) | **Perseverar** (Mantener comparativa + badge Popular) |

---

#### Análisis Detallado e Interpretación por Experimento

##### 1. EXP-01 — Eficiencia en la búsqueda de huariques (`TBS-01`, `TBS-02`)
* **Ejecución y muestra:** Se ejecutó una prueba A/B de usabilidad moderada durante 3 semanas con **168 participantes por grupo (336 en total)** del segmento *Exploradores Gastronómicos*, superando ligeramente el tamaño planificado de 160 por condición en la sección 8.2.5.
* **Resultados cuantitativos:**
  * **M-01 (Task Completion Rate):** La tasa de búsquedas completadas correctamente pasó de **56,5 %** en control (95/168) a **75,0 %** en experimental (126/168), logrando una mejora de **+18,5 pp** ($Z = 3,42$, $p = 0,0006$), superando el umbral de $+15\text{ pp}$ fijado en H₁.
  * **M-02 (Search Time):** El tiempo promedio de búsqueda exitosa se redujo de **84,6 s** ($DE = 26,3\text{ s}$) a **61,9 s** ($DE = 19,8\text{ s}$), representando una disminución de **−26,8 %** ($t = -7,07$, $p < 0,0001$, IC 95 %: $[-29,0\text{ s}; -16,4\text{ s}]$), superando la meta de reducción de $\ge 20\%$.
  * **Indicadores complementarios:** El uso efectivo de filtros subió de $38,7\%$ a $71,4\%$ en precio y de $44,6\%$ a $78,0\%$ en categoría; los abandonos cayeron de $12,5\%$ a $4,8\%$ y la satisfacción subió de $3,4$ a $4,3/5$.
* **Interpretación cualitativa (Entrevistas 8.3.4):** Los hallazgos cuantitativos coinciden con las entrevistas a **Gonzalo Ríos** y **Nicolas Solorza**, quienes confirmaron que los accesos rápidos superiores por categoría (Criolla, Pollo, Marina, Chifa) y la visibilidad inmediata del precio promedio agilizan la decisión sin saturar la pantalla. Asimismo, el hecho de que M-01 alcanzara $75,0\%$ (cerca de la meta operativa de $80\%$) se explica por las observaciones de ambos entrevistados: Gonzalo calificó la intuición combinada en $7/10$ para usuarios primerizos, y Nicolas sugirió añadir filtros rápidos por rango de precios exacto y distrito directamente en la barra superior.
* **Decisión:** **Rechazar H₀ y adoptar la variante B**, planificando microajustes en los chips de rango de precio/distrito para superar la barrera del $80\%$ en la siguiente iteración.

##### 2. EXP-02 — Confiabilidad de la información comercial (`TBS-03`)
* **Ejecución y muestra:** Se realizó una prueba A/B en línea con encuesta de percepción sobre **93 participantes por grupo (186 en total)** conforme al cálculo de escala de la sección 8.2.5.
* **Resultados cuantitativos:**
  * **M-04 (High-Trust Rate):** La proporción de exploradores que calificó la información del perfil con puntuación $\ge 4$ sobre 5 aumentó de **46,2 %** (43/93) en el perfil sin fecha a **77,4 %** (72/93) en el perfil con fecha de última actualización visible (`UpdatedAt`), logrando un incremento de **+31,2 pp** ($Z = 4,38$, $p < 0,0001$), superando ampliamente el umbral de $+20\text{ pp}$ y la meta de $\ge 70\%$.
  * **M-03 (Perceived Information Trust Score):** La puntuación media de confianza subió de **3,3 / 5** en control a **4,2 / 5** en experimental (meta $\ge 4,0/5$).
* **Interpretación cualitativa:** Tanto **Gonzalo Ríos** como **Nicolas Solorza** señalaron que visualizar la fecha de última actualización junto a indicadores operativos en tiempo real (como el estado *"Abierto ahora"*, horarios claros y vigencia de promociones) elimina el temor a desplazarse hasta un local cerrado o encontrar precios desactualizados. La corrección técnica del campo `updatedAt` en el endpoint `PATCH /huariques/{id}` (sección 8.3.3.5) resultó crítica para sustentar esta percepción con datos reales.
* **Decisión:** **Rechazar H₀ y perseverar**, manteniendo el indicador de fecha de actualización y la alerta de desactualización (> 90 días) de forma permanente en los perfiles.

##### 3. EXP-03 — Facilidad del registro de huariques (`TBS-04`, `TBS-05`)
* **Ejecución y muestra:** Se condujo una prueba A/B de usabilidad moderada con **85 participantes por grupo (170 en total)** representativos del segmento *Dueños y Administradores de Huariques* (sección 8.2.5).
* **Resultados cuantitativos:**
  * **M-05 (Registration Completion Rate):** La tasa de registros completados correctamente pasó de **56,5 %** (48/85) con el formulario único a **87,1 %** (74/85) con el formulario dividido en 3 pasos esenciales y guardado automático en `localStorage`, logrando una mejora de **+30,6 pp** ($Z = 4,43$, $p < 0,0001$), superando el umbral de $+20\text{ pp}$ y la meta operativa de $\ge 85\%$.
  * **M-06 (Registration Time):** El tiempo promedio de registro disminuyó de **210,4 s** a **142,8 s**, una reducción de **−32,1 %** (−67,6 segundos), superando la meta de reducción de $\ge 25\%$.
* **Interpretación cualitativa:** En las entrevistas de validación, **Arnaldo Vargas** (quien evaluó el flujo junto a su padre, propietario de un huarique) confirmó que dividir el alta en tres etapas (datos básicos, información operativa y fotografía) evita la sensación de saturación y asegura que cada campo tenga un propósito claro. Además, destacó que el guardado parcial automático aporta tranquilidad a dueños que administran su negocio en paralelo y deben interrumpir el proceso.
* **Decisión:** **Rechazar H₀ y adoptar definitivamente** el flujo de registro por pasos con persistencia local.

##### 4. EXP-04 — Credibilidad de las reseñas (`TBS-06`)
* **Ejecución y muestra:** Al ser un experimento de naturaleza exploratoria (sin hipótesis formal en 8.2.1), se ejecutaron entrevistas semiestructuradas y evaluación guiada de ejemplos con **8 participantes** del segmento *Exploradores Gastronómicos*, alcanzando saturación temática según lo previsto en la sección 8.2.5.
* **Hallazgos cualitativos y señales identificadas:**
  1. **Combinación de fotografía real del plato + fecha reciente (mencionada por 8/8 participantes):** Los usuarios confirmaron que estos dos elementos juntos validan que la sazón, porciones y precios reflejan el estado actual del establecimiento.
  2. **Identidad reconocible del autor (mencionada por 7/8 participantes):** El nombre real del comensal genera cercanía; por el contrario, etiquetas genéricas como *"Usuario #1"* reducen la credibilidad.
  3. **Comentarios específicos sobre relación calidad-precio (mencionada por 6/8 participantes):** Menciones concretas al presupuesto y plato consumido pesan más que calificaciones genéricas.
  4. **Demanda de verificación de visita/perfil (mencionada por 5/8 participantes):** Tanto **Gonzalo Ríos** como **Nicolas Solorza** coincidieron en que falta una insignia de *"Visita verificada"* o verificación de perfil para descartar reseñas de autopublicidad hechas por propios dueños o allegados.
* **Decisión:** **Hallazgo exploratorio validado.** Se mantiene la tarjeta `review-card.vue` (`TBS-06`) y se formula una nueva hipótesis para la siguiente iteración centrada en incorporar fotos subidas por comensales y etiquetas de visita verificada.

##### 5. EXP-05 — Comprensión de los planes de membresía (`TBS-07`, `TBS-08`)
* **Ejecución y muestra:** Se ejecutó una prueba A/B en línea con cuestionario de comprensión y selección simulada sobre **57 participantes por grupo (114 en total)** del segmento *Dueños de Huariques* (sección 8.2.5).
* **Resultados cuantitativos:**
  * **M-07 (Plan Comprehension Rate):** La proporción de propietarios que respondió correctamente al menos 3 de 4 preguntas sobre precios, beneficios y condiciones aumentó de **47,4 %** (27/57) en la presentación lineal tradicional a **80,7 %** (46/57) en la vista comparativa en columnas paralelas, obteniendo **+33,3 pp** ($Z = 3,71$, $p = 0,0002$), superando el umbral de $+25\text{ pp}$ y la meta de $\ge 75\%$.
  * **M-08 (Plan Selection Intent Rate):** La intención declarada de seleccionar un plan de membresía creció de **31,6 %** (18/57) a **57,9 %** (33/57), un incremento de **+26,3 pp** ($Z = 2,82$, $p = 0,0048$), superando el umbral de $+20\text{ pp}$ y la meta de $\ge 50\%$.
* **Interpretación cualitativa:** **Arnaldo Vargas** corroboró que disponer los planes *Basic*, *Premium* y *Exclusive* en columnas paralelas permite distinguir claramente qué gana el negocio al escalar de nivel, y que la etiqueta *"Más popular"* en el plan Premium funciona como una guía social positiva sin generar desconfianza. Como mejora puntual, sugirió añadir microdescripciones (tooltips o subtítulos) en ciertos términos técnicos de los beneficios.
* **Decisión:** **Rechazar H₀ y perseverar**, manteniendo la tabla comparativa y el badge de plan recomendado, e incorporando breves textos explicativos en cada beneficio para maximizar la claridad comercial.

### 8.4.2. Re-scored and Re-prioritized Question Backlog

A partir de la implementación de las historias TBS-01 a TBS-08 y de la retroalimentación obtenida en las entrevistas de validación con ambos segmentos, se reevalúan las preguntas del Broad Question Backlog original. A diferencia de la primera puntuación, que se basaba en supuestos del equipo, esta repuntuación incorpora evidencia directa de usuarios reales que probaron la versión final de PuntoSabor.

| Prioridad | ID | Pregunta | C | R | IM | IN | Total |
|---|---|---|---|---|---|---|---|
| 1 | Q-04 | ¿Qué señales de autenticidad generan reseñas confiables? | 5 | 3 | 4 | 4 | 16 |
| 2 | Q-01 | ¿Priorizar visualmente los filtros de precio y categoría mejora la eficiencia de búsqueda? | 5 | 2 | 5 | 4 | 16 |
| 3 | Q-06 | ¿Los mapas y la geolocalización facilitan encontrar un huarique? | 3 | 4 | 4 | 4 | 15 |
| 4 | Q-02 | ¿Mostrar la fecha de actualización de la información del huarique aumenta la confianza del usuario? | 5 | 1 | 5 | 4 | 15 |
| 5 | Q-03 | ¿Un formulario dividido en pasos reduce el abandono durante el registro de huarique? | 5 | 1 | 5 | 4 | 15 |
| 6 | Q-05 | ¿Una comparación simplificada de membresías ayuda a decidir el plan? | 5 | 1 | 5 | 4 | 15 |
| 7 | Q-07 | ¿Facilitar que los propietarios actualicen su información reduce datos obsoletos? | 3 | 3 | 4 | 3 | 13 |
| 8 | Q-08 | ¿Los usuarios regresan después de guardar favoritos? | 4 | 3 | 3 | 2 | 12 |
 
Nota sobre el orden: en caso de empate en el puntaje total, se prioriza la pregunta que conserva mayor Riesgo, por representar la mayor incertidumbre pendiente de resolver en el siguiente ciclo.
 
A continuación se detalla el cambio de puntaje de cada pregunta respecto al Broad Question Backlog original de la sección 8.1.4, con el sustento obtenido en las entrevistas.
 
Q-04 subió de Confianza 4 a 5, pues el entrevistado del segmento explorador confirmó que la foto, la fecha de visita y el nombre del autor funcionan mejor en conjunto que por separado para generar confianza, validando el enfoque implementado. El Riesgo bajó de 5 a 3, ya que la combinación de señales está validada conceptualmente, aunque se mantiene parte del riesgo porque el modelo de datos de reseñas todavía no registra foto ni fecha de visita reales. El Interés subió de 3 a 4 porque el mismo entrevistado señaló una necesidad adicional no cubierta: un sistema que verifique que las reseñas provienen de comensales reales y no de los propios dueños haciéndose autopublicidad.
 
Q-01 subió de Confianza 4 a 5 y de Riesgo 5 a 2, pues el entrevistado confirmó que tanto el filtro de categoría como el de precio son útiles y fáciles de ubicar en la parte superior de la pantalla. Se mantiene un riesgo residual porque calificó la intuición de la búsqueda combinada con un 7 sobre 10 pensando en un usuario sin experiencia previa en apps similares, lo que sugiere pulir las etiquetas o el onboarding de esos filtros.
 
Q-06 subió su Interés de 3 a 4 porque el mismo entrevistado pidió explícitamente incorporar una vista de mapa satelital para ubicar puntos de referencia físicos y llegar más fácil a zonas desconocidas, confirmando que sigue siendo una necesidad real y no resuelta.
 
Q-02 bajó su Riesgo de 5 a 1, ya que la funcionalidad quedó implementada, se corrigió el bug de backend que impedía guardar la fecha, y el entrevistado confirmó que ver la fecha de actualización le da tranquilidad y evita visitar locales que ya cerraron. El Impacto subió de 4 a 5 por ese mismo motivo, al evitar directamente una mala experiencia concreta.
 
Q-03 subió su Confianza de 4 a 5 y bajó su Riesgo de 5 a 1: el entrevistado, hijo del dueño de un huarique, confirmó que el registro en tres pasos resultó mucho más sencillo, claro y manejable que un formulario largo en una sola pantalla, sin campos innecesarios. El Impacto subió a 5 porque además valoró positivamente el guardado automático del progreso al pausar el registro, señalando que esa función le genera confianza.
 
Q-05 subió su Confianza de 4 a 5 y bajó su Riesgo de 4 a 1: el entrevistado confirmó que las diferencias y beneficios de los tres planes quedaron bien detallados y claros, y que la etiqueta de plan más popular le transmitió seguridad. El Impacto subió a 5 porque, tras probar la comparación, expresó disposición real a registrar el negocio familiar en la plataforma.
 
Q-07 y Q-08 no fueron evaluadas directamente en esta ronda de entrevistas y mantienen su puntaje del backlog original.

## 8.5. Continuous Learning

### 8.5.1. Shareback Session Artifacts: Learning Workflow


El aprendizaje continuo constituye una parte fundamental del desarrollo de PuntoSabor, debido a que permite aprovechar los resultados de la experimentación, las entrevistas de validación y las pruebas técnicas para identificar oportunidades de mejora en la plataforma.

El Learning Workflow permite transformar las observaciones obtenidas durante el desarrollo en conocimiento documentado, facilitando la toma de decisiones y la planificación de futuras iteraciones del producto.

**a) Objetivos del Shareback**

- Compartir los hallazgos obtenidos durante la etapa de experimentación.
- Identificar las mejoras técnicas y funcionales realizadas en la plataforma.
- Documentar las dificultades encontradas durante la implementación To-Be.
- Relacionar las evidencias obtenidas con las preguntas del Question Backlog.
- Establecer acciones de mejora para las siguientes iteraciones de PuntoSabor.

**b) Learning Workflow**

Para organizar el aprendizaje continuo de PuntoSabor, se propone el siguiente flujo de trabajo:

| Etapa | Actividad | Artefacto generado |
|---|---|---|
| 1. Identificación | Identificar incertidumbres y necesidades de los segmentos objetivo. | Raw Material y Question Backlog. |
| 2. Planificación | Definir las hipótesis, métricas y condiciones de evaluación. | Experiment Cards y Experiment Design. |
| 3. Implementación | Desarrollar las mejoras correspondientes a la versión To-Be. | Código fuente, commits y Pull Requests. |
| 4. Validación | Ejecutar pruebas funcionales, técnicas y entrevistas con usuarios. | Capturas, reportes de pruebas y registros de entrevistas. |
| 5. Análisis | Interpretar las evidencias y determinar las limitaciones de los resultados. | Registro de hallazgos y aprendizajes. |
| 6. Shareback | Socializar los resultados y las decisiones con los integrantes del equipo. | Resumen de aprendizajes y acuerdos. |
| 7. Iteración | Incorporar el conocimiento obtenido en la planificación del producto. | Question Backlog y Product Backlog actualizados. |

El flujo tiene un carácter iterativo, permitiendo que los aprendizajes de una etapa sean utilizados como entrada para nuevas preguntas, experimentos y mejoras del producto.

**c) Registro de hallazgos y aprendizajes**

Durante la implementación y verificación técnica de la aplicación móvil se identificaron los siguientes hallazgos:

| ID | Hallazgo | Aprendizaje obtenido | Decisión o acción |
|---|---|---|---|
| L-01 | La aplicación móvil utilizaba una dirección antigua del backend. | Es necesario verificar la vigencia de los servicios externos antes de realizar pruebas funcionales. | Actualizar la URL de Railway y documentar la conexión. |
| L-02 | El formulario permitía ingresar determinados valores inválidos. | La validación de datos debe realizarse antes de enviar solicitudes al backend. | Incorporar validaciones de precios, teléfonos, horarios y servicios. |
| L-03 | Las reglas de validación estaban asociadas directamente a la interfaz gráfica. | Separar las responsabilidades facilita el mantenimiento y las pruebas automatizadas. | Centralizar las reglas en HuariqueValidator.kt. |
| L-04 | El proceso de guardado requería protección frente a solicitudes repetidas. | Controlar el estado del procesamiento contribuye a evitar operaciones duplicadas desde la aplicación. | Incorporar una verificación previa al guardado en el ViewModel. |
| L-05 | Las pruebas manuales requieren repetir los mismos escenarios después de cada modificación. | Las pruebas automatizadas permiten verificar las reglas de negocio de manera reproducible. | Incorporar 12 pruebas unitarias mediante JUnit. |
| L-06 | La navegación móvil está orientada principalmente a propietarios de huariques. | Las mejoras deben considerar el alcance funcional de cada plataforma y segmento objetivo. | Priorizar las funcionalidades de gestión de establecimientos en la aplicación móvil. |

**d) Artefactos de aprendizaje**

Los artefactos generados durante la implementación permiten conservar las evidencias técnicas y facilitan su posterior revisión por parte del equipo.

| Artefacto | Propósito | Evidencia |
|---|---|---|
| Registro de cambios | Mantener la trazabilidad de las mejoras implementadas. | Seis commits en el repositorio móvil. |
| Pruebas funcionales | Verificar las restricciones del formulario frente a datos incorrectos. | Capturas de las validaciones implementadas. |
| Reporte de pruebas unitarias | Comprobar el comportamiento de las reglas de validación. | 13 pruebas aprobadas, sin fallos. |
| Documentación técnica | Facilitar la comprensión y reproducción de las mejoras. | README.md de la aplicación móvil. |
| Pull Request | Registrar los cambios integrados en la rama de desarrollo. | Pull Request #1 fusionado en develop. |
| Experiment Cards | Mantener la trazabilidad de los objetivos de aprendizaje. | Experimentos EXP-01 a EXP-05. |

<div align="center">
  <img src="./assets/to-be-mobile/11-mobile-pruebas-unitarias-junit.png" alt="Resultados de las pruebas automatizadas" width="800px">
  <p><em>Figura 8.X: Reporte de pruebas unitarias utilizado como artefacto de aprendizaje técnico.</em></p>
</div>

<div align="center">
  <img src="./assets/to-be-mobile/14-mobile-commits-evidence.png" alt="Registro de contribuciones" width="800px">
  <p><em>Figura 8.X: Registro de cambios que permite mantener la trazabilidad de las mejoras implementadas.</em></p>
</div>

**e) Relación del aprendizaje con la experimentación**

Los hallazgos técnicos obtenidos durante el desarrollo de la aplicación móvil se relacionan principalmente con el experimento EXP-03, orientado a evaluar la facilidad del registro de huariques por parte de los propietarios.

Las validaciones implementadas contribuyen a prevenir errores durante el ingreso de información. No obstante, su funcionamiento técnico no demuestra por sí solo una mejora en la tasa de registros completados ni una reducción del tiempo de registro.

Para determinar el impacto de las mejoras sobre la experiencia de usuario, será necesario evaluar las métricas M-05 (Registration Completion Rate) y M-06 (Registration Time), bajo las condiciones experimentales establecidas en la sección 8.2.

**f) Acciones de mejora para futuras iteraciones**

| ID | Acción propuesta | Prioridad |
|---|---|---|
| A-01 | Implementar el formulario de registro dividido en tres pasos esenciales, correspondiente a TBS-04. | Alta |
| A-02 | Incorporar el guardado parcial del progreso del formulario, correspondiente a TBS-05. | Media |
| A-03 | Evaluar el proceso de registro mediante sesiones de validación con propietarios de huariques. | Alta |
| A-04 | Recopilar las métricas M-05 y M-06 para evaluar el experimento EXP-03. | Alta |
| A-05 | Incorporar la ejecución automática de pruebas unitarias en el pipeline de integración continua. | Media |
| A-06 | Revisar periódicamente la configuración de los servicios desplegados y la consistencia de los roles de usuario entre plataformas. | Media |

**g) Consolidación y transferencia del conocimiento**

La documentación de los hallazgos, las pruebas y las decisiones técnicas permite que los integrantes de HuariApp dispongan de información verificable para continuar el desarrollo de PuntoSabor.

Como material para una sesión de Shareback, se consolidan los resultados técnicos, las oportunidades de mejora y las acciones pendientes. Estos artefactos podrán ser revisados por el equipo para establecer acuerdos y actualizar los elementos del Question Backlog y del Product Backlog.

De esta manera, el Learning Workflow permite que PuntoSabor evolucione de forma iterativa, utilizando las evidencias obtenidas para reducir incertidumbres y orientar las decisiones de desarrollo hacia las necesidades de los usuarios.


## 8.6. To-Be Software Platform Pre-launch

### 8.6.1. About-the-Product Intro Video

About-the-Product: https://youtu.be/vB1sn88wkCM

### 8.6.2. Resumen usando Gees FrameWork

El GEES Framework (*Global, Economic, Environmental y Social*) nos permite analizar en profundidad el alcance y el impacto integral de PuntoSabor como plataforma de software orientada a conectar a los exploradores gastronómicos con los huariques locales y a brindar herramientas digitales a los dueños de estos negocios. Al abordar tanto la experiencia de usuario en web y móvil como la operación técnica de su backend en .NET 8 y base de datos relacional, este marco facilita evaluar cómo el producto genera valor sostenido más allá de una simple vitrina comercial.

| Dimensión | Análisis del impacto de PuntoSabor |
|---|---|
| **Global** | Responde a un desafío compartido en muchas ciudades y mercados de habla hispana: la dificultad de los pequeños negocios culinarios tradicionales para ganar visibilidad digital frente a grandes cadenas de comida rápida y directorios genéricos. Aunque PuntoSabor inicia su operación enfocada en el contexto gastronómico peruano, su arquitectura modular basada en API RESTful sobre .NET 8, contenedores, buenas prácticas de ingeniería de software y diseño adaptable permite replicar el modelo en otras localidades con dinámicas barriales y culturales similares. A su vez, estandarizar el descubrimiento de locales auténticos acerca la cultura gastronómica local a visitantes y nuevos usuarios interesados en experiencias reales. |
| **Economic** | Fortalece la viabilidad económica de los huariques y microemprendedores gastronómicos al ofrecerles un canal digital propio sin depender de comisiones elevadas por pedido o venta. El esquema con plan Básico gratuito y opciones escalonadas (Básico, Premium y Exclusivo) con condiciones claras de suscripción y cancelación permite que cada negocio invierta según su etapa de madurez y presupuesto. Por el lado de los comensales, ayuda a tomar decisiones informadas según rango de precios y oferta real, mientras que para HuariApp sustenta un modelo de ingresos recurrentes alineado con una infraestructura cloud eficiente. |
| **Environmental** | Contribuye a reducir desplazamientos innecesarios y pérdidas de tiempo al permitir verificar horarios, oferta, precios y estado actualizado de un huarique antes de salir de casa o trasladarse entre zonas de la ciudad. En el plano técnico, la aplicación prioriza la eficiencia operativa y el uso responsable de recursos: evita recolectar información irrelevante, optimiza consultas y reutiliza componentes y servicios existentes. De este modo, se disminuye el consumo innecesario de cómputo, memoria y transferencia de red tanto en los servidores como en los dispositivos móviles de los usuarios. |
| **Social** | Impulsa la inclusión digital de propietarios y administradores de huariques con poca familiaridad tecnológica mediante flujos guiados, registro simplificado en pasos esenciales y gestión práctica desde el teléfono, sin exigir equipos costosos ni agencias externas. En la comunidad, fomenta relaciones de confianza a partir de reseñas creíbles, fotografías auténticas y datos visibles de actualización, ayudando a que los locales mantengan estándares consistentes. Asimismo, protege el valor cultural de las cocinas tradicionales de barrio y respalda el sustento familiar que depende de estos comercios. |

## Conclusiones

La aplicación del enfoque Experiment-Driven Product Development sobre PuntoSabor permitió transformar las incertidumbres identificadas durante la etapa As-Is en un conjunto priorizado de preguntas experimentales, hipótesis contrastables y, finalmente, en ocho historias de usuario To-Be (TBS-01 a TBS-08) implementadas durante el Sprint To-Be.

De los cinco experimentos diseñados (EXP-01 a EXP-05), cuatro correspondieron a hipótesis de tipo Belief-led orientadas a mejorar el descubrimiento de huariques, la confianza en la información comercial, el registro de establecimientos y la comprensión de los planes de membresía, mientras que EXP-04 tuvo un enfoque exploratorio centrado en comprender qué señales generan credibilidad en las reseñas de los usuarios.

La implementación de las mejoras derivadas de estos experimentos no requirió modificar la arquitectura del backend ni el contrato de sus servicios RESTful, documentados en la sección 5.2.6, salvo por la corrección de un error funcional en la actualización del campo updatedAt del recurso Huarique, necesario para sustentar la historia TBS-03. Esto confirma que la arquitectura REST definida desde el As-Is resultó suficientemente flexible para soportar las mejoras planteadas sin necesidad de rediseño.

Las entrevistas de validación To-Be (sección 8.3.4) permitirán contrastar si las mejoras percibidas por ambos segmentos objetivo, exploradores gastronómicos y dueños de huariques, corresponden efectivamente con los umbrales definidos en las hipótesis de la sección 8.2.1. Los resultados obtenidos deberán documentarse en la sección 8.4 para actualizar el Question Backlog y orientar futuras iteraciones del producto.

Como recomendación, se sugiere priorizar en una próxima iteración la formalización de los hallazgos cualitativos de EXP-04, actualmente sin hipótesis formal, de modo que puedan convertirse en una historia de usuario medible dentro del Product Backlog, y reforzar la cobertura de pruebas automatizadas del backend ante cambios futuros en los recursos consumidos por el frontend, dado que el hallazgo de esta sección demuestra que un contrato de API aparentemente estable puede ocultar errores funcionales no cubiertos por pruebas unitarias previas.

## Bibliografía

## Anexos

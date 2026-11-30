<div align="center">

<img src="assets/upc_logo.png" alt="UPC Logo" width="120"/>

Universidad Peruana de Ciencias Aplicadas

Carrera de Ingeniería de Software

**1ASI0732 — Diseño de Experimentos de Ingeniería de Software**

**Sección / NRC: 9082**

**Final Project Documentation Report**

# Informe Trabajo Final

**Docente:** Juan Fernando Ysen Paiba

**Equipo:** Aether System

**Proyecto:** KairoLabs

| Código | Apellidos y nombres |
| :--- | :--- |
| U202319440 | Mallqui Vilca, Dhilsen Armil |
| U202415638 | Diaz Mendoza, Sebastian Victor Andre |
| U202210787 | Ramirez Escalante, Carlo Patricio |
| U20221G185 | Oblitas Alcalde, Rodrigo |
| U202313419 | Dinklange Arevalo, Sandro |

**Ciclo académico 2026-20**

**Noviembre 2026**

</div>

<div style="page-break-after: always;"></div>

# Registro de Versiones del Informe

<div align="center">

| Versión | Fecha | Equipo | Cambios principales |
| :---: | :---: | :---: | :---: |
| 1.0 — TB1 (Sprint Review) | 06/09/2026 | Aether System | Avance de capítulos I–V: introducción, investigación, requisitos, diseño e implementación inicial; conclusiones, bibliografía y anexos preliminares. |
| 2.0 — TP1 (Stage Review) | 05/10/2026 | Aether System | Actualización de capítulos III y V; avance de pruebas 6.1 y de CI, entrega y despliegue continuo 7.1–7.3; conclusiones, bibliografía y anexos. |
| 3.0 — TB2 (Sprint Review) | 13/11/2026 | Aether System | Desarrollo de capítulos VI–VII y avance del VIII: planificación y diseño experimental (8.1–8.2), historias y backlog To-Be (8.3.1–8.3.2); mejoras de capítulos previos. |
| 4.0 — TF1 (Release Review / Trabajo Final) | 25/11/2026 | Aether System | Consolidación de capítulos I–VIII; ciclo To-Be y validación (8.3), análisis (8.4), aprendizaje (8.5) y pre-lanzamiento (8.6); conclusiones, recomendaciones, Video About-the-Team, bibliografía y anexos, con los pendientes identificados en cada sección. |
| 4.1 — TF1 (corrección documental) | 29/11/2026 | Aether System | Revisión documental de capítulos I, II y VI; conciliación de evidencia histórica y local; Student Outcome por TB1, TP1, TB2 y TF1 y corrección de este registro. |

</div>

## Project Report Collaboration Insights

**Organización:** Aether System en GitHub — https://github.com/1ASI0732-2620-9082-Aether-System

**Repositorio del informe:** KairoLabs-Project-Report — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report

<div align="center">

| Integrante | GitHub | Principales aportes al proyecto |
| :---: | :---: | :---: |
| Mallqui Vilca, Dhilsen Armil | Dhilsen18 — https://github.com/Dhilsen18 | Estructura del informe, capítulos III y mejoras de la Landing Page y Web Application. |
| Diaz Mendoza, Sebastian Victor Andre | DiazDeveloper — https://github.com/DiazDeveloper | Capítulo I, entrevistas del capítulo II y actualización de los capítulos IV y V. |
| Ramirez Escalante, Carlo Patricio | Carlo211 — https://github.com/Carlo211 | Diseño del producto, perfil del equipo y revisión de integración del capítulo IV. |
| Oblitas Alcalde, Rodrigo | Darkdren — https://github.com/Darkdren | Primer incremento de la aplicación móvil y perfil del equipo. |
| Dinklange Arevalo, Sandro | Sandro0406 — https://github.com/Sandro0406 | Capítulos I, II y V; evidencias de implementación y documentación de la API. |

</div>

**Ramas del Proyecto (GitFlow):**

- `main`
- `develop`
- `feature/introduction`
- `feature/chapter-I`
- `feature/chapter-II`
- `feature/chapter-III`
- `feature/chapter-IV`
- `feature/chapter-V`
- `feature/chapter-VI`
- `feature/chapter-VII`
- `feature/chapter-VIII`
- `feature/conclusions`
- `feature/bibliography`
- `feature/anexos`

Las capturas y el detalle de colaboración del Sprint 1 están en 5.2.8. Team Collaboration Insights — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/51-chapter-V-implementation.md#528-team-collaboration-insights.

<div style="page-break-after: always;"></div>

# Contenido

- Student Outcome: https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/01-student-outcome.md

## Capítulo I: Introducción

https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/11-chapter-I-introduction.md

- 1.1. Startup Profile — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/11-chapter-I-introduction.md#11-startup-profile
  - 1.1.1. Descripción de la Startup — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/11-chapter-I-introduction.md#111-descripción-de-la-startup
  - 1.1.2. Perfiles de integrantes del equipo — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/11-chapter-I-introduction.md#112-perfiles-de-integrantes-del-equipo
- 1.2. Solution Profile — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/11-chapter-I-introduction.md#12-solution-profile
  - 1.2.1. Antecedentes y problemática — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/11-chapter-I-introduction.md#121-antecedentes-y-problemática
  - 1.2.2. Lean UX Process — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/11-chapter-I-introduction.md#122-lean-ux-process
    - 1.2.2.1. Lean UX Problem Statements — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/11-chapter-I-introduction.md#1221-lean-ux-problem-statements
    - 1.2.2.2. Lean UX Assumptions — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/11-chapter-I-introduction.md#1222-lean-ux-assumptions
    - 1.2.2.3. Lean UX Hypothesis Statements — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/11-chapter-I-introduction.md#1223-lean-ux-hypothesis-statements
    - 1.2.2.4. Lean UX Canvas — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/11-chapter-I-introduction.md#1224-lean-ux-canvas
- 1.3. Segmentos objetivo — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/11-chapter-I-introduction.md#13-segmentos-objetivo

## Capítulo II: Requirements Elicitation & Analysis

https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/21-chapter-II-requirements.md

- 2.1. Competidores — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/21-chapter-II-requirements.md#21-competidores
  - 2.1.1. Análisis competitivo — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/21-chapter-II-requirements.md#211-análisis-competitivo
  - 2.1.2. Estrategias y tácticas frente a competidores — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/21-chapter-II-requirements.md#212-estrategias-y-tácticas-frente-a-competidores
- 2.2. Entrevistas — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/21-chapter-II-requirements.md#22-entrevistas
  - 2.2.1. Diseño de entrevistas — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/21-chapter-II-requirements.md#221-diseño-de-entrevistas
  - 2.2.2. Registro de entrevistas — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/21-chapter-II-requirements.md#222-registro-de-entrevistas
  - 2.2.3. Análisis de entrevistas — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/21-chapter-II-requirements.md#223-análisis-de-entrevistas
- 2.3. Needfinding — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/21-chapter-II-requirements.md#23-needfinding
  - 2.3.1. User Personas — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/21-chapter-II-requirements.md#231-user-personas
  - 2.3.2. User Task Matrix — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/21-chapter-II-requirements.md#232-user-task-matrix
  - 2.3.3. User Journey Mapping — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/21-chapter-II-requirements.md#233-user-journey-mapping
  - 2.3.4. Empathy Mapping — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/21-chapter-II-requirements.md#234-empathy-mapping
  - 2.3.5. As-is Scenario Maps — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/21-chapter-II-requirements.md#235-as-is-scenario-maps
- 2.4. Ubiquitous Language — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/21-chapter-II-requirements.md#24-ubiquitous-language

## Capítulo III: Requirements Specification

https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/31-chapter-III-specifications.md

- 3.1. To-Be Scenario Mapping — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/31-chapter-III-specifications.md#31-to-be-scenario-mapping
  - 3.1.1. Segmento 1 — Luis Mendoza (personal operativo) — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/31-chapter-III-specifications.md#311-segmento-1--luis-mendoza-personal-operativo
  - 3.1.2. Segmento 2 — Omar Ruiz (gestor farmacéutico) — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/31-chapter-III-specifications.md#312-segmento-2--omar-ruiz-gestor-farmacéutico
- 3.2. User Stories — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/31-chapter-III-specifications.md#32-user-stories
- 3.3. Product Backlog — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/31-chapter-III-specifications.md#33-product-backlog
- 3.4. Impact Mapping — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/31-chapter-III-specifications.md#34-impact-mapping

## Capítulo IV: Product Design

https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/41-chapter-IV-design.md

- 4.1. Style Guidelines — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/41-chapter-IV-design.md#41-style-guidelines
  - 4.1.1. General Style Guidelines — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/41-chapter-IV-design.md#411-general-style-guidelines
  - 4.1.2. Web Style Guidelines — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/41-chapter-IV-design.md#412-web-style-guidelines
  - 4.1.3. Mobile Style Guidelines — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/41-chapter-IV-design.md#413-mobile-style-guidelines
    - 4.1.3.1. iOS Mobile Style Guidelines — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/41-chapter-IV-design.md#4131-ios-mobile-style-guidelines
    - 4.1.3.2. Android Mobile Style Guidelines — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/41-chapter-IV-design.md#4132-android-mobile-style-guidelines
- 4.2. Information Architecture — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/41-chapter-IV-design.md#42-information-architecture
  - 4.2.1. Organization Systems — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/41-chapter-IV-design.md#421-organization-systems
  - 4.2.2. Labeling Systems — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/41-chapter-IV-design.md#422-labeling-systems
  - 4.2.3. SEO Tags and Meta Tags — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/41-chapter-IV-design.md#423-seo-tags-and-meta-tags
  - 4.2.4. Searching Systems — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/41-chapter-IV-design.md#424-searching-systems
  - 4.2.5. Navigation Systems — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/41-chapter-IV-design.md#425-navigation-systems
- 4.3. Landing Page UI Design — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/41-chapter-IV-design.md#43-landing-page-ui-design
  - 4.3.1. Landing Page Wireframe — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/41-chapter-IV-design.md#431-landing-page-wireframe
  - 4.3.2. Landing Page Mock-up — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/41-chapter-IV-design.md#432-landing-page-mock-up
- 4.4. Mobile Applications UX/UI Design — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/41-chapter-IV-design.md#44-mobile-applications-uxui-design
  - 4.4.1. Mobile Applications Wireframes — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/41-chapter-IV-design.md#441-mobile-applications-wireframes
  - 4.4.2. Mobile Applications Wireflow Diagrams — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/41-chapter-IV-design.md#442-mobile-applications-wireflow-diagrams
  - 4.4.3. Mobile Applications Mock-ups — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/41-chapter-IV-design.md#443-mobile-applications-mock-ups
  - 4.4.4. Mobile Applications User Flow Diagrams — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/41-chapter-IV-design.md#444-mobile-applications-user-flow-diagrams
- 4.5. Mobile Applications Prototyping — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/41-chapter-IV-design.md#45-mobile-applications-prototyping
  - 4.5.1. Android Mobile Applications Prototyping — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/41-chapter-IV-design.md#451-android-mobile-applications-prototyping
  - 4.5.2. iOS Mobile Applications Prototyping — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/41-chapter-IV-design.md#452-ios-mobile-applications-prototyping
- 4.6. Web Applications UX/UI Design — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/41-chapter-IV-design.md#46-web-applications-uxui-design
  - 4.6.1. Web Applications Wireframes — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/41-chapter-IV-design.md#461-web-applications-wireframes
  - 4.6.2. Web Applications Wireflow Diagrams — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/41-chapter-IV-design.md#462-web-applications-wireflow-diagrams
  - 4.6.3. Web Applications Mock-ups — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/41-chapter-IV-design.md#463-web-applications-mock-ups
  - 4.6.4. Web Applications User Flow Diagrams — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/41-chapter-IV-design.md#464-web-applications-user-flow-diagrams
- 4.7. Web Applications Prototyping — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/41-chapter-IV-design.md#47-web-applications-prototyping
- 4.8. Domain-Driven Software Architecture — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/41-chapter-IV-design.md#48-domain-driven-software-architecture
  - 4.8.1. Software Architecture Context Diagram — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/41-chapter-IV-design.md#481-software-architecture-context-diagram
  - 4.8.2. Software Architecture Container Diagrams — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/41-chapter-IV-design.md#482-software-architecture-container-diagrams
  - 4.8.3. Software Architecture Components Diagrams — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/41-chapter-IV-design.md#483-software-architecture-components-diagrams
- 4.9. Software Object-Oriented Design — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/41-chapter-IV-design.md#49-software-object-oriented-design
  - 4.9.1. Class Diagrams — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/41-chapter-IV-design.md#491-class-diagrams
  - 4.9.2. Class Dictionary — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/41-chapter-IV-design.md#492-class-dictionary
- 4.10. Database Design — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/41-chapter-IV-design.md#410-database-design
  - 4.10.1. Relational/Non-Relational Database Diagram — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/41-chapter-IV-design.md#4101-relationalnon-relational-database-diagram

## Capítulo V: Product Implementation

https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/51-chapter-V-implementation.md

- 5.1. Software Configuration Management — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/51-chapter-V-implementation.md#51-software-configuration-management
  - 5.1.1. Software Development Environment Configuration — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/51-chapter-V-implementation.md#511-software-development-environment-configuration
  - 5.1.2. Source Code Management — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/51-chapter-V-implementation.md#512-source-code-management
  - 5.1.3. Source Code Style Guide & Conventions — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/51-chapter-V-implementation.md#513-source-code-style-guide--conventions
  - 5.1.4. Software Deployment Configuration — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/51-chapter-V-implementation.md#514-software-deployment-configuration
- 5.2. Product Implementation & Deployment — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/51-chapter-V-implementation.md#52-product-implementation--deployment
  - 5.2.1. Sprint Backlogs — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/51-chapter-V-implementation.md#521-sprint-backlogs
  - 5.2.2. Implemented Landing Page Evidence — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/51-chapter-V-implementation.md#522-implemented-landing-page-evidence
  - 5.2.3. Implemented Frontend-Web Application Evidence — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/51-chapter-V-implementation.md#523-implemented-frontend-web-application-evidence
  - 5.2.4. Acuerdo de Servicio - SaaS — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/51-chapter-V-implementation.md#524-acuerdo-de-servicio---saas
  - 5.2.5. Implemented Native-Mobile Application Evidence — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/51-chapter-V-implementation.md#525-implemented-native-mobile-application-evidence
  - 5.2.6. Implemented RESTful API and/or Serverless Backend Evidence — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/51-chapter-V-implementation.md#526-implemented-restful-api-andor-serverless-backend-evidence
  - 5.2.7. RESTful API documentation — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/51-chapter-V-implementation.md#527-restful-api-documentation
  - 5.2.8. Team Collaboration Insights — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/51-chapter-V-implementation.md#528-team-collaboration-insights
- 5.3. Video About-the-Product — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/51-chapter-V-implementation.md#53-video-about-the-product

# Part II: Verification, Validation & Pipeline

## Capítulo VI: Product Verification & Validation

https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/61-chapter-VI-Verification%26Validation.md

- 6.1. Testing Suites & Validation — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/61-chapter-VI-Verification%26Validation.md#61-testing-suites--validation
  - 6.1.1. Core Entities Unit Tests. — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/61-chapter-VI-Verification%26Validation.md#611-core-entities-unit-tests
  - 6.1.2. Core Integration Tests. — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/61-chapter-VI-Verification%26Validation.md#612-core-integration-tests
  - 6.1.3. Core Behavior-Driven Development (BDD) — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/61-chapter-VI-Verification%26Validation.md#613-core-behavior-driven-development-bdd
  - 6.1.4. Core System Tests — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/61-chapter-VI-Verification%26Validation.md#614-core-system-tests
- 6.2. Static testing & Verification — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/61-chapter-VI-Verification%26Validation.md#62-static-testing--verification
  - 6.2.1. Static Code Analysis — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/61-chapter-VI-Verification%26Validation.md#621-static-code-analysis
    - 6.2.1.1. Coding standard & Code conventions. — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/61-chapter-VI-Verification%26Validation.md#6211-coding-standard--code-conventions
    - 6.2.1.2. Code Quality & Code Security — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/61-chapter-VI-Verification%26Validation.md#6212-code-quality--code-security
  - 6.2.2. Reviews — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/61-chapter-VI-Verification%26Validation.md#622-reviews
- 6.3. Validation Interviews — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/61-chapter-VI-Verification%26Validation.md#63-validation-interviews
  - 6.3.1. Diseño de Entrevistas — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/61-chapter-VI-Verification%26Validation.md#631-diseño-de-entrevistas
  - 6.3.2. Registro de Entrevistas — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/61-chapter-VI-Verification%26Validation.md#632-registro-de-entrevistas
  - 6.3.3. Evaluaciones según heurísticas. — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/61-chapter-VI-Verification%26Validation.md#633-evaluaciones-según-heurísticas
- 6.4. Auditoría de Experiencias de Usuario — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/61-chapter-VI-Verification%26Validation.md#64-auditoría-de-experiencias-de-usuario
  - 6.4.1. Auditoría realizada. — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/61-chapter-VI-Verification%26Validation.md#641-auditoría-realizada
    - 6.4.1.1. Información del grupo auditado. — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/61-chapter-VI-Verification%26Validation.md#6411-información-del-grupo-auditado
    - 6.4.1.2. Cronograma de auditoría realizada. — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/61-chapter-VI-Verification%26Validation.md#6412-cronograma-de-auditoría-realizada
    - 6.4.1.3. Contenido de auditoría realizada. — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/61-chapter-VI-Verification%26Validation.md#6413-contenido-de-auditoría-realizada
  - 6.4.2. Auditoría recibida — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/61-chapter-VI-Verification%26Validation.md#642-auditoría-recibida
    - 6.4.2.1. Información del grupo auditor — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/61-chapter-VI-Verification%26Validation.md#6421-información-del-grupo-auditor
    - 6.4.2.2. Cronograma de auditoría recibida — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/61-chapter-VI-Verification%26Validation.md#6422-cronograma-de-auditoría-recibida
    - 6.4.2.3. Contenido de auditoría recibida — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/61-chapter-VI-Verification%26Validation.md#6423-contenido-de-auditoría-recibida
    - 6.4.2.4. Resumen de modificaciones para subsanar hallazgos — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/61-chapter-VI-Verification%26Validation.md#6424-resumen-de-modificaciones-para-subsanar-hallazgos

## Capítulo VII: DevOps Practices

https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/71-chapter-VII-devops-practices.md

- 7.1. Continuous Integration — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/71-chapter-VII-devops-practices.md#71-continuous-integration
  - 7.1.1. Tools and Practices. — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/71-chapter-VII-devops-practices.md#711-tools-and-practices
  - 7.1.2. Build & Test Suite Pipeline Components. — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/71-chapter-VII-devops-practices.md#712-build--test-suite-pipeline-components
- 7.2. Continuous Delivery — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/71-chapter-VII-devops-practices.md#72-continuous-delivery
  - 7.2.1. Tools and Practices. — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/71-chapter-VII-devops-practices.md#721-tools-and-practices
  - 7.2.2. Stages Deployment Pipeline Components. — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/71-chapter-VII-devops-practices.md#722-stages-deployment-pipeline-components
- 7.3. Continuous Deployment — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/71-chapter-VII-devops-practices.md#73-continuous-deployment
  - 7.3.1. Tools and Practices. — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/71-chapter-VII-devops-practices.md#731-tools-and-practices
  - 7.3.2. Production Deployment Pipeline Components. — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/71-chapter-VII-devops-practices.md#732-production-deployment-pipeline-components
- 7.4. Continuous Monitoring — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/71-chapter-VII-devops-practices.md#74-continuous-monitoring
  - 7.4.1. Tools and Practices — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/71-chapter-VII-devops-practices.md#741-tools-and-practices
  - 7.4.2. Monitoring Pipeline Components — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/71-chapter-VII-devops-practices.md#742-monitoring-pipeline-components
  - 7.4.3. Alerting Pipeline Components — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/71-chapter-VII-devops-practices.md#743-alerting-pipeline-components
  - 7.4.4. Notification Pipeline Components — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/71-chapter-VII-devops-practices.md#744-notification-pipeline-components

# Part III: Experiment-Driven Lifecycle

## Capítulo VIII: Experiment-Driven Development

https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/81-chapter-VIII-experiment-driven-development.md

- 8.1. Experiment Planning — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/81-chapter-VIII-experiment-driven-development.md#81-experiment-planning
  - 8.1.1. As-Is Summary — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/81-chapter-VIII-experiment-driven-development.md#811-as-is-summary
  - 8.1.2. Raw Material: Assumptions, Knowledge Gaps, Ideas, Claims — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/81-chapter-VIII-experiment-driven-development.md#812-raw-material-assumptions-knowledge-gaps-ideas-claims
  - 8.1.3. Experiment-Ready Questions — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/81-chapter-VIII-experiment-driven-development.md#813-experiment-ready-questions
  - 8.1.4. Question Backlog — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/81-chapter-VIII-experiment-driven-development.md#814-question-backlog
  - 8.1.5. Experiment Cards — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/81-chapter-VIII-experiment-driven-development.md#815-experiment-cards
- 8.2. Experiment Design — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/81-chapter-VIII-experiment-driven-development.md#82-experiment-design
  - 8.2.1. Hypotheses — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/81-chapter-VIII-experiment-driven-development.md#821-hypotheses
  - 8.2.2. Domain Business Metrics — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/81-chapter-VIII-experiment-driven-development.md#822-domain-business-metrics
  - 8.2.3. Measures — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/81-chapter-VIII-experiment-driven-development.md#823-measures
  - 8.2.4. Conditions — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/81-chapter-VIII-experiment-driven-development.md#824-conditions
  - 8.2.5. Scale Calculations and Decisions — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/81-chapter-VIII-experiment-driven-development.md#825-scale-calculations-and-decisions
  - 8.2.6. Methods Selection — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/81-chapter-VIII-experiment-driven-development.md#826-methods-selection
  - 8.2.7. Data Analytics: Goals, KPIs and Metrics Selection — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/81-chapter-VIII-experiment-driven-development.md#827-data-analytics-goals-kpis-and-metrics-selection
  - 8.2.8. Web and Mobile Tracking Plan — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/81-chapter-VIII-experiment-driven-development.md#828-web-and-mobile-tracking-plan
- 8.3. Experimentation — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/81-chapter-VIII-experiment-driven-development.md#83-experimentation
  - 8.3.1. To-Be User Stories — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/81-chapter-VIII-experiment-driven-development.md#831-to-be-user-stories
  - 8.3.2. To-Be Product Backlog — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/81-chapter-VIII-experiment-driven-development.md#832-to-be-product-backlog
  - 8.3.3. Pipeline-supported, Experiment-Driven To-Be Software Platform Lifecycle — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/81-chapter-VIII-experiment-driven-development.md#833-pipeline-supported-experiment-driven-to-be-software-platform-lifecycle
    - 8.3.3.1. To-Be Sprint Backlogs — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/81-chapter-VIII-experiment-driven-development.md#8331-to-be-sprint-backlogs
    - 8.3.3.2. Implemented To-Be Landing Page Evidence — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/81-chapter-VIII-experiment-driven-development.md#8332-implemented-to-be-landing-page-evidence
    - 8.3.3.3. Implemented To-Be Frontend-Web Application Evidence — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/81-chapter-VIII-experiment-driven-development.md#8333-implemented-to-be-frontend-web-application-evidence
    - 8.3.3.4. Implemented To-Be Native-Mobile Application Evidence — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/81-chapter-VIII-experiment-driven-development.md#8334-implemented-to-be-native-mobile-application-evidence
    - 8.3.3.5. Implemented To-Be RESTful API and/or Serverless Backend Evidence — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/81-chapter-VIII-experiment-driven-development.md#8335-implemented-to-be-restful-api-andor-serverless-backend-evidence
    - 8.3.3.6. Team Collaboration Insights — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/81-chapter-VIII-experiment-driven-development.md#8336-team-collaboration-insights
  - 8.3.4. To-Be Validation Interviews — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/81-chapter-VIII-experiment-driven-development.md#834-to-be-validation-interviews
    - 8.3.4.1. Diseño de Entrevistas — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/81-chapter-VIII-experiment-driven-development.md#8341-diseño-de-entrevistas
    - 8.3.4.2. Registro de Entrevistas — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/81-chapter-VIII-experiment-driven-development.md#8342-registro-de-entrevistas
- 8.4. Experiment Aftermath & Analysis — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/81-chapter-VIII-experiment-driven-development.md#84-experiment-aftermath--analysis
  - 8.4.1. Analysis and Interpretation of Results — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/81-chapter-VIII-experiment-driven-development.md#841-analysis-and-interpretation-of-results
  - 8.4.2. Re-scored and Re-prioritized Question Backlog — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/81-chapter-VIII-experiment-driven-development.md#842-re-scored-and-re-prioritized-question-backlog
- 8.5. Continuous Learning — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/81-chapter-VIII-experiment-driven-development.md#85-continuous-learning
  - 8.5.1. Shareback Session Artifacts: Learning Workflow — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/81-chapter-VIII-experiment-driven-development.md#851-shareback-session-artifacts-learning-workflow
- 8.6. To-Be Software Platform Pre-launch — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/81-chapter-VIII-experiment-driven-development.md#86-to-be-software-platform-pre-launch
  - 8.6.1. About-the-Product Intro Video — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/81-chapter-VIII-experiment-driven-development.md#861-about-the-product-intro-video
  - 8.6.2. Resumen usando Gees Framework — https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/81-chapter-VIII-experiment-driven-development.md#862-resumen-usando-gees-framework

## Bibliografía y anexos

https://github.com/1ASI0732-2620-9082-Aether-System/KairoLabs-Project-Report/blob/main/report/99-bibliography.md

<div style="page-break-after: always;"></div>

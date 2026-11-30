# Capítulo I: Introducción

## 1.1. Startup Profile

### 1.1.1. Descripción de la Startup

Aether System es la propuesta de startup del equipo, orientada a apoyar la conservación de medicamentos y otros productos termosensibles en organizaciones del sector salud. Su producto, KairoLabs, busca facilitar que el personal operativo y los gestores consulten condiciones ambientales, identifiquen desviaciones y organicen información de establecimientos, dispositivos y transportes.

La propuesta contempla monitoreo de temperatura, humedad y exposición a la luz, alertas, consulta histórica y supervisión multisede. Su alcance documentado incluye una aplicación web responsive y una API; la experiencia web en navegador móvil se distingue de cualquier incremento móvil nativo, cuya implementación debe acreditarse con sus propias evidencias. Estas capacidades y sus extensiones se detallan en los capítulos de diseño e implementación.

El modelo de negocio propuesto es una suscripción para las organizaciones usuarias, con alcance y soporte por definir según sus necesidades de sedes y dispositivos. La disposición a pagar, la adopción y la viabilidad del soporte constituyen supuestos que deben contrastarse; no se presentan como ventas ni contratos obtenidos.

El valor esperado consiste en reunir información para apoyar la supervisión y la trazabilidad. La plataforma no reemplaza las condiciones físicas de conservación, los procedimientos del establecimiento ni la responsabilidad profesional de sus usuarios. La reducción de pérdidas y la mejora de la respuesta son hipótesis del proyecto, no resultados acreditados por describir o implementar la solución.

### 1.1.2. Perfiles de integrantes del equipo

<table border="1" cellspacing="0" cellpadding="2">
<thead>
<tr>
<th>Foto</th>
<th>Apellido y nombre</th>
<th>Carrera</th>
<th>Acerca de</th>
</tr>
</thead>

<tbody>

<tr>
<td align="center"><img src="../assets/chapter-1/team/dhilsen-mallqui.jpeg" alt="Fotografía de Dhilsen Armil Mallqui Vilca" width="140"></td>
<td>Mallqui Vilca, Dhilsen Armil</td>
<td>Ingeniería de Software</td>
<td>Código: U202319440. Estudiante de Ingeniería de Software con interés en soluciones escalables, buenas prácticas de ingeniería y configuración de entornos de despliegue continuo. Puedo aportar a la integración técnica, la documentación del proceso experimental y la organización de los pipelines de verificación.</td>
</tr>

<tr>
<td align="center"><img src="../assets/chapter-1/team/sebastian-diaz.jpeg" alt="Fotografía de Sebastián Víctor André Díaz Mendoza" width="140"></td>
<td>Diaz Mendoza, Sebastian Victor Andre</td>
<td>Ingeniería de Software</td>
<td>Código: U202415638. Soy estudiante de Ingeniería de Software y me interesa el diseño de experiencia de usuario y de interfaces (UX/UI). Cuento con conocimientos de estructuras de datos, algoritmos, bases de datos y programación orientada a objetos. Puedo aportar al diseño de interacciones, la revisión de usabilidad y la resolución ordenada de problemas mediante razonamiento lógico.</td>
</tr>

<tr>
<td align="center"><img src="../assets/chapter-1/team/carlo-ramirez.jpeg" alt="Fotografía de Carlo Patricio Ramirez Escalante" width="140"></td>
<td>Ramirez Escalante, Carlo Patricio</td>
<td>Ingeniería de Software</td>
<td>Código: U202210787. Soy estudiante de Ingeniería de Software con conocimientos de programación, desarrollo web, bases de datos y herramientas de colaboración. He aplicado Java, Python, JavaScript, TypeScript, HTML, CSS y Flutter en proyectos de mi formación. Puedo aportar al desarrollo e integración de funcionalidades, al trabajo colaborativo y a la revisión de soluciones técnicas; me caracterizan la responsabilidad y la adaptabilidad.</td>
</tr>

<tr>
<td><img src="../assets/OblitasRodrigo.png" alt="Foto"></td>
<td>Oblitas Alcalde, Rodrigo</td>
<td>Ingeniería de Software</td>
<td>Código: U20221G185. Soy estudiante de Ingeniería de Software, interesado en desarrollar soluciones para problemas reales. Cuento con experiencia en bases de datos, máquinas virtuales, Linux y Docker, además de conocimientos de programación. Puedo aportar a la configuración de entornos, el trabajo con datos y la colaboración técnica, manteniendo disposición para escuchar y coordinar con el equipo.</td>
</tr>

<tr>
<td align="center"><img src="../assets/chapter-1/team/sandro-dinklange.jpeg" alt="Fotografía de Sandro Dinklange Arevalo" width="140"></td>
<td>Dinklange Arevalo, Sandro</td>
<td>Ingeniería de Software</td>
<td>Código: U202313419. Soy estudiante de Ingeniería de Software en la UPC, con interés en el desarrollo Full-Stack y conocimientos de C++, C# y Python. Puedo aportar al desarrollo de funcionalidades y a la resolución de problemas de programación, así como a la colaboración entre componentes de la solución. Me caracterizan la proactividad y la disposición para trabajar en equipo.</td>
</tr>

</tbody>
</table>

**Nota:** Información de los integrantes del equipo de desarrollo de Aether System (proyecto KairoLabs).

## 1.2. Solution Profile

### 1.2.1. Antecedentes y problemática

Se aplica la técnica **5W2H** antes de formular el enunciado, los objetivos y el alcance. Se distinguen los antecedentes documentales de las premisas de investigación del equipo; un caso de fiscalización no representa a todos los establecimientos del país.

**What (¿Qué está ocurriendo?)**

Existen antecedentes de almacenamiento inadecuado de medicamentos en establecimientos de salud. La Contraloría documentó medicamentos próximos al piso y paredes y deficiencias de protección frente a la exposición solar en el Hospital I de Tingo María (Contraloría General de la República, 2025). Este caso sustenta la relevancia del problema, sin demostrar por sí solo la frecuencia nacional de desviaciones ambientales.

**Why (¿Por qué requiere atención?)**

El proyecto investiga si la dispersión de información, los registros manuales y la detección tardía dificultan la supervisión. Son premisas que deben examinarse mediante entrevistas y medición. La Resolución Ministerial N.° 132-2015/MINSA aprobó un manual de Buenas Prácticas de Almacenamiento para los establecimientos incluidos en su ámbito (Ministerio de Salud, 2015); la aplicación no sustituye ese marco ni acredita su cumplimiento.

**Who (¿A quién afecta?)**

Los usuarios directos propuestos son el personal operativo de almacenes farmacéuticos y los gestores de entidades de salud responsables de supervisar sedes. Las organizaciones serían las posibles contratantes. Los pacientes son beneficiarios indirectos; las autoridades sanitarias son partes interesadas externas, sin asumir que comprarán o utilizarán el producto.

**Where (¿Dónde se delimita el problema?)**

El dominio es el almacenamiento y transporte farmacéutico en el Perú. El alcance inicial se centra en establecimientos y operaciones vinculadas a organizaciones participantes, por confirmar. Tingo María es un antecedente documentado, no una sede donde el equipo declare haber desplegado KairoLabs.

**When (¿Cuándo debe observarse?)**

Se consideran las tareas de registro, consulta y atención de desviaciones durante almacenamiento y transporte. La frecuencia de control y los rangos aplicables deben definirse según el producto y el procedimiento autorizado del establecimiento; no se supone una frecuencia universal a partir de la propuesta de software.

**How (¿Cómo se plantea la brecha?)**

Se investiga cómo se registran las lecturas, quién las revisa, cómo se comunica una desviación y cómo se reúne el historial. La brecha propuesta es la dificultad de consultar y relacionar esa información en las tareas de los segmentos objetivo. No se afirma que no existan soluciones competidoras ni que todas las organizaciones carezcan de automatización.

**How Much (¿Cuánto impacto se conoce?)**

No se dispone en este capítulo de una medición propia de deterioro, pérdidas económicas o tiempos basales de los establecimientos participantes. El diagnóstico del MINSA publicado en 2024 registra 97,13 % de capacidad instalada inadecuada en establecimientos del primer nivel al cierre de diciembre de 2023 (Ministerio de Salud, 2024, sección 9.1.1). Es un indicador de contexto de infraestructura, no una tasa de deterioro ni una estimación del ahorro que producirá KairoLabs. El impacto específico debe medirse con la línea base y los experimentos del capítulo VIII.

**Enunciado del problema**

El proyecto aborda la dificultad que puede enfrentar el personal operativo y gestor para consultar oportunamente condiciones ambientales, identificar desviaciones y reunir registros de conservación cuando la información se encuentra dispersa o depende de procedimientos manuales. Se busca determinar en qué contextos una plataforma integrada puede apoyar estas tareas, sin generalizar la brecha a todo el sector ni atribuirle resultados todavía no medidos.

**Objetivo general**

Desarrollar y evaluar KairoLabs como una solución de apoyo al monitoreo y la trazabilidad de condiciones ambientales en operaciones farmacéuticas, vinculando las funcionalidades con las necesidades de sus usuarios y con evidencia técnica y experimental.

**Objetivos específicos**

1. Caracterizar las tareas y dificultades del personal operativo y de los gestores mediante las actividades de investigación del proyecto.
2. Integrar la consulta de establecimientos, dispositivos, transportes y lecturas en los recorridos documentados de la plataforma.
3. Facilitar la interpretación de estados ambientales y la consulta del historial, delimitando las capacidades implementadas y las propuestas.
4. Verificar el comportamiento de los componentes y su integración mediante las suites del capítulo VI.
5. Planificar y evaluar las hipótesis de monitoreo, respuesta, auditoría, concordancia de lecturas y supervisión multisede con las métricas y condiciones del capítulo VIII.

**Alcance inicial y límites**

El proyecto académico abarca la experiencia web, los servicios de API y las funcionalidades de gestión y monitoreo descritas y evidenciadas en los capítulos IV a VI. Las funciones To-Be y la instrumentación experimental del capítulo VIII mantienen su propio estado de implementación y verificación. La consulta desde un navegador móvil no se presenta como prueba de una aplicación nativa.

La integración física de sensores, su calibración, la interoperabilidad con inventarios externos y el seguimiento longitudinal requieren recursos, acceso y validaciones específicos. No se incluyen como resultados garantizados una certificación sanitaria, una garantía de conservación de todos los productos, un despliegue nacional ni una reducción demostrada de incidentes o pérdidas. Los periodos de tres y seis meses de las hipótesis corresponden a pilotos propuestos; no implican que estos se hayan ejecutado durante el ciclo académico.

**Restricciones del proyecto**

- Disponibilidad, conectividad, instalación y calibración de sensores e instrumentos de referencia para las pruebas que los requieran.
- Acceso autorizado a establecimientos, participantes y registros operativos; protección de la información utilizada.
- Variabilidad de las condiciones de almacenamiento, los productos y los procedimientos de cada organización.
- Tiempo académico y recursos técnicos y humanos del equipo.
- Necesidad de una línea base y una escala de observación suficiente antes de atribuir beneficios de negocio al producto.

### 1.2.2. Lean UX Process

#### 1.2.2.1. Lean UX Problem Statements

Los Problem Statements organizan dominio, segmentos, puntos de dolor, brecha, visión y segmento inicial conforme al enfoque Lean UX (Gothelf, 2013). Los dos segmentos coinciden con los descritos en 1.3. Las necesidades son puntos de partida para investigar; no constituyen conclusiones universales sobre todos los establecimientos.

##### Problem Statement 1 — Personal operativo de almacenes farmacéuticos

- **Domain:** consulta y registro de condiciones ambientales durante almacenamiento y transporte farmacéutico.
- **Customer Segments:** personal operativo que registra lecturas, consulta dispositivos o participa en la atención de desviaciones.
- **Pain Points:** posible dispersión de lecturas, dificultad para reconocer datos antiguos y demoras en comunicar o registrar una acción.
- **Gap:** necesidad de relacionar lectura, vigencia, dispositivo y acción en el contexto de las tareas investigadas, sin asumir inexistencia de herramientas en el mercado.
- **Vision / Strategy:** reunir información ambiental y estados comprensibles para apoyar una respuesta documentada.
- **Initial Segment:** personal operativo de almacenes de organizaciones que acepten participar en la investigación, con acceso y tareas por confirmar.
- **Problem Statement:** ¿cómo podemos ayudar al personal operativo a interpretar el estado y la vigencia de las lecturas y registrar una respuesta ante desviaciones de conservación?

##### Problem Statement 2 — Entidades de salud y gestores farmacéuticos

- **Domain:** supervisión de establecimientos y recuperación de información de conservación para revisión interna y auditoría.
- **Customer Segments:** gestores farmacéuticos, administradores y responsables de almacenes de las organizaciones usuarias. Las autoridades regulatorias se consideran partes interesadas externas.
- **Pain Points:** consolidación de información de varias sedes, selección de historiales pertinentes y dificultad para conservar el contexto de una consulta o reporte.
- **Gap:** necesidad de consultar información relacionada por sede, dispositivo y periodo y distinguir registros completos, ausentes o antiguos.
- **Vision / Strategy:** facilitar supervisión centralizada y recuperación trazable de registros como apoyo a decisiones profesionales, sin prometer cumplimiento normativo automático.
- **Initial Segment:** gestores de organizaciones participantes con una o varias sedes y responsabilidades de supervisión por confirmar.
- **Problem Statement:** ¿cómo podemos facilitar a los gestores la revisión de sus sedes y la recuperación de evidencia de conservación completa y contextualizada?

Las preguntas de diseño no incorporan una promesa global de cumplimiento. Los resultados medibles y sus periodos se especifican como hipótesis en 1.2.2.3 y se operacionalizan en el capítulo VIII.

#### 1.2.2.2. Lean UX Assumptions

En el enfoque Lean UX, las assumptions (suposiciones) representan hipótesis iniciales sobre los usuarios, el problema, la solución, el valor percibido y el negocio, que orientan el desarrollo del producto antes de contar con evidencia validada. Estas suposiciones deben ser contrastadas posteriormente mediante pruebas con usuarios, prototipos y experimentación continua (Gothelf, 2013).

A continuación, se presentan las principales suposiciones identificadas para el desarrollo de la solución KairoLabs:

**1. Suposiciones sobre los usuarios**
- El personal encargado de almacenes farmacéuticos (operarios, técnicos y responsables de control de medicamentos en hospitales y centros de distribución) constituye el usuario principal del producto.
- Los usuarios utilizarán la plataforma durante toda la jornada operativa, tanto en dispositivos móviles como en computadoras, accediendo a un dashboard centralizado.
- Los usuarios podrían beneficiarse de estados claros mediante texto y color, sin depender exclusivamente del color; la comprensión y la capacitación necesaria deben evaluarse.
- Los usuarios valoran contar con alertas automáticas que les permitan responder rápidamente ante condiciones fuera de rango.

**2. Suposiciones sobre el problema**
- La falta de visibilidad en tiempo real sobre las condiciones de almacenamiento de medicamentos incrementa el riesgo de deterioro de los productos.
- La detección tardía de anomalías ambientales impide una respuesta oportuna por parte del personal de almacenes.
- La ausencia de alertas automáticas ante condiciones no ideales limita la capacidad de prevención de pérdidas económicas.
- Algunas organizaciones participantes podrían encontrar dificultades para reunir evidencia de conservación con sus herramientas actuales; su alcance debe contrastarse.

**3. Suposiciones sobre la solución**
- Un dashboard en tiempo real, alimentado por sensores IoT, permitirá al personal visualizar de forma inmediata el estado de conservación de los medicamentos.
- Los sensores IoT podrán integrarse fácilmente a una plataforma centralizada, accesible desde cualquier dispositivo conectado, con datos históricos y en tiempo real.
- Una futura integración con inventarios podría aportar valor; la compatibilidad, el acceso y el esfuerzo técnico deben comprobarse antes de incluirla en el alcance implementado.
- Los sensores IoT funcionarán de manera eficiente en condiciones ambientales extremas (temperaturas elevadas o alta humedad), comunes en algunos hospitales y almacenes.
- La mayoría de los almacenes clave del sector salud cuentan con conexión a internet suficiente para sincronizar datos operativos en tiempo real.

**4. Suposiciones sobre el valor del producto**
- El valor principal que los clientes buscan obtener es la seguridad de los medicamentos, evitando pérdidas económicas por deterioro o vencimiento.
- La ventaja competitiva de la solución radica en combinar monitoreo IoT en tiempo real con la gestión de condiciones ambientales, específicamente para el sector farmacéutico y de salud.
- Si no se evidencia una reducción de pérdidas operativas dentro de los primeros 3 meses de uso, los clientes perderán confianza en la solución y no renovarán la suscripción.

**5. Suposiciones sobre el negocio**
- El modelo de negocio se basará en un sistema de suscripción mensual escalable según la cantidad de almacenes y sensores IoT conectados, con soporte adicional para instalación y mantenimiento.
- La adopción de la tecnología será rápida en el sector, debido a la creciente demanda de soluciones que mejoren la seguridad del paciente y el cumplimiento normativo.
- Las entidades de salud están cada vez más dispuestas a invertir en tecnologías que optimicen costos y mejoren la eficiencia operativa a largo plazo.
- Se supone que existe una oportunidad de diferenciación en el contexto de los segmentos seleccionados; debe contrastarse con el análisis de competidores del capítulo II.
- Se supone que el contexto de digitalización puede favorecer el interés por la propuesta; esto no acredita respaldo institucional, intención de compra ni adopción por una autoridad sanitaria.
- La plataforma debe ser escalable para adaptarse al crecimiento de hospitales o redes de distribución, permitiendo agregar más sensores y almacenes sin dificultad.

**Estado de las assumptions**

Estas suposiciones guían el desarrollo inicial de KairoLabs y permiten identificar los principales riesgos del proyecto, tanto a nivel de usuario, tecnología, mercado y modelo de negocio. No obstante, deberán ser validadas mediante entrevistas, prototipos y experimentación continua con los segmentos identificados, siguiendo los principios del enfoque Lean UX (Gothelf, 2013).

#### 1.2.2.3. Lean UX Hypothesis Statements

Las hipótesis expresan creencias sobre cambios observables, no beneficios ya obtenidos (Gothelf, 2013). Para mantener trazabilidad con el capítulo VIII se conservan sus cinco temas, métricas y umbrales. Los porcentajes son metas propuestas del equipo; la comparación requiere línea base, condiciones equivalentes, tratamiento de datos faltantes y escala suficiente.

| Hipótesis | Creemos que / para / lograremos | Sabremos si la evidencia respalda la creencia cuando | Correspondencia experimental |
| :--- | :--- | :--- | :--- |
| 1. Monitoreo continuo | Creemos que consultar condiciones ambientales continuamente, para personal operativo y gestores, permitirá reconocer y atender desviaciones asociadas al deterioro. | La tasa de incidentes confirmados por lotes monitoreados disminuya al menos 30 % frente a una línea base comparable, durante tres meses de piloto. | Q-01, EXP-01 y MD-01. |
| 2. Respuesta a alertas | Creemos que un aviso y un registro de atención trazables, para el personal operativo, permitirán responder antes a una desviación. | El tiempo mediano desde la primera lectura fuera de rango hasta la primera acción registrada disminuya al menos 25 % frente al proceso habitual durante tres meses. | Q-02, EXP-02 y MD-02. |
| 3. Evidencia para auditoría | Creemos que consultar un historial contextualizado, para los responsables de supervisión, permitirá reunir registros pertinentes con menor esfuerzo. | El tiempo promedio para entregar solicitudes completas y equivalentes disminuya al menos 20 % frente a la búsqueda manual durante la observación de tres meses. | Q-03, EXP-03 y MD-03. |
| 4. Concordancia de lecturas | Creemos que la captura automática, para los responsables del monitoreo, permitirá registrar lecturas más concordantes con un instrumento de referencia que el procedimiento manual. | La proporción de lecturas dentro de la tolerancia predefinida aumente al menos 25 % de forma relativa frente al registro manual en mediciones pareadas durante tres meses. | Q-04, EXP-04 y MD-04. |
| 5. Supervisión multisede | Creemos que una vista centralizada, para los gestores, permitirá revisar sedes con mayor eficiencia y apoyar la prevención de pérdidas. | Se observe una reducción de al menos 30 % en el tiempo de revisión y de 20 % en la tasa de pérdidas documentadas, respecto de líneas base comparables, durante seis meses. Ambos resultados se evalúan por separado. | Q-05, EXP-05, MD-05 y MD-06. |

La referencia de 15 a 10 minutos del diseño experimental es una meta ilustrativa de respuesta, no una línea base medida. El objetivo relativo de 25 % de MD-04 debe revisarse antes de ejecutar si la precisión basal supera 80 %, porque exigiría superar 100 %. Estas restricciones se explican en las tarjetas del capítulo VIII. Los pilotos permanecen sujetos a acceso autorizado y factibilidad; ni una demostración funcional ni los recorridos simulados prueban estos beneficios.

#### 1.2.2.4. Lean UX Canvas

El Canvas sintetiza la visión de negocio, los usuarios, los resultados esperados y el siguiente aprendizaje. Sus beneficios y soluciones representan propuestas a contrastar, de acuerdo con el enfoque Lean UX (Gothelf, 2013).

**1. Business Problem**

Las tareas de conservación pueden requerir relacionar lecturas, estados y acciones a partir de información dispersa o registros manuales. Se investiga en qué contextos esta situación dificulta al personal operativo interpretar desviaciones y a los gestores supervisar sedes y recuperar evidencia. La pregunta central es cómo apoyar esas tareas con información pertinente y trazable.

**2. Business Outcomes**

Se adoptan las metas de las cinco hipótesis de 1.2.2.3: 30 % de reducción de incidentes, 25 % de reducción del tiempo mediano de respuesta, 20 % de reducción del tiempo de preparación de evidencia y 25 % de mejora relativa en concordancia de lecturas para pilotos de tres meses; para supervisión multisede, 30 % de reducción del tiempo y 20 % de reducción de la tasa de pérdidas durante seis meses.

Como contexto de observación, el capítulo VIII propone MD-07 —cobertura de establecimientos— y MD-08 —controles conformes y trazables—. Sus metas de 80 % y 100 %, respectivamente, durante seis meses se limitan a los establecimientos y controles incluidos. MD-08 no representa el cumplimiento del 100 % de toda la normativa sanitaria ni garantiza que todos los medicamentos se conservarán correctamente. Todos estos valores son objetivos de planificación pendientes de medición.

**3. Users**

- **Segmento 1:** personal operativo de almacenes farmacéuticos que consulta lecturas y participa en la atención de desviaciones.
- **Segmento 2:** gestores farmacéuticos, administradores y responsables de las entidades usuarias que supervisan sedes y recuperan registros.
- **Compra y configuración:** se propone que las organizaciones contraten el servicio y designen gestores y soporte para configurarlo; no se declara que exista una compra o contratación efectiva.
- **Otras partes interesadas:** autoridades sanitarias como actores externos de supervisión y pacientes como beneficiarios indirectos, sin convertirlos en usuarios o clientes confirmados.

**4. User Benefits**

Para el personal operativo se espera facilitar la interpretación de lecturas y el registro de acciones. Para los gestores se espera facilitar la revisión multisede y la recuperación de historiales contextualizados. Los cambios observables propuestos son consultar la vigencia del dato, registrar una primera acción y completar solicitudes equivalentes de información. La conservación, la seguridad y el cumplimiento requieren además condiciones físicas y procedimientos profesionales; no se garantizan exclusivamente con software.

**5. Solutions**

Se proponen una interfaz web responsive, servicios de API, consulta de dispositivos y lecturas, estados con texto y color, alertas trazables, historial por sede y dispositivo y supervisión centralizada. Cada funcionalidad conserva el estado y evidencia de los capítulos V, VI y VIII. La integración con sensores físicos e inventarios externos requiere comprobación propia.

El modelo de ingresos propuesto es una suscripción de la organización según su alcance de uso. Instalación, soporte y mantenimiento son componentes del modelo por evaluar, sin precios, ingresos ni contratos supuestos como resultados.

**6. Hypotheses**

Las cinco hipótesis del Canvas corresponden a 1.2.2.3: monitoreo e incidentes, alertas y primera respuesta, historial y preparación de evidencia, captura y concordancia de lecturas, y supervisión multisede y pérdidas. Se contrastan mediante las métricas y condiciones del capítulo VIII; la facilidad de uso no sustituye una medición de impacto de negocio.

**7. What's the most important thing we need to learn first?**

Se necesita comprender si los usuarios pueden interpretar el estado y la vigencia de la información y si es viable capturar los datos requeridos por los experimentos. También deben examinarse las condiciones de adopción y contratación. Las brechas y dependencias se organizan como preguntas en 8.1, sin asumir evidencia que todavía no existe.

**8. What's the least amount of work we need to do to learn the next most important thing?**

Preparar recorridos acotados de consulta, atención e historial y revisar la disponibilidad de lecturas y registros, usando solo los datos necesarios y con autorización de los participantes. Las entrevistas y pruebas de tareas pueden orientar ajustes de comprensión; la calibración requiere mediciones de referencia y los efectos de negocio requieren sus propios pilotos y líneas base. El siguiente incremento debe responder al aprendizaje registrado, no únicamente a una funcionalidad solicitada.

## 1.3. Segmentos objetivo

Se definen dos segmentos según sus tareas y responsabilidades en el dominio. Las características propuestas orientan el reclutamiento y deben contrastarse con participantes reales; las estadísticas de establecimientos describen el contexto de las organizaciones y no la edad, el sexo, el ingreso ni las preferencias de sus trabajadores.

**Segmento 1: Personal operativo de almacenes farmacéuticos**

- **Descripción y tareas:** personal que consulta o registra condiciones de conservación, revisa dispositivos y participa en la comunicación o atención de desviaciones.
- **Características ocupacionales:** operarios logísticos, técnicos de farmacia y responsables operativos de almacén. No se dispone de una distribución demográfica verificada para establecer un rango de edad o un nivel socioeconómico.
- **Ámbito geográfico propuesto:** organizaciones participantes en el Perú. El reclutamiento depende de acceso autorizado; no se afirma una concentración de usuarios en una ciudad o distrito sin una fuente pertinente.
- **Necesidades y preferencias por contrastar:** claridad de estados, reconocimiento de lecturas antiguas, continuidad entre turnos y facilidad de registro. La familiaridad con móviles y computadoras debe comprobarse, no presuponerse.
- **Sustento estadístico y límite:** el diagnóstico del MINSA publicado en 2024 informa 97,13 % de capacidad instalada inadecuada en el primer nivel al cierre de diciembre de 2023 (Ministerio de Salud, 2024, sección 9.1.1). Este dato contextualiza las condiciones del sector; no cuantifica usuarios potenciales ni demuestra que el monitoreo resolverá una brecha física.

**Segmento 2: Entidades de salud y gestores farmacéuticos**

- **Descripción y tareas:** organizaciones y responsables que supervisan una o varias sedes, revisan condiciones y recuperan registros para controles internos o auditorías. Incluye gestores farmacéuticos, administradores y responsables de almacén como usuarios propuestos.
- **Características organizacionales:** hospitales, clínicas, farmacias y organizaciones de distribución farmacéutica, públicas o privadas, con operaciones de conservación pertinentes. El tipo, tamaño y número de sedes del piloto deben documentarse al seleccionar participantes.
- **Ámbito geográfico propuesto:** establecimientos de las organizaciones participantes en el Perú; el alcance del piloto no equivale a cobertura nacional.
- **Diferenciación de roles:** la organización sería la contratante y sus gestores los usuarios. El MINSA y otras autoridades se consideran partes interesadas externas; no se presupone que contraten el sistema ni que tengan acceso operativo a él.
- **Sustento estadístico y límite:** el cuadro de la sección 9.1.1 del diagnóstico de 2024 considera 9 063 establecimientos del primer nivel para el cierre de 2023 (Ministerio de Salud, 2024). Ese universo no incluye por sí solo a todos los tipos de organización del segmento ni permite estimar demanda, disposición a pagar o mercado alcanzable.

**Criterio de uso de las fuentes:** los datos históricos conservan su año y ámbito; no se presentan como un censo actualizado a 2026. Las deficiencias de infraestructura y el caso de fiscalización motivan la investigación, pero no acreditan pérdidas específicas ni beneficios de KairoLabs. La caracterización se ampliará únicamente con fuentes y registros verificables, conservando la separación entre hechos, supuestos y resultados.

**Referencias utilizadas en el capítulo**

- Contraloría General de la República. (2025, 17 de noviembre). *Contraloría advierte inadecuado almacenamiento de medicamentos e historias clínicas en Hospital de Tingo María.* https://www.gob.pe/institucion/contraloria/noticias/1291073-contraloria-advierte-inadecuado-almacenamiento-de-medicamentos-e-historias-clinicas-en-hospital-de-tingo-maria
- Gothelf, J. (2013). *Lean UX: Applying Lean Principles to Improve User Experience.* O'Reilly Media. https://www.oreilly.com/library/view/lean-ux/9781449366834/copyright.html
- Ministerio de Salud. (2015). *Resolución Ministerial N.° 132-2015/MINSA: aprobación del Manual de Buenas Prácticas de Almacenamiento.* https://www.digemid.minsa.gob.pe/webDigemid/normas-legales/2015/resolucion-ministerial-n-132-2015-minsa/
- Ministerio de Salud. (2024). *Diagnóstico de la situación de brechas de infraestructura o de acceso a servicios del sector Salud 2026–2028*, sección 9.1.1, tabla 6 (datos al cierre de diciembre de 2023). https://cdn.www.gob.pe/uploads/document/file/6799983/5887860-db-sector-salud-agosto-2024-vf.pdf?v=1724119883

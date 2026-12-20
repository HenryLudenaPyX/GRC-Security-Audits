
**AUDITORÍA INFORMÁTICA**  

**PROYECTO – ALTERNATIVA 2**  
**INFORME DETALLADO**

**GAP Análisis de Requerimientos Mínimos de Seguridad de TI alineados con NIST SP 800-53A**  
*Caso de estudio: EmpresaX S.A.*

**Integrantes:**
* Daniel Jaramillo
* Nayeli Leiva
* Henry Ludeña
* Joel Ximenez

Quito, Ecuador  
30 de noviembre de 2026

---

## Tabla de contenidos

1. Introducción
2. Objetivos
   * 2.1 Objetivo general
   * 2.2 Objetivos específicos
3. Alcance
4. Resumen empresarial
   * 4.1 Identificación de la organización
   * 4.2 Misión
   * 4.3 Visión
   * 4.4 Filosofía
   * 4.5 Herramientas y tecnologías
   * 4.6 Estructura organizacional
5. Desarrollo de la evaluación
   * 5.1 Responsable en la organización de la Seguridad de TI
   * 5.2 Metodología
   * 5.3 Requerimientos evaluados alineados con NIST SP 800-53A
   * 5.4 Evidencias documentales
6. Resultados
   * 6.1 Matriz de autoevaluación para los requerimientos de seguridad y sus controles
   * 6.2 Escala para definir el nivel de madurez de los requerimientos evaluados
   * 6.3 Requerimientos evaluados
     * 6.3.1 Requerimientos 1: Administrativos (44 %)
     * 6.3.2 Requerimientos 2: Operacionales (40 %)
     * 6.3.3 Requerimientos 3: Técnicos (49 %)
   * 6.4 Nivel de madurez de controles por requerimientos
   * 6.5 Cumplimiento por familia de controles NIST
7. Conclusiones
8. Recomendaciones
9. Referencias
* Anexos
  * Anexo A. Plataforma de seguridad y escalamiento
  * Anexo B. Alertas y procedimientos vSOC
  * Anexo C. Comunicación de acceso al SIEM
  * Anexo D. Ficha de la reunión de validación

---

## 1. Introducción

El presente informe documenta el análisis de brechas (GAP) de los requerimientos mínimos de seguridad de TI de EmpresaX S.A., empresa ecuatoriana de servicios de ciberseguridad, frente a la matriz «Auditoría de Requerimientos Mínimos de Seguridad TI» de la asignatura, alineada con la publicación NIST SP 800-53A Rev. 5. Esta publicación establece procedimientos para evaluar si los controles de seguridad y privacidad del catálogo NIST SP 800-53 están implementados correctamente, operan según lo previsto y producen el resultado esperado.

La evaluación combinó la revisión de documentos y registros de la empresa con una reunión de validación con el responsable de Seguridad de TI, en la que se confirmaron la existencia, el estado y el porcentaje de cumplimiento de cada requerimiento. Los resultados se expresan como porcentaje de cumplimiento por requerimiento y por tipo de control (administrativos, operacionales y técnicos), y como nivel de madurez según la escala de capacidad de procesos definida en el enunciado del proyecto.

En términos generales, EmpresaX S.A. alcanza un 44 % de cumplimiento sobre los 56 requerimientos aplicables y un nivel de madurez promedio de 1,3 sobre 5. La empresa muestra fortalezas en monitoreo continuo, respuesta a incidentes y registros de auditoría, y brechas importantes en la formalización de políticas, la continuidad del negocio y la seguridad del personal.

## 2. Objetivos

### 2.1 Objetivo general

Evaluar la existencia formal, documentada y en operación de los requerimientos mínimos de seguridad de TI de EmpresaX S.A., con el fin de identificar las brechas respecto de la matriz de evaluación alineada con NIST SP 800-53A y proponer acciones para cerrarlas.

### 2.2 Objetivos específicos

* Identificar el documento de soporte de cada uno de los 63 requerimientos administrativos, operacionales y técnicos de la matriz.
* Evaluar cada control y asignarle un porcentaje de cumplimiento validado con el responsable de Seguridad de TI de la empresa.
* Determinar el nivel de madurez actual de los controles por tipo de requerimiento según la escala de capacidad de procesos (0 a 5) y representarlo en un gráfico radial.
* Formular conclusiones y recomendaciones priorizadas para el tratamiento de las brechas identificadas.

## 3. Alcance

La evaluación comprende los 63 requerimientos de la matriz: 17 administrativos, 27 operacionales y 19 técnicos, aplicados a EmpresaX S.A. como organización. Las evidencias revisadas corresponden al periodo de abril a noviembre de 2026. Se aplicaron los métodos de evaluación *examinar* (revisión de documentos y registros) y *entrevistar* (reunión de validación) de NIST SP 800-53A; no se ejecutaron pruebas técnicas sobre los sistemas ni inspección directa de configuraciones.

Para interpretar los resultados se consideraron las siguientes condiciones:

* **Servicios a clientes como evidencia.** Varios procesos de EmpresaX (monitoreo, respuesta a incidentes, escaneo de vulnerabilidades) se ejecutan como servicio a sus clientes. Los informes de esos servicios se aceptan como evidencia de que el proceso existe y opera dentro de la empresa. En el cuerpo del informe los clientes se identifican como Cliente A, B y C.
* **Seguridad física no aplicable.** La operación es remota y las plataformas están en la nube, por lo que los siete requerimientos de seguridad física (O18 a O24) se calificaron como N/A y no entran en el promedio. El responsable de Seguridad de TI confirmó que la empresa no dispone de oficina con control de acceso propio. Si estos requerimientos se contaran como 0 %, el cumplimiento operacional bajaría de 40 % a 30 %.
* **Documentos reservados.** La política de seguridad (A1), el plan de contingencia (O4) y las listas de usuarios y cuentas (T3, T4 y T6) existen según el responsable, pero no se entregaron copias por su sensibilidad. Se les asignó 50 % por existencia confirmada, sin revisión de contenido.
* **Protección de datos.** Las capturas de los anexos se incluyen con las direcciones de correo electrónico y teléfonos tapados. No se incluyen credenciales, direcciones IP ni URL internas.

## 4. Resumen empresarial

EmpresaX S.A. es una empresa ecuatoriana de ciberseguridad, agnóstica de fabricante, que ofrece a clientes corporativos monitoreo de seguridad (SOC/vSOC 24x7), operaciones de seguridad (CyberOps), integración y administración de SIEM/SOAR, gestión de firewalls y gobierno de ciberseguridad. Su personal trabaja de forma remota y las plataformas del centro de operaciones de seguridad funcionan en la nube.

### 4.1 Identificación de la organización

| Campo | Información |
| ----- | ----- |
| Razón social | EmpresaX S.A. |
| Actividad económica | Servicios informáticos y de ciberseguridad. |
| Domicilio | Calle ficticia, Quito – Ecuador. |
| Modalidad de operación | Trabajo remoto; plataformas del SOC en la nube. |
| Responsable de Seguridad de TI | Persona A – Coordinador SOC. |

*Tabla 1. Datos generales de la organización evaluada.*

### 4.2 Misión

Proteger los activos digitales de nuestros clientes mediante la gestión efectiva del riesgo cibernético, ofreciendo servicios especializados de seguridad y gobierno de ciberseguridad, a través de operaciones confiables y estratégicas, orientadas a la calidad del servicio, la satisfacción del cliente y la mejora continua. Como organización agnóstica de fabricante, nos enfocamos en brindar soluciones imparciales y adaptadas a las necesidades de cada cliente, garantizando su resiliencia frente a las amenazas actuales y futuras.

### 4.3 Visión

Ser el aliado estratégico líder en ciberseguridad en la región, reconocido por nuestra innovación, excelencia operativa y compromiso con la calidad, con la capacidad de transformar los riesgos cibernéticos en oportunidades de mejora continua. Aspiramos a construir un entorno digital más seguro y confiable, impulsando la confianza en las operaciones de nuestros clientes a través de servicios de clase mundial, soluciones personalizadas y un enfoque independiente de fabricantes.

### 4.4 Filosofía

EmpresaX proporciona soluciones efectivas y únicas para las amenazas de ciberseguridad y los requisitos de cumplimiento de TI de cada cliente. La compañía se basa en el compromiso de diseñar soluciones específicas y personalizadas que aborden los desafíos de seguridad de la información que enfrentan los diferentes tipos de empresas y organizaciones.

### 4.5 Herramientas y tecnologías

| Categoría | Herramienta | Uso |
| ----- | ----- | ----- |
| SIEM | Wazuh (en nube) y consola CIOC | Manager, indexer y dashboard; snapshots a almacenamiento en nube. |
| SOAR | D3 SOAR | Orquestación de alertas, playbooks y creación automática de tickets. |
| Tickets | Jira y ticketeras de clientes | Gestión de eventos, incidentes y requerimientos. |
| XDR / endpoint | Trend Vision One, Apex One, Microsoft Defender, Sophos | Detección y protección de endpoints; vinculación de alertas al SIEM. |
| Red | Fortinet y FortiAnalyzer | Firewalls, VPN y análisis de logs. |
| Vulnerabilidades | Nessus y módulo de Wazuh | Escaneos y reportes con puntaje CVSS. |
| Correo y web | Trend Micro Email Security, WAF | Protección de correo y de aplicaciones web. |
| Acceso | SSO con MFA, gestor de contraseñas | Ingreso a plataformas y custodia de claves. |

*Tabla 2. Herramientas tecnológicas de la empresa.*

### 4.6 Estructura organizacional

Según el organigrama v02 (ATL-SC-DO-006, 02/03/2026), elaborado por Talento Humano, revisado por la Coordinación de Gobierno y aprobado por la Gerencia General, la empresa se organiza así:

* Gerencia General, Gerencia Técnica, Talento Humano y Jefatura Administrativa/Financiera con una coordinación administrativa.
* Jefatura SOC (operadores N1 y N2, consultor SOAR/inteligencia, consultores SIEM), Coordinación de Gobierno (especialista en ciberseguridad, analistas y consultores) y Coordinación de CyberOps (consultores cloud, CyberOps N1/N2 y asesor de mesa de servicio).
* Key Account Manager y Administrador de Proyectos.

| Área | Actividades principales |
| ----- | ----- |
| SOC | Notificación y revisión de alertas; respuesta a incidentes (detección, análisis, contención, erradicación, recuperación y post-incidente); identificación de falsos positivos; definición de casos de uso. |
| CyberOps | Cuadre de inventarios; administración de políticas de WAF y endpoint con control de cambios; Email Security y Cloud App Security; health checks; escaneos con Nessus y tickets de remediación; escalamiento a fabricantes. |
| SIEM / SOAR | Integración de consolas y fuentes; colectores y rotación de logs; agentes Wazuh; decoders, reglas y casos de uso; rotación de índices y snapshots; dashboards para clientes. |
| Gestión de firewalls | Conectividad, políticas, perfiles de seguridad, VPN, VLAN y enrutamiento; actualización de versiones; revisión de permisos; inventario de políticas; hardening. |
| Gobierno | Gobierno y cumplimiento de seguridad para los clientes. |

*Tabla 3. Actividades por área.*

## 5. Desarrollo de la evaluación

### 5.1 Responsable en la organización de la Seguridad de TI

Según el organigrama, las funciones de seguridad se reparten entre la Jefatura SOC y la Coordinación de Gobierno. Para esta evaluación actuó como responsable de Seguridad de TI el Coordinador SOC, quien además es el segundo nivel de escalamiento del servicio vSOC 24x7.

| Campo | Información |
| ----- | ----- |
| Nombre | Persona B |
| Cargo | Coordinador SOC – Responsable de Seguridad de TI |
| Participación | Proporcionó y confirmó los documentos de soporte, validó la evaluación, el porcentaje y la observación de cada requerimiento, y confirmó la no aplicabilidad de la seguridad física. |
| Fecha de la reunión de validación | 02 de noviembre de 2026 (ver Anexo D) |

*Tabla 4. Responsable de Seguridad de TI.*

### 5.2 Metodología

La evaluación siguió cuatro etapas:

1. **Recolección de evidencias.** Se solicitaron políticas, manuales, informes, registros y capturas de las plataformas. Cada evidencia recibió un identificador (EV-01 a EV-18) para su trazabilidad.
2. **Correspondencia con la matriz y con NIST.** Cada evidencia se asoció con los requerimientos de la matriz y cada requerimiento con su familia de controles NIST SP 800-53 (sección 5.3).
3. **Validación con el responsable.** En reunión con el responsable de Seguridad de TI se revisaron los 63 requerimientos fila por fila, aplicando los métodos *examinar* y *entrevistar* de NIST SP 800-53A. Se confirmaron documentos, estados (formal, borrador, en implementación o inexistente) y porcentajes.
4. **Calificación y madurez.** Se asignó a cada requerimiento un porcentaje de cumplimiento, una evaluación y un nivel de madurez (sección 6.2). Los promedios por tipo excluyen los requerimientos N/A.

Los criterios para la columna «Evaluación controles» fueron los siguientes:

| Evaluación | % de cumplimiento | Criterio |
| ----- | ----- | ----- |
| Cumple | 80 % – 100 % | El control existe, está documentado o registrado de forma verificable y opera. |
| Parcial | 30 % – 79 % | El control existe u opera, pero le falta formalización, cobertura, aprobación o evidencia completa. |
| No cumple | 0 % – 29 % | No hay evidencia, o solo hay prácticas aisladas o controles en implementación. |
| N/A | — | No aplica por el modelo de operación de la empresa; no entra en el promedio. |

*Tabla 5. Criterios de evaluación de controles.*

### 5.3 Requerimientos evaluados alineados con NIST SP 800-53A

NIST SP 800-53A organiza los procedimientos de evaluación según las familias de controles de NIST SP 800-53 Rev. 5. La Tabla 6 muestra cómo los 63 requerimientos de la matriz se distribuyen entre las 19 familias. Un requerimiento puede corresponder a más de una familia; por ejemplo, las bitácoras de respaldo (O14) se relacionan con la planificación de contingencias (CP) y con la auditoría (AU).

| Familia | Nombre | Requerimientos de la matriz | Nº | % prom. |
| ----- | ----- | ----- | ----- | ----- |
| AC | Control de acceso | T1, T3, T4, T6, T9, T10, T12, T16, T17 | 9 | 58 % |
| AT | Concienciación y formación | O1 | 1 | 0 % |
| AU | Auditoría y rendición de cuentas | O14, O16, T10, T11, T16, T17, T18, T19 | 8 | 61 % |
| CA | Evaluación, autorización y monitoreo | A3, A4 | 2 | 85 % |
| CM | Gestión de la configuración | A14, A15, A16, A17, O2, O3, T5, T7, T11, T14, T15 | 11 | 46 % |
| CP | Planificación de contingencias | O4, O6, O7, O8, O9, O10, O11, O12, O13, O14, T14, T15 | 12 | 26 % |
| IA | Identificación y autenticación | T2 | 1 | 40 % |
| IR | Respuesta a incidentes | O15 | 1 | 85 % |
| MP | Protección de medios | O17 | 1 | 20 % |
| PE | Protección física y ambiental | O18, O19, O20, O21, O22, O23, O24 | 7 | N/A |
| PL | Planificación | A1, O5 | 2 | 50 % |
| PM | Gestión del programa | A1, T8 | 2 | 60 % |
| PS | Seguridad del personal | A2, O25 | 2 | 10 % |
| PT | Procesamiento y transparencia de PII | A5 | 1 | 0 % |
| RA | Evaluación de riesgos | A5, A6, A7, A8, A9, A10 | 6 | 48 % |
| SA | Adquisición de sistemas y servicios | A11, A12, A13, T5, T13 | 5 | 34 % |
| SC | Protección de sistemas y comunicaciones | T19 | 1 | 40 % |
| SI | Integridad del sistema y la información | A3, A4, A10, O26, O27, T19 | 6 | 71 % |
| SR | Gestión de riesgos de la cadena de suministro | A12 | 1 | 40 % |

*Tabla 6. Correspondencia de los requerimientos con las familias de controles NIST SP 800-53 Rev. 5.*

### 5.4 Evidencias documentales

| ID | Documento | Código / versión / fecha | Estado | Respalda |
| ----- | ----- | ----- | ----- | ----- |
| EV-01 | Manual de Usuario SOAR D3 | ATL-MO-MA-001 · v01 · 08/04/2026 | Formal (elaboró, revisó, aprobó) | A3, A13, O15, O16, T1, T5 |
| EV-02 | Instructivo de acceso a la plataforma SIEM y comunicación del cambio a SSO con MFA (Anexo C.1) | ATL-MO-IN-002 · v2.0 · 17/09/2026 | Formal, TLP:RED | A13, T1, T4, T5 |
| EV-03 | Guía de instalación de agente SIEM | ATL-MO-MA-024 · v1.0 · 25/11/2026 | Formal, TLP:RED | A13, T5, T7 |
| EV-04 | Guía de desinstalación de agente SIEM | ATL-MO-MA-022 · v1.0 · 29/09/2026 | Formal, TLP:RED | A13, T5 |
| EV-05 | Guía de instalación de agente Wazuh 4.13.1 | Sin código ni fecha | Sin control documental; contiene credenciales | T7 |
| EV-06 | Organigrama | ATL-SC-DO-006 · v02 · 02/03/2026 | Formal (elaboró, revisó, aprobó) | O5, T3, T8, T9 |
| EV-07 | Catálogo de actividades por servicio | Sin código ni fecha | Documento interno | A8, O2, O3, T8, T11, T19 |
| EV-08 | Matriz de asignación de tickets (L1/L2/L3, SLA) | Actualizada feb-2026 | Borrador con comentarios abiertos | A12, O15, T9 |
| EV-09 | Informe mensual de resultados vSOC (Cliente A) | 06/08/2026 | Formal | A4, T10, T16 |
| EV-10 | Informe de seguimiento (Cliente B) | 01/10/2026 | Formal | A4, T16, T17 |
| EV-11 | Revisión semanal de tickets vSOC (Cliente C), 64 diapositivas | 24/11/2026 | Formal | A4, A10, O2, O26, O27, T11 |
| EV-12 | Reporte de vulnerabilidades activas con CVSS (Cliente A) | 18/08/2026 | Reporte exportado | A9 |
| EV-13 | Anti-Malware Report | 17/11/2026 | Reporte exportado, sin datos | O26 |
| EV-14 | Consola Trend Vision One: productos y unidades contratadas (Anexo A.1) | 2026 | Captura de consola | A15, O26, O27, T19 |
| EV-15 | Matriz de escalamiento del servicio vSOC (Anexo A.2) | 2026 | Formal | O15 |
| EV-16 | Tickets Jira generados por alertas (Anexo B.1) | 22–27/10/2026 | Registro del sistema | O14, O16, O26 |
| EV-17 | Repositorio de manuales de procedimientos vSOC (Anexo B.2) | ATL-MO-MA-001 a 004 | Repositorio documental | A13 |
| EV-18 | Metodología y matriz de riesgos OWASP Risk Rating | Sin dato | Existencia confirmada en la reunión; no entregada | A6, A7 |

*Tabla 7. Catálogo de evidencias revisadas.*

## 6. Resultados

### 6.1 Matriz de autoevaluación para los requerimientos de seguridad y sus controles

La matriz de autoevaluación se completó para los 63 requerimientos con su documento de soporte, evaluación, porcentaje de cumplimiento, nivel de madurez y observación (sección 6.3). La Tabla 8 resume los resultados por tipo de requerimiento; la brecha (GAP) es la diferencia entre el 100 % esperado y el cumplimiento obtenido.

| Tipo | Total | Aplicables | Cumple | Parcial | No cumple | N/A | % cumplimiento | Brecha |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| Administrativos | 17 | 17 | 4 | 7 | 6 | 0 | 44 % | 56 % |
| Operacionales | 27 | 20 | 4 | 9 | 7 | 7 | 40 % | 60 % |
| Técnicos | 19 | 19 | 2 | 14 | 3 | 0 | 49 % | 51 % |
| **Total** | **63** | **56** | **10** | **30** | **16** | **7** | **44 %** | **56 %** |

*Tabla 8. Resumen de cumplimiento por tipo de requerimiento.*

[Aquí va una imagen]  
*Figura 1. Estado de los requerimientos y porcentaje de cumplimiento por tipo.*

Ningún tipo de requerimiento supera el 50 %. Los técnicos tienen el mejor resultado (49 %), pero la mayoría de sus controles están en estado parcial (14 de 19): existen prácticas y herramientas sin una política escrita que las respalde. Los administrativos (44 %) muestran el contraste más marcado: el monitoreo y los informes son sólidos, pero seis requerimientos no cumplen. Los operacionales (40 %) tienen el resultado más bajo, por la falta de pruebas del plan de contingencia, de concientización y de procedimientos de respaldo.

### 6.2 Escala para definir el nivel de madurez de los requerimientos evaluados

Se utilizó la escala de seis niveles de capacidad de procesos del enunciado del proyecto, basada en el modelo de evaluación de procesos de ISO/IEC 15504 y COBIT. Cada nivel solo se alcanza cuando el nivel inferior se ha logrado por completo.

| Nivel | Proceso | Atributos | Criterio aplicado a cada control |
| ----- | ----- | ----- | ----- |
| 0 | Incompleto | — | No hay evidencia de que el control se ejecute o no alcanza su propósito. |
| 1 | Ejecutado | Ejecución del proceso | El control se realiza y alcanza su propósito, pero de forma informal, parcial o en implementación. |
| 2 | Gestionado | Gestión de la ejecución; gestión de los productos de trabajo | El control se ejecuta de forma planificada y supervisada, con registros o informes recurrentes y responsables definidos. |
| 3 | Establecido | Definición del proceso; despliegue del proceso | Existe un procedimiento formal (código, versión, aprobación) que se aplica de forma consistente. |
| 4 | Predecible | Medición del proceso; control del proceso | El control se mide con indicadores y opera dentro de límites definidos. |
| 5 | Optimizado | Innovación del proceso; optimización del proceso | El control se mejora continuamente según metas presentes y futuras. |

*Tabla 9. Escala de niveles de capacidad y criterio de asignación.*

Cada control recibió un nivel de 0 a 5 según el criterio de la Tabla 9. El nivel de cada tipo de requerimiento es el promedio de los niveles de sus controles aplicables. Ningún control alcanzó los niveles 4 o 5, porque no se evidenciaron indicadores con límites definidos ni ciclos formales de mejora.

### 6.3 Requerimientos evaluados

Las tablas 10 a 12 presentan la matriz de autoevaluación completa, validada con el responsable de Seguridad de TI. Los identificadores de evidencia entre corchetes remiten a la Tabla 7. Abreviaturas de área: TI = Tecnología de la Información; Adm. = Administrativo; TH = Talento Humano.

#### 6.3.1 Requerimientos 1: Administrativos (44 %)

| \# | Requerimiento | NIST / Área | Documento de soporte | Evaluación controles | % | Nivel | Observación |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| A1 | Políticas de Seguridad de la Información | PL / PM · TI | Política de seguridad de la información (existencia confirmada por el responsable; contenido reservado). | Parcial | 50 % | 2 | Existe y está vigente según el responsable de Seguridad de TI. No se entregó copia por confidencialidad; no fue posible revisar su contenido, versión ni aprobación. |
| A2 | Política de seguridad del personal | PS · Adm. y TH | No evidenciado. Solo existe la práctica de cumplir el horario en teletrabajo. | No cumple | 10 % | 0 | No hay política escrita de seguridad para el personal ni para teletrabajo (uso de VPN, cifrado, equipos personales). Hallazgo. |
| A3 | Procedimientos relativos al monitoreo continuo de controles de seguridad del sistema de información | CA / SI · TI | Manual de Usuario SOAR D3 (ATL-MO-MA-001, v01, 08/04/2026) [EV-01]. | Cumple | 80 % | 3 | Formalizado (elaboró, revisó, aprobó). Define el ciclo de vida del evento, la clasificación MITRE y el veredicto FP/VP. Es la versión 01: no hay evidencia de revisiones periódicas. |
| A4 | Informe de Monitoreo de Seguridad | CA / SI · TI | Informe mensual vSOC (Cliente A) [EV-09]; seguimiento mensual (Cliente B) [EV-10]; revisión semanal de tickets (Cliente C) [EV-11]. | Cumple | 90 % | 3 | Informes periódicos con alertas, tickets, incidentes, conclusiones y recomendaciones. Corresponden a los servicios que EmpresaX presta a sus clientes. |
| A5 | Evaluación del Impacto a la Privacidad | PT / RA · TI | No evidenciado. | No cumple | 0 % | 0 | El responsable no presentó una evaluación de impacto ni un análisis de tratamiento de datos frente a la Ley Orgánica de Protección de Datos Personales (LOPDP). |
| A6 | Política y Procedimiento para la Evaluación del Riesgo de Seguridad de Información | RA · TI | Metodología de análisis de riesgos basada en OWASP Risk Rating [EV-18]. | Parcial | 50 % | 2 | La metodología está definida y en uso. No se presentó una política o procedimiento aprobado ni la frecuencia de revisión. |
| A7 | Informe de Evaluación del Riesgo | RA · TI | Matriz de riesgos (OWASP Risk Rating) [EV-18]. | Parcial | 50 % | 2 | La matriz existe. No se evidenció la fecha de última actualización, los responsables ni el plan de tratamiento. |
| A8 | Procedimientos relativos al escaneo de vulnerabilidades | RA · TI | Catálogo de actividades del servicio CyberOps: escaneos con Nessus y tickets de vulnerabilidades [EV-07]. | Parcial | 50 % | 2 | La actividad está definida y se ejecuta. No hay procedimiento formal que fije frecuencia, alcance y responsables. |
| A9 | Resultados del escaneo de vulnerabilidades | RA · TI | Reporte de vulnerabilidades activas por equipo con CVSS (18/08/2026, Cliente A) [EV-12]: 2.946 registros, 594 CVE únicos, 65 equipos. | Cumple | 90 % | 2 | Evidencia concreta con puntaje CVSS y fuente NVD. Alerta: 2.805 registros (95 %) son de severidad crítica. |
| A10 | Parches y registros de gestión de vulnerabilidades | SI / RA · TI | Tickets de vulnerabilidades en Jira; seguimiento de vPatch y Security Command Center; periodo de freezing hasta el 05/01/2027 con evaluación de impacto [EV-11]. | Parcial | 50 % | 1 | Hay gestión por tickets, pero el volumen de vulnerabilidades críticas activas indica que la remediación no avanza al ritmo de la detección. |
| A11 | Políticas y Procedimientos de Adquisición de Sistemas y Servicios | SA · TI | No evidenciado. | No cumple | 0 % | 0 | No se presentaron procedimientos de adquisición ni criterios de seguridad para la compra de sistemas o servicios. |
| A12 | Contratos de Adquisición de Sistemas de Información o Servicios, incluye SLA | SA / SR · TI | Matriz de asignación de tickets con niveles L1/L2/L3, prioridades y tiempos de respuesta y resolución [EV-08]. | Parcial | 40 % | 1 | Los SLA operativos están documentados, pero la matriz está en borrador (comentarios abiertos). No se revisaron contratos de adquisición. |
| A13 | Documentación de Sistemas de Información que incluya Guía del Administrador y Guía del Usuario | SA · TI | Manual SOAR D3 [EV-01]; Instructivo de acceso al SIEM v2.0 [EV-02]; guías de instalación y desinstalación del agente SIEM v1.0 [EV-03, EV-04]; repositorio de manuales vSOC [EV-17]. | Cumple | 80 % | 3 | Guías con control documental (código, versión, autor, aprobador y clasificación TLP). |
| A14 | Procedimientos relativos a restricciones de uso de software | CM · TI | Bloqueo de sitios y aplicaciones de mensajería en implementación; control de USB en el antivirus de endpoint. | No cumple | 25 % | 1 | Controles técnicos en curso, sin procedimiento formal. |
| A15 | Documentación de Licencias de software (Inventario de licencias) | CM · TI | Seguimiento de licenciamiento y créditos de Trend Vision One [EV-14]. | Parcial | 40 % | 1 | Cubre las licencias de las herramientas de seguridad. No hay inventario general de software. |
| A16 | Listado de Restricciones de Uso del Software | CM · TI | No evidenciado como listado. | No cumple | 10 % | 0 | Existen bloqueos en implementación, pero no un listado formal de software autorizado o restringido. |
| A17 | Procedimientos de control de Software instalado por el usuario | CM · TI | Pruebas de control de instaladores (msiexec) en el control de aplicaciones. | No cumple | 25 % | 1 | En implementación, sin procedimiento formal. |
| **Promedio del tipo de requerimiento (sin N/A)** | | | | | **44 %** | **1,4** | |

*Tabla 10. Matriz de autoevaluación: requerimientos administrativos.*

**Lectura.** Los controles de monitoreo (A3, A4), resultados de escaneo (A9) y documentación de sistemas (A13) cumplen. Las brechas principales son la ausencia de política de seguridad del personal (A2), de evaluación de impacto a la privacidad (A5) y de procedimientos de adquisición (A11), además de controles de software que siguen en implementación (A14, A16, A17). El reporte de vulnerabilidades muestra que el 95 % de los registros activos son críticos, lo que indica que la remediación (A10) no avanza al ritmo de la detección.

#### 6.3.2 Requerimientos 2: Operacionales (40 %)

| \# | Requerimiento | NIST / Área | Documento de soporte | Evaluación controles | % | Nivel | Observación |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| O1 | Políticas y Procedimientos de Concientización y Entrenamiento en seguridad | AT · TI | No evidenciado. | No cumple | 0 % | 0 | No se presentaron planes de capacitación, registros de asistencia ni campañas de simulación de phishing. |
| O2 | Procedimientos relativos a la Configuración de Línea Base de los Sistemas de Información | CM · TI | Security Configuration Assessment (SCA) con servidores en grupos de hardening; health checks de plataformas; hardening de firewalls [EV-07, EV-11]. | Parcial | 70 % | 2 | La línea base se evalúa de forma recurrente. Falta un documento de estándar de configuración aprobado. |
| O3 | Registros de Inventario de los componentes de los Sistemas de Información | CM · TI | Cuadre de inventarios (endpoints, servidores, sitios WAF, redes, FortiAnalyzer, activos obsoletos); reportes de equipos offline en el SIEM [EV-07]. | Parcial | 75 % | 2 | Inventarios definidos como actividad y revisados semanalmente. |
| O4 | Plan de Contingencia | CP · TI | Plan de contingencia (existencia confirmada por el responsable; contenido reservado). | Parcial | 50 % | 2 | Existe según el responsable de Seguridad de TI. No se entregó copia; no fue posible revisar alcance, roles ni tiempos de recuperación. |
| O5 | Documentos de la Planificación IT | PL · TI | Seguimiento de proyectos y pendientes con responsable, estado y fecha; rol de Administrador de Proyectos [EV-06]. | Parcial | 50 % | 2 | Hay planificación operativa. No se presentó un plan estratégico de TI. |
| O6 | Pruebas del Plan de Contingencias | CP · TI | No evidenciado. | No cumple | 0 % | 0 | El responsable no presentó un programa ni registros de pruebas del plan. |
| O7 | Resultados de Pruebas del Plan de Contingencias | CP · TI | No evidenciado. | No cumple | 0 % | 0 | Sin pruebas no existen resultados ni acciones correctivas. |
| O8 | Procedimientos relativos a Revisiones y Actualizaciones del Plan de Contingencia | CP · TI | No evidenciado. | No cumple | 0 % | 0 | No hay historial de revisiones ni frecuencia de actualización definida. |
| O9 | Procedimientos relativos a Sitios de almacenamiento alterno | CP · TI | Configuración de snapshots del SIEM hacia almacenamiento en nube. | Parcial | 40 % | 1 | Existe respaldo fuera de la plataforma principal, sin procedimiento formal. |
| O10 | Definición de Sitio de Almacenamiento Alterno | CP · TI | Almacenamiento en nube para snapshots. | Parcial | 30 % | 1 | El sitio alterno es implícito; no hay documento que lo defina. |
| O11 | Procedimientos relativos a Servicios de Telecomunicaciones Alterno | CP · TI | No evidenciado. Operación remota y en nube. | No cumple | 10 % | 0 | No hay alternativa documentada de conectividad para el personal remoto ni para el SOC. |
| O12 | Procedimientos de recuperación y reconstitución de la Información | CP · TI | Snapshots y rotación de índices del SIEM. No se presentó procedimiento de restauración. | Parcial | 30 % | 1 | Existe capacidad técnica; faltan el procedimiento y las pruebas de restauración. |
| O13 | Políticas de Respaldos | CP · TI | Respaldos en el SIEM mediante snapshots. | Parcial | 40 % | 1 | Práctica existente sin política escrita. |
| O14 | Bitácoras de Respaldos y Almacenamiento con firmas de responsabilidad | CP / AU · TI | Trazabilidad en Jira y en la consola SIEM [EV-16]. | Parcial | 40 % | 1 | Hay trazabilidad, pero no firmas de responsabilidad. |
| O15 | Políticas y Procedimientos de Respuesta a Incidentes (mesa de ayuda) | IR · TI | Manual SOAR D3 [EV-01]; matriz de asignación de tickets [EV-08]; matriz de escalamiento [EV-15]; flujo en Jira (detección, análisis, contención, erradicación, recuperación, post-incidente). | Cumple | 85 % | 3 | Proceso definido y operando 24x7 con tres niveles de escalamiento. La matriz de tickets aún tiene comentarios sin resolver. |
| O16 | Registros de Auditoría de operaciones | AU · TI | Logs del SIEM, historial de playbooks SOAR y tickets en Jira [EV-01, EV-16]. | Cumple | 85 % | 2 | Trazabilidad completa del ciclo del evento. |
| O17 | Políticas y Procedimientos de Protección de los Medios (respaldos) | MP · TI | No evidenciado formalmente (snapshots en nube). | No cumple | 20 % | 0 | No se evidenció cifrado ni control de acceso documentado sobre los respaldos. |
| O18 | Políticas de Protección física y ambiental | PE · TI, Adm. y TH | No aplica: operación remota y plataformas en nube. | N/A | N/A | N/A | Responsabilidad del proveedor de nube; su certificación (ISO 27001 / SOC 2) respalda el control. |
| O19 | Diagramas de las facilidades de comunicación y del cableado Data Center | PE · TI | No aplica: no hay Data Center propio. | N/A | N/A | N/A | Infraestructura en nube. |
| O20 | Procedimientos relativos al Monitoreo de acceso físico | PE · TI | No aplica: trabajo remoto. | N/A | N/A | N/A | El responsable confirmó que no existe oficina con control de acceso propio. |
| O21 | Logs o Registros del Acceso Físico, alarma de intrusión y/o equipo de vigilancia | PE · TI | No aplica: trabajo remoto. | N/A | N/A | N/A | Igual que O20. |
| O22 | Logs o Registros de Control de Acceso a las Instalaciones | PE · Adm. | No aplica: trabajo remoto. | N/A | N/A | N/A | Igual que O20. |
| O23 | Documentación del suministro de energía alternativo | PE · TI, Adm. | No aplica: infraestructura en nube. | N/A | N/A | N/A | Responsabilidad del proveedor de nube. |
| O24 | Documentación de Dispositivos/Sistemas de detección y extinción de incendios | PE · Adm. y TH | No aplica: infraestructura en nube. | N/A | N/A | N/A | Responsabilidad del proveedor de nube. |
| O25 | Procedimientos relativos a la Terminación de personal | PS · Adm. y TH, TI | No evidenciado. | No cumple | 10 % | 0 | No hay procedimiento formal de baja. El SSO facilita la revocación de accesos, pero no hay un checklist que asegure la baja en todas las plataformas. |
| O26 | Mecanismos de Protección contra código malicioso | SI · TI | Trend Vision One, Microsoft Defender y Sophos [EV-14]; Anti-Malware Report (17/11/2026) [EV-13]; detecciones en la revisión semanal [EV-11, EV-16]. | Cumple | 85 % | 2 | Protección desplegada y con detecciones registradas. El Anti-Malware Report muestra «No Information» en su ventana de una hora, por lo que no prueba detecciones por sí solo. |
| O27 | Procedimientos relativos a Protección contra el Spam | SI · TI | Administración de Email Security: reglas y filtros aplicados a todos los dominios [EV-11, EV-14]. | Cumple | 80 % | 2 | Control operativo y supervisado semanalmente, sin procedimiento escrito. |
| **Promedio del tipo de requerimiento (sin N/A)** | | | | | **40 %** | **1,1** | |

*Tabla 11. Matriz de autoevaluación: requerimientos operacionales.*

**Lectura.** La respuesta a incidentes (O15), los registros de auditoría (O16) y la protección contra código malicioso y spam (O26, O27) son las fortalezas. La planificación de contingencias es la brecha más grande: el plan existe (O4), pero nunca se ha probado (O6 a O8) y los respaldos dependen de snapshots del SIEM sin política, procedimiento de restauración ni protección documentada de los medios (O9 a O14, O17). Tampoco hay programa de concientización (O1) ni procedimiento de baja de personal (O25).

#### 6.3.3 Requerimientos 3: Técnicos (49 %)

| \# | Requerimiento | NIST / Área | Documento de soporte | Evaluación controles | % | Nivel | Observación |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| T1 | Manual de Políticas y Procedimientos de Seguridad de Control de Acceso a red, sistemas de información y aplicaciones críticas | AC · TI | Instructivo de acceso a la plataforma SIEM (ATL-MO-IN-002, v2.0, SSO con MFA) [EV-02]; acceso al SOAR descrito en su manual [EV-01]. | Parcial | 60 % | 2 | Cubre las plataformas SIEM y SOAR. No hay manual para la red y los demás sistemas. |
| T2 | Políticas de Administración de Contraseñas | IA · TI | Práctica: 12 caracteres con mayúsculas, minúsculas y especiales; gestor de contraseñas; entrega por el jefe inmediato. No documentada. | Parcial | 40 % | 1 | Buena práctica sin política escrita, sin rotación definida ni cambio obligatorio en el primer ingreso. |
| T3 | Lista de usuarios de red | AC · TI | Lista existente con acceso restringido; referencia: organigrama ATL-SC-DO-006 [EV-06]. | Parcial | 50 % | 2 | El responsable confirmó su existencia; no se entregó por sensibilidad. |
| T4 | Lista de usuarios de sistemas de información y aplicaciones críticas | AC · TI | Lista existente con acceso restringido; acceso centralizado por SSO [EV-02]. | Parcial | 50 % | 2 | El responsable confirmó su existencia; no se entregó por sensibilidad. |
| T5 | Documentación Técnica, usuario y diseño de red, sistemas de información y aplicaciones críticas | SA / CM · TI | Guías de instalación y desinstalación de agente (Linux RPM/Debian, Windows, AIX) [EV-03, EV-04]; manual SOAR [EV-01]; instructivo SIEM [EV-02]. | Parcial | 50 % | 2 | No se evidenciaron diagramas de red ni documentos de diseño. |
| T6 | Listado de cuentas activas | AC · TI | Reporte existente, no compartido por sensibilidad. | Parcial | 50 % | 2 | El responsable confirmó su existencia; no se entregó. |
| T7 | Manual de Configuración de red, sistemas de información y aplicaciones críticas | CM · TI | Guía de instalación de agente SIEM v1.0 [EV-03]; guía de agente Wazuh 4.13.1 [EV-05]. | Parcial | 70 % | 2 | La guía de Wazuh no tiene control documental y contiene credenciales en texto plano (hallazgo). |
| T8 | Manual Orgánico Funcional que indique funciones y responsabilidades de cada área | PM · Adm. y TH | Organigrama v02 (ATL-SC-DO-006, 02/03/2026) [EV-06]; catálogo de actividades por área [EV-07]. | Parcial | 70 % | 2 | Funciones definidas por área y organigrama aprobado por Gerencia General. Falta el manual de descripción de cargos. |
| T9 | Segregación de Funciones por Área y Departamento | AC · Adm. y TH | Áreas separadas (SOC, CyberOps, SIEM/SOAR, Gestión de FW, Gobierno); niveles L1/L2/L3 [EV-06, EV-08]. | Parcial | 60 % | 2 | Separación real por áreas, sin matriz formal de segregación de funciones. |
| T10 | Informe de Intentos de acceso Fallidos | AC / AU · TI | Informe mensual (jul-2026): 1.436 de 1.631 alertas altas son fuerza bruta o autenticación fallida [EV-09]; dashboards de inicios de sesión fallidos. | Cumple | 90 % | 2 | Evidencia recurrente y cuantificada (88 % de las alertas altas). |
| T11 | Bitácoras de cambio en la configuración de red, sistemas de información y aplicaciones críticas | CM / AU · TI | Jira; control de cambios de reglas WAF; alertas de modificación de configuración en firewalls; alertas FIM [EV-07, EV-11]. | Parcial | 70 % | 2 | Existe registro de cambios, repartido en varias herramientas. |
| T12 | Procedimiento de bloqueo de sesiones | AC · TI | No evidenciado. | No cumple | 0 % | 0 | No se presentó procedimiento ni se verificó bloqueo por inactividad en el SSO. |
| T13 | Estándares de Documentación de Bases de Datos (Modelo Entidad Relación, Diccionario de Datos) | SA · TI | No evidenciado. | No cumple | 0 % | 0 | No se presentaron estándares, modelos ni diccionarios de datos. |
| T14 | Estándares de Respaldos de la Configuración (red, servidores, BD, sistemas, firewall, Active Directory, aplicaciones críticas) | CP / CM · TI | Snapshots del SIEM. Sin estándar formal. | Parcial | 30 % | 1 | Falta un estándar escrito de respaldo de configuraciones. |
| T15 | Respaldo de la Configuración (red, servidores, BD, sistemas, firewall, Active Directory, aplicaciones críticas) | CP / CM · TI | Snapshots de Wazuh hacia la nube; respaldo de configuración de firewalls sin evidencia. | Parcial | 40 % | 1 | Cobertura parcial de los componentes. |
| T16 | Reportes e Informes de Auditoría de accesos no permitidos a la red y cuentas bloqueadas por intentos fallidos | AU / AC · TI | Informes mensuales: fuerza bruta, deshabilitación de cuentas y accesos administrativos fuera de horario [EV-09, EV-10]. | Cumple | 85 % | 2 | Evidencia recurrente. |
| T17 | Informes de Auditoría de transacciones sensibles, cambios en Base de Datos desde el DBA y Acceso Remoto | AU / AC · TI | Dashboards de accesos a bases de datos, sesiones RDP fuera de horario, DLP y FIM [EV-10]. | Parcial | 75 % | 2 | Buena cobertura. Falta un informe consolidado de cambios en bases de datos. |
| T18 | Procedimiento para sincronización de relojes de los Sistemas de Información | AU · TI | No evidenciado. | No cumple | 0 % | 0 | No se presentó evidencia de configuración NTP en servidores y agentes, lo que afecta la correlación de eventos. |
| T19 | Políticas de Correo Electrónico, de Administración del Firewall (configuración) y de no repudio de información | SI / SC / AU · TI | Gestión de políticas, perfiles y VPN en firewalls; reglas de Email Security [EV-07, EV-14]. | Parcial | 40 % | 1 | La gestión técnica existe; faltan las políticas escritas de correo, firewall y no repudio. |
| **Promedio del tipo de requerimiento (sin N/A)** | | | | | **49 %** | **1,5** | |

*Tabla 12. Matriz de autoevaluación: requerimientos técnicos.*

**Lectura.** Los informes de intentos fallidos y accesos no permitidos (T10, T16) cumplen, y el acceso a las plataformas centrales está documentado con SSO y MFA (T1). La mayoría de controles técnicos son parciales porque se apoyan en prácticas no escritas, como la gestión de contraseñas (T2). No hay evidencia de bloqueo de sesiones (T12), de estándares de bases de datos (T13) ni de sincronización de relojes (T18). La guía de Wazuh (T7) contiene credenciales en texto plano, lo que constituye un hallazgo de riesgo.

### 6.4 Nivel de madurez de controles por requerimientos

| Tipo | Nivel actual | Nivel objetivo | Brecha | Interpretación |
| ----- | ----- | ----- | ----- | ----- |
| Administrativos | 1,4 | 3,0 | 1,6 | Entre ejecutado y gestionado: varios controles se supervisan, pero otros no se ejecutan o no están formalizados. |
| Operacionales | 1,1 | 3,0 | 1,9 | Apenas sobre el nivel 1: muchos controles no se ejecutan (nivel 0) o se ejecutan sin supervisión. |
| Técnicos | 1,5 | 3,0 | 1,5 | Entre ejecutado y gestionado: varios controles se supervisan, pero otros no se ejecutan o no están formalizados. |
| **Promedio general** | **1,3** | **3,0** | **1,7** | **Nivel 1 – Proceso ejecutado, en transición al nivel 2.** |

*Tabla 13. Nivel de madurez actual y objetivo por tipo de requerimiento.*

[Aquí va una imagen]  
*Figura 2. Nivel de madurez de los controles por tipo de requerimiento (escala 0 a 3).*

Se fijó como objetivo el nivel 3 (Establecido), porque los requerimientos mínimos de seguridad exigen controles definidos y documentados que se apliquen de forma consistente. La justificación de cada nivel es la siguiente:

* **Administrativos (1,4).** El monitoreo continuo, los informes de monitoreo y la documentación de sistemas alcanzan el nivel 3, porque están formalizados con código, versión y aprobación. Sin embargo, cuatro controles están en nivel 0 (A2, A5, A11 y A16) y la gestión de riesgos no tiene política aprobada, por lo que el tipo no alcanza por completo el nivel 2.
* **Operacionales (1,1).** La respuesta a incidentes llega al nivel 3 y los registros de auditoría, inventarios y protección contra malware al nivel 2. La planificación de contingencias arrastra el promedio: siete controles están en nivel 0 (O1, O6, O7, O8, O11, O17 y O25) y los respaldos solo se ejecutan, sin gestión documentada (nivel 1).
* **Técnicos (1,5).** Doce controles están en nivel 2: los accesos, cambios e intentos fallidos se registran y se reportan con regularidad. Ningún control técnico llega al nivel 3 porque faltan políticas escritas (contraseñas, firewall, correo), y tres controles están en nivel 0 (T12, T13 y T18).

Como referencia, convertir el porcentaje de cumplimiento a la escala 0–5 daría 2,2, 2,0, 2,4 para administrativos, operacionales y técnicos. El nivel calculado por controles es menor porque la escala de capacidad es acumulativa: un control sin evidencia no puede compensarse con otro bien documentado.

### 6.5 Cumplimiento por familia de controles NIST

[Aquí va una imagen]  
*Figura 3. Porcentaje promedio de cumplimiento por familia de controles NIST SP 800-53 (entre paréntesis, número de requerimientos).*

Las familias con mejor desempeño son las ligadas al servicio principal de la empresa: respuesta a incidentes (IR), evaluación y monitoreo (CA) e integridad del sistema (SI). Las de menor desempeño son privacidad (PT), concienciación (AT), seguridad del personal (PS), protección de medios (MP) y planificación de contingencias (CP). Esta última es la más relevante por su peso: agrupa 12 requerimientos con un promedio de 26 %.

## 7. Conclusiones

* EmpresaX S.A. cumple en promedio el 44 % de los requerimientos mínimos de seguridad de TI evaluados, con un nivel de madurez de 1,3 sobre 5. Ningún tipo de requerimiento supera el 50 % ni alcanza el nivel 2 completo, lo que ubica a la empresa en una etapa de procesos ejecutados en transición hacia procesos gestionados.
* Las fortalezas coinciden con el negocio principal de la empresa. El monitoreo continuo, la respuesta a incidentes, los registros de auditoría y los reportes de accesos fallidos operan 24x7, están documentados y producen informes periódicos. La brecha está en aplicar ese mismo rigor a la propia gestión interna de la seguridad.
* La brecha principal es de formalización. Muchas prácticas correctas (contraseñas robustas, gestor de contraseñas, bloqueos de software, respaldos por snapshots, escaneos periódicos) no tienen una política o procedimiento escrito y aprobado. Esto explica por qué 30 de los 56 requerimientos aplicables quedan en estado parcial.
* La continuidad del negocio es el área más débil. Existe un plan de contingencia, pero no se ha probado ni actualizado, y los respaldos no tienen política, procedimiento de restauración ni protección documentada. Ante un incidente mayor, la empresa no podría demostrar que es capaz de recuperarse.
* Se identificaron dos hallazgos de riesgo inmediato: 2.805 vulnerabilidades críticas activas en 65 equipos (95 % de los registros), que muestran que la remediación no acompaña a la detección, y credenciales en texto plano en la guía de instalación del agente Wazuh, un documento sin control documental.
* Faltan controles centrados en las personas: no hay política de seguridad del personal ni de teletrabajo, programa de concientización ni procedimiento formal de baja. En una empresa que opera de forma totalmente remota, el personal es la primera línea de defensa.
* Tampoco existe una evaluación de impacto a la privacidad, aunque la empresa procesa información de sus clientes. Esto la expone frente a la Ley Orgánica de Protección de Datos Personales del Ecuador.

## 8. Recomendaciones

Las recomendaciones se ordenan por prioridad, según el riesgo que representa cada brecha y el esfuerzo necesario para cerrarla. Los plazos son sugeridos y se cuentan desde la entrega de este informe.

| Prioridad | Req. | Acción recomendada | Responsable sugerido | Plazo |
| ----- | ----- | ----- | ----- | ----- |
| Alta | T7 | Retirar las credenciales de la guía de Wazuh, rotar la contraseña de registro, guardar secretos en el gestor de contraseñas y poner la guía bajo control documental. | SIEM/SOAR y Gobierno | Inmediato |
| Alta | A9, A10 | Definir un plan de remediación con plazos por criticidad (CVSS) e indicadores de cierre, revisado mensualmente. | CyberOps | 30 días |
| Alta | O4, O6–O8 | Probar el plan de contingencia al menos una vez al año, documentar los resultados y actualizar el plan con las lecciones aprendidas. | Jefatura SOC y Gerencia Técnica | 90 días |
| Alta | A2, O25 | Emitir la política de seguridad del personal y teletrabajo (VPN, cifrado, equipos) y un checklist de baja que revoque accesos en todas las plataformas. | Talento Humano y Gobierno | 60 días |
| Media | O9–O14, O17, T14, T15 | Aprobar una política y un estándar de respaldos que incluyan cifrado, sitio alterno, bitácoras firmadas y pruebas de restauración. | SIEM/SOAR y CyberOps | 90 días |
| Media | T2, T12 | Formalizar la política de contraseñas (cambio en el primer ingreso, rotación) y configurar el bloqueo de sesión por inactividad en el SSO. | Gobierno | 60 días |
| Media | O1 | Implementar un programa anual de concientización con simulaciones de phishing y registro de asistencia. | Gobierno y Talento Humano | 90 días |
| Media | A5 | Realizar una evaluación de impacto a la privacidad conforme a la LOPDP para los datos de clientes que procesa el SOC. | Gobierno | 120 días |
| Media | A1, A6, A7 | Publicar la versión vigente de la política de seguridad y de la gestión de riesgos con su aprobación y frecuencia de revisión. | Gobierno y Gerencia General | 60 días |
| Baja | A11, A14, A16, A17 | Documentar el procedimiento de adquisiciones con criterios de seguridad y la lista de software autorizado y restringido. | Adm./Financiero y CyberOps | 120 días |
| Baja | T18, T13 | Documentar la sincronización NTP de servidores y agentes, y definir estándares mínimos de documentación de bases de datos. | SIEM/SOAR | 120 días |
| Baja | A12, O26 | Cerrar los comentarios de la matriz de tickets y ajustar el Anti-Malware Report para que cubra un periodo útil. | Jefatura SOC | 30 días |

*Tabla 14. Plan de acción recomendado.*

Con la ejecución de las acciones de prioridad alta y media, se estima que la empresa podría alcanzar el nivel 2 (Gestionado) en los tres tipos de requerimiento y acercarse al objetivo de nivel 3 en la siguiente evaluación.

## 9. Referencias

* Asamblea Nacional del Ecuador. (2021). *Ley Orgánica de Protección de Datos Personales*. Registro Oficial Suplemento 459, 26 de mayo de 2021.
* Escuela Politécnica Nacional. (2026). *Proyecto Bimestral Auditoría Informática 2026-B – Alternativa 2*.
* Escuela Politécnica Nacional. (2026). *Auditoría de Requerimientos Mínimos de Seguridad TI* [Matriz Excel, Aula Virtual – Unidad 4].
* ISACA. (2013). *COBIT Process Assessment Model (PAM): Using COBIT 5*. ISACA.
* National Institute of Standards and Technology. (2020). *Security and Privacy Controls for Information Systems and Organizations (NIST SP 800-53 Rev. 5)*. https://doi.org/10.6028/NIST.SP.800-53r5
* National Institute of Standards and Technology. (2022). *Assessing Security and Privacy Controls in Information Systems and Organizations (NIST SP 800-53A Rev. 5)*. https://doi.org/10.6028/NIST.SP.800-53Ar5
* OWASP Foundation. (s. f.). *OWASP Risk Rating Methodology*. https://owasp.org/www-community/OWASP_Risk_Rating_Methodology

---

## Anexos

### Anexo A. Plataforma de seguridad y escalamiento

<img width="1024" height="526" alt="image" src="https://github.com/user-attachments/assets/a6797219-33bb-48f4-a0c6-2f9389f5447f" />
  
*Figura A.1. Productos y unidades contratadas en Trend Vision One (EV-14).*

<img width="1024" height="543" alt="image" src="https://github.com/user-attachments/assets/28a78948-913f-4c5c-85ed-def26b780792" />

*Figura A.2. Matriz de escalamiento del servicio vSOC; correos electrónicos ocultados (EV-15).*

### Anexo B. Alertas y procedimientos vSOC

<img width="1024" height="488" alt="image" src="https://github.com/user-attachments/assets/0e7a6085-60df-46c6-8d87-d4d4c4f3a3d4" />
  
*Figura B.1. Tickets Jira generados por alertas (EV-16).*

### Anexo C. Comunicación de acceso al SIEM

<img width="1024" height="450" alt="image" src="https://github.com/user-attachments/assets/7da33b45-f659-48ea-b800-4284f2b36b23" />

*Figura C.1. Comunicación del cambio de acceso al SIEM a SSO con MFA; destinatarios y datos de contacto ocultados (EV-02).*

### Anexo D. Ficha de la reunión de validación

| Campo | Detalle |
| ----- | ----- |
| Fecha | 02 de noviembre de 2026 |
| Modalidad | Reunión virtual |
| Por la empresa | Persona A – Coordinador SOC, responsable de Seguridad de TI |
| Por el equipo auditor | Integrantes del grupo de Henry Ludeña |
| Temas tratados | Revisión de los 63 requerimientos de la matriz; confirmación de documentos de soporte y su estado; validación de porcentajes, evaluaciones y observaciones; aplicabilidad de los controles de seguridad física. |
| Acuerdos | 1. Se validan los porcentajes de la matriz de autoevaluación (Tablas 10 a 12).<br>2. Los requerimientos O18 a O24 se califican como N/A por la operación remota y en nube.<br>3. A1, O4, T3, T4 y T6 se califican al 50 % por existencia confirmada; no se entregan copias por confidencialidad.<br>4. La empresa recibirá el informe final con el plan de acción recomendado. |

*Tabla D.1. Registro de la reunión de validación.*

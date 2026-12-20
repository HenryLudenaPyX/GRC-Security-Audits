# Insumos para la matriz de auditoría

**GAP Análisis de Requerimientos Mínimos de Seguridad de TI – NIST 800-53A**  
*Caso de estudio: Empresa “XYZ” (ecuatoriana, servicios de ciberseguridad) | Auditoría Informática | 29-11-2026*

---

## 1. Cómo usar este documento

Este documento reúne, ya ordenado por requerimiento, todo lo necesario para llenar la matriz de Excel **“Auditoría de Requerimientos Mínimos de Seguridad TI”**: documento de soporte, evaluación, % de cumplimiento y observación para los 63 requerimientos (17 administrativos, 27 operacionales y 19 técnicos).

* **Para llenar el Excel:** las tablas de la sección 5 siguen el mismo orden y numeración que las hojas `ADMINISTRATIVOS`, `OPERACIONAL` y `TECNICO` de la matriz (A1…A17, O1…O27, T1…T19).
* **Importante:** los porcentajes son una propuesta del evaluador interno. Deben validarse con el responsable de Seguridad de TI de la empresa antes de entregar.
* **Leyenda de evaluación:** Cumple (80 % o más), Parcial (30 % a 79 %), No cumple (menos de 30 %) y N/A (no aplica por el modelo de la empresa; no entra en el promedio).
* La empresa, sus clientes y su personal se presentan anonimizados (ver sección 9). No se incluyen URLs, credenciales, direcciones IP ni nombres de equipos.

## 2. Alcance y supuestos a tener en cuenta

* **Empresa o servicio.** La empresa presta servicios de SOC/vSOC, por lo que parte de la evidencia proviene de informes de sus clientes (Cliente A, B y C). Conviene decidir con el docente o el responsable si se audita a la empresa o al servicio; en este documento se usa esa evidencia como prueba de que el proceso existe y opera.
* **Seguridad física.** La operación es remota y las plataformas están en nube. Por eso los 7 requerimientos de seguridad física (O18 a O24) se marcan N/A y se justifican con el modelo de trabajo y la responsabilidad del proveedor cloud. Si existe una oficina con control de acceso, O20 a O22 deben reevaluarse.
* **Documentos sin acceso.** Política de seguridad (A1), plan de contingencia (O4) y las listas de usuarios y cuentas (T3, T4, T6) existen, pero el evaluador no tuvo acceso a su contenido por ser sensibles. Se les asignó 50 % por existencia confirmada, sin revisar el contenido.
* **Sin evidencia.** Un requerimiento “No evidenciado” se evalúa con 0 % a 20 %, salvo que el responsable confirme que existe.

## 3. Perfil de la empresa XYZ

### 3.1 Resumen empresarial

Empresa ecuatoriana de ciberseguridad que ofrece monitoreo de seguridad (SOC/vSOC), operaciones de seguridad (CyberOps), integración y administración de SIEM/SOAR, gestión de firewalls y gobierno de seguridad a clientes corporativos. El personal trabaja desde casa y el SOC opera sobre plataformas en nube.

**Misión, visión y filosofía:** pendientes de obtener (no fueron entregadas). Se requieren para el apartado “Resumen empresarial” del Informe Detalle.

### 3.2 Herramientas y tecnologías

| Categoría | Herramienta | Uso |
| :--- | :--- | :--- |
| SIEM | Wazuh (en nube) y consola CIOC | Manager, indexer y dashboard; snapshots a almacenamiento en nube; el CIOC es la consola del centro de operaciones. |
| SOAR | D3 SOAR | Orquestación de alertas, playbooks y creación automática de tickets. |
| Tickets | Jira y ticketeras propias de ciertos clientes | Gestión de eventos, incidentes y requerimientos. |
| XDR / endpoint | Trend Vision One, Apex One, Microsoft Defender, Sophos | Detección, protección de endpoints y vinculación de alertas al SIEM. |
| Red | Fortinet y FortiAnalyzer | Firewalls, VPN y análisis de logs. |
| Vulnerabilidades | Nessus y módulo de vulnerabilidades de Wazuh | Escaneos y reportes con CVSS. |
| Correo y web | Trend Micro Email Security, WAF | Protección de correo y aplicaciones web. |
| Acceso y credenciales | SSO, gestor de contraseñas | Ingreso a plataformas y custodia de claves. |

### 3.3 Estructura organizacional (por roles)

*Fuente: organigrama v02 (02/03/2026), elaborado por Talento Humano, revisado por la Coordinación de Gobierno y aprobado por la Gerencia General.*

* Gerencia General, Gerencia Técnica, Talento Humano (RR. HH.) y Jefatura Administrativa/Financiera con una coordinación administrativa.
* Jefatura SOC (operadores N1 y N2, consultor SOAR/inteligencia, consultores SIEM), Coordinación de Gobierno (especialista en ciberseguridad, analistas y consultores de gobierno) y Coordinación de CyberOps (consultores cloud, CyberOps N1/N2 y asesor de mesa de servicio).
* Key Account Manager y Administrador de Proyectos.
* **Responsable de Seguridad de TI para la entrevista:** por definir (candidatos: Jefatura SOC o Coordinación de Gobierno).

### 3.4 Qué hace cada área

| Área | Actividades principales |
| :--- | :--- |
| SOC (operadores y analistas) | Notificación y revisión de alertas; respuesta a incidentes (detección, análisis, contención, erradicación y recuperación, post-incidente); identificación de falsos positivos; definición de casos de uso. |
| CyberOps | Cuadre de inventarios (endpoints, servidores, sitios WAF, redes, FortiAnalyzer, activos obsoletos); administración de políticas de WAF y endpoint con control de cambios; administración de Email Security y Cloud App Security; health checks; escaneos de vulnerabilidades con Nessus y tickets de remediación; escalamiento a fabricantes; informe de CyberOps. |
| SIEM / SOAR | Integración de consolas y fuentes; colectores y rotación de logs; instalación y actualización de agentes Wazuh; decoders, reglas y casos de uso; rotación de índices y snapshots a nube; verificación de servicios; dashboards para clientes. |
| Gestión de firewalls | Conectividad, políticas, perfiles de seguridad, VPN, VLAN y enrutamiento; gestión de tickets y accesos; actualización de versiones; revisión de permisos; inventario de políticas; hardening. |
| Gobierno | Gobierno y cumplimiento de seguridad (cuadro de servicios por cliente). |

## 4. Evidencia disponible (catálogo de documentos)

Códigos y nombres de la empresa reemplazados por “XYZ”. Los requerimientos usan la numeración de la matriz: A (administrativos), O (operacionales), T (técnicos).

| Código | Documento | Versión / fecha | Estado | Respalda |
| :--- | :--- | :--- | :--- | :--- |
| XYZ-MO-MA-001 | Manual de Usuario SOAR D3 | v01, 08/04/2026 | Formal (elaboró, revisó, aprobó) | A3, A13, O15, O16 |
| XYZ-MO-IN-002 | Instructivo de acceso a plataforma SIEM | v2.0, jul/sep-2026 | Formal, TLP:RED | T1, A13 |
| XYZ-MO-MA-024 | Guía de instalación de agente SIEM | v1.0, 25/11/2026 | Formal, TLP:RED | T5, T7, A13 |
| XYZ-MO-MA-022 | Guía de desinstalación de agente SIEM | v1.0, 29/09/2026 | Formal, TLP:RED | T5, T7, A13 |
| Sin código | Guía de instalación de agente Wazuh 4.13.1 | Sin fecha | Sin control documental; contiene credenciales | T7 |
| XYZ-SC-DO-006 | Organigrama | v02, 02/03/2026 | Formal (elaboró, revisó, aprobó) | T3, T8, T9 |
| Sin código | Catálogo de actividades por servicio | Sin fecha | Interno | A8, O3, T8, T9 |
| Sin código | Matriz de asignación de tickets (L1/L2/L3, SLA) | Act. feb-2026 | Borrador (comentarios abiertos) | A12, O15, T9 |
| Informe vSOC | Informe mensual de resultados (Cliente A) | 06/08/2026 | Formal | A3, A4, T10, T16 |
| Informe vSOC | Seguimiento 1 (Cliente B) | 01/10/2026 | Formal | A4, T17 |
| Presentación | Revisión semanal de tickets vSOC (Cliente C), 64 diapositivas | 24/11/2026 | Formal | A4, A10, A14, O2, O26, O27 |
| Reporte | Vulnerabilidades activas por equipo con CVSS (Cliente A) | 18/08/2026 | Reporte exportado | A8, A9, A10 |
| Reporte | Anti-Malware Report | 17/11/2026 | Reporte exportado, sin datos | O26 |

## 5. Matriz de insumos por requerimiento

Copiar a la matriz de Excel: columnas *Documento de soporte*, *Evaluación controles*, *%* y *Observación*.

### 5.1 Requerimientos administrativos (A1 a A17)

| # | Requerimiento | Documento de soporte | Evaluación | % | Observación |
| :--- | :--- | :--- | :--- | :---: | :--- |
| A1 | Políticas de Seguridad de la Información | Política de seguridad de la información (existe según el evaluador; sin acceso a su contenido). | Parcial | 50 % | Existencia confirmada, contenido no revisado. Pendiente: copia o portada con versión, fecha y aprobador. |
| A2 | Política de seguridad del personal | No evidenciado. Solo la práctica de cumplir el horario en teletrabajo. | No cumple | 10 % | No hay política escrita de seguridad para el personal ni para trabajo remoto (VPN, cifrado, equipos). Hallazgo. |
| A3 | Procedimientos de monitoreo continuo de controles de seguridad | Manual de Usuario SOAR D3 (XYZ-MO-MA-001, v01, 08/04/2026). | Cumple | 80 % | Formalizado (elaboró, revisó, aprobó). Define ciclo de vida del evento, clasificación MITRE y veredicto FP/VP. Es v01: sin evidencia de revisiones periódicas. |
| A4 | Informe de Monitoreo de Seguridad | Informe mensual de resultados vSOC (jul-2026, Cliente A); seguimiento mensual (oct-2026, Cliente B); revisión semanal de tickets (24-nov-2026, Cliente C). | Cumple | 90 % | Informes periódicos con alertas, tickets, incidentes, conclusiones y recomendaciones. Corresponden a servicios prestados a clientes. |
| A5 | Evaluación del Impacto a la Privacidad | No evidenciado. | No cumple | 0 % | Confirmar con el responsable si existe (p. ej. alineación a la Ley Orgánica de Protección de Datos Personales). |
| A6 | Política y procedimiento de evaluación del riesgo de seguridad | Metodología de análisis de riesgos tipo OWASP Risk Rating (existe; confirmada por el evaluador). | Parcial | 50 % | Metodología definida. Falta confirmar política o procedimiento aprobado y frecuencia de revisión. |
| A7 | Informe de Evaluación del Riesgo | Matriz de riesgos (OWASP Risk Rating). | Parcial | 50 % | La matriz existe. Falta confirmar fecha de última actualización, responsables y plan de tratamiento. |
| A8 | Procedimientos de escaneo de vulnerabilidades | Catálogo de actividades del servicio CyberOps (escaneos con Nessus y creación de tickets de vulnerabilidades). | Parcial | 50 % | Actividad definida y ejecutada. No se vio procedimiento formal con frecuencia. |
| A9 | Resultados del escaneo de vulnerabilidades | Reporte de vulnerabilidades activas por equipo con CVSS (18-ago-2026, Cliente A): 2.946 registros, 594 CVE únicos, 65 equipos. | Cumple | 90 % | Evidencia concreta con puntaje CVSS y fuente NVD. Alerta: 2.805 registros (95 %) son críticos. |
| A10 | Parches y registros de gestión de vulnerabilidades | Tickets de vulnerabilidades en Jira; seguimiento vPatch y Security Command Center; periodo de freezing hasta 05-ene-2027 con evaluación de impacto previa al ticket. | Parcial | 50 % | Hay gestión por tickets, pero el alto volumen de críticas activas indica remediación pendiente. |
| A11 | Políticas y procedimientos de adquisición de sistemas y servicios | No evidenciado. | No cumple | 0 % | Confirmar con el área administrativa/financiera. |
| A12 | Contratos de adquisición con SLA | Matriz de asignación de tickets (niveles L1/L2/L3, prioridades, tiempos de respuesta y resolución). | Parcial | 40 % | SLA operativos documentados. No se revisaron contratos de adquisición. |
| A13 | Documentación de sistemas (guía del administrador y del usuario) | Manual SOAR D3; Instructivo de acceso al SIEM (v2.0); Guías de instalación y desinstalación de agente SIEM (v1.0). | Cumple | 80 % | Guías con control documental (código, versión, autor, aprobador y clasificación TLP). |
| A14 | Procedimientos de restricciones de uso de software | Bloqueo de sitios y apps de mensajería en implementación; control de USB en el antivirus de endpoint. | Parcial | 25 % | Controles técnicos en curso, sin procedimiento formal. |
| A15 | Inventario de licencias de software | Seguimiento de licenciamiento y créditos de la consola de seguridad (Trend Vision One). | Parcial | 40 % | Cubre licencias de herramientas de seguridad. Inventario general de software no evidenciado. |
| A16 | Listado de restricciones de uso del software | No evidenciado como listado. | No cumple | 10 % | Hay bloqueos en implementación, falta el listado formal. |
| A17 | Control de software instalado por el usuario | Pruebas de control de instaladores (msiexec) en el control de aplicaciones. | Parcial | 25 % | En implementación, sin procedimiento formal. |
| **PROMEDIO TOTAL (los N/A no se cuentan)** | | | | **44 %** | |

### 5.2 Requerimientos operacionales (O1 a O27)

| # | Requerimiento | Documento de soporte | Evaluación | % | Observación |
| :--- | :--- | :--- | :--- | :---: | :--- |
| O1 | Políticas y procedimientos de concientización y entrenamiento en seguridad | No evidenciado. | No cumple | 0 % | Confirmar si hay capacitaciones o campañas de phishing. |
| O2 | Configuración de línea base de los sistemas de información | Security Configuration Assessment (SCA) con servidores en grupos de hardening; health checks de plataformas; hardening de firewalls. | Parcial | 70 % | Línea base evaluada de forma recurrente. Falta documento de estándar de configuración. |
| O3 | Registros de inventario de los componentes de los sistemas | Cuadre de inventarios (endpoints/servidores, sitios WAF, redes, FortiAnalyzer, activos obsoletos); reportes de equipos offline en el SIEM. | Parcial | 75 % | Inventarios definidos como actividad y revisados semanalmente. |
| O4 | Plan de contingencia | Plan de contingencia (existe según el evaluador; sin acceso). | Parcial | 50 % | Existencia confirmada, contenido no revisado. |
| O5 | Documentos de la planificación IT | Seguimiento de proyectos y pendientes con responsable, estado y fecha; rol de administrador de proyectos. | Parcial | 50 % | Hay planificación operativa. No se vio plan estratégico de TI. |
| O6 | Pruebas del plan de contingencias | No evidenciado. | No cumple | 0 % | Confirmar si se ha probado alguna vez. |
| O7 | Resultados de pruebas del plan de contingencias | No evidenciado. | No cumple | 0 % | Depende del ítem anterior. |
| O8 | Revisiones y actualizaciones del plan de contingencia | No evidenciado. | No cumple | 0 % | Confirmar frecuencia de revisión. |
| O9 | Procedimientos de sitios de almacenamiento alterno | Configuración de snapshots del SIEM hacia almacenamiento en nube. | Parcial | 40 % | Respaldo fuera de la plataforma principal. Falta procedimiento formal. |
| O10 | Definición de sitio de almacenamiento alterno | Almacenamiento en nube para snapshots. | Parcial | 30 % | Sitio alterno implícito en la nube, sin documento que lo defina. |
| O11 | Procedimientos de servicios de telecomunicaciones alterno | No evidenciado. Operación remota y en nube. | No cumple | 10 % | Confirmar alternativa de conectividad del personal remoto. |
| O12 | Procedimientos de recuperación y reconstitución de la información | Snapshots y rotación de índices del SIEM. Procedimiento de restauración no visto. | Parcial | 30 % | Hay capacidad técnica; falta procedimiento y prueba de restauración. |
| O13 | Políticas de respaldos | Respaldos en el SIEM (snapshots). Política formal por confirmar. | Parcial | 40 % | Práctica existente sin política escrita visible. |
| O14 | Bitácoras de respaldos con firmas de responsabilidad | Trazabilidad en Jira y, en su defecto, en la consola SIEM. | Parcial | 40 % | Hay trazabilidad. No se evidencian firmas de responsabilidad. |
| O15 | Políticas y procedimientos de respuesta a incidentes (mesa de ayuda) | Manual SOAR D3; matriz de asignación de tickets; flujo en Jira (detección, análisis, contención, erradicación y recuperación, post-incidente). | Cumple | 85 % | Proceso definido y operando. La matriz de tickets tiene comentarios sin resolver (borrador). |
| O16 | Registros de auditoría de operaciones | Logs del SIEM, historial de playbooks SOAR, tickets en Jira. | Cumple | 85 % | Trazabilidad completa del ciclo del evento. |
| O17 | Políticas y procedimientos de protección de los medios (respaldos) | No evidenciado formalmente (snapshots en nube). | No cumple | 20 % | Confirmar cifrado y control de acceso a los respaldos. |
| O18 | Políticas de protección física y ambiental | No aplica: operación remota y plataformas en nube. | N/A | N/A | Responsabilidad del proveedor cloud. Usar su certificación (p. ej. ISO 27001 / SOC 2) como soporte si existe. |
| O19 | Diagramas de comunicación y cableado del Data Center | No aplica: sin Data Center propio. | N/A | N/A | Infraestructura en nube. |
| O20 | Procedimientos de monitoreo de acceso físico | No aplica: trabajo remoto. | N/A | N/A | Confirmar si existe oficina con control de acceso. |
| O21 | Logs de acceso físico, alarma de intrusión y vigilancia | No aplica: trabajo remoto. | N/A | N/A | Confirmar si existe oficina con control de acceso. |
| O22 | Logs de control de acceso a las instalaciones | No aplica: trabajo remoto. | N/A | N/A | Confirmar si existe oficina con control de acceso. |
| O23 | Documentación del suministro de energía alternativo | No aplica: infraestructura en nube. | N/A | N/A | Responsabilidad del proveedor cloud. |
| O24 | Dispositivos y sistemas de detección y extinción de incendios | No aplica: infraestructura en nube. | N/A | N/A | Responsabilidad del proveedor cloud. |
| O25 | Procedimientos de terminación de personal | No evidenciado. | No cumple | 10 % | El SSO facilita la baja de accesos. Confirmar si hay procedimiento (SSO, Jira, gestor de contraseñas). |
| O26 | Mecanismos de protección contra código malicioso | Agentes y consolas Trend Vision One, Microsoft Defender y Sophos; Anti-Malware Report (17-nov-2026); detecciones de malware en el seguimiento semanal. | Cumple | 85 % | El reporte Anti-Malware muestra «No Information» en su ventana de 1 hora, por lo que no demuestra detecciones por sí solo. |
| O27 | Procedimientos de protección contra el spam | Administración de Email Security: reglas, filtros de destinatario aplicados a todos los dominios (seguimiento semanal). | Cumple | 80 % | Evidencia de servicio a cliente. Confirmar si aplica al correo propio. |
| **PROMEDIO TOTAL (los N/A no se cuentan)** | | | | **40 %** | |

### 5.3 Requerimientos técnicos (T1 a T19)

| # | Requerimiento | Documento de soporte | Evaluación | % | Observación |
| :--- | :--- | :--- | :--- | :---: | :--- |
| T1 | Manual de políticas y procedimientos de control de acceso (red, sistemas, aplicaciones críticas) | Instructivo de acceso a la plataforma SIEM (v2.0, SSO); acceso al SOAR descrito en su manual. | Parcial | 60 % | Cubre las plataformas SIEM y SOAR. No se vio manual para red y demás sistemas. |
| T2 | Políticas de administración de contraseñas | Práctica: 12 caracteres con mayúsculas, minúsculas y especiales; gestor de contraseñas; entrega por el jefe inmediato. No documentada. | Parcial | 40 % | Buena práctica sin política escrita, sin rotación definida. |
| T3 | Lista de usuarios de red | Existe; acceso restringido por sensibilidad. Sustituto: organigrama (XYZ-SC-DO-006). | Parcial | 50 % | Existencia confirmada por el evaluador, no mostrada. |
| T4 | Lista de usuarios de sistemas y aplicaciones críticas | Existe; acceso restringido. Acceso centralizado por SSO. | Parcial | 50 % | Existencia confirmada por el evaluador, no mostrada. |
| T5 | Documentación técnica, de usuario y de diseño (red, sistemas, aplicaciones) | Guías de instalación/desinstalación de agente (Linux RPM/Debian, Windows, AIX); manual SOAR; instructivo SIEM. | Parcial | 50 % | Diagramas de red y de diseño no evidenciados. |
| T6 | Listado de cuentas activas | Existe; reporte sensible no compartido. | Parcial | 50 % | Existencia confirmada por el evaluador, no mostrada. |
| T7 | Manual de configuración (red, sistemas, aplicaciones críticas) | Guía de instalación de agente SIEM (v1.0); guía de agente Wazuh 4.13.1. | Parcial | 70 % | La guía de Wazuh no muestra control documental y contiene credenciales en texto plano (hallazgo). |
| T8 | Manual orgánico funcional (funciones y responsabilidades por área) | Organigrama v02 (02/03/2026), elaborado por RR. HH., revisado por Gobierno y aprobado por Gerencia General; catálogo de actividades por área. | Parcial | 70 % | Funciones definidas por área. Falta manual de descripción de cargos. |
| T9 | Segregación de funciones por área y departamento | Áreas separadas (SOC, CyberOps, SIEM/SOAR, Gestión de FW, Gobierno); niveles L1/L2/L3 en la matriz de tickets. | Parcial | 60 % | Separación real por áreas, sin matriz formal de segregación. |
| T10 | Informe de intentos de acceso fallidos | Informe mensual (jul-2026): 1.436 de 1.631 alertas altas son fuerza bruta/autenticación fallida (88 %); dashboards de inicios de sesión fallidos. | Cumple | 90 % | Evidencia recurrente y cuantificada. |
| T11 | Bitácoras de cambios en la configuración | Jira; control de cambios de reglas WAF; alertas de modificación de configuración en firewalls; alertas FIM. | Parcial | 70 % | Hay registro de cambios, repartido en varias herramientas. |
| T12 | Procedimiento de bloqueo de sesiones | No evidenciado. | No cumple | 0 % | Confirmar si el SSO impone bloqueo o tiempo de inactividad. |
| T13 | Estándares de documentación de bases de datos (MER, diccionario de datos) | No evidenciado. | No cumple | 0 % | Probablemente no aplica al servicio SOC; confirmar. |
| T14 | Estándares de respaldos de configuración | Snapshots del SIEM. Sin estándar formal. | Parcial | 30 % | Falta estándar escrito. |
| T15 | Respaldo de la configuración (red, servidores, BD, firewall, AD, aplicaciones) | Snapshots de Wazuh hacia nube. Respaldo de configuración de firewalls por confirmar. | Parcial | 40 % | Cobertura parcial de componentes. |
| T16 | Reportes de auditoría de accesos no permitidos y cuentas bloqueadas | Informes mensuales: fuerza bruta, deshabilitación de cuentas, accesos administrativos fuera de horario. | Cumple | 85 % | Evidencia recurrente. |
| T17 | Informes de auditoría de transacciones sensibles, cambios en BD y acceso remoto | Dashboards de accesos a bases de datos, sesiones RDP fuera de horario, DLP y FIM. | Parcial | 75 % | Cobertura buena. Falta informe consolidado de cambios en BD. |
| T18 | Sincronización de relojes de los sistemas | No evidenciado. | No cumple | 0 % | Confirmar configuración NTP en servidores y agentes. |
| T19 | Políticas de correo, administración del firewall y no repudio | Gestión de políticas, perfiles y VPN en firewalls; reglas de Email Security. Políticas formales no vistas. | Parcial | 40 % | Gestión técnica existe; faltan políticas escritas. |
| **PROMEDIO TOTAL (los N/A no se cuentan)** | | | | **49 %** | |

## 6. Resumen de cumplimiento y madurez sugerida

Los promedios excluyen los requerimientos N/A. La madurez sugerida usa una regla simple: `% promedio × 5 / 100`, redondeado a 0,5. Es un punto de partida; el grupo debe ajustarla con la escala de niveles de capacidad (0 a 5) del enunciado.

| Tipo de requerimiento | Evaluados | % promedio | Madurez sugerida (0–5) | Datos para el gráfico radial |
| :--- | :---: | :---: | :---: | :--- |
| Administrativos | 17 | 44 % | 2,0 | Administrativos = 2,0 |
| Operacionales | 20 (7 N/A) | 40 % | 2,0 | Operacionales = 2,0 |
| Técnicos | 19 | 49 % | 2,5 | Técnicos = 2,5 |

### Justificación por tipo

* **Administrativos:** hay procesos de monitoreo y reportes que operan de forma recurrente y supervisada (nivel 2), pero faltan evaluación de privacidad, adquisiciones y varias políticas escritas.
* **Operacionales:** la respuesta a incidentes y los registros de auditoría están definidos y operando; contingencia, pruebas, respaldos formales y concientización son los puntos débiles.
* **Técnicos:** buena trazabilidad y reportes de accesos fallidos; el acceso por SSO está documentado; faltan políticas escritas (contraseñas, bloqueo de sesiones, relojes) y estándares de base de datos.

## 7. Hallazgos principales (para Conclusiones)

* **Vulnerabilidades críticas acumuladas.** 2.805 de 2.946 registros de vulnerabilidades activas (95 %) son críticos, en 65 equipos; hay escaneo y reporte, pero la remediación no avanza al mismo ritmo.
* **Faltan documentos formales clave:** política de teletrabajo y de seguridad del personal, concientización, pruebas del plan de contingencia, bloqueo de sesiones, sincronización de relojes y estándares de base de datos no tienen evidencia.
* **Credenciales expuestas en un documento:** la guía de instalación de Wazuh incluye una contraseña de registro y la IP del manager en texto plano, y no tiene control documental.
* **Contraseñas sin política documentada:** la entrega directa por el jefe y el uso de un gestor de contraseñas es una buena práctica, pero sin política escrita ni cambio obligatorio en el primer ingreso.
* **Dependencia de la respuesta del cliente:** en el informe de julio, 47 de 53 tickets estaban pendientes de respuesta del cliente, lo que alarga la resolución de incidentes.
* **Documento operativo en borrador:** la matriz de asignación de tickets tiene preguntas sin resolver (definición de prioridades, control de cierre).
* **Reporte sin datos:** el Anti-Malware Report del 17-nov muestra «No Information» y no sirve por sí solo como prueba de detección.

## 8. Recomendaciones sugeridas y pendientes

### 8.1 Recomendaciones

* Formalizar y aprobar las políticas de contraseñas, teletrabajo, seguridad del personal, respaldos y concientización.
* Retirar las credenciales de la guía de instalación del agente, rotar la contraseña de registro y usar un gestor de secretos.
* Establecer un plan de remediación con plazos por criticidad para las vulnerabilidades críticas.
* Probar el plan de contingencia al menos una vez al año y documentar los resultados.
* Exigir el cambio de contraseña en el primer ingreso y activar MFA en el SSO si aún no está.
* Cerrar la matriz de tickets: definir prioridades y el control de cierre.

### 8.2 Pendientes antes de entregar

* Misión, visión y filosofía de la empresa.
* Nombre del responsable de Seguridad de TI y su validación de los porcentajes (anonimizado como rol).
* Confirmar si se audita la empresa o el servicio a clientes (ver sección 2).
* Confirmar si existe oficina con control de acceso (O20 a O22).
* Obtener al menos la portada y el control de versiones de la política de seguridad, el plan de contingencia y la matriz de riesgos.
* Confirmar cifrado de respaldos, MFA en el SSO y configuración NTP.

## 9. Qué se anonimizó

* Nombre de la empresa → “XYZ”; códigos documentales con el prefijo de la empresa → “XYZ-…”.
* Clientes → “Cliente A, B y C”; no se incluyen sus nombres, dominios ni equipos.
* Personal → roles; no se incluyen nombres.
* No se incluyen URLs, tokens, direcciones IP, contraseñas ni nombres de servidores.
* Se mantienen los nombres de productos de terceros (Wazuh, Jira, Trend Micro, Fortinet, etc.). Si el grupo prefiere ocultarlos, reemplazar por la categoría (SIEM, XDR, firewall).

## Referencias

* NIST SP 800-53A, *Assessing Security and Privacy Controls in Information Systems and Organizations*.
* Enunciado del proyecto bimestral, Auditoría Informática GR3-SW-2026-B, Alternativa 2 (escala de niveles de capacidad de proceso 0 a 5).
* Matriz “Auditoría de Requerimientos Mínimos de Seguridad TI” (Aula Virtual, Unidad 4).
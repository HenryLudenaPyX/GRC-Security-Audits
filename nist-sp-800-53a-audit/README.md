\[EN/ES]

# Security audit applying NIST SP 800-53A
## Context
- **Enterprise**:
  - EmpresaX is an Ecuadorian cybersecurity company that provides cybersecurity services, including 24/7 SOC/vSOC, CyberOps, SIEM/SOAR, firewalls, and governance. Most of the staff work remotely using cloud-based platforms.
  - The individuals interviewed to obtain information for this audit were the IT Security Manager and the SOC Coordinator.
- **Scope and Method**:
  - There are 63 requirements within the framework that apply to this company: 17 administrative, 27 operational, and 19 technical.
  - The evidence collected covers the period from April to November 2026, and the validation of the information was completed on November 2, 2026.
  - No technical tests were performed on the systems, as this was an audit conducted for educational purposes.
- **Score**:
  - A percentage-based criterion was used to obtain a measure of compliance:
    - Compliant: 80% o more
    - Partially compliant: 30% to 79%
    - Non-compliant: less than 30%
    - N/A: Outside the average
  - For maturity, a scale from 0 to 5 was used, in accordance with ISO/IEC 15504 and COBIT, with a target set at level 3 (Established).
  - Certain objectives—specifically those related to physical security (O18–O24)—are marked directly as N/A, given that the company operates entirely in the cloud.
## Results
- This section presents the level of compliance achieved for each of the three types of requirements (administrative, operational, and technical). Overall, however, none of them exceeds 50%.

<img width="1688" height="662" alt="image" src="https://github.com/user-attachments/assets/5d887944-7066-4342-9cdf-0fcd6a8246fc" />


- **Administrative Requirements**: Overall, only 44% of the requirements are met, placing this at a level of approximately 1.4; with 4 requirements fully met, 7 partially met, and 6 not met.
- **Operational Requirements**: Overall, only 40% are met, which places it at approximately level 1.1; specifically, 4 requirements are met, 9 are partially met, 7 are not met, and 7 are N/A.
- **Technical Requirements**: Overall, only 49% of the requirements are met, placing it at approximately a 1.5 level; specifically, 2 requirements are met, 14 are partially met, and 3 are not met.

## Maturity Tier 
- With the results previously obtained, a Maturity level of approximately 1.3 is obtained using the values ​​of the 3 types of requirements, with the technical requirements having the highest level of maturity (1.5).
- Only 4 controls reach level 3 (target level), which are A3, A4, A13 and O15 since they are the products that the company sells.
- In the performance classification by NIST family, Incident Response (IR), Assessment and Monitoring (CA) and System Integrity (SI) are the ones that have the best performance as they are the services offered by the company. On the other hand, Privacy, staff and media awareness has the worst performance.

<img width="1027" height="483" alt="image" src="https://github.com/user-attachments/assets/542df716-e458-4748-ad5b-b3609f931d12" />

## Conclusions 
- The business’s strengths are highlighted in the areas of continuous monitoring and periodic reporting (A3, A4), incident response and audit logs (O15, O16), and reporting on failed or unauthorized access attempts (T10, T16).
- Internal gaps are identified, including a contingency plan that lacks testing or reviews (O6–O8); an absence of policies regarding personnel, remote work, and staff departures (A2, O25); a lack of privacy impact assessments as required by the LOPDP (A5), combined with a 0% level of privacy awareness (O1); and a lack of documentation on best practices.
- Finally, an action plan is detailed, outlining recommended steps—categorized by priority based on criticality—along with the suggested person responsible and the maximum timeframe for completion. Additionally, a roadmap is provided, ranging from immediate implementation measures to medium-term changes (120 days), designed to reach "Level 2 (Managed)" and move closer to "Level 3" by the time of the next assessment.

<img width="992" height="438" alt="image" src="https://github.com/user-attachments/assets/9333b4c3-d148-4e3e-9408-0c67833c01ac" />

---

# Auditoría de seguridad aplicando NIST SP 800-53A
## Contexto
- **Empresa**:
  - EmpresaX es una empresa de ciberseguridad ecuatoriana que se dedica a brindar servicios de ciberseguridad como SOC/vSOC 24/7 además de CyberOps, SIEM/SOAR, firewalls y gobierno. La mayoría del personal trabaja de forma remota con plataformas en la nube. 
  - Las personas entrevistadas para obtener la información de la presente auditoría fueron el Responsable de Seguridad de TI y el Coordinador SOC.
- **Alcance y Método**:
  - Existen 63 requerimientos dentro del framework que aplican a esta empresa: 17 administrativos, 27 operacionales y 19 técnicos.
  - Las evidencias recopiladas vienen del período Abril-Noviembre de 2026 y la validación de información se cumplió el 2 de Noviembre de 2026.
  - No se aplicó pruebas técnicas sobre los sistemas al ser una auditoría con propósitos educativos.
- **Calificación**:
  - Se utilizó un criterio de porcentajes para obtener una medida de cumplimiento:
    - Cumple: 80% o más
    - Parcial: 30% a 79%
    - No cumple: menos del 30%
    - N/A: Fuera del promedio
  - Para la Madurez se usó una escala del 0 al 5 respetando la ISO/IEC 15504 y COBIT, con un objetivo propuesto de nivel 3 (Establecido).
  - Existen objetivos que se marcan directamente como N/A que son los de seguridad física (O18-O24), al operar la empresa solo en la nube.
## Resultados
- Aquí se expone que porcentaje de cumplimiento alcanza cada uno de los tres tipos de requerimientos (Administrativo, Operacional y Técnicos). Aunque en resumen general se expone que ninguno supera el 50%.

<img width="1675" height="685" alt="image" src="https://github.com/user-attachments/assets/01b86050-de3c-4810-8ed7-1080cb053bac" />

- **Requerimientos Administrativos**: En general solo se cumple el 44% lo que lo ubica en un nivel 1,4 aproximadamente, específicamente solo 4 requerimientos cumplen, 7 parcialmente y 6 no cumplen.
- **Requerimientos Operacionales**: En general solo cumple el 40% lo que lo ubica en un nivel 1,1 aproximadamente, específicamente solo 4 requerimientos cumplen, 9 parcialmente, 7 no cumplen y 7 N/A.
- **Requerimientos Técnicos**: En general solo cumple el 49% lo que lo ubica en un nivel 1,5 aproximadamente, específicamente solo 2 requerimientos cumplen, 14 parcialmente y 3 no cumplen.

## Madurez 
- Con los resultados obtenidos previamente se obtiene un nivel de Madurez de aproximadamente 1,3 usando los valores de los 3 tipos de requerimientos siendo los reqeurimientos técnicos quienes poseen mayor nivel de madurez (1,5).
- Solo 4 controles llegan al nivel 3 (nivel objetivo) que son el A3, A4, A13 y O15 pues son los productos que vende la empresa.
- En la clasificación de desempeño por familia NIST, la Respuesta a Incidentes (IR), Evaluación y Monitoreo (CA) e Integridad del Sistemas (SI) son las que tienen mejor desempeño al ser los servicios que ofrece la empresa. Por su contraparte la Privacidad, concientización de personal y medios tiene el peor desempeño.

<img width="1027" height="483" alt="image" src="https://github.com/user-attachments/assets/542df716-e458-4748-ad5b-b3609f931d12" />

## Conclusiones
- Se destaca las fortalezas del negocio en el Monitoreo Continuo e Informes Periódicos (A3, A4), Respuestas a Incidentes y Registros de Auditoría (O15, O16), y Reportes de Accesos Fallidos y No Permitidos (T10, T16).
- Se destaca las brechas internas del negocio en el Plan de Contingencia sin pruebas ni revisiones (O6-O8), la falta de Políticas de Personal, Teletrabajo y Bajas (A2, O25), la falta de evaluación de impacto a la privacidad según la LOPDP (A5) con 0% de privacidad y concientización (O1) y la falta de documentación de buenas prácticas.
- Por último se detalla un plan de acción destacando cada una de las acciones recomendadas clasificando su prioridad en base a su criticidad, el responsable sugerido y el plazo máximo en que deben efectuarse. Además, una hoja de ruta desde las aplicaciones inmediatas hasta los cambios a mediano plazo (120 días) para alcanzar la meta de Nivel 2 (Gestionado) y acercarse al nivel 3 en la siguiente evaluación.

<img width="992" height="438" alt="image" src="https://github.com/user-attachments/assets/9333b4c3-d148-4e3e-9408-0c67833c01ac" />


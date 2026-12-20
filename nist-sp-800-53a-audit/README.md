\[EN/ES]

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

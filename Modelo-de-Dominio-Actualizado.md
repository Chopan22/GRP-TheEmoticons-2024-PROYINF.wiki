## Entidades Principales
- **Paciente**: Tiene atributos como nombre, apellido, rut, fecha de nacimiento y género.

- **Médico**: Incluye ID, nombre y apellido.

- **Radiólogo/Tecnólogo Médico**: También tiene ID, nombre y apellido.

- **Software/BD**: Maneja las imágenes DICOM.


## Relaciones
- **Paciente a Médico**: Un paciente puede ser tratado por uno o más médicos (0..* a 1..*).

- **Paciente a Radiólogo/Tecnólogo Médico**: Un paciente puede interactuar con varios radiólogos (0..*).

- **Interacción con Software/BD**: Tanto médicos como radiólogos interactúan con el software que gestiona las imágenes DICOM (0..* a 1).

Este modelo ilustra cómo se gestionan las relaciones y la información en el software

![UML base de datos](https://github.com/Chopan22/GRP-CodeConvergence-2024-PROYINF/blob/main/diagrama-1.png)


La justificación de que el modelo de dominio se mantenga igual al del semestre pasado es por los siguientes puntos:

- **Requerimientos Inalterados**: Los requerimientos del sistema no han cambiado, por lo que las entidades y relaciones necesarias para modelar el proceso de atención médica y la gestión de imágenes DICOM siguen siendo relevantes.

- **Estructura Efectiva**: El modelo anterior esefectivo en la representación de las interacciones entre pacientes, médicos y radiólogos, así como en la gestión de información. Mantenerlo asegura continuidad y estabilidad en el desarrollo.

- **Simplicidad del Modelo**: La claridad del modelo permite a todos los involucrados entender fácilmente las relaciones y procesos, lo cual es fundamental en un entorno colaborativo, este punto es sumamente importante, ya que el grupo de trabajo fue modificado, gracias a que se mantiene sencillo el modelo facilita el entendimiento rápido de los nuevos integrantes.

En resumen, el modelo de dominio se justifica por su efectividad, estabilidad, y la continuidad en los requerimientos del proyecto.
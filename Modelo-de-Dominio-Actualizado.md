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

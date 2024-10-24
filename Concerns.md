# _Concerns _

##  Modificabilidad (_Modifiability_)

**Concern**: El cliente requiere que la aplicación sea capaz de adaptarse a futuros cambios, como la actualización de componentes o la integración con nuevos dispositivos o servicios. Dado que los sistemas médicos suelen evolucionar, es importante que el software pueda mantenerse al día con nuevas tecnologías sin requerir grandes reescrituras.


##  Rendimiento (_Performance_)

**Concern**: El cliente necesita un sistema que gestione eficientemente grandes volúmenes de datos, como múltiples imágenes DICOM pesadas, manteniendo tiempos de respuesta rápidos en las búsquedas y visualizaciones.

##  Seguridad y privacidad (_Authorization, Resisting attacks_)

**Concern**: El cumplimiento de los estándares de protección de datos de salud es crucial, dado que se trabaja con información médica sensible. El sistema debe asegurar la confidencialidad y evitar accesos no autorizados.


# _Arquitectura_

##  Modificabilidad (_Modifiability_)

**Impacto en la arquitectura**: Se necesita una arquitectura flexible y desacoplada, donde los componentes puedan ser modificados o reemplazados sin afectar todo el sistema. Esto implica diseñar para la portabilidad, extensibilidad y reutilización, lo que aumenta la vida útil del software y reduce los costos futuros de mantenimiento​


##  Rendimiento (_Performance_)

**Impacto en la arquitectura**: Es crucial optimizar el manejo de datos para evitar latencias significativas. Esto implica decisiones sobre el uso de cachés, bases de datos distribuidas, y tecnologías de procesamiento en paralelo para manejar la carga creciente​

##  Seguridad y privacidad (_Authorization, Resisting attacks_)

Impacto en la arquitectura: Requiere implementar mecanismos sólidos de autenticación, autorización y cifrado tanto en reposo como en tránsito. También debe incluir auditoría de acceso y monitoreo de actividad


# _Como lo abordamos_

##  Modificabilidad (_Modifiability_)

**Como lo abordamos**: implementar una arquitectura basada en microservicios o patrones de diseño modulares que faciliten la modificación y extensión del sistema.

##  Rendimiento (_Performance_)

**Como lo abordamos**: implementar un sistema de caché inteligente para reducir la carga de las consultas repetidas, y considerar una arquitectura distribuida que permita escalar horizontalmente la capacidad de procesamiento a medida que aumenten los datos.

##  Seguridad y privacidad (_Authorization, Resisting attacks_)

**Como lo abordamos**: incorporar tecnologías como TLS para la transmisión segura de datos, y roles basados en permisos estrictos para asegurar que solo el personal autorizado acceda a la información sensible.


# __trade-offs_, y potenciales riesgos asociados_


_**Trade-offs**_: Al optimizar para rendimiento (caché y procesamiento paralelo), podrías comprometer la simplicidad del sistema, lo que impactaría la mantenibilidad. En términos de seguridad, implementar cifrado robusto puede introducir latencias, afectando la experiencia del usuario.

**Riesgos**: Un enfoque inadecuado en la seguridad podría llevar a violaciones de datos, lo cual es inaceptable en un sistema de salud. Por otro lado, una falta de escalabilidad en el manejo de grandes volúmenes de datos podría hacer que el sistema no sea usable a largo plazo.









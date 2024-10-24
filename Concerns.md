# _Concerns_

##  Modificabilidad (_Modifiability_)

**Concern**: El cliente requiere que la aplicación sea capaz de adaptarse a futuros cambios, como la actualización de componentes o la integración con nuevos dispositivos o servicios. Dado que los sistemas médicos suelen evolucionar, es importante que el software pueda mantenerse al día con nuevas tecnologías sin requerir grandes reescrituras o sea fácil de mantener y actualizar a medida que el sistema evoluciona.


##  Rendimiento (_Performance_)

**Concern**: El cliente necesita un sistema que gestione eficientemente grandes volúmenes de datos, como múltiples imágenes DICOM pesadas, manteniendo tiempos de respuesta rápidos en las búsquedas y visualizaciones, ya que el médico ni le paciente quiere perder su tiempo.

##  Seguridad y privacidad (_Authorization, Resisting attacks_)

**Concern**: El cumplimiento de los estándares de protección de datos personales de salud es crucial, dado que se trabaja con información médica sensible. El sistema debe asegurar la confidencialidad y evitar accesos no autorizados.


# _Arquitectura_

##  Modificabilidad (_Modifiability_)

**Impacto en la arquitectura**: Se necesita una arquitectura flexible y desacoplada, donde los componentes puedan ser modificados o reemplazados sin afectar todo el sistema. Esto implica diseñar para la portabilidad, extensibilidad y reutilización, lo que aumenta la vida útil del software y reduce los costos futuros de mantenimiento​, incluyendo una modularización de los componentes.


##  Rendimiento (_Performance_)

**Impacto en la arquitectura**: Es crucial optimizar el manejo de datos para evitar latencias significativas. Esto implica decisiones sobre el uso de cachés, bases de datos distribuidas, y tecnologías de procesamiento en paralelo para manejar la carga creciente, como también el hecho de tener contraseñas robustas para resistir ciberataques como uno de fuerza bruta.​.

##  Seguridad y privacidad (_Authorization, Resisting attacks_)

Impacto en la arquitectura: Requiere implementar mecanismos sólidos de autenticación, autorización y cifrado. También debe incluir auditoría de acceso y monitoreo de actividad sospechosa.


# _Como lo abordamos_

##  Modificabilidad (_Modifiability_)

**Como lo abordamos**: implementar una arquitectura basada en microservicios de diseño modulares que faciliten la modificación y extensión del sistema. usando la modularización podemos editar o hacer crecer algunas funciones sin generar errores en otras.

##  Rendimiento (_Performance_)

**Como lo abordamos**: esto debemos estudiarlo mas a fondo, ya que tenemos que implementar un sistema de caché inteligente para reducir la carga de las consultas repetidas, y considerar una arquitectura distribuida que permita escalar horizontalmente la capacidad de procesamiento a medida que aumenten los datos.

##  Seguridad y privacidad (_Authorization, Resisting attacks_)

**Como lo abordamos**: lo abordamos principalmente en el registro, ya que en el registro se pide al usuario, en este caso un médico, que ingrese sus datos y además una contraseña segura, la cual debe incluir números y caractéres especiales, aparte de las letras, tmabién se incorporan tecnologías como TLS para la transmisión segura de datos, y roles basados en permisos estrictos para asegurar que solo el personal autorizado acceda a la información sensible y no cualquier usuario.


# __trade-offs_, y potenciales riesgos asociados_


_**Trade-offs**_: Al optimizar para rendimiento (caché y procesamiento paralelo), podrías comprometer la simplicidad del sistema, lo que impactaría la mantenibilidad. En términos de seguridad, implementar cifrado robusto puede introducir latencias, afectando la experiencia del usuario, a demás de complicar el uso del software al necesitar una contraseña larga y difícil de escribir, haciendo que esto  contradice la necesidad de mantener una interfaz simple y amigable, ya que lo hará mas complejo. 
La modularidad también se ve afectada, ya que con los tiempos ajustados y la presión de los demás trabajos podemos tender a crear _Spaghetti code_ lo cual afecta a la calidad del código y su futura escabilidad.

**Riesgos**: Un enfoque inadecuado en la seguridad podría llevar a violaciones de datos, lo cual es inaceptable en un sistema de salud, como una filtración de datos y que alguna persona use esa información de forma maliciosa, además que como avanzan la tecnología la seguridad también se ve comprometida por lo que es una carrera de que el software crezca antes de que la tecnología lo alcance, como también se debe enseñar a los médicos el uso de contraseñas seguras y que no sean repetidas en algún otro software, ya que también está el riego de ingeniería social para un filtración de datos. Por otro lado, una falta de escalabilidad en el manejo de grandes volúmenes de datos podría hacer que el sistema no sea usable a largo plazo, sea lento y hasta inutilizable si se demora demasiado en cargar las imagenes DICOM o genere mas errores de los que se puede tener en cuenta.









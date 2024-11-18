# Análisis de Historias de Usuario No Completadas

## **HU 1: Búsqueda de Imágenes DICOM con Criterios Específicos**
### **Estado Actual:** No Completada
1. **Puntos Pendientes:**
   - Implementar la funcionalidad para filtrar imágenes DICOM basadas en los metadatos de la cabecera.
   - Mostrar las imágenes relacionadas en una vista organizada para facilitar la visualización.
   - Manejar resultados vacíos mostrando un mensaje amigable que sugiera revisar los criterios de búsqueda.

2. **Plan de Mejoramiento:**
   - **Tarea:** Desarrollar un módulo de búsqueda avanzado que procese criterios específicos de metadatos DICOM. Esto podría incluir integraciones con una base de datos optimizada para búsquedas rápidas.
   - **Pruebas:** Diseñar casos de prueba para verificar búsquedas exitosas, manejo de errores y visualización clara de los resultados.

3. **Dificultades Identificadas:**
   - Falta de uso del índice adecuado en los metadatos DICOM para búsquedas rápidas.

---

## **HU 2: Búsqueda de Imágenes DICOM por ID o Nombre del Paciente**
### **Estado Actual:** No Completada
1. **Puntos Pendientes:**
   - Implementar la funcionalidad para buscar imágenes DICOM asociadas a un paciente por su ID o nombre.
   - Ordenar los resultados de forma cronológica para facilitar el análisis médico.

2. **Plan de Mejoramiento:**
   - **Tarea:** Añadir un motor de búsqueda en la base de datos que permita realizar consultas eficaces por ID o nombre, asegurando que los resultados estén ordenados cronológicamente.
   - **Pruebas:** Probar tanto búsquedas exitosas como casos sin resultados para validar los mensajes y el orden de los datos.

3. **Dificultades Identificadas:**
   - Problemas con datos incompletos o inconsistentes en la base de datos.

---

## **Posibles Próximos Pasos para Mejoramiento de las HU**
1. **Revisión de Requerimientos:**
   - Validar si los criterios definidos cubren todas las necesidades del usuario final (el médico).

2. **Estimación con Planning Poker:**
   - Revaluar las HU considerando las dificultades y nuevas tareas identificadas. ya que algunas tareas fueron mas complejas de lo esperado.

3. **Planificación del Desarrollo:**
   - Dividir las HU en tareas más pequeñas, priorizando las funcionalidades críticas.


---

# Análisis de Historia de Usuario Completada

## **HU: Registro y Acceso (Login)**
### **Estado Actual:** Completada
1. **Descripción:**
   Como médico interesado en utilizar la plataforma, quiero registrarme correctamente proporcionando mis datos personales y profesionales para acceder a las funcionalidades del sistema y gestionar a mis pacientes.

2. **Criterios de Aceptación Cumplidos:**
   - **Creación de cuenta exitosa:**
     - Cuando el médico ingresa todos los datos requeridos correctamente (nombre, contraseña segura, etc.), el sistema crea la cuenta y permite el acceso al sistema.
   - **Validación de contraseña:**
     - Si el médico ingresa una contraseña que no cumple con los requisitos de seguridad, el sistema muestra un mensaje claro indicando el error y los criterios necesarios.

---

## **Evidencia de Cumplimiento:**
1. **Pruebas realizadas:**
   - Se verificó que la plataforma registra correctamente al usuario cuando todos los datos cumplen los requisitos.
   - Se validó que el sistema identifica errores en contraseñas no seguras, mostrando mensajes útiles.

2. **Resultados:**
   - La funcionalidad de registro funciona según lo esperado.
   - Los mensajes de error son claros y facilitan la corrección de los datos ingresados.

---

## **Conclusión:**
La HU de **Login** se completó exitosamente, cumpliendo con todos los criterios de aceptación. El sistema proporciona una experiencia clara y funcional al médico durante el proceso de registro.


---

# Análisis de Historias de Usuario Mejoradas

## **HU 1: Visualización de Imágenes DICOM desde Perspectivas Ortogonales**
### **Estado Actual:** Mejorada (Funcionalidades básicas implementadas)
1. **Descripción:**
   Como radiólogo en un centro médico, quiero visualizar imágenes DICOM desde perspectivas ortogonales y aplicar filtros específicos, para entender mejor las estructuras anatómicas y ofrecer diagnósticos más precisos.

2. **Progreso en los Criterios de Aceptación:** 
   - **Criterio (Visualización intuitiva de filtros):**  
     - **Estado:** Parcialmente implementado.  
     - **Descripción:** Se agregó un diseño inicial de interfaz para informar al usuario sobre los filtros aplicados, pero falta mejorar la usabilidad.

3. **Estimación de Story Points:**
   - Criterio: **5 puntos** (Progreso inicial, pero faltan refinamientos).

---

## **HU 2: Subida de Nuevas Imágenes DICOM**
### **Estado Actual:** Mejorada (Funcionalidad básica lograda)
1. **Descripción:**
   Como médico encargado del seguimiento de pacientes, quiero guardar nuevas imágenes DICOM en la base de datos para consulta futura y seguimiento del estado del paciente.

2. **Progreso en los Criterios de Aceptación:**
   - **Criterio 1 (Almacenamiento de imágenes DICOM):**  
     - **Estado:** Implementado.  
     - **Descripción:** El sistema almacena correctamente imágenes DICOM en la base de datos y las asocia con el doctor correspondiente

3. **Tiempo de Desarrollo:** 4 horas.

4. **Próximos Pasos:**
   - Mejorar el manejo del orden cronológico al almacenar imágenes.
   - Optimizar el proceso de subida para evitar errores en imágenes grandes o con metadatos complejos.

---

## **Conclusión General**
Ambas Historias de Usuario han sido mejoradas con progreso significativo en funcionalidades básicas, pero requieren ajustes y desarrollos adicionales para cumplir completamente con los criterios de aceptación:

- En la **HU 1**, se deben perfeccionar la organización de la interfaz y la implementación de filtros.
- En la **HU 2**, es necesario trabajar en el manejo del orden cronológico de las imágenes almacenadas.

Algunas HU fueron subestimadas las cuales no fueron completadas del todo, se necesita una reevaluación de estas tanto en story points como dividirla en HU de menor carga. Sin embargo, las HU hechas y las mejoradas, en su conjunto podemos decir que las mejoras realizadas ya representan un avance importante.  








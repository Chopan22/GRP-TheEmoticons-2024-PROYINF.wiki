# Análisis de Historias de Usuario No Completadas

## **HU 1: Búsqueda de Imágenes DICOM con Criterios Específicos**
### **Estado Actual:** No Completada
1. **Puntos Pendientes:**
   - Implementar la funcionalidad para filtrar imágenes DICOM basadas en los metadatos de la cabecera.
   - Mostrar las imágenes relacionadas en una vista organizada (e.g., carpeta o base de datos) para facilitar la visualización.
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

## **Próximos Pasos para Mejoramiento de las HU**
1. **Revisión de Requerimientos:**
   - Validar si los criterios definidos cubren todas las necesidades del usuario final (el médico).

2. **Estimación con Planning Poker:**
   - Revaluar las HU considerando las dificultades y nuevas tareas identificadas. Asignar una escala de puntos de historia basada en la experiencia acumulada.

3. **Planificación del Desarrollo:**
   - Dividir las HU en tareas más pequeñas, priorizando las funcionalidades críticas.


---
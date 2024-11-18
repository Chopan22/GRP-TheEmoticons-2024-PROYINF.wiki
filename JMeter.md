
# Análisis de Rendimiento (JMeter)




## Gráfico de barras
El gráfico presentado es un gráfico con los tiempos de respuesta del login generado por Apache JMeter, que mide los tiempos de respuesta promedio para diferentes endpoints o funcionalidades de tu proyecto bajo prueba de carga.

![Gráfico Jmeter](https://github.com/Chopan22/GRP-TheEmoticons-2024-PROYINF/blob/main/image_2024-11-17_223744862.png)


### Ejes del gráfico:
- **Eje X**: Diferentes funcionalidades o endpoints probados:
  - `GetLogin`: Endpoint de inicio de sesión.
  - `GetHome`: Página principal después del login.
  - `GetPatients`: Acceso a la sección de pacientes.
- **Eje Y**: Tiempo promedio de respuesta en **milisegundos**.

### Datos del gráfico:
- **GetLogin** (login de usuarios): Tiempo promedio de respuesta es **3,450 ms** (3.45 segundos).
- **GetHome**: Tiempo promedio de respuesta es **1,020 ms** (1.02 segundos).
- **GetPatients**: Tiempo promedio es **931 ms** (0.93 segundos).


## Contexto del Test de Rendimiento
### Escenario de Prueba:
- La prueba se realizó con **500 usuarios concurrentes**, simulando una alta carga de tráfico en el sistema.
- En una prueba anterior con **30 usuarios**, los tiempos fueron más bajos, lo que indica que el aumento de usuarios impacta negativamente en la capacidad de respuesta.

### Resultados del Login (`GetLogin`):
- **Tiempo promedio**: **3 segundos**.
- **Tiempo máximo**: **5 segundos** (peor caso).
- **Tiempo mínimo**: **2 segundos** (mejor caso).

### Observaciones:
- El endpoint `GetLogin` tiene un tiempo de respuesta significativamente más alto que los otros endpoints, indicando que el proceso de autenticación es más intensivo en recursos (posiblemente debido a validaciones o consultas a la base de datos).
- Los endpoints `GetHome` y `GetPatients` tienen tiempos de respuesta más bajos, mostrando que las operaciones después del login son más eficientes.



## Interpretaciónes
### 1. Identificar cuellos de botella en el login:
- Revisamos el código y las configuraciones del endpoint `GetLogin`. Creemos que es posible que esté procesando más datos de los necesarios o realizando consultas redundantes a la base de datos.
- Analizamos la infraestructura para garantizar que pueda manejar **500 usuarios concurrentes** sin degradar el rendimiento.

### 2. Escalar los recursos del sistema:
- Consideraramos un **escalado horizontal** (agregar más servidores) o **vertical** (mejorar la capacidad de los servidores) si la optimización del código no es suficiente.

---

### Descripciónes de las Tablas
La tabla muestra los resultados obtenidos durante las pruebas de carga realizadas con Apache JMeter para evaluar el rendimiento de varios endpoints en la aplicación. A continuación, Se presentan dos conjuntos de resultados obtenidos de las pruebas de carga usando Apache JMeter:


![Tabla Promedio tiempos de respuesta](https://github.com/Chopan22/GRP-TheEmoticons-2024-PROYINF/blob/main/image_2024-11-17_224142441.png)
![Tabla Promedio tiempos de respuesta](https://github.com/Chopan22/GRP-TheEmoticons-2024-PROYINF/blob/main/image_2024-11-17_225016104.png)





### Explicación de las Columnas

- **Label**: Nombre del endpoint probado durante la prueba de carga.
- **# Samples**: Número total de muestras realizadas para cada endpoint. En este caso, se realizaron 530 pruebas para cada uno de los endpoints (`GetLogin`, `GetHome` y `GetPacientes`).
- **Average**: Tiempo promedio de respuesta (en milisegundos) para cada endpoint. El promedio global para todas las pruebas es de 1803 ms.
- **Min**: Tiempo mínimo de respuesta registrado (en milisegundos). Este valor representa el mejor tiempo de respuesta observado para cada endpoint.
- **Max**: Tiempo máximo de respuesta registrado (en milisegundos). Es el peor tiempo de respuesta registrado durante las pruebas.
- **Std. Dev.**: Desviación estándar del tiempo de respuesta (en milisegundos). Indica la variabilidad en los tiempos de respuesta para cada endpoint, con valores más altos representando mayor variabilidad.

### Análisis de Resultados

1. **GetLogin**:
   - Tiempo promedio de respuesta: 3459 ms, lo que indica un tiempo de respuesta relativamente alto comparado con otros endpoints.
   - Variabilidad significativa con una desviación estándar de 914.68 ms, lo que sugiere que hay una inconsistencia en los tiempos de respuesta.

2. **GetHome**:
   - Tiempo promedio de respuesta más bajo entre los endpoints probados, con 1020 ms.
   - Desviación estándar de 347.09 ms, lo que indica que los tiempos de respuesta son relativamente consistentes.

3. **GetPacientes**:
   - Un tiempo promedio de 931 ms, lo que lo convierte en el endpoint con el tiempo de respuesta más eficiente.
   - La desviación estándar de 377.62 ms muestra una consistencia similar a la del endpoint `GetHome`.

4. **TOTAL**:
   - El tiempo promedio global de 1803 ms refleja la media de los tiempos de respuesta para todas las pruebas combinadas.
   - La desviación estándar global es 1318.36 ms, lo que indica una variabilidad considerable cuando se consideran todos los endpoints.

### Conclusión
La prueba de carga reveló que el endpoint `GetLogin` tiene los tiempos de respuesta más altos y la mayor variabilidad, lo que puede indicar la necesidad de optimizaciones. Los endpoints `GetHome` y `GetPacientes` muestran un rendimiento más consistente, con tiempos de respuesta aceptables y una menor desviación estándar. Es recomendable investigar las posibles causas del alto tiempo de respuesta en `GetLogin` y optimizar su manejo de carga.


![Gráfico de tiempo de respuesta](https://github.com/Chopan22/GRP-TheEmoticons-2024-PROYINF/blob/main/image_2024-11-17_225122436.png)





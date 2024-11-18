
# Análisis de Rendimiento (JMeter)




## Gráfico de barras
El gráfico presentado es un gráfico con los tiempos de respuesta del login generado por Apache JMeter, que mide los tiempos de respuesta promedio para diferentes endpoints o funcionalidades de tu proyecto bajo prueba de carga.

![Gráfico Jmeter](https://github.com/Chopan22/GRP-TheEmoticons-2024-PROYINF/blob/main/image_2024-11-17_230123204.png)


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

### Análisis Comparativo

1. **Cantidad de Muestras (# Samples)**:
   - En la **Tabla 1**, se realizaron 530 muestras para cada endpoint, sumando un total de 1590 muestras.
   - En la **Tabla 2**, se incrementó significativamente el número de muestras a 15,000 por endpoint, totalizando 45,000 muestras. Esto implica una prueba de carga más intensiva en la segunda ronda.

2. **Tiempo Promedio de Respuesta (Average)**:
   - En la **Tabla 1**, el tiempo promedio para `GetLogin` es de 3459 ms, mientras que en la **Tabla 2** el tiempo promedio para `Login` disminuye a 1984 ms.
   - Para `GetHome`/`Home`, el promedio sube ligeramente de 1020 ms en la **Tabla 1** a 1881 ms en la **Tabla 2**.
   - En el endpoint `GetPacientes`/`Pacientes`, el tiempo promedio también aumenta de 931 ms en la **Tabla 1** a 1904 ms en la **Tabla 2**.
   - Globalmente, el tiempo promedio pasa de 1803 ms en la **Tabla 1** a 1923 ms en la **Tabla 2**.

3. **Tiempo Mínimo (Min)**:
   - El mínimo tiempo de respuesta en la **Tabla 1** es significativamente bajo, con valores mínimos de 2 ms para `GetHome`. En la **Tabla 2**, el tiempo mínimo es ligeramente mayor, variando entre 14 ms y 161 ms dependiendo del endpoint.

4. **Tiempo Máximo (Max)**:
   - El tiempo máximo se incrementa en la **Tabla 2**, alcanzando hasta 6846 ms para `Login`, comparado con un máximo de 5068 ms en la **Tabla 1** para `GetLogin`.

5. **Desviación Estándar (Std. Dev.)**:
   - La desviación estándar disminuye para `Login` en la **Tabla 2** (793.48 ms) en comparación con `GetLogin` en la **Tabla 1** (914.68 ms), lo que sugiere una menor variabilidad en los tiempos de respuesta.
   - Para los endpoints `Home` y `Pacientes`, la desviación estándar es ligeramente mayor en la **Tabla 2**, indicando una mayor dispersión en los tiempos de respuesta.


### Conclusiones tablas

- La segunda prueba (Tabla 2) muestra una reducción general en la variabilidad de `Login`, pero los tiempos promedio de respuesta para `Home` y `Pacientes` aumentaron. Esto podría deberse a la mayor cantidad de muestras y a la carga más intensa aplicada.
- La variación en los tiempos máximos en la **Tabla 2** sugiere que la aplicación experimentó peaks de carga mayores, lo que puede haber revelado límites en la capacidad del sistema bajo condiciones de carga elevada.



---



![Gráfico de tiempo de respuesta](https://github.com/Chopan22/GRP-TheEmoticons-2024-PROYINF/blob/main/image_2024-11-17_225122436.png)






# Análisis de Rendimiento (JMeter)


![Gráfico Jmeter](https://github.com/Chopan22/GRP-TheEmoticons-2024-PROYINF/blob/main/image_2024-11-17_223744862.png)

![Tabla Promedio tiempos de respuesta](https://github.com/Chopan22/GRP-TheEmoticons-2024-PROYINF/blob/main/image_2024-11-17_224142441.png)

## Gráfico de barras
El gráfico presentado es un gráfico con los tiempos de respuesta del login generado por Apache JMeter, que mide los tiempos de respuesta promedio para diferentes endpoints o funcionalidades de tu proyecto bajo prueba de carga.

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

---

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

---

## Interpretaciónes
### 1. Identificar cuellos de botella en el login:
- Revisamos el código y las configuraciones del endpoint `GetLogin`. Creemos que es posible que esté procesando más datos de los necesarios o realizando consultas redundantes a la base de datos.
- Analizamos la infraestructura para garantizar que pueda manejar **500 usuarios concurrentes** sin degradar el rendimiento.

### 2. Escalar los recursos del sistema:
- Consideraramos un **escalado horizontal** (agregar más servidores) o **vertical** (mejorar la capacidad de los servidores) si la optimización del código no es suficiente.






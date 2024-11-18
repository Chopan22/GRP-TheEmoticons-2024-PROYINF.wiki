

# Ejecución inspección de software 
![](https://github.com/Chopan22/GRP-TheEmoticons-2024-PROYINF/blob/main/Images_Wiki/ejecucion.png)


## Resultados inspección

### Overview de la inspección
![](https://github.com/Chopan22/GRP-TheEmoticons-2024-PROYINF/blob/main/Images_Wiki/overview.png)


### Security Hotspots
![](https://github.com/Chopan22/GRP-TheEmoticons-2024-PROYINF/blob/main/Images_Wiki/security-hotspots.png)


### Measures
![](https://github.com/Chopan22/GRP-TheEmoticons-2024-PROYINF/blob/main/Images_Wiki/measures.png)


### Code
![](https://github.com/Chopan22/GRP-TheEmoticons-2024-PROYINF/blob/main/Images_Wiki/code.png)


# Criterios para elección del código a evaluar y corregir

Dentro de la exploración de los resultados dados por Sonarqube, nos encontramos con temas relacionados a librerías y código que se escapa del código escrito por el equipo. Un ejemplo de esto es la cantidad de eventualidades con la carpeta node_modules, donde encontramos recomendaciones respecto a la escritura de archivos dentro de esa carpeta.

Es por esto que hemos notado que los inconvenientes de nuestro código se refieren a convenciones de los lenguajes y/o librerías utilizadas en cada caso.

Dado esto, nos enfocaremos en los inconvenientes referentes a los bugs de mayor importancia.

# Criterios

Siguiendo la idea del punto anterior, consideraremos las recomendaciones de mayor nivel y relevancia para el desarrollo de nuestro software:

### Parámetros

En una primera instancia, filtraremos por el parámetro de fiabilidad y la necesidad de solucionar los bugs que puedan ocasionar estos inconvenientes encontrados por el sistema.

![](https://github.com/Chopan22/GRP-TheEmoticons-2024-PROYINF/blob/main/Images_Wiki/parametro-filtro-js.png)



### Bugs relevantes

Dentro de los bugs filtrados en el punto anterior, se encuentran los siguientes:

![](https://github.com/Chopan22/GRP-TheEmoticons-2024-PROYINF/blob/main/Images_Wiki/bugs-relevantes-software.png)


### Code smells

El siguiente parámetro a utilizar para corregir los inconvenientes dados por Sonarqube corresponde a los "Code Smells" de mayor nivel, estos nos indican ciertas irregularidades en nuestro código que podrían provocar problemas en el futuro

![](https://github.com/Chopan22/GRP-TheEmoticons-2024-PROYINF/blob/main/Images_Wiki/code-smells.png)

### Correción

El apartado de bug´s relevantes puede ser resuelto con el cambio del nombre del archivo, dado que no se está utilizando "use" al inicio de un Hook en react. Esto implicará el cambio del nombre del archivo y su importación en el resto de archivos. Esto se debe hacer en los 3 archivos que menciona Sonarqube.


El apartado de "Code Smells" corresponde a que el botón referenciado no cuenta con una tecla para realizar la misma función que el click, dado el contexto de la aplicación, pensamos que no es necesario abordar este inconveniente.

## Resultado Correción

Se puede ver que una vez corregido lo indicado por Sonarqube en la primera ejecución de la inspección, desaparecen los inconvenientes mencionados en la ejecución de la re-inspección.

![](https://github.com/Chopan22/GRP-TheEmoticons-2024-PROYINF/blob/main/Images_Wiki/resultado-correcion.png)







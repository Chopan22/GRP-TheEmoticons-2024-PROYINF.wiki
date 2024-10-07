En nuestro proyecto, los actores principales son el tecnólogo médico y el radiólogo. El tecnólogo médico se encargará de enviar las imágenes DICOM con su cabecera, para que sean procesadas en formato de código. Estas imágenes serán gestionadas por el software, que se encargará de procesarlas y convertir toda la información relevante de la imagen en un formato de texto estructurado.

Una vez que el software CodeConvergence haya entregado la información de la imagen en texto, el radiólogo la analizará detenidamente, identificando posibles anomalías y realizando un diagnóstico preciso a partir de los datos proporcionados.

![image](https://github.com/Chopan22/GRP-CodeConvergence-2024-PROYINF/assets/103473037/710e1f88-f21e-4cc4-a4a7-c499007acfea)

El diagrama muestra la interacción entre el tecnólogo médico, el software, y el radiólogo.

- El tecnólogo médico envía las imágenes DICOM al software para su procesamiento, junto con información técnica adicional.
- El software procesa las imágenes y extrae información relevante de la cabecera DICOM, filtrándola y preparándola para el radiólogo.
- El radiólogo recibe la información procesada, analiza las imágenes y, si es necesario, el software puede devolver información técnica al tecnólogo para un análisis más detallado.
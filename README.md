# proyecto-6-analisis-connectatel
1. Descripción del proyecto

Este proyecto tiene como objetivo analizar el comportamiento de los clientes de ConnectaTel, una empresa de telecomunicaciones con operaciones en México y Colombia, mediante el estudio de sus patrones de uso de llamadas y mensajes.

El análisis busca identificar diferencias entre segmentos de clientes, detectar valores atípicos y generar información que permita optimizar la oferta comercial y mejorar la experiencia del usuario.

2. Objetivos

Integrar y explorar tres fuentes de datos diferentes.

Identificar y corregir problemas de calidad de los datos.

Analizar el comportamiento de uso de llamadas y mensajes por cliente.

Examinar las distribuciones y detectar valores atípicos.

Segmentar los clientes según su nivel de uso y edad.

Formular conclusiones y recomendaciones comerciales basadas en los resultados.

3. Conjuntos de datos

Para desarrollar el proyecto se utilizaron tres archivos CSV:

Archivo

Descripción

plans.csv

Información de los planes disponibles, precios, beneficios y costos adicionales.

users_latam.csv

Información de los clientes, incluyendo edad, ciudad, fecha de registro y plan contratado.

usage.csv

Registro de actividad de los usuarios, incluyendo llamadas, mensajes, duración y longitud.

4. Herramientas y tecnologías

Python

Jupyter Notebook

Pandas

NumPy

Matplotlib

Seaborn

5. Desarrollo del análisis

El proyecto se desarrolló mediante las siguientes etapas:

Carga y exploración: importación de los conjuntos de datos y revisión de su estructura, dimensiones y tipos de datos.

Identificación de problemas de calidad: análisis de valores nulos, datos inconsistentes y valores centinela.

Limpieza de datos: corrección de valores inválidos, estandarización de fechas y tratamiento de valores faltantes.

Estadísticas descriptivas: agrupación de los registros por usuario y cálculo de indicadores de uso de llamadas y mensajes.

Visualización y detección de valores atípicos: elaboración de histogramas y diagramas de caja para estudiar las distribuciones e identificar observaciones extremas.

Segmentación de clientes: clasificación de usuarios según su nivel de uso y grupo de edad.

Análisis ejecutivo: interpretación de los resultados y formulación de recomendaciones para el negocio.

6. Entregables

Notebook de Jupyter con el desarrollo completo del análisis.

Este archivo README con la descripción y documentación del proyecto.

7. Ejecución del proyecto

Para reproducir el análisis:

Descarga o clona este repositorio.

Descarga los tres archivos CSV (plans.csv, users_latam.csv y usage.csv).

Coloca los archivos en una carpeta llamada datasets.

Abre el notebook en Jupyter Notebook o Google Colab.

Ejecuta las celdas en orden.

8. Autor

Proyecto desarrollado como parte del programa de formación de Analista de Datos de TripleTen.

## Resumen

Sistema basado en Visión por Computadora y NLP para digitalizar, transcribir y estructurar automáticamente libros matrices y actas manuscritas antiguas, convirtiendo archivos físicos frágiles en bases de datos digitales buscables y seguras.

Proyecto del curso de IA en desarrollo

# Digitalizador Inteligente de Libros Históricos

## Antecedentes

En muchas instituciones educativas y administrativas existen archivos históricos en papel (libros matrices y de actas con décadas de antigüedad) cuyo deterioro físico pone en riesgo la información.

* **Problema:** Consultar un legajo o verificar una certificación antigua requiere revisar manualmente cientos de folios manuscritos, un proceso lento y propenso a errores que desgasta el papel.
* **Frecuencia:** Es una necesidad habitual en áreas de gestión académica y archivos que realizan auditorías o emiten constancias históricas.
* **Motivación:** Habiendo trabajado en gestión académica y modernización de flujos administrativos mediante aplicaciones web, busco tender un puente entre los archivos físicos históricos y las bases de datos digitales sin depender de meses de carga manual.

## Datos y técnicas de IA

* **Fuentes de datos:** Imágenes escaneadas o fotografiadas en alta resolución de folios históricos (libros de actas y registros tabulares), junto con muestras etiquetadas para entrenar el reconocimiento de caligrafía y abreviaturas institucionales.
* **Técnicas de IA:**
  * **Visión por Computadora:** Segmentación automática de tablas, filas y columnas en cada página.
  * **Reconocimiento de Texto Manuscrito (HTR / OCR con Redes Neuronales):** Extracción de texto a partir de escritura cursiva y tipografías de época.
  * **Procesamiento de Lenguaje Natural (NLP):** Extracción de entidades (nombres, fechas, folios) y búsqueda por similitud (TF-IDF) para indexar y consultar los registros.

## ¿Cómo se utiliza?

El sistema está pensado para personal administrativo y archivistas desde una interfaz web:

1. **Captura:** El operador escanea o fotografía las páginas del libro físico.
2. **Procesamiento:** El modelo detecta la estructura, transcribe los campos manuscritos y normaliza fechas y nombres.
3. **Validación humana:** La interfaz muestra la imagen original junto al texto extraído, resaltando los campos con baja confianza para que el operador los confirme o corrija antes de guardar.
4. **Consulta:** Una vez validado, cualquier usuario autorizado puede buscar un registro por nombre, año o número de acta en segundos.

## Desafíos

* **Limitaciones:** No reemplaza la validez legal del documento original ni elimina por completo la supervisión humana; en páginas con manchas severas de humedad o tinta corrida, la revisión manual sigue siendo necesaria.
* **Ética y privacidad:** Como los libros contienen datos personales sensibles, el sistema requiere controles estrictos de acceso, anonimización para entrenamiento y almacenamiento seguro.

## Próximos pasos

* Desarrollar un prototipo funcional en Python con modelos preentrenados de OCR/HTR y búsqueda por similitud con TF-IDF sobre un lote piloto de páginas anonimizadas.
* Sumar detección automática de anomalías para alertar sobre saltos en la numeración de folios o fechas inconsistentes.

## Agradecimientos

* Inspirado en los conceptos de clasificación, representación de texto (TF-IDF) y redes neuronales aprendidos en el curso **Building AI** (Elements of AI - MinnaLearn & University of Helsinki).

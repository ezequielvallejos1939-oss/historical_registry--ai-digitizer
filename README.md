# Digitalizador Inteligente de Libros Históricos (Historical Registry AI Digitizer)

Proyecto del curso de IA en desarrollo (Final project for the Building AI course)

## Resumen

Sistema basado en Visión por Computadora y Procesamiento de Lenguaje Natural (NLP) diseñado para digitalizar, transcribir y estructurar automáticamente décadas de libros matrices y actas manuscritas en archivos institucionales, transformando registros físicos frágiles en bases de datos buscables.

## Antecedentes (Background)

En numerosas instituciones educativas y administrativas existen archivos históricos en papel (como libros matrices y libros de actas con más de 80 años de antigüedad) cuyo deterioro físico pone en riesgo la preservación de la información. 

* **Problema:** Consultar un legajo, verificar una certificación antigua o auditar actas requiere revisar manualmente cientos de folios manuscritos, un proceso lento, propenso a errores humanos y que acelera el desgaste del papel.
* **Frecuencia:** Es un problema cotidiano en áreas de gestión académica, archivos históricos y oficinas administrativas que necesitan emitir constancias o realizar auditorías retrospectivas.
* **Motivación personal:** Habiendo trabajado directamente en la gestión académica y modernización de flujos administrativos mediante aplicaciones web, identifiqué la necesidad crítica de tender un puente entre los archivos físicos históricos y las bases de datos digitales actuales sin depender de meses de carga manual.

## Datos y técnicas de IA

* **Fuentes de datos:** Imágenes escaneadas o fotografiadas en alta resolución de folios históricos (libros de actas y registros tabulares), junto con un conjunto de muestras etiquetadas manualmente para entrenar y validar el reconocimiento de caligrafía de época y abreviaturas institucionales.
* **Técnicas de IA:**
  * **Visión por Computadora y Detección de Layout:** Segmentación automática de tablas, filas y columnas en cada página escaneada.
  * **Reconocimiento de Texto Manuscrito (HTR / OCR basado en Redes Neuronales):** Extracción de texto a partir de escritura cursiva y tipografías antiguas.
  * **Procesamiento de Lenguaje Natural (NLP) y Clasificación:** Extracción de entidades nombradas (nombres, fechas, números de folio/acta, calificaciones) y búsqueda por similitud (como TF-IDF y embeddings) para indexar y consultar los registros.

## ¿Cómo se utiliza?

El flujo de trabajo está pensado para ser utilizado por personal administrativo y archivistas desde una interfaz web sencilla:

1. **Captura:** El operador escanea o fotografía las páginas del libro físico respetando un encuadre básico.
2. **Procesamiento:** El modelo detecta la estructura de la página, transcribe los campos manuscritos y normaliza fechas y nombres.
3. **Validación humana (Human-in-the-loop):** La interfaz muestra la imagen original junto al texto extraído, resaltando en color los campos donde el modelo tuvo baja confianza para que el operador los corrija con un clic antes de guardar.
4. **Consulta:** Una vez validado, cualquier usuario autorizado puede buscar un registro por nombre, año o número de acta en segundos sin volver a tocar el libro físico.

## Desafíos y limitaciones (Challenges)

* **¿Qué no resuelve?** No reemplaza la validez legal del documento original ni elimina por completo la supervisión humana; en páginas con manchas severas de humedad, tinta corrida o caligrafías extremadamente irregulares, la revisión manual sigue siendo indispensable.
* **Consideraciones éticas y de privacidad:** Dado que los libros contienen datos personales e institucionales sensibles, el sistema debe operar bajo estrictos controles de acceso, anonimización para entrenamiento y almacenamiento seguro, evitando exponer información privada en servicios públicos sin consentimiento.

## Próximos pasos (What next?)

* Construir un prototipo funcional en Python utilizando modelos preentrenados de OCR/HTR y un módulo de búsqueda por similitud con TF-IDF sobre un lote piloto de páginas anonimizadas.
* Incorporar detección automática de anomalías para alertar sobre saltos en la numeración de folios o inconsistencias en fechas históricas.

## Fuentes e inspiración (Acknowledgments)

* Inspirado en los conceptos de clasificación, representación de texto (TF-IDF) y redes neuronales aprendidos en el curso **Building AI** (Elements of AI - MinnaLearn & University of Helsinki).
* Proyectos de preservación digital y transcripción automática de archivos históricos mediante HTR (Handwritten Text Recognition).

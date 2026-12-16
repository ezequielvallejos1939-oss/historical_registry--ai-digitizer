# Intelligent Digitizer for Historical Registry Books

Building AI course project

## Summary

Sistema basado en Visión por Computadora y NLP diseñado para digitalizar, transcribir y estructurar automáticamente décadas de libros matrices y actas manuscritas antiguas, convirtiendo archivos físicos frágiles en bases de datos buscables.

## Background

En muchas instituciones educativas y administrativas existen archivos históricos en papel (libros matrices y libros de actas con más de 80 años de antigüedad) cuyo deterioro físico pone en riesgo la preservación de la información. Consultar un legajo, verificar una certificación antigua o auditar actas requiere revisar manualmente cientos de folios manuscritos, un proceso lento, propenso a errores humanos y que acelera el desgaste del papel. Es un problema cotidiano en áreas de gestión académica y archivos históricos. Habiendo trabajado en la gestión académica y modernización de flujos administrativos mediante aplicaciones web, busco tender un puente entre los archivos físicos históricos y las bases de datos digitales sin depender de meses de carga manual.

## How is it used?

La solución está pensada para personal administrativo y archivistas desde una interfaz web sencilla. El operador escanea o fotografía las páginas del libro físico, el sistema detecta la estructura de tablas y transcribe los campos manuscritos, y luego muestra la imagen original junto al texto extraído resaltando los campos con baja confianza para que el operador los valide o corrija antes de guardar. Una vez indexado, cualquier usuario autorizado puede buscar registros por nombre, año o número de acta en segundos sin volver a manipular el libro original.

## Data sources and AI methods

Los datos provienen de imágenes escaneadas o fotografiadas en alta resolución de folios históricos (libros de actas y registros tabulares), junto con muestras etiquetadas manualmente para entrenar y validar el reconocimiento de caligrafía de época y abreviaturas institucionales. Se emplearían técnicas de Visión por Computadora para segmentar filas y columnas, Reconocimiento de Texto Manuscrito (HTR / OCR basado en redes neuronales) para extraer el texto cursivo, y Term Frequency-Inverse Document Frequency (tf-idf) junto con expresiones regulares para indexar y consultar los registros.

## Challenges

La solución no reemplaza la validez legal del documento físico original ni elimina por completo la supervisión humana; en páginas con manchas severas de humedad, tinta corrida o caligrafías muy irregulares, la revisión manual sigue siendo indispensable. Además, al tratarse de registros con datos personales e institucionales sensibles, el sistema requiere controles estrictos de acceso y anonimización.

## What next?

A medida que el reconocimiento de escritura manuscrita sea más preciso, se podrá ampliar el sistema con un prototipo funcional en Python sobre un lote piloto de páginas anonimizadas e incorporar detección automática de anomalías para alertar sobre saltos en la numeración de folios o inconsistencias en fechas históricas.

## Acknowledgments

Inspired by the concepts of text representation (tf-idf) and neural networks from the Building AI course (MinnaLearn & University of Helsinki).

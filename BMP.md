# ¿Qué es un BMP?

BMP es un formato de imágenes llamado Windows Bitmap (.BMP), este formato es característicamente un archivo de mapa de bits con pixeles que se almacenan en forma de tabla.
La estructura del archivo bitmap consiste en;
* Encabezado del archivo     
Este da la información del tipo de archivo y su tamaño en el cuerpo, además indica el comienzo de la información. Esta estructura contiene cuatro campos; Firma (varios mapas de bits que indican las especificaciones del archivo), tamaño, campo reservado y la ubicación del principio de información en la imagen seleccionada. 
* Encabezado de información del mapa de bits     
Este proporciona información de la imagen, específicamente dimensiones y colores, se divide en tamaño, ancho, altura, numero de planos (valor siempre es 1), profundidad de colores, compresión, tamaño total, resolución vertical y horizontal, numero de colores de la paleta y numero de colores primarios en esta misma paleta.

* Paleta   
Una característica opcional, esta se define en 4 bytes, en forma sucesiva para cada una de las entradas, estas comprenden los 3 colores primarios.

* Codificación      
Se refiere a la codificación de las imágenes, estas se realizan escribiendo los bits en cada pixel correspondiente, uno por uno, línea por línea, todas en orden hasta que la imagen se completa, estas comienzan por la esquina inferior izquierda.

Esta cámara virtual empleará el formato de archivo [BMP][1]. Por limitaciones del proyecto, la captura de fotografías se basará en tomar una imagen aleatoria preinstalada en el dispositivo y enviarla como resultado, ha esta se le podrán aplicar distintos [filtros](#filtros) para cambiar su apariencia, además de incluir metadatos de la imagen, como fecha de captura, tamaño, etc.

## Archivos BMP 🖼️
Los archivos con formato [BMP][1] permiten guardar imágenes dentro de una computadora, estos poseen las siguientes estructuras[^1]:
| Estructura          | Bytes correspondientes  |
|:-------------------:|:-----------------------:|
| BITMAPFILEHEADER    | 0x00 0x0D               |
| BITMAPINFOHEADER    | 0x0E 0x35               |
| Arreglo RGBQUAD     | 0x36 0x75               |
| Arreglo Color-index | 0x76 0x275              |  


1. **BITMAPFILEHEADER**: permite identificar el tipo de archivo [2] (están en [little-endian](https://www.techopedia.com/definition/12892/little-endian)).
2. **BITMAPINFOHEADER**: contiene la información sobre las dimensiones y el formato de color[^3].
3. **RGBQUAD**: provee la intensidad de los colores RGB [2].
4. **Color-index**: contenido de la imagen [2].

## Ejemplo de una imagen con formato BMP

Para poder comprender mejor la estructura de una imagen BMP, se utilizara la siguiente imagen como ejemplo:  

![Imagen 8x8 pixeles de un arbol y un sol](https://github.com/ECCIUCRLQ/proyecto-ode/blob/main/doc/img/test_preview.png)


La estructura de la imagen anterior se ve de la siguiente manera:


![Representación hexadecimal de la imagen anterior](https://github.com/ECCIUCRLQ/proyecto-ode/blob/main/doc/img/test_hex_header.png)

![Tabla con la descripción de los valores importantes de un BMP](https://github.com/ECCIUCRLQ/proyecto-ode/blob/main/doc/img/table_test_hex.png)

Además se puede ver los pixeles de la imagen en la representación hexadecimal, en la siguiente imagen se van a subrayar para una mejor comprensión:

![Representación hexadecimal con pixeles subrayados](https://github.com/ECCIUCRLQ/proyecto-ode/blob/main/doc/img/test_hex_array.png)


***

[1] «Bitmap Storage», Microsoft Docs, 07-ene-2021. [En línea]. Disponible en: https://docs.microsoft.com/en-us/windows/win32/gdi/bitmap-storage.  
[2] K. Iqbal, «BMP - Image File Format», Fileformat.com, 11-oct-2019. [En línea]. Disponible en: https://docs.fileformat.com/image/bmp/.  
[3] «BITMAPINFOHEADER structure», Microsoft.com. [En línea]. Disponible en: https://docs.microsoft.com/en-us/previous-versions//dd183376(v=vs.85).  

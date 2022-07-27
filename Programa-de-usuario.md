Para una vez instalado el programa de usuario antes de ejecutarlo hay que especificar la imagen que se va a utilizar que debería ser de tipo '.bmp' y de '24' bits. Una vez ejecutado, despliega un menú con un total de 11 filtros por utilizar.
# Curvas RGB

Para hacer los filtros se utilizó una implementación simple de edición de curvas RGB.


![Ejemplo de curvas RGB](https://user-images.githubusercontent.com/64050928/181373860-8af2a326-e68e-4a50-ad49-2019c15dea71.png)


Lo que se hace para modificar la imagen es alterar los valores extremos (negros o blancos) y los medios, según como se modifiquen las curvas se pueden hacer distintas combinaciones para poder generar una gran cantidad de filtros.

# Filtros
Estos son los 11 filtros que se pueden aplicar a una imagen:  

[normal]: https://github.com/ECCIUCRLQ/proyecto-ode/blob/main/src/User%20Program/ejemplos/AA%20ORIGINAL.bmp "Imagen de referencia normal"
[vintage]: https://github.com/ECCIUCRLQ/proyecto-ode/blob/main/src/User%20Program/ejemplos/VINTAGE.bmp "Imagen de referencia con filtro vintage"
[negativo]: https://github.com/ECCIUCRLQ/proyecto-ode/blob/main/src/User%20Program/ejemplos/NEGATIVO.bmp "Imagen de referencia con filtro negativo"
[contraste]: https://github.com/ECCIUCRLQ/proyecto-ode/blob/main/src/User%20Program/ejemplos/CONTRASTE.bmp "Imagen de referencia con filtro contraste"
[brillo]: https://github.com/ECCIUCRLQ/proyecto-ode/blob/main/src/User%20Program/ejemplos/BRILLO.bmp "Imagen de referencia con filtro brillo"
[saturacion]: https://github.com/ECCIUCRLQ/proyecto-ode/blob/main/src/User%20Program/ejemplos/SATURACION.bmp "Imagen de referencia con filtro saturacion"
[heatmap]: https://github.com/ECCIUCRLQ/proyecto-ode/blob/main/src/User%20Program/ejemplos/HEATMAP.bmp "Imagen de referencia con filtro heatmap"
[amaro]: https://github.com/ECCIUCRLQ/proyecto-ode/blob/main/src/User%20Program/ejemplos/AMARO.bmp "Imagen de referencia con filtro amaro"
[1977]: https://github.com/ECCIUCRLQ/proyecto-ode/blob/main/src/User%20Program/ejemplos/1977.bmp "Imagen de referencia con filtro 1977"
[rojizo]: https://github.com/ECCIUCRLQ/proyecto-ode/blob/main/src/User%20Program/ejemplos/ROJIZO.bmp "Imagen de referencia con filtro rojizo"
[azulado]: https://github.com/ECCIUCRLQ/proyecto-ode/blob/main/src/User%20Program/ejemplos/AZULADO.bmp "Imagen de referencia con filtro azulado"
[desaturado]: https://github.com/ECCIUCRLQ/proyecto-ode/blob/main/src/User%20Program/ejemplos/DESSATURADO.bmp "Imagen de referencia con filtro desaturado"
[popart]: https://github.com/ECCIUCRLQ/proyecto-ode/blob/main/src/User%20Program/ejemplos/POPART.bmp "Imagen de referencia con filtro popart"

<details>
  <summary>Vintage</summary>
  
| ![alt text][normal] | ![alt text][vintage] |
|:-------------------:|:--------------------:|

  El filtro vintage le da una apariencia antigua a las fotos.
</details>

<details>
  <summary>Negativo</summary>
  
| ![alt text][normal] | ![alt text][negativo] |
|:-------------------:|:---------------------:|
  
  Con este filtro los blancos son tratados como negros y los negros como blancos.
</details>

<details>
  <summary>Contraste</summary>
  
| ![alt text][normal] | ![alt text][contraste] |
|:-------------------:|:---------------------:|
  
  Con este filtro los blancos y negros aumentan su saturación.
</details>

<details>
  <summary>Brillo</summary>
  
| ![alt text][normal] | ![alt text][brillo] |
|:-------------------:|:---------------------:|
  
  Con este filtro aumenta el brillo de toda la imagen
</details>

<details>
  <summary>Saturacion</summary>
  
| ![alt text][normal] | ![alt text][saturacion] |
|:-------------------:|:---------------------:|
  
  Con este filtro los colores de la imagen se hacen más "vivos".
</details>


<details>
  <summary>HeatMap</summary>
  
| ![alt text][normal] | ![alt text][heatmap] |
|:-------------------:|:---------------------:|
  
  Este filtro simula una imagen de calor.
</details>

<details>
  <summary>Amaro</summary>
  
| ![alt text][normal] | ![alt text][amaro] |
|:-------------------:|:---------------------:|
  
  Este filtro aumenta los azules y amarillos de la imagen.
</details>

<details>
  <summary>1977</summary>
  
| ![alt text][normal] | ![alt text][1977] |
|:-------------------:|:---------------------:|
  
  Con este filtro la imagen simula una ambinetación de los 70s.
</details>

<details>
  <summary>Rojizo</summary>
  
| ![alt text][normal] | ![alt text][rojizo] |
|:-------------------:|:---------------------:|
  
  Con este filtro las imágenes se vuelven más rojas.
</details>

<details>
  <summary>Azulado</summary>
  
| ![alt text][normal] | ![alt text][azulado] |
|:-------------------:|:---------------------:|
  
  Con este filtro las imágenes se vuelven más azules.
</details>


<details>
  <summary>Desaturado</summary>
  
| ![alt text][normal] | ![alt text][desaturado] |
|:-------------------:|:---------------------:|
  
  Este filtro vuelve más grises los colores de la imagen.
</details>


<details>
  <summary>Popart</summary>
  
| ![alt text][normal] | ![alt text][popart] |
|:-------------------:|:---------------------:|
  
  Este filtro trata de emular un diseño basado en el movimiento de arte conocido como Pop Art.
</details>
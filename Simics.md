Para este trabajo se utiliza un entorno de simulación llamado Simics que permite simular tanto el dispositivo PCI como la computadora donde se va a conectar.
## Motivación
Una de las ventajas de usar Simics es que puede hacer magia. No literalmente, pero tiene un tipo de instrucción que permite pausar todo el sistema. Puede pausar el kernel, el dispositivo PCI, toda la simulación, lo que ayuda a poder inspeccionar de una mejor manera cualquier error que se encuentre en el proyecto que se esté trabajando.  
Además de esto, el poder simular todo el tipo permite poder aprende como funciona todos los sistemas de una computadora, algo que normalmente es muy complicado de hacer.  
## Instalación
Para poder usar Simics es necesario pasar por el proceso de instalación que se encuentra en este [link](https://www.intel.com/content/www/us/en/developer/articles/guide/simics-simulator-installation.html)
## Depuración
Una de las ventajas que tiene Simics es la posibilidad de depurar todo el sistema operativo de un dispositivo, para así poder verificar su correcto funcionamiento. Para poder usarlo se puede seguir el siguiente procedimiento:   
Iniciar Simics es muy sencillo, solo es necesario ejecutar el programa, preferiblemente con un target especificado, en este caso será el target clear-linux.

![Terminal iniciando Simics con el target clear linux](https://user-images.githubusercontent.com/64050928/180616051-85506218-40ff-47ea-94d1-50cb3051c040.png)

### Guardar checkpoints 
Una herramienta importante que posee Simics es la posibilidad de crear checkpoints del estado de la máquina virtualizada para poder acceder a este en otra ocasión, por ejemplo, evitando el proceso de boot de la máquina. Para hacer checkpoints se usan los siguientes comandos:  
* `write-configuration <el nombre del checkpoint>`: que genera una carpeta con el nombre indicado que servirá como checkpoint.
* `read-configuration <el nombre del checkpoint>`: carga el checkpoint especificado para ser ejecutado. 
### Subir archivos a la máquina
También se puede conectar a la máquina virtual para enviarle archivos utilizando el agent manager:  
* `start-agent-manager`: para inciarlo de lado de Simics.
* `agent-manager.connect-to-agent <nombre>`: para conectarlo con la máquina virtual emplea como nombre predeterminado matic0.
* `matic0.upload <fuente> <destino>`: con este código ya se podría subir un archivo a la máquina virtual.

### Break points
Hay dos formas para agregar breakpoints en el código que se quiere depura, la primera utilizando ensamblador:  
```
asm("cpuid" : : "a" (0x4711))
```
En el caso de esta tarea se va a usar la opción dos, que es utilizar las instrucciones mágicas, que se pueden incluir en el código agregando el header magic-instruction.h, y se colocan escribiendo la instrucción `MAGIC(<algún identificador>)`.

![Ejemplo de como utilizar la operación mágica](https://user-images.githubusercontent.com/64050928/180616030-285f6d02-4157-41f1-b11b-72f249e8ed07.png)

Como se muestra en la imagen anterior, se coloca una instrucción mágica con el identificador 7. Y en la consola de Simics se tiene que activar para que pause el sistema en esa función mágica, para eso se utiliza el comando `bp.magic.break <identificador>`.

### Depurando
Cuando se corre el programa se puede ver que hubo una pausa en el sistema porque todo se pone en blanco y negro como en la siguiente imagen:

![Como se ve la simulación en pausa](https://user-images.githubusercontent.com/64050928/180616015-478cae18-ddd3-4ef0-ba0f-ffd89f695831.png)

Pero antes de poder comenzar a depurar es necesario colocar dos comandos enable-debugger y debug-context.

Ya se puede ver entonces que Simics pausó la máquina, ahora se pueden usar distintas instrucciones para ver el código, entre ellas:
* `da`: que muestra el código en ensamblador.
* `step`: para pasar a la siguiente línea.
También a las instrucciones se les puede ingresar el parámetro count para ver más líneas. Por ejemplo:

![Ejemplo de ver 10 líneas de un código](https://user-images.githubusercontent.com/64050928/180616133-b7644db2-be59-405b-8023-63080861a1de.png)

## Lenguaje de modelado de dispositivos (DML)
DML se basa en la utilización de objetos, cada modelo DML describe un objeto de dispositivo, el cual puede contener a su vez miembros objeto, estos objetos miembros también pueden tener sus propios miembros. Cada objeto puede tener métodos (que implementan la funcionalidad del objeto) y parámetros (que describen las propiedades estáticas). Cada objeto es de un tipo definido, pero se puede sobrescribir o modificar su miembros, métodos y parámetros.

> TODO: crear gráfico que explique mejor

## Objetos de un dispositivo en Simics
Estos son algunos de los objetos que se pueden utilizar en Simics:

| **Objeto**     | **Descripción**                                                                                                                                                                                                                               |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Parameters     | Se utiliza para describir propiedades estáticas de un objeto, permitiendo que algunas puedan ser configuradas por el usuario.                                                                                                                 |
| Methods        | Implementan las funcionalidades de los objetos, es similar a C pero en DML pueden tener cualquier cantidad de valores de entrada y salida.                                                                                                    |
| Device         | Corresponden a un objeto de configuración de Simics.                                                                                                                                                                                          |
| Register Banks | Es un grupo de registros, para exponerlos al exterior de la simulación mediante **_io\_memory_**, y para scripting y interfaz de usuario con **_register\_view_**, **_register\_view\_read\_only_** y **_bank\_instrumentation\_subscribe_**. |
| Registers      | Es un objeto que contiene valores enteros, normalmente es un segmento de locaciones consecutivas el espacio de direcciónes del bank. Cada registro tiene un tamaño fijo de bytes de 8 bits. El tamaño se da con el parámetro **_size_**.      |
| Attributes     | Representa un atributo del objeto de configuración Simics del dispositivo. Se crean de forma automática para objetos register y connect.                                                                                                      |
| Connects       | Es un contenedor para una referencia a un objeto configuración de Simics. Se especializa en manejar conexiones entre objetos.                                                                                                                 |
| Interaces      | Deben estar declaradas dentro de un objeto connect, y tiene la propiedad que sea necesario o no un objeto conectado para implementarse.                                                                                                       |
| Implements     | Sriven para exportar interfaces.                                                                                                                                                                                                              |

## Más sobre Registers

## Más sobre Attributes

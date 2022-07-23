# Dispositivo
...
## PCI bus
Creado para poder tener una comunicación entre procesador y dispositivos de alta velocidad que pueda mantenerse por generaciones, que además es independiente del procesador.
Se puede inicializar y configurar por completo mediante software, mediante un Configuration Address Space, todos los dispositivos poseen 256 bytes de registro de configuración para dicho propósito. Para leer y escribir utilizan ciclos de configuración que acceden al Configurations Space del dispositivo.
Para poder acceder al PCI configuration space es necesario tener un mecanismo en el sistema para hacerlo, esto normalmente lo realiza el Host to PCI Bridge (Host Bridge).
### Mecanismo para acceder al Configuration Space
CONFIG_ADDRESS (0xCF8): la dirección de configuración que se quiere acceder. Los dos bits más bajos deben ser siempre cero.
 CONFIG_DATA (0xCFC): acceder a este genera el acceso a la configuración y lo transfiere desde o hacia el registro CONFIG_DATA.

| Bit 31                                                                                         | Bit 30-24 | Bits 23-16                                       | Bits 15-11                                                                    | Bits 10-8                                                   | Bits 7-0            |
| ---------------------------------------------------------------------------------------------- | --------- | ------------------------------------------------ | ----------------------------------------------------------------------------- | ----------------------------------------------------------- | ------------------- |
| **Bandera de habilitado.** Para cuando se deba traducir CONFIG\_DATA a ciclos de configuración | Reservado | **Numero de bus.** Para elegir un bus en específico. | **Numero de dispositivo.** Para seleccionar el dispositivo en específico del bus. | **Miembro de función.** Selecciona una función del dispositivo. | **Offset de registro.** |

## Estructura de un dispositivo PCI
Para un dispositivo con Header de tipo 0x0 su estructura sería la siguiente:

| **Registro**| **Offset**| **31-24**                            | **23-16**                     | **15-8**                                 | **7-0**                         |
| -------- | ------ | ------------------------------------- | ------------------------------ | --------------------------------------- | --------------------------- |
| 0x0      | 0x0    | ID del dispositivo                    | ID del Vendedor                |
| 0x1      | 0x4    | Estado                                | Comando                        |
| 0x2      | 0x8    | Codigo de Clase                       | Subclase                       | Interfaz de programación Byte (Prog IF) | ID de revisión              |
| 0x3      | 0xC    | BIST                                  | Tipo de Header                 | Tiempo de latencia                      | Tamaño de la línea de caché |
| 0x4      | 0x10   | Dirección base #0 (BAR0)              |
| 0x5      | 0x14   | Dirección base #1 (BAR1)              |
| 0x6      | 0x18   | Dirección base #2 (BAR2)              |
| 0x7      | 0x1C   | Dirección base #3 (BAR3)              |
| 0x8      | 0x20   | Dirección base #4 (BAR4)              |
| 0x9      | 0x24   | Dirección base #5 (BAR5)              |
| 0xA      | 0x28   | Puntero CIS de CardBus                |
| 0xB      | 0x2C   | ID del subsistema                     | ID de proveedor del subsistema |
| 0xC      | 0x30   | Dirección base de la ROM de expansión |
| 0xD      | 0x34   | Reservado                             | Puntero de capacidades         |
| 0xE      | 0x38   | Reservado                             |
| 0xF      | 0x3C   | Latencia máxima                       | Concesión mínima               | PIN de interrupción                     | Línea de interrupción       |

TODO: explicar cada campo y su función

### Registros de dirección base (BARs)
Los BARs se utilizan para guardar direcciones de memoria u offsets a direcciones de puertos. Hay dos tipos: de espacio de memoria y de espacio de entrada/salida. Se pueden distinguir porque el bit más bajo es siempre 0 en los BARs de memoria y siempre 1 en los de entrada/salida.
## Modelar dispositivos PCI
Un dispositivo PCI en Simics contiene estos objetos:
* `pci-bus`: modela el bus al cual se conectan los dispositivos PCI.
* `memory-space`: modela 3 espacios de memoria, Memoria, E/S (I/O) y Configuración
* `bridge`: que conecta el bus PCI con todo el resto del sistema, puede ser de tipo host-to-PCI o PCI-to-PCI.

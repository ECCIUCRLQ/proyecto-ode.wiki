Este proyecto trata de simular la creación de un dispositivo PCI desde cero, incluyendo su comportamiento a nivel físico, sus acciones a nivel virtual y su controlador para poder utilizarlo con una computadora.

## Diseño
![alt text](https://github.com/ECCIUCRLQ/proyecto-ode/blob/main/doc/img/dise%C3%B1o.png)


El proyecto tiene distintos componentes que se interconectan entre ellos. El principal es el dispositivo que es una cámara, esta se conecta mediante PCI, ha algún computador, para que estos dos se puedan comunicar correctamente se necesita de un controlador. También es necesario de un programa que pueda emplear el usuario para comunicarse con el dispositivo.
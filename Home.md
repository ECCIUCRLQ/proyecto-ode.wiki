Para comprender mejor el proyecto se brindan las siguientes secciones que detallan a profundidad el funcionamiento de todas las parte que lo componen.

- [Bitmap](https://github.com/ECCIUCRLQ/proyecto-ode/wiki/Bitmap)
- [Dispositivo](https://github.com/ECCIUCRLQ/proyecto-ode/wiki/Dispositivo)
- [PCI](https://github.com/ECCIUCRLQ/proyecto-ode/wiki/PCI)
- [Simics](https://github.com/ECCIUCRLQ/proyecto-ode/wiki/Simics)

## 🎨 Diseño
![alt text](https://github.com/ECCIUCRLQ/proyecto-ode/blob/main/doc/img/dise%C3%B1o.png)


El proyecto tiene distintos componentes que se interconectan entre ellos. El principal es el dispositivo que es una cámara, esta se conecta mediante PCI, ha algún computador, para que estos dos se puedan comunicar correctamente se necesita de un controlador. También es necesario de un programa que pueda utilizar el usuario para comunicarse con el dispositivo.
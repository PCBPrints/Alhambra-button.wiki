# Placa Alhambra-Button

![](https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-01.jpg)

## Repositorio

[Github repo](https://github.com/PCBPrints/Alhambra-button)

## Introducción

Placa **periférica** para la tarjeta [Icezum Alhambra](https://github.com/FPGAwars/icezum/wiki), con un **pulsador**. Incluye una resistencia de pull-down para que se reciba un **0** cuando **no está pulsado** y un **1 al apretarlo** (lógica positiva). El PCB de la placa es **imprimible** con una impresora 3D, de manera que podemos tener todas las que queramos. Sólo hace falta comprar los componentes y soldarlos

![](https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-02.jpg)

La **Alhambra-Button** se enchufa a cualquiera de los **conectores macho de 3 pines** que tienen las 20 entradas/salidas de la [Icezum Alhambra](https://github.com/FPGAwars/icezum/wiki)

![](https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-03.png)

El PCB está diseñado con la herramienta libre [FreeCAD](http://www.freecadweb.org/), y las fuentes están disponibles para que se pueden realizar las modificaciones que se quieran

## Esquema

![](https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-04.png)

Las señales **S**, **V**, **G** son las que se tienen acceso en los conectores macho de 3 pines de la Icezum Alhambra:
* **S**: Señal. Viene del pin de la FPGA
* **V**: VCC. Alimentación de 5V. Viene a través del switch de on/off de manera que lo usamos para "apagar" el periférico
* **G**: GND. Masa

## Listado de materiales

| Componente | Descripción |
|------------|--------------|
| [[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-component-01.png|width=300px]] | **Resistencia de 2K**, 1/4W, pasante |
| [[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-component-03.png|width=300px]] | **Pulsador pequeño**, pasante
| [[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-component-02.png|width=300px]] | **Conector acodado de 3 pines**. Paso 2.54mm. Pasante

## Probando los botones

Para probar la Alhambra button, la conectamos al **pin D13** de la Icezum Alhambra

![](https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-06.png)

Abrimos este [ejemplo de prueba](https://github.com/PCBPrints/Alhambra-button/raw/master/test/test1.ice) con el [Icestudio 0.3](https://github.com/FPGAwars/icestudio).  Es una prueba "hola mundo" en la que hay 4 leds encendidos, y cuando se deja pulsado el botón, cambia a los otros 4

![](https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-05.png)

Lo sintetizamos y descargamos en la Icezum Alhambra. El funcionamiento se muestra en este **vídeo de Youtube**

[![Click to see the youtube video](http://img.youtube.com/vi/XUYlTJW52HY/0.jpg)](https://www.youtube.com/watch?v=XUYlTJW52HY)




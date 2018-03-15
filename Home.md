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

### NOTA sobre los pulsadores en la placa Icezum Alhambra

- Cuando lo conectamos a los **pines de 3.3v** de la Icezum Alhambra (GPx), los valores típicos de la resistencia que usaremos serán entre **1K** y **100K** 
- Para la conexión a los **pines de 5v**, usamos el mismo esquema que para los de 3.3v pero la resistencia de pull-down tiene que estar entre **470ohm** y **2K**. El valor recomendado es de **1K**

## Listado de materiales

| Componente | Descripción |
|------------|--------------|
| [[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-component-01.png]] | **Resistencia de 2K**, 1/4W, pasante |
| [[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-component-03.png]] | **Pulsador pequeño**, pasante
| [[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-component-02.png]] | **Conector acodado de 3 pines**. Paso 2.54mm. Pasante

## Probando los botones

Para probar la Alhambra button, la conectamos al **pin D13** de la Icezum Alhambra

![](https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-06.png)

Abrimos este [ejemplo de prueba](https://github.com/PCBPrints/Alhambra-button/raw/master/test/test1.ice) con el [Icestudio 0.3](https://github.com/FPGAwars/icestudio).  Es una prueba "hola mundo" en la que hay 4 leds encendidos, y cuando se deja pulsado el botón, cambia a los otros 4

![](https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-05.png)

Lo sintetizamos y descargamos en la Icezum Alhambra. El funcionamiento se muestra en este **vídeo de Youtube**

[![Click to see the youtube video](http://img.youtube.com/vi/XUYlTJW52HY/0.jpg)](https://www.youtube.com/watch?v=XUYlTJW52HY)

## Montaje de la Alhambra Button

El montaje es similar al del [PCB Imprimible Hola Mundo](https://github.com/Obijuan/3D-parts/wiki/PCB-Led-hola-mundo#instrucciones-de-montaje), pero con otros componentes

### Paso 1: Materiales necesarios

[[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-mounting-01.jpg|width=500px]]

Conseguir todos los materiales necesarios:

* PCB de la Alhambra-button, impreso en 3D
* Una chincheta
* Una resistencia de 2K y 1/4 Watios de potencia
* Un pulsador pequeño
* Un conector acodado de 3 pines, de 2.54mm de paso

**Parámetros** usados en las pruebas de impresión de la placa:
* **Altura de capa**: 0.2mm
* **Velocidad**: 40mm/s (Al ser una pieza pequeña, mejor que vaya lento)
* **Laminador**: Cura 2.4.0
* **Impresora**: Prusa i3
* **Tiempo total de impresión**: 10 minutos

### Paso 2: Repasar los taladros con la chincheta

[[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-mounting-02.jpg|width=500px]]

Si observamos la **placa** impresa por la **parte inferior**, vemos la **canaleta** pero **no los taladros**. Esto es porque hay una capa muy fina de plástico (0.2mm) necesaria para que la canaleta se imprima bien. Usaremos una **chincheta** para **repasar estos taladros**

[[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-mounting-03.jpg|width=500px]]

Introducimos la **chicheta** por los **taladros de la parte superior** y presionamos ligeramente hasta que atraviese la capa de plástico y aparezca por la **parte inferior**

[[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-mounting-04.jpg|witdh=500px]]

Repetimos la operación con los **9 taladros** que hay. Todos se deben ver desde la parte inferior

### Paso 3: Insertar el conector de 3 pines

[[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-mounting-05.jpg|witdh=500px]]

Meter el conector acodado de 3 pines. Los 3 pines asomarán por la parte inferior

[[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-mounting-06.jpg|width=500px]]

Para que sea más fácil de conectarlo a la resistencia, y evitar que se salga, estañeamos las tres pines

[[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-mounting-07.jpg|width=500px]]

### Paso 4: Insertar la resistencia de 2K

[[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-mounting-08.jpg|width=500px]]

Insertamos **la resistencia** en el hueco indicado en la foto, en **paralelo** con el conector anterior

[[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-mounting-09.jpg|width=500px]]

La introducimos hasta el **fondo**, de manera que su cuerpo quede **totalmente metido** en el hueco

[[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-mounting-10.jpg|width=500px]]

**Doblamos las patas** como se indica en la foto. Cada pata de la resistencia se soldará en el paso siguiente a los pines del conector hacia donde apuntan

### Paso 5: Soldar la resistencia al conector

[[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-mounting-11.jpg|width=500px]]

Empezamos soldado el pin superior de la resistencia. Usamos unos **alicates de punta plana y fina** para hacer que la pata de la resistencia quede lo más pegada a la base de la placa

[[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-mounting-12.jpg|width=500px]]

Damos un **punto de soldadura** en la unión de la pata superior de la resistencia y el pin superior del conector

[[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-mounting-13.jpg|width=500px]]

**Repetimos** el proceso para **la otra pata de la resistencia**. Usamos los alicates para que la pata se quede pegada al fondo y damos un punto de soldadura

[[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-mounting-14.jpg|width=500px]]

**Cortamos** el sobrante de las patas de las resistencias con unos **alicates de corte**

[[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-mounting-15.jpg|width=500px]]

**¡IMPORTANTE!** Guardaremos los cortes de las patas para usarlos en las conexiones con el pulsador

### Paso 6: Colocar el pulsador

[[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-mounting-16.jpg|width=500px]]

**Insertamos el pulsador** como se muestra en la foto, de forma que entre completamente

[[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-mounting-17.jpg|width=500px]]

Los **4 pines** del pulsador deben asomar por la **parte inferior**

[[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-mounting-18.jpg|width=500px]]

**Damos 4 puntos de soldadura**, uno en cada para del pulsador para que no se caiga al dar la vuelta a la placa. Esto permitirá también que sea más fácil su conexión con la resistencia en el siguiente paso

### Paso 7: Soldar el pulsador

[[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-mounting-19.jpg|width=500px]]

Tomamos uno de los **recortes sobrantes** de las patas de la resistencia, lo estañeamos y lo **soldamos al pin central** del conector

[[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-mounting-20.jpg|width=500px]]

El otro extremo lo soldamos a la pata superior de la resistencia y cortamos el sobrante

[[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-mounting-21.jpg|width=500px]]

Repetimos para la otra pata de la resistencia. Usamos el otro trozo sobrante, lo estañeamos, **lo soldamos** al pin inferior del conector y luego al de la resistencia. Cortamos el sobrante. **¡Ya tenemos todas las soldaduras hechas!**

### Paso 8: ¡Placa lista!

[[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-mounting-22.jpg|width=500px]]

¡Ya tenemos la placa Lista para probar! Conectarla a la Icezum Alhambra. Seguir [las instrucciones para probarla](https://github.com/PCBPrints/Alhambra-button/wiki#probando-los-botones)

## El kit Alhambra-button

![](https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/alhambra-button-kit-01.png)

Para hacer talleres con la Alhambra board, se puede presentar en un **estuche** hecho con **cartulina**, que se abre como una **caja de cerillas**. En su interior está el esquema del circuito y todos los **componentes necesarios para su montaje**

### Montaje del Kit

#### Paso 1: Imprimir la plantilla en una hoja DIN-A4 y recortarla

[[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-kit-making-01.jpg|width=500px]]

Descargar la [plantilla del kit](https://github.com/PCBPrints/Alhambra-button/raw/master/kit/component-paper-packaging.pdf) e imprimirla bien en una hoja de papel **Din-A4** o en preferiblemente en **pegatina**

[[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-kit-making-02.jpg|width=500px]]

Recotarla usando unas tijeras

#### Paso 2: Pegar sobre una cartulina y recortar

[[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-kit-making-04.jpg|width=500px]]

Pegar la plantilla en una cartulina y recortarla

#### Paso 3: Plegar por las líneas

[[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-kit-making-06.jpg|width=500px]]

Colocar una regla sobre la primera línea

[[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-kit-making-07.jpg|width=500px]]

Hacer un pliegue. Colocar la regla sobre la siguiente línea 

[[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-kit-making-08.jpg|width=500px]]

y hacer otro pliegue

[[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-kit-making-09.jpg|width=500px]]

Rotar la plantilla 180 grados y colocar la regla

[[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-kit-making-10.jpg|width=500px]]

Hacemos el último pliegue

[[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-kit-making-11.jpg|width=500px]]

#### Paso 4: Hacer ranura con un cutter

Usamos un cutter para hacer una ranura donde se encunetra la línea de puntos de la plantilla

[[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-kit-making-12.jpg|width=500px]]

#### Paso 5: Meter los componentes y el PCBprint

Colocamos los componentes en sus posiciones y usamos celo para fijarlos

[[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-kit-making-13.jpg|width=500px]]

Luego colocamos el PCB impreso en 3D y lo pegamos también con celo

[[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-kit-making-14.jpg|width=500px]]

#### Paso 6: Cerrar

Por último cerramos el pack. ¡Ya tenemos nuestro kit listo!

[[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-kit-making-15.jpg|width=500px]]

## Descargas

| Fichero       | Descripción |
| ------------- |-------------|
| [Alhambra-button.fcstd](https://github.com/PCBPrints/Alhambra-button/raw/master/Printable-PCB/Alhambra-button.fcstd) | PCB. Fichero fuente en **FreeCAD**  |
| [Alhambra-button.stl](https://github.com/PCBPrints/Alhambra-button/raw/master/Printable-PCB/Alhambra-button.stl) | PCB. Fichero para imprimir. **STL** |
| [Alhambra-button.step](https://github.com/PCBPrints/Alhambra-button/raw/master/Printable-PCB/Alhambra-button.step) |  PCB. Fichero en **STEP** |
| [test1.ice](https://github.com/PCBPrints/Alhambra-button/raw/master/test/test1.ice) | Ejemplo de pruebas1 : Con el botón apretado se encienden los leds 0 a 3. Al soltarse se iluminan del 4 al 7 |
| [test2.ice](https://github.com/PCBPrints/Alhambra-button/raw/master/test/test2.ice) | Ejemplo de pruebas 2 |
| [component-paper-packaging.svg](https://github.com/PCBPrints/Alhambra-button/raw/master/kit/component-paper-packaging.svg) | Kit Alhambra Button. Plantilla. Fichero SVG |
| [component-paper-packaging.pdf](https://github.com/PCBPrints/Alhambra-button/raw/master/kit/component-paper-packaging.pdf) | Kit Alhambra Button. Plantilla. Fichero PDF |

## Fotos

| [Album de fotos en Google](https://goo.gl/photos/wBke4mkBRfTL5dat5)   |           |
|------------|----------|
| [[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-07.jpg]]     | [[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-08.jpg]] | 
| [[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-09.jpg]]     |  | 

## Autor
[Juan González Gómez](https://github.com/Obijuan) (Obijuan)
## Licencia

![](https://github.com/FPGAwars/alhambra-led/raw/master/wiki/attribution-share-alike-creative-commons-license.png)

Licensed under a  [Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/)

## Enlaces
* [Pieza en Youmagine](https://www.youmagine.com/designs/alhambra-buttom-pcbprint-board)
* [Freecad](http://www.freecadweb.org/)
* [PCB imprimible "hola mundo"](https://github.com/Obijuan/3D-parts/wiki/PCB-Led-hola-mundo)
* [PCBprint Alhambra-led](https://github.com/FPGAwars/alhambra-led/wiki)
* [Tarjeta Icezum Alhambra](https://github.com/FPGAwars/icezum/wiki)
* [Icestudio](https://github.com/FPGAwars/icestudio)
* [Scadboard](https://scadboard.wordpress.com/)

## Créditos
* Esta placa está basada en la Realizada por **Juan Carlos López**, y [publicada en la lista de CloneWars](https://groups.google.com/d/msg/asrob-uc3m-impresoras-3d/fdBApBcWGpc/wlHWMSMfBwAJ). ¡Muchas gracias!
* [Migueabellan](https://github.com/migueabellan) por sus comentarios de mejora de la documentación en   [esta issue](https://github.com/PCBPrints/Alhambra-button/issues/1). ¡Muchas gracias!

## Noticias
* **15/Enero/2016**: Documentada la Alhambra-button en la wiki


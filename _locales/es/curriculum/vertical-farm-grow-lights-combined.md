# Optimizar el crecimiento de las plantas con luces de cultivo LED

```package
fwd-climate-action=github:Forward-Education/pxt-climate-action#v2.1.1
```

```template
input.onButtonPressed(Button.A, function () {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 10)
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    fwdLights.ledRing1.setAllPixelsColor(0xff0000)
    basic.pause(5000)
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
})
input.onButtonPressed(Button.B, function () {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 60)
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    fwdLights.ledRing1.setAllPixelsColor(0x0000ff)
    basic.pause(5000)
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
})
input.onButtonPressed(Button.AB, function () {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 120)
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    fwdLights.ledRing1.setAllPixelsColor(0xffffff)
    basic.pause(5000)
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
})
fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)

// @collapsed
function lightPlant (location: number, colour: number) {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, location)
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    fwdLights.ledRing1.setAllPixelsColor(colour)
    basic.pause(5000)
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
}

input.onLogoEvent(TouchButtonEvent.Pressed, function () {
    lightPlant(10, 16711680)
})
```

## ¡Te damos la bienvenida! @showdialog

Una **granja vertical** cultiva plantas en filas apiladas, muchas veces en interiores. Cada fila recibe luz de **luces de cultivo LED**. Las distintas plantas necesitan diferentes colores y cantidades de luz.

Hoy vas a usar un **prototipo de granja vertical**. Un brazo con luces LED se mueve a cada fila y les da a esas plantas la luz que necesitan.

Construye tu granja vertical antes de empezar.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/gr9-verticalfarm-thumbnail-render.webp" alt="Prototipo de granja vertical" style="display: block; width: 60%; margin:auto;">

## Tres partes @showdialog

Este tutorial tiene tres partes:

1. **Usar:** Tu código está listo. Descubre cómo funciona la granja vertical y aprende qué son las **funciones**.
2. **Modificar:** Cambia el código y guarda los datos de tus plantas en **listas**.
3. **Crear:** Prueba tu propia idea.

Puedes detenerte después de cualquier parte. Tu trabajo queda guardado.

## Prepárate @showdialog

Enciende tu placa de conexiones (Breakout Board). Conecta tu micro:bit a tu computadora.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/pluganim.webp" style="display: block; width: 45%; margin:auto;">

## Empareja tu micro:bit @showdialog

Haz clic en los tres puntos junto al botón `|Descargar|`. Haz clic en **Conectar dispositivo**. Sigue los pasos para emparejar tu micro:bit.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/pairmicrobitGIF.webp" alt="Empareja tu micro:bit" style="display: block; width: 60%; margin:auto;">

## Descargar

Haz clic en `|Descargar|` para enviar el código a tu micro:bit.

## Parte 1: Usar @showdialog

El código de tu granja vertical está listo. ¡Veamos qué hace!

Haz clic en **¡Cuéntame más!** para obtener ayuda. Haz clic en el foco para obtener ayuda con el código.

## Usar: paso 1

Mira tu granja vertical. ¿Puedes nombrar todas sus partes?

~hint ¡Cuéntame más!
- **Bloques de construcción:** una placa base, dos marcos largos, un marco mediano, cuatro marcos pequeños, un círculo, tres conectores de cubo y tres conectores de esquina
- **Partes robóticas:** un micro:bit, una placa de conexiones, una batería, un servomotor de posición, un anillo de luces y un cable largo
hint~

## Usar: paso 2

¿Para qué sirve cada parte? ¿Cómo trabajan juntas las partes?

~hint ¡Cuéntame más!
- Los **bloques de construcción** forman las filas que sostienen las plantas, y el **brazo de luces** que las ilumina.
- El **micro:bit** guarda el código que hace funcionar la granja.
- La **placa de conexiones** envía las instrucciones del micro:bit al **anillo de luces** y al **servomotor**.
- El **servomotor** gira el brazo de luces para que llegue a cada fila.
hint~

## Usar: paso 3

Presiona **A**. Observa con atención y haz una lista de todo lo que pasa, en orden.

Espera a que el brazo termine antes de volver a presionar.

~hint ¡Cuéntame más!
1. El brazo de luces se mueve a la fila de **arriba**.
2. El micro:bit muestra un sol.
3. El anillo de luces se pone **rojo** durante 5 segundos.
4. El anillo de luces se apaga y el sol desaparece.
5. El brazo de luces regresa a donde empezó.

Este es el tratamiento de luz para las plantas de la fila de arriba.
hint~

## Usar: paso 4

Ahora presiona **B**. Luego presiona **A+B** al mismo tiempo. ¿Qué es igual? ¿Qué es diferente?

~hint ¡Cuéntame más!
- **B** mueve el brazo a la fila del **medio** y pone el anillo de luces en **azul**.
- **A+B** mueve el brazo a la fila de **abajo** y pone el anillo de luces en **blanco**.
- ¡Todo lo demás es igual! Solo cambian el **ángulo** del servomotor y el **color** de las luces.
hint~

## Usar: paso 5

Mira el código debajo de ``||input:al presionarse el botón A||``, ``||input:al presionarse el botón B||`` y ``||input:al presionarse el botón A+B||``.

Cada uno tiene los mismos 8 bloques. Solo dos números son diferentes. ¡Es mucho código repetido!

```blocks
input.onButtonPressed(Button.A, function () {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 10)
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    fwdLights.ledRing1.setAllPixelsColor(0xff0000)
    basic.pause(5000)
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
})
```

## Usar: paso 6

Una **función** es un bloque de código con nombre que hace una sola tarea. Puedes usarla una y otra vez.

Busca el bloque ``||functions:función lightPlant||`` en tu área de trabajo. Haz clic en la flecha para abrirlo.

~hint ¡Cuéntame más!
- Tiene los mismos 8 pasos que cada botón.
- Pero en lugar de números para el ángulo y el color, usa **location** (ubicación) y **colour** (color). Son marcadores de posición que pueden cambiar cada vez.
hint~

```blocks
function lightPlant (location: number, colour: number) {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, location)
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    fwdLights.ledRing1.setAllPixelsColor(colour)
    basic.pause(5000)
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
}
```

## Usar: paso 7

Para usar una función, tienes que **llamarla**.

Busca ``||input:al pulsar el logotipo||``. Tiene un bloque ``||functions:llamada lightPlant||``. Toca el **logotipo** en el frente del micro:bit.

¿Qué pasa? ¿Se parece a algo que ya hayas visto?

~hint ¡Cuéntame más!
- ¡Hace lo mismo que presionar **A**!
- **10** es la ubicación (el ángulo) y **16711680** es el color. El micro:bit guarda el rojo como el número 16711680.
hint~

```blocks
// @hide
function lightPlant (location: number, colour: number) {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, location)
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    fwdLights.ledRing1.setAllPixelsColor(colour)
    basic.pause(5000)
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
}
input.onLogoEvent(TouchButtonEvent.Pressed, function () {
    lightPlant(10, 16711680)
})
```

## Usar: paso 8

¡Usemos la función para ordenar el código!

Borra todos los bloques dentro de ``||input:al presionarse el botón A||``, ``||input:al presionarse el botón B||`` y ``||input:al presionarse el botón A+B||``. Pon un bloque ``||functions:llamada lightPlant||`` en cada uno, con estos números:

- **A:** 10 y 16711680 (rojo)
- **B:** 60 y 255 (azul)
- **A+B:** 120 y 16777215 (blanco)

Luego borra ``||input:al pulsar el logotipo||``.

~hint ¡Cuéntame más!
- Consejo: haz clic derecho en el bloque ``||functions:llamada lightPlant||`` y haz clic en **Duplicar** para copiarlo.
- ``||functions:llamada lightPlant||`` también está en el cajón de ``||functions:Funciones||``.
hint~

```blocks
// @hide
function lightPlant (location: number, colour: number) {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, location)
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    fwdLights.ledRing1.setAllPixelsColor(colour)
    basic.pause(5000)
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
}
input.onButtonPressed(Button.A, function () {
    lightPlant(10, 16711680)
})
input.onButtonPressed(Button.B, function () {
    lightPlant(60, 255)
})
input.onButtonPressed(Button.AB, function () {
    lightPlant(120, 16777215)
})
```

## Usar: paso 9

Descarga tu código. Presiona **A**, **B** y **A+B**.

¿Tu granja funciona igual que antes?

~hint ¡Cuéntame más!
- ¡Debería funcionar exactamente igual!
- Pero ahora cada botón usa **1** bloque en lugar de **8**. El código es más corto y más fácil de leer.
hint~

## Punto de control: ¡Lo lograste! @showdialog

¡Usaste una función para que tu código sea más corto y más fácil de leer!

**Piensa:** ¿Por qué crees que los programadores usan funciones en lugar de escribir el mismo código una y otra vez?

Puedes detenerte aquí. O haz clic en **Siguiente** para pasar a la **Parte 2: Modificar**.

## Parte 2: Modificar @showdialog

Ahora vas a cambiar el código para aprender cómo funciona.

Después de cada cambio, haz clic en `|Descargar|` y prueba tu granja.

## Modificar: paso 1

Cambia el **primer** número del bloque ``||functions:llamada lightPlant||`` debajo de **A** por un número entre 10 y 60. Descarga y presiona **A**.

¿Qué cambió?

~hint ¡Cuéntame más!
- El brazo de luces se mueve a otro lugar.
- El primer número es el **ángulo** del servomotor. Controla a qué fila llega el brazo.
hint~

```blocks
// @hide
function lightPlant (location: number, colour: number) {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, location)
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    fwdLights.ledRing1.setAllPixelsColor(colour)
    basic.pause(5000)
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
}
input.onButtonPressed(Button.A, function () {
    // @highlight
    lightPlant(30, 16711680)
})
```

## Modificar: paso 2

Ahora cambia el **segundo** número debajo de **A**. Descarga y presiona **A**.

¿Qué cambió?

~hint ¡Cuéntame más!
- ¡El anillo de luces tiene un color nuevo!
- El segundo número es el **color**. Prueba **65280** para verde o **16776960** para amarillo.
- Consejo: puedes escribir un código de color hexadecimal como **0x00ffff** (cian) y MakeCode lo convierte en un número.
hint~

```blocks
// @hide
function lightPlant (location: number, colour: number) {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, location)
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    fwdLights.ledRing1.setAllPixelsColor(colour)
    basic.pause(5000)
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
}
input.onButtonPressed(Button.A, function () {
    // @highlight
    lightPlant(30, 65280)
})
```

## Modificar: paso 3

Regresa los dos números debajo de **A** a **10** y **16711680**.

```blocks
// @hide
function lightPlant (location: number, colour: number) {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, location)
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    fwdLights.ledRing1.setAllPixelsColor(colour)
    basic.pause(5000)
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
}
input.onButtonPressed(Button.A, function () {
    // @highlight
    lightPlant(10, 16711680)
})
```

## Modificar: paso 4

En la función, **location** y **colour** se llaman **parámetros**. Son marcadores de posición.

Los números de cada bloque ``||functions:llamada lightPlant||`` se llaman **argumentos**. Cuando la función se ejecuta, cambia cada parámetro por su argumento.

~hint ¡Cuéntame más!
- Cuando presionas **A**, location se vuelve **10** y colour se vuelve **16711680**.
- Cuando presionas **B**, location se vuelve **60** y colour se vuelve **255**.
hint~

```blocks
// @highlight
function lightPlant (location: number, colour: number) {
    // @highlight
    fwdMotors.setAngleAndWait(fwdBase.rightServo, location)
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    // @highlight
    fwdLights.ledRing1.setAllPixelsColor(colour)
    basic.pause(5000)
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
}
input.onButtonPressed(Button.A, function () {
    // @highlight
    lightPlant(10, 16711680)
})
```

## Modificar: paso 5

Una granja vertical real podría tener muchas filas, cada una con sus propias plantas. Necesitamos una forma ordenada de guardar todos esos datos.

Una **lista** guarda muchos valores en orden. Hagamos dos listas: una para la **ubicación** de cada fila y otra para el **color** de cada fila.

## Modificar: paso 6

Abre ``||arrays:Arreglos||``. Arrastra ``||arrays:fijar lista a||`` dentro de ``||basic:al iniciar||``. Haz clic en **lista**, elige **Nueva variable...** y ponle el nombre **locations**.

Pon los números de ubicación en la lista, en orden: **10**, **60**, **120**.

~hint ¡Cuéntame más!
- Haz clic en **+** en el bloque para agregar más espacios.
- ¡El orden importa! Primero la fila de arriba, luego la del medio y luego la de abajo.
- Dejamos los nombres de las variables en inglés, como en el resto del código.
hint~

```blocks
fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
// @highlight
let locations = [10, 60, 120]
```

## Modificar: paso 7

Hazlo otra vez para crear una lista llamada **colours**. Pon los números de color en el mismo orden: **16711680**, **255**, **16777215**.

```blocks
fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
let locations = [10, 60, 120]
// @highlight
let colours = [16711680, 255, 16777215]
```

## Modificar: paso 8

Cada elemento de una lista tiene un número llamado su **índice**. El primer elemento está en el índice **0**, el segundo en el índice **1**, y así sucesivamente.

~hint ¡Cuéntame más!
- Los datos de la fila de arriba siempre están en el índice **0**.
- Los datos de la fila del medio siempre están en el índice **1**.
- Los datos de la fila de abajo siempre están en el índice **2**.
hint~

## Modificar: paso 9

Ahora la función solo necesita saber **qué fila**. Cambiémosla para que use un solo parámetro llamado **index** (índice).

Haz clic derecho en el bloque ``||functions:función lightPlant||`` y haz clic en **Editar función**. Borra el parámetro **colour**. Cambia el nombre de **location** a **index**. Haz clic en **Listo**.

~hint ¡Cuéntame más!
- Para borrar un parámetro, haz clic en él y luego haz clic en el bote de basura.
- Puede que algunos bloques se vean rotos ahora. ¡Los vamos a arreglar en el siguiente paso!
hint~

## Modificar: paso 10

Haz que la función tome sus datos de las listas.

Abre ``||arrays:Arreglos||`` y arrastra dos bloques ``||arrays:lista obtener el valor en 0||``.

- Pon uno en ``||fwdMotors:establecer rightServo a||``. Elige **locations**.
- Pon uno en ``||fwdLights:establecer todos los píxeles de ledRing1 a||``. Elige **colours**.
- Arrastra **index** del bloque de la función a los dos.

```blocks
let locations = [10, 60, 120]
let colours = [16711680, 255, 16777215]
function lightPlant (index: number) {
    // @highlight
    fwdMotors.setAngleAndWait(fwdBase.rightServo, locations[index])
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    // @highlight
    fwdLights.ledRing1.setAllPixelsColor(colours[index])
    basic.pause(5000)
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
}
```

## Modificar: paso 11

Por último, arregla los bloques ``||functions:llamada lightPlant||``. Ahora cada uno necesita **un solo** número: el índice de la fila.

¿Qué deberían usar **A**, **B** y **A+B**? Pruébalo y luego revisa el foco.

~hint ¡Cuéntame más!
- **A** ilumina la fila de arriba, así que usa el índice **0**.
- **B** ilumina la fila del medio: índice **1**.
- **A+B** ilumina la fila de abajo: índice **2**.
hint~

```blocks
let locations = [10, 60, 120]
let colours = [16711680, 255, 16777215]
// @hide
function lightPlant (index: number) {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, locations[index])
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    fwdLights.ledRing1.setAllPixelsColor(colours[index])
    basic.pause(5000)
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
}
input.onButtonPressed(Button.A, function () {
    // @highlight
    lightPlant(0)
})
input.onButtonPressed(Button.B, function () {
    // @highlight
    lightPlant(1)
})
input.onButtonPressed(Button.AB, function () {
    // @highlight
    lightPlant(2)
})
```

## Modificar: paso 12

Descarga y prueba. Presiona **A**, **B** y **A+B**.

¿Tu granja sigue funcionando igual?

~hint ¡Cuéntame más!
- ¡Debería funcionar igual que antes!
- La diferencia es que ahora todos los datos de las plantas están guardados en listas. Para cambiar la luz de una fila, solo cambias la lista.
hint~

## ¡Hora del reto! @showdialog

**Reto:** Las plantas necesitan diferentes **cantidades** de luz. Ahora mismo, cada fila recibe 5 segundos.

Dale a cada fila su propio tiempo:

- **Fila de arriba:** 5 segundos
- **Fila del medio:** 10 segundos
- **Fila de abajo:** 7 segundos

## Reto: paso 1

Crea una lista nueva llamada **durations** en ``||basic:al iniciar||``.

~hint ¡Cuéntame más!
- El bloque ``||basic:pausa||`` usa **milisegundos** (ms). 1 segundo son 1000 ms.
- Entonces 5 segundos son 5000 ms.
hint~

```blocks
fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
let locations = [10, 60, 120]
let colours = [16711680, 255, 16777215]
// @highlight
let durations = [5000, 10000, 7000]
```

## Reto: paso 2

Cambia la función para que las luces se queden encendidas el tiempo correcto. Luego descarga y prueba.

~hint ¡Cuéntame más!
- Pon un bloque ``||arrays:lista obtener el valor en||`` en el **primer** bloque ``||basic:pausa||`` de la función. Elige **durations** y agrega **index**.
- Esa pausa viene justo después de que se encienden las luces, así que controla cuánto tiempo se quedan encendidas.
hint~

```blocks
let locations = [10, 60, 120]
let colours = [16711680, 255, 16777215]
let durations = [5000, 10000, 7000]
function lightPlant (index: number) {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, locations[index])
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    fwdLights.ledRing1.setAllPixelsColor(colours[index])
    // @highlight
    basic.pause(durations[index])
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
}
```

## Punto de control: ¡Excelente trabajo! @showdialog

¡Ahora tu granja vertical le da a cada fila su propio color y tiempo de luz!

**Piensa:** Las granjas verticales pueden cultivar alimentos en interiores, todo el año. ¿Cómo podría eso ayudar a las comunidades?

Puedes detenerte aquí. O haz clic en **Siguiente** para pasar a la **Parte 3: Crear**.

## Parte 3: Crear @showdialog

¡Ahora te toca a ti!

**Reto:** ¿Cómo podría tu granja vertical cuidar todavía mejor sus plantas? Agrega tu propia idea al código.

Esta vez no hay pasos. Prueba tu idea, ponla a prueba y cámbiala. Haz clic en el foco si necesitas ideas.

## Crear

Agrega tu propia idea a la granja vertical. Descárgala y pruébala.

~hint ¿Necesitas ideas?
- Algunas plantas necesitan una luz más brillante. Haz una lista de **brillo** y usa ``||fwdLights:establecer brillo de ledRing1 a||`` en la función.
- Agrega una cuarta fila a tus listas, y una nueva forma de llamarla, como tocar el logotipo.
- Muestra un ícono diferente en el micro:bit para cada fila.
- Ilumina las tres filas, una después de otra, con un solo botón.
hint~

## Reflexión @showdialog

Piensa en tu proyecto:

- ¿Cuál fue un reto? ¿Cómo lo resolviste?
- ¿Qué te gustaría aprender más a fondo?

## ¡Terminaste! @showdialog

¡Excelente trabajo! Ya terminaste el tutorial.

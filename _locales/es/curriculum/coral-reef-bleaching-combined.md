# Modelo de blanqueamiento de corales

```package
fwd-climate-action=github:Forward-Education/pxt-climate-action#v2.1.1
```

```template
// Gira la perilla a la izquierda para enfriar el océano 1 grado
fwdButtons.dial1.onRotated(fwdEnums.ClockwiseCounterclockwise.Counterclockwise, function () {
    temperature += -1
})
// Gira la perilla a la derecha para calentar el océano 1 grado
fwdButtons.dial1.onRotated(fwdEnums.ClockwiseCounterclockwise.Clockwise, function () {
    temperature += 1
})
// El océano empieza a 28 °C
let temperature = 28
// Mostrar siempre la temperatura en el micro:bit
basic.forever(function () {
    basic.showNumber(temperature)
})
// Revisar la temperatura y elegir el color del coral
basic.forever(function () {
    if (temperature > 30) {
        fwdLights.ledRing1.setAllPixelsColor(0xffffff)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0xff0080)
    }
    basic.pause(100)
})
```

## ¡Te damos la bienvenida! @showdialog

Los arrecifes de coral son el hogar de aproximadamente la cuarta parte de todos los animales del océano. Cuando el océano se calienta demasiado, el coral puede perder su color y ponerse blanco. A esto se le llama **blanqueamiento de corales**.

Hoy vas a usar un **modelo de arrecife de coral** para ver cómo la temperatura del océano afecta al coral.

Construye tu modelo de arrecife de coral antes de empezar.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/es-coralreef-render.webp" alt="Modelo de arrecife de coral" style="display: block; width: 60%; margin:auto;">

## Tres partes @showdialog

Este tutorial tiene tres partes:

1. **Usar:** Tu código está listo. Descubre cómo funciona tu modelo de arrecife de coral.
2. **Modificar:** Cambia el código para ver qué hace cada parte.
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

El código de tu arrecife de coral está listo. ¡Veamos qué hace!

Haz clic en **¡Cuéntame más!** para obtener ayuda.

## Usar: paso 1

Mira tu modelo de arrecife de coral. ¿Puedes nombrar las partes que usaste para construirlo?

~hint ¡Cuéntame más!
- **Bloques de construcción:** una placa base, un círculo, cuatro conectores de cubo y dos marcos blancos medianos
- **Material de manualidades:** papel de china
- **Partes robóticas:** una placa de conexiones, un micro:bit, una perilla y un anillo de luces
hint~

## Usar: paso 2

¿Qué crees que representa cada parte de tu modelo?

~hint ¡Cuéntame más!
- El **anillo de luces** representa el coral. Su color muestra si el coral está sano o blanqueado.
- El **papel de china** hace que el anillo de luces se parezca a los tentáculos del coral.
- La **perilla** controla la temperatura del océano.
hint~

## Usar: paso 3

Gira despacio la perilla **una muesca a la derecha**. ¿Qué notas?

~hint ¡Cuéntame más!
- El número en el micro:bit sube 1.
- Este número es la **temperatura del océano** en °C. Empieza en 28 °C.
hint~

```blocks
let temperature = 28
fwdButtons.dial1.onRotated(fwdEnums.ClockwiseCounterclockwise.Clockwise, function () {
    temperature += 1
})
basic.forever(function () {
    basic.showNumber(temperature)
})
```

## Usar: paso 4

Ahora gira la perilla **una muesca a la izquierda**. ¿Qué pasa?

El código guarda la temperatura en una **variable** llamada **temperature**.

~hint ¡Cuéntame más!
- La temperatura baja 1.
- Una **variable** es como una caja que guarda información. Girar la perilla cambia lo que hay en la caja.
- El micro:bit revisa la caja una y otra vez y muestra el número en su pantalla.
- El nombre de la variable está en inglés, como el resto del código.
hint~

```blocks
let temperature = 28
fwdButtons.dial1.onRotated(fwdEnums.ClockwiseCounterclockwise.Counterclockwise, function () {
    temperature += -1
})
```

## Usar: paso 5

Sigue girando la perilla a la derecha hasta que la temperatura esté **por encima de 30 °C**.

¿Qué le pasa al coral?

~hint ¡Cuéntame más!
- El anillo de luces se pone **blanco**. ¡El coral se blanqueó!
- El coral real también se pone blanco cuando el océano se calienta demasiado.
hint~

## Usar: paso 6

El coral cambia de color por una **condición**. Una condición es una regla: **si** algo es verdadero, haz esto. **Si no**, haz aquello.

¿Puedes encontrar la condición en tu código?

~hint ¡Cuéntame más!
- **Si** la temperatura está por encima de 30 °C, el coral se blanquea (blanco).
- **Si no** (30 °C o menos), el coral sigue sano (rosa).
hint~

```blocks
let temperature = 28
basic.forever(function () {
    if (temperature > 30) {
        fwdLights.ledRing1.setAllPixelsColor(0xffffff)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0xff0080)
    }
    basic.pause(100)
})
```

## Usar: paso 7

¿En qué se parece tu modelo a un arrecife de coral real? ¿En qué es **diferente**?

~hint ¡Cuéntame más!
En qué se parece:
- El agua más caliente hace que el coral se blanquee.
- El coral empieza con color y se pone blanco, igual que el anillo de luces.

En qué es diferente:
- En nuestro modelo, el coral se blanquea de golpe. El coral real se blanquea poco a poco.
- El coral real también se puede blanquear por la contaminación o por demasiada luz del sol.
- Nuestro modelo no muestra los peces y los demás animales que dependen del arrecife.
hint~

## Punto de control: ¡Lo lograste! @showdialog

¡Tu modelo de arrecife de coral funciona!

**Piensa:** No podemos girar una perilla para enfriar el océano. ¿Qué podrían hacer las personas para ayudar a proteger los arrecifes de coral?

Puedes detenerte aquí. O haz clic en **Siguiente** para pasar a la **Parte 2: Modificar**.

## Parte 2: Modificar @showdialog

Ahora vas a cambiar el código para aprender cómo funciona.

Después de cada cambio, haz clic en `|Descargar|` y prueba tu modelo.

## Modificar: paso 1

Algunos corales aguantan agua más caliente que otros.

Cambia el **30** de la condición por **32**. Descarga tu código y gira la perilla.

¿El coral se blanquea antes o después?

~hint ¡Cuéntame más!
- Ahora el coral se blanquea **después**, cuando la temperatura está por encima de 32 °C.
- Cambiar este número cambia **cuándo** la condición es verdadera.
hint~

```blocks
let temperature = 28
basic.forever(function () {
    // @highlight
    if (temperature > 32) {
        fwdLights.ledRing1.setAllPixelsColor(0xffffff)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0xff0080)
    }
    basic.pause(100)
})
```

## Modificar: paso 2

Regresa el número a **30**. Vamos a usar 30 °C en el resto del tutorial.

```blocks
let temperature = 28
basic.forever(function () {
    // @highlight
    if (temperature > 30) {
        fwdLights.ledRing1.setAllPixelsColor(0xffffff)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0xff0080)
    }
    basic.pause(100)
})
```

## Modificar: paso 3

¡Los corales pueden ser de muchos colores! El rosa de la parte **si no** de la condición es tu coral **sano**.

Haz clic en el color rosa y prueba otro. Descarga y prueba. Luego vuelve a ponerlo en **rosa**.

~hint ¡Cuéntame más!
- No elijas el blanco. ¡El blanco significa blanqueado!
- Vamos a usar el rosa para el coral sano en el resto del tutorial.
hint~

```blocks
let temperature = 28
basic.forever(function () {
    if (temperature > 30) {
        fwdLights.ledRing1.setAllPixelsColor(0xffffff)
    } else {
        // @highlight
        fwdLights.ledRing1.setAllPixelsColor(0xff0080)
    }
    basic.pause(100)
})
```

## ¡Hora del reto! @showdialog

**Reto:** El coral real se blanquea **poco a poco**, no de golpe. ¡Hagamos el modelo más realista!

Queremos:

- **2** luces blancas a **29 °C**
- **4** luces blancas a **30 °C**
- **las 8** luces blancas **por encima de 30 °C**

## Reto: paso 1

Haz clic en el **+** en la parte de abajo del bloque ``||logic:si entonces si no||``. Esto agrega una sección **si no, si**.

Luego haz que la nueva condición diga **temperature = 30**.

~hint ¡Cuéntame más!
- Haz clic derecho en **temperature > 30** y haz clic en **Duplicar**. Arrastra la copia al **si no, si**.
- Haz clic en **>** y cámbialo por **=**.
hint~

```blocks
let temperature = 28
basic.forever(function () {
    if (temperature > 30) {
        fwdLights.ledRing1.setAllPixelsColor(0xffffff)
    } else if (temperature == 30) {

    } else {
        fwdLights.ledRing1.setAllPixelsColor(0xff0080)
    }
    basic.pause(100)
})
```

## Reto: paso 2

Primero, pon todo el coral sano. Abre ``||fwdLights:Luces||``. Arrastra ``||fwdLights:establecer todos los píxeles de ledRing1 a||`` al **si no, si**. Ponlo en **rosa**, tu color de coral sano.

```blocks
let temperature = 28
basic.forever(function () {
    if (temperature > 30) {
        fwdLights.ledRing1.setAllPixelsColor(0xffffff)
    } else if (temperature == 30) {
        // @highlight
        fwdLights.ledRing1.setAllPixelsColor(0xff0080)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0xff0080)
    }
    basic.pause(100)
})
```

## Reto: paso 3

Ahora blanquea **4** luces. Arrastra cuatro bloques ``||fwdLights:establecer píxel de ledRing1||`` debajo. Ponlos en los píxeles **1**, **3**, **5** y **7**, todos en **blanco**.

~hint ¡Cuéntame más!
- ``||fwdLights:establecer píxel de ledRing1||`` cambia **una** luz. Las luces están numeradas del 1 al 8 alrededor del anillo.
- ``||fwdLights:establecer todos los píxeles de ledRing1 a||`` las cambia **todas** al mismo tiempo.
- Así que primero ponemos las 8 sanas y luego ponemos 4 en blanco.
hint~

```blocks
let temperature = 28
basic.forever(function () {
    if (temperature > 30) {
        fwdLights.ledRing1.setAllPixelsColor(0xffffff)
    } else if (temperature == 30) {
        fwdLights.ledRing1.setAllPixelsColor(0xff0080)
        // @highlight
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel1, 0xffffff)
        // @highlight
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel3, 0xffffff)
        // @highlight
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel5, 0xffffff)
        // @highlight
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel7, 0xffffff)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0xff0080)
    }
    basic.pause(100)
})
```

## Reto: paso 4

Descarga tu código. Gira la perilla hasta **30 °C**.

¿La mitad de tus luces están blancas?

## Reto: paso 5

Ahora agrega otro **si no, si** para que **2** luces se pongan blancas a **29 °C**.

Primero inténtalo por tu cuenta. Luego revisa el foco.

~hint ¡Cuéntame más!
- Haz clic otra vez en **+** para agregar otro **si no, si**.
- Usa los mismos pasos que antes, pero con **29** y solo **dos** píxeles blancos.
hint~

```blocks
let temperature = 28
basic.forever(function () {
    if (temperature > 30) {
        fwdLights.ledRing1.setAllPixelsColor(0xffffff)
    } else if (temperature == 30) {
        fwdLights.ledRing1.setAllPixelsColor(0xff0080)
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel1, 0xffffff)
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel3, 0xffffff)
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel5, 0xffffff)
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel7, 0xffffff)
    } else if (temperature == 29) {
        fwdLights.ledRing1.setAllPixelsColor(0xff0080)
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel1, 0xffffff)
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel5, 0xffffff)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0xff0080)
    }
    basic.pause(100)
})
```

## Reto: paso 6

Descarga tu código. Gira despacio la perilla de **28 °C** a **31 °C** y luego regrésala.

¿Tu coral se blanquea poco a poco?

~hint ¡Cuéntame más!
- 28 °C: todo sano
- 29 °C: 2 blancas
- 30 °C: 4 blancas
- 31 °C: todas blancas
- Al regresar la perilla, el coral vuelve a estar sano.
hint~

## Punto de control: ¡Excelente trabajo! @showdialog

¡Ahora tu coral se blanquea poco a poco, igual que el coral real!

**Piensa:** ¿Por qué es importante que los científicos detecten el blanqueamiento de corales a tiempo?

Puedes detenerte aquí. O haz clic en **Siguiente** para pasar a la **Parte 3: Crear**.

## Parte 3: Crear @showdialog

¡Ahora te toca a ti!

**Reto:** ¿De qué otra forma podría tu modelo mostrar lo que le pasa a un arrecife de coral? Agrega tu propia idea al código.

Esta vez no hay pasos. Prueba tu idea, ponla a prueba y cámbiala. Haz clic en el foco si necesitas ideas.

## Crear

Agrega tu propia idea al modelo de arrecife de coral. Descárgala y pruébala.

~hint ¿Necesitas ideas?
- Agrega otra etapa, como 6 luces blancas a 31 °C. También vas a tener que cambiar **temperature > 30**.
- Muestra una cara triste en el micro:bit cuando el coral esté completamente blanqueado.
- Presiona el botón A para **reducir la contaminación** y enfriar el océano 2 °C.
- Haz que el coral blanqueado vuelva a estar sano poco a poco cuando el agua se enfríe.
hint~

## Reflexión @showdialog

Piensa en tu proyecto:

- ¿Cuál fue un reto? ¿Cómo lo resolviste?
- ¿Qué te gustaría aprender más a fondo?

## ¡Terminaste! @showdialog

¡Excelente trabajo, científico! Ya terminaste el tutorial.

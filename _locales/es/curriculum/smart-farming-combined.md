# Agricultura inteligente basada en datos

```package
fwd-climate-action=github:Forward-Education/pxt-climate-action#v2.1.1
```

```template
let pumpStart = 0
let pumpStop = 0
input.onButtonPressed(Button.A, function () {
    pumpStart = input.runningTime()
    while (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
        fwdMotors.pump.timedRun(500)
        basic.pause(1000)
    }
    pumpStop = input.runningTime()
})
input.onButtonPressed(Button.B, function () {
    basic.showLeds(`
        # # # # #
        # . # . #
        # . # # #
        # . . . #
        # # # # #
        `)
    basic.clearScreen()
    basic.showNumber(Math.round((pumpStop - pumpStart) / 1000))
    basic.pause(2000)
    basic.clearScreen()
})
```

## ¡Te damos la bienvenida! @showdialog

Quienes se dedican a la agricultura tienen que darles a las plantas la cantidad justa de agua. Muy poca, y las plantas se secan. Demasiada, y se desperdicia agua. Una **granja inteligente** usa sensores para regar las plantas solo cuando lo necesitan.

Hoy vas a usar un **sistema de agricultura inteligente** con un sensor de humedad y una bomba de agua.

Construye tu granja inteligente antes de empezar.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/gr8-smartfarm-projectrender.webp" alt="Proyecto de granja inteligente" style="display: block; width: 60%; margin:auto;">

## Tres partes @showdialog

Este tutorial tiene tres partes:

1. **Usar:** Tu código está listo. Descubre cómo funciona tu granja inteligente.
2. **Modificar:** Cambia el código para que la granja riegue las plantas por sí sola.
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

El código de tu granja inteligente está listo. ¡Veamos qué hace!

Haz clic en **¡Cuéntame más!** para obtener ayuda. Haz clic en el foco para obtener ayuda con el código.

## Usar: paso 1

Observa tu granja inteligente. ¿Puedes nombrar todas sus partes?

~hint ¡Cuéntame más!
- **Bloques de construcción:** una base, tres marcos largos blancos, dos conectores cúbicos y dos conectores de esquina
- **Partes robóticas:** un micro:bit, una placa de conexiones, una batería, una bomba de agua con manguera, un sensor de humedad, un anillo de luces y dos cables largos
hint~

## Usar: paso 2

¿Qué hace cada parte? ¿Cómo trabajan juntas las partes?

~hint ¡Cuéntame más!
- Los **bloques de construcción** son el esqueleto. Sostienen todo.
- El **micro:bit** es el cerebro. Guarda el código que le dice a la granja qué hacer.
- La **placa de conexiones** envía las instrucciones del micro:bit a la **bomba**, al **sensor de humedad** y al **anillo de luces**.
- El **sensor de humedad** mide qué tan húmeda está la tierra, de 0 % a 100 %.
- La **bomba** lleva el agua a la planta.
hint~

## Usar: paso 3

Lee el código dentro de ``||input:al presionarse el botón A||``.

¿Cuándo crees que la bomba se va a **encender**? ¿Cuándo se va a **apagar**?

```blocks
let pumpStart = 0
let pumpStop = 0
input.onButtonPressed(Button.A, function () {
    pumpStart = input.runningTime()
    // @highlight
    while (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
        fwdMotors.pump.timedRun(500)
        basic.pause(1000)
    }
    pumpStop = input.runningTime()
})
```

## Seguridad con el agua @showdialog

**¡Importante!** El agua y la electrónica no se llevan bien. Antes de usar agua:

- Mantén los vasos con agua **lejos de tu computadora**.
- Mantén el agua lejos del **micro:bit**, la **placa de conexiones**, la **batería** y los **cables**. Solo la punta del sensor de humedad, la manguera y una bomba negra deben tocar el agua.
- Pon los vasos sobre una bandeja o una toalla de papel para atrapar lo que se derrame.
- Si se derrama agua, desconecta el micro:bit de la computadora, apaga la placa de conexiones y avísale a tu docente.

## Usar: paso 4

¡Vamos a probarla! Prepárate:

- Llena un vaso con agua.
- **Bomba negra:** pon la bomba dentro del vaso con agua.
- **Bomba blanca:** **no** pongas la bomba en el agua. Déjala fuera del vaso.
- Pon el **sensor de humedad** en un vaso **vacío**.
- Pon la punta de la manguera en el vaso del sensor de humedad.

Presiona **A** y observa. ¿Acertaste en tus predicciones?

~hint ¡Cuéntame más!
- La bomba se enciende y llena de agua el vaso del sensor.
- Sigue funcionando **mientras** la humedad esté por debajo de 20 %. Un bucle ``||loops:mientras||`` repite su código mientras algo sea verdadero.
- Cuando la humedad llega a 20 %, el bucle termina y la bomba se detiene.
hint~

```blocks
let pumpStart = 0
let pumpStop = 0
input.onButtonPressed(Button.A, function () {
    pumpStart = input.runningTime()
    while (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
        // @highlight
        fwdMotors.pump.timedRun(500)
        basic.pause(1000)
    }
    pumpStop = input.runningTime()
})
```

## Usar: paso 5

Cuando la bomba se detenga, presiona **B**. ¿Qué ves?

¿Qué crees que significa el número?

~hint ¡Cuéntame más!
- Primero ves un reloj. Luego ves un número.
- El número es **cuánto tiempo funcionó la bomba**, en segundos.
hint~

```blocks
let pumpStart = 0
let pumpStop = 0
input.onButtonPressed(Button.B, function () {
    basic.showLeds(`
        # # # # #
        # . # . #
        # . # # #
        # . . . #
        # # # # #
        `)
    basic.clearScreen()
    // @highlight
    basic.showNumber(Math.round((pumpStop - pumpStart) / 1000))
    basic.pause(2000)
    basic.clearScreen()
})
```

## Usar: paso 6

¿Cómo sabe el micro:bit cuánto tiempo funcionó la bomba? Encuentra los bloques que lo calculan.

~hint ¡Cuéntame más!
- El micro:bit siempre sabe cuánto tiempo lleva encendido. Esto es ``||input:tiempo de ejecución (ms)||``.
- Cuando se presiona A, guarda el tiempo de ejecución en una **variable** llamada **pumpStart**.
- Cuando la bomba se detiene, guarda el tiempo de ejecución en **pumpStop**.
- Cuando se presiona B, calcula **pumpStop menos pumpStart** y luego divide entre 1000 para convertir los milisegundos en segundos.
hint~

```blocks
let pumpStart = 0
let pumpStop = 0
input.onButtonPressed(Button.A, function () {
    // @highlight
    pumpStart = input.runningTime()
    while (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
        fwdMotors.pump.timedRun(500)
        basic.pause(1000)
    }
    // @highlight
    pumpStop = input.runningTime()
})
input.onButtonPressed(Button.B, function () {
    basic.showLeds(`
        # # # # #
        # . # . #
        # . # # #
        # . . . #
        # # # # #
        `)
    basic.clearScreen()
    // @highlight
    basic.showNumber(Math.round((pumpStop - pumpStart) / 1000))
    basic.pause(2000)
    basic.clearScreen()
})
```

## Usar: paso 7

¿Por qué importa el **orden** de estos bloques? ¿Qué pasaría si ``||variables:establecer pumpStop||`` estuviera **antes** del bucle ``||loops:mientras||``?

~hint ¡Cuéntame más!
- pumpStop se guardaría antes de que la bomba empezara.
- pumpStart y pumpStop serían casi iguales, así que B mostraría **0**.
- Como en el orden de las operaciones en matemáticas, cambiar el orden del código cambia la respuesta.
hint~

## Punto de control: ¡Lo lograste! @showdialog

¡Tu granja inteligente riega la planta y mide el tiempo de la bomba!

**Piensa:** ¿Por qué querría alguien que trabaja en el campo saber cuánto tiempo funcionó la bomba?

Puedes detenerte aquí. O haz clic en **Siguiente** para pasar a la **Parte 2: Modificar**.

## Parte 2: Modificar @showdialog

Ahora vas a cambiar el código para aprender cómo funciona.

Después de cada cambio, haz clic en `|Descargar|` y prueba tu granja.

## Modificar: paso 1

Algunas plantas necesitan tierra más húmeda. Cambia **20** en el bucle ``||loops:mientras||`` por **40**.

Vacía el vaso del sensor, luego descarga y presiona **A**. ¿Qué cambia? Presiona **B** también.

~hint ¡Cuéntame más!
- La bomba funciona **más tiempo**, hasta que la humedad llega a 40 %.
- B muestra un número más grande.
hint~

```blocks
let pumpStart = 0
let pumpStop = 0
input.onButtonPressed(Button.A, function () {
    pumpStart = input.runningTime()
    // @highlight
    while (fwdSensors.moisture1.isPastThreshold(40, fwdEnums.OverUnder.Under)) {
        fwdMotors.pump.timedRun(500)
        basic.pause(1000)
    }
    pumpStop = input.runningTime()
})
```

## Modificar: paso 2

Vuelve a poner el número en **20**.

Ahora saca el sensor de humedad **del** agua y sostenlo en el aire. ¿Qué pasa?

~hint ¡Cuéntame más!
- ¡No pasa nada! El sensor solo revisa la humedad cuando presionas **A**.
- Una persona que trabaja en el campo no puede quedarse junto a la granja presionando un botón todo el día.
hint~

```blocks
let pumpStart = 0
let pumpStop = 0
// @highlight
input.onButtonPressed(Button.A, function () {
    pumpStart = input.runningTime()
    // @highlight
    while (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
        fwdMotors.pump.timedRun(500)
        basic.pause(1000)
    }
    pumpStop = input.runningTime()
})
```

## Modificar: paso 3

Hagamos que la granja revise la humedad **por sí sola**.

Abre ``||loops:Bucles||``. Arrastra un bloque ``||loops:cada 500 ms||``. Mueve todo el código de ``||input:al presionarse el botón A||`` dentro de él. Cambia **500** por **10000**. Luego borra el bloque ``||input:al presionarse el botón A||`` vacío.

Descarga y luego saca el sensor del agua. Espera hasta 10 segundos. ¿Qué pasa?

~hint ¡Cuéntame más!
- 10000 ms son **10 segundos**. Ahora la granja revisa la humedad cada 10 segundos.
- ¡Cuando el sensor está seco, la bomba se enciende sola!
- 10 segundos está bien para hacer pruebas. Una granja real podría revisar cada pocos minutos, o cada hora.
hint~

```blocks
let pumpStart = 0
let pumpStop = 0
// @highlight
loops.everyInterval(10000, function () {
    pumpStart = input.runningTime()
    while (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
        fwdMotors.pump.timedRun(500)
        basic.pause(1000)
    }
    pumpStop = input.runningTime()
})
```

## Modificar: paso 4

Vuelve a poner el sensor en el agua. Espera 10 segundos y luego presiona **B**.

¿Qué número ves? ¿Es correcto?

~hint ¡Cuéntame más!
- ¡B muestra **0**, aunque la bomba sí funcionó antes!
- Cada 10 segundos, el código guarda pumpStart y pumpStop, aunque la tierra ya esté húmeda.
- Entonces pumpStart y pumpStop son casi iguales, y se pierde el tiempo.
hint~

## Modificar: paso 5

Vamos a arreglar este error. Solo queremos medir el tiempo de la bomba cuando la tierra está **seca**.

Abre ``||logic:Lógica||``. Arrastra un bloque ``||logic:si entonces||`` dentro de ``||loops:cada 10000 ms||``. Mueve todo el código dentro de él.

Para la condición, haz clic derecho en ``||fwdSensors:moisture1 está por debajo de 20 %||`` y haz clic en **Duplicar**. Pon la copia en el **si**.

~hint ¡Cuéntame más!
- Ahora el código del temporizador solo se ejecuta cuando la tierra está seca.
- Descarga y prueba: riega la planta, espera 10 segundos y luego presiona B. ¡El tiempo queda guardado!
hint~

```blocks
let pumpStart = 0
let pumpStop = 0
loops.everyInterval(10000, function () {
    // @highlight
    if (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
        pumpStart = input.runningTime()
        while (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
            fwdMotors.pump.timedRun(500)
            basic.pause(1000)
        }
        pumpStop = input.runningTime()
    }
})
```

## ¡Hora del reto! @showdialog

**Reto:** Quien trabaja en el campo no puede ver lo que hace el código. ¡Agreguemos sonidos y luces para que sepa que la granja está funcionando!

Queremos:

- un **pitido** cada vez que la granja revise la tierra
- un **punto rojo** que gire alrededor del anillo de luces **mientras** se riega
- que el anillo de luces se ponga **verde** cuando la planta esté regada

## Reto: paso 1

Abre ``||music:Música||``. Arrastra ``||music:tono Do medio durante 1 pulso||`` dentro de ``||loops:cada 10000 ms||``. Ponlo hasta arriba, encima del **si**.

Descarga. ¿Escuchas un pitido cada 10 segundos?

```blocks
let pumpStart = 0
let pumpStop = 0
loops.everyInterval(10000, function () {
    // @highlight
    music.play(music.tonePlayable(262, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
    if (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
        pumpStart = input.runningTime()
        while (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
            fwdMotors.pump.timedRun(500)
            basic.pause(1000)
        }
        pumpStop = input.runningTime()
    }
})
```

## Reto: paso 2

Al empezar a regar, borra el anillo de luces y enciende un LED rojo.

Abre ``||fwdLights:Luces||``. Dentro del **si**, encima de ``||variables:establecer pumpStart||``, agrega:

- ``||fwdLights:establecer todos los píxeles de ledRing1 a||`` **negro**
- ``||fwdLights:establecer píxel de ledRing1||`` **1** a **rojo**

```blocks
let pumpStart = 0
let pumpStop = 0
loops.everyInterval(10000, function () {
    music.play(music.tonePlayable(262, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
    if (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
        // @highlight
        fwdLights.ledRing1.setAllPixelsColor(0x000000)
        // @highlight
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel1, 0xff0000)
        pumpStart = input.runningTime()
        while (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
            fwdMotors.pump.timedRun(500)
            basic.pause(1000)
        }
        pumpStop = input.runningTime()
    }
})
```

## Reto: paso 3

Ahora haz que el punto rojo se mueva **mientras** se riega la planta.

Arrastra ``||fwdLights:rotar patrón de ledRing1 en||`` **1** dentro del bucle ``||loops:mientras||``, debajo de ``||basic:pausa||``.

~hint ¡Cuéntame más!
- **Rotar** mueve cada LED un lugar alrededor del anillo.
- Como está dentro del bucle mientras, el punto se mueve cada vez que funciona la bomba.
hint~

```blocks
let pumpStart = 0
let pumpStop = 0
loops.everyInterval(10000, function () {
    music.play(music.tonePlayable(262, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
    if (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
        fwdLights.ledRing1.setAllPixelsColor(0x000000)
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel1, 0xff0000)
        pumpStart = input.runningTime()
        while (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
            fwdMotors.pump.timedRun(500)
            basic.pause(1000)
            // @highlight
            fwdLights.ledRing1.rotate(1)
        }
        pumpStop = input.runningTime()
    }
})
```

## Reto: paso 4

Por último, pon el anillo en **verde** cuando termine el riego.

Arrastra ``||fwdLights:establecer todos los píxeles de ledRing1 a||`` debajo de ``||variables:establecer pumpStop||``, dentro del **si**. Ponlo en **verde**.

Descarga y prueba: saca el sensor del agua y ¡observa!

~hint ¡Cuéntame más!
- El anillo se queda verde hasta la próxima vez que la tierra esté seca.
- De un vistazo se puede ver que la planta fue regada.
hint~

```blocks
let pumpStart = 0
let pumpStop = 0
loops.everyInterval(10000, function () {
    music.play(music.tonePlayable(262, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
    if (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
        fwdLights.ledRing1.setAllPixelsColor(0x000000)
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel1, 0xff0000)
        pumpStart = input.runningTime()
        while (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
            fwdMotors.pump.timedRun(500)
            basic.pause(1000)
            fwdLights.ledRing1.rotate(1)
        }
        pumpStop = input.runningTime()
        // @highlight
        fwdLights.ledRing1.setAllPixelsColor(0x00ff00)
    }
})
```

## Punto de control: ¡Excelente trabajo! @showdialog

¡Ahora tu granja inteligente riega las plantas por sí sola y muestra lo que está haciendo!

**Piensa:** ¿Cómo podrían las granjas inteligentes como esta ayudar a ahorrar agua?

Puedes detenerte aquí. O haz clic en **Siguiente** para pasar a la **Parte 3: Crear**.

## Parte 3: Crear @showdialog

¡Ahora te toca a ti!

**Reto:** ¿Cómo podría tu granja inteligente ayudar todavía más a quienes trabajan en el campo? Agrega tu propia idea al código.

Esta vez no hay pasos. Prueba tu idea, ponla a prueba y cámbiala. Haz clic en el foco si necesitas ideas.

## Crear

Agrega tu propia idea a la granja inteligente. Descárgala y pruébala.

~hint ¿Necesitas ideas?
- Presiona **A+B** para mostrar el nivel de humedad en el micro:bit.
- Muestra una planta feliz cuando la tierra esté húmeda, y una planta triste cuando esté seca.
- Usa los botones para subir o bajar la humedad deseada.
- Cambia el color del anillo de luces según el nivel de humedad.
hint~

## Reflexión @showdialog

Piensa en tu proyecto:

- ¿Cuál fue un reto? ¿Cómo lo resolviste?
- ¿Qué te gustaría aprender más a fondo?

## ¡Terminaste! @showdialog

¡Excelente trabajo! Ya terminaste el tutorial.

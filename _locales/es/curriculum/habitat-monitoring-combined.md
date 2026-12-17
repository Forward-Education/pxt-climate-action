# Monitoreo de hábitats

```package
fwd-climate-action=github:Forward-Education/pxt-climate-action#v2.1.1
```

```template
input.onButtonPressed(Button.A, function () {
    isReading = true
    basic.showLeds(`
        . . # . .
        . # # # .
        # # # # #
        # # # # #
        . # # # .
        `)
    basic.clearScreen()
    basic.showNumber(Math.round(fwdSensors.moisture1.moistureLevel()))
    basic.clearScreen()
    basic.showString("%")
    basic.pause(1000)
    isReading = false
})
input.onButtonPressed(Button.B, function () {
    isReading = true
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    basic.clearScreen()
    basic.showNumber(Math.round(fwdSensors.solar1.lightLevel()))
    basic.clearScreen()
    basic.showString("%")
    basic.pause(1000)
    isReading = false
})
let isReading = false
basic.forever(function () {
    for (let x = 0; x <= 4; x++) {
        if (!(isReading)) {
            basic.clearScreen()
            led.plot(x, 2)
        }
        basic.pause(100)
    }
})
```

## ¡Te damos la bienvenida! @showdialog

Los ecólogos estudian los **hábitats**: los lugares donde viven las plantas y los animales. Miden cosas como la humedad del suelo, la luz del sol y la temperatura con el paso del tiempo para ver cómo cambia un hábitat.

Hoy vas a usar un **dispositivo de monitoreo de hábitats** para recolectar datos, igual que un ecólogo en el campo.

Construye tu dispositivo antes de empezar.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/ms-habitatmonitoring-render.webp" alt="Dispositivo de monitoreo de hábitats" style="display: block; width: 60%; margin:auto;">

## Tres partes @showdialog

Este tutorial tiene tres partes:

1. **Usar:** Tu código está listo. Toma tus primeras mediciones.
2. **Modificar:** Agrega una medición de temperatura y luego lleva tu dispositivo a una salida de campo.
3. **Crear:** Inventa algo nuevo por tu cuenta.

Puedes detenerte después de cualquier parte. Tu trabajo queda guardado.

## Prepárate @showdialog

Enciende tu placa de conexiones (Breakout Board). Conecta tu micro:bit a tu computadora.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/pluganim.webp" alt="Conecta el micro:bit a un puerto USB de la computadora" style="display: block; width: 60%; margin:auto;">

## Empareja tu micro:bit @showdialog

Haz clic en los tres puntos junto al botón `|Descargar|`. Haz clic en **Conectar dispositivo**. Sigue los pasos para emparejar tu micro:bit.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/pairmicrobitGIF.webp" alt="Empareja tu micro:bit" style="display: block; width: 60%; margin:auto;">

## Descargar

Haz clic en `|Descargar|` para enviar el código inicial a tu micro:bit.

## Parte 1: Usar @showdialog

El código de tu dispositivo ya está en el área de trabajo. Descubramos cómo funciona.

1. Sigue las instrucciones en la parte de arriba de la pantalla.
2. Haz clic en **¡Cuéntame más!** para obtener más información.
3. Haz clic en el foco para obtener ayuda con el código.

## Usar: paso 1

Mira la pantalla del micro:bit. Un punto cruza por el centro, una y otra vez.

Esto muestra que el dispositivo está encendido y **listo** para tomar una medición.

```blocks
let isReading = false
basic.forever(function () {
    for (let x = 0; x <= 4; x++) {
        if (!(isReading)) {
            basic.clearScreen()
            led.plot(x, 2)
        }
        basic.pause(100)
    }
})
```

## Usar: paso 2

¿Qué crees que pasará cuando presiones **A**?

Presiona **A** para comprobarlo.

~hint ¡Cuéntame más!
1. Presionar **A** es una **entrada**. Le dice al micro:bit que empiece.
2. El micro:bit muestra un ícono de **gota de agua** para la humedad del suelo.
3. Muestra la medición de ``||fwdSensors:humedad del suelo de moisture1 (%)||``, redondeada a un número entero.
4. Muestra **%** y luego espera 1 segundo.
5. Después, el punto que se mueve regresa.
hint~

```blocks
input.onButtonPressed(Button.A, function () {
    isReading = true
    basic.showLeds(`
        . . # . .
        . # # # .
        # # # # #
        # # # # #
        . # # # .
        `)
    basic.clearScreen()
    basic.showNumber(Math.round(fwdSensors.moisture1.moistureLevel()))
    basic.clearScreen()
    basic.showString("%")
    basic.pause(1000)
    isReading = false
})
```

## Usar: paso 3

Sostén con cuidado el sensor de humedad en tu mano. Con la otra mano, presiona **A** otra vez.

¿Qué le pasó a la medición?

~hint ¡Cuéntame más!
- ¡El sensor de humedad midió la humedad de tu piel!
- Mientras más seca esté tu mano, más baja es la medición.
hint~

## Usar: paso 4

¿Qué crees que pasará cuando presiones **B**? Presiona **B** para comprobarlo.

~hint ¡Cuéntame más!
- **B** funciona igual que **A**, pero muestra un ícono de **sol** y la medición de ``||fwdSensors:nivel de luz de solar1 (%)||``.
- Mientras más luz haya, más alta es la medición.
hint~

```blocks
input.onButtonPressed(Button.B, function () {
    isReading = true
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    basic.clearScreen()
    basic.showNumber(Math.round(fwdSensors.solar1.lightLevel()))
    basic.clearScreen()
    basic.showString("%")
    basic.pause(1000)
    isReading = false
})
```

## Usar: paso 5

Alumbra el sensor solar con una linterna y presiona **B**. Luego tapa el sensor con tu mano y presiona **B** otra vez.

¿Cómo cambiaron las mediciones?

## Usar: paso 6

Mira la variable ``||variables:isReading||``. Cada botón la pone en **verdadero** al principio y en **falso** al final.

¿Por qué crees que el código la necesita?

~hint ¡Cuéntame más!
- Mientras ``||variables:isReading||`` es verdadero, el punto que se mueve se detiene.
- Así, el punto no se dibuja encima de la medición y puedes ver bien el número.
hint~

## Punto de control: ¡Lo lograste! @showdialog

¡Tu dispositivo de monitoreo de hábitats mide la humedad y la luz!

**Piensa:** ¿Por qué los ecólogos querrían medir el mismo hábitat muchas veces?

Puedes detenerte aquí. O haz clic en **Siguiente** para pasar a la **Parte 2: Modificar**.

## Parte 2: Modificar @showdialog

Tu dispositivo mide la humedad y la luz. Agreguemos una tercera medición: la **temperatura**.

Después de cada cambio, haz clic en `|Descargar|` y prueba tu dispositivo.

## Modificar: paso 1

Abre ``||input:Entrada||``. Arrastra ``||input:al presionarse el botón A||`` al área de trabajo. Cambia **A** por **A+B**.

~hint ¡Cuéntame más!
- Ahora el micro:bit va a hacer algo cuando presiones **A y B al mismo tiempo**.
- Por ahora el bloque está vacío. Lo vamos a llenar a continuación.
hint~

```blocks
// @highlight
input.onButtonPressed(Button.AB, function () {

})
```

## Modificar: paso 2

Igual que con los otros botones, este debe detener el punto que se mueve mientras muestra una medición.

Abre ``||variables:Variables||``. Pon ``||variables:fijar isReading a||`` **verdadero** al principio del nuevo bloque.

```blocks
input.onButtonPressed(Button.AB, function () {
    // @highlight
    isReading = true
})
```

## Modificar: paso 3

Los ecólogos necesitan saber qué medición están viendo. Diseñemos un ícono para la **temperatura**.

Abre ``||basic:Básico||``. Agrega un bloque ``||basic:mostrar LEDs||``. Haz clic en los cuadros para dibujar un símbolo de temperatura, como un termómetro.

~hint ¡Cuéntame más!
- ¡Usa tu creatividad! Cualquier símbolo funciona, siempre que lo reconozcas en el campo.
hint~

```blocks
input.onButtonPressed(Button.AB, function () {
    isReading = true
    // @highlight
    basic.showLeds(`
        . # # # .
        . # . # .
        . # . # .
        . # # # .
        . # # # .
        `)
})
```

## Modificar: paso 4

Ahora muestra la temperatura como un número entero.

1. Agrega ``||basic:borrar la pantalla||``.
2. Agrega ``||basic:mostrar número||``.
3. De ``||math:Matemática||``, pon ``||math:redondeo||`` dentro de ``||basic:mostrar número||``.
4. De ``||input:Entrada||``, pon ``||input:temperatura (°C)||`` dentro de ``||math:redondeo||``.

~hint ¡Cuéntame más!
- ``||math:redondeo||`` convierte la medición en un número entero. Así tus datos son **consistentes** con los de los otros dos sensores.
hint~

```blocks
input.onButtonPressed(Button.AB, function () {
    isReading = true
    basic.showLeds(`
        . # # # .
        . # . # .
        . # . # .
        . # # # .
        . # # # .
        `)
    // @highlight
    basic.clearScreen()
    // @highlight
    basic.showNumber(Math.round(input.temperature()))
})
```

## Modificar: paso 5

Mostremos la unidad, para que todos sepan que la temperatura está en grados **Celsius**.

1. Agrega ``||basic:borrar la pantalla||``.
2. Agrega ``||basic:mostrar cadena||`` y escribe **C**.
3. Agrega ``||basic:pausa (ms)||`` y ponlo en **1000**.
4. Por último, agrega ``||variables:fijar isReading a||`` **falso**, para que el punto que se mueve regrese.

```blocks
input.onButtonPressed(Button.AB, function () {
    isReading = true
    basic.showLeds(`
        . # # # .
        . # . # .
        . # . # .
        . # # # .
        . # # # .
        `)
    basic.clearScreen()
    basic.showNumber(Math.round(input.temperature()))
    // @highlight
    basic.clearScreen()
    // @highlight
    basic.showString("C")
    // @highlight
    basic.pause(1000)
    // @highlight
    isReading = false
})
```

## Modificar: paso 6

Descarga tu código y presiona **A** y **B** al mismo tiempo. ¿Tu dispositivo muestra la temperatura?

~hint ¡Cuéntame más!
- El micro:bit mide la temperatura con un sensor dentro de su propio procesador.
- Muchas veces marca unos grados **más** que el aire, porque el procesador se calienta mientras trabaja.
hint~

## ¡Salida de campo! @showdialog

Ahora tu dispositivo mide la **humedad**, la **luz** y la **temperatura**. ¡Es hora de pensar como un ecólogo y llevarlo al campo!

Lleva una pluma y papel para anotar tus datos.

## Salida de campo: paso 1

Elige un hábitat, como un jardín, un terreno con pasto o un grupo de árboles.

Toma una medición con **los tres sensores** cada 5 minutos, hasta que tengas al menos **5 mediciones** de cada uno. Anótalas en una tabla.

~hint ¡Cuéntame más!
También anota otras observaciones, como:

1. La hora de cada medición
2. El lugar donde recolectaste tus datos
3. Cómo estaba el clima
4. Qué plantas y animales viste
hint~

## Salida de campo: paso 2

Mira tu tabla. ¿Alguna medición cambió con el tiempo? ¿Qué pudo haber causado esos cambios?

## Punto de control: ¡Excelente trabajo! @showdialog

¡Recolectaste datos reales de un hábitat, igual que un ecólogo!

**Piensa:** ¿Qué tendencias notaste en tus datos?

Puedes detenerte aquí. O haz clic en **Siguiente** para pasar a la **Parte 3: Crear**.

## Parte 3: Crear @showdialog

¡Ahora te toca inventar!

**Reto:** ¿Cómo podría tu dispositivo ayudar todavía más a los ecólogos? Agrega tu propia idea al código.

Esta vez no hay pasos. Prueba tus ideas, cámbialas y vuelve a probar. Haz clic en el foco si necesitas ideas.

## Crear

Agrega tu propia idea a tu dispositivo. Descárgala y pruébala.

~hint ¿Necesitas ideas?
- **Alerta de suelo seco:** muestra un ícono de advertencia o toca un sonido cuando la humedad del suelo esté muy baja.
- **Reporte con un botón:** toca el logotipo del micro:bit para mostrar las tres mediciones, una después de otra.
- **Recolección automática de datos:** agrega la extensión **Registrador de datos** (datalogger) para guardar una medición cada 5 minutos, sin tener que anotarla.
- **Compara hábitats:** recolecta datos en dos lugares diferentes y compáralos.
hint~

## Reflexión @showdialog

Piensa en tu proyecto:

- ¿Cómo podrías mejorar el código de tu dispositivo?
- ¿Qué otros sensores te podrían ayudar a aprender sobre un hábitat?
- ¿Cómo nos ayuda monitorear un hábitat con el paso del tiempo a entender un ecosistema?

## ¡Terminaste! @showdialog

¡Excelente trabajo! Ya terminaste el tutorial.

# Proteger a los polinizadores con un contador de abejas

```package
fwd-climate-action=github:Forward-Education/pxt-climate-action#v2.1.1
```

```template
let bugVisits = 0
// Cuando una abeja se posa en el sensor táctil, suma 1 a la cuenta y muéstrala.
fwdButtons.touch1.onEvent(jacdac.ButtonEvent.Down, function () {
    bugVisits += 1
    basic.showNumber(bugVisits)
})
// Cuando el programa empieza, pon la cuenta en 0 y muéstrala.
bugVisits = 0
basic.showNumber(bugVisits)
```

## ¡Te damos la bienvenida! @showdialog

Las abejas llevan polen de flor en flor. Esto ayuda a las plantas a producir frutos y semillas. Los científicos cuentan las visitas de las abejas para saber qué flores les gustan más.

Hoy vas a usar un **contador de abejas**. Cada vez que una abeja se posa, el contador suma 1.

Construye tu contador de abejas antes de empezar.

![Proyecto de contador de abejas](https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/gr4-bees-projectrender.webp)

## Tres partes @showdialog

Este tutorial tiene tres partes:

1. **Usar:** Tu código está listo. Haz funcionar tu contador de abejas.
2. **Modificar:** Cambia el código para ver qué hace cada parte.
3. **Crear:** Inventa algo nuevo por tu cuenta.

Puedes detenerte después de cualquier parte. Tu trabajo queda guardado.

## Prepárate @showdialog

Enciende tu placa de conexiones (Breakout Board). Conecta tu micro:bit a tu computadora.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/pluganim.webp" width="400">

## Empareja tu micro:bit @showdialog

Haz clic en los tres puntos junto al botón `|Descargar|`. Haz clic en **Conectar dispositivo**. Sigue los pasos para emparejar tu micro:bit.

![Empareja tu micro:bit](https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/DownloadButtonGIF.webp)

## Descargar

Haz clic en `|Descargar|` para enviar el código a tu micro:bit.

## Parte 1: Usar @showdialog

El código de tu contador de abejas ya está en el área de trabajo. ¡Veamos qué hace!

## Usar: paso 1

Mira tu micro:bit. Muestra **0**.

Ahora toca el sensor táctil, como una abeja que se posa en una flor. Tócalo algunas veces más. ¿Qué pasa?

~hint ¡Cuéntame más!
- Cada toque suma 1 al número en el micro:bit.
- El número es la cuenta de visitas de abejas.
hint~

## Usar: paso 2

¿Cuáles son las partes de tu contador de abejas? ¿Para qué sirve cada parte?

~hint ¡Cuéntame más!
- El **micro:bit** es el cerebro. Toma decisiones y les dice a las demás partes qué hacer.
- La **placa de conexiones** es la columna vertebral. Conecta el micro:bit con las demás partes.
- El **sensor táctil** es como un órgano de los sentidos. Siente cuando una abeja se posa.
- Los **bloques de construcción** son el esqueleto. Sostienen todo en su lugar.
hint~

## Usar: paso 3

Lee el código de tu área de trabajo. Busca el bloque ``||fwdButtons:cuando touch1 pulsado||``.

El código dentro de este bloque se ejecuta **cada vez** que se toca el sensor. Algo que pasa, como una abeja que se posa, se llama un **evento**.

~hint ¡Cuéntame más!
- ``||variables:cambiar bugVisits por 1||`` suma 1 a la cuenta.
- ``||basic:mostrar número||`` muestra la nueva cuenta en el micro:bit.
hint~

```blocks
let bugVisits = 0
fwdButtons.touch1.onEvent(jacdac.ButtonEvent.Down, function () {
    bugVisits += 1
    basic.showNumber(bugVisits)
})
```

## Usar: paso 4

Haz clic otra vez en `|Descargar|`. ¿Qué le pasa al número?

¿Qué bloque crees que reinicia la cuenta?

~hint ¡Cuéntame más!
- La cuenta regresa a **0**.
- ``||variables:fijar bugVisits a 0||`` está dentro de ``||basic:al iniciar||``. Se ejecuta una vez, cuando empieza el programa.
- Así es como los científicos empiezan una cuenta nueva cada día.
hint~

```blocks
let bugVisits = 0
bugVisits = 0
basic.showNumber(bugVisits)
```

## Punto de control: ¡Lo lograste! @showdialog

¡Tu contador de abejas funciona!

**Piensa:** ¿Por qué los científicos querrían contar las visitas de las abejas?

Puedes detenerte aquí. O haz clic en **Siguiente** para pasar a la **Parte 2: Modificar**.

## Parte 2: Modificar @showdialog

Ahora vas a cambiar el código para aprender cómo funciona.

Después de cada cambio, haz clic en `|Descargar|` para enviar tu nuevo código al micro:bit.

## Modificar: paso 1

Tu código usa una **variable** llamada **bugVisits** para llevar la cuenta.

~hint ¡Cuéntame más!
- Una variable guarda información en tu código.
- Una variable es como una alcancía. El dinero puede entrar y salir. Para saber cuánto tienes, miras adentro.
- **bugVisits** significa "visitas de insectos" en inglés. Los nombres de las variables están en inglés, como el resto del código.
hint~

```blocks
let bugVisits = 0
bugVisits = 0
```

## Modificar: paso 2

Cambia el número en ``||variables:fijar bugVisits a 0||`` por cualquier número del 1 al 5. Descarga tu código.

¿Qué número ves ahora en el micro:bit?

~hint ¡Cuéntame más!
- Ahora el micro:bit empieza a contar desde tu nuevo número.
- El ejemplo de abajo usa 3. Tu número puede ser diferente.
- ¿No ves ningún cambio? Recuerda descargar tu código.
hint~

```blocks
let bugVisits = 0
// @highlight
bugVisits = 3
basic.showNumber(bugVisits)
```

## Modificar: paso 3

Ahora cambia el número en ``||variables:cambiar bugVisits por 1||`` por **3**. Descarga tu código y toca el sensor.

¿Qué pasa?

~hint ¡Cuéntame más!
- Ahora cada toque suma 3 a la cuenta.
- Es como meter 3 monedas a tu alcancía al mismo tiempo.
hint~

```blocks
let bugVisits = 0
fwdButtons.touch1.onEvent(jacdac.ButtonEvent.Down, function () {
    // @highlight
    bugVisits += 3
    basic.showNumber(bugVisits)
})
```

## Modificar: paso 4

Cada abeja debe contar como una sola visita. Regresa los números a como estaban:

- ``||variables:fijar bugVisits a||`` otra vez en **0**
- ``||variables:cambiar bugVisits por||`` otra vez en **1**

~hint ¡Cuéntame más!
- Si cada toque suma 3, cada abeja cuenta como 3 abejas. ¡Eso revolvería nuestra cuenta!
hint~

```blocks
let bugVisits = 0
fwdButtons.touch1.onEvent(jacdac.ButtonEvent.Down, function () {
    bugVisits += 1
    basic.showNumber(bugVisits)
})
bugVisits = 0
basic.showNumber(bugVisits)
```

## Modificar: paso 5

**Reto:** Haz que las luces LED se enciendan cuando una abeja se posa.

Abre ``||fwdLights:Luces||``. Arrastra ``||fwdLights:establecer todos los píxeles de ledRing1 a||`` dentro de ``||fwdButtons:cuando touch1 pulsado||``. Ponlo debajo de ``||variables:cambiar bugVisits por 1||``.

~hint ¡Cuéntame más!
- El código dentro de ``||fwdButtons:cuando touch1 pulsado||`` se ejecuta cuando una abeja se posa.
- Así, las luces se encienden justo después de contar la visita.
hint~

```blocks
let bugVisits = 0
fwdButtons.touch1.onEvent(jacdac.ButtonEvent.Down, function () {
    bugVisits += 1
    // @highlight
    fwdLights.ledRing1.setAllPixelsColor(0xff0000)
    basic.showNumber(bugVisits)
})
```

## Modificar: paso 6

¡Verde significa adelante! Haz clic en la burbuja de color y haz que las luces se pongan **verdes** cuando una abeja se posa.

Descarga tu código y pruébalo.

```blocks
let bugVisits = 0
fwdButtons.touch1.onEvent(jacdac.ButtonEvent.Down, function () {
    bugVisits += 1
    // @highlight
    fwdLights.ledRing1.setAllPixelsColor(0x00ff00)
    basic.showNumber(bugVisits)
})
```

## Modificar: paso 7

Ahora haz que las luces se pongan **rojas** cuando la abeja se va volando.

Abre ``||fwdButtons:Botones||``. Arrastra otro bloque ``||fwdButtons:cuando touch1 pulsado||``. Cambia **pulsado** por **soltado**. Luego agrega adentro un bloque ``||fwdLights:establecer todos los píxeles de ledRing1 a||`` en rojo.

~hint ¡Cuéntame más!
- **Pulsado** es cuando una abeja se posa. **Soltado** es cuando la abeja se va.
- Descarga tu código y pruébalo.
hint~

```blocks
let bugVisits = 0
fwdButtons.touch1.onEvent(jacdac.ButtonEvent.Down, function () {
    bugVisits += 1
    fwdLights.ledRing1.setAllPixelsColor(0x00ff00)
    basic.showNumber(bugVisits)
})
fwdButtons.touch1.onEvent(jacdac.ButtonEvent.Up, function () {
    fwdLights.ledRing1.setAllPixelsColor(0xff0000)
})
bugVisits = 0
basic.showNumber(bugVisits)
```

## Punto de control: ¡Excelente trabajo! @showdialog

¡Cambiaste tu código para que tu contador de abejas sea todavía mejor!

**Piensa:** ¿Cómo ayudan las luces a alguien que está observando la flor?

Puedes detenerte aquí. O haz clic en **Siguiente** para pasar a la **Parte 3: Crear**.

## Parte 3: Crear @showdialog

¡Ahora te toca inventar!

**Reto:** ¿Cómo podría tu contador de abejas ayudar todavía más a los científicos? Agrega algo nuevo a tu código.

Esta vez no hay pasos. Prueba tus ideas, cámbialas y vuelve a probar. Haz clic en el foco si necesitas ideas.

## Crear

Agrega tu propia idea al contador de abejas. Descárgala y pruébala.

~hint ¿Necesitas ideas?
- Muestra una cara feliz cuando hayan venido 10 abejas.
- Presiona el botón A para reiniciar la cuenta sin descargar.
- Cambia el color de las luces a medida que vienen más abejas.
- Toca un sonido cuando una abeja se posa.
hint~

## Reflexión @showdialog

Piensa en tu proyecto:

- ¿Cuál fue un reto? ¿Cómo lo resolviste?
- ¿Qué te gustaría aprender más a fondo?

## ¡Terminaste! @showdialog

¡Excelente trabajo, científico! Ya terminaste el tutorial.

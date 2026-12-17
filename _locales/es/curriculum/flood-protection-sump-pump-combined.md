# Protección contra inundaciones: bomba de sumidero

```package
fwd-climate-action=github:Forward-Education/pxt-climate-action#v2.1.1
```

```template
// Presiona A+B para apagar la bomba de inmediato
input.onButtonPressed(Button.AB, function () {
    fwdMotors.pump.setActive(false)
})
// Toca el logotipo para hacer funcionar la bomba a mano
input.onLogoEvent(TouchButtonEvent.Pressed, function () {
    fwdMotors.pump.timedRun(500)
})
// Revisa una y otra vez qué tan lleno está el pozo
basic.forever(function () {
    if (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Over)) {
        fwdMotors.pump.timedRun(500)
        for (let index = 0; index < 2; index++) {
            music.play(music.tonePlayable(262, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
            music.play(music.tonePlayable(392, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
        }
    }
})
```

## ¡Te damos la bienvenida! @showdialog

Cuando llueve mucho, el agua se filtra en el suelo y puede entrar a los sótanos. Una **bomba de sumidero** está en un pozo en la parte más baja de una casa. Cuando el pozo se llena de agua, la bomba saca el agua antes de que inunde la casa.

¡Hoy vas a usar un **modelo de bomba de sumidero** para proteger una casa de las inundaciones!

Construye tu modelo de bomba de sumidero antes de empezar.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/ms-sumppump-render.webp" alt="Modelo de bomba de sumidero" style="display: block; width: 60%; margin:auto;">

## Tres partes @showdialog

Este tutorial tiene tres partes:

1. **Usar:** Tu código está listo. Descubre cómo funciona tu bomba de sumidero.
2. **Modificar:** Cambia el código para poder ajustar la bomba.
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

El código de tu bomba de sumidero está listo. Veamos cómo funciona **antes** de agregar agua.

Haz clic en **¡Cuéntame más!** para obtener ayuda. Haz clic en el foco para obtener ayuda con el código.

## Usar: paso 1

Mira tu modelo de bomba de sumidero. ¿Qué crees que representa cada parte en una casa de verdad?

~hint ¡Cuéntame más!
- El **recipiente** con el sensor de humedad y la bomba es el **pozo de sumidero**, donde se junta el agua.
- El **sensor de humedad** mide qué tan lleno está el pozo.
- La **bomba** saca el agua del pozo.
- El **segundo recipiente** es a donde va el agua, como una **alcantarilla pluvial** o un área de pasto lejos de la casa.
- El **micro:bit** es el cerebro. Decide cuándo encender la bomba y hacer sonar la alarma.
- La **placa de conexiones** conecta todo y le da energía con su batería.
hint~

## Usar: paso 2

¿Qué crees que pasará cuando toques el **logotipo** en el frente del micro:bit? ¡Pruébalo!

~hint ¡Cuéntame más!
- La bomba funciona medio segundo y luego se apaga.
- 500 ms es medio segundo.
- Así una persona puede hacer funcionar la bomba a mano.
hint~

```blocks
input.onLogoEvent(TouchButtonEvent.Pressed, function () {
    // @highlight
    fwdMotors.pump.timedRun(500)
})
```

## Usar: paso 3

Ahora busca ``||input:al presionarse el botón A+B||``. ¿Qué crees que hace?

~hint ¡Cuéntame más!
- **Apaga** la bomba de inmediato.
- Es como un **interruptor de emergencia**. Puedes usarlo en cualquier momento para detener la bomba mientras funciona.
hint~

```blocks
input.onButtonPressed(Button.AB, function () {
    // @highlight
    fwdMotors.pump.setActive(false)
})
```

## Usar: paso 4

Con el cable del sensor conectado, sostén **con cuidado** el sensor de humedad en tu puño.

¿Qué pasa?

~hint ¡Cuéntame más!
- El sensor detecta la humedad de tu mano.
- ¡La bomba se enciende y el micro:bit hace sonar una alarma!
- Suelta el sensor y todo se detiene.
hint~

## Usar: paso 5

Mira el código dentro del bucle ``||basic:para siempre||``.

¿Qué tan lleno debe estar el pozo para que la bomba se encienda?

~hint ¡Cuéntame más!
- El bloque **si** revisa ``||fwdSensors:moisture1 está por encima de 20 %||``.
- Cuando el pozo está **lleno a más del 20 %**, se ejecuta el código de adentro.
hint~

```blocks
basic.forever(function () {
    // @highlight
    if (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Over)) {
        fwdMotors.pump.timedRun(500)
        for (let index = 0; index < 2; index++) {
            music.play(music.tonePlayable(262, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
            music.play(music.tonePlayable(392, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
        }
    }
})
```

## Usar: paso 6

¿Qué bloque controla **cuánto tiempo** funciona la bomba cada vez?

~hint ¡Cuéntame más!
- ``||fwdMotors:hacer funcionar pump durante 500 ms||`` enciende la bomba durante 500 ms, es decir, medio segundo.
hint~

```blocks
basic.forever(function () {
    if (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Over)) {
        // @highlight
        fwdMotors.pump.timedRun(500)
        for (let index = 0; index < 2; index++) {
            music.play(music.tonePlayable(262, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
            music.play(music.tonePlayable(392, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
        }
    }
})
```

## Usar: paso 7

Busca el bucle ``||loops:repetir||``. ¿Qué hace?

~hint ¡Cuéntame más!
- Un bucle ``||loops:repetir||`` ejecuta los bloques de adentro un número fijo de veces. Este se repite **2** veces.
- Adentro, dos bloques ``||music:tono||`` hacen el sonido de la alarma.
- La alarma avisa a las personas de la casa que la bomba de sumidero está funcionando.
hint~

```blocks
basic.forever(function () {
    if (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Over)) {
        fwdMotors.pump.timedRun(500)
        // @highlight
        for (let index = 0; index < 2; index++) {
            music.play(music.tonePlayable(262, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
            music.play(music.tonePlayable(392, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
        }
    }
})
```

## Seguridad con el agua @showdialog

**¡Importante!** El agua y la electrónica no se llevan bien. Antes de usar agua:

- Mantén los recipientes con agua **lejos de tu computadora**.
- Mantén el agua lejos del **micro:bit**, la **placa de conexiones**, la **batería** y los **cables**. Solo la punta del sensor de humedad, la manguera y una bomba negra deben tocar el agua.
- Pon tu modelo sobre una bandeja o una toalla de papel para atrapar lo que se derrame.
- Si se derrama agua, desconecta el micro:bit de la computadora, apaga la placa de conexiones y avísale a tu docente.

## Usar: paso 8

Prepara tu modelo para el agua:

- Vuelve a poner el sensor de humedad en el recipiente del **pozo**.
- **Bomba negra:** pon la bomba en el recipiente del pozo.
- **Bomba blanca:** **no** pongas la bomba en el agua. Déjala afuera del recipiente.
- Asegúrate de que la manguera esté bien conectada a la bomba. Pon el otro extremo en el **segundo** recipiente.

## Usar: paso 9

Vierte agua despacio en el recipiente del pozo.

¿Qué pasa cuando está **lleno a más del 20 %**?

~hint ¡Cuéntame más!
- La bomba se enciende y suena la alarma.
- La bomba sigue pasando agua al segundo recipiente hasta que el pozo está lleno a menos del 20 %.
- Si necesitas detener la bomba, presiona **A+B**.
hint~

## Usar: paso 10

Piensa en una casa de verdad. ¿Qué representa el agua que vertiste en el pozo?

~hint ¡Cuéntame más!
- ¡El agua es como un **día de lluvia**!
- La lluvia se filtra en la tierra y hace subir el **nivel freático**. El agua se escurre hacia el pozo de sumidero.
- La bomba de sumidero la saca antes de que inunde la casa.
hint~

## Punto de control: ¡Lo lograste! @showdialog

¡Tu bomba de sumidero protege la casa de las inundaciones!

**Piensa:** Nuestro modelo usa **sonido** para avisar a las personas que la bomba está encendida. ¿De qué otra forma podría avisarles?

Puedes detenerte aquí. O haz clic en **Siguiente** para pasar a la **Parte 2: Modificar**.

## Parte 2: Modificar @showdialog

Ahora vas a cambiar el código para hacer tuya tu bomba de sumidero.

Después de cada cambio, haz clic en `|Descargar|` y prueba tu modelo. Puedes probar con la mano o con agua.

## Modificar: paso 1

Hagamos que la bomba saque **más** agua cada vez que se encienda.

Cambia ``||fwdMotors:hacer funcionar pump durante 500 ms||`` en el bucle ``||basic:para siempre||`` para que la bomba funcione **el doble de tiempo**.

~hint ¡Cuéntame más!
- 500 ms es medio segundo. El doble es **1000 ms**, o 1 segundo.
hint~

```blocks
basic.forever(function () {
    if (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Over)) {
        // @highlight
        fwdMotors.pump.timedRun(1000)
        for (let index = 0; index < 2; index++) {
            music.play(music.tonePlayable(262, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
            music.play(music.tonePlayable(392, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
        }
    }
})
```

## Modificar: paso 2

Cada casa podría necesitar que la bomba se encienda a un nivel diferente. Guardemos el nivel en una **variable** para poder cambiarlo fácilmente.

Abre ``||variables:Variables||`` y haz clic en **Crear una variable...**. Ponle el nombre **threshold**.

Arrastra ``||variables:fijar threshold a||`` dentro de ``||basic:al iniciar||``. Ponlo en **25**.

~hint ¡Cuéntame más!
- Una **variable** guarda un valor que tu código puede usar y cambiar.
- **Threshold** significa **umbral** en inglés: el nivel en el que algo empieza a pasar.
hint~

```blocks
let threshold = 0
// @highlight
threshold = 25
```

## Modificar: paso 3

Ahora usa la variable en el bloque **si**.

Arrastra un bloque ``||variables:threshold||`` dentro de ``||fwdSensors:moisture1 está por encima de 20 %||``, en lugar de **20**.

Descarga y prueba. ¿Cuándo se enciende la bomba ahora?

~hint ¡Cuéntame más!
- Ahora la bomba se enciende cuando el pozo está lleno a más del **25 %**.
- Ahora el código toma el nivel de la variable, ¡así que podemos cambiarlo mientras el código se ejecuta!
hint~

```blocks
let threshold = 0
threshold = 25
basic.forever(function () {
    // @highlight
    if (fwdSensors.moisture1.isPastThreshold(threshold, fwdEnums.OverUnder.Over)) {
        fwdMotors.pump.timedRun(1000)
        for (let index = 0; index < 2; index++) {
            music.play(music.tonePlayable(262, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
            music.play(music.tonePlayable(392, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
        }
    }
})
```

## ¡Hora del reto! @showdialog

**Reto:** ¡Permite que una persona cambie el umbral **sin** cambiar el código!

Queremos que:

- el botón **A** **baje** el umbral en 5
- el botón **B** **suba** el umbral en 5
- el micro:bit **muestre** el nuevo umbral cada vez

## Reto: paso 1

Abre ``||input:Entrada||``. Arrastra un bloque ``||input:al presionarse el botón A||``.

Agrega ``||variables:cambiar threshold por||`` adentro. Cambia **1** por **-5**.

~hint ¡Cuéntame más!
- **-5** hace que el umbral **baje** 5 cada vez que presionas A.
hint~

```blocks
let threshold = 0
input.onButtonPressed(Button.A, function () {
    // @highlight
    threshold += -5
})
```

## Reto: paso 2

Ahora muestra el nuevo umbral. Agrega estos bloques debajo de ``||variables:cambiar threshold por||``, en este orden:

1. ``||basic:mostrar número||``, con un bloque ``||variables:threshold||`` adentro
2. ``||basic:pausa (ms)||`` en **1000**
3. ``||basic:borrar la pantalla||``

Descarga y presiona A. ¿Ves el umbral?

```blocks
let threshold = 0
input.onButtonPressed(Button.A, function () {
    // @highlight
    threshold += -5
    // @highlight
    basic.showNumber(threshold)
    // @highlight
    basic.pause(1000)
    // @highlight
    basic.clearScreen()
})
```

## Reto: paso 3

Ahora haz lo mismo con el botón **B**, pero para que **suba**.

Haz clic derecho en ``||input:al presionarse el botón A||`` y haz clic en **Duplicar**. Cambia **A** por **B**. Cambia **-5** por **5**.

```blocks
let threshold = 0
input.onButtonPressed(Button.B, function () {
    // @highlight
    threshold += 5
    // @highlight
    basic.showNumber(threshold)
    // @highlight
    basic.pause(1000)
    // @highlight
    basic.clearScreen()
})
```

## Reto: paso 4

Descarga y prueba con agua. Presiona **A** algunas veces y luego **B**.

¿Cómo cambia el momento en que se enciende la bomba al cambiar el umbral?

~hint ¡Cuéntame más!
- Un umbral **más bajo** enciende la bomba antes, cuando hay menos agua. Funciona **más seguido**.
- Un umbral **más alto** espera a que haya más agua. Funciona **menos seguido**.
hint~

## Punto de control: ¡Excelente trabajo! @showdialog

¡Ahora tu bomba de sumidero se puede ajustar con los botones!

**Piensa:** ¿Por qué alguien querría cambiar el momento en que se enciende su bomba de sumidero?

Puedes detenerte aquí. O haz clic en **Siguiente** para pasar a la **Parte 3: Crear**.

## Parte 3: Crear @showdialog

¡Ahora te toca a ti!

**Reto:** ¿Cómo podría tu bomba de sumidero proteger todavía mejor una casa? Agrega tu propia idea al código.

Esta vez no hay pasos. Prueba tu idea, ponla a prueba y cámbiala. Haz clic en el foco si necesitas ideas.

## Crear

Agrega tu propia idea a la bomba de sumidero. Descárgala y pruébala.

~hint ¿Necesitas ideas?
- Evita que el umbral baje de 0 o suba de 100.
- Usa un anillo de luces para mostrar qué tan lleno está el pozo.
- Haz un sonido de alarma diferente, o haz parpadear la pantalla del micro:bit.
- Muestra el nivel de humedad cuando toques el logotipo.
hint~

## Reflexión @showdialog

Piensa en tu proyecto:

- ¿Cuál fue un reto? ¿Cómo lo resolviste?
- ¿Cómo podrían las bombas de sumidero ayudar a proteger una ciudad durante tormentas fuertes?

## ¡Terminaste! @showdialog

¡Excelente trabajo! Ya terminaste el tutorial.

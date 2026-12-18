# Compostera giratoria solar

```package
fwd-climate-action=github:Forward-Education/pxt-climate-action#v2.1.1
```

```template
// Revisar la luz del sol una y otra vez
basic.forever(function () {
    // Mientras haya mucha luz del sol, girar la compostera y luego descansar
    while (fwdSensors.solar1.isPastThreshold(95, fwdEnums.OverUnder.Over)) {
        fwdMotors.setSpeed(fwdBase.leftServo, 50)
        basic.pause(2000)
        fwdMotors.setSpeed(fwdBase.leftServo, 0)
        basic.pause(5000)
    }
})
```

## ¡Te damos la bienvenida! @showdialog

¡Los restos de comida no tienen por qué ir a la basura! En una **compostera giratoria**, unos seres vivos diminutos llamados **descomponedores** convierten los restos en tierra rica. Girar la compostera le mete aire, lo que les ayuda a trabajar más rápido.

Hoy vas a usar una **compostera giratoria** que funciona con la energía del sol.

Construye tu compostera giratoria antes de empezar.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/es-compost-render.webp" alt="Compostera giratoria" style="display: block; width: 60%; margin:auto;">

## Tres partes @showdialog

Este tutorial tiene tres partes:

1. **Usar:** Tu código está listo. Descubre cómo funciona tu compostera giratoria.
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

El código de tu compostera giratoria está listo. ¡Veamos qué hace!

Haz clic en **¡Cuéntame más!** para obtener ayuda. Haz clic en el foco para obtener ayuda con el código.

## Usar: paso 1

Mira tu compostera giratoria. ¿Puedes nombrar todas sus partes?

~hint ¡Cuéntame más!
- **Bloques de construcción:** una placa base, un círculo, tres conectores de cubo, tres marcos blancos medianos, dos marcos blancos medianos con agujeros para el servomotor y un marco verde delgado
- **Partes robóticas:** una placa de conexiones, un micro:bit, un servomotor y un sensor solar
hint~

## Usar: paso 2

¿Cómo crees que trabajan juntas las partes para convertir los restos en tierra?

~hint ¡Cuéntame más!
- Los **bloques de construcción** forman la compostera que guarda los restos. ¡El marco verde delgado es la puerta!
- El **servomotor** gira la compostera para revolver los restos y dejar entrar aire.
- El **sensor solar** revisa si hay suficiente luz del sol para darle energía al motor.
- El **micro:bit** es el cerebro. Ejecuta el código que le dice al motor cuándo girar.
hint~

## Usar: paso 3

Lee el código. ¿Cuándo crees que va a girar la compostera?

¡Pruébalo! Alumbra el sensor solar con una linterna durante 10 a 30 segundos. La linterna es como el sol. ¿Acertaste?

~hint ¡Cuéntame más!
- La compostera solo gira cuando el sensor solar detecta **mucha** luz (más del 95 %).
- Mientras la luz está encendida, la compostera gira 2 segundos y luego descansa 5 segundos. Esto se repite.
- Cuando quitas la luz, se detiene.
hint~

```blocks
basic.forever(function () {
    // @highlight
    while (fwdSensors.solar1.isPastThreshold(95, fwdEnums.OverUnder.Over)) {
        fwdMotors.setSpeed(fwdBase.leftServo, 50)
        basic.pause(2000)
        fwdMotors.setSpeed(fwdBase.leftServo, 0)
        basic.pause(5000)
    }
})
```

## Usar: paso 4

El código usa dos **bucles**. Un bucle hace que el código se ejecute más de una vez. ¿Puedes encontrar los dos?

~hint ¡Cuéntame más!
- ``||basic:para siempre||`` se ejecuta todo el tiempo. Revisa la luz del sol una y otra vez.
- ``||loops:mientras||`` repite el código de adentro **mientras** algo sea verdadero. Aquí, gira la compostera mientras haya mucha luz del sol.
hint~

```blocks
// @highlight
basic.forever(function () {
    // @highlight
    while (fwdSensors.solar1.isPastThreshold(95, fwdEnums.OverUnder.Over)) {
        fwdMotors.setSpeed(fwdBase.leftServo, 50)
        basic.pause(2000)
        fwdMotors.setSpeed(fwdBase.leftServo, 0)
        basic.pause(5000)
    }
})
```

## Usar: paso 5

¿Cuánto le cabe a tu compostera?

Usa una regla para medir el **largo**, el **ancho** y el **alto** del interior de tu compostera en centímetros. Luego calcula su **volumen**.

~hint ¡Cuéntame más!
- Volumen = largo × ancho × alto
- Tu respuesta está en **centímetros cúbicos** (cm³).
- 1 cm³ contiene la misma cantidad que 1 mililitro (mL).
hint~

## Usar: paso 6

Tu grupo tiene **720 mL** de restos de comida para compostar.

- ¿Cuántas composteras como la tuya necesitarías?
- ¿Y si construyeras una sola compostera **grande**? ¿Qué largo, ancho y alto podría tener?

~hint ¡Cuéntame más!
- Número de composteras: divide 720 entre el volumen de tu compostera. ¡Redondea hacia arriba!
- Una compostera grande: elige un largo y un ancho, como 10 cm y 6 cm. Entonces el alto = 720 ÷ (10 × 6) = 12 cm.
- Comprueba: 10 × 6 × 12 = 720. ¡Hay muchas respuestas correctas!
hint~

## Punto de control: ¡Lo lograste! @showdialog

¡Tu compostera giratoria funciona!

**Piensa:** ¿Por qué es bueno para el planeta compostar los restos de comida en lugar de tirarlos?

Puedes detenerte aquí. O haz clic en **Siguiente** para pasar a la **Parte 2: Modificar**.

## Parte 2: Modificar @showdialog

Ahora vas a cambiar el código para aprender cómo funciona.

Después de cada cambio, haz clic en `|Descargar|` y prueba tu compostera.

## Modificar: paso 1

Cambia el **95** en ``||fwdSensors:solar1 está por encima de 95 %||`` por **50**. Descarga y prueba con y sin la linterna.

¿Qué cambia?

~hint ¡Cuéntame más!
- Este número se llama el **umbral**. Decide cuánta luz es suficiente.
- Con un umbral más bajo, la compostera gira aunque haya menos luz.
- ¡Podría girar hasta con las luces del salón encendidas!
hint~

```blocks
basic.forever(function () {
    // @highlight
    while (fwdSensors.solar1.isPastThreshold(50, fwdEnums.OverUnder.Over)) {
        fwdMotors.setSpeed(fwdBase.leftServo, 50)
        basic.pause(2000)
        fwdMotors.setSpeed(fwdBase.leftServo, 0)
        basic.pause(5000)
    }
})
```

## Modificar: paso 2

Regresa el umbral a **95**.

```blocks
basic.forever(function () {
    // @highlight
    while (fwdSensors.solar1.isPastThreshold(95, fwdEnums.OverUnder.Over)) {
        fwdMotors.setSpeed(fwdBase.leftServo, 50)
        basic.pause(2000)
        fwdMotors.setSpeed(fwdBase.leftServo, 0)
        basic.pause(5000)
    }
})
```

## Modificar: paso 3

Busca los dos bloques ``||fwdMotors:establecer leftServo a||``. ¿Cuál pone en marcha la compostera? ¿Cuál la detiene?

Cambia **50** por **100**. Luego prueba **-50**. ¿Qué pasa?

~hint ¡Cuéntame más!
- **50 %** pone en marcha la compostera. **0 %** la detiene.
- **100 %** la hace girar más rápido.
- ¡Un signo menos, como **-50 %**, la hace girar hacia el **otro lado**!
hint~

```blocks
basic.forever(function () {
    while (fwdSensors.solar1.isPastThreshold(95, fwdEnums.OverUnder.Over)) {
        // @highlight
        fwdMotors.setSpeed(fwdBase.leftServo, 100)
        basic.pause(2000)
        // @highlight
        fwdMotors.setSpeed(fwdBase.leftServo, 0)
        basic.pause(5000)
    }
})
```

## Modificar: paso 4

Los dos bloques ``||basic:pausa||`` controlan **cuánto tiempo** gira la compostera y cuánto tiempo descansa. 1000 ms son 1 segundo.

Una compostera tiene que girar lo suficiente para revolver los restos, pero girar demasiado seguido desperdicia energía. Haz una investigación rápida: ¿cada cuánto se debe girar una compostera giratoria? Cambia los números de las pausas según lo que aprendas.

~hint ¡Cuéntame más!
- La primera pausa es cuánto tiempo **gira** la compostera.
- La segunda pausa es cuánto tiempo **descansa**.
- ¡Una compostera real podría descansar horas o días! Para probar, usa números pequeños para no esperar demasiado.
hint~

```blocks
basic.forever(function () {
    while (fwdSensors.solar1.isPastThreshold(95, fwdEnums.OverUnder.Over)) {
        fwdMotors.setSpeed(fwdBase.leftServo, 50)
        // @highlight
        basic.pause(3000)
        fwdMotors.setSpeed(fwdBase.leftServo, 0)
        // @highlight
        basic.pause(10000)
    }
})
```

## ¡Hora del reto! @showdialog

**Reto:** Mostremos en la pantalla del micro:bit lo que está haciendo la compostera.

Queremos:

- un símbolo de **girar** mientras la compostera gira
- un símbolo de **descanso** mientras espera

## Reto: paso 1

Abre ``||basic:Básico||``. Arrastra un bloque ``||basic:mostrar LEDs||`` **debajo** del bloque que pone en marcha la compostera.

Dibuja un símbolo que para ti signifique "girar", como una rueda.

~hint ¡Cuéntame más!
- Haz clic en los cuadros para encender y apagar las luces.
- El ejemplo muestra un círculo, como una rueda. ¡El tuyo puede ser diferente!
hint~

```blocks
basic.forever(function () {
    while (fwdSensors.solar1.isPastThreshold(95, fwdEnums.OverUnder.Over)) {
        fwdMotors.setSpeed(fwdBase.leftServo, 50)
        // @highlight
        basic.showLeds(`
            . # # # .
            # . . . #
            # . . . #
            # . . . #
            . # # # .
            `)
        basic.pause(3000)
        fwdMotors.setSpeed(fwdBase.leftServo, 0)
        basic.pause(10000)
    }
})
```

## Reto: paso 2

Arrastra otro bloque ``||basic:mostrar LEDs||`` **debajo** del bloque que detiene la compostera.

Dibuja un símbolo que signifique "descanso".

Descarga y prueba con la linterna. ¿La pantalla cambia cuando la compostera gira y descansa?

```blocks
basic.forever(function () {
    while (fwdSensors.solar1.isPastThreshold(95, fwdEnums.OverUnder.Over)) {
        fwdMotors.setSpeed(fwdBase.leftServo, 50)
        basic.showLeds(`
            . # # # .
            # . . . #
            # . . . #
            # . . . #
            . # # # .
            `)
        basic.pause(3000)
        fwdMotors.setSpeed(fwdBase.leftServo, 0)
        // @highlight
        basic.showLeds(`
            . . . . .
            . . . . .
            # # # # #
            . . . . .
            . . . . .
            `)
        basic.pause(10000)
    }
})
```

## Punto de control: ¡Excelente trabajo! @showdialog

¡Ahora tu compostera giratoria muestra lo que está haciendo!

**Piensa:** ¿Por qué es útil que una máquina les muestre a las personas lo que está haciendo?

Puedes detenerte aquí. O haz clic en **Siguiente** para pasar a la **Parte 3: Crear**.

## Parte 3: Crear @showdialog

¡Ahora te toca a ti!

**Reto:** ¿Cómo podría funcionar todavía mejor tu compostera giratoria? Agrega tu propia idea al código.

Esta vez no hay pasos. Prueba tu idea, ponla a prueba y cámbiala. Haz clic en el foco si necesitas ideas.

## Crear

Agrega tu propia idea a la compostera giratoria. Descárgala y pruébala.

~hint ¿Necesitas ideas?
- Cuenta cuántas veces gira la compostera. Presiona **A** para mostrar la cuenta.
- Toca un sonido cuando la compostera empiece a girar.
- Presiona **B** para mostrar el nivel de luz del sensor solar.
- Gírala hacia un lado y luego hacia el otro, para revolver mejor los restos.
hint~

## Reflexión @showdialog

Piensa en tu proyecto:

- ¿Cuál fue un reto? ¿Cómo lo resolviste?
- ¿Qué te gustaría aprender más a fondo?

## ¡Terminaste! @showdialog

¡Excelente trabajo! Ya terminaste el tutorial.

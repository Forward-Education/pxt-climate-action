# Luces de playa seguras para las tortugas

```package
fwd-climate-action=github:Forward-Education/pxt-climate-action#v2.1.1
```

```template
// Revisa el nivel de luz una y otra vez.
basic.forever(function () {
    // Si está oscuro, enciende los LED en rojo. Si no, apágalos.
    if (fwdSensors.solar1.lightLevel() <= 40) {
        fwdLights.ledRing1.setAllPixelsColor(0xff0000)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0x000000)
    }
})
```

## ¡Te damos la bienvenida! @showdialog

Las crías de tortuga marina encuentran el océano arrastrándose hacia el horizonte más brillante. En una playa natural, es la luz de la luna sobre el agua. Las luces brillantes de edificios y calles pueden llevarlas en la dirección equivocada.

Hoy vas a programar una **luz de playa segura para las tortugas**. Solo se enciende cuando está oscuro, y usa luz roja que las tortugas casi no pueden ver.

Construye tu luz de playa antes de empezar.

![Luz de playa segura para las tortugas](https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/gr68-turtles-projectrender.webp)

## Tres partes @showdialog

Este tutorial tiene tres partes:

1. **Usar:** Tu código está listo. Haz que tu luz de playa funcione.
2. **Modificar:** Cambia el código para tener más control sobre la luz.
3. **Crear:** Inventa algo nuevo por tu cuenta.

Puedes detenerte después de cualquier parte. Tu trabajo queda guardado.

## Prepárate @showdialog

Enciende tu placa de conexiones (Breakout Board). Conecta tu micro:bit a tu computadora.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/pluganim.webp" width="400">

## Empareja tu micro:bit @showdialog

Haz clic en los tres puntos junto al botón `|Descargar|`. Haz clic en **Conectar dispositivo**. Sigue los pasos para emparejar tu micro:bit.

![Empareja tu micro:bit](https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/DownloadButtonGIF.webp)

## Descargar

Haz clic en `|Descargar|` para enviar el código inicial a tu micro:bit.

## Parte 1: Usar @showdialog

El código de tu luz de playa ya está en el espacio de trabajo. Veamos cómo funciona.

Haz clic en **¡Cuéntame más!** para obtener más información, y en el foco para obtener ayuda con el código.

## Usar: paso 1

Observa tu luz de playa. ¿Puedes nombrar todas sus partes?

~hint ¡Cuéntame más!
- **Bloques de construcción:** una base, tres marcos medianos blancos, dos marcos pequeños, un círculo, dos conectores cúbicos y dos conectores espalda con espalda.
- **Electrónica:** un micro:bit, una placa de conexiones con batería, un anillo de luces y un sensor solar.
- **Cables:** uno corto y uno largo.
hint~

## Usar: paso 2

¿Qué hace cada parte? ¿Cómo trabajan juntas las partes?

~hint ¡Cuéntame más!
- El **micro:bit** es el cerebro. Guarda el código que le dice a la luz qué hacer.
- La **placa de conexiones** es la columna vertebral. Lleva los mensajes entre el micro:bit, el sensor y los LED.
- El **sensor solar** es un órgano de los sentidos, como tus ojos. Mide qué tan brillante está.
- El **anillo de luces** es como una extremidad. Actúa según las instrucciones del micro:bit.
- Los **bloques de construcción** son el esqueleto. Mantienen todo en su lugar.
- La **batería** es el corazón. Le da energía a la luz cuando no está conectada a una computadora.
hint~

## Usar: paso 3

Lee el código en tu espacio de trabajo.

¿Cuándo crees que se encenderá la luz? ¿Cuándo se apagará?

## Usar: paso 4

Prueba tu predicción. Cubre el sensor solar con tu mano para que esté oscuro, como de noche. Luego quita la mano.

¿Qué pasa?

~hint ¡Cuéntame más!
- Cuando el sensor está cubierto, los LED se ponen rojos. Cuando está descubierto, se apagan.
- La luz se controla con una **instrucción condicional**. Una condicional es una regla de "si, entonces". Le dice al micro:bit qué hacer en distintas situaciones.
hint~

## Usar: paso 5

Encuentra la instrucción condicional en tu código. ¿Qué regla usa el micro:bit para decidir cuándo encender la luz?

~hint ¡Cuéntame más!
- El micro:bit enciende la luz cuando el nivel de luz es **40 % o menos**.
- ``||fwdSensors:nivel de luz de solar1 (%)||`` ≤ 40 es una **expresión booleana**. Siempre es verdadera o falsa.
- Si es verdadera, se ejecuta el código debajo de **si**. Si es falsa, se ejecuta el código debajo de ``||logic:si no||``.
hint~

```blocks
basic.forever(function () {
    // @highlight
    if (fwdSensors.solar1.lightLevel() <= 40) {
        fwdLights.ledRing1.setAllPixelsColor(0xff0000)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0x000000)
    }
})
```

## Usar: paso 6

¿Qué hace que esta luz sea "segura para las tortugas"? Piensa en la construcción y en el código.

~hint ¡Cuéntame más!
- Los marcos blancos mantienen la luz cerca del suelo.
- El círculo y los marcos pequeños dirigen la luz hacia abajo, para que no se disperse.
- A las tortugas marinas les cuesta ver la luz roja.
- La condicional se asegura de que la luz solo se encienda cuando está oscuro.
hint~

## Usar: paso 7

Desconecta tu luz de la computadora. Llévala a distintos lugares del salón.

¿Cómo responde la luz? ¿Alguna vez se enciende cuando no lo esperas?

## Punto de control: ¡Lo lograste! @showdialog

¡Tu luz de playa segura para las tortugas funciona!

**Piensa:** ¿En qué lugar de tu comunidad podría ayudar una luz como esta?

Puedes detenerte aquí. O haz clic en **Siguiente** para pasar a la **Parte 2: Modificar**.

## Parte 2: Modificar @showdialog

Ahora vas a cambiar el código para tener más control sobre la luz.

Después de cada cambio, haz clic en `|Descargar|` y prueba tu luz.

## Modificar: paso 1

¿Tu luz se enciende con demasiada facilidad, o no lo suficiente?

Cambia el **40** en ``||fwdSensors:nivel de luz de solar1 (%)||`` ≤ 40 por otro número. Descarga tu código y pruébalo.

~hint ¡Cuéntame más!
- ``||logic:≤||`` es un **operador de comparación**. Compara dos números.
- Un número más bajo significa que el salón tiene que estar más oscuro para que se encienda la luz.
- Elige un número que funcione bien en tu salón. Los ejemplos de abajo mantienen el 40.
hint~

```blocks
basic.forever(function () {
    // @highlight
    if (fwdSensors.solar1.lightLevel() <= 40) {
        fwdLights.ledRing1.setAllPixelsColor(0xff0000)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0x000000)
    }
})
```

## Modificar: paso 2

Las luces seguras para las tortugas no tienen que ser rojas. Cualquier color con una longitud de onda larga funciona, como el **naranja** o el **ámbar**.

Haz clic en el color rojo del primer bloque ``||fwdLights:establecer todos los píxeles de ledRing1 a||``. Elige naranja o ámbar.

~hint ¡Cuéntame más!
- Deja el segundo bloque en negro. Es el que apaga la luz.
- Los ejemplos de abajo usan naranja.
hint~

```blocks
basic.forever(function () {
    if (fwdSensors.solar1.lightLevel() <= 40) {
        // @highlight
        fwdLights.ledRing1.setAllPixelsColor(0xff8000)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0x000000)
    }
})
```

## Modificar: paso 3

Las luces de playa solo deben ser tan brillantes como sea necesario.

Abre ``||fwdLights:Luces||``. Arrastra ``||fwdLights:establecer brillo de ledRing1 a||`` dentro de ``||basic:al iniciar||``. Prueba distintos números del 1 al 10.

~hint ¡Cuéntame más!
- **10** es el más brillante. **1** es el más tenue.
- ``||basic:al iniciar||`` se ejecuta una sola vez, cuando empieza el programa. Es suficiente para ajustar el brillo.
hint~

```blocks
// @highlight
fwdLights.ledRing1.setBrightness(7)
basic.forever(function () {
    if (fwdSensors.solar1.lightLevel() <= 40) {
        fwdLights.ledRing1.setAllPixelsColor(0xff8000)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0x000000)
    }
})
```

## Modificar: paso 4

Ahora mismo la luz está completamente encendida o apagada. Agreguemos un ajuste más tenue para el atardecer, cuando solo está un poco oscuro.

Haz clic en el **+** en la parte de abajo del bloque ``||logic:si entonces si no||``. Esto agrega un **si no, si** con una nueva condición.

```blocks
fwdLights.ledRing1.setBrightness(7)
basic.forever(function () {
    if (fwdSensors.solar1.lightLevel() <= 40) {
        fwdLights.ledRing1.setAllPixelsColor(0xff8000)
    } else if (false) {

    } else {
        fwdLights.ledRing1.setAllPixelsColor(0x000000)
    }
})
```

## Modificar: paso 5

El atardecer es cuando el nivel de luz es **más de 40 %** y **80 % o menos**. Construye esa regla en el espacio del **si no, si**.

Usa un bloque ``||logic:y||`` de ``||logic:Lógica||``. Pon una comparación a cada lado, con un bloque ``||fwdSensors:nivel de luz de solar1 (%)||`` en cada una.

~hint ¡Cuéntame más!
- Es una **condicional compuesta**. ``||logic:y||`` significa que **las dos** partes deben ser verdaderas.
- Revisa el foco si te atoras.
hint~

```blocks
fwdLights.ledRing1.setBrightness(7)
basic.forever(function () {
    if (fwdSensors.solar1.lightLevel() <= 40) {
        fwdLights.ledRing1.setAllPixelsColor(0xff8000)
    } else if (fwdSensors.solar1.lightLevel() > 40 && fwdSensors.solar1.lightLevel() <= 80) {

    } else {
        fwdLights.ledRing1.setAllPixelsColor(0x000000)
    }
})
```

## Modificar: paso 6

Al atardecer, solo deben encenderse dos LED.

Arrastra dos bloques ``||fwdLights:establecer píxel de ledRing1||`` dentro del **si no, si**. Pon uno en el píxel **1** y el otro en el píxel **5**, los dos en naranja.

~hint ¡Cuéntame más!
- ``||fwdLights:establecer píxel de ledRing1||`` cambia **un** LED. Los LED están numerados del 1 al 8 alrededor del anillo.
- ``||fwdLights:establecer todos los píxeles de ledRing1 a||`` los cambia **todos** a la vez.
hint~

```blocks
fwdLights.ledRing1.setBrightness(7)
basic.forever(function () {
    if (fwdSensors.solar1.lightLevel() <= 40) {
        fwdLights.ledRing1.setAllPixelsColor(0xff8000)
    } else if (fwdSensors.solar1.lightLevel() > 40 && fwdSensors.solar1.lightLevel() <= 80) {
        // @highlight
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel1, 0xff8000)
        // @highlight
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel5, 0xff8000)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0x000000)
    }
})
```

## Modificar: paso 7

Descarga y prueba. Cubre el sensor por completo y luego aleja la mano poco a poco, como cuando sale el sol.

¿Solo quedan encendidos dos LED al atardecer? ¿O se quedan todos encendidos?

~hint ¡Cuéntame más!
- Los bloques ``||fwdLights:establecer píxel de ledRing1||`` solo cambian dos LED. Los otros seis mantienen el color que tenían antes.
- Entonces, si antes estaba completamente oscuro, ¡los ocho se quedan encendidos!
- Para arreglarlo: agrega ``||fwdLights:establecer todos los píxeles de ledRing1 a||`` **negro** arriba en el **si no, si**, antes de los dos bloques de píxel. Así primero se borra el anillo.
hint~

```blocks
fwdLights.ledRing1.setBrightness(7)
basic.forever(function () {
    if (fwdSensors.solar1.lightLevel() <= 40) {
        fwdLights.ledRing1.setAllPixelsColor(0xff8000)
    } else if (fwdSensors.solar1.lightLevel() > 40 && fwdSensors.solar1.lightLevel() <= 80) {
        // @highlight
        fwdLights.ledRing1.setAllPixelsColor(0x000000)
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel1, 0xff8000)
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel5, 0xff8000)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0x000000)
    }
})
```

## Modificar: paso 8

Lee tu condicional de arriba a abajo. ¿Qué hace la luz de noche, al atardecer y durante el día?

~hint ¡Cuéntame más!
- **Noche** (40 % o menos): todos los LED encendidos.
- **Atardecer** (más de 40 % y hasta 80 %): dos LED encendidos.
- **Día** (todo lo demás): todos los LED apagados.
- El micro:bit revisa cada regla en orden y ejecuta la **primera** que sea verdadera.
hint~

## Modificar: paso 9

**Reto:** Agrega un cuarto nivel, para que la luz baje en pasos más pequeños.

Haz clic otra vez en **+** para agregar otro **si no, si**. Cambia los números para que los cuatro niveles cubran todos los niveles de luz. Luego decide qué debe hacer el nuevo nivel. Debe ser **muy** tenue.

~hint ¡Cuéntame más!
- Una forma: la noche es **25 % o menos**, el atardecer es **de 25 % a 50 %** y el final del atardecer es **de 50 % a 75 %**.
- Para una luz muy tenue, podrías encender un solo LED.
- Hay muchas formas de hacerlo. Prueba tu idea y luego compárala con el foco.
hint~

```blocks
fwdLights.ledRing1.setBrightness(7)
basic.forever(function () {
    if (fwdSensors.solar1.lightLevel() <= 25) {
        fwdLights.ledRing1.setAllPixelsColor(0xff8000)
    } else if (fwdSensors.solar1.lightLevel() > 25 && fwdSensors.solar1.lightLevel() <= 50) {
        fwdLights.ledRing1.setAllPixelsColor(0x000000)
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel1, 0xff8000)
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel5, 0xff8000)
    } else if (fwdSensors.solar1.lightLevel() > 50 && fwdSensors.solar1.lightLevel() <= 75) {
        fwdLights.ledRing1.setAllPixelsColor(0x000000)
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel1, 0xff8000)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0x000000)
    }
})
```

## Punto de control: ¡Excelente trabajo! @showdialog

¡Ahora tu luz de playa responde a cuatro niveles de luz diferentes!

**Piensa:** ¿Por qué es mejor para las tortugas tener una luz que baja en pasos, en vez de una que solo está encendida o apagada?

Puedes detenerte aquí. O haz clic en **Siguiente** para pasar a la **Parte 3: Crear**.

## Parte 3: Crear @showdialog

¡Ahora te toca inventar!

**Reto:** Las luces de playa reales muchas veces están encendidas aunque no haya nadie. ¿Cómo podrías hacer que tu luz sea todavía más segura para las tortugas? Agrega tu propia idea al código.

Esta vez no hay pasos. Prueba tus ideas, cámbialas y vuelve a probar. Haz clic en el foco si necesitas ideas.

## Crear

Agrega tu propia idea a la luz de playa. Descárgala y pruébala.

~hint ¿Necesitas ideas?
- **Encender solo cuando hay gente cerca.** Conecta el sensor sonar. Usa ``||fwdSensors:distancia de sonar1 (m)||`` para revisar si alguien está a menos de 0.1 m (10 cm). Pon el código de tu luz **dentro** de esa nueva condicional. Esto se llama una **condicional anidada**.
- Muestra el nivel de luz en la pantalla del micro:bit para elegir mejores números.
- Presiona el botón A para apagar la luz por completo.
- Haz que la luz se encienda poco a poco en vez de encenderse de golpe.
hint~

## Reflexión @showdialog

Piensa en tu proyecto:

- ¿Cuál fue un reto? ¿Cómo lo resolviste?
- ¿Qué te gustaría aprender más a fondo?

## ¡Terminaste! @showdialog

¡Excelente trabajo! Ya terminaste el tutorial.

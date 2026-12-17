# Alumbrado público inteligente

```package
fwd-climate-action=github:Forward-Education/pxt-climate-action#v2.1.1
```

```template
basic.forever(function () {
    basic.showNumber(input.temperature())
    basic.pause(100)
})
basic.forever(function () {
    if (fwdSensors.sonar1.isPastThreshold(0.2, fwdEnums.OverUnder.Under)) {
        fwdLights.ledRing1.setAllPixelsColor(0xffffff)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0x000000)
    }
    basic.pause(100)
})
```

## ¡Te damos la bienvenida! @showdialog

La mayoría de los postes de luz se quedan encendidos toda la noche, aunque no haya nadie cerca. Eso desperdicia mucha energía.

Un **poste de luz inteligente** solo se enciende cuando hay alguien cerca. ¡Hoy vas a programar uno!

Construye tu poste de luz antes de empezar.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/es-smartstreetlight-render.webp" alt="Proyecto de poste de luz inteligente" style="display: block; width: 70%; margin:auto;">

## Tres partes @showdialog

Este tutorial tiene tres partes:

1. **Usar:** Tu código está listo. Haz funcionar tu poste de luz.
2. **Modificar:** Cambia el código para hacerlo tuyo.
3. **Crear:** Diseña un poste de luz para un evento especial.

Puedes detenerte después de cualquier parte. Tu trabajo queda guardado.

## Prepárate @showdialog

Enciende tu placa de conexiones (Breakout Board). Conecta tu micro:bit a tu computadora.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/pluganim.webp" alt="Conecta el micro:bit a un puerto USB de la computadora" style="display: block; width: 40%; margin:auto;">

## Empareja tu micro:bit @showdialog

Haz clic en los tres puntos junto al botón `|Descargar|`. Haz clic en **Conectar dispositivo**. Sigue los pasos para emparejar tu micro:bit.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/pairmicrobitGIF.webp" alt="Empareja tu micro:bit" style="display: block; width: 60%; margin:auto;">

## Descargar

Haz clic en `|Descargar|` para enviar el código a tu micro:bit.

## Parte 1: Usar @showdialog

El código de tu poste de luz está listo. ¡Veamos qué hace!

Haz clic en **¡Cuéntame más!** si necesitas ayuda.

## Usar: paso 1

Mira tu poste de luz. ¿Puedes nombrar todas sus partes?

~hint ¡Cuéntame más!
- El **micro:bit** es el cerebro. Ejecuta el código que le dice al poste de luz qué hacer.
- El **sensor sonar** puede detectar cuando algo está cerca, como una persona o un auto.
- El **anillo de luces** es la luz.
hint~

## Usar: paso 2

¿Por qué crees que nuestro poste de luz tiene un [**sensor sonar**](https://learn.forwardedu.com/sonar-sensor/) (en inglés)?

~hint ¡Cuéntame más!
- ¡Un sensor sonar funciona como un murciélago! Envía un sonido y escucha el eco. Eso le dice qué tan lejos están las cosas.
- Queremos que la luz se encienda cuando se acercan personas o autos.
hint~

## Usar: paso 3

Lee el código de tu área de trabajo de arriba hacia abajo.

¿Qué crees que pasará cuando acerques tu mano al sensor sonar?

## Usar: paso 4

¡Vamos a probarlo!

1. Acerca despacio tu mano al sensor sonar. ¿Qué pasa?
2. Aleja tu mano. ¿Qué pasa?
3. Deja tu mano frente al sensor unos segundos. ¿Qué pasa?

¿Acertaste en tu predicción?

## Usar: paso 5

El poste de luz usa una **instrucción condicional** para decidir **cuándo** encenderse. ¿Puedes encontrarla en el código?

~hint ¡Cuéntame más!
- **Si** algo está a menos de 0.2 m (20 cm), el anillo de luces se enciende.
- **Si no** (si no hay nada cerca), el anillo de luces se apaga.
hint~

```blocks
basic.forever(function () {
    // @highlight
    if (fwdSensors.sonar1.isPastThreshold(0.2, fwdEnums.OverUnder.Under)) {
        fwdLights.ledRing1.setAllPixelsColor(0xffffff)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0x000000)
    }
    basic.pause(100)
})
```

## Usar: paso 6

Mira la pantalla del micro:bit. Muestra la **temperatura** en °C.

En las ciudades reales, los postes de luz inteligentes también pueden compartir información, como el clima, avisos de tráfico o eventos de la comunidad.

```blocks
basic.forever(function () {
    // @highlight
    basic.showNumber(input.temperature())
    basic.pause(100)
})
```

## Punto de control: ¡Lo lograste! @showdialog

¡Tu poste de luz inteligente funciona!

**Piensa:** ¿Cómo ayuda un poste de luz inteligente a ahorrar energía?

Puedes detenerte aquí. O haz clic en **Siguiente** para pasar a la **Parte 2: Modificar**.

## Parte 2: Modificar @showdialog

Ahora vas a cambiar el código para hacer tuyo tu poste de luz.

Después de cada cambio, haz clic en `|Descargar|` y prueba tu poste de luz.

## Modificar: paso 1

Ahora mismo, la luz solo se enciende cuando algo está a menos de **0.2 m** (20 cm).

¿Cómo podrías hacer que detecte cosas que están más **lejos**?

~hint ¡Cuéntame más!
- Cambia el **0.2** en ``||fwdSensors:sonar1 está por debajo de 0.2 m||`` por un número más grande, como **0.5** o **1**.
- ¡No olvides descargar tu nuevo código!
hint~

```blocks
basic.forever(function () {
    // @highlight
    if (fwdSensors.sonar1.isPastThreshold(1, fwdEnums.OverUnder.Under)) {
        fwdLights.ledRing1.setAllPixelsColor(0xffffff)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0x000000)
    }
    basic.pause(100)
})
```

## Modificar: paso 2

Los postes de luz no tienen que ser de un blanco brillante. Algunas ciudades usan colores más cálidos para reducir la **contaminación lumínica**.

Haz clic en el círculo blanco del primer bloque ``||fwdLights:establecer todos los píxeles de ledRing1 a||``. Elige un color nuevo.

~hint ¡Cuéntame más!
- Deja el segundo bloque en negro. Ese es el que apaga la luz.
hint~

```blocks
basic.forever(function () {
    if (fwdSensors.sonar1.isPastThreshold(1, fwdEnums.OverUnder.Under)) {
        // @highlight
        fwdLights.ledRing1.setAllPixelsColor(0xffff00)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0x000000)
    }
    basic.pause(100)
})
```

## Modificar: paso 3

¿Y si tu poste de luz mostrara un mensaje o una imagen en lugar de la temperatura?

Reemplaza ``||basic:mostrar número||`` por ``||basic:mostrar cadena||`` o ``||basic:mostrar ícono||``.

~hint ¡Cuéntame más!
- Cambia solo el bloque que muestra la temperatura. ¡Deja tu código de la luz como está!
- El ejemplo muestra un mensaje. Podrías mostrar un ícono en su lugar.
- El micro:bit no muestra bien los acentos, así que escribe tu mensaje sin acentos.
hint~

```blocks
basic.forever(function () {
    // @highlight
    basic.showString("Hay trafico adelante!")
    basic.pause(100)
})
```

## Punto de control: ¡Excelente trabajo! @showdialog

¡Hiciste tuyo tu poste de luz!

**Piensa:** ¿Qué información sería más útil que compartiera un poste de luz en tu colonia?

Puedes detenerte aquí. O haz clic en **Siguiente** para pasar a la **Parte 3: Crear**.

## Parte 3: Crear @showdialog

Los postes de luz no son solo para la seguridad. ¡También pueden llevar arte y celebración a una ciudad!

**Reto:** Diseña tu poste de luz para celebrar una fiesta o un evento que sea importante para ti.

Esta vez no hay pasos. Prueba tus ideas, ponlas a prueba y cámbialas. Haz clic en el foco si necesitas ideas.

## Crear

Diseña tu poste de luz temático. Descárgalo y pruébalo.

~hint ¿Necesitas ideas?
- Elige un color y un mensaje o ícono que vayan con tu tema.
- Haz clic derecho en tus bloques nuevos y elige **Añadir comentario**. Explica cómo se relacionan con tu tema.
- Decora el poste con papel de construcción y otro material de manualidades.
hint~

## Reflexión @showdialog

Piensa en tu proyecto:

- ¿Qué parte fue difícil? ¿Cómo la resolviste?
- ¿De qué otra forma podrías mejorar tu poste de luz?

## ¡Terminaste! @showdialog

¡Excelente trabajo! Ya terminaste el tutorial.

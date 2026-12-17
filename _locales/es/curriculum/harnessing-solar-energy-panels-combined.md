# Paneles solares

```package
fwd-climate-action=github:Forward-Education/pxt-climate-action#v2.1.1
```

```template
input.onButtonPressed(Button.A, function () {
    fwdMotors.setAngle(fwdBase.rightServo, 0)
})
input.onButtonPressed(Button.B, function () {
    fwdMotors.setAngle(fwdBase.rightServo, 180)
})
input.onLogoEvent(TouchButtonEvent.Pressed, function () {
    fwdMotors.setAngle(fwdBase.rightServo, 90)
})
basic.forever(function () {
    if (fwdSensors.solar1.lightLevel() > 90) {
        basic.showIcon(IconNames.Diamond)
    } else {
        basic.showIcon(IconNames.SmallDiamond)
    }
})
```

```customts
namespace phantomFix {
    fwdMotors.setAngle(fwdBase.rightServo, 0)
}
```

## ¡Te damos la bienvenida! @showdialog

Los paneles solares convierten la luz del sol en electricidad. Producen más electricidad cuando están de frente al sol. Pero el sol se mueve por el cielo todo el día.

Hoy vas a programar un **panel solar** que puedes girar hacia el sol, y luego harás que siga la luz por su cuenta.

Construye tu panel solar antes de empezar.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/ms-solarpanel-render.webp" alt="Proyecto de panel solar" style="display: block; width: 60%; margin:auto;">

## Tres partes @showdialog

Este tutorial tiene tres partes:

1. **Usar:** Tu código está listo. Haz funcionar tu panel solar.
2. **Modificar:** Cambia el código para que el panel siga la luz por su cuenta.
3. **Crear:** Inventa algo nuevo por tu cuenta.

Puedes detenerte después de cualquier parte. Tu trabajo queda guardado.

## Prepárate @showdialog

Enciende tu placa de conexiones (Breakout Board). Conecta tu micro:bit a tu computadora.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/pluganim.webp" style="display: block; width: 40%; margin:auto;">

## Empareja tu micro:bit @showdialog

Haz clic en los tres puntos junto al botón `|Descargar|`. Haz clic en **Conectar dispositivo**. Sigue los pasos para emparejar tu micro:bit.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/pairmicrobitGIF.webp" alt="Empareja tu micro:bit" style="display: block; width: 60%; margin:auto;">

## Descargar

Haz clic en `|Descargar|` para enviar el código inicial a tu micro:bit.

## Parte 1: Usar @showdialog

El código de tu panel solar ya está en el área de trabajo. Descubramos cómo funciona.

1. Sigue las instrucciones en la parte de arriba de la pantalla.
2. Haz clic en **¡Cuéntame más!** para obtener más información.
3. Haz clic en el foco para obtener ayuda con el código.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/tellmore_hintbox_gif.webp" style="display: block; width: 80%; margin:auto;">

## Usar: paso 1

Repasemos los paneles solares. ¿Cómo funcionan?

~hint ¡Cuéntame más!
- Los paneles solares captan la luz del sol y la convierten en electricidad.
- Para funcionar bien, deben estar de frente al sol para absorber la mayor cantidad de luz posible.
hint~

## Usar: paso 2

Mira tu panel solar. ¿Puedes nombrar todas sus partes?

~hint ¡Cuéntame más!
- **Bloques de construcción:** una placa base, tres marcos medianos, dos conectores de cubo y tres conectores de esquina.
- **Electrónica:** un micro:bit, una placa de conexiones, un servomotor de posición y un sensor solar.
- **Cables:** un cable largo.
hint~

## Usar: paso 3

¿Para qué sirve cada parte? ¿Cómo trabajan juntas las partes para formar un panel solar?

~hint ¡Cuéntame más!
- El **micro:bit** es el cerebro. Guarda el código que le dice al panel solar qué hacer.
- La **placa de conexiones** es la columna vertebral. Conecta el micro:bit con las demás partes.
- El **sensor solar** es un órgano de los sentidos. Mide cuánta luz hay.
- El **servomotor de posición** es como una extremidad. Gira el panel hacia el sol.
- Los **bloques de construcción** son el esqueleto. Inclinan el panel hacia el cielo.
hint~

## Usar: paso 4

Primero, probemos el servomotor.

Mira los simuladores a la izquierda, debajo del micro:bit. Presiona el botón de encendido y luego mueve el control deslizante debajo de **rightServo** de izquierda a derecha. ¿Qué pasa?

~hint ¡Cuéntame más!
- Al mover el control deslizante hacia la derecha, el número aumenta y el panel gira en sentido contrario a las manecillas del reloj.
- ¿No encuentras los simuladores? Mira [este video](https://youtu.be/gi5Olzmk2zk) (en inglés).
hint~

## Usar: paso 5

Ahora ajustemos la posición inicial del panel.

Pon tu proyecto frente a ti. El panel solar debe quedar más cerca de ti, con la placa de conexiones detrás.

## Usar: paso 6

Pon el servomotor en **0°** en el simulador. En 0°, el panel solar debe apuntar hacia **tu izquierda**.

Si no es así, quita con cuidado el conector de esquina que sostiene el panel. Vuelve a ponerlo para que el panel apunte hacia la izquierda.

## Usar: paso 7

Ahora probemos el código. ¿Qué crees que pasará cuando presiones **A**? Pruébalo.

~hint ¡Cuéntame más!
- Presionar **A** gira el panel hacia la izquierda (0°).
- El panel ya estaba en 0°, ¡así que no cambia nada!
hint~

```blocks
input.onButtonPressed(Button.A, function () {
    fwdMotors.setAngle(fwdBase.rightServo, 0)
})
```

## Usar: paso 8

¿Qué crees que pasará cuando toques el **logotipo** del micro:bit? Pruébalo.

~hint ¡Cuéntame más!
- Tocar el logotipo gira el panel hacia el frente (90°).
hint~

```blocks
input.onLogoEvent(TouchButtonEvent.Pressed, function () {
    fwdMotors.setAngle(fwdBase.rightServo, 90)
})
```

## Usar: paso 9

¿Qué crees que pasará cuando presiones **B**? Pruébalo.

~hint ¡Cuéntame más!
- Presionar **B** gira el panel hacia la derecha (180°).
- Presionar un botón o tocar el logotipo se llama un **evento**. Cada evento ejecuta su propio código.
hint~

```blocks
input.onButtonPressed(Button.B, function () {
    fwdMotors.setAngle(fwdBase.rightServo, 180)
})
```

## Usar: paso 10

¿Por qué es útil controlar hacia dónde apunta el panel solar?

~hint ¡Cuéntame más!
- El sol se mueve por el cielo durante el día. Sale por una parte del cielo y se pone por otra.
- Girar el panel le permite seguir de frente al sol.
hint~

## Usar: paso 11

Imagina que vas a instalar este panel solar en el techo de tu escuela.

1. ¿Hacia qué dirección apuntarías el dispositivo? Usa lo que sabes sobre cómo se mueve el sol por el cielo.
2. ¿Qué botones presionarías en la mañana, en la tarde y en la noche para que el panel siga de frente al sol? Explica tu razonamiento.

~hint ¡Cuéntame más!
- La Tierra gira sobre su eje, así que el sol **parece** salir por el este y ponerse por el oeste.
- ¿Cómo podrías averiguar dónde está el este?
hint~

## Usar: paso 12

Vamos a probarlo. Sostén una linterna donde estaría el sol al amanecer. Presiona un botón para girar el panel hacia la luz.

¿Cambió algo en el micro:bit cuando el panel quedó de frente a la luz?

~hint ¡Cuéntame más!
- Cuando el panel está de frente a una luz brillante, el diamante en el micro:bit se hace más grande. Eso te dice que el panel está en una buena posición.
hint~

## Usar: paso 13

¿Qué parte del código hace que el diamante cambie de tamaño?

~hint ¡Cuéntame más!
- Una **instrucción condicional** revisa el sensor solar.
- Si el nivel de luz es **mayor que 90 %**, el micro:bit muestra un diamante grande. Si no, muestra un diamante pequeño.
hint~

```blocks
basic.forever(function () {
    // @highlight
    if (fwdSensors.solar1.lightLevel() > 90) {
        basic.showIcon(IconNames.Diamond)
    } else {
        basic.showIcon(IconNames.SmallDiamond)
    }
})
```

## Usar: paso 14

¿Cuáles son las ventajas y las limitaciones de girar el panel solar **a mano** durante el día?

## Punto de control: ¡Lo lograste! @showdialog

¡Tu panel solar funciona!

**Piensa:** ¿Quién tendría que presionar los botones si este panel estuviera en el techo de tu escuela? ¿Es realista?

Puedes detenerte aquí. O haz clic en **Siguiente** para pasar a la **Parte 2: Modificar**.

## Parte 2: Modificar @showdialog

Ahora vas a cambiar el código para que el panel solar pueda seguir la luz por su cuenta.

Después de cada cambio, haz clic en `|Descargar|` y prueba tu panel solar.

## Modificar: paso 1

Cambia el **90** de la condición. Prueba un número más bajo y luego uno más alto. ¿Qué pasa?

~hint ¡Cuéntame más!
- Un número **más alto** significa que el panel necesita **más** luz para mostrar el diamante grande. ¡Con 100, quizás nunca lo veas!
- Un número **más bajo** hace que sea más fácil ver el diamante grande. Si es lo bastante bajo, el diamante grande podría aparecer todo el tiempo.
hint~

```blocks
basic.forever(function () {
    // @highlight
    if (fwdSensors.solar1.lightLevel() > 70) {
        basic.showIcon(IconNames.Diamond)
    } else {
        basic.showIcon(IconNames.SmallDiamond)
    }
})
```

## Modificar: paso 2

Elige el número que mejor funcione para el salón donde estás. ¿Por qué lo elegiste?

## Modificar: paso 3

Tres posiciones fijas son bastante pocas. ¿Y si el panel solar pudiera apuntar a **más** lugares del cielo?

## Modificar: paso 4

Primero, veamos cuánto puede girar el servomotor. Puede ir de **0°** a **270°**.

Cambia el número en ``||fwdMotors:establecer rightServo a||`` debajo de ``||input:al presionarse el botón B||`` a **270**. Descarga y presiona **B**. ¿Qué pasa?

~hint ¡Cuéntame más!
- Ahora el panel gira hacia la parte de atrás del proyecto.
hint~

```blocks
input.onButtonPressed(Button.B, function () {
    // @highlight
    fwdMotors.setAngle(fwdBase.rightServo, 270)
})
```

## Modificar: paso 5

Todavía tenemos solo tres posiciones.

¿Cómo podrías reemplazar el número único en ``||fwdMotors:establecer rightServo a||`` por un bloque que represente muchos números?

## Modificar: paso 6

Una idea es ``||math:escoger al azar||``. Este bloque escoge un número al azar dentro de un rango.

Pon ``||math:escoger al azar de 0 a 270||`` en el bloque de **B**. Descarga y presiona **B** varias veces.

~hint ¡Cuéntame más!
- ``||math:escoger al azar||`` usa todo el rango del servomotor, pero no es práctico.
- ¡Quizás tengas que presionar **B** muchas veces para encontrar un lugar soleado!
hint~

```blocks
input.onButtonPressed(Button.B, function () {
    // @highlight
    fwdMotors.setAngle(fwdBase.rightServo, randint(0, 270))
})
```

## Modificar: paso 7

El sol no se mueve al azar. Se mueve lentamente por el cielo en una sola dirección.

Abre ``||math:Matemática||``. ¿Qué bloque sería mejor para seguir al sol? ¿Por qué?

~hint ¡Cuéntame más!
- ``||math:+||`` o ``||math:-||`` pueden aumentar o disminuir el ángulo poco a poco con el tiempo.
- Eso se parece mucho más al movimiento del sol por el cielo.
- Cuál eliges depende de si empiezas en 0° o en 180°.
hint~

## Modificar: paso 8

Empecemos en 0°. El servomotor no puede bajar de 0°, así que vamos a **sumarle** al ángulo.

Reemplaza ``||math:escoger al azar||`` por un bloque ``||math:+||``.

```blocks
input.onButtonPressed(Button.B, function () {
    // @highlight
    fwdMotors.setAngle(fwdBase.rightServo, 0 + 0)
})
```

## Modificar: paso 9

Cada vez que presionemos **B**, queremos que el panel se mueva 20° desde **donde está ahora**.

Abre ``||fwdMotors:Motores||``. ¿Qué bloque te dice la posición actual del servomotor?

~hint ¡Cuéntame más!
- ``||fwdMotors:ángulo de rightServo (°)||`` te da el ángulo actual del servomotor.
- Funciona como una **variable**: un valor que puede cambiar.
hint~

## Modificar: paso 10

Pon ``||fwdMotors:ángulo de rightServo (°)||`` en el bloque ``||math:+||`` y pon **20** del otro lado.

Descarga tu código y presiona **B** varias veces. Espera unos segundos entre cada vez.

~hint ¡Cuéntame más!
- Ahora cada vez que presionas, se suman 20° a la posición actual del panel.
- Esto es mucho mejor para seguir al sol. Podrías presionar **B** una vez cada hora mientras el sol se mueve.
hint~

```blocks
input.onButtonPressed(Button.B, function () {
    // @highlight
    fwdMotors.setAngle(fwdBase.rightServo, fwdMotors.getAngle(fwdBase.rightServo) + 20)
})
```

## ¡Hora del reto! @showdialog

Nuestro diseño todavía tiene dos limitaciones:

1. Alguien tiene que presionar **B** todo el día. ¿Y si no hay nadie en casa?
2. Después de 180°, el panel empieza a apuntar hacia el suelo. ¡Eso no sirve para captar la luz del sol!

Hagamos que el panel solar:

1. se mueva **automáticamente** cuando no recibe suficiente luz, y
2. se quede dentro de límites seguros.

## Reto: paso 1

No necesitas bloques nuevos para que el panel se mueva por su cuenta. Solo tienes que mover uno que ya tienes.

¿Dónde podrías poner el bloque ``||fwdMotors:establecer rightServo a||`` (con **ángulo de rightServo + 20**) para que el panel gire solo **cuando no recibe suficiente luz**?

Prueba varios lugares y luego revisa el foco.

~hint ¡Cuéntame más!
- Ya tienes una condición que revisa el nivel de luz.
- Si la luz está **por encima** del umbral, aparece el diamante grande. Si no, aparece el diamante pequeño.
- Pon el bloque del servomotor en el **si no**, debajo de ``||basic:mostrar ícono||``.
- Presiona **A** en cualquier momento para regresar el panel a 0°.
hint~

```blocks
basic.forever(function () {
    if (fwdSensors.solar1.lightLevel() > 90) {
        basic.showIcon(IconNames.Diamond)
    } else {
        basic.showIcon(IconNames.SmallDiamond)
        // @highlight
        fwdMotors.setAngle(fwdBase.rightServo, fwdMotors.getAngle(fwdBase.rightServo) + 20)
    }
})
```

## Reto: paso 2

Cambia el **20** del bloque ``||math:+||``. ¿Qué pasa con un número más grande o más pequeño?

~hint ¡Cuéntame más!
- Un número más pequeño significa que el panel revisa la luz más seguido mientras gira.
- ¿Cuáles son las ventajas y desventajas de un número muy pequeño? ¿Y de uno muy grande?
hint~

```blocks
basic.forever(function () {
    if (fwdSensors.solar1.lightLevel() > 90) {
        basic.showIcon(IconNames.Diamond)
    } else {
        basic.showIcon(IconNames.SmallDiamond)
        // @highlight
        fwdMotors.setAngle(fwdBase.rightServo, fwdMotors.getAngle(fwdBase.rightServo) + 10)
    }
})
```

## Reto: paso 3

Ahora agreguemos un límite para que el panel nunca pase de 180°.

Arrastra estos bloques al área de trabajo:

- ``||logic:si entonces||``
- ``||logic:0 < 0||``
- ``||fwdMotors:ángulo de rightServo (°)||``
- ``||fwdMotors:establecer rightServo a||``

Por ahora se verán desvanecidos. No pasa nada.

## Reto: paso 4

¿Cómo podrías armar con estos bloques una condición que regrese el servomotor a **0°** cada vez que pase de **180°**?

Revisa el foco para ver una respuesta posible.

```blocks
basic.forever(function () {
    if (fwdMotors.getAngle(fwdBase.rightServo) > 180) {
        fwdMotors.setAngle(fwdBase.rightServo, 0)
    }
})
```

## Reto: paso 5

¿Dónde debería ir esta nueva condición en tu código?

Prueba varios lugares y luego revisa el foco.

~hint ¡Cuéntame más!
- Ponla justo después del bloque que le suma al ángulo.
- Así, el micro:bit revisa la nueva posición cada vez. Si pasa de 180°, el panel regresa a 0°.
- Esto se llama una **condición anidada**: una condición dentro de otra condición.
hint~

```blocks
basic.forever(function () {
    if (fwdSensors.solar1.lightLevel() > 90) {
        basic.showIcon(IconNames.Diamond)
    } else {
        basic.showIcon(IconNames.SmallDiamond)
        fwdMotors.setAngle(fwdBase.rightServo, fwdMotors.getAngle(fwdBase.rightServo) + 10)
        // @highlight
        if (fwdMotors.getAngle(fwdBase.rightServo) > 180) {
            fwdMotors.setAngle(fwdBase.rightServo, 0)
        }
    }
})
```

## Reto: paso 6

¡Pruébalo! Mueve lentamente una linterna alrededor de tu proyecto, como el sol que se mueve por el cielo.

¿Cómo responde el panel solar?

## Punto de control: ¡Excelente trabajo! @showdialog

¡Ahora tu panel solar sigue la luz por su cuenta!

**Piensa:** ¿Qué le pasaría a tu panel solar en un día nublado?

Puedes detenerte aquí. O haz clic en **Siguiente** para pasar a la **Parte 3: Crear**.

## Parte 3: Crear @showdialog

¡Ahora te toca inventar!

**Reto:** ¿Cómo podría tu panel solar captar todavía más energía, o funcionar mejor en el mundo real? Agrega tu propia idea al código.

Esta vez no hay pasos. Prueba tus ideas, cámbialas y vuelve a probar. Haz clic en el foco si necesitas ideas.

## Crear

Agrega tu propia idea al panel solar. Descárgala y pruébala.

~hint ¿Necesitas ideas?
- Haz que el panel espere un poco entre cada movimiento, para que se mueva despacio como el sol.
- En lugar de regresar de golpe a 0°, haz que el panel se mueva de regreso en el otro sentido.
- Muestra el nivel de luz en la pantalla del micro:bit mientras el panel se mueve.
- Haz que el panel regrese a 0° en la "noche", cuando el nivel de luz sea muy bajo.
hint~

## Reflexión @showdialog

Piensa en tu proyecto:

- ¿Cuál fue un reto? ¿Cómo lo resolviste?
- ¿Qué te gustaría aprender más a fondo?

## ¡Terminaste! @showdialog

¡Excelente trabajo! Ya terminaste el tutorial.

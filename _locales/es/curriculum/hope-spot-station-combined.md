# Estación de monitoreo de un Hope Spot

```package
fwd-climate-action=github:Forward-Education/pxt-climate-action#v2.1.1
radio=radio
```

```template
// El botón A enciende la estación de monitoreo
input.onButtonPressed(Button.A, function () {
    stationOn = true
})
// Función para girar el sensor sonar de 10 en 10 grados
function rotateSensor () {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, angle)
    angle += 10
    if (angle >= 210) {
        angle = 0
    }
}
// El botón B apaga la estación de monitoreo
input.onButtonPressed(Button.B, function () {
    stationOn = false
})
let angle = 0
let stationOn = false
stationOn = false // Asegurarse de que la estación empiece apagada
angle = 0 // Empezar el servomotor en 0 grados
fwdLights.ledRing1.setAllPixelsColor(0x000000)
// Bucle principal para vigilar los barcos
basic.forever(function () {
    // El resto del código solo se ejecuta si stationOn es VERDADERO. Así es como los botones encienden y apagan la estación.
    if (stationOn == true) {
        // Revisar que no haya nada cerca (distancia > 0.1 m)
        if (fwdSensors.sonar1.distance() > 0.1) {
            fwdLights.ledRing1.setAllPixelsColor(0x000000) // Apagar el anillo de luces (zona segura)
            rotateSensor() // Seguir explorando el área
        } else {
            fwdLights.ledRing1.setAllPixelsColor(0xff0000) // Poner el anillo de luces en rojo (zona de peligro)
        }
        basic.pause(100)
    } else {
        fwdBase.rightServo.setEnabled(false) // Apagar el servomotor cuando la estación está apagada
    }
})
```

## ¡Te damos la bienvenida! @showdialog

Los **Hope Spots** ("puntos de esperanza") son zonas del océano muy importantes para la vida marina. Muchos están protegidos, pero los barcos todavía pueden dañarlos al entrar, echar el ancla o contaminar.

Hoy vas a programar una **estación de monitoreo de un Hope Spot** que explora el agua en busca de barcos y envía una advertencia cuando uno se acerca demasiado.

Construye tu estación antes de empezar.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/hs-hopespots-station-render.webp" alt="Estación de monitoreo de un Hope Spot" style="display: block; width: 60%; margin:auto;">

## Tres partes @showdialog

Este tutorial tiene tres partes:

1. **Usar:** Tu código está listo. Pon tu estación a explorar en busca de barcos.
2. **Modificar:** Ajusta la exploración y agrega niveles de advertencia.
3. **Crear:** Inventa algo nuevo por tu cuenta.

Puedes detenerte después de cualquier parte. Tu trabajo queda guardado.

## Prepárate @showdialog

Enciende tu placa de conexiones (Breakout Board). Conecta tu micro:bit a tu computadora.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/pluganim.webp" alt="Conecta el micro:bit a un puerto USB de la computadora" style="display: block; width: 40%; margin:auto;">

## Empareja tu micro:bit @showdialog

Haz clic en los tres puntos junto al botón `|Descargar|`. Haz clic en **Conectar dispositivo**. Sigue los pasos para emparejar tu micro:bit.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/pairmicrobitGIF.webp" alt="Empareja tu micro:bit" style="display: block; width: 60%; margin:auto;">

## Descargar

Haz clic en `|Descargar|` para enviar el código inicial a tu micro:bit.

## Parte 1: Usar @showdialog

El código de tu estación ya está en el área de trabajo. Descubramos cómo funciona.

1. Sigue los pasos en la parte de arriba de la pantalla.
2. Haz clic en **¡Cuéntame más!** para ver más detalles.
3. Haz clic en el foco para obtener ayuda con el código.
4. Haz clic en el globo de diálogo de un bloque para leer su comentario.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/tellmore_hintbox_gif.webp" style="display: block; width: 80%; margin:auto;">

## Usar: paso 1

Mira tu estación. ¿Qué componentes electrónicos puedes encontrar? ¿Cómo crees que funcionan juntos?

~hint ¡Cuéntame más!
- El **servomotor de posición** gira hasta ángulos fijos, entre 0° y 270°.
- El **sensor sonar** mide la distancia enviando ondas de sonido y midiendo cuánto tarda el eco en regresar.
- El **anillo de luces** puede mostrar diferentes colores.
- Estas partes se conectan a la **placa de conexiones** con cables.
- El **micro:bit** guarda el código que le dice a cada parte qué hacer y cuándo.
hint~

## Usar: paso 2

Lee el código del área de trabajo, incluidos los comentarios.

¿Qué predices que pasará cuando ejecutes el programa? ¿Qué partes del código te llevaron a esa predicción?

## Usar: paso 3

Presiona **A** para encender la estación.

¿Se comportó como predijiste? Si no, ¿qué fue diferente? Trata de explicar por qué.

## Usar: paso 4

El servomotor gira el sensor sonar para que pueda explorar el área en busca de barcos. Obsérvalo con atención. ¿Qué ángulos explora?

¿Qué parte del programa controla este movimiento?

~hint ¡Cuéntame más!
- La **función** ``||functions:rotateSensor||`` mueve el sensor sonar al ``||variables:angle||`` (ángulo) actual y luego le suma 10°.
- Cuando el ángulo llega a 210°, regresa a 0° y empieza una nueva exploración.
- ¡También puede ayudar mirar el servomotor en el simulador!
hint~

```blocks
function rotateSensor () {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, angle)
    angle += 10
    if (angle >= 210) {
        angle = 0
    }
}
```

## Usar: paso 5

Una **función** es un grupo de bloques con nombre que puedes ejecutar **llamándola**. ¿En qué parte del código se llama a ``||functions:rotateSensor||``?

~hint ¡Cuéntame más!
- Se llama dentro de una **instrucción condicional** en ``||basic:para siempre||``.
- Solo se ejecuta cuando ``||fwdSensors:distancia de sonar1 (m)||`` es **mayor que 0.1 m**. En otras palabras, el sensor sigue explorando mientras no haya ningún barco cerca.
hint~

```blocks
// @hide
function rotateSensor () {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, angle)
    angle += 10
    if (angle >= 210) {
        angle = 0
    }
}
basic.forever(function () {
    if (stationOn == true) {
        if (fwdSensors.sonar1.distance() > 0.1) {
            fwdLights.ledRing1.setAllPixelsColor(0x000000)
            // @highlight
            rotateSensor()
        } else {
            fwdLights.ledRing1.setAllPixelsColor(0xff0000)
        }
        basic.pause(100)
    } else {
        fwdBase.rightServo.setEnabled(false)
    }
})
```

## Usar: paso 6

Las funciones hacen que el código sea más fácil de leer, y se pueden **reutilizar**.

¿Qué otros proyectos podrían usar una función de exploración como esta?

~hint ¡Cuéntame más!
- Explorar es útil cada vez que necesitas buscar en un rango, como para [seguir la luz del sol con un panel solar](https://learn.forwardedu.com/make-your-solar-panel-look-like-the-real-world-version/) (en inglés).
hint~

## Usar: paso 7

Imagina que un objeto es un barco. Acércalo despacio al sensor sonar mientras la estación explora.

¿Qué pasa? ¿Qué parte del programa lo causa?

~hint ¡Cuéntame más!
- Cuando algo está **a 0.1 m o menos**, el anillo de luces se pone **rojo**.
- El sensor también deja de explorar, así que se queda apuntando al barco.
hint~

```blocks
// @hide
function rotateSensor () {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, angle)
    angle += 10
    if (angle >= 210) {
        angle = 0
    }
}
basic.forever(function () {
    if (stationOn == true) {
        if (fwdSensors.sonar1.distance() > 0.1) {
            fwdLights.ledRing1.setAllPixelsColor(0x000000)
            rotateSensor()
        } else {
            // @highlight
            fwdLights.ledRing1.setAllPixelsColor(0xff0000)
        }
        basic.pause(100)
    } else {
        fwdBase.rightServo.setEnabled(false)
    }
})
```

## Usar: paso 8

Presiona **B** para apagar la estación. ¿Qué le pasa al servomotor?

~hint ¡Cuéntame más!
- Cuando ``||variables:stationOn||`` es falso, el código de la sección **si no** apaga el servomotor.
- Así se ahorra batería mientras la estación no está explorando.
hint~

## Usar: paso 9

Imagina que esta estación está construida sobre una [plataforma petrolera](https://es.wikipedia.org/wiki/Plataforma_petrol%C3%ADfera) antigua que se reutilizó.

¿Por qué las plataformas petroleras antiguas podrían ser valiosas para proteger la vida marina? Haz una investigación rápida para apoyar tu respuesta.

## Punto de control: ¡Lo lograste! @showdialog

¡Tu estación explora en busca de barcos y envía una advertencia cuando uno se acerca demasiado!

**Piensa:** ¿Cómo se podrían usar sistemas como este a gran escala para proteger muchos Hope Spots?

Puedes detenerte aquí. O haz clic en **Siguiente** para pasar a la **Parte 2: Modificar**.

## Parte 2: Modificar @showdialog

Ahora vas a ajustar tu estación y luego agregar advertencias más detalladas.

Después de cada cambio, haz clic en `|Descargar|` y prueba tu estación.

## Modificar: paso 1

Empecemos por cambiar la forma en que explora la función ``||functions:rotateSensor||``.

Cambia el número en ``||variables:cambiar angle por 10||``. Prueba **20** y luego **5**. ¿Cómo cambia el movimiento del sensor?

~hint ¡Cuéntame más!
- Un paso **más grande** explora el área más **rápido**, pero podría no detectar un barco entre un paso y otro.
- Un paso **más pequeño** explora más **despacio**, pero de forma más **completa**.
- ¿Cuál elegirías para una estación real? ¿Por qué?
hint~

```blocks
function rotateSensor () {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, angle)
    // @highlight
    angle += 20
    if (angle >= 210) {
        angle = 0
    }
}
```

## Modificar: paso 2

Ahora mismo, la exploración regresa a 0° cuando llega a **210°**. Prueba algunos límites superiores diferentes.

¿Cómo afecta cada cambio a la exploración? ¿Qué límite querrías para una estación real?

~hint ¡Cuéntame más!
- Un límite **más grande** hace que la exploración cubra un área **más amplia**. Uno más pequeño la reduce.
- El servomotor de posición puede girar hasta **270°**. Para cubrir la mayor parte posible del Hope Spot, prueba **270**.
hint~

```blocks
function rotateSensor () {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, angle)
    angle += 20
    // @highlight
    if (angle >= 270) {
        angle = 0
    }
}
```

## Modificar: paso 3

Ahora cambia la distancia de detección. En la **instrucción condicional** principal, cambia el **0.1** en ``||fwdSensors:distancia de sonar1 (m)||`` **> 0.1**.

Prueba algunos valores. ¿Cuál funciona mejor?

~hint ¡Cuéntame más!
- Un número **más grande** advierte sobre los barcos cuando todavía están más lejos.
- ¿Cuál es la desventaja de advertir demasiado pronto, o demasiado tarde?
hint~

```blocks
// @hide
function rotateSensor () {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, angle)
    angle += 20
    if (angle >= 270) {
        angle = 0
    }
}
basic.forever(function () {
    if (stationOn == true) {
        // @highlight
        if (fwdSensors.sonar1.distance() > 0.3) {
            fwdLights.ledRing1.setAllPixelsColor(0x000000)
            rotateSensor()
        } else {
            fwdLights.ledRing1.setAllPixelsColor(0xff0000)
        }
        basic.pause(100)
    } else {
        fwdBase.rightServo.setEnabled(false)
    }
})
```

## ¡Hora del reto! @showdialog

Ya ajustaste la función ``||functions:rotateSensor||`` y la distancia de detección.

Ahora mejoremos la estación con **advertencias más detalladas**.

## Reto: paso 1

Ahora mismo, el anillo de luces está apagado o en rojo. ¿Puedes agregar un nivel de **precaución**?

- **Apagado:** distancia segura
- **Amarillo:** precaución (se está acercando)
- **Rojo:** peligro (muy cerca)

Primero inténtalo por tu cuenta y luego pasa al siguiente paso para revisar.

## Reto: paso 2

Haz clic en el **+** en la parte de abajo del bloque **si** principal para agregar un **si no, si**. Luego arma tres zonas:

- **Apagado** cuando la distancia es mayor que **1 m**
- **Amarillo** cuando es mayor que **0.1 m** y hasta **1 m**
- **Rojo** cuando es de **0.1 m** o menos

Sigue llamando a ``||functions:rotateSensor||`` en las zonas apagada y amarilla, para que la estación siga explorando. Ajusta las distancias según tu estación.

~hint ¡Cuéntame más!
- La zona amarilla usa una **condición compuesta** con ``||logic:y||``: las dos partes tienen que ser verdaderas.
hint~

```blocks
// @hide
function rotateSensor () {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, angle)
    angle += 20
    if (angle >= 270) {
        angle = 0
    }
}
basic.forever(function () {
    if (stationOn == true) {
        if (fwdSensors.sonar1.distance() > 1) {
            fwdLights.ledRing1.setAllPixelsColor(0x000000)
            rotateSensor()
        } else if (fwdSensors.sonar1.distance() > 0.1 && fwdSensors.sonar1.distance() <= 1) {
            // @highlight
            fwdLights.ledRing1.setAllPixelsColor(0xffff00)
            rotateSensor()
        } else {
            fwdLights.ledRing1.setAllPixelsColor(0xff0000)
        }
        basic.pause(100)
    } else {
        fwdBase.rightServo.setEnabled(false)
    }
})
```

## Reto: paso 3

¡Hora de probar! Descarga tu código y luego desconecta tu estación.

Usa objetos como "barcos" a diferentes distancias y ángulos. ¿El anillo de luces se pone amarillo cuando un barco se acerca, y luego rojo cuando está muy cerca?

Ajusta tus distancias hasta que cada zona funcione como quieres.

## Punto de control: ¡Excelente trabajo! @showdialog

¡Ahora tu estación tiene tres niveles de advertencia!

**Piensa:** ¿Por qué es útil advertir a los barcos con tiempo, antes de que lleguen a la zona de peligro?

Puedes detenerte aquí. O haz clic en **Siguiente** para pasar a la **Parte 3: Crear**.

## Parte 3: Crear @showdialog

¡Ahora te toca inventar!

**Reto:** ¿Cómo podría tu estación proteger todavía mejor su Hope Spot? Agrega tu propia idea al código.

Esta vez no hay pasos. Prueba tus ideas, cámbialas y vuelve a probar. Haz clic en el foco si necesitas ideas.

## Crear

Agrega tu propia idea a tu estación. Descárgala y pruébala.

~hint ¿Necesitas ideas?
- **Alertas por radio:** usa bloques de ``||radio:Radio||`` para enviar una alerta a un segundo micro:bit en una "base de patrullaje" cuando un barco entre a la zona de peligro.
- **Alarma de sonido:** toca un sonido de advertencia cuando un barco esté en la zona roja.
- **Contador de barcos:** cuenta cuántos barcos han entrado a la zona de peligro y muestra el total en el micro:bit.
- **Exploración más inteligente:** haz que el sensor vaya de un lado a otro, en lugar de regresar de golpe a 0°.
hint~

## Reflexión @showdialog

Piensa en tu proyecto:

- ¿Cuál fue un reto? ¿Cómo lo superaste?
- ¿Cómo podrían sistemas como este ayudar a proteger los Hope Spots de todo el mundo?
- ¿Qué te gustaría aprender más a fondo?

## ¡Terminaste! @showdialog

¡Excelente trabajo! Ya terminaste el tutorial.

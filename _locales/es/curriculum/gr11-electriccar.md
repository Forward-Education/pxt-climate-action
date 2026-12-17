# Vehículos eléctricos autónomos del futuro

```package
fwd-climate-action=github:Forward-Education/pxt-climate-action#v2.1.1
```

```template
input.onButtonPressed(Button.A, function () {
    IsDrivingEnabled = true
})
input.onButtonPressed(Button.B, function () {
    IsDrivingEnabled = false
})
let IsDrivingEnabled = false
fwdMotors.setupDriving(fwdBase.leftServo, fwdBase.rightServo)
basic.forever(function () {
    if (IsDrivingEnabled) {
        if (fwdSensors.sonar1.isPastThreshold(0.5, fwdEnums.OverUnder.Under)) {
            fwdMotors.driveTimed(50, 50, 500)
        } else {
            fwdMotors.drive(50, -50)
        }
    } else {
        fwdMotors.stop()
    }
})
```

## ¡Te damos la bienvenida! @showdialog

Los vehículos eléctricos están reemplazando a los autos de gasolina, y muchos ya pueden esquivar obstáculos por sí solos. Usan sensores para ver el camino y una computadora para decidir qué hacer.

Hoy vas a programar un **vehículo eléctrico autónomo** que se maneja solo y esquiva obstáculos.

Construye tu vehículo eléctrico antes de empezar.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/gr11-electriccar-render.png" alt="Proyecto de vehículo eléctrico" style="display: block; width: 60%; margin:auto;">

## Tres partes @showdialog

Este tutorial tiene tres partes:

1. **Usar:** Tu código está listo. Pon tu vehículo en marcha.
2. **Modificar:** Ajusta y mejora la forma en que tu vehículo esquiva obstáculos.
3. **Crear:** Inventa algo nuevo por tu cuenta.

Puedes detenerte después de cualquier parte. Tu trabajo queda guardado.

## Prepárate @showdialog

Enciende tu placa de conexiones (Breakout Board). Conecta tu micro:bit a tu computadora.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/pluganim.webp" style="display: block; width: 50%; margin:auto;">

## Empareja tu micro:bit @showdialog

Haz clic en los tres puntos junto al botón `|Descargar|`. Haz clic en **Conectar dispositivo**. Sigue los pasos para emparejar tu micro:bit.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/pairmicrobitGIF.webp" alt="Empareja tu micro:bit" style="display: block; width: 60%; margin:auto;">

## Descargar

Haz clic en `|Descargar|` para enviar el código inicial a tu micro:bit.

## Parte 1: Usar @showdialog

El código de tu vehículo ya está en el espacio de trabajo. Veamos cómo funciona.

1. Sigue las instrucciones en la parte superior de la pantalla.
2. Haz clic en **¡Cuéntame más!** para obtener más información.
3. Haz clic en el foco para obtener ayuda con el código.

## Usar: paso 1

Observa tu vehículo. ¿Qué parte funciona como la **unidad de control electrónico** de un auto, el "cerebro" que toma las decisiones?

~hint ¡Cuéntame más!
- El **micro:bit** es el cerebro. Ejecuta el código y toma decisiones, como la unidad de control electrónico de un vehículo real.
hint~

## Usar: paso 2

¿Qué parte funciona como la **batería** de un vehículo eléctrico? ¿Qué parte funciona como sus **sensores ultrasónicos**?

~hint ¡Cuéntame más!
- La **placa de conexiones** tiene una batería integrada. Le da energía a todo el proyecto, como la batería de un vehículo le da energía a todo, desde los motores hasta las luces.
- El **sensor sonar** funciona como los sensores ultrasónicos de los vehículos reales. Detecta obstáculos para que el vehículo pueda evitar choques.
hint~

## Usar: paso 3

Observa el código. ¿Por qué crees que usamos la variable ``||variables:IsDrivingEnabled||``? ¿Qué podría pasar sin ella?

~hint ¡Cuéntame más!
- ``||variables:IsDrivingEnabled||`` funciona como un interruptor de encendido y apagado para manejar.
- Sin ella, el vehículo empezaría a moverse en cuanto se encendiera la placa de conexiones, y seguiría hasta que la apagaras.
hint~

## Usar: paso 4

¿Qué crees que pasará cuando presiones **A**? ¿Y **B**?

~hint ¡Cuéntame más!
- **A** activa el manejo, como cuando pisas el acelerador.
- **B** desactiva el manejo, como cuando pisas el freno.
- Justo por eso creamos ``||variables:IsDrivingEnabled||``: para controlar cuándo se mueve el vehículo.
hint~

```blocks
input.onButtonPressed(Button.A, function () {
    IsDrivingEnabled = true
})
input.onButtonPressed(Button.B, function () {
    IsDrivingEnabled = false
})
```

## Usar: paso 5

Observa el código en ``||basic:para siempre||``. ¿Qué crees que va a hacer?

Haz una predicción. Luego desconecta tu vehículo, ponlo en el piso y presiona **A**. Presiona **B** para detenerlo.

```blocks
basic.forever(function () {
    if (IsDrivingEnabled) {
        if (fwdSensors.sonar1.isPastThreshold(0.5, fwdEnums.OverUnder.Under)) {
            fwdMotors.driveTimed(50, 50, 500)
        } else {
            fwdMotors.drive(50, -50)
        }
    } else {
        fwdMotors.stop()
    }
})
```

## Usar: paso 6

Encuentra ``||fwdSensors:sonar1 está por debajo de 0.5 m||`` en el código. ¿Qué significa para tu vehículo?

~hint ¡Cuéntame más!
- El sensor sonar revisa si hay algo a **menos de 0.5 m** (50 cm).
- Es una **expresión booleana**: es verdadera o falsa.
- Si es verdadera, se ejecuta el código debajo de **si**. Si es falsa, se ejecuta el código debajo de **si no**.
hint~

```blocks
basic.forever(function () {
    // @highlight
    if (fwdSensors.sonar1.isPastThreshold(0.5, fwdEnums.OverUnder.Under)) {
        fwdMotors.driveTimed(50, 50, 500)
    } else {
        fwdMotors.drive(50, -50)
    }
})
```

## Usar: paso 7

¿Qué hace el vehículo cuando hay algo en su camino? ¿Qué hace cuando el camino está libre?

~hint ¡Cuéntame más!
- **Camino libre:** ``||fwdMotors:empezar a conducir izquierdo a 50 % derecho a -50 %||`` hace que el vehículo avance y siga avanzando, mientras el sonar sigue revisando.
- **Obstáculo:** ``||fwdMotors:establecer izquierdo a 50 % y derecho a 50 % durante 500 ms||`` hace que el vehículo gire a la derecha durante medio segundo, y luego el bucle vuelve a revisar.
- Los motores izquierdo y derecho apuntan en direcciones opuestas. Por eso "avanzar" usa un número positivo y uno negativo.
hint~

## Usar: paso 8

¡Vamos a probarlo! Prepara algunos obstáculos, como libros, cajas o una pared. Haz que tu vehículo avance hacia ellos varias veces.

Regresa aquí cuando termines.

## Usar: paso 9

¡Bienvenida o bienvenido de nuevo!

- ¿Qué obstáculos usaste?
- ¿Qué tan bien los esquivó tu vehículo?
- ¿Cuándo se atoró o chocó con algo?
- ¿Cómo podrías mejorarlo?

## Punto de control: ¡Lo lograste! @showdialog

¡Tu vehículo autónomo se maneja solo!

**Piensa:** ¿Qué tendría que poder manejar un vehículo autónomo real que el tuyo todavía no puede?

Puedes detenerte aquí. O haz clic en **Siguiente** para pasar a la **Parte 2: Modificar**.

## Parte 2: Modificar @showdialog

Ahora vas a ajustar y mejorar la forma en que tu vehículo esquiva obstáculos.

Después de cada cambio:

1. Conecta tu micro:bit y haz clic en `|Descargar|`.
2. Desconéctalo y prueba tu vehículo en el piso.

## Modificar: paso 1

¿Qué pasa si el vehículo espera a estar **más cerca** de un obstáculo antes de girar?

Cambia **0.5** en ``||fwdSensors:sonar1 está por debajo de 0.5 m||`` por **0.2**. Descarga y prueba.

~hint ¡Cuéntame más!
- Ahora el vehículo se acerca más antes de girar.
- Una distancia más corta significa menos falsas alarmas por cosas que en realidad no están en el camino.
hint~

```blocks
basic.forever(function () {
    // @highlight
    if (fwdSensors.sonar1.isPastThreshold(0.2, fwdEnums.OverUnder.Under)) {
        fwdMotors.driveTimed(50, 50, 500)
    } else {
        fwdMotors.drive(50, -50)
    }
})
```

## Modificar: paso 2

Prueba otras distancias, como **0.1**, **0.3** y **0.7** m. Predice qué pasará cada vez y luego prueba.

¿Cómo podría la **forma** de un obstáculo cambiar lo que detecta el sonar?

~hint ¡Cuéntame más!
- Prueba siempre en el mismo lugar, para que tus resultados sean justos.
- El sonido rebota mejor en superficies planas y duras. Los objetos blandos o inclinados pueden ser más difíciles de detectar.
hint~

## Modificar: paso 3

¿Qué distancia funcionó mejor? Pon ese valor en ``||fwdSensors:sonar1 está por debajo de||``.

## Modificar: paso 4

Los vehículos reales se **calibran**: las y los ingenieros los prueban y ajustan hasta que funcionan justo como deben.

Vamos a calibrar el giro. Cambia **500** en ``||fwdMotors:establecer izquierdo a 50 % y derecho a 50 % durante 500 ms||``. Prueba hasta que tu vehículo gire aproximadamente **un cuarto de vuelta** (90°).

~hint ¡Cuéntame más!
- Un número más grande significa un giro más largo y más amplio.
- Marca el piso con cinta adhesiva para medir el giro.
- Cada vehículo es un poco diferente. Tu número puede no ser igual al de tus compañeras y compañeros.
hint~

```blocks
basic.forever(function () {
    if (fwdSensors.sonar1.isPastThreshold(0.2, fwdEnums.OverUnder.Under)) {
        // @highlight
        fwdMotors.driveTimed(50, 50, 700)
    } else {
        fwdMotors.drive(50, -50)
    }
})
```

## Modificar: paso 5

¿Tu vehículo avanza en **línea recta**? ¿O se desvía?

Si se desvía, ajusta una de las velocidades en ``||fwdMotors:empezar a conducir izquierdo a 50 % derecho a -50 %||`` hasta que avance derecho.

~hint ¡Cuéntame más!
- Dos motores nunca son exactamente iguales, así que un lado puede ser un poco más rápido.
- Si se desvía a la **derecha**, el motor izquierdo es más rápido. Prueba una velocidad izquierda más baja, como **45**.
- Si se desvía a la **izquierda**, el motor derecho es más rápido. Prueba una velocidad derecha más cercana a cero, como **-45**.
hint~

```blocks
basic.forever(function () {
    if (fwdSensors.sonar1.isPastThreshold(0.2, fwdEnums.OverUnder.Under)) {
        fwdMotors.driveTimed(50, 50, 700)
    } else {
        // @highlight
        fwdMotors.drive(50, -45)
    }
})
```

## ¡Hora del reto! @showdialog

Con una distancia de sonar más corta, tu vehículo puede quedar en lugares estrechos. Girar no siempre es suficiente.

Enseñémosle una rutina más segura para los obstáculos: **detenerse**, **esperar**, **retroceder** y luego **girar**.

## Reto: paso 1

Primero, el vehículo debe detenerse de inmediato cuando vea un obstáculo.

Abre ``||fwdMotors:Motores||``. Arrastra ``||fwdMotors:detener motores||`` hasta **arriba** de la sección **si**, encima del bloque de giro.

~hint ¡Cuéntame más!
- Funciona como el frenado de emergencia de los vehículos reales.
- Detenerse primero le da al obstáculo la oportunidad de moverse.
hint~

```blocks
basic.forever(function () {
    if (fwdSensors.sonar1.isPastThreshold(0.2, fwdEnums.OverUnder.Under)) {
        // @highlight
        fwdMotors.stop()
        fwdMotors.driveTimed(50, 50, 700)
    } else {
        fwdMotors.drive(50, -45)
    }
})
```

## Reto: paso 2

Ahora agrega una espera corta. Abre ``||basic:Básico||``. Arrastra ``||basic:pausa (ms)||`` debajo de ``||fwdMotors:detener motores||``. Ajústala a **1000** ms (1 segundo).

~hint ¡Cuéntame más!
- La pausa le da al vehículo un momento para "decidir", como una persona que maneja en un cruce.
- También hace que los movimientos del vehículo sean más fáciles de ver y ajustar durante las pruebas.
hint~

```blocks
basic.forever(function () {
    if (fwdSensors.sonar1.isPastThreshold(0.2, fwdEnums.OverUnder.Under)) {
        fwdMotors.stop()
        // @highlight
        basic.pause(1000)
        fwdMotors.driveTimed(50, 50, 700)
    } else {
        fwdMotors.drive(50, -45)
    }
})
```

## Reto: paso 3

Ahora ayuda al vehículo a alejarse del obstáculo.

Arrastra un bloque ``||fwdMotors:establecer izquierdo a 50 % y derecho a -50 % durante 1000 ms||`` debajo de la pausa. Cambia las velocidades para que vaya **hacia atrás**.

~hint ¡Cuéntame más!
- Ir hacia atrás es lo contrario de avanzar. Invierte los dos signos: izquierdo **-50**, derecho **50**.
- Retroceder primero le da al vehículo espacio para girar.
hint~

```blocks
basic.forever(function () {
    if (fwdSensors.sonar1.isPastThreshold(0.2, fwdEnums.OverUnder.Under)) {
        fwdMotors.stop()
        basic.pause(1000)
        // @highlight
        fwdMotors.driveTimed(-50, 50, 1000)
        fwdMotors.driveTimed(50, 50, 700)
    } else {
        fwdMotors.drive(50, -45)
    }
})
```

## Reto: paso 4

Prueba tu vehículo en un lugar estrecho, como una esquina o un pasillo angosto.

¿Ahora sale mejor que antes? ¿Qué cambiarías después?

## Punto de control: ¡Excelente trabajo! @showdialog

¡Ahora tu vehículo tiene una rutina completa para esquivar obstáculos!

**Piensa:** ¿Por qué los vehículos autónomos reales se tienen que probar en tantas condiciones diferentes?

Puedes detenerte aquí. O haz clic en **Siguiente** para pasar a la **Parte 3: Crear**.

## Parte 3: Crear @showdialog

¡Ahora te toca inventar!

**Reto:** ¿Cómo podría tu vehículo manejar de forma más segura, más eficiente o más parecida a un vehículo autónomo real? Agrega tu propia idea al código.

Esta vez no hay pasos. Prueba tus ideas, cámbialas y vuelve a probar. Haz clic en el foco si necesitas ideas.

## Crear

Agrega tu propia idea a tu vehículo. Descárgala y pruébala.

~hint ¿Necesitas ideas?
- **Ir más lento cerca de los obstáculos:** usa ``||fwdSensors:distancia de sonar1 (m)||`` para manejar más despacio cuando las cosas estén más cerca, y ahorrar batería.
- Gira a la izquierda o a la derecha al azar, para que el vehículo no se quede atorado en el mismo patrón.
- Muestra una flecha o un ícono en el micro:bit para que las personas cerca sepan qué hará el vehículo.
- Cuenta cuántos obstáculos esquiva el vehículo y muestra el total cuando presiones **B**.
hint~

## Reflexión @showdialog

Piensa en tu proyecto:

- ¿Cuál fue un reto? ¿Cómo lo resolviste?
- ¿Qué te gustaría aprender más a fondo?

## ¡Terminaste! @showdialog

¡Excelente trabajo! Ya terminaste el tutorial.

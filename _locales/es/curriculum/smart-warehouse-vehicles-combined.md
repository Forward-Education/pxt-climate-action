# Vehículos inteligentes para almacenes

```package
fwd-climate-action=github:Forward-Education/pxt-climate-action#v2.1.1
```

```template
// Presiona A para dejar de avanzar
input.onButtonPressed(Button.A, function () {
    IsDrivingEnabled = false
})
// Presiona B para empezar a avanzar
input.onButtonPressed(Button.B, function () {
    IsDrivingEnabled = true
})
let IsDrivingEnabled = false
// Iluminar el camino para que el seguidor de línea vea la línea negra
fwdLights.ledRing1.setAllPixelsColor(0xffffff)
fwdMotors.setupDriving(
fwdBase.leftServo,
fwdBase.rightServo
)
basic.forever(function () {
    // No está en marcha: detenerse y mostrar una X
    if (IsDrivingEnabled == false) {
        fwdMotors.stop()
        basic.showIcon(IconNames.No)
    }
    if (IsDrivingEnabled == true) {
        // La línea está bajo el sensor del centro: avanzar
        if (fwdSensors.line1.isLineSensorState(fwdEnums.OnOff.Off) && fwdSensors.line3.isLineSensorState(fwdEnums.OnOff.Off)) {
            basic.showArrow(ArrowNames.North)
            fwdMotors.drive(20, -20)
        } else if (fwdSensors.line1.isLineSensorState(fwdEnums.OnOff.Off) && fwdSensors.line2.isLineSensorState(fwdEnums.OnOff.On) || fwdSensors.line1.isLineSensorState(fwdEnums.OnOff.Off) && fwdSensors.line3.isLineSensorState(fwdEnums.OnOff.On)) {
            // La línea está a la derecha: girar un poco a la derecha
            basic.showLeds(`
                . . # . .
                . . . # .
                . . . . #
                . . . # .
                . . # . .
                `)
            fwdMotors.driveTimed(60, 60, 67)
            // Todavía no está centrado: girar un poco más a la derecha
            if (fwdSensors.line1.isLineSensorState(fwdEnums.OnOff.On) && (fwdSensors.line2.isLineSensorState(fwdEnums.OnOff.On) && fwdSensors.line3.isLineSensorState(fwdEnums.OnOff.On))) {
                basic.showArrow(ArrowNames.East)
                fwdMotors.driveTimed(60, 60, 33)
            }
        } else if (fwdSensors.line3.isLineSensorState(fwdEnums.OnOff.Off) && fwdSensors.line2.isLineSensorState(fwdEnums.OnOff.On) || fwdSensors.line3.isLineSensorState(fwdEnums.OnOff.Off) && fwdSensors.line1.isLineSensorState(fwdEnums.OnOff.On)) {
            // La línea está a la izquierda: girar un poco a la izquierda
            basic.showLeds(`
                . . # . .
                . # . . .
                # . . . .
                . # . . .
                . . # . .
                `)
            fwdMotors.driveTimed(-60, -60, 67)
            // Todavía no está centrado: girar un poco más a la izquierda
            if (fwdSensors.line1.isLineSensorState(fwdEnums.OnOff.On) && (fwdSensors.line2.isLineSensorState(fwdEnums.OnOff.On) && fwdSensors.line3.isLineSensorState(fwdEnums.OnOff.On))) {
                basic.showArrow(ArrowNames.West)
                fwdMotors.driveTimed(-60, -60, 33)
            }
        } else {
            // Los tres sensores ven negro: fin del camino, así que detenerse
            fwdMotors.stop()
            basic.showIcon(IconNames.Square)
        }
    }
})
```

## ¡Te damos la bienvenida! @showdialog

Los almacenes grandes mueven miles de productos cada día. Muchos usan **vehículos de guiado automático (AGV)**: robots que siguen un camino en el piso para llevar productos de un lugar a otro.

Hoy vas a programar un **vehículo inteligente para almacenes** que sigue una línea negra y muestra hacia dónde va a girar.

Construye tu vehículo antes de empezar.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/hs-autodelivery-render.webp" alt="Vehículo inteligente para almacenes" style="display: block; width: 60%; margin:auto;">

## Tres partes @showdialog

Este tutorial tiene tres partes:

1. **Usar:** Tu código está listo. Haz que tu vehículo siga una línea.
2. **Modificar:** Ajusta la velocidad y la iluminación, y luego enséñale a tu vehículo a detenerse ante los obstáculos.
3. **Crear:** Inventa algo nuevo por tu cuenta.

Puedes detenerte después de cualquier parte. Tu trabajo queda guardado.

## Prepárate @showdialog

Enciende tu placa de conexiones (Breakout Board). Conecta tu micro:bit a tu computadora.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/pluganim.webp" alt="Conecta el micro:bit a un puerto USB de la computadora" style="display: block; width: 50%; margin:auto;">

## Empareja tu micro:bit @showdialog

Haz clic en los tres puntos junto al botón `|Descargar|`. Haz clic en **Conectar dispositivo**. Sigue los pasos para emparejar tu micro:bit.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/pairmicrobitGIF.webp" alt="Empareja tu micro:bit" style="display: block; width: 60%; margin:auto;">

## Descargar

Haz clic en `|Descargar|` para enviar el código inicial a tu micro:bit.

## Parte 1: Usar @showdialog

El código de tu vehículo ya está en el área de trabajo. Descubramos cómo funciona.

1. Sigue los pasos en la parte de arriba de la pantalla.
2. Haz clic en **¡Cuéntame más!** para ver más detalles.
3. Haz clic en el foco para obtener ayuda con el código.

Vas a necesitar una pista: una línea negra sobre papel blanco o un piso blanco. La cinta de aislar funciona bien. Pon una tira negra corta **atravesada** al final de la línea.

## Usar: paso 1

Tu vehículo es un ejemplo de [vehículo de guiado automático (AGV)](https://youtu.be/qahujJ-8vdk?si=2v8G7Mf5MFFAhvWM) (video en inglés).

¿Qué debería poder hacer un vehículo de almacén?

~hint ¡Cuéntame más!
Para mover productos en un almacén, el vehículo debería poder:

1. **Seguir** un camino fijo, como una línea negra
2. **Mostrar** hacia dónde va, para que las personas cerca sepan qué esperar

Los vehículos de almacén reales pueden hacer más cosas, pero esto es lo básico.
hint~

## Usar: paso 2

Mira tu vehículo. ¿Qué partes electrónicas puedes encontrar? ¿Cómo crees que funcionan juntas?

~hint ¡Cuéntame más!
- Dos **servomotores de rotación continua** dan vueltas completas. Hacen girar las ruedas.
- El **seguidor de línea** tiene tres sensores abajo. Cada uno indica si ve **negro** o **blanco**.
- El **anillo de luces** ilumina el camino para que el seguidor de línea vea bien la línea.
- El **sensor sonar** puede medir qué tan lejos están las cosas. ¡Lo vas a usar más adelante!
- Estas partes se conectan a la **placa de conexiones** con cables.
- El **micro:bit** guarda el código que le dice a cada parte qué hacer.
hint~

## Usar: paso 3

¡Vamos a probarlo! Desconecta tu vehículo y ponlo en una parte recta de tu línea, con la línea debajo del sensor del centro.

Presiona **B** para empezar. Presiona **A** para detenerlo. ¿Qué pasa?

~hint ¡Cuéntame más!
- **B** pone ``||variables:IsDrivingEnabled||`` en **verdadero**, así que el vehículo avanza.
- **A** lo pone en **falso**, así que el vehículo se detiene y muestra una **X**.
- El nombre de la variable está en inglés, como el resto del código. Significa "conducción activada".
hint~

```blocks
input.onButtonPressed(Button.A, function () {
    IsDrivingEnabled = false
})
input.onButtonPressed(Button.B, function () {
    IsDrivingEnabled = true
})
```

## Usar: paso 4

¿Cómo sabe el vehículo cuándo avanzar en línea recta?

Busca el primer **si** dentro de ``||basic:para siempre||``.

~hint ¡Cuéntame más!
- El seguidor de línea tiene un sensor **izquierdo** (line1), uno del **centro** (line2) y uno **derecho** (line3).
- **encendido** significa que un sensor ve negro. **apagado** significa que ve blanco.
- Si los sensores izquierdo y derecho ven blanco **los dos**, la línea tiene que estar debajo del centro. El vehículo muestra una flecha hacia arriba y usa ``||fwdMotors:empezar a conducir izquierdo a 20 % derecho a -20 %||`` para avanzar.
- Los motores están colocados en sentidos opuestos. Por eso "avanzar" usa un número positivo y uno negativo.
hint~

```blocks
basic.forever(function () {
    if (IsDrivingEnabled == true) {
        // @highlight
        if (fwdSensors.line1.isLineSensorState(fwdEnums.OnOff.Off) && fwdSensors.line3.isLineSensorState(fwdEnums.OnOff.Off)) {
            basic.showArrow(ArrowNames.North)
            fwdMotors.drive(20, -20)
        }
    }
})
```

## Usar: paso 5

Mira la pantalla del micro:bit mientras tu vehículo avanza. A veces muestra una flecha hacia la **derecha** o hacia la **izquierda**. ¿Qué está haciendo el vehículo en ese momento?

~hint ¡Cuéntame más!
- Cuando el vehículo se desvía, un lado del seguidor de línea ve negro.
- El vehículo muestra una flecha y usa ``||fwdMotors:establecer izquierdo a 60 % y derecho a 60 % durante 67 ms||`` para girar un poco hacia la línea.
- Si todavía no está centrado, gira un poco más.
- Estas son **condiciones anidadas**: un **si** dentro de otro **si**. Le dan al vehículo una acción diferente para cada situación.
hint~

```blocks
basic.forever(function () {
    if (IsDrivingEnabled == true) {
        if (fwdSensors.line1.isLineSensorState(fwdEnums.OnOff.Off) && fwdSensors.line3.isLineSensorState(fwdEnums.OnOff.Off)) {
            basic.showArrow(ArrowNames.North)
            fwdMotors.drive(20, -20)
        } else if (fwdSensors.line1.isLineSensorState(fwdEnums.OnOff.Off) && fwdSensors.line2.isLineSensorState(fwdEnums.OnOff.On) || fwdSensors.line1.isLineSensorState(fwdEnums.OnOff.Off) && fwdSensors.line3.isLineSensorState(fwdEnums.OnOff.On)) {
            basic.showLeds(`
                . . # . .
                . . . # .
                . . . . #
                . . . # .
                . . # . .
                `)
            // @highlight
            fwdMotors.driveTimed(60, 60, 67)
        }
    }
})
```

## Usar: paso 6

Deja que el vehículo avance hasta el final de tu línea. ¿Qué pasa cuando llega a la tira negra?

~hint ¡Cuéntame más!
- En la tira, **los tres** sensores ven negro.
- Ninguna de las otras condiciones es verdadera, así que se ejecuta el código del último **si no**.
- El vehículo usa ``||fwdMotors:detener motores||`` y muestra un cuadrado. ¡Entrega completada!
hint~

## Usar: paso 7

Veamos qué tipos de caminos puede seguir tu vehículo. Predice cómo le va a ir en cada uno de estos:

1. Una línea recta
2. Una línea con una vuelta de 45°
3. Una curva amplia

Luego prueba cada uno **3 veces**. Anota cuántas veces el vehículo llegó al final.

~hint ¡Cuéntame más!
- Las líneas largas y rectas suelen ser las más fáciles.
- Las curvas cerradas y las vueltas bruscas son más difíciles, porque el vehículo se puede salir de la línea antes de corregirse.
- ¿Tu vehículo se "atora" siempre en el mismo lugar? ¿Por qué crees que pasa eso?
hint~

## Punto de control: ¡Lo lograste! @showdialog

¡Tu vehículo sigue una línea y muestra hacia dónde va!

**Piensa:** ¿Por qué crees que los almacenes usan vehículos que siguen un camino fijo, en lugar de vehículos que pueden ir a cualquier lado?

Puedes detenerte aquí. O haz clic en **Siguiente** para pasar a la **Parte 2: Modificar**.

## Parte 2: Modificar @showdialog

Ahora vas a ajustar tu vehículo y luego agregarle una nueva función de seguridad.

Después de cada cambio, haz clic en `|Descargar|` y prueba tu vehículo en una línea recta.

## Modificar: paso 1

¡Entregas más rápidas suenan mejor! Cambia las velocidades en ``||fwdMotors:empezar a conducir izquierdo a 20 % derecho a -20 %||`` por **40** y **-40**.

Descarga y prueba en tu línea recta. ¿Cuántas veces tiene que corregirse el vehículo?

~hint ¡Cuéntame más!
- El vehículo avanza el doble de rápido.
- Puede que se salga de la línea más seguido. El micro:bit necesita tiempo para leer los sensores, y a alta velocidad el vehículo avanza más entre una lectura y otra.
hint~

```blocks
basic.forever(function () {
    if (IsDrivingEnabled == true) {
        if (fwdSensors.line1.isLineSensorState(fwdEnums.OnOff.Off) && fwdSensors.line3.isLineSensorState(fwdEnums.OnOff.Off)) {
            basic.showArrow(ArrowNames.North)
            // @highlight
            fwdMotors.drive(40, -40)
        }
    }
})
```

## Modificar: paso 2

Más rápido no siempre es mejor. ¿Cómo podrías hacer que tu vehículo vuelva a seguir bien la línea, sin dejar de avanzar rápido?

Prueba una idea y luego ponla a prueba. Cuenta cuántas veces se corrige el vehículo.

~hint ¡Cuéntame más!
Podrías:

- Probar una velocidad entre 20 y 40, como **30**.
- Agregar una ``||basic:pausa (ms)||`` corta después de una vuelta, para que el vehículo se estabilice antes de volver a leer los sensores.

Encuentra el mejor equilibrio entre **velocidad** y **precisión**.
hint~

```blocks
basic.forever(function () {
    if (IsDrivingEnabled == true) {
        if (fwdSensors.line1.isLineSensorState(fwdEnums.OnOff.Off) && fwdSensors.line3.isLineSensorState(fwdEnums.OnOff.Off)) {
            basic.showArrow(ArrowNames.North)
            // @highlight
            fwdMotors.drive(30, -30)
        }
    }
})
```

## Modificar: paso 3

Busca ``||fwdLights:establecer todos los píxeles de ledRing1 a||`` en ``||basic:al iniciar||``. ¿Por qué crees que el vehículo enciende el anillo de luces?

~hint ¡Cuéntame más!
- El seguidor de línea funciona detectando la diferencia entre el negro y el blanco.
- El anillo de luces ilumina el camino, para que el seguidor de línea vea bien la línea en cualquier salón.
hint~

```blocks
// @highlight
fwdLights.ledRing1.setAllPixelsColor(0xffffff)
```

## Modificar: paso 4

¡Hagamos un experimento! ¿Cómo crees que le va a ir a tu vehículo en cada una de estas condiciones?

1. Anillo de luces en **blanco**
2. Anillo de luces en **rojo**
3. Anillo de luces **apagado** (negro)
4. Anillo de luces **apagado** y las luces del salón **apagadas**

Anota tus predicciones.

```blocks
// @highlight
fwdLights.ledRing1.setAllPixelsColor(0xff0000)
```

## Modificar: paso 5

Ahora pon a prueba tus predicciones. Haz que tu vehículo recorra la línea recta **5 veces** en cada condición. Anota tus resultados en una tabla.

Recuerda hacer clic en `|Descargar|` cada vez que cambies el anillo de luces.

~hint ¡Cuéntame más!
Podrías anotar:

1. Cuánto tarda el vehículo en llegar al final
2. Cuántas veces se corrige
3. Cuántas veces llega al final

¿Qué condición funcionó mejor? ¿Acertaste en tu predicción?
hint~

## ¡Hora del reto! @showdialog

Tu vehículo tiene un **sensor sonar** que todavía no usa.

En un almacén real, las personas y otros vehículos cruzan el camino todo el tiempo. Hagamos que el vehículo **se detenga y espere** cuando algo esté en el camino, y que siga cuando el camino esté libre.

## Reto: paso 1

¿Dónde debería ir la revisión del sonar en tu código?

Abre ``||logic:Lógica||`` y arrastra un bloque ``||logic:si entonces si no||``. Abre ``||fwdSensors:Sensores||`` y pon ``||fwdSensors:sonar1 está por encima de 0 m||`` en su espacio.

Primero inténtalo por tu cuenta y luego pasa al siguiente paso para revisar.

~hint ¡Cuéntame más!
El vehículo solo debería seguir la línea si:

- la conducción está activada, **y**
- el camino de enfrente está libre.

Así que la revisión del sonar va **dentro** del bloque **si IsDrivingEnabled = verdadero**, **alrededor** de todo el código que sigue la línea.
hint~

## Reto: paso 2

Pon todo el código que sigue la línea en la parte **si** de tu nuevo bloque. En la parte **si no**, agrega ``||fwdMotors:detener motores||`` y ``||basic:mostrar ícono||`` con una cara triste.

Pon la distancia en **0.3 m** (30 cm). Descarga y prueba: pon tu mano o una caja frente al vehículo mientras avanza.

~hint ¡Cuéntame más!
- El sonar mide en **metros**. 30 cm son 0.3 m.
- Usa una regla para revisar dónde se detiene tu vehículo.
hint~

```blocks
basic.forever(function () {
    if (IsDrivingEnabled == true) {
        // @highlight
        if (fwdSensors.sonar1.isPastThreshold(0.3, fwdEnums.OverUnder.Over)) {
            if (fwdSensors.line1.isLineSensorState(fwdEnums.OnOff.Off) && fwdSensors.line3.isLineSensorState(fwdEnums.OnOff.Off)) {
                basic.showArrow(ArrowNames.North)
                fwdMotors.drive(20, -20)
            }
        } else {
            // @highlight
            fwdMotors.stop()
            // @highlight
            basic.showIcon(IconNames.Sad)
        }
    }
})
```

## Reto: paso 3

Prueba otra vez tu vehículo en la línea recta, con y sin obstáculo.

¿Todavía sigue bien la línea? ¿Se detiene a una distancia segura y vuelve a avanzar cuando quitas el obstáculo?

~hint ¡Cuéntame más!
- Prueba varias distancias. Si es muy corta, el vehículo podría chocar con el obstáculo. Si es muy larga, podría detenerse por cosas que no están en su camino.
- Asegúrate de que el seguimiento de la línea siga funcionando tan bien como antes.
hint~

## Punto de control: ¡Excelente trabajo! @showdialog

¡Ahora tu vehículo de almacén se detiene ante los obstáculos y espera a que el camino esté libre!

**Piensa:** ¿Por qué es importante que los vehículos de almacén sean seguros cerca de las personas?

Puedes detenerte aquí. O haz clic en **Siguiente** para pasar a la **Parte 3: Crear**.

## Parte 3: Crear @showdialog

¡Ahora te toca inventar!

**Reto:** ¿Cómo podría tu vehículo funcionar todavía mejor en un almacén real? Agrega tu propia idea al código.

Esta vez no hay pasos. Prueba tus ideas, cámbialas y vuelve a probar. Haz clic en el foco si necesitas ideas.

## Crear

Agrega tu propia idea a tu vehículo. Descárgala y pruébala.

~hint ¿Necesitas ideas?
- **Sonido de advertencia:** toca un sonido cuando el vehículo se detenga por un obstáculo.
- **Zona lenta:** baja la velocidad cuando algo se esté acercando, y detente solo cuando esté muy cerca.
- **Luces de señal:** cambia el color del anillo de luces para mostrar cuándo el vehículo está girando o detenido. ¡Revisa que todavía pueda ver la línea!
- **Contador de entregas:** cuenta cuántas veces el vehículo llega al final de la línea y muestra el total.
hint~

## Reflexión @showdialog

Piensa en tu proyecto:

- ¿Cómo te ayudó hacer predicciones y recolectar datos a entender tu código?
- ¿Qué te sorprendió de la forma en que el vehículo seguía la línea?
- ¿Qué más cambiarías para que tu vehículo sea todavía mejor?

## ¡Terminaste! @showdialog

¡Excelente trabajo! Ya terminaste el tutorial.

# Medidores de turbidez

```package
fwd-climate-action=github:Forward-Education/pxt-climate-action#v2.1.1
```

```template
input.onButtonPressed(Button.A, function () {
    basic.showNumber(fwdSensors.solar1.lightLevel())
})
fwdLights.ledRing1.setBrightness(10)
fwdLights.ledRing1.setAllPixelsColor(0xffffff)
```

## ¡Te damos la bienvenida! @showdialog

La **turbidez** nos dice qué tan turbia está el agua. El agua turbia está llena de partículas diminutas, como tierra, algas o contaminación. Las personas científicas miden la turbidez para saber si los ríos y lagos están sanos, y si el agua es segura para beber.

Hoy vas a usar un modelo de **medidor de turbidez** para comparar muestras de agua.

Construye tu medidor de turbidez antes de empezar. También necesitas dos muestras de agua en vasos transparentes:

1. **Agua de la llave** (baja turbidez)
2. **Agua de la llave con 15 mL (1 cucharada) de bicarbonato de sodio** bien mezclado (alta turbidez)

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/ms-turbidity-render.webp" alt="Proyecto de medidor de turbidez" style="display: block; width: 100%; margin:auto;">

## Tres partes @showdialog

Este tutorial tiene tres partes:

1. **Usar:** Tu código está listo. Mide tus muestras de agua.
2. **Modificar:** Cambia el código para que tu medidor te diga si el agua está clara o turbia.
3. **Crear:** Inventa algo nuevo por tu cuenta.

Puedes detenerte después de cualquier parte. Tu trabajo queda guardado.

## Prepárate @showdialog

Enciende tu placa de conexiones (Breakout Board). Conecta tu micro:bit a tu computadora.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/pluganim.webp" alt="Conecta el micro:bit al puerto USB de la computadora" style="display: block; width: 40%; margin:auto;">

## Empareja tu micro:bit @showdialog

Haz clic en los tres puntos junto al botón `|Descargar|`. Haz clic en **Conectar dispositivo**. Sigue los pasos para emparejar tu micro:bit.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/pairmicrobitGIF.webp" alt="Empareja tu micro:bit" style="display: block; width: 60%; margin:auto;">

## Descargar

Haz clic en `|Descargar|` para enviar el código inicial a tu micro:bit.

## Parte 1: Usar @showdialog

El código de tu medidor de turbidez ya está en el espacio de trabajo. Veamos cómo funciona.

1. Sigue las instrucciones en la parte superior de la pantalla.
2. Haz clic en **¡Cuéntame más!** para obtener más información.
3. Haz clic en el foco para obtener ayuda con el código.

## Usar: paso 1

Observa tu medidor de turbidez. ¿Puedes encontrar la **fuente de luz** y el **sensor de luz**?

~hint ¡Cuéntame más!
- El **anillo de luces** es la fuente de luz. Hace pasar la luz a través de la muestra de agua.
- El **sensor solar** es el sensor de luz.
- El sensor solar está en **ángulo recto** (90°) con respecto al anillo de luces. Solo capta la luz que **rebota** en las partículas del agua.
- Mientras más partículas haya en el agua, más luz se dispersa hacia el sensor.
hint~

![La luz se dispersa en las partículas de una muestra turbia](https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/NTUsensor-cloudysample.png)

## Usar: paso 2

Observa el código en el espacio de trabajo. ¿Qué crees que va a hacer?

~hint ¡Cuéntame más!
- Los dos bloques del anillo de luces en ``||basic:al iniciar||`` encienden el anillo en blanco brillante.
- Cuando presionas **A**, el micro:bit muestra la medición del sensor solar. Esa es tu **medición de turbidez**.
hint~

```blocks
fwdLights.ledRing1.setBrightness(10)
fwdLights.ledRing1.setAllPixelsColor(0xffffff)
input.onButtonPressed(Button.A, function () {
    basic.showNumber(fwdSensors.solar1.lightLevel())
})
```

## Usar: paso 3

Coloca la muestra de **agua de la llave** entre el anillo de luces y el sensor solar, como se muestra abajo. Asegúrate de que el vaso esté firme y no se derrame.

![Muestra de agua de la llave en el medidor de turbidez](https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/ms-turbidity-water-render.webp)

## Usar: paso 4

Presiona **A**. ¿Cuál es la medición del agua de la llave? Anótala.

## Usar: paso 5

Ahora coloca la muestra con **bicarbonato de sodio** en el medidor, como se muestra abajo.

¿Cómo crees que será diferente su medición? ¿Por qué?

![Muestra de agua turbia en el medidor de turbidez](https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/ms-turbidity-dirty-render.webp)

## Usar: paso 6

Presiona **A**. Anota la medición. ¿Acertaste en tu predicción?

## Usar: paso 7

Compara tus dos mediciones:

1. ¿Qué muestra tuvo la medición de turbidez más alta?
2. ¿Qué te dice eso sobre qué tan clara está cada muestra?
3. ¿Qué te dice sobre cuántas partículas hay en cada muestra?

~hint ¡Cuéntame más!
- La muestra turbia debería tener una medición **más alta**. Más partículas dispersan más luz hacia el sensor.
- Tu medidor mide el nivel de luz en **%**. Los medidores de turbidez reales miden la turbidez en **NTU** (unidades nefelométricas de turbidez). Funcionan de la misma manera, pero se calibran con muestras estándar.
hint~

## Punto de control: ¡Lo lograste! @showdialog

¡Tu medidor de turbidez puede distinguir el agua clara del agua turbia!

**Piensa:** ¿Por qué es importante analizar más de una muestra de agua?

Puedes detenerte aquí. O haz clic en **Siguiente** para pasar a la **Parte 2: Modificar**.

## Parte 2: Modificar @showdialog

Ahora vas a cambiar el código para que tu medidor te diga si el agua está **clara** o **turbia**.

Después de cada cambio, haz clic en `|Descargar|` y prueba tu medidor.

## Modificar: paso 1

Vuelve a colocar el **agua de la llave** en el medidor. Presiona **A** varias veces y anota cada medición.

Luego calcula el **promedio**: suma las mediciones y divide entre cuántas son.

~hint ¡Cuéntame más!
- Las mediciones cambian un poco cada vez. Las personas científicas toman varias mediciones y sacan el promedio para obtener un resultado más confiable.
hint~

## Modificar: paso 2

Las mediciones tienen muchos decimales, y eso las hace difíciles de leer. Vamos a redondearlas a números enteros.

Abre ``||math:Matemática||``. Arrastra el bloque ``||math:redondeo||`` sobre el bloque ``||fwdSensors:nivel de luz de solar1 (%)||``, para que lo envuelva.

```blocks
input.onButtonPressed(Button.A, function () {
    // @highlight
    basic.showNumber(Math.round(fwdSensors.solar1.lightLevel()))
})
```

## Modificar: paso 3

Un número solo no nos dice si el agua está clara o turbia. ¡Hagamos que el medidor decida por nosotros!

Vamos a usar el promedio del agua de la llave como referencia de agua **clara**. Si una medición es igual o menor, el agua está **CLARA**. Si es mayor, el agua está **TURBIA**.

~hint ¡Cuéntame más!
- Vamos a usar una **instrucción condicional**. Le permite al programa tomar una decisión.
- El código que está adentro solo se ejecuta cuando la condición es verdadera.
hint~

## Modificar: paso 4

Abre ``||logic:Lógica||``. Arrastra un bloque ``||logic:si verdadero entonces||`` dentro de ``||input:al presionarse el botón A||``, debajo de ``||basic:mostrar número||``.

```blocks
input.onButtonPressed(Button.A, function () {
    basic.showNumber(Math.round(fwdSensors.solar1.lightLevel()))
    // @highlight
    if (true) {

    }
})
```

## Modificar: paso 5

Arrastra un bloque de comparación ``||logic:0 < 0||`` al espacio del **si**. Cambia **<** por **≤** (menor o igual que).

```blocks
input.onButtonPressed(Button.A, function () {
    basic.showNumber(Math.round(fwdSensors.solar1.lightLevel()))
    // @highlight
    if (0 <= 0) {

    }
})
```

## Modificar: paso 6

Coloca un bloque ``||fwdSensors:nivel de luz de solar1 (%)||`` en el primer espacio. En el segundo espacio, escribe tu **promedio del agua de la llave** del paso 1.

~hint ¡Cuéntame más!
- El ejemplo usa **70**. ¡Usa tu propio promedio!
- A veces las mediciones del agua de la llave salen un poco más altas que el promedio. Sumar unos puntos, como el promedio **+ 5**, evita que el agua de la llave se marque como turbia por error.
hint~

```blocks
input.onButtonPressed(Button.A, function () {
    basic.showNumber(Math.round(fwdSensors.solar1.lightLevel()))
    // @highlight
    if (fwdSensors.solar1.lightLevel() <= 70) {

    }
})
```

## Modificar: paso 7

Abre ``||basic:Básico||``. Coloca un bloque ``||basic:mostrar cadena||`` dentro del **si**. Cambia "¡Hola!" por **CLARA**.

```blocks
input.onButtonPressed(Button.A, function () {
    basic.showNumber(Math.round(fwdSensors.solar1.lightLevel()))
    if (fwdSensors.solar1.lightLevel() <= 70) {
        // @highlight
        basic.showString("CLARA")
    }
})
```

## Modificar: paso 8

Haz clic en el **+** en la parte de abajo del bloque **si** para agregar un **si no**. Coloca otro bloque ``||basic:mostrar cadena||`` dentro que diga **TURBIA**.

```blocks
input.onButtonPressed(Button.A, function () {
    basic.showNumber(Math.round(fwdSensors.solar1.lightLevel()))
    if (fwdSensors.solar1.lightLevel() <= 70) {
        basic.showString("CLARA")
    } else {
        // @highlight
        basic.showString("TURBIA")
    }
})
```

## Modificar: paso 9

Agreguemos una alarma para el agua turbia. Abre ``||music:Música||``. Coloca un bloque ``||music:tono||`` debajo de **TURBIA**.

Prueba las dos muestras. ¿El medidor muestra CLARA para el agua de la llave y TURBIA para la muestra turbia?

```blocks
input.onButtonPressed(Button.A, function () {
    basic.showNumber(Math.round(fwdSensors.solar1.lightLevel()))
    if (fwdSensors.solar1.lightLevel() <= 70) {
        basic.showString("CLARA")
    } else {
        basic.showString("TURBIA")
        // @highlight
        music.play(music.tonePlayable(262, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
    }
})
```

## Punto de control: ¡Excelente trabajo! @showdialog

¡Ahora tu medidor de turbidez clasifica el agua y hace sonar una alarma!

**Piensa:** Si encontraras una medición de turbidez alta en un río cercano, ¿qué podría estar causándola?

Puedes detenerte aquí. O haz clic en **Siguiente** para pasar a la **Parte 3: Crear**.

## Parte 3: Crear @showdialog

¡Ahora te toca inventar!

**Reto:** ¿Cómo podría tu medidor de turbidez ser más útil para una persona científica o para quien trabaja en una planta de tratamiento de agua? Agrega tu propia idea al código.

Esta vez no hay pasos. Prueba tus ideas, cámbialas y vuelve a probar. Haz clic en el foco si necesitas ideas.

## Crear

Agrega tu propia idea a tu medidor de turbidez. Descárgala y pruébala.

~hint ¿Necesitas ideas?
- **Alarma personalizada:** usa bloques de ``||music:Música||`` y ``||loops:Bucles||`` para crear una melodía de alarma fácil de notar.
- **Tres niveles:** agrega un **si no, si** para un nivel intermedio, como **MEDIA**, entre CLARA y TURBIA.
- **Código de colores:** cambia el color del anillo de luces para cada nivel, como verde para clara y rojo para turbia. (¡Recuerda que el anillo de luces también es tu fuente de luz!)
- **Prueba más muestras:** prueba agua con lodo, jugo o leche diluida en agua. Ordénalas de la más clara a la más turbia.
hint~

## Reflexión @showdialog

Piensa en tu proyecto:

- ¿Qué relación hay entre la cantidad de luz dispersada y la turbidez?
- ¿En qué situaciones de la vida real es importante medir la turbidez?
- ¿Qué te gustaría aprender más a fondo?

## ¡Terminaste! @showdialog

¡Excelente trabajo! Ya terminaste el tutorial.

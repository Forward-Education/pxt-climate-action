# Seguimiento de glaciares con satélites

```package
fwd-climate-action=github:Forward-Education/pxt-climate-action#v2.1.1
datalogger=datalogger
```

```template
datalogger.mirrorToSerial(true)
datalogger.setColumnTitles("Light Level (%)")
fwdLights.ledRing1.setBrightness(10)
fwdLights.ledRing1.setAllPixelsColor(0xffffff)
basic.forever(function () {
    datalogger.log(datalogger.createCV("Light Level (%)", fwdSensors.solar1.lightLevel()))
    basic.pause(500)
})
```

## ¡Te damos la bienvenida! @showdialog

Los satélites ayudan a los científicos a seguir los glaciares desde el espacio. Miden cuánta luz del sol refleja la superficie de la Tierra. A esto se le llama **albedo**.

La nieve y el hielo blancos reflejan mucha luz del sol. Los océanos y la tierra oscuros la absorben. Cuando los glaciares se derriten, la Tierra refleja menos luz del sol y se calienta todavía más.

Hoy vas a usar un modelo de **satélite para glaciares** para medir el albedo.

Construye tu satélite antes de empezar. También vas a necesitar papel blanco, negro y amarillo, y algunos rectángulos pequeños de papel blanco doblados a la mitad.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/gr6-glacier-thumbnail-render.webp" alt="Proyecto de satélite para glaciares" style="display: block; width: 60%; margin:auto;">

## Tres partes @showdialog

Este tutorial tiene tres partes:

1. **Usar:** Tu código está listo. Recolecta datos en vivo con tu satélite.
2. **Modificar:** Cambia el código para controlar cuándo se recolectan los datos y luego haz un experimento.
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

El código de tu satélite ya está en el área de trabajo. Descubramos cómo funciona.

1. Sigue las instrucciones en la parte de arriba de la pantalla.
2. Haz clic en **¡Cuéntame más!** para obtener más información.
3. Haz clic en el foco para obtener ayuda con el código.

## Usar: paso 1

Mira tu proyecto. ¿Qué parte representa el **sol**?

~hint ¡Cuéntame más!
- El **anillo de luces** representa el sol. El código lo enciende en blanco muy brillante.
hint~

```blocks
fwdLights.ledRing1.setBrightness(10)
fwdLights.ledRing1.setAllPixelsColor(0xffffff)
```

## Usar: paso 2

¿Qué parte representa la **superficie de la Tierra**? ¿Qué parte es el **satélite**?

~hint ¡Cuéntame más!
- La **placa base** representa la superficie de la Tierra.
- El **sensor solar** es el satélite. Mide cuánta luz rebota hacia arriba desde la superficie.
- ``||datalogger:datos de registro||`` registra cada medición, dos veces por segundo.
hint~

```blocks
basic.forever(function () {
    datalogger.log(datalogger.createCV("Light Level (%)", fwdSensors.solar1.lightLevel()))
    basic.pause(500)
})
```

## Usar: paso 3

Veamos los datos de tu satélite.

Debajo del simulador del micro:bit, haz clic en el botón **Mostrar datos** de tu dispositivo. Se abre una gráfica en vivo con las mediciones de tu proyecto real.

~hint ¡Cuéntame más!
- Si el botón dice **Mostrar datos Simulador**, tu micro:bit no está emparejado. El simulador solo muestra datos inventados. Regresa a emparejar tu micro:bit y vuelve a descargar.
- ¿No ves el botón? Aleja la vista: presiona **Ctrl** y **-** (Windows o Chromebook) o **Comando** y **-** (Mac).
hint~

## Usar: paso 4

Mira la gráfica. Pon tu mano sobre la placa base y luego quítala. ¿Qué le pasa a la línea?

~hint ¡Cuéntame más!
- La gráfica muestra cuánta luz se refleja hacia el sensor solar con el paso del tiempo.
- Los números son porcentajes. **100** significa toda la luz que el sensor puede detectar. **0** significa nada de luz.
hint~

## Usar: paso 5

¡Hagamos un experimento! Primero, predice cómo va a cambiar el nivel de luz cuando pongas cada papel sobre la placa base:

- papel **blanco** (nieve y hielo)
- papel **negro** (océano o tierra oscuros)
- papel **amarillo** (nieve que se derritió en parte)

## Usar: paso 6

Pon el papel **blanco** sobre la placa base. Mira la gráfica. ¿Acertaste en tu predicción?

~hint ¡Cuéntame más!
- El blanco refleja casi toda la luz visible, así que el nivel de luz debería **subir**.
hint~

## Usar: paso 7

Ahora pon el papel **negro** sobre la placa base. ¿Qué pasa?

~hint ¡Cuéntame más!
- El negro absorbe casi toda la luz visible, así que el nivel de luz debería **bajar**.
hint~

## Usar: paso 8

Prueba el papel **amarillo**. ¿Qué notas?

~hint ¡Cuéntame más!
- El amarillo refleja **algo** de luz.
- El nivel de luz debería subir, pero no tanto como con el papel blanco.
hint~

## Usar: paso 9

Prueba otros colores y materiales, como papel de aluminio o una toalla de papel. ¿Puedes explicar lo que ves?

## Punto de control: ¡Lo lograste! @showdialog

¡Tu satélite está recolectando datos reales de albedo!

**Piensa:** ¿Por qué los científicos usarían satélites en lugar de visitar cada glaciar?

Puedes detenerte aquí. O haz clic en **Siguiente** para pasar a la **Parte 2: Modificar**.

## Parte 2: Modificar @showdialog

Ahora mismo, tu satélite registra datos **todo el tiempo**, aunque no estés haciendo una prueba. Hagamos que recolecte datos solo cuando tú quieras.

Después de cada cambio, haz clic en `|Descargar|` para enviar tu código al micro:bit.

## Modificar: paso 1

Recolectemos datos solo mientras se mantiene presionado el botón **A**.

1. Abre ``||logic:Lógica||``. Arrastra un bloque ``||logic:si entonces||`` dentro de ``||basic:para siempre||``.
2. Abre ``||input:Entrada||``. Arrastra ``||input:botón A presionado||`` al espacio del **si**.
3. Mueve ``||datalogger:datos de registro||`` y ``||basic:pausa||`` adentro del bloque **si**.

~hint ¡Cuéntame más!
- Esto es una **instrucción condicional**. El código de adentro solo se ejecuta cuando la condición es verdadera.
- Presionar un botón es un tipo de **entrada**.
hint~

```blocks
basic.forever(function () {
    // @highlight
    if (input.buttonIsPressed(Button.A)) {
        datalogger.log(datalogger.createCV("Light Level (%)", fwdSensors.solar1.lightLevel()))
        basic.pause(500)
    }
})
```

## Modificar: paso 2

Vamos a probarlo. Descarga tu código y luego desconecta tu micro:bit.

Mantén presionado **A** durante 10 segundos y luego suéltalo. Las mediciones se guardan en tu micro:bit.

## Modificar: paso 3 @showdialog

Veamos los datos que guardaste.

1. Vuelve a conectar tu micro:bit a tu computadora.
2. Abre la unidad **MICROBIT**. Usa **Finder** en una Mac, el **Explorador de archivos** en Windows o **Archivos** en una Chromebook.
3. Abre el archivo que se llama **MY_DATA**.
4. Haz clic en **Visual preview** para ver una gráfica. El eje Y es el nivel de luz y el eje X es el tiempo en segundos.

Regresa aquí cuando termines.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/MyDataWalkthrough.webp" style="width: 100%;">

**¿Necesitas más ayuda?** Consulta esta [guía de micro:bit sobre el registro de datos](https://microbit.org/get-started/user-guide/data-logging/#reading-data) (en inglés).

## ¡Hora del reto! @showdialog

Hagamos que el satélite sea más fácil de usar. Vamos a:

1. Mostrar un ícono para saber cuándo se están recolectando datos.
2. Agregar una forma de borrar los datos viejos.

## Reto: paso 1

Ahora mismo, tienes que confiar en que los datos se están guardando. Mostremos una señal en el micro:bit.

Abre ``||basic:Básico||``. Arrastra ``||basic:mostrar ícono||`` adentro del bloque **si**, encima de ``||datalogger:datos de registro||``.

~hint ¡Cuéntame más!
- Elige el ícono que quieras. El ejemplo usa una palomita.
- ¡Descarga y prueba tu código!
hint~

```blocks
basic.forever(function () {
    if (input.buttonIsPressed(Button.A)) {
        // @highlight
        basic.showIcon(IconNames.Yes)
        datalogger.log(datalogger.createCV("Light Level (%)", fwdSensors.solar1.lightLevel()))
        basic.pause(500)
    }
})
```

## Reto: paso 2

¿Te diste cuenta de que el ícono se queda encendido, aunque sueltes **A**? El micro:bit no sabe qué mostrar cuando **A** no está presionado.

Haz clic en el **+** en la parte de abajo del bloque **si** para agregar un **si no**. Pon otro ``||basic:mostrar ícono||`` adentro.

~hint ¡Cuéntame más!
- **Si** A está presionado, muestra una palomita y recolecta datos. **Si no**, muestra una X.
hint~

```blocks
basic.forever(function () {
    if (input.buttonIsPressed(Button.A)) {
        basic.showIcon(IconNames.Yes)
        datalogger.log(datalogger.createCV("Light Level (%)", fwdSensors.solar1.lightLevel()))
        basic.pause(500)
    } else {
        // @highlight
        basic.showIcon(IconNames.No)
    }
})
```

## Reto: paso 3

Tu registro está lleno de datos de prueba que no necesitas. Hagamos que el botón **B** los borre.

1. Arrastra otro bloque ``||logic:si entonces||`` dentro de ``||basic:para siempre||``, debajo del primero.
2. Pon ``||input:botón A presionado||`` en su espacio. Lo encuentras en ``||input:Entrada||``. Cambia **A** por **B**.
3. Abre ``||datalogger:Registrador de datos||``. Pon ``||datalogger:eliminar registro||`` adentro del nuevo bloque **si**.

~hint ¡Cuéntame más!
- ``||datalogger:eliminar registro||`` borra todos los datos guardados.
- Descarga tu código. Luego desconecta el micro:bit, registra algunos datos con **A** y bórralos con **B**.
hint~

```blocks
basic.forever(function () {
    if (input.buttonIsPressed(Button.A)) {
        basic.showIcon(IconNames.Yes)
        datalogger.log(datalogger.createCV("Light Level (%)", fwdSensors.solar1.lightLevel()))
        basic.pause(500)
    } else {
        basic.showIcon(IconNames.No)
    }
    // @highlight
    if (input.buttonIsPressed(Button.B)) {
        datalogger.deleteLog()
    }
})
```

## Reto: paso 4 @showdialog

¿Funcionó? Vuelve a conectar tu micro:bit y abre **MY_DATA** otra vez. El registro debería estar vacío.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/MyDataWalkthrough.webp" style="width: 100%;">

## Experimento @showdialog

¡Ya estás listo o lista para un experimento real de albedo! Vas a medir la luz que se refleja hacia el satélite en siete situaciones:

1. La placa base sola
2. Papel blanco (un glaciar con nieve)
3. Papel negro con **cuatro** rectángulos blancos (glaciares que se derriten)
4. Papel negro con **tres** rectángulos blancos
5. Papel negro con **dos** rectángulos blancos
6. Papel negro con **un** rectángulo blanco
7. Papel negro solo (océano o tierra sin glaciar)

**Predice:** ¿Cómo va a cambiar el nivel de luz de una situación a la siguiente?

Presiona **B** para borrar tu registro antes de empezar.

## Experimento: paso 1

Desconecta tu proyecto. Asegúrate de que la placa base esté vacía.

Mantén presionado **A** durante 10 segundos y luego suéltalo.

~hint ¡Cuéntame más!
- Este es tu **control**: cómo se ve lo "normal" antes de cambiar cualquier cosa.
hint~

## Experimento: paso 2

Cubre la placa base con el papel **blanco**. Mantén presionado **A** durante 10 segundos y luego suéltalo.

~hint ¡Cuéntame más!
- El papel blanco representa un glaciar sano y cubierto de nieve. Tiene un **albedo alto**, así que refleja mucha luz del sol.
hint~

## Experimento: paso 3

Pon el papel **negro** sobre la placa base. Reparte los cuatro rectángulos blancos encima. Mantén presionado **A** durante 10 segundos.

~hint ¡Cuéntame más!
- El papel negro representa océano o tierra oscuros. Tiene un **albedo bajo** y absorbe mucha luz del sol.
- Los rectángulos blancos son glaciares que empiezan a derretirse.
hint~

## Experimento: paso 4

Quita un rectángulo a la vez. Después de cada uno, mantén presionado **A** durante 10 segundos.

~hint ¡Cuéntame más!
- Esto representa glaciares que se derriten con el paso del tiempo.
- ¿Qué le pasa a la luz reflejada cada vez que desaparece un glaciar?
hint~

## Experimento: paso 5

Cuando ya no quede ningún rectángulo, mantén presionado **A** durante 10 segundos una última vez, solo con el papel negro.

## Experimento: paso 6 @showdialog

Comparemos tus datos con tus predicciones.

1. Vuelve a conectar tu micro:bit a tu computadora.
2. Abre la unidad **MICROBIT** y luego **MY_DATA**.
3. Haz clic en **Visual preview** para ver tus resultados en una gráfica.

¿Ves cómo el nivel de luz baja por escalones a medida que se derriten los glaciares?

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/MyDataWalkthrough.webp" style="width: 100%;">

## Punto de control: ¡Excelente trabajo! @showdialog

¡Hiciste un experimento real de albedo!

**Piensa:** ¿Cómo se comparan tus datos con tus predicciones? ¿Puedes explicar alguna diferencia?

Puedes detenerte aquí. O haz clic en **Siguiente** para pasar a la **Parte 3: Crear**.

## Parte 3: Crear @showdialog

¡Ahora te toca inventar!

**Reto:** ¿Cómo podría tu satélite darles todavía más información a los científicos sobre los glaciares que se derriten? Agrega tu propia idea al código.

Esta vez no hay pasos. Prueba tus ideas, cámbialas y vuelve a probar. Haz clic en el foco si necesitas ideas.

## Crear

Agrega tu propia idea a tu satélite. Descárgala y pruébala.

~hint ¿Necesitas ideas?
- Muestra el nivel de luz en la pantalla del micro:bit mientras mantienes presionado **A**.
- Haz una "alerta de deshielo": toca un sonido o muestra un ícono de advertencia cuando el nivel de luz baje de un número que tú elijas.
- Registra una segunda columna, como ``||input:temperatura (°C)||`` del micro:bit, para comparar superficies.
- Prueba nuevas "superficies", como arena, tierra o bolitas de algodón, y compara su albedo.
hint~

## Reflexión @showdialog

Piensa en tu proyecto:

- ¿Cuál fue un reto? ¿Cómo lo resolviste?
- ¿Qué te gustaría aprender más a fondo?

## ¡Terminaste! @showdialog

¡Excelente trabajo! Ya terminaste el tutorial.

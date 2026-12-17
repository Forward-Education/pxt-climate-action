# Surveillance d'un habitat

```package
fwd-climate-action=github:Forward-Education/pxt-climate-action#v2.1.1
```

```template
input.onButtonPressed(Button.A, function () {
    isReading = true
    basic.showLeds(`
        . . # . .
        . # # # .
        # # # # #
        # # # # #
        . # # # .
        `)
    basic.clearScreen()
    basic.showNumber(Math.round(fwdSensors.moisture1.moistureLevel()))
    basic.clearScreen()
    basic.showString("%")
    basic.pause(1000)
    isReading = false
})
input.onButtonPressed(Button.B, function () {
    isReading = true
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    basic.clearScreen()
    basic.showNumber(Math.round(fwdSensors.solar1.lightLevel()))
    basic.clearScreen()
    basic.showString("%")
    basic.pause(1000)
    isReading = false
})
let isReading = false
basic.forever(function () {
    for (let x = 0; x <= 4; x++) {
        if (!(isReading)) {
            basic.clearScreen()
            led.plot(x, 2)
        }
        basic.pause(100)
    }
})
```

## Bienvenue! @showdialog

Les écologistes étudient les **habitats** : les endroits où vivent les plantes et les animaux. Ils mesurent des choses comme l'humidité du sol, la lumière du soleil et la température au fil du temps pour voir comment un habitat change.

Aujourd'hui, tu vas utiliser un **appareil de surveillance d'habitat** pour recueillir des données, comme une ou un écologiste sur le terrain.

Construis ton appareil avant de commencer.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/ms-habitatmonitoring-render.webp" alt="Appareil de surveillance d'habitat" style="display: block; width: 60%; margin:auto;">

## Trois parties @showdialog

Ce tutoriel a trois parties :

1. **Utiliser :** Ton code est prêt. Prends tes premières mesures.
2. **Modifier :** Ajoute une mesure de température, puis apporte ton appareil en sortie sur le terrain.
3. **Créer :** Invente quelque chose de nouveau par toi-même.

Tu peux arrêter après n'importe quelle partie. Ton travail est sauvegardé.

## Prépare-toi @showdialog

Allume ta plaque de connexion. Branche ton micro:bit à ton ordinateur.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/pluganim.webp" alt="Branche le micro:bit dans un port USB de l'ordinateur" style="display: block; width: 60%; margin:auto;">

## Jumelle ton micro:bit @showdialog

Clique sur les trois points à côté du bouton `|Télécharger|`. Clique sur **Connecter l'appareil**. Suis les étapes pour jumeler ton micro:bit.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/pairmicrobitGIF.webp" alt="Jumelle ton micro:bit" style="display: block; width: 60%; margin:auto;">

## Télécharger

Clique sur `|Télécharger|` pour envoyer le code de départ à ton micro:bit.

## Partie 1 : Utiliser @showdialog

Le code de ton appareil est déjà dans l'espace de travail. Découvrons comment il fonctionne.

1. Suis les instructions en haut de l'écran.
2. Clique sur **Dis-m'en plus!** pour plus d'information.
3. Clique sur l'ampoule pour de l'aide avec le code.

## Utiliser : étape 1

Regarde l'écran du micro:bit. Un point traverse le milieu de l'écran, encore et encore.

Cela montre que l'appareil est allumé et **prêt** à prendre une mesure.

```blocks
let isReading = false
basic.forever(function () {
    for (let x = 0; x <= 4; x++) {
        if (!(isReading)) {
            basic.clearScreen()
            led.plot(x, 2)
        }
        basic.pause(100)
    }
})
```

## Utiliser : étape 2

Selon toi, que va-t-il se passer quand tu appuieras sur **A**?

Appuie sur **A** pour vérifier.

~hint Dis-m'en plus!
1. Appuyer sur **A** est une **entrée**. Cela dit au micro:bit de commencer.
2. Le micro:bit montre une icône de **goutte d'eau** pour l'humidité du sol.
3. Il montre la mesure de ``||fwdSensors:niveau d'humidité du sol de moisture1 (%)||``, arrondie à un nombre entier.
4. Il montre **%**, puis attend 1 seconde.
5. Ensuite, le point qui bouge revient.
hint~

```blocks
input.onButtonPressed(Button.A, function () {
    isReading = true
    basic.showLeds(`
        . . # . .
        . # # # .
        # # # # #
        # # # # #
        . # # # .
        `)
    basic.clearScreen()
    basic.showNumber(Math.round(fwdSensors.moisture1.moistureLevel()))
    basic.clearScreen()
    basic.showString("%")
    basic.pause(1000)
    isReading = false
})
```

## Utiliser : étape 3

Tiens doucement le capteur d'humidité dans ta main. Avec ton autre main, appuie de nouveau sur **A**.

Qu'est-il arrivé à la mesure?

~hint Dis-m'en plus!
- Le capteur d'humidité a mesuré l'humidité de ta peau!
- Plus ta main est sèche, plus la mesure est basse.
hint~

## Utiliser : étape 4

Selon toi, que va-t-il se passer quand tu appuieras sur **B**? Appuie sur **B** pour vérifier.

~hint Dis-m'en plus!
- **B** fonctionne comme **A**, mais il montre une icône de **soleil** et la mesure de ``||fwdSensors:niveau de lumière de solar1 (%)||``.
- Plus il fait clair, plus la mesure est élevée.
hint~

```blocks
input.onButtonPressed(Button.B, function () {
    isReading = true
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    basic.clearScreen()
    basic.showNumber(Math.round(fwdSensors.solar1.lightLevel()))
    basic.clearScreen()
    basic.showString("%")
    basic.pause(1000)
    isReading = false
})
```

## Utiliser : étape 5

Éclaire le capteur solaire avec une lampe de poche et appuie sur **B**. Ensuite, couvre le capteur avec ta main et appuie de nouveau sur **B**.

Comment les mesures ont-elles changé?

## Utiliser : étape 6

Regarde la variable ``||variables:isReading||``. Chaque bouton la règle à **vrai** au début et à **faux** à la fin.

Selon toi, pourquoi le code en a-t-il besoin?

~hint Dis-m'en plus!
- Pendant que ``||variables:isReading||`` est vrai, le point qui bouge s'arrête.
- Comme ça, le point ne se dessine pas par-dessus la mesure, et tu peux bien voir le nombre.
hint~

## Point de contrôle : Bravo! @showdialog

Ton appareil de surveillance d'habitat mesure l'humidité et la lumière!

**Réfléchis :** Pourquoi les écologistes voudraient-ils mesurer le même habitat plusieurs fois?

Tu peux arrêter ici. Ou clique sur **Suivant** pour passer à la **Partie 2 : Modifier**.

## Partie 2 : Modifier @showdialog

Ton appareil mesure l'humidité et la lumière. Ajoutons une troisième mesure : la **température**.

Après chaque changement, clique sur `|Télécharger|` et teste ton appareil.

## Modifier : étape 1

Ouvre ``||input:Entrée||``. Glisse ``||input:lorsque le bouton A est pressé||`` dans l'espace de travail. Change **A** pour **A+B**.

~hint Dis-m'en plus!
- Maintenant, le micro:bit va faire quelque chose quand tu appuies sur **A et B en même temps**.
- Le bloc est vide pour l'instant. On va le remplir ensuite.
hint~

```blocks
// @highlight
input.onButtonPressed(Button.AB, function () {

})
```

## Modifier : étape 2

Comme pour les autres boutons, celui-ci doit arrêter le point qui bouge pendant qu'il montre une mesure.

Ouvre ``||variables:Variables||``. Mets ``||variables:définir isReading à||`` **vrai** en haut du nouveau bloc.

```blocks
input.onButtonPressed(Button.AB, function () {
    // @highlight
    isReading = true
})
```

## Modifier : étape 3

Les écologistes doivent savoir quelle mesure ils regardent. Créons une icône pour la **température**.

Ouvre ``||basic:Base||``. Ajoute un bloc ``||basic:montrer LEDs||``. Clique sur les cases pour dessiner un symbole de température, comme un thermomètre.

~hint Dis-m'en plus!
- Fais preuve de créativité! N'importe quel symbole fonctionne, tant que tu le reconnais sur le terrain.
hint~

```blocks
input.onButtonPressed(Button.AB, function () {
    isReading = true
    // @highlight
    basic.showLeds(`
        . # # # .
        . # . # .
        . # . # .
        . # # # .
        . # # # .
        `)
})
```

## Modifier : étape 4

Maintenant, montre la température en nombre entier.

1. Ajoute ``||basic:effacer l’écran||``.
2. Ajoute ``||basic:montrer nombre||``.
3. Dans ``||math:Maths||``, mets ``||math:arrondi||`` dans ``||basic:montrer nombre||``.
4. Dans ``||input:Entrée||``, mets ``||input:température (° C)||`` dans ``||math:arrondi||``.

~hint Dis-m'en plus!
- ``||math:arrondi||`` change la mesure en nombre entier. Comme ça, tes données restent **uniformes** avec celles des deux autres capteurs.
hint~

```blocks
input.onButtonPressed(Button.AB, function () {
    isReading = true
    basic.showLeds(`
        . # # # .
        . # . # .
        . # . # .
        . # # # .
        . # # # .
        `)
    // @highlight
    basic.clearScreen()
    // @highlight
    basic.showNumber(Math.round(input.temperature()))
})
```

## Modifier : étape 5

Montrons l'unité, pour que tout le monde sache que la température est en degrés **Celsius**.

1. Ajoute ``||basic:effacer l’écran||``.
2. Ajoute ``||basic:afficher texte||`` et écris **C**.
3. Ajoute ``||basic:pause (ms)||`` et règle-le à **1000**.
4. Enfin, ajoute ``||variables:définir isReading à||`` **faux**, pour que le point qui bouge revienne.

```blocks
input.onButtonPressed(Button.AB, function () {
    isReading = true
    basic.showLeds(`
        . # # # .
        . # . # .
        . # . # .
        . # # # .
        . # # # .
        `)
    basic.clearScreen()
    basic.showNumber(Math.round(input.temperature()))
    // @highlight
    basic.clearScreen()
    // @highlight
    basic.showString("C")
    // @highlight
    basic.pause(1000)
    // @highlight
    isReading = false
})
```

## Modifier : étape 6

Télécharge ton code et appuie sur **A** et **B** en même temps. Ton appareil montre-t-il la température?

~hint Dis-m'en plus!
- Le micro:bit mesure la température avec un capteur à l'intérieur de son propre processeur.
- Il indique souvent quelques degrés de **plus** que l'air, parce que le processeur se réchauffe quand il travaille.
hint~

## Sortie sur le terrain! @showdialog

Ton appareil mesure maintenant l'**humidité**, la **lumière** et la **température**. C'est le temps de penser comme une ou un écologiste et de l'apporter sur le terrain!

Apporte un crayon et du papier pour noter tes données.

## Sortie sur le terrain : étape 1

Choisis un habitat, comme un jardin, un champ ou un petit boisé.

Prends une mesure avec **les trois capteurs** toutes les 5 minutes, jusqu'à ce que tu aies au moins **5 mesures** de chaque. Note-les dans un tableau.

~hint Dis-m'en plus!
Note aussi d'autres observations, comme :

1. L'heure de chaque mesure
2. L'endroit où tu as recueilli tes données
3. Le temps qu'il faisait
4. Les plantes et les animaux que tu as vus
hint~

## Sortie sur le terrain : étape 2

Regarde ton tableau. Est-ce que des mesures ont changé au fil du temps? Qu'est-ce qui aurait pu causer ces changements?

## Point de contrôle : Excellent travail! @showdialog

Tu as recueilli de vraies données sur un habitat, comme une ou un écologiste!

**Réfléchis :** Quelles tendances as-tu remarquées dans tes données?

Tu peux arrêter ici. Ou clique sur **Suivant** pour passer à la **Partie 3 : Créer**.

## Partie 3 : Créer @showdialog

C'est à ton tour d'inventer!

**Défi :** Comment ton appareil pourrait-il aider encore plus les écologistes? Ajoute ta propre idée au code.

Il n'y a pas d'étapes cette fois. Teste tes idées, modifie-les et teste de nouveau. Clique sur l'ampoule si tu as besoin d'idées.

## Créer

Ajoute ta propre idée à ton appareil. Télécharge et teste-la.

~hint Besoin d'idées?
- **Alerte de sol sec :** montre une icône d'avertissement ou joue un son quand l'humidité du sol est très basse.
- **Rapport en un bouton :** appuie sur le logo du micro:bit pour montrer les trois mesures, l'une après l'autre.
- **Collecte de données automatique :** ajoute l'extension **Data Logger** pour sauvegarder une mesure toutes les 5 minutes, sans avoir à l'écrire.
- **Compare des habitats :** recueille des données dans deux endroits différents et compare-les.
hint~

## Réflexion @showdialog

Pense à ton projet :

- Comment pourrais-tu améliorer le code de ton appareil?
- Quels autres capteurs pourraient t'aider à en apprendre plus sur un habitat?
- Comment la surveillance d'un habitat au fil du temps nous aide-t-elle à comprendre un écosystème?

## Terminé! @showdialog

Excellent travail! Clique sur `|Terminé|` pour terminer le tutoriel.

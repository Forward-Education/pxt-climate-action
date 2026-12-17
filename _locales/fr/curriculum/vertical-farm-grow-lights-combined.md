# Optimiser la croissance des plantes avec des lampes de croissance à DEL

```package
fwd-climate-action=github:Forward-Education/pxt-climate-action#v2.1.1
```

```template
input.onButtonPressed(Button.A, function () {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 10)
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    fwdLights.ledRing1.setAllPixelsColor(0xff0000)
    basic.pause(5000)
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
})
input.onButtonPressed(Button.B, function () {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 60)
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    fwdLights.ledRing1.setAllPixelsColor(0x0000ff)
    basic.pause(5000)
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
})
input.onButtonPressed(Button.AB, function () {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 120)
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    fwdLights.ledRing1.setAllPixelsColor(0xffffff)
    basic.pause(5000)
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
})
fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)

// @collapsed
function lightPlant (location: number, colour: number) {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, location)
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    fwdLights.ledRing1.setAllPixelsColor(colour)
    basic.pause(5000)
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
}

input.onLogoEvent(TouchButtonEvent.Pressed, function () {
    lightPlant(10, 16711680)
})
```

## Bienvenue! @showdialog

Une **ferme verticale** fait pousser des plantes sur des rangées empilées, souvent à l'intérieur. Chaque rangée reçoit la lumière de **lampes de croissance à DEL**. Différentes plantes ont besoin de couleurs et de quantités de lumière différentes.

Aujourd'hui, tu vas utiliser un **prototype de ferme verticale**. Un bras à DEL se déplace vers chaque rangée et donne aux plantes la lumière dont elles ont besoin.

Construis ta ferme verticale avant de commencer.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/gr9-verticalfarm-thumbnail-render.webp" alt="Prototype de ferme verticale" style="display: block; width: 60%; margin:auto;">

## Trois parties @showdialog

Ce tutoriel a trois parties :

1. **Utiliser :** Ton code est prêt. Découvre comment fonctionne la ferme verticale et apprends ce que sont les **fonctions**.
2. **Modifier :** Change le code et garde les données de tes plantes dans des **listes**.
3. **Créer :** Essaie ta propre idée.

Tu peux arrêter après n'importe quelle partie. Ton travail est sauvegardé.

## Prépare-toi @showdialog

Allume ta plaque de connexion. Branche ton micro:bit à ton ordinateur.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/pluganim.webp" style="display: block; width: 45%; margin:auto;">

## Jumelle ton micro:bit @showdialog

Clique sur les trois points à côté du bouton `|Télécharger|`. Clique sur **Connecter l'appareil**. Suis les étapes pour jumeler ton micro:bit.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/pairmicrobitGIF.webp" alt="Jumelle ton micro:bit" style="display: block; width: 60%; margin:auto;">

## Télécharger

Clique sur `|Télécharger|` pour envoyer le code à ton micro:bit.

## Partie 1 : Utiliser @showdialog

Le code de ta ferme verticale est prêt. Voyons ce qu'il fait!

Clique sur **Dis-m'en plus!** pour de l'aide. Clique sur l'ampoule pour de l'aide avec le code.

## Utiliser : étape 1

Regarde ta ferme verticale. Peux-tu nommer toutes ses pièces?

~hint Dis-m'en plus!
- **Blocs de construction :** une plaque de base, deux longs cadres, un cadre moyen, quatre petits cadres, un cercle, trois connecteurs cubes et trois connecteurs de coin
- **Pièces robotiques :** un micro:bit, une plaque de connexion, une batterie, un servomoteur de position, un anneau de DEL et un long câble
hint~

## Utiliser : étape 2

À quoi sert chaque pièce? Comment les pièces fonctionnent-elles ensemble?

~hint Dis-m'en plus!
- Les **blocs de construction** forment les rangées qui tiennent les plantes, et le **bras à DEL** qui les éclaire.
- Le **micro:bit** garde en mémoire le code qui fait fonctionner la ferme.
- La **plaque de connexion** envoie les instructions du micro:bit à l'**anneau de DEL** et au **servomoteur**.
- Le **servomoteur** fait tourner le bras à DEL pour qu'il atteigne chaque rangée.
hint~

## Utiliser : étape 3

Appuie sur **A**. Observe attentivement et fais la liste de tout ce qui se passe, dans l'ordre.

Attends que le bras ait terminé avant d'appuyer de nouveau.

~hint Dis-m'en plus!
1. Le bras à DEL se déplace vers la rangée du **haut**.
2. Le micro:bit montre un soleil.
3. L'anneau de DEL devient **rouge** pendant 5 secondes.
4. L'anneau de DEL s'éteint et le soleil disparaît.
5. Le bras à DEL revient à sa position de départ.

C'est le traitement de lumière pour les plantes de la rangée du haut.
hint~

## Utiliser : étape 4

Maintenant, appuie sur **B**. Ensuite, appuie sur **A+B** en même temps. Qu'est-ce qui est pareil? Qu'est-ce qui est différent?

~hint Dis-m'en plus!
- **B** déplace le bras vers la rangée du **milieu** et met l'anneau de DEL en **bleu**.
- **A+B** déplace le bras vers la rangée du **bas** et met l'anneau de DEL en **blanc**.
- Tout le reste est pareil! Seuls l'**angle** du servomoteur et la **couleur** des DEL changent.
hint~

## Utiliser : étape 5

Regarde le code sous ``||input:lorsque le bouton A est pressé||``, ``||input:lorsque le bouton B est pressé||`` et ``||input:lorsque le bouton A+B est pressé||``.

Chacun a les mêmes 8 blocs. Seulement deux nombres sont différents. Ça fait beaucoup de code répété!

```blocks
input.onButtonPressed(Button.A, function () {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 10)
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    fwdLights.ledRing1.setAllPixelsColor(0xff0000)
    basic.pause(5000)
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
})
```

## Utiliser : étape 6

Une **fonction** est un bloc de code avec un nom qui fait une seule tâche. Tu peux l'utiliser encore et encore.

Trouve le bloc ``||functions:fonction lightPlant||`` dans ton espace de travail. Clique sur la flèche pour l'ouvrir.

~hint Dis-m'en plus!
- Il a les mêmes 8 étapes que chaque bouton.
- Mais au lieu de nombres pour l'angle et la couleur, il utilise **location** (position) et **colour** (couleur). Ce sont des espaces réservés qui peuvent changer chaque fois.
hint~

```blocks
function lightPlant (location: number, colour: number) {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, location)
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    fwdLights.ledRing1.setAllPixelsColor(colour)
    basic.pause(5000)
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
}
```

## Utiliser : étape 7

Pour utiliser une fonction, tu dois l'**appeler**.

Trouve ``||input:sur le logo appuyé||``. Il contient un bloc ``||functions:appel lightPlant||``. Touche le **logo** sur le devant du micro:bit.

Que se passe-t-il? Est-ce que ça ressemble à quelque chose que tu as déjà vu?

~hint Dis-m'en plus!
- Ça fait la même chose qu'appuyer sur **A**!
- **10** est la position (l'angle) et **16711680** est la couleur. Le micro:bit garde le rouge en mémoire sous forme du nombre 16711680.
hint~

```blocks
// @hide
function lightPlant (location: number, colour: number) {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, location)
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    fwdLights.ledRing1.setAllPixelsColor(colour)
    basic.pause(5000)
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
}
input.onLogoEvent(TouchButtonEvent.Pressed, function () {
    lightPlant(10, 16711680)
})
```

## Utiliser : étape 8

Utilisons la fonction pour mettre de l'ordre dans le code!

Supprime tous les blocs à l'intérieur de ``||input:lorsque le bouton A est pressé||``, ``||input:lorsque le bouton B est pressé||`` et ``||input:lorsque le bouton A+B est pressé||``. Mets un bloc ``||functions:appel lightPlant||`` dans chacun, avec ces nombres :

- **A :** 10 et 16711680 (rouge)
- **B :** 60 et 255 (bleu)
- **A+B :** 120 et 16777215 (blanc)

Ensuite, supprime ``||input:sur le logo appuyé||``.

~hint Dis-m'en plus!
- Astuce : fais un clic droit sur le bloc ``||functions:appel lightPlant||`` et clique sur **Reproduire** pour le copier.
- ``||functions:appel lightPlant||`` se trouve aussi dans le tiroir ``||functions:Fonctions||``.
hint~

```blocks
// @hide
function lightPlant (location: number, colour: number) {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, location)
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    fwdLights.ledRing1.setAllPixelsColor(colour)
    basic.pause(5000)
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
}
input.onButtonPressed(Button.A, function () {
    lightPlant(10, 16711680)
})
input.onButtonPressed(Button.B, function () {
    lightPlant(60, 255)
})
input.onButtonPressed(Button.AB, function () {
    lightPlant(120, 16777215)
})
```

## Utiliser : étape 9

Télécharge ton code. Appuie sur **A**, **B** et **A+B**.

Ta ferme fonctionne-t-elle de la même façon qu'avant?

~hint Dis-m'en plus!
- Elle devrait fonctionner exactement pareil!
- Mais maintenant, chaque bouton utilise **1** bloc au lieu de **8**. Le code est plus court et plus facile à lire.
hint~

## Point de contrôle : Bravo! @showdialog

Tu as utilisé une fonction pour rendre ton code plus court et plus facile à lire!

**Réfléchis :** Selon toi, pourquoi les programmeurs utilisent-ils des fonctions au lieu d'écrire le même code encore et encore?

Tu peux arrêter ici. Ou clique sur **Suivant** pour passer à la **Partie 2 : Modifier**.

## Partie 2 : Modifier @showdialog

Maintenant, tu vas changer le code pour comprendre comment il fonctionne.

Après chaque changement, clique sur `|Télécharger|` et teste ta ferme.

## Modifier : étape 1

Change le **premier** nombre dans le bloc ``||functions:appel lightPlant||`` sous **A** pour un nombre entre 10 et 60. Télécharge et appuie sur **A**.

Qu'est-ce qui a changé?

~hint Dis-m'en plus!
- Le bras à DEL se déplace vers un autre endroit.
- Le premier nombre est l'**angle** du servomoteur. Il contrôle quelle rangée le bras atteint.
hint~

```blocks
// @hide
function lightPlant (location: number, colour: number) {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, location)
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    fwdLights.ledRing1.setAllPixelsColor(colour)
    basic.pause(5000)
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
}
input.onButtonPressed(Button.A, function () {
    // @highlight
    lightPlant(30, 16711680)
})
```

## Modifier : étape 2

Maintenant, change le **deuxième** nombre sous **A**. Télécharge et appuie sur **A**.

Qu'est-ce qui a changé?

~hint Dis-m'en plus!
- L'anneau de DEL a une nouvelle couleur!
- Le deuxième nombre est la **couleur**. Essaie **65280** pour le vert ou **16776960** pour le jaune.
- Astuce : tu peux écrire un code de couleur hexadécimal comme **0x00ffff** (cyan) et MakeCode le transforme en nombre.
hint~

```blocks
// @hide
function lightPlant (location: number, colour: number) {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, location)
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    fwdLights.ledRing1.setAllPixelsColor(colour)
    basic.pause(5000)
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
}
input.onButtonPressed(Button.A, function () {
    // @highlight
    lightPlant(30, 65280)
})
```

## Modifier : étape 3

Remets les deux nombres sous **A** à **10** et **16711680**.

```blocks
// @hide
function lightPlant (location: number, colour: number) {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, location)
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    fwdLights.ledRing1.setAllPixelsColor(colour)
    basic.pause(5000)
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
}
input.onButtonPressed(Button.A, function () {
    // @highlight
    lightPlant(10, 16711680)
})
```

## Modifier : étape 4

Dans la fonction, **location** et **colour** s'appellent des **paramètres**. Ce sont des espaces réservés.

Les nombres dans chaque bloc ``||functions:appel lightPlant||`` s'appellent des **arguments**. Quand la fonction s'exécute, elle remplace chaque paramètre par son argument.

~hint Dis-m'en plus!
- Quand tu appuies sur **A**, location devient **10** et colour devient **16711680**.
- Quand tu appuies sur **B**, location devient **60** et colour devient **255**.
hint~

```blocks
// @highlight
function lightPlant (location: number, colour: number) {
    // @highlight
    fwdMotors.setAngleAndWait(fwdBase.rightServo, location)
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    // @highlight
    fwdLights.ledRing1.setAllPixelsColor(colour)
    basic.pause(5000)
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
}
input.onButtonPressed(Button.A, function () {
    // @highlight
    lightPlant(10, 16711680)
})
```

## Modifier : étape 5

Une vraie ferme verticale pourrait avoir beaucoup de rangées, chacune avec ses propres plantes. Il nous faut une façon bien organisée de garder toutes ces données.

Une **liste** garde plusieurs valeurs dans l'ordre. Créons deux listes : une pour la **position** de chaque rangée et une pour la **couleur** de chaque rangée.

## Modifier : étape 6

Ouvre ``||arrays:Tableaux||``. Glisse ``||arrays:définir liste à||`` dans ``||basic:au démarrage||``. Clique sur **liste**, choisis **Nouvelle variable...** et nomme-la **locations**.

Mets les nombres de position dans la liste, dans l'ordre : **10**, **60**, **120**.

~hint Dis-m'en plus!
- Clique sur **+** sur le bloc pour ajouter des espaces.
- L'ordre est important! La rangée du haut d'abord, puis celle du milieu, puis celle du bas.
- On garde les noms des variables en anglais, comme dans le reste du code.
hint~

```blocks
fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
// @highlight
let locations = [10, 60, 120]
```

## Modifier : étape 7

Recommence pour créer une liste appelée **colours**. Mets les nombres de couleur dans le même ordre : **16711680**, **255**, **16777215**.

```blocks
fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
let locations = [10, 60, 120]
// @highlight
let colours = [16711680, 255, 16777215]
```

## Modifier : étape 8

Chaque élément d'une liste a un numéro appelé son **index**. Le premier élément est à l'index **0**, le deuxième à l'index **1**, et ainsi de suite.

~hint Dis-m'en plus!
- Les données de la rangée du haut sont toujours à l'index **0**.
- Les données de la rangée du milieu sont toujours à l'index **1**.
- Les données de la rangée du bas sont toujours à l'index **2**.
hint~

## Modifier : étape 9

Maintenant, la fonction a seulement besoin de savoir **quelle rangée**. Changeons-la pour qu'elle utilise un seul paramètre appelé **index**.

Fais un clic droit sur le bloc ``||functions:fonction lightPlant||`` et clique sur **Modifier la fonction**. Supprime le paramètre **colour**. Renomme **location** en **index**. Clique sur **Terminé**.

~hint Dis-m'en plus!
- Pour supprimer un paramètre, clique dessus, puis clique sur la poubelle.
- Certains blocs peuvent avoir l'air brisés maintenant. On va les réparer à la prochaine étape!
hint~

## Modifier : étape 10

Fais en sorte que la fonction prenne ses données dans les listes.

Ouvre ``||arrays:Tableaux||`` et glisse deux blocs ``||arrays:liste reçoit la valeur de 0||``.

- Mets-en un dans ``||fwdMotors:définir rightServo à||``. Choisis **locations**.
- Mets-en un dans ``||fwdLights:définir tous les pixels de ledRing1 à||``. Choisis **colours**.
- Glisse **index** du bloc de la fonction dans les deux.

```blocks
let locations = [10, 60, 120]
let colours = [16711680, 255, 16777215]
function lightPlant (index: number) {
    // @highlight
    fwdMotors.setAngleAndWait(fwdBase.rightServo, locations[index])
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    // @highlight
    fwdLights.ledRing1.setAllPixelsColor(colours[index])
    basic.pause(5000)
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
}
```

## Modifier : étape 11

Enfin, répare les blocs ``||functions:appel lightPlant||``. Chacun a maintenant besoin d'**un seul** nombre : l'index de la rangée.

Qu'est-ce que **A**, **B** et **A+B** devraient utiliser? Essaie, puis regarde l'ampoule.

~hint Dis-m'en plus!
- **A** éclaire la rangée du haut, alors il utilise l'index **0**.
- **B** éclaire la rangée du milieu : index **1**.
- **A+B** éclaire la rangée du bas : index **2**.
hint~

```blocks
let locations = [10, 60, 120]
let colours = [16711680, 255, 16777215]
// @hide
function lightPlant (index: number) {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, locations[index])
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    fwdLights.ledRing1.setAllPixelsColor(colours[index])
    basic.pause(5000)
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
}
input.onButtonPressed(Button.A, function () {
    // @highlight
    lightPlant(0)
})
input.onButtonPressed(Button.B, function () {
    // @highlight
    lightPlant(1)
})
input.onButtonPressed(Button.AB, function () {
    // @highlight
    lightPlant(2)
})
```

## Modifier : étape 12

Télécharge et teste. Appuie sur **A**, **B** et **A+B**.

Ta ferme fonctionne-t-elle toujours de la même façon?

~hint Dis-m'en plus!
- Elle devrait fonctionner comme avant!
- La différence, c'est que toutes les données des plantes sont maintenant gardées dans des listes. Pour changer la lumière d'une rangée, tu changes seulement la liste.
hint~

## C'est l'heure du défi! @showdialog

**Défi :** Les plantes ont besoin de **quantités** de lumière différentes. En ce moment, chaque rangée reçoit 5 secondes.

Donne à chaque rangée son propre temps :

- **Rangée du haut :** 5 secondes
- **Rangée du milieu :** 10 secondes
- **Rangée du bas :** 7 secondes

## Défi : étape 1

Crée une nouvelle liste appelée **durations** dans ``||basic:au démarrage||``.

~hint Dis-m'en plus!
- Le bloc ``||basic:pause||`` utilise des **millisecondes** (ms). 1 seconde, c'est 1000 ms.
- Donc 5 secondes, c'est 5000 ms.
hint~

```blocks
fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
let locations = [10, 60, 120]
let colours = [16711680, 255, 16777215]
// @highlight
let durations = [5000, 10000, 7000]
```

## Défi : étape 2

Change la fonction pour que les lumières restent allumées pendant le bon temps. Ensuite, télécharge et teste.

~hint Dis-m'en plus!
- Mets un bloc ``||arrays:liste reçoit la valeur de||`` dans le **premier** bloc ``||basic:pause||`` de la fonction. Choisis **durations** et ajoute **index**.
- Cette pause vient tout de suite après que les DEL s'allument, alors elle contrôle combien de temps elles restent allumées.
hint~

```blocks
let locations = [10, 60, 120]
let colours = [16711680, 255, 16777215]
let durations = [5000, 10000, 7000]
function lightPlant (index: number) {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, locations[index])
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    fwdLights.ledRing1.setAllPixelsColor(colours[index])
    // @highlight
    basic.pause(durations[index])
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
}
```

## Point de contrôle : Excellent travail! @showdialog

Ta ferme verticale donne maintenant à chaque rangée sa propre couleur et son propre temps de lumière!

**Réfléchis :** Les fermes verticales peuvent faire pousser de la nourriture à l'intérieur, toute l'année. Comment cela pourrait-il aider les communautés?

Tu peux arrêter ici. Ou clique sur **Suivant** pour passer à la **Partie 3 : Créer**.

## Partie 3 : Créer @showdialog

C'est à ton tour!

**Défi :** Comment ta ferme verticale pourrait-elle prendre encore mieux soin de ses plantes? Ajoute ta propre idée au code.

Il n'y a pas d'étapes cette fois. Essaie ton idée, teste-la et modifie-la. Clique sur l'ampoule si tu as besoin d'idées.

## Créer

Ajoute ta propre idée à la ferme verticale. Télécharge et teste-la.

~hint Besoin d'idées?
- Certaines plantes ont besoin d'une lumière plus forte. Crée une liste de **luminosité** et utilise ``||fwdLights:définir la luminosité de ledRing1 à||`` dans la fonction.
- Ajoute une quatrième rangée à tes listes, et une nouvelle façon de l'appeler, comme toucher le logo.
- Montre une icône différente sur le micro:bit pour chaque rangée.
- Éclaire les trois rangées, l'une après l'autre, avec un seul bouton.
hint~

## Réflexion @showdialog

Pense à ton projet :

- Quel a été un défi? Comment l'as-tu résolu?
- Qu'est-ce que tu aimerais apprendre de plus?

## Terminé! @showdialog

Excellent travail! Clique sur `|Terminé|` pour terminer le tutoriel.

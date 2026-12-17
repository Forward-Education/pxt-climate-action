# Modèle de blanchissement des coraux

```package
fwd-climate-action=github:Forward-Education/pxt-climate-action#v2.1.1
```

```template
// Tourne le cadran vers la gauche pour refroidir l'océan de 1 degré
fwdButtons.dial1.onRotated(fwdEnums.ClockwiseCounterclockwise.Counterclockwise, function () {
    temperature += -1
})
// Tourne le cadran vers la droite pour réchauffer l'océan de 1 degré
fwdButtons.dial1.onRotated(fwdEnums.ClockwiseCounterclockwise.Clockwise, function () {
    temperature += 1
})
// L'océan commence à 28 °C
let temperature = 28
// Toujours montrer la température sur le micro:bit
basic.forever(function () {
    basic.showNumber(temperature)
})
// Vérifier la température et choisir la couleur du corail
basic.forever(function () {
    if (temperature > 30) {
        fwdLights.ledRing1.setAllPixelsColor(0xffffff)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0xff0080)
    }
    basic.pause(100)
})
```

## Bienvenue! @showdialog

Les récifs de corail abritent environ le quart de tous les animaux de l'océan. Quand l'océan devient trop chaud, le corail peut perdre sa couleur et devenir blanc. C'est ce qu'on appelle le **blanchissement des coraux**.

Aujourd'hui, tu vas utiliser un **modèle de récif de corail** pour voir comment la température de l'océan touche le corail.

Construis ton modèle de récif de corail avant de commencer.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/es-coralreef-render.webp" alt="Modèle de récif de corail" style="display: block; width: 60%; margin:auto;">

## Trois parties @showdialog

Ce tutoriel a trois parties :

1. **Utiliser :** Ton code est prêt. Découvre comment fonctionne ton modèle de récif de corail.
2. **Modifier :** Change le code pour voir à quoi sert chaque partie.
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

Le code de ton récif de corail est prêt. Voyons ce qu'il fait!

Clique sur **Dis-m'en plus!** pour de l'aide.

## Utiliser : étape 1

Regarde ton modèle de récif de corail. Peux-tu nommer les pièces que tu as utilisées pour le construire?

~hint Dis-m'en plus!
- **Blocs de construction :** une plaque de base, un cercle, quatre connecteurs cubes et deux cadres blancs moyens
- **Matériel de bricolage :** du papier de soie
- **Pièces robotiques :** une plaque de connexion, un micro:bit, un cadran et un anneau de DEL
hint~

## Utiliser : étape 2

Selon toi, que représente chaque pièce de ton modèle?

~hint Dis-m'en plus!
- L'**anneau de DEL** représente le corail. Sa couleur montre si le corail est en santé ou blanchi.
- Le **papier de soie** donne à l'anneau de DEL l'air des tentacules du corail.
- Le **cadran** contrôle la température de l'océan.
hint~

## Utiliser : étape 3

Tourne lentement le cadran **d'un cran vers la droite**. Que remarques-tu?

~hint Dis-m'en plus!
- Le nombre sur le micro:bit augmente de 1.
- Ce nombre est la **température de l'océan** en °C. Elle commence à 28 °C.
hint~

```blocks
let temperature = 28
fwdButtons.dial1.onRotated(fwdEnums.ClockwiseCounterclockwise.Clockwise, function () {
    temperature += 1
})
basic.forever(function () {
    basic.showNumber(temperature)
})
```

## Utiliser : étape 4

Maintenant, tourne le cadran **d'un cran vers la gauche**. Que se passe-t-il?

Le code garde la température dans une **variable** appelée **temperature**.

~hint Dis-m'en plus!
- La température diminue de 1.
- Une **variable**, c'est comme une boîte qui contient de l'information. Tourner le cadran change ce qu'il y a dans la boîte.
- Le micro:bit vérifie la boîte sans arrêt et montre le nombre sur son écran.
- Le nom de la variable est en anglais, comme dans le reste du code.
hint~

```blocks
let temperature = 28
fwdButtons.dial1.onRotated(fwdEnums.ClockwiseCounterclockwise.Counterclockwise, function () {
    temperature += -1
})
```

## Utiliser : étape 5

Continue de tourner le cadran vers la droite jusqu'à ce que la température soit **plus de 30 °C**.

Qu'arrive-t-il au corail?

~hint Dis-m'en plus!
- L'anneau de DEL devient **blanc**. Le corail a blanchi!
- Le vrai corail devient blanc lui aussi quand l'océan devient trop chaud.
hint~

## Utiliser : étape 6

Le corail change de couleur à cause d'une **condition**. Une condition est une règle : **si** quelque chose est vrai, fais ceci. **Sinon**, fais cela.

Peux-tu trouver la condition dans ton code?

~hint Dis-m'en plus!
- **Si** la température est plus de 30 °C, le corail blanchit (blanc).
- **Sinon** (30 °C ou moins), le corail reste en santé (rose).
hint~

```blocks
let temperature = 28
basic.forever(function () {
    if (temperature > 30) {
        fwdLights.ledRing1.setAllPixelsColor(0xffffff)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0xff0080)
    }
    basic.pause(100)
})
```

## Utiliser : étape 7

En quoi ton modèle ressemble-t-il à un vrai récif de corail? En quoi est-il **différent**?

~hint Dis-m'en plus!
Ressemblances :
- L'eau plus chaude fait blanchir le corail.
- Le corail est coloré au départ et devient blanc, comme l'anneau de DEL.

Différences :
- Dans notre modèle, le corail blanchit d'un seul coup. Le vrai corail blanchit lentement.
- Le vrai corail peut aussi blanchir à cause de la pollution ou de trop de soleil.
- Notre modèle ne montre pas les poissons et les autres animaux qui dépendent du récif.
hint~

## Point de contrôle : Bravo! @showdialog

Ton modèle de récif de corail fonctionne!

**Réfléchis :** On ne peut pas tourner un cadran pour refroidir l'océan. Que pourraient faire les gens pour aider à protéger les récifs de corail?

Tu peux arrêter ici. Ou clique sur **Suivant** pour passer à la **Partie 2 : Modifier**.

## Partie 2 : Modifier @showdialog

Maintenant, tu vas changer le code pour comprendre comment il fonctionne.

Après chaque changement, clique sur `|Télécharger|` et teste ton modèle.

## Modifier : étape 1

Certains coraux supportent une eau plus chaude que d'autres.

Change le **30** dans la condition pour **32**. Télécharge ton code et tourne le cadran.

Le corail blanchit-il plus tôt ou plus tard?

~hint Dis-m'en plus!
- Le corail blanchit maintenant **plus tard**, quand la température est plus de 32 °C.
- Changer ce nombre change **le moment** où la condition est vraie.
hint~

```blocks
let temperature = 28
basic.forever(function () {
    // @highlight
    if (temperature > 32) {
        fwdLights.ledRing1.setAllPixelsColor(0xffffff)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0xff0080)
    }
    basic.pause(100)
})
```

## Modifier : étape 2

Remets le nombre à **30**. On va utiliser 30 °C pour le reste du tutoriel.

```blocks
let temperature = 28
basic.forever(function () {
    // @highlight
    if (temperature > 30) {
        fwdLights.ledRing1.setAllPixelsColor(0xffffff)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0xff0080)
    }
    basic.pause(100)
})
```

## Modifier : étape 3

Les coraux peuvent avoir plein de couleurs! Le rose dans la partie **sinon** de la condition, c'est ton corail **en santé**.

Clique sur la couleur rose et essaie une autre couleur. Télécharge et teste. Ensuite, remets le **rose**.

~hint Dis-m'en plus!
- Ne choisis pas le blanc. Le blanc veut dire blanchi!
- On va utiliser le rose pour le corail en santé dans le reste du tutoriel.
hint~

```blocks
let temperature = 28
basic.forever(function () {
    if (temperature > 30) {
        fwdLights.ledRing1.setAllPixelsColor(0xffffff)
    } else {
        // @highlight
        fwdLights.ledRing1.setAllPixelsColor(0xff0080)
    }
    basic.pause(100)
})
```

## C'est l'heure du défi! @showdialog

**Défi :** Le vrai corail blanchit **lentement**, pas d'un seul coup. Rendons le modèle plus réaliste!

On veut :

- **2** DEL blanches à **29 °C**
- **4** DEL blanches à **30 °C**
- **les 8** DEL blanches **au-dessus de 30 °C**

## Défi : étape 1

Clique sur le **+** en bas du bloc ``||logic:si alors sinon||``. Cela ajoute une partie **sinon si**.

Ensuite, fais en sorte que la nouvelle condition dise **temperature = 30**.

~hint Dis-m'en plus!
- Fais un clic droit sur **temperature > 30** et clique sur **Reproduire**. Glisse la copie dans le **sinon si**.
- Clique sur **>** et change-le pour **=**.
hint~

```blocks
let temperature = 28
basic.forever(function () {
    if (temperature > 30) {
        fwdLights.ledRing1.setAllPixelsColor(0xffffff)
    } else if (temperature == 30) {

    } else {
        fwdLights.ledRing1.setAllPixelsColor(0xff0080)
    }
    basic.pause(100)
})
```

## Défi : étape 2

D'abord, mets tout le corail en santé. Ouvre ``||fwdLights:Lumières||``. Glisse ``||fwdLights:définir tous les pixels de ledRing1 à||`` dans le **sinon si**. Règle-le à **rose**, ta couleur de corail en santé.

```blocks
let temperature = 28
basic.forever(function () {
    if (temperature > 30) {
        fwdLights.ledRing1.setAllPixelsColor(0xffffff)
    } else if (temperature == 30) {
        // @highlight
        fwdLights.ledRing1.setAllPixelsColor(0xff0080)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0xff0080)
    }
    basic.pause(100)
})
```

## Défi : étape 3

Maintenant, fais blanchir **4** DEL. Glisse quatre blocs ``||fwdLights:définir le pixel de ledRing1||`` en dessous. Règle-les aux pixels **1**, **3**, **5** et **7**, tous en **blanc**.

~hint Dis-m'en plus!
- ``||fwdLights:définir le pixel de ledRing1||`` change **une** DEL. Les DEL sont numérotées de 1 à 8 autour de l'anneau.
- ``||fwdLights:définir tous les pixels de ledRing1 à||`` les change **toutes** en même temps.
- Donc, on met d'abord les 8 en santé, puis on en rend 4 blanches.
hint~

```blocks
let temperature = 28
basic.forever(function () {
    if (temperature > 30) {
        fwdLights.ledRing1.setAllPixelsColor(0xffffff)
    } else if (temperature == 30) {
        fwdLights.ledRing1.setAllPixelsColor(0xff0080)
        // @highlight
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel1, 0xffffff)
        // @highlight
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel3, 0xffffff)
        // @highlight
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel5, 0xffffff)
        // @highlight
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel7, 0xffffff)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0xff0080)
    }
    basic.pause(100)
})
```

## Défi : étape 4

Télécharge ton code. Tourne le cadran jusqu'à **30 °C**.

La moitié de tes DEL sont-elles blanches?

## Défi : étape 5

Maintenant, ajoute un autre **sinon si** pour que **2** DEL deviennent blanches à **29 °C**.

Essaie d'abord par toi-même. Ensuite, regarde l'ampoule.

~hint Dis-m'en plus!
- Clique de nouveau sur **+** pour ajouter un autre **sinon si**.
- Suis les mêmes étapes qu'avant, mais avec **29** et seulement **deux** pixels blancs.
hint~

```blocks
let temperature = 28
basic.forever(function () {
    if (temperature > 30) {
        fwdLights.ledRing1.setAllPixelsColor(0xffffff)
    } else if (temperature == 30) {
        fwdLights.ledRing1.setAllPixelsColor(0xff0080)
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel1, 0xffffff)
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel3, 0xffffff)
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel5, 0xffffff)
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel7, 0xffffff)
    } else if (temperature == 29) {
        fwdLights.ledRing1.setAllPixelsColor(0xff0080)
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel1, 0xffffff)
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel5, 0xffffff)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0xff0080)
    }
    basic.pause(100)
})
```

## Défi : étape 6

Télécharge ton code. Tourne lentement le cadran de **28 °C** jusqu'à **31 °C**, puis redescends.

Ton corail blanchit-il un peu à la fois?

~hint Dis-m'en plus!
- 28 °C : tout est en santé
- 29 °C : 2 blanches
- 30 °C : 4 blanches
- 31 °C : toutes blanches
- Quand tu redescends, le corail redevient en santé.
hint~

## Point de contrôle : Excellent travail! @showdialog

Ton corail blanchit maintenant un peu à la fois, comme du vrai corail!

**Réfléchis :** Pourquoi est-ce important que les scientifiques repèrent le blanchissement des coraux tôt?

Tu peux arrêter ici. Ou clique sur **Suivant** pour passer à la **Partie 3 : Créer**.

## Partie 3 : Créer @showdialog

C'est à ton tour!

**Défi :** De quelle autre façon ton modèle pourrait-il montrer ce qui arrive à un récif de corail? Ajoute ta propre idée au code.

Il n'y a pas d'étapes cette fois. Essaie ton idée, teste-la et modifie-la. Clique sur l'ampoule si tu as besoin d'idées.

## Créer

Ajoute ta propre idée au modèle de récif de corail. Télécharge et teste-la.

~hint Besoin d'idées?
- Ajoute une autre étape, comme 6 DEL blanches à 31 °C. Tu devras aussi changer **temperature > 30**.
- Montre un visage triste sur le micro:bit quand le corail est complètement blanchi.
- Appuie sur le bouton A pour **réduire la pollution** et refroidir l'océan de 2 °C.
- Fais en sorte que le corail blanchi redevienne lentement en santé quand l'eau refroidit.
hint~

## Réflexion @showdialog

Pense à ton projet :

- Quel a été un défi? Comment l'as-tu résolu?
- Qu'est-ce que tu aimerais apprendre de plus?

## Terminé! @showdialog

Excellent travail, scientifique! Clique sur `|Terminé|` pour terminer le tutoriel.

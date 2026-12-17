# Agriculture intelligente axée sur les données

```package
fwd-climate-action=github:Forward-Education/pxt-climate-action#v2.1.1
```

```template
let pumpStart = 0
let pumpStop = 0
input.onButtonPressed(Button.A, function () {
    pumpStart = input.runningTime()
    while (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
        fwdMotors.pump.timedRun(500)
        basic.pause(1000)
    }
    pumpStop = input.runningTime()
})
input.onButtonPressed(Button.B, function () {
    basic.showLeds(`
        # # # # #
        # . # . #
        # . # # #
        # . . . #
        # # # # #
        `)
    basic.clearScreen()
    basic.showNumber(Math.round((pumpStop - pumpStart) / 1000))
    basic.pause(2000)
    basic.clearScreen()
})
```

## Bienvenue! @showdialog

Les agricultrices et agriculteurs doivent donner la bonne quantité d'eau aux plantes. Trop peu, et les plantes sèchent. Trop, et on gaspille de l'eau. Une **ferme intelligente** utilise des capteurs pour arroser les plantes seulement quand elles en ont besoin.

Aujourd'hui, tu vas utiliser un **système d'agriculture intelligente** avec un capteur d'humidité et une pompe à eau.

Construis ta ferme intelligente avant de commencer.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/gr8-smartfarm-projectrender.webp" alt="Projet de ferme intelligente" style="display: block; width: 60%; margin:auto;">

## Trois parties @showdialog

Ce tutoriel a trois parties :

1. **Utiliser :** Ton code est prêt. Découvre comment fonctionne ta ferme intelligente.
2. **Modifier :** Change le code pour que la ferme arrose les plantes toute seule.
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

Le code de ta ferme intelligente est prêt. Voyons ce qu'il fait!

Clique sur **Dis-m'en plus!** pour de l'aide. Clique sur l'ampoule pour de l'aide avec le code.

## Utiliser : étape 1

Regarde ta ferme intelligente. Peux-tu nommer toutes ses pièces?

~hint Dis-m'en plus!
- **Blocs de construction :** une plaque de base, trois longs cadres blancs, deux connecteurs cubes et deux connecteurs de coin
- **Pièces robotiques :** un micro:bit, une plaque de connexion, une batterie, une pompe à eau avec un tube, un capteur d'humidité, un anneau de DEL et deux longs câbles
hint~

## Utiliser : étape 2

À quoi sert chaque pièce? Comment les pièces fonctionnent-elles ensemble?

~hint Dis-m'en plus!
- Les **blocs de construction** sont le squelette. Ils tiennent tout en place.
- Le **micro:bit** est le cerveau. Il garde en mémoire le code qui dit à la ferme quoi faire.
- La **plaque de connexion** envoie les instructions du micro:bit à la **pompe**, au **capteur d'humidité** et à l'**anneau de DEL**.
- Le **capteur d'humidité** mesure à quel point le sol est humide, de 0 % à 100 %.
- La **pompe** amène l'eau à la plante.
hint~

## Utiliser : étape 3

Lis le code sous ``||input:lorsque le bouton A est pressé||``.

Quand penses-tu que la pompe va **s'allumer**? Quand va-t-elle **s'éteindre**?

```blocks
let pumpStart = 0
let pumpStop = 0
input.onButtonPressed(Button.A, function () {
    pumpStart = input.runningTime()
    // @highlight
    while (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
        fwdMotors.pump.timedRun(500)
        basic.pause(1000)
    }
    pumpStop = input.runningTime()
})
```

## Sécurité avec l'eau @showdialog

**Important!** L'eau et l'électronique ne font pas bon ménage. Avant d'utiliser de l'eau :

- Garde les verres d'eau **loin de ton ordinateur**.
- Garde l'eau loin du **micro:bit**, de la **plaque de connexion**, de la **batterie** et des **câbles**. Seuls le bout du capteur d'humidité, le tube et une pompe noire devraient toucher l'eau.
- Place les verres sur un plateau ou sur un essuie-tout pour attraper les dégâts.
- Si de l'eau se renverse, débranche le micro:bit de l'ordinateur, éteins la plaque de connexion et avertis ton enseignante ou ton enseignant.

## Utiliser : étape 4

Testons-la! Prépare-toi :

- Remplis un verre d'eau.
- **Pompe noire :** mets la pompe dans le verre d'eau.
- **Pompe blanche :** ne mets **pas** la pompe dans l'eau. Garde-la à l'extérieur du verre.
- Mets le **capteur d'humidité** dans un verre **vide**.
- Mets le bout du tube dans le verre du capteur d'humidité.

Appuie sur **A** et observe. Tes prédictions étaient-elles bonnes?

~hint Dis-m'en plus!
- La pompe s'allume et remplit d'eau le verre du capteur.
- Elle continue **tant que** l'humidité est sous 20 %. Une boucle ``||loops:tant que||`` répète son code aussi longtemps que quelque chose est vrai.
- Quand l'humidité atteint 20 %, la boucle se termine et la pompe s'arrête.
hint~

```blocks
let pumpStart = 0
let pumpStop = 0
input.onButtonPressed(Button.A, function () {
    pumpStart = input.runningTime()
    while (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
        // @highlight
        fwdMotors.pump.timedRun(500)
        basic.pause(1000)
    }
    pumpStop = input.runningTime()
})
```

## Utiliser : étape 5

Quand la pompe s'arrête, appuie sur **B**. Que vois-tu?

Que penses-tu que le nombre veut dire?

~hint Dis-m'en plus!
- D'abord, tu vois une horloge. Ensuite, tu vois un nombre.
- Le nombre est **le temps pendant lequel la pompe a fonctionné**, en secondes.
hint~

```blocks
let pumpStart = 0
let pumpStop = 0
input.onButtonPressed(Button.B, function () {
    basic.showLeds(`
        # # # # #
        # . # . #
        # . # # #
        # . . . #
        # # # # #
        `)
    basic.clearScreen()
    // @highlight
    basic.showNumber(Math.round((pumpStop - pumpStart) / 1000))
    basic.pause(2000)
    basic.clearScreen()
})
```

## Utiliser : étape 6

Comment le micro:bit sait-il combien de temps la pompe a fonctionné? Trouve les blocs qui le calculent.

~hint Dis-m'en plus!
- Le micro:bit sait toujours depuis combien de temps il est allumé. C'est ``||input:temps d'exécution (ms)||``.
- Quand on appuie sur A, il garde le temps d'exécution dans une **variable** appelée **pumpStart**.
- Quand la pompe s'arrête, il garde le temps d'exécution dans **pumpStop**.
- Quand on appuie sur B, il calcule **pumpStop moins pumpStart**, puis divise par 1000 pour changer les millisecondes en secondes.
hint~

```blocks
let pumpStart = 0
let pumpStop = 0
input.onButtonPressed(Button.A, function () {
    // @highlight
    pumpStart = input.runningTime()
    while (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
        fwdMotors.pump.timedRun(500)
        basic.pause(1000)
    }
    // @highlight
    pumpStop = input.runningTime()
})
input.onButtonPressed(Button.B, function () {
    basic.showLeds(`
        # # # # #
        # . # . #
        # . # # #
        # . . . #
        # # # # #
        `)
    basic.clearScreen()
    // @highlight
    basic.showNumber(Math.round((pumpStop - pumpStart) / 1000))
    basic.pause(2000)
    basic.clearScreen()
})
```

## Utiliser : étape 7

Pourquoi l'**ordre** de ces blocs est-il important? Qu'est-ce qui arriverait si ``||variables:définir pumpStop||`` venait **avant** la boucle ``||loops:tant que||``?

~hint Dis-m'en plus!
- pumpStop serait enregistré avant même que la pompe commence.
- pumpStart et pumpStop seraient presque pareils, alors B afficherait **0**.
- Comme pour l'ordre des opérations en maths, changer l'ordre du code change la réponse.
hint~

## Point de contrôle : Bravo! @showdialog

Ta ferme intelligente arrose la plante et chronomètre la pompe!

**Réfléchis :** Pourquoi une agricultrice ou un agriculteur voudrait-il savoir combien de temps la pompe a fonctionné?

Tu peux arrêter ici. Ou clique sur **Suivant** pour passer à la **Partie 2 : Modifier**.

## Partie 2 : Modifier @showdialog

Maintenant, tu vas changer le code pour apprendre comment il fonctionne.

Après chaque changement, clique sur `|Télécharger|` et teste ta ferme.

## Modifier : étape 1

Certaines plantes ont besoin d'un sol plus humide. Change **20** dans la boucle ``||loops:tant que||`` pour **40**.

Vide le verre du capteur, puis télécharge et appuie sur **A**. Qu'est-ce qui change? Appuie aussi sur **B**.

~hint Dis-m'en plus!
- La pompe fonctionne **plus longtemps**, jusqu'à ce que l'humidité atteigne 40 %.
- B affiche un plus grand nombre.
hint~

```blocks
let pumpStart = 0
let pumpStop = 0
input.onButtonPressed(Button.A, function () {
    pumpStart = input.runningTime()
    // @highlight
    while (fwdSensors.moisture1.isPastThreshold(40, fwdEnums.OverUnder.Under)) {
        fwdMotors.pump.timedRun(500)
        basic.pause(1000)
    }
    pumpStop = input.runningTime()
})
```

## Modifier : étape 2

Remets le nombre à **20**.

Maintenant, sors le capteur d'humidité **de** l'eau et tiens-le dans les airs. Qu'est-ce qui arrive?

~hint Dis-m'en plus!
- Rien ne se passe! Le capteur vérifie l'humidité seulement quand tu appuies sur **A**.
- Une vraie agricultrice ou un vrai agriculteur ne peut pas rester à côté de la ferme à appuyer sur un bouton toute la journée.
hint~

```blocks
let pumpStart = 0
let pumpStop = 0
// @highlight
input.onButtonPressed(Button.A, function () {
    pumpStart = input.runningTime()
    // @highlight
    while (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
        fwdMotors.pump.timedRun(500)
        basic.pause(1000)
    }
    pumpStop = input.runningTime()
})
```

## Modifier : étape 3

Faisons en sorte que la ferme vérifie l'humidité **toute seule**.

Ouvre ``||loops:Boucles||``. Glisse un bloc ``||loops:chaque 500 ms||``. Déplace tout le code de ``||input:lorsque le bouton A est pressé||`` à l'intérieur. Change **500** pour **10000**. Ensuite, supprime le bloc ``||input:lorsque le bouton A est pressé||`` vide.

Télécharge, puis sors le capteur de l'eau. Attends jusqu'à 10 secondes. Qu'est-ce qui arrive?

~hint Dis-m'en plus!
- 10000 ms, c'est **10 secondes**. Maintenant, la ferme vérifie l'humidité toutes les 10 secondes.
- Quand le capteur est sec, la pompe s'allume toute seule!
- 10 secondes, c'est bien pour tester. Une vraie ferme pourrait vérifier toutes les quelques minutes, ou toutes les heures.
hint~

```blocks
let pumpStart = 0
let pumpStop = 0
// @highlight
loops.everyInterval(10000, function () {
    pumpStart = input.runningTime()
    while (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
        fwdMotors.pump.timedRun(500)
        basic.pause(1000)
    }
    pumpStop = input.runningTime()
})
```

## Modifier : étape 4

Remets le capteur dans l'eau. Attends 10 secondes, puis appuie sur **B**.

Quel nombre vois-tu? Est-ce que c'est juste?

~hint Dis-m'en plus!
- B affiche **0**, même si la pompe a fonctionné avant!
- Toutes les 10 secondes, le code définit pumpStart et pumpStop, même quand le sol est déjà humide.
- Alors pumpStart et pumpStop sont presque pareils, et le temps est perdu.
hint~

## Modifier : étape 5

Corrigeons ce bogue. On veut chronométrer la pompe seulement quand le sol est **sec**.

Ouvre ``||logic:Logique||``. Glisse un bloc ``||logic:si alors||`` dans ``||loops:chaque 10000 ms||``. Déplace tout le code à l'intérieur.

Pour la condition, fais un clic droit sur ``||fwdSensors:moisture1 est en dessous de 20 %||`` et clique sur **Reproduire**. Mets la copie dans le **si**.

~hint Dis-m'en plus!
- Maintenant, le code du chronomètre s'exécute seulement quand le sol est sec.
- Télécharge et teste : arrose la plante, attends 10 secondes, puis appuie sur B. Le temps est gardé!
hint~

```blocks
let pumpStart = 0
let pumpStop = 0
loops.everyInterval(10000, function () {
    // @highlight
    if (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
        pumpStart = input.runningTime()
        while (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
            fwdMotors.pump.timedRun(500)
            basic.pause(1000)
        }
        pumpStop = input.runningTime()
    }
})
```

## C'est l'heure du défi! @showdialog

**Défi :** Une agricultrice ou un agriculteur ne peut pas voir ce que fait le code. Ajoutons des sons et des lumières pour montrer que la ferme fonctionne!

On veut :

- un **bip** chaque fois que la ferme vérifie le sol
- un **point rouge** qui tourne autour de l'anneau de DEL **pendant** l'arrosage
- que l'anneau de DEL devienne **vert** quand la plante est arrosée

## Défi : étape 1

Ouvre ``||music:Musique||``. Glisse ``||music:jouer tonalité Middle C pour 1 temps||`` dans ``||loops:chaque 10000 ms||``. Mets-le tout en haut, au-dessus du **si**.

Télécharge. Entends-tu un bip toutes les 10 secondes?

```blocks
let pumpStart = 0
let pumpStop = 0
loops.everyInterval(10000, function () {
    // @highlight
    music.play(music.tonePlayable(262, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
    if (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
        pumpStart = input.runningTime()
        while (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
            fwdMotors.pump.timedRun(500)
            basic.pause(1000)
        }
        pumpStop = input.runningTime()
    }
})
```

## Défi : étape 2

Au début de l'arrosage, efface l'anneau de DEL et allume une DEL rouge.

Ouvre ``||fwdLights:Lumières||``. Dans le **si**, au-dessus de ``||variables:définir pumpStart||``, ajoute :

- ``||fwdLights:définir tous les pixels de ledRing1 à||`` **noir**
- ``||fwdLights:définir le pixel de ledRing1||`` **1** à **rouge**

```blocks
let pumpStart = 0
let pumpStop = 0
loops.everyInterval(10000, function () {
    music.play(music.tonePlayable(262, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
    if (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
        // @highlight
        fwdLights.ledRing1.setAllPixelsColor(0x000000)
        // @highlight
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel1, 0xff0000)
        pumpStart = input.runningTime()
        while (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
            fwdMotors.pump.timedRun(500)
            basic.pause(1000)
        }
        pumpStop = input.runningTime()
    }
})
```

## Défi : étape 3

Maintenant, fais bouger le point rouge **pendant** que la plante est arrosée.

Glisse ``||fwdLights:tourner le motif de ledRing1 de||`` **1** dans la boucle ``||loops:tant que||``, sous ``||basic:pause||``.

~hint Dis-m'en plus!
- **Tourner** déplace chaque DEL d'une place autour de l'anneau.
- Comme c'est dans la boucle tant que, le point bouge chaque fois que la pompe fonctionne.
hint~

```blocks
let pumpStart = 0
let pumpStop = 0
loops.everyInterval(10000, function () {
    music.play(music.tonePlayable(262, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
    if (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
        fwdLights.ledRing1.setAllPixelsColor(0x000000)
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel1, 0xff0000)
        pumpStart = input.runningTime()
        while (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
            fwdMotors.pump.timedRun(500)
            basic.pause(1000)
            // @highlight
            fwdLights.ledRing1.rotate(1)
        }
        pumpStop = input.runningTime()
    }
})
```

## Défi : étape 4

Enfin, rends l'anneau **vert** quand l'arrosage est terminé.

Glisse ``||fwdLights:définir tous les pixels de ledRing1 à||`` sous ``||variables:définir pumpStop||``, dans le **si**. Règle-le à **vert**.

Télécharge et teste : sors le capteur de l'eau, puis observe!

~hint Dis-m'en plus!
- L'anneau reste vert jusqu'à la prochaine fois que le sol est sec.
- D'un coup d'œil, on peut voir que la plante a été arrosée.
hint~

```blocks
let pumpStart = 0
let pumpStop = 0
loops.everyInterval(10000, function () {
    music.play(music.tonePlayable(262, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
    if (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
        fwdLights.ledRing1.setAllPixelsColor(0x000000)
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel1, 0xff0000)
        pumpStart = input.runningTime()
        while (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
            fwdMotors.pump.timedRun(500)
            basic.pause(1000)
            fwdLights.ledRing1.rotate(1)
        }
        pumpStop = input.runningTime()
        // @highlight
        fwdLights.ledRing1.setAllPixelsColor(0x00ff00)
    }
})
```

## Point de contrôle : Excellent travail! @showdialog

Ta ferme intelligente arrose maintenant les plantes toute seule et montre ce qu'elle fait!

**Réfléchis :** Comment des fermes intelligentes comme celle-ci pourraient-elles aider à économiser l'eau?

Tu peux arrêter ici. Ou clique sur **Suivant** pour passer à la **Partie 3 : Créer**.

## Partie 3 : Créer @showdialog

C'est maintenant à ton tour!

**Défi :** Comment ta ferme intelligente pourrait-elle aider encore plus les agricultrices et agriculteurs? Ajoute ta propre idée au code.

Il n'y a pas d'étapes cette fois. Essaie ton idée, teste-la et change-la. Clique sur l'ampoule si tu as besoin d'idées.

## Créer

Ajoute ta propre idée à la ferme intelligente. Télécharge-la et teste-la.

~hint Besoin d'idées?
- Appuie sur **A+B** pour afficher le niveau d'humidité sur le micro:bit.
- Affiche une plante heureuse quand le sol est humide, et une plante triste quand il est sec.
- Utilise les boutons pour augmenter ou diminuer l'humidité visée.
- Change la couleur de l'anneau de DEL selon le niveau d'humidité.
hint~

## Réflexion @showdialog

Pense à ton projet :

- Quel défi as-tu rencontré? Comment l'as-tu surmonté?
- Qu'est-ce que tu aimerais apprendre de plus?

## Terminé! @showdialog

Excellent travail! Clique sur `|Terminé|` pour terminer le tutoriel.

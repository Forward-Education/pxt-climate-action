# Protection contre les inondations : pompe de puisard

```package
fwd-climate-action=github:Forward-Education/pxt-climate-action#v2.1.1
```

```template
// Appuie sur A+B pour arrêter la pompe tout de suite
input.onButtonPressed(Button.AB, function () {
    fwdMotors.pump.setActive(false)
})
// Touche le logo pour faire fonctionner la pompe à la main
input.onLogoEvent(TouchButtonEvent.Pressed, function () {
    fwdMotors.pump.timedRun(500)
})
// Vérifie sans arrêt à quel point le puisard est plein
basic.forever(function () {
    if (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Over)) {
        fwdMotors.pump.timedRun(500)
        for (let index = 0; index < 2; index++) {
            music.play(music.tonePlayable(262, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
            music.play(music.tonePlayable(392, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
        }
    }
})
```

## Bienvenue! @showdialog

Quand il pleut beaucoup, l'eau s'infiltre dans le sol et peut entrer dans les sous-sols. Une **pompe de puisard** est placée dans un trou, le puisard, à l'endroit le plus bas d'une maison. Quand le puisard se remplit d'eau, la pompe éloigne l'eau avant qu'elle n'inonde la maison.

Aujourd'hui, tu vas utiliser un **modèle de pompe de puisard** pour protéger une maison contre les inondations!

Construis ton modèle de pompe de puisard avant de commencer.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/ms-sumppump-render.webp" alt="Modèle de pompe de puisard" style="display: block; width: 60%; margin:auto;">

## Trois parties @showdialog

Ce tutoriel a trois parties :

1. **Utiliser :** Ton code est prêt. Découvre comment fonctionne ta pompe de puisard.
2. **Modifier :** Change le code pour pouvoir régler la pompe.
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

Le code de ta pompe de puisard est prêt. Voyons comment il fonctionne **avant** d'ajouter de l'eau.

Clique sur **Dis-m'en plus!** pour de l'aide. Clique sur l'ampoule pour de l'aide avec le code.

## Utiliser : étape 1

Regarde ton modèle de pompe de puisard. Selon toi, que représente chaque pièce dans une vraie maison?

~hint Dis-m'en plus!
- Le **contenant** avec le capteur d'humidité et la pompe est le **puisard**, où l'eau s'accumule.
- Le **capteur d'humidité** mesure à quel point le puisard est plein.
- La **pompe** fait sortir l'eau du puisard.
- Le **deuxième contenant** est l'endroit où va l'eau, comme un **égout pluvial** ou un coin de gazon loin de la maison.
- Le **micro:bit** est le cerveau. Il décide quand mettre la pompe en marche et faire sonner l'alarme.
- La **plaque de connexion** relie toutes les pièces et les alimente avec sa batterie.
hint~

## Utiliser : étape 2

Selon toi, que va-t-il se passer si tu touches le **logo** sur le devant du micro:bit? Essaie!

~hint Dis-m'en plus!
- La pompe fonctionne pendant une demi-seconde, puis s'arrête.
- 500 ms, c'est une demi-seconde.
- Comme ça, une personne peut faire fonctionner la pompe à la main.
hint~

```blocks
input.onLogoEvent(TouchButtonEvent.Pressed, function () {
    // @highlight
    fwdMotors.pump.timedRun(500)
})
```

## Utiliser : étape 3

Maintenant, trouve ``||input:lorsque le bouton A+B est pressé||``. Selon toi, à quoi sert-il?

~hint Dis-m'en plus!
- Il **arrête** la pompe tout de suite.
- C'est comme un **interrupteur d'urgence**. Tu peux l'utiliser n'importe quand pour arrêter la pompe pendant qu'elle fonctionne.
hint~

```blocks
input.onButtonPressed(Button.AB, function () {
    // @highlight
    fwdMotors.pump.setActive(false)
})
```

## Utiliser : étape 4

Avec le câble du capteur branché, tiens **doucement** le capteur d'humidité dans ton poing.

Que se passe-t-il?

~hint Dis-m'en plus!
- Le capteur sent l'humidité de ta main.
- La pompe se met en marche et le micro:bit fait sonner une alarme!
- Lâche le capteur, et tout s'arrête.
hint~

## Utiliser : étape 5

Regarde le code dans la boucle ``||basic:toujours||``.

À quel point le puisard doit-il être plein pour que la pompe se mette en marche?

~hint Dis-m'en plus!
- Le bloc **si** vérifie ``||fwdSensors:moisture1 est au-dessus de 20 %||``.
- Quand le puisard est **plein à plus de 20 %**, le code à l'intérieur s'exécute.
hint~

```blocks
basic.forever(function () {
    // @highlight
    if (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Over)) {
        fwdMotors.pump.timedRun(500)
        for (let index = 0; index < 2; index++) {
            music.play(music.tonePlayable(262, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
            music.play(music.tonePlayable(392, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
        }
    }
})
```

## Utiliser : étape 6

Quel bloc contrôle **combien de temps** la pompe fonctionne chaque fois?

~hint Dis-m'en plus!
- ``||fwdMotors:faire fonctionner pump pendant 500 ms||`` met la pompe en marche pendant 500 ms, c'est-à-dire une demi-seconde.
hint~

```blocks
basic.forever(function () {
    if (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Over)) {
        // @highlight
        fwdMotors.pump.timedRun(500)
        for (let index = 0; index < 2; index++) {
            music.play(music.tonePlayable(262, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
            music.play(music.tonePlayable(392, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
        }
    }
})
```

## Utiliser : étape 7

Trouve la boucle ``||loops:répéter||``. À quoi sert-elle?

~hint Dis-m'en plus!
- Une boucle ``||loops:répéter||`` exécute les blocs qu'elle contient un certain nombre de fois. Celle-ci se répète **2** fois.
- À l'intérieur, deux blocs ``||music:jouer tonalité||`` font le son de l'alarme.
- L'alarme avertit les personnes dans la maison que la pompe de puisard fonctionne.
hint~

```blocks
basic.forever(function () {
    if (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Over)) {
        fwdMotors.pump.timedRun(500)
        // @highlight
        for (let index = 0; index < 2; index++) {
            music.play(music.tonePlayable(262, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
            music.play(music.tonePlayable(392, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
        }
    }
})
```

## Sécurité avec l'eau @showdialog

**Important!** L'eau et l'électronique ne font pas bon ménage. Avant d'utiliser de l'eau :

- Garde les contenants d'eau **loin de ton ordinateur**.
- Garde l'eau loin du **micro:bit**, de la **plaque de connexion**, de la **batterie** et des **câbles**. Seuls le bout du capteur d'humidité, le tube et une pompe noire devraient toucher l'eau.
- Place ton modèle sur un plateau ou sur un essuie-tout pour attraper les dégâts.
- Si de l'eau se renverse, débranche le micro:bit de l'ordinateur, éteins la plaque de connexion et avertis ton enseignante ou ton enseignant.

## Utiliser : étape 8

Prépare ton modèle pour l'eau :

- Remets le capteur d'humidité dans le contenant du **puisard**.
- **Pompe noire :** mets la pompe dans le contenant du puisard.
- **Pompe blanche :** ne mets **pas** la pompe dans l'eau. Garde-la à l'extérieur du contenant.
- Assure-toi que le tube est bien fixé à la pompe. Mets l'autre bout dans le **deuxième** contenant.

## Utiliser : étape 9

Verse lentement de l'eau dans le contenant du puisard.

Que se passe-t-il quand il est **plein à plus de 20 %**?

~hint Dis-m'en plus!
- La pompe se met en marche et l'alarme sonne.
- La pompe continue d'envoyer l'eau dans le deuxième contenant jusqu'à ce que le puisard soit plein à moins de 20 %.
- Si tu dois arrêter la pompe, appuie sur **A+B**.
hint~

## Utiliser : étape 10

Pense à une vraie maison. Que représente l'eau que tu as versée dans le puisard?

~hint Dis-m'en plus!
- L'eau représente une **journée de pluie**!
- La pluie s'infiltre dans le sol et fait monter la **nappe phréatique**. L'eau s'écoule dans le puisard.
- La pompe de puisard l'éloigne avant qu'elle n'inonde la maison.
hint~

## Point de contrôle : Bravo! @showdialog

Ta pompe de puisard protège la maison contre les inondations!

**Réfléchis :** Notre modèle utilise un **son** pour avertir les gens que la pompe est en marche. De quelle autre façon pourrait-il les avertir?

Tu peux arrêter ici. Ou clique sur **Suivant** pour passer à la **Partie 2 : Modifier**.

## Partie 2 : Modifier @showdialog

Maintenant, tu vas changer le code pour personnaliser ta pompe de puisard.

Après chaque changement, clique sur `|Télécharger|` et teste ton modèle. Tu peux tester avec ta main ou avec de l'eau.

## Modifier : étape 1

Faisons en sorte que la pompe enlève **plus** d'eau chaque fois qu'elle se met en marche.

Change ``||fwdMotors:faire fonctionner pump pendant 500 ms||`` dans la boucle ``||basic:toujours||`` pour que la pompe fonctionne **deux fois plus longtemps**.

~hint Dis-m'en plus!
- 500 ms, c'est une demi-seconde. Deux fois plus longtemps, c'est **1000 ms**, ou 1 seconde.
hint~

```blocks
basic.forever(function () {
    if (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Over)) {
        // @highlight
        fwdMotors.pump.timedRun(1000)
        for (let index = 0; index < 2; index++) {
            music.play(music.tonePlayable(262, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
            music.play(music.tonePlayable(392, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
        }
    }
})
```

## Modifier : étape 2

Selon la maison, la pompe pourrait devoir se mettre en marche à des niveaux différents. Gardons le niveau dans une **variable** pour pouvoir le changer facilement.

Ouvre ``||variables:Variables||`` et clique sur **Créer une variable...**. Nomme-la **threshold**.

Glisse ``||variables:définir threshold à||`` dans ``||basic:au démarrage||``. Règle-le à **25**.

~hint Dis-m'en plus!
- Une **variable** garde une valeur que ton code peut utiliser et changer.
- **Threshold** veut dire **seuil** en anglais : le niveau où quelque chose commence à se produire.
hint~

```blocks
let threshold = 0
// @highlight
threshold = 25
```

## Modifier : étape 3

Maintenant, utilise la variable dans le bloc **si**.

Glisse un bloc ``||variables:threshold||`` dans ``||fwdSensors:moisture1 est au-dessus de 20 %||``, à la place de **20**.

Télécharge et teste. Quand la pompe se met-elle en marche maintenant?

~hint Dis-m'en plus!
- La pompe se met maintenant en marche quand le puisard est plein à plus de **25 %**.
- Le code prend maintenant le niveau dans la variable, alors on peut le changer pendant que le code s'exécute!
hint~

```blocks
let threshold = 0
threshold = 25
basic.forever(function () {
    // @highlight
    if (fwdSensors.moisture1.isPastThreshold(threshold, fwdEnums.OverUnder.Over)) {
        fwdMotors.pump.timedRun(1000)
        for (let index = 0; index < 2; index++) {
            music.play(music.tonePlayable(262, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
            music.play(music.tonePlayable(392, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
        }
    }
})
```

## C'est l'heure du défi! @showdialog

**Défi :** Permets à une personne de changer le seuil **sans** changer le code!

On veut que :

- le bouton **A** **baisse** le seuil de 5
- le bouton **B** **monte** le seuil de 5
- le micro:bit **montre** le nouveau seuil chaque fois

## Défi : étape 1

Ouvre ``||input:Entrée||``. Glisse un bloc ``||input:lorsque le bouton A est pressé||``.

Ajoute ``||variables:modifier threshold de||`` à l'intérieur. Change **1** pour **-5**.

~hint Dis-m'en plus!
- **-5** fait **baisser** le seuil de 5 chaque fois que tu appuies sur A.
hint~

```blocks
let threshold = 0
input.onButtonPressed(Button.A, function () {
    // @highlight
    threshold += -5
})
```

## Défi : étape 2

Maintenant, montre le nouveau seuil. Ajoute ces blocs sous ``||variables:modifier threshold de||``, dans cet ordre :

1. ``||basic:montrer nombre||``, avec un bloc ``||variables:threshold||`` à l'intérieur
2. ``||basic:pause (ms)||`` réglé à **1000**
3. ``||basic:effacer l’écran||``

Télécharge et appuie sur A. Vois-tu le seuil?

```blocks
let threshold = 0
input.onButtonPressed(Button.A, function () {
    // @highlight
    threshold += -5
    // @highlight
    basic.showNumber(threshold)
    // @highlight
    basic.pause(1000)
    // @highlight
    basic.clearScreen()
})
```

## Défi : étape 3

Maintenant, fais la même chose pour le bouton **B**, mais pour faire **monter** le seuil.

Fais un clic droit sur ``||input:lorsque le bouton A est pressé||`` et clique sur **Reproduire**. Change **A** pour **B**. Change **-5** pour **5**.

```blocks
let threshold = 0
input.onButtonPressed(Button.B, function () {
    // @highlight
    threshold += 5
    // @highlight
    basic.showNumber(threshold)
    // @highlight
    basic.pause(1000)
    // @highlight
    basic.clearScreen()
})
```

## Défi : étape 4

Télécharge et teste avec de l'eau. Appuie quelques fois sur **A**, puis sur **B**.

Comment le changement de seuil change-t-il le moment où la pompe se met en marche?

~hint Dis-m'en plus!
- Un seuil **plus bas** met la pompe en marche plus tôt, quand il y a moins d'eau. Elle fonctionne **plus souvent**.
- Un seuil **plus haut** attend qu'il y ait plus d'eau. Elle fonctionne **moins souvent**.
hint~

## Point de contrôle : Excellent travail! @showdialog

Ta pompe de puisard peut maintenant être réglée avec les boutons!

**Réfléchis :** Pourquoi une personne voudrait-elle changer le moment où sa pompe de puisard se met en marche?

Tu peux arrêter ici. Ou clique sur **Suivant** pour passer à la **Partie 3 : Créer**.

## Partie 3 : Créer @showdialog

C'est à ton tour!

**Défi :** Comment ta pompe de puisard pourrait-elle protéger une maison encore mieux? Ajoute ta propre idée au code.

Il n'y a pas d'étapes cette fois. Essaie ton idée, teste-la et modifie-la. Clique sur l'ampoule si tu as besoin d'idées.

## Créer

Ajoute ta propre idée à la pompe de puisard. Télécharge et teste-la.

~hint Besoin d'idées?
- Empêche le seuil de descendre sous 0 ou de monter au-dessus de 100.
- Utilise un anneau de DEL pour montrer à quel point le puisard est plein.
- Fais un son d'alarme différent, ou fais clignoter l'écran du micro:bit.
- Montre le niveau d'humidité quand tu touches le logo.
hint~

## Réflexion @showdialog

Pense à ton projet :

- Quel a été un défi? Comment l'as-tu résolu?
- Comment les pompes de puisard pourraient-elles aider à protéger une ville pendant de grosses tempêtes?

## Terminé! @showdialog

Excellent travail! Clique sur `|Terminé|` pour terminer le tutoriel.

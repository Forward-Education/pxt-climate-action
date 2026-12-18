# Composteur rotatif solaire

```package
fwd-climate-action=github:Forward-Education/pxt-climate-action#v2.1.1
```

```template
// Vérifier la lumière du soleil sans arrêt
basic.forever(function () {
    // Tant qu'il y a beaucoup de soleil, faire tourner le composteur, puis le laisser reposer
    while (fwdSensors.solar1.isPastThreshold(95, fwdEnums.OverUnder.Over)) {
        fwdMotors.setSpeed(fwdBase.leftServo, 50)
        basic.pause(2000)
        fwdMotors.setSpeed(fwdBase.leftServo, 0)
        basic.pause(5000)
    }
})
```

## Bienvenue! @showdialog

Les restes de nourriture n'ont pas besoin d'aller à la poubelle! Dans un **composteur rotatif**, de minuscules êtres vivants appelés **décomposeurs** transforment les restes en terre riche. Tourner le composteur ajoute de l'air, ce qui les aide à travailler plus vite.

Aujourd'hui, tu vas utiliser un **composteur rotatif** qui fonctionne grâce au soleil.

Construis ton composteur rotatif avant de commencer.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/es-compost-render.webp" alt="Composteur rotatif" style="display: block; width: 60%; margin:auto;">

## Trois parties @showdialog

Ce tutoriel a trois parties :

1. **Utiliser :** Ton code est prêt. Découvre comment fonctionne ton composteur rotatif.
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

Le code de ton composteur rotatif est prêt. Voyons ce qu'il fait!

Clique sur **Dis-m'en plus!** pour de l'aide. Clique sur l'ampoule pour de l'aide avec le code.

## Utiliser : étape 1

Regarde ton composteur rotatif. Peux-tu nommer toutes ses pièces?

~hint Dis-m'en plus!
- **Blocs de construction :** une plaque de base, un cercle, trois connecteurs cubes, trois cadres blancs moyens, deux cadres blancs moyens avec des trous pour le servomoteur et un cadre vert mince
- **Pièces robotiques :** une plaque de connexion, un micro:bit, un servomoteur et un capteur solaire
hint~

## Utiliser : étape 2

Selon toi, comment les pièces fonctionnent-elles ensemble pour transformer les restes en terre?

~hint Dis-m'en plus!
- Les **blocs de construction** forment le composteur qui contient les restes. Le cadre vert mince est la porte!
- Le **servomoteur** fait tourner le composteur pour mélanger les restes et faire entrer de l'air.
- Le **capteur solaire** vérifie s'il y a assez de soleil pour alimenter le moteur.
- Le **micro:bit** est le cerveau. Il exécute le code qui dit au moteur quand tourner.
hint~

## Utiliser : étape 3

Lis le code. Selon toi, quand le composteur va-t-il tourner?

Teste-le! Éclaire le capteur solaire avec une lampe de poche pendant 10 à 30 secondes. La lampe de poche, c'est comme le soleil. Avais-tu raison?

~hint Dis-m'en plus!
- Le composteur tourne seulement quand le capteur solaire détecte **beaucoup** de lumière (plus de 95 %).
- Tant que la lumière est allumée, le composteur tourne pendant 2 secondes, puis se repose pendant 5 secondes. Ça recommence.
- Quand tu enlèves la lumière, il s'arrête.
hint~

```blocks
basic.forever(function () {
    // @highlight
    while (fwdSensors.solar1.isPastThreshold(95, fwdEnums.OverUnder.Over)) {
        fwdMotors.setSpeed(fwdBase.leftServo, 50)
        basic.pause(2000)
        fwdMotors.setSpeed(fwdBase.leftServo, 0)
        basic.pause(5000)
    }
})
```

## Utiliser : étape 4

Le code utilise deux **boucles**. Une boucle fait que du code s'exécute plus d'une fois. Peux-tu trouver les deux?

~hint Dis-m'en plus!
- ``||basic:toujours||`` s'exécute tout le temps. Il vérifie la lumière du soleil sans arrêt.
- ``||loops:tant que||`` répète le code à l'intérieur **tant que** quelque chose est vrai. Ici, il fait tourner le composteur tant qu'il y a beaucoup de soleil.
hint~

```blocks
// @highlight
basic.forever(function () {
    // @highlight
    while (fwdSensors.solar1.isPastThreshold(95, fwdEnums.OverUnder.Over)) {
        fwdMotors.setSpeed(fwdBase.leftServo, 50)
        basic.pause(2000)
        fwdMotors.setSpeed(fwdBase.leftServo, 0)
        basic.pause(5000)
    }
})
```

## Utiliser : étape 5

Combien ton composteur peut-il contenir?

Utilise une règle pour mesurer la **longueur**, la **largeur** et la **hauteur** de l'intérieur de ton composteur en centimètres. Ensuite, calcule son **volume**.

~hint Dis-m'en plus!
- Volume = longueur × largeur × hauteur
- Ta réponse est en **centimètres cubes** (cm³).
- 1 cm³ contient la même quantité que 1 millilitre (mL).
hint~

## Utiliser : étape 6

Ta classe a **720 mL** de restes de nourriture à composter.

- Combien de composteurs comme le tien te faudrait-il?
- Et si tu construisais plutôt un **grand** composteur? Quelles longueur, largeur et hauteur pourrait-il avoir?

~hint Dis-m'en plus!
- Nombre de composteurs : divise 720 par le volume de ton composteur. Arrondis vers le haut!
- Un grand composteur : choisis une longueur et une largeur, comme 10 cm et 6 cm. Alors, la hauteur = 720 ÷ (10 × 6) = 12 cm.
- Vérifie : 10 × 6 × 12 = 720. Il y a plusieurs bonnes réponses!
hint~

## Point de contrôle : Bravo! @showdialog

Ton composteur rotatif fonctionne!

**Réfléchis :** Pourquoi est-ce bon pour la planète de composter les restes de nourriture au lieu de les jeter?

Tu peux arrêter ici. Ou clique sur **Suivant** pour passer à la **Partie 2 : Modifier**.

## Partie 2 : Modifier @showdialog

Maintenant, tu vas changer le code pour comprendre comment il fonctionne.

Après chaque changement, clique sur `|Télécharger|` et teste ton composteur.

## Modifier : étape 1

Change **95** dans ``||fwdSensors:solar1 est au-dessus de 95 %||`` pour **50**. Télécharge et teste avec et sans la lampe de poche.

Qu'est-ce qui change?

~hint Dis-m'en plus!
- Ce nombre s'appelle le **seuil**. Il décide combien de lumière, c'est assez.
- Avec un seuil plus bas, le composteur tourne même avec une lumière plus faible.
- Il pourrait même tourner avec seulement les lumières de la classe allumées!
hint~

```blocks
basic.forever(function () {
    // @highlight
    while (fwdSensors.solar1.isPastThreshold(50, fwdEnums.OverUnder.Over)) {
        fwdMotors.setSpeed(fwdBase.leftServo, 50)
        basic.pause(2000)
        fwdMotors.setSpeed(fwdBase.leftServo, 0)
        basic.pause(5000)
    }
})
```

## Modifier : étape 2

Remets le seuil à **95**.

```blocks
basic.forever(function () {
    // @highlight
    while (fwdSensors.solar1.isPastThreshold(95, fwdEnums.OverUnder.Over)) {
        fwdMotors.setSpeed(fwdBase.leftServo, 50)
        basic.pause(2000)
        fwdMotors.setSpeed(fwdBase.leftServo, 0)
        basic.pause(5000)
    }
})
```

## Modifier : étape 3

Trouve les deux blocs ``||fwdMotors:définir leftServo à||``. Lequel fait démarrer le composteur? Lequel l'arrête?

Change **50** pour **100**. Ensuite, essaie **-50**. Que se passe-t-il?

~hint Dis-m'en plus!
- **50 %** fait démarrer le composteur. **0 %** l'arrête.
- **100 %** le fait tourner plus vite.
- Un signe moins, comme **-50 %**, le fait tourner dans l'**autre sens**!
hint~

```blocks
basic.forever(function () {
    while (fwdSensors.solar1.isPastThreshold(95, fwdEnums.OverUnder.Over)) {
        // @highlight
        fwdMotors.setSpeed(fwdBase.leftServo, 100)
        basic.pause(2000)
        // @highlight
        fwdMotors.setSpeed(fwdBase.leftServo, 0)
        basic.pause(5000)
    }
})
```

## Modifier : étape 4

Les deux blocs ``||basic:pause||`` contrôlent **combien de temps** le composteur tourne et combien de temps il se repose. 1000 ms, c'est 1 seconde.

Un composteur doit tourner assez pour mélanger les restes, mais tourner trop souvent gaspille de l'énergie. Fais une petite recherche : à quelle fréquence faut-il tourner un composteur rotatif? Change les nombres des pauses selon ce que tu apprends.

~hint Dis-m'en plus!
- La première pause, c'est le temps pendant lequel le composteur **tourne**.
- La deuxième pause, c'est le temps pendant lequel il **se repose**.
- Un vrai composteur pourrait se reposer pendant des heures ou des jours! Pour tester, garde des petits nombres, pour ne pas attendre trop longtemps.
hint~

```blocks
basic.forever(function () {
    while (fwdSensors.solar1.isPastThreshold(95, fwdEnums.OverUnder.Over)) {
        fwdMotors.setSpeed(fwdBase.leftServo, 50)
        // @highlight
        basic.pause(3000)
        fwdMotors.setSpeed(fwdBase.leftServo, 0)
        // @highlight
        basic.pause(10000)
    }
})
```

## C'est l'heure du défi! @showdialog

**Défi :** Montrons sur l'écran du micro:bit ce que fait le composteur.

On veut :

- un symbole qui **tourne** pendant que le composteur tourne
- un symbole de **repos** pendant qu'il attend

## Défi : étape 1

Ouvre ``||basic:Base||``. Glisse un bloc ``||basic:montrer LEDs||`` **sous** le bloc qui fait démarrer le composteur.

Dessine un symbole qui veut dire « tourner » pour toi, comme une roue.

~hint Dis-m'en plus!
- Clique sur les cases pour allumer et éteindre les DEL.
- L'exemple montre un cercle, comme une roue. Le tien peut être différent!
hint~

```blocks
basic.forever(function () {
    while (fwdSensors.solar1.isPastThreshold(95, fwdEnums.OverUnder.Over)) {
        fwdMotors.setSpeed(fwdBase.leftServo, 50)
        // @highlight
        basic.showLeds(`
            . # # # .
            # . . . #
            # . . . #
            # . . . #
            . # # # .
            `)
        basic.pause(3000)
        fwdMotors.setSpeed(fwdBase.leftServo, 0)
        basic.pause(10000)
    }
})
```

## Défi : étape 2

Glisse un autre bloc ``||basic:montrer LEDs||`` **sous** le bloc qui arrête le composteur.

Dessine un symbole qui veut dire « repos ».

Télécharge et teste avec la lampe de poche. L'écran change-t-il quand le composteur tourne et se repose?

```blocks
basic.forever(function () {
    while (fwdSensors.solar1.isPastThreshold(95, fwdEnums.OverUnder.Over)) {
        fwdMotors.setSpeed(fwdBase.leftServo, 50)
        basic.showLeds(`
            . # # # .
            # . . . #
            # . . . #
            # . . . #
            . # # # .
            `)
        basic.pause(3000)
        fwdMotors.setSpeed(fwdBase.leftServo, 0)
        // @highlight
        basic.showLeds(`
            . . . . .
            . . . . .
            # # # # #
            . . . . .
            . . . . .
            `)
        basic.pause(10000)
    }
})
```

## Point de contrôle : Excellent travail! @showdialog

Ton composteur rotatif montre maintenant ce qu'il fait!

**Réfléchis :** Pourquoi est-ce utile qu'une machine montre aux gens ce qu'elle fait?

Tu peux arrêter ici. Ou clique sur **Suivant** pour passer à la **Partie 3 : Créer**.

## Partie 3 : Créer @showdialog

C'est à ton tour!

**Défi :** Comment ton composteur rotatif pourrait-il fonctionner encore mieux? Ajoute ta propre idée au code.

Il n'y a pas d'étapes cette fois. Essaie ton idée, teste-la et modifie-la. Clique sur l'ampoule si tu as besoin d'idées.

## Créer

Ajoute ta propre idée au composteur rotatif. Télécharge et teste-la.

~hint Besoin d'idées?
- Compte combien de fois le composteur tourne. Appuie sur **A** pour montrer le compte.
- Joue un son quand le composteur commence à tourner.
- Appuie sur **B** pour montrer le niveau de lumière du capteur solaire.
- Fais-le tourner dans un sens, puis dans l'autre, pour mieux mélanger les restes.
hint~

## Réflexion @showdialog

Pense à ton projet :

- Quel a été un défi? Comment l'as-tu résolu?
- Qu'est-ce que tu aimerais apprendre de plus?

## Terminé! @showdialog

Excellent travail! Clique sur `|Terminé|` pour terminer le tutoriel.

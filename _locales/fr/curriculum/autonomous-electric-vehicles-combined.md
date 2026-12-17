# Véhicules électriques autonomes du futur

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

## Bienvenue! @showdialog

Les véhicules électriques remplacent les voitures à essence, et plusieurs peuvent maintenant contourner des obstacles par eux-mêmes. Ils utilisent des capteurs pour voir la route et un ordinateur pour décider quoi faire.

Aujourd'hui, tu vas programmer un **véhicule électrique autonome** qui se conduit tout seul et évite les obstacles.

Construis ton véhicule électrique avant de commencer.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/gr11-electriccar-render.png" alt="Projet de véhicule électrique" style="display: block; width: 60%; margin:auto;">

## Trois parties @showdialog

Ce tutoriel a trois parties :

1. **Utiliser :** Ton code est prêt. Fais rouler ton véhicule.
2. **Modifier :** Ajuste et améliore la façon dont ton véhicule évite les obstacles.
3. **Créer :** Invente quelque chose de nouveau.

Tu peux arrêter après n'importe quelle partie. Ton travail est sauvegardé.

## Prépare-toi @showdialog

Allume ta plaque de connexion. Branche ton micro:bit à ton ordinateur.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/pluganim.webp" style="display: block; width: 50%; margin:auto;">

## Jumelle ton micro:bit @showdialog

Clique sur les trois points à côté du bouton `|Télécharger|`. Clique sur **Connecter l'appareil**. Suis les étapes pour jumeler ton micro:bit.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/pairmicrobitGIF.webp" alt="Jumelle ton micro:bit" style="display: block; width: 60%; margin:auto;">

## Télécharger

Clique sur `|Télécharger|` pour envoyer le code de départ à ton micro:bit.

## Partie 1 : Utiliser @showdialog

Le code de ton véhicule est déjà dans l'espace de travail. Découvrons comment il fonctionne.

1. Suis les instructions en haut de l'écran.
2. Clique sur **Dis-m'en plus!** pour plus d'information.
3. Clique sur l'ampoule pour de l'aide avec le code.

## Utiliser : étape 1

Regarde ton véhicule. Quelle pièce fonctionne comme l'**unité de commande électronique** d'une voiture, le « cerveau » qui prend les décisions?

~hint Dis-m'en plus!
- Le **micro:bit** est le cerveau. Il exécute le code et prend des décisions, comme l'unité de commande électronique d'un vrai véhicule.
hint~

## Utiliser : étape 2

Quelle pièce fonctionne comme la **batterie** d'un véhicule électrique? Quelle pièce fonctionne comme ses **capteurs à ultrasons**?

~hint Dis-m'en plus!
- La **plaque de connexion** a une batterie intégrée. Elle alimente tout le projet, comme la batterie d'un véhicule alimente tout, des moteurs aux phares.
- Le **capteur sonar** fonctionne comme les capteurs à ultrasons des vrais véhicules. Il détecte les obstacles pour que le véhicule puisse éviter les collisions.
hint~

## Utiliser : étape 3

Regarde le code. Pourquoi penses-tu qu'on utilise la variable ``||variables:IsDrivingEnabled||``? Qu'est-ce qui pourrait arriver sans elle?

~hint Dis-m'en plus!
- ``||variables:IsDrivingEnabled||`` fonctionne comme un interrupteur marche/arrêt pour la conduite.
- Sans elle, le véhicule commencerait à rouler dès que la plaque de connexion s'allume, et continuerait jusqu'à ce qu'on l'éteigne.
hint~

## Utiliser : étape 4

Que penses-tu qu'il va arriver quand tu appuies sur **A**? Et sur **B**?

~hint Dis-m'en plus!
- **A** active la conduite, comme quand on appuie sur l'accélérateur.
- **B** désactive la conduite, comme quand on appuie sur le frein.
- C'est exactement pour ça qu'on a créé ``||variables:IsDrivingEnabled||`` : pour contrôler quand le véhicule bouge.
hint~

```blocks
input.onButtonPressed(Button.A, function () {
    IsDrivingEnabled = true
})
input.onButtonPressed(Button.B, function () {
    IsDrivingEnabled = false
})
```

## Utiliser : étape 5

Regarde le code dans ``||basic:toujours||``. Que penses-tu qu'il va faire?

Fais une prédiction. Ensuite, débranche ton véhicule, pose-le sur le plancher et appuie sur **A**. Appuie sur **B** pour l'arrêter.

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

## Utiliser : étape 6

Trouve ``||fwdSensors:sonar1 est en dessous de 0.5 m||`` dans le code. Qu'est-ce que cela veut dire pour ton véhicule?

~hint Dis-m'en plus!
- Le capteur sonar vérifie s'il y a quelque chose à **moins de 0,5 m** (50 cm).
- C'est une **expression booléenne** : elle est soit vraie, soit fausse.
- Si elle est vraie, le code sous **si** s'exécute. Si elle est fausse, le code sous **sinon** s'exécute.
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

## Utiliser : étape 7

Que fait le véhicule quand il y a quelque chose sur son chemin? Que fait-il quand le chemin est libre?

~hint Dis-m'en plus!
- **Chemin libre :** ``||fwdMotors:démarrer la conduite gauche à 50 % droite à -50 %||`` fait avancer le véhicule et il continue, pendant que le sonar continue de vérifier.
- **Obstacle :** ``||fwdMotors:définir la gauche à 50 % et la droite à 50 % pendant 500 ms||`` fait tourner le véhicule vers la droite pendant une demi-seconde, puis la boucle vérifie de nouveau.
- Les moteurs gauche et droit sont orientés dans des directions opposées. C'est pourquoi « avancer » utilise un nombre positif et un nombre négatif.
hint~

## Utiliser : étape 8

Testons-le! Installe quelques obstacles, comme des livres, des boîtes ou un mur. Fais rouler ton véhicule vers eux quelques fois.

Reviens ici quand tu as terminé.

## Utiliser : étape 9

Te revoilà!

- Quels obstacles as-tu utilisés?
- Ton véhicule les a-t-il bien évités?
- Quand est-il resté coincé ou a-t-il frappé quelque chose?
- Comment pourrais-tu l'améliorer?

## Point de contrôle : Bravo! @showdialog

Ton véhicule autonome se conduit tout seul!

**Réfléchis :** Qu'est-ce qu'un vrai véhicule autonome devrait pouvoir gérer que le tien ne peut pas encore?

Tu peux arrêter ici. Ou clique sur **Suivant** pour passer à la **Partie 2 : Modifier**.

## Partie 2 : Modifier @showdialog

Maintenant, tu vas ajuster et améliorer la façon dont ton véhicule évite les obstacles.

Après chaque changement :

1. Branche ton micro:bit et clique sur `|Télécharger|`.
2. Débranche-le et teste ton véhicule sur le plancher.

## Modifier : étape 1

Qu'est-ce qui arrive si le véhicule attend d'être **plus près** d'un obstacle avant de tourner?

Change **0.5** dans ``||fwdSensors:sonar1 est en dessous de 0.5 m||`` pour **0.2**. Télécharge et teste.

~hint Dis-m'en plus!
- Le véhicule s'approche maintenant davantage avant de tourner.
- Une distance plus petite veut dire moins de fausses alertes causées par des objets qui ne sont pas vraiment dans le chemin.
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

## Modifier : étape 2

Essaie d'autres distances, comme **0.1**, **0.3** et **0.7** m. Prédis ce qui va arriver chaque fois, puis teste.

Comment la **forme** d'un obstacle pourrait-elle changer ce que le sonar détecte?

~hint Dis-m'en plus!
- Teste au même endroit chaque fois, pour que tes résultats soient justes.
- Le son rebondit mieux sur les surfaces plates et dures. Les objets mous ou en angle peuvent être plus difficiles à détecter.
hint~

## Modifier : étape 3

Quelle distance a le mieux fonctionné? Règle ``||fwdSensors:sonar1 est en dessous de||`` à cette valeur.

## Modifier : étape 4

Les vrais véhicules sont **étalonnés** : des ingénieures et ingénieurs les testent et les ajustent jusqu'à ce qu'ils fonctionnent parfaitement.

Étalonnons le virage. Change **500** dans ``||fwdMotors:définir la gauche à 50 % et la droite à 50 % pendant 500 ms||``. Teste jusqu'à ce que ton véhicule fasse environ un **quart de tour** (90°).

~hint Dis-m'en plus!
- Un plus grand nombre veut dire un virage plus long et plus grand.
- Marque le plancher avec du ruban adhésif pour mesurer le virage.
- Chaque véhicule est un peu différent. Ton nombre ne sera peut-être pas le même que celui d'une ou d'un camarade.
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

## Modifier : étape 5

Est-ce que ton véhicule roule en **ligne droite**? Ou est-ce qu'il dévie?

S'il dévie, ajuste une des vitesses dans ``||fwdMotors:démarrer la conduite gauche à 50 % droite à -50 %||`` jusqu'à ce qu'il roule droit.

~hint Dis-m'en plus!
- Deux moteurs ne sont jamais exactement pareils, alors un côté peut être un peu plus rapide.
- S'il dévie vers la **droite**, le moteur gauche est plus rapide. Essaie une vitesse gauche plus petite, comme **45**.
- S'il dévie vers la **gauche**, le moteur droit est plus rapide. Essaie une vitesse droite plus proche de zéro, comme **-45**.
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

## C'est l'heure du défi! @showdialog

Avec une distance de sonar plus courte, ton véhicule peut se retrouver coincé. Tourner ne suffit pas toujours.

Apprenons-lui une routine plus sécuritaire pour les obstacles : **s'arrêter**, **attendre**, **reculer**, puis **tourner**.

## Défi : étape 1

D'abord, le véhicule doit s'arrêter tout de suite quand il voit un obstacle.

Ouvre ``||fwdMotors:Moteurs||``. Glisse ``||fwdMotors:arrêter les moteurs||`` tout en **haut** de la section **si**, au-dessus du bloc de virage.

~hint Dis-m'en plus!
- Ça fonctionne comme le freinage d'urgence des vrais véhicules.
- S'arrêter d'abord donne une chance à l'obstacle de se déplacer.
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

## Défi : étape 2

Maintenant, ajoute une courte attente. Ouvre ``||basic:Base||``. Glisse ``||basic:pause (ms)||`` sous ``||fwdMotors:arrêter les moteurs||``. Règle-la à **1000** ms (1 seconde).

~hint Dis-m'en plus!
- La pause donne au véhicule un moment pour « décider », comme une conductrice ou un conducteur à une intersection.
- Elle rend aussi les mouvements du véhicule plus faciles à voir et à ajuster pendant les tests.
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

## Défi : étape 3

Maintenant, aide le véhicule à s'éloigner de l'obstacle.

Glisse un bloc ``||fwdMotors:définir la gauche à 50 % et la droite à -50 % pendant 1000 ms||`` sous la pause. Change les vitesses pour qu'il recule.

~hint Dis-m'en plus!
- Reculer, c'est le contraire d'avancer. Inverse les deux signes : gauche **-50**, droite **50**.
- Reculer d'abord donne au véhicule de l'espace pour tourner.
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

## Défi : étape 4

Teste ton véhicule dans un endroit serré, comme un coin ou un passage étroit.

Est-ce qu'il s'en sort mieux qu'avant? Qu'est-ce que tu changerais ensuite?

## Point de contrôle : Excellent travail! @showdialog

Ton véhicule a maintenant une routine complète pour éviter les obstacles!

**Réfléchis :** Pourquoi les vrais véhicules autonomes doivent-ils être testés dans autant de conditions différentes?

Tu peux arrêter ici. Ou clique sur **Suivant** pour passer à la **Partie 3 : Créer**.

## Partie 3 : Créer @showdialog

C'est maintenant à ton tour d'inventer!

**Défi :** Comment ton véhicule pourrait-il rouler de façon plus sécuritaire, plus efficace, ou plus comme un vrai véhicule autonome? Ajoute ta propre idée au code.

Il n'y a pas d'étapes cette fois. Teste tes idées, change-les et teste de nouveau. Clique sur l'ampoule si tu as besoin d'idées.

## Créer

Ajoute ta propre idée à ton véhicule. Télécharge-la et teste-la.

~hint Besoin d'idées?
- **Ralentir près des obstacles :** utilise ``||fwdSensors:distance de sonar1 (m)||`` pour rouler plus lentement quand les objets se rapprochent, et économiser la batterie.
- Tourne à gauche ou à droite au hasard, pour que le véhicule ne reste pas coincé dans le même motif.
- Affiche une flèche ou une icône sur le micro:bit pour que les gens autour sachent ce que le véhicule va faire.
- Compte combien d'obstacles le véhicule évite et affiche le total quand tu appuies sur **B**.
hint~

## Réflexion @showdialog

Pense à ton projet :

- Quel défi as-tu rencontré? Comment l'as-tu surmonté?
- Qu'est-ce que tu aimerais apprendre de plus?

## Terminé! @showdialog

Excellent travail! Clique sur `|Terminé|` pour terminer le tutoriel.

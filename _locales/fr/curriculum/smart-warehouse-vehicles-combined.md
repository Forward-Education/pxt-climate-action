# Véhicules d'entrepôt intelligents

```package
fwd-climate-action=github:Forward-Education/pxt-climate-action#v2.1.1
```

```template
// Appuie sur A pour arrêter de rouler
input.onButtonPressed(Button.A, function () {
    IsDrivingEnabled = false
})
// Appuie sur B pour commencer à rouler
input.onButtonPressed(Button.B, function () {
    IsDrivingEnabled = true
})
let IsDrivingEnabled = false
// Éclairer le chemin pour que le suiveur de ligne voie la ligne noire
fwdLights.ledRing1.setAllPixelsColor(0xffffff)
fwdMotors.setupDriving(
fwdBase.leftServo,
fwdBase.rightServo
)
basic.forever(function () {
    // Pas en marche : arrêter et montrer un X
    if (IsDrivingEnabled == false) {
        fwdMotors.stop()
        basic.showIcon(IconNames.No)
    }
    if (IsDrivingEnabled == true) {
        // La ligne est sous le capteur du milieu : avancer
        if (fwdSensors.line1.isLineSensorState(fwdEnums.OnOff.Off) && fwdSensors.line3.isLineSensorState(fwdEnums.OnOff.Off)) {
            basic.showArrow(ArrowNames.North)
            fwdMotors.drive(20, -20)
        } else if (fwdSensors.line1.isLineSensorState(fwdEnums.OnOff.Off) && fwdSensors.line2.isLineSensorState(fwdEnums.OnOff.On) || fwdSensors.line1.isLineSensorState(fwdEnums.OnOff.Off) && fwdSensors.line3.isLineSensorState(fwdEnums.OnOff.On)) {
            // La ligne est à droite : tourner un peu à droite
            basic.showLeds(`
                . . # . .
                . . . # .
                . . . . #
                . . . # .
                . . # . .
                `)
            fwdMotors.driveTimed(60, 60, 67)
            // Toujours pas centré : tourner encore un peu à droite
            if (fwdSensors.line1.isLineSensorState(fwdEnums.OnOff.On) && (fwdSensors.line2.isLineSensorState(fwdEnums.OnOff.On) && fwdSensors.line3.isLineSensorState(fwdEnums.OnOff.On))) {
                basic.showArrow(ArrowNames.East)
                fwdMotors.driveTimed(60, 60, 33)
            }
        } else if (fwdSensors.line3.isLineSensorState(fwdEnums.OnOff.Off) && fwdSensors.line2.isLineSensorState(fwdEnums.OnOff.On) || fwdSensors.line3.isLineSensorState(fwdEnums.OnOff.Off) && fwdSensors.line1.isLineSensorState(fwdEnums.OnOff.On)) {
            // La ligne est à gauche : tourner un peu à gauche
            basic.showLeds(`
                . . # . .
                . # . . .
                # . . . .
                . # . . .
                . . # . .
                `)
            fwdMotors.driveTimed(-60, -60, 67)
            // Toujours pas centré : tourner encore un peu à gauche
            if (fwdSensors.line1.isLineSensorState(fwdEnums.OnOff.On) && (fwdSensors.line2.isLineSensorState(fwdEnums.OnOff.On) && fwdSensors.line3.isLineSensorState(fwdEnums.OnOff.On))) {
                basic.showArrow(ArrowNames.West)
                fwdMotors.driveTimed(-60, -60, 33)
            }
        } else {
            // Les trois capteurs voient du noir : fin du chemin, alors arrêter
            fwdMotors.stop()
            basic.showIcon(IconNames.Square)
        }
    }
})
```

## Bienvenue! @showdialog

Les grands entrepôts déplacent des milliers de produits chaque jour. Plusieurs utilisent des **véhicules à guidage automatique (VGA)** : des robots qui suivent un chemin au sol pour transporter des produits d'un endroit à l'autre.

Aujourd'hui, tu vas programmer un **véhicule d'entrepôt intelligent** qui suit une ligne noire et montre de quel côté il tourne.

Construis ton véhicule avant de commencer.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/hs-autodelivery-render.webp" alt="Véhicule d'entrepôt intelligent" style="display: block; width: 60%; margin:auto;">

## Trois parties @showdialog

Ce tutoriel a trois parties :

1. **Utiliser :** Ton code est prêt. Fais suivre une ligne à ton véhicule.
2. **Modifier :** Règle la vitesse et l'éclairage, puis apprends à ton véhicule à s'arrêter devant les obstacles.
3. **Créer :** Invente quelque chose de nouveau par toi-même.

Tu peux arrêter après n'importe quelle partie. Ton travail est sauvegardé.

## Prépare-toi @showdialog

Allume ta plaque de connexion. Branche ton micro:bit à ton ordinateur.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/pluganim.webp" alt="Branche le micro:bit dans un port USB de l'ordinateur" style="display: block; width: 50%; margin:auto;">

## Jumelle ton micro:bit @showdialog

Clique sur les trois points à côté du bouton `|Télécharger|`. Clique sur **Connecter l'appareil**. Suis les étapes pour jumeler ton micro:bit.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/pairmicrobitGIF.webp" alt="Jumelle ton micro:bit" style="display: block; width: 60%; margin:auto;">

## Télécharger

Clique sur `|Télécharger|` pour envoyer le code de départ à ton micro:bit.

## Partie 1 : Utiliser @showdialog

Le code de ton véhicule est déjà dans l'espace de travail. Découvrons comment il fonctionne.

1. Suis les étapes en haut de l'écran.
2. Clique sur **Dis-m'en plus!** pour plus de détails.
3. Clique sur l'ampoule pour de l'aide avec le code.

Tu auras besoin d'un parcours : une ligne noire sur du papier blanc ou un plancher blanc. Le ruban électrique fonctionne bien. Mets une courte bande noire **en travers** de la fin de la ligne.

## Utiliser : étape 1

Ton véhicule est un exemple de [véhicule à guidage automatique (VGA)](https://youtu.be/qahujJ-8vdk?si=2v8G7Mf5MFFAhvWM) (vidéo en anglais).

Que devrait pouvoir faire un véhicule d'entrepôt?

~hint Dis-m'en plus!
Pour déplacer des produits dans un entrepôt, le véhicule devrait pouvoir :

1. **Suivre** un chemin établi, comme une ligne noire
2. **Montrer** dans quelle direction il va, pour que les personnes autour sachent à quoi s'attendre

Les vrais véhicules d'entrepôt peuvent en faire plus, mais ce sont les bases.
hint~

## Utiliser : étape 2

Regarde ton véhicule. Quelles pièces électroniques peux-tu trouver? Selon toi, comment fonctionnent-elles ensemble?

~hint Dis-m'en plus!
- Deux **servomoteurs à rotation continue** font des tours complets. Ils font tourner les roues.
- Le **suiveur de ligne** a trois capteurs en dessous. Chacun dit s'il voit du **noir** ou du **blanc**.
- L'**anneau de DEL** éclaire le chemin pour que le suiveur de ligne voie bien la ligne.
- Le **capteur sonar** peut mesurer la distance des objets. Tu vas l'utiliser plus tard!
- Ces pièces sont reliées à la **plaque de connexion** par des câbles.
- Le **micro:bit** contient le code qui dit à chaque pièce quoi faire.
hint~

## Utiliser : étape 3

Testons-le! Débranche ton véhicule et place-le sur une partie droite de ta ligne, avec la ligne sous le capteur du milieu.

Appuie sur **B** pour commencer. Appuie sur **A** pour arrêter. Que se passe-t-il?

~hint Dis-m'en plus!
- **B** règle ``||variables:IsDrivingEnabled||`` à **vrai**, alors le véhicule roule.
- **A** le règle à **faux**, alors le véhicule s'arrête et montre un **X**.
- Le nom de la variable est en anglais, comme dans le reste du code. Il veut dire « conduite activée ».
hint~

```blocks
input.onButtonPressed(Button.A, function () {
    IsDrivingEnabled = false
})
input.onButtonPressed(Button.B, function () {
    IsDrivingEnabled = true
})
```

## Utiliser : étape 4

Comment le véhicule sait-il quand rouler tout droit?

Trouve le premier **si** dans ``||basic:toujours||``.

~hint Dis-m'en plus!
- Le suiveur de ligne a un capteur **gauche** (line1), un capteur du **milieu** (line2) et un capteur **droit** (line3).
- **activé** veut dire qu'un capteur voit du noir. **désactivé** veut dire qu'il voit du blanc.
- Si les capteurs gauche et droit voient **tous les deux** du blanc, la ligne doit être sous le milieu. Le véhicule montre une flèche vers le haut et utilise ``||fwdMotors:démarrer la conduite gauche à 20 % droite à -20 %||`` pour avancer.
- Les moteurs sont placés dans des sens opposés. C'est pour ça que « avancer » utilise un nombre positif et un nombre négatif.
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

## Utiliser : étape 5

Regarde l'écran du micro:bit pendant que ton véhicule roule. Parfois, il montre une flèche vers la **droite** ou vers la **gauche**. Que fait le véhicule à ce moment-là?

~hint Dis-m'en plus!
- Quand le véhicule dévie, un côté du suiveur de ligne voit du noir.
- Le véhicule montre une flèche et utilise ``||fwdMotors:définir la gauche à 60 % et la droite à 60 % pendant 67 ms||`` pour tourner un peu vers la ligne.
- S'il n'est toujours pas centré, il tourne encore un peu.
- Ce sont des **conditions imbriquées** : un **si** à l'intérieur d'un autre **si**. Elles donnent au véhicule une action différente pour chaque situation.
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

## Utiliser : étape 6

Laisse le véhicule rouler jusqu'au bout de ta ligne. Que se passe-t-il quand il arrive à la bande noire?

~hint Dis-m'en plus!
- À la bande, les **trois** capteurs voient du noir.
- Aucune des autres conditions n'est vraie, alors le code dans le dernier **sinon** s'exécute.
- Le véhicule utilise ``||fwdMotors:arrêter les moteurs||`` et montre un carré. Livraison terminée!
hint~

## Utiliser : étape 7

Voyons quels genres de chemins ton véhicule peut suivre. Prédis comment il va se débrouiller sur chacun de ceux-ci :

1. Une ligne droite
2. Une ligne avec un virage de 45°
3. Une grande courbe

Ensuite, teste chacun **3 fois**. Note combien de fois le véhicule s'est rendu au bout.

~hint Dis-m'en plus!
- Les longues lignes droites sont habituellement les plus faciles.
- Les courbes serrées et les virages brusques sont plus difficiles, parce que le véhicule peut sortir de la ligne avant de se corriger.
- Ton véhicule reste-t-il « coincé » au même endroit chaque fois? Selon toi, pourquoi?
hint~

## Point de contrôle : Bravo! @showdialog

Ton véhicule suit une ligne et montre dans quelle direction il va!

**Réfléchis :** Selon toi, pourquoi les entrepôts utilisent-ils des véhicules qui suivent un chemin établi, au lieu de véhicules qui peuvent rouler n'importe où?

Tu peux arrêter ici. Ou clique sur **Suivant** pour passer à la **Partie 2 : Modifier**.

## Partie 2 : Modifier @showdialog

Maintenant, tu vas régler ton véhicule, puis ajouter une nouvelle fonction de sécurité.

Après chaque changement, clique sur `|Télécharger|` et teste ton véhicule sur une ligne droite.

## Modifier : étape 1

Des livraisons plus rapides, ça a l'air mieux! Change les vitesses dans ``||fwdMotors:démarrer la conduite gauche à 20 % droite à -20 %||`` pour **40** et **-40**.

Télécharge et teste sur ta ligne droite. Combien de fois le véhicule doit-il se corriger?

~hint Dis-m'en plus!
- Le véhicule roule deux fois plus vite.
- Il pourrait sortir de la ligne plus souvent. Le micro:bit a besoin de temps pour lire les capteurs, et à grande vitesse, le véhicule avance plus loin entre chaque lecture.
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

## Modifier : étape 2

Plus vite, ce n'est pas toujours mieux. Comment pourrais-tu faire en sorte que ton véhicule suive bien la ligne de nouveau, tout en roulant assez vite?

Essaie une idée, puis teste-la. Compte combien de fois le véhicule se corrige.

~hint Dis-m'en plus!
Tu pourrais :

- Essayer une vitesse entre 20 et 40, comme **30**.
- Ajouter une courte ``||basic:pause (ms)||`` après un virage, pour que le véhicule se stabilise avant de relire les capteurs.

Trouve le meilleur équilibre entre la **vitesse** et la **précision**.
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

## Modifier : étape 3

Trouve ``||fwdLights:définir tous les pixels de ledRing1 à||`` dans ``||basic:au démarrage||``. Selon toi, pourquoi le véhicule allume-t-il l'anneau de DEL?

~hint Dis-m'en plus!
- Le suiveur de ligne fonctionne en sentant la différence entre le noir et le blanc.
- L'anneau de DEL éclaire le chemin, pour que le suiveur de ligne voie bien la ligne dans n'importe quelle pièce.
hint~

```blocks
// @highlight
fwdLights.ledRing1.setAllPixelsColor(0xffffff)
```

## Modifier : étape 4

Faisons une expérience! Selon toi, comment ton véhicule va-t-il se débrouiller dans chacune de ces conditions?

1. Anneau de DEL **blanc**
2. Anneau de DEL **rouge**
3. Anneau de DEL **éteint** (noir)
4. Anneau de DEL **éteint** et lumières de la pièce **éteintes**

Note tes prédictions.

```blocks
// @highlight
fwdLights.ledRing1.setAllPixelsColor(0xff0000)
```

## Modifier : étape 5

Maintenant, teste tes prédictions. Fais rouler ton véhicule **5 fois** sur la ligne droite dans chaque condition. Note tes résultats dans un tableau.

N'oublie pas de cliquer sur `|Télécharger|` chaque fois que tu changes l'anneau de DEL.

~hint Dis-m'en plus!
Tu pourrais noter :

1. Le temps que prend le véhicule pour arriver au bout
2. Le nombre de fois qu'il se corrige
3. Le nombre de fois qu'il se rend au bout

Quelle condition a le mieux fonctionné? Ta prédiction était-elle bonne?
hint~

## C'est l'heure du défi! @showdialog

Ton véhicule a un **capteur sonar** qu'il n'utilise pas encore.

Dans un vrai entrepôt, des personnes et d'autres véhicules traversent le chemin tout le temps. Faisons en sorte que le véhicule **s'arrête et attende** quand quelque chose bloque le chemin, puis reparte quand le chemin est libre.

## Défi : étape 1

Où devrait aller la vérification du sonar dans ton code?

Ouvre ``||logic:Logique||`` et glisse un bloc ``||logic:si alors sinon||``. Ouvre ``||fwdSensors:Capteurs||`` et mets ``||fwdSensors:sonar1 est au-dessus de 0 m||`` dans sa case.

Essaie d'abord par toi-même, puis passe à l'étape suivante pour vérifier.

~hint Dis-m'en plus!
Le véhicule devrait suivre la ligne seulement si :

- la conduite est activée, **et**
- le chemin devant lui est libre.

Donc, la vérification du sonar va **à l'intérieur** du bloc **si IsDrivingEnabled = vrai**, **autour** de tout le code qui suit la ligne.
hint~

## Défi : étape 2

Mets tout le code qui suit la ligne dans la partie **si** de ton nouveau bloc. Dans la partie **sinon**, ajoute ``||fwdMotors:arrêter les moteurs||`` et ``||basic:montrer l'icône||`` avec un visage triste.

Règle la distance à **0.3 m** (30 cm). Télécharge et teste : mets ta main ou une boîte devant le véhicule pendant qu'il roule.

~hint Dis-m'en plus!
- Le sonar mesure en **mètres**. 30 cm, c'est 0.3 m.
- Utilise une règle pour vérifier où ton véhicule s'arrête.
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

## Défi : étape 3

Teste ton véhicule de nouveau sur la ligne droite, avec et sans obstacle.

Suit-il toujours bien la ligne? S'arrête-t-il à une distance sécuritaire, puis repart-il quand tu enlèves l'obstacle?

~hint Dis-m'en plus!
- Essaie quelques distances. Trop courte, et le véhicule pourrait frapper l'obstacle. Trop longue, et il pourrait s'arrêter pour des choses qui ne sont pas sur son chemin.
- Assure-toi que le suivi de ligne fonctionne toujours aussi bien qu'avant.
hint~

## Point de contrôle : Excellent travail! @showdialog

Ton véhicule d'entrepôt s'arrête maintenant devant les obstacles et attend que le chemin soit libre!

**Réfléchis :** Pourquoi est-ce important que les véhicules d'entrepôt soient sécuritaires autour des personnes?

Tu peux arrêter ici. Ou clique sur **Suivant** pour passer à la **Partie 3 : Créer**.

## Partie 3 : Créer @showdialog

C'est à ton tour d'inventer!

**Défi :** Comment ton véhicule pourrait-il encore mieux fonctionner dans un vrai entrepôt? Ajoute ta propre idée au code.

Il n'y a pas d'étapes cette fois. Teste tes idées, modifie-les et teste de nouveau. Clique sur l'ampoule si tu as besoin d'idées.

## Créer

Ajoute ta propre idée à ton véhicule. Télécharge et teste-la.

~hint Besoin d'idées?
- **Son d'avertissement :** joue un son quand le véhicule s'arrête pour un obstacle.
- **Zone lente :** ralentis quand quelque chose s'approche, et arrête-toi seulement quand c'est très proche.
- **Feux de signalisation :** change la couleur de l'anneau de DEL pour montrer quand le véhicule tourne ou est arrêté. Vérifie qu'il voit toujours la ligne!
- **Compteur de livraisons :** compte combien de fois le véhicule arrive au bout de la ligne et montre le total.
hint~

## Réflexion @showdialog

Pense à ton projet :

- Comment le fait de faire des prédictions et de recueillir des données t'a-t-il aidé à comprendre ton code?
- Qu'est-ce qui t'a surpris dans la façon dont le véhicule suivait la ligne?
- Que changerais-tu d'autre pour rendre ton véhicule encore meilleur?

## Terminé! @showdialog

Excellent travail! Clique sur `|Terminé|` pour terminer le tutoriel.

# Panneaux solaires

```package
fwd-climate-action=github:Forward-Education/pxt-climate-action#v2.1.1
```

```template
input.onButtonPressed(Button.A, function () {
    fwdMotors.setAngle(fwdBase.rightServo, 0)
})
input.onButtonPressed(Button.B, function () {
    fwdMotors.setAngle(fwdBase.rightServo, 180)
})
input.onLogoEvent(TouchButtonEvent.Pressed, function () {
    fwdMotors.setAngle(fwdBase.rightServo, 90)
})
basic.forever(function () {
    if (fwdSensors.solar1.lightLevel() > 90) {
        basic.showIcon(IconNames.Diamond)
    } else {
        basic.showIcon(IconNames.SmallDiamond)
    }
})
```

```customts
namespace phantomFix {
    fwdMotors.setAngle(fwdBase.rightServo, 0)
}
```

## Bienvenue! @showdialog

Les panneaux solaires transforment la lumière du soleil en électricité. Ils produisent le plus d'électricité quand ils font face au soleil. Mais le soleil se déplace dans le ciel toute la journée.

Aujourd'hui, tu vas programmer un **panneau solaire** que tu peux tourner vers le soleil, puis faire en sorte qu'il suive la lumière tout seul.

Construis ton panneau solaire avant de commencer.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/ms-solarpanel-render.webp" alt="Projet de panneau solaire" style="display: block; width: 60%; margin:auto;">

## Trois parties @showdialog

Ce tutoriel a trois parties :

1. **Utiliser :** Ton code est prêt. Fais fonctionner ton panneau solaire.
2. **Modifier :** Change le code pour que le panneau suive la lumière tout seul.
3. **Créer :** Invente quelque chose de nouveau par toi-même.

Tu peux arrêter après n'importe quelle partie. Ton travail est sauvegardé.

## Prépare-toi @showdialog

Allume ta plaque de connexion. Branche ton micro:bit à ton ordinateur.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/pluganim.webp" style="display: block; width: 40%; margin:auto;">

## Jumelle ton micro:bit @showdialog

Clique sur les trois points à côté du bouton `|Télécharger|`. Clique sur **Connecter l'appareil**. Suis les étapes pour jumeler ton micro:bit.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/pairmicrobitGIF.webp" alt="Jumelle ton micro:bit" style="display: block; width: 60%; margin:auto;">

## Télécharger

Clique sur `|Télécharger|` pour envoyer le code de départ à ton micro:bit.

## Partie 1 : Utiliser @showdialog

Le code de ton panneau solaire est déjà dans l'espace de travail. Découvrons comment il fonctionne.

1. Suis les instructions en haut de l'écran.
2. Clique sur **Dis-m'en plus!** pour plus d'information.
3. Clique sur l'ampoule pour de l'aide avec le code.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/tellmore_hintbox_gif.webp" style="display: block; width: 80%; margin:auto;">

## Utiliser : étape 1

Révisons les panneaux solaires. Comment fonctionnent-ils?

~hint Dis-m'en plus!
- Les panneaux solaires captent la lumière du soleil et la transforment en électricité.
- Pour bien fonctionner, ils doivent faire face au soleil afin d'absorber le plus de lumière possible.
hint~

## Utiliser : étape 2

Regarde ton panneau solaire. Peux-tu nommer toutes ses pièces?

~hint Dis-m'en plus!
- **Blocs de construction :** une plaque de base, trois cadres moyens, deux connecteurs cubes et trois connecteurs de coin.
- **Électronique :** un micro:bit, une plaque de connexion, un servomoteur de position et un capteur solaire.
- **Câbles :** un long câble.
hint~

## Utiliser : étape 3

À quoi sert chaque pièce? Comment les pièces fonctionnent-elles ensemble pour former un panneau solaire?

~hint Dis-m'en plus!
- Le **micro:bit** est le cerveau. Il garde en mémoire le code qui dit au panneau solaire quoi faire.
- La **plaque de connexion** est la colonne vertébrale. Elle relie le micro:bit aux autres pièces.
- Le **capteur solaire** est un organe des sens. Il mesure la quantité de lumière.
- Le **servomoteur de position** est comme un membre. Il tourne le panneau vers le soleil.
- Les **blocs de construction** sont le squelette. Ils inclinent le panneau vers le ciel.
hint~

## Utiliser : étape 4

Testons d'abord le servomoteur.

Regarde les simulateurs à gauche, sous le micro:bit. Appuie sur le bouton de mise en marche, puis déplace le curseur sous **rightServo** de gauche à droite. Que se passe-t-il?

~hint Dis-m'en plus!
- Quand tu déplaces le curseur vers la droite, le nombre augmente et le panneau tourne dans le sens contraire des aiguilles d'une montre.
- Tu ne trouves pas les simulateurs? Regarde [cette vidéo](https://youtu.be/gi5Olzmk2zk) (en anglais).
hint~

## Utiliser : étape 5

Maintenant, réglons la position de départ du panneau.

Place ton projet devant toi. Le panneau solaire devrait être le plus près de toi, avec la plaque de connexion derrière.

## Utiliser : étape 6

Règle le servomoteur à **0°** dans le simulateur. À 0°, le panneau solaire devrait pointer vers **ta gauche**.

Si ce n'est pas le cas, enlève doucement le connecteur de coin qui tient le panneau. Remets-le pour que le panneau pointe vers la gauche.

## Utiliser : étape 7

Maintenant, testons le code. Selon toi, que va-t-il se passer quand tu appuieras sur **A**? Essaie.

~hint Dis-m'en plus!
- Appuyer sur **A** tourne le panneau vers la gauche (0°).
- Le panneau était déjà à 0°, alors rien ne change!
hint~

```blocks
input.onButtonPressed(Button.A, function () {
    fwdMotors.setAngle(fwdBase.rightServo, 0)
})
```

## Utiliser : étape 8

Selon toi, que va-t-il se passer quand tu toucheras le **logo** du micro:bit? Essaie.

~hint Dis-m'en plus!
- Toucher le logo tourne le panneau vers l'avant (90°).
hint~

```blocks
input.onLogoEvent(TouchButtonEvent.Pressed, function () {
    fwdMotors.setAngle(fwdBase.rightServo, 90)
})
```

## Utiliser : étape 9

Selon toi, que va-t-il se passer quand tu appuieras sur **B**? Essaie.

~hint Dis-m'en plus!
- Appuyer sur **B** tourne le panneau vers la droite (180°).
- Appuyer sur un bouton ou toucher le logo s'appelle un **événement**. Chaque événement exécute son propre code.
hint~

```blocks
input.onButtonPressed(Button.B, function () {
    fwdMotors.setAngle(fwdBase.rightServo, 180)
})
```

## Utiliser : étape 10

Pourquoi est-ce utile de contrôler la direction du panneau solaire?

~hint Dis-m'en plus!
- Le soleil se déplace dans le ciel pendant la journée. Il se lève dans une partie du ciel et se couche dans une autre.
- Tourner le panneau lui permet de continuer à faire face au soleil.
hint~

## Utiliser : étape 11

Imagine que tu installes ce panneau solaire sur le toit de ton école.

1. Dans quelle direction pointerais-tu l'appareil? Utilise ce que tu sais sur le déplacement du soleil dans le ciel.
2. Sur quels boutons appuierais-tu le matin, l'après-midi et le soir pour que le panneau continue de faire face au soleil? Explique ton raisonnement.

~hint Dis-m'en plus!
- La Terre tourne sur son axe, alors le soleil **semble** se lever à l'est et se coucher à l'ouest.
- Comment pourrais-tu trouver où est l'est?
hint~

## Utiliser : étape 12

Testons-le. Tiens une lampe de poche là où serait le soleil au lever du jour. Appuie sur un bouton pour tourner le panneau vers la lumière.

Est-ce que quelque chose a changé sur le micro:bit quand le panneau faisait face à la lumière?

~hint Dis-m'en plus!
- Quand le panneau fait face à une lumière vive, le losange sur le micro:bit devient plus grand. Cela te dit que le panneau est bien placé.
hint~

## Utiliser : étape 13

Quelle partie du code fait changer la taille du losange?

~hint Dis-m'en plus!
- Une **instruction conditionnelle** vérifie le capteur solaire.
- Si le niveau de lumière est **plus de 90 %**, le micro:bit montre un grand losange. Sinon, il montre un petit losange.
hint~

```blocks
basic.forever(function () {
    // @highlight
    if (fwdSensors.solar1.lightLevel() > 90) {
        basic.showIcon(IconNames.Diamond)
    } else {
        basic.showIcon(IconNames.SmallDiamond)
    }
})
```

## Utiliser : étape 14

Quels sont les avantages et les limites de tourner le panneau solaire **à la main** pendant la journée?

## Point de contrôle : Bravo! @showdialog

Ton panneau solaire fonctionne!

**Réfléchis :** Qui devrait appuyer sur les boutons si ce panneau était sur le toit de ton école? Est-ce réaliste?

Tu peux arrêter ici. Ou clique sur **Suivant** pour passer à la **Partie 2 : Modifier**.

## Partie 2 : Modifier @showdialog

Maintenant, tu vas changer le code pour que le panneau solaire puisse suivre la lumière tout seul.

Après chaque changement, clique sur `|Télécharger|` et teste ton panneau solaire.

## Modifier : étape 1

Change le **90** dans la condition. Essaie un nombre plus bas, puis un nombre plus haut. Que se passe-t-il?

~hint Dis-m'en plus!
- Un nombre **plus haut** veut dire que le panneau a besoin de **plus** de lumière pour montrer le grand losange. À 100, tu ne le verras peut-être jamais!
- Un nombre **plus bas** rend le grand losange plus facile à obtenir. S'il est assez bas, le grand losange pourrait s'afficher tout le temps.
hint~

```blocks
basic.forever(function () {
    // @highlight
    if (fwdSensors.solar1.lightLevel() > 70) {
        basic.showIcon(IconNames.Diamond)
    } else {
        basic.showIcon(IconNames.SmallDiamond)
    }
})
```

## Modifier : étape 2

Choisis le nombre qui fonctionne le mieux pour la pièce où tu es. Pourquoi l'as-tu choisi?

## Modifier : étape 3

Trois positions fixes, c'est assez limité. Et si le panneau solaire pouvait faire face à **plus** d'endroits dans le ciel?

## Modifier : étape 4

D'abord, voyons jusqu'où le servomoteur peut tourner. Il peut aller de **0°** à **270°**.

Change le nombre dans ``||fwdMotors:définir rightServo à||`` sous ``||input:lorsque le bouton B est pressé||`` pour **270**. Télécharge et appuie sur **B**. Que se passe-t-il?

~hint Dis-m'en plus!
- Le panneau tourne maintenant vers l'arrière du projet.
hint~

```blocks
input.onButtonPressed(Button.B, function () {
    // @highlight
    fwdMotors.setAngle(fwdBase.rightServo, 270)
})
```

## Modifier : étape 5

On a encore seulement trois positions.

Comment pourrais-tu remplacer le nombre unique dans ``||fwdMotors:définir rightServo à||`` par un bloc qui représente beaucoup de nombres?

## Modifier : étape 6

Une idée est ``||math:choisir au hasard||``. Ce bloc choisit un nombre au hasard dans un intervalle.

Mets ``||math:choisir au hasard de 0 à 270||`` dans le bloc **B**. Télécharge et appuie quelques fois sur **B**.

~hint Dis-m'en plus!
- ``||math:choisir au hasard||`` utilise toute l'amplitude du servomoteur, mais ce n'est pas pratique.
- Tu devras peut-être appuyer plusieurs fois sur **B** pour trouver un endroit ensoleillé!
hint~

```blocks
input.onButtonPressed(Button.B, function () {
    // @highlight
    fwdMotors.setAngle(fwdBase.rightServo, randint(0, 270))
})
```

## Modifier : étape 7

Le soleil ne se déplace pas au hasard. Il se déplace lentement dans le ciel, dans une seule direction.

Ouvre ``||math:Maths||``. Quel bloc serait meilleur pour suivre le soleil? Pourquoi?

~hint Dis-m'en plus!
- ``||math:+||`` ou ``||math:-||`` peut augmenter ou diminuer l'angle lentement au fil du temps.
- Ça ressemble beaucoup plus au déplacement du soleil dans le ciel.
- Ton choix dépend de ta position de départ : 0° ou 180°.
hint~

## Modifier : étape 8

Commençons à 0°. Le servomoteur ne peut pas aller sous 0°, alors on va **ajouter** à l'angle.

Remplace ``||math:choisir au hasard||`` par un bloc ``||math:+||``.

```blocks
input.onButtonPressed(Button.B, function () {
    // @highlight
    fwdMotors.setAngle(fwdBase.rightServo, 0 + 0)
})
```

## Modifier : étape 9

Chaque fois qu'on appuie sur **B**, on veut que le panneau bouge de 20° à partir de **sa position actuelle**.

Ouvre ``||fwdMotors:Moteurs||``. Quel bloc te donne la position actuelle du servomoteur?

~hint Dis-m'en plus!
- ``||fwdMotors:angle de rightServo (°)||`` te donne l'angle actuel du servomoteur.
- Il fonctionne comme une **variable** : une valeur qui peut changer.
hint~

## Modifier : étape 10

Mets ``||fwdMotors:angle de rightServo (°)||`` dans le bloc ``||math:+||``, et mets **20** de l'autre côté.

Télécharge ton code et appuie quelques fois sur **B**. Attends quelques secondes entre chaque fois.

~hint Dis-m'en plus!
- Maintenant, chaque fois que tu appuies, 20° s'ajoutent à la position actuelle du panneau.
- C'est beaucoup mieux pour suivre le soleil. Tu pourrais appuyer sur **B** une fois par heure pendant que le soleil se déplace.
hint~

```blocks
input.onButtonPressed(Button.B, function () {
    // @highlight
    fwdMotors.setAngle(fwdBase.rightServo, fwdMotors.getAngle(fwdBase.rightServo) + 20)
})
```

## C'est l'heure du défi! @showdialog

Notre modèle a encore deux limites :

1. Quelqu'un doit appuyer sur **B** toute la journée. Et s'il n'y a personne à la maison?
2. Après 180°, le panneau commence à faire face au sol. Ce n'est pas idéal pour capter la lumière du soleil!

Faisons en sorte que le panneau solaire :

1. bouge **automatiquement** quand il ne reçoit pas assez de lumière, et
2. reste dans des limites sécuritaires.

## Défi : étape 1

Tu n'as pas besoin de nouveaux blocs pour que le panneau bouge tout seul. Tu dois seulement déplacer un bloc que tu as déjà.

Où pourrais-tu mettre le bloc ``||fwdMotors:définir rightServo à||`` (avec **angle de rightServo + 20**) pour que le panneau tourne tout seul **quand il ne reçoit pas assez de lumière**?

Essaie quelques endroits, puis regarde l'ampoule.

~hint Dis-m'en plus!
- Tu as déjà une condition qui vérifie le niveau de lumière.
- Si la lumière est **au-dessus** du seuil, le grand losange s'affiche. Sinon, le petit losange s'affiche.
- Mets le bloc du servomoteur dans le **sinon**, sous ``||basic:montrer l'icône||``.
- Appuie sur **A** n'importe quand pour remettre le panneau à 0°.
hint~

```blocks
basic.forever(function () {
    if (fwdSensors.solar1.lightLevel() > 90) {
        basic.showIcon(IconNames.Diamond)
    } else {
        basic.showIcon(IconNames.SmallDiamond)
        // @highlight
        fwdMotors.setAngle(fwdBase.rightServo, fwdMotors.getAngle(fwdBase.rightServo) + 20)
    }
})
```

## Défi : étape 2

Change le **20** dans le bloc ``||math:+||``. Que se passe-t-il avec un nombre plus grand ou plus petit?

~hint Dis-m'en plus!
- Un nombre plus petit veut dire que le panneau vérifie la lumière plus souvent pendant qu'il tourne.
- Quels sont les avantages et les inconvénients d'un très petit nombre? D'un très grand nombre?
hint~

```blocks
basic.forever(function () {
    if (fwdSensors.solar1.lightLevel() > 90) {
        basic.showIcon(IconNames.Diamond)
    } else {
        basic.showIcon(IconNames.SmallDiamond)
        // @highlight
        fwdMotors.setAngle(fwdBase.rightServo, fwdMotors.getAngle(fwdBase.rightServo) + 10)
    }
})
```

## Défi : étape 3

Maintenant, ajoutons une limite pour que le panneau ne dépasse jamais 180°.

Glisse ces blocs dans l'espace de travail :

- ``||logic:si alors||``
- ``||logic:0 < 0||``
- ``||fwdMotors:angle de rightServo (°)||``
- ``||fwdMotors:définir rightServo à||``

Ils auront l'air pâles pour l'instant. C'est correct.

## Défi : étape 4

Comment pourrais-tu assembler ces blocs pour former une condition qui remet le servomoteur à **0°** chaque fois qu'il dépasse **180°**?

Regarde l'ampoule pour une réponse possible.

```blocks
basic.forever(function () {
    if (fwdMotors.getAngle(fwdBase.rightServo) > 180) {
        fwdMotors.setAngle(fwdBase.rightServo, 0)
    }
})
```

## Défi : étape 5

Où devrait aller cette nouvelle condition dans ton code?

Essaie quelques endroits, puis regarde l'ampoule.

~hint Dis-m'en plus!
- Mets-la juste après le bloc qui ajoute à l'angle.
- Comme ça, le micro:bit vérifie la nouvelle position chaque fois. Si elle dépasse 180°, le panneau revient à 0°.
- C'est ce qu'on appelle une **condition imbriquée** : une condition à l'intérieur d'une autre condition.
hint~

```blocks
basic.forever(function () {
    if (fwdSensors.solar1.lightLevel() > 90) {
        basic.showIcon(IconNames.Diamond)
    } else {
        basic.showIcon(IconNames.SmallDiamond)
        fwdMotors.setAngle(fwdBase.rightServo, fwdMotors.getAngle(fwdBase.rightServo) + 10)
        // @highlight
        if (fwdMotors.getAngle(fwdBase.rightServo) > 180) {
            fwdMotors.setAngle(fwdBase.rightServo, 0)
        }
    }
})
```

## Défi : étape 6

Teste-le! Déplace lentement une lampe de poche autour de ton projet, comme le soleil qui se déplace dans le ciel.

Comment le panneau solaire réagit-il?

## Point de contrôle : Excellent travail! @showdialog

Ton panneau solaire suit maintenant la lumière tout seul!

**Réfléchis :** Qu'arriverait-il à ton panneau solaire par une journée nuageuse?

Tu peux arrêter ici. Ou clique sur **Suivant** pour passer à la **Partie 3 : Créer**.

## Partie 3 : Créer @showdialog

C'est à ton tour d'inventer!

**Défi :** Comment ton panneau solaire pourrait-il recueillir encore plus d'énergie, ou mieux fonctionner dans le vrai monde? Ajoute ta propre idée au code.

Il n'y a pas d'étapes cette fois. Teste tes idées, modifie-les et teste de nouveau. Clique sur l'ampoule si tu as besoin d'idées.

## Créer

Ajoute ta propre idée au panneau solaire. Télécharge et teste-la.

~hint Besoin d'idées?
- Fais attendre le panneau un peu entre chaque mouvement, pour qu'il bouge lentement comme le soleil.
- Au lieu de revenir d'un coup à 0°, fais repartir le panneau dans l'autre sens.
- Montre le niveau de lumière sur l'écran du micro:bit pendant que le panneau bouge.
- Fais revenir le panneau à 0° la « nuit », quand le niveau de lumière est très bas.
hint~

## Réflexion @showdialog

Pense à ton projet :

- Quel a été un défi? Comment l'as-tu résolu?
- Qu'est-ce que tu aimerais apprendre de plus?

## Terminé! @showdialog

Excellent travail! Clique sur `|Terminé|` pour terminer le tutoriel.

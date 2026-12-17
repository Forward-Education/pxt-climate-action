# Éclairage de plage sécuritaire pour les tortues

```package
fwd-climate-action=github:Forward-Education/pxt-climate-action#v2.1.1
```

```template
// Vérifie le niveau de lumière encore et encore.
basic.forever(function () {
    // S'il fait noir, allume les DEL en rouge. Sinon, éteins-les.
    if (fwdSensors.solar1.lightLevel() <= 40) {
        fwdLights.ledRing1.setAllPixelsColor(0xff0000)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0x000000)
    }
})
```

## Bienvenue! @showdialog

Les bébés tortues de mer trouvent l'océan en rampant vers l'horizon le plus lumineux. Sur une plage naturelle, c'est la lumière de la lune sur l'eau. Les lumières vives des bâtiments et des rues peuvent les attirer dans la mauvaise direction.

Aujourd'hui, tu vas programmer un **éclairage de plage sécuritaire pour les tortues**. Il s'allume seulement quand il fait noir, et il utilise une lumière rouge que les tortues voient mal.

Construis ton éclairage de plage avant de commencer.

![Éclairage de plage sécuritaire pour les tortues](https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/gr68-turtles-projectrender.webp)

## Trois parties @showdialog

Ce tutoriel a trois parties :

1. **Utiliser :** Ton code est prêt. Fais fonctionner ton éclairage de plage.
2. **Modifier :** Change le code pour mieux contrôler la lumière.
3. **Créer :** Invente quelque chose de nouveau.

Tu peux arrêter après n'importe quelle partie. Ton travail est sauvegardé.

## Prépare-toi @showdialog

Allume ta plaque de connexion. Branche ton micro:bit à ton ordinateur.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/pluganim.webp" width="400">

## Jumelle ton micro:bit @showdialog

Clique sur les trois points à côté du bouton `|Télécharger|`. Clique sur **Connecter l'appareil**. Suis les étapes pour jumeler ton micro:bit.

![Jumelle ton micro:bit](https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/DownloadButtonGIF.webp)

## Télécharger

Clique sur `|Télécharger|` pour envoyer le code de départ à ton micro:bit.

## Partie 1 : Utiliser @showdialog

Le code de ton éclairage de plage est déjà dans l'espace de travail. Découvrons comment il fonctionne.

Clique sur **Dis-m'en plus!** pour plus d'information, et sur l'ampoule pour de l'aide avec le code.

## Utiliser : étape 1

Regarde ton éclairage de plage. Peux-tu nommer toutes ses pièces?

~hint Dis-m'en plus!
- **Blocs de construction :** une plaque de base, trois cadres moyens blancs, deux petits cadres, un cercle, deux connecteurs cubes et deux connecteurs dos à dos.
- **Électronique :** un micro:bit, une plaque de connexion avec une batterie, un anneau de DEL et un capteur solaire.
- **Câbles :** un court et un long.
hint~

## Utiliser : étape 2

À quoi sert chaque pièce? Comment les pièces fonctionnent-elles ensemble?

~hint Dis-m'en plus!
- Le **micro:bit** est le cerveau. Il garde en mémoire le code qui dit à la lumière quoi faire.
- La **plaque de connexion** est la colonne vertébrale. Elle transmet les messages entre le micro:bit, le capteur et les DEL.
- Le **capteur solaire** est un organe des sens, comme tes yeux. Il mesure la luminosité.
- L'**anneau de DEL** est comme un membre. Il agit selon les instructions du micro:bit.
- Les **blocs de construction** sont le squelette. Ils tiennent tout en place.
- La **batterie** est le cœur. Elle alimente la lumière quand elle n'est pas branchée à un ordinateur.
hint~

## Utiliser : étape 3

Lis le code dans ton espace de travail.

Quand penses-tu que la lumière va s'allumer? Quand va-t-elle s'éteindre?

## Utiliser : étape 4

Vérifie ta prédiction. Couvre le capteur solaire avec ta main pour faire noir, comme la nuit. Ensuite, enlève ta main.

Qu'est-ce qui arrive?

~hint Dis-m'en plus!
- Quand le capteur est couvert, les DEL deviennent rouges. Quand il est découvert, elles s'éteignent.
- La lumière est contrôlée par une **instruction conditionnelle**. Une instruction conditionnelle est une règle « si, alors ». Elle dit au micro:bit quoi faire dans différentes situations.
hint~

## Utiliser : étape 5

Trouve l'instruction conditionnelle dans ton code. Quelle règle le micro:bit utilise-t-il pour décider quand allumer la lumière?

~hint Dis-m'en plus!
- Le micro:bit allume la lumière quand le niveau de lumière est de **40 % ou moins**.
- ``||fwdSensors:niveau de lumière de solar1 (%)||`` ≤ 40 est une **expression booléenne**. Elle est toujours soit vraie, soit fausse.
- Si elle est vraie, le code sous **si** s'exécute. Si elle est fausse, le code sous ``||logic:sinon||`` s'exécute.
hint~

```blocks
basic.forever(function () {
    // @highlight
    if (fwdSensors.solar1.lightLevel() <= 40) {
        fwdLights.ledRing1.setAllPixelsColor(0xff0000)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0x000000)
    }
})
```

## Utiliser : étape 6

Qu'est-ce qui rend cette lumière « sécuritaire pour les tortues »? Pense à la construction et au code.

~hint Dis-m'en plus!
- Les cadres blancs gardent la lumière près du sol.
- Le cercle et les petits cadres dirigent la lumière vers le bas, pour qu'elle ne se répande pas.
- Les tortues de mer voient mal la lumière rouge.
- L'instruction conditionnelle fait en sorte que la lumière s'allume seulement quand il fait noir.
hint~

## Utiliser : étape 7

Débranche ta lumière de l'ordinateur. Transporte-la à différents endroits dans la classe.

Comment la lumière réagit-elle? S'allume-t-elle parfois quand tu ne t'y attends pas?

## Point de contrôle : Bravo! @showdialog

Ton éclairage de plage sécuritaire pour les tortues fonctionne!

**Réfléchis :** Où dans ta communauté une lumière comme celle-ci pourrait-elle être utile?

Tu peux arrêter ici. Ou clique sur **Suivant** pour passer à la **Partie 2 : Modifier**.

## Partie 2 : Modifier @showdialog

Maintenant, tu vas changer le code pour mieux contrôler la lumière.

Après chaque changement, clique sur `|Télécharger|` et teste ta lumière.

## Modifier : étape 1

Ta lumière s'allume-t-elle trop facilement, ou pas assez facilement?

Change le **40** dans ``||fwdSensors:niveau de lumière de solar1 (%)||`` ≤ 40 pour un autre nombre. Télécharge ton code et teste-le.

~hint Dis-m'en plus!
- ``||logic:≤||`` est un **opérateur de comparaison**. Il compare deux nombres.
- Un nombre plus petit veut dire que la pièce doit être plus sombre avant que la lumière s'allume.
- Choisis un nombre qui fonctionne bien dans ta classe. Les exemples ci-dessous gardent 40.
hint~

```blocks
basic.forever(function () {
    // @highlight
    if (fwdSensors.solar1.lightLevel() <= 40) {
        fwdLights.ledRing1.setAllPixelsColor(0xff0000)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0x000000)
    }
})
```

## Modifier : étape 2

Les lumières sécuritaires pour les tortues n'ont pas besoin d'être rouges. Toute couleur avec une grande longueur d'onde fonctionne, comme l'**orange** ou l'**ambre**.

Clique sur la couleur rouge dans le premier bloc ``||fwdLights:définir tous les pixels de ledRing1 à||``. Choisis orange ou ambre.

~hint Dis-m'en plus!
- Laisse le deuxième bloc en noir. C'est lui qui éteint la lumière.
- Les exemples ci-dessous utilisent l'orange.
hint~

```blocks
basic.forever(function () {
    if (fwdSensors.solar1.lightLevel() <= 40) {
        // @highlight
        fwdLights.ledRing1.setAllPixelsColor(0xff8000)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0x000000)
    }
})
```

## Modifier : étape 3

Les lumières de plage devraient être seulement aussi brillantes que nécessaire.

Ouvre ``||fwdLights:Lumières||``. Glisse ``||fwdLights:définir la luminosité de ledRing1 à||`` dans ``||basic:au démarrage||``. Essaie différents nombres de 1 à 10.

~hint Dis-m'en plus!
- **10** est le plus brillant. **1** est le plus faible.
- ``||basic:au démarrage||`` s'exécute une seule fois, quand le programme commence. C'est suffisant pour régler la luminosité.
hint~

```blocks
// @highlight
fwdLights.ledRing1.setBrightness(7)
basic.forever(function () {
    if (fwdSensors.solar1.lightLevel() <= 40) {
        fwdLights.ledRing1.setAllPixelsColor(0xff8000)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0x000000)
    }
})
```

## Modifier : étape 4

En ce moment, la lumière est soit complètement allumée, soit éteinte. Ajoutons un réglage plus faible pour le crépuscule, quand il fait seulement un peu noir.

Clique sur le **+** au bas du bloc ``||logic:si alors sinon||``. Cela ajoute un **sinon si** avec une nouvelle condition.

```blocks
fwdLights.ledRing1.setBrightness(7)
basic.forever(function () {
    if (fwdSensors.solar1.lightLevel() <= 40) {
        fwdLights.ledRing1.setAllPixelsColor(0xff8000)
    } else if (false) {

    } else {
        fwdLights.ledRing1.setAllPixelsColor(0x000000)
    }
})
```

## Modifier : étape 5

Le crépuscule, c'est quand le niveau de lumière est **plus de 40 %** et **80 % ou moins**. Construis cette règle dans la case du **sinon si**.

Utilise un bloc ``||logic:et||`` de ``||logic:Logique||``. Mets une comparaison de chaque côté, avec un bloc ``||fwdSensors:niveau de lumière de solar1 (%)||`` dans chacune.

~hint Dis-m'en plus!
- C'est une **condition composée**. ``||logic:et||`` veut dire que les **deux** parties doivent être vraies.
- Regarde l'ampoule si tu es bloquée ou bloqué.
hint~

```blocks
fwdLights.ledRing1.setBrightness(7)
basic.forever(function () {
    if (fwdSensors.solar1.lightLevel() <= 40) {
        fwdLights.ledRing1.setAllPixelsColor(0xff8000)
    } else if (fwdSensors.solar1.lightLevel() > 40 && fwdSensors.solar1.lightLevel() <= 80) {

    } else {
        fwdLights.ledRing1.setAllPixelsColor(0x000000)
    }
})
```

## Modifier : étape 6

Au crépuscule, seulement deux DEL devraient s'allumer.

Glisse deux blocs ``||fwdLights:définir le pixel de ledRing1||`` dans le **sinon si**. Règle l'un au pixel **1** et l'autre au pixel **5**, tous les deux en orange.

~hint Dis-m'en plus!
- ``||fwdLights:définir le pixel de ledRing1||`` change **une** DEL. Les DEL sont numérotées de 1 à 8 autour de l'anneau.
- ``||fwdLights:définir tous les pixels de ledRing1 à||`` les change **toutes** en même temps.
hint~

```blocks
fwdLights.ledRing1.setBrightness(7)
basic.forever(function () {
    if (fwdSensors.solar1.lightLevel() <= 40) {
        fwdLights.ledRing1.setAllPixelsColor(0xff8000)
    } else if (fwdSensors.solar1.lightLevel() > 40 && fwdSensors.solar1.lightLevel() <= 80) {
        // @highlight
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel1, 0xff8000)
        // @highlight
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel5, 0xff8000)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0x000000)
    }
})
```

## Modifier : étape 7

Télécharge et teste. Couvre complètement le capteur, puis éloigne lentement ta main, comme le soleil qui se lève.

Est-ce que seulement deux DEL restent allumées au crépuscule? Ou est-ce qu'elles restent toutes allumées?

~hint Dis-m'en plus!
- Les blocs ``||fwdLights:définir le pixel de ledRing1||`` changent seulement deux DEL. Les six autres gardent la couleur qu'elles avaient avant.
- Alors, s'il faisait complètement noir avant, les huit restent allumées!
- Pour régler ça : ajoute ``||fwdLights:définir tous les pixels de ledRing1 à||`` **noir** en haut du **sinon si**, avant les deux blocs de pixel. Cela efface l'anneau d'abord.
hint~

```blocks
fwdLights.ledRing1.setBrightness(7)
basic.forever(function () {
    if (fwdSensors.solar1.lightLevel() <= 40) {
        fwdLights.ledRing1.setAllPixelsColor(0xff8000)
    } else if (fwdSensors.solar1.lightLevel() > 40 && fwdSensors.solar1.lightLevel() <= 80) {
        // @highlight
        fwdLights.ledRing1.setAllPixelsColor(0x000000)
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel1, 0xff8000)
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel5, 0xff8000)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0x000000)
    }
})
```

## Modifier : étape 8

Lis ton instruction conditionnelle de haut en bas. Que fait la lumière la nuit, au crépuscule et pendant le jour?

~hint Dis-m'en plus!
- **Nuit** (40 % ou moins) : toutes les DEL allumées.
- **Crépuscule** (plus de 40 % et jusqu'à 80 %) : deux DEL allumées.
- **Jour** (tout le reste) : toutes les DEL éteintes.
- Le micro:bit vérifie chaque règle dans l'ordre et exécute la **première** qui est vraie.
hint~

## Modifier : étape 9

**Défi :** Ajoute un quatrième niveau, pour que la lumière diminue par plus petites étapes.

Clique de nouveau sur **+** pour ajouter un autre **sinon si**. Change les nombres pour que les quatre niveaux couvrent tous les niveaux de lumière. Ensuite, décide ce que le nouveau niveau devrait faire. Il devrait être **très** faible.

~hint Dis-m'en plus!
- Une façon de faire : la nuit, c'est **25 % ou moins**, le crépuscule, **de 25 % à 50 %**, et la fin du crépuscule, **de 50 % à 75 %**.
- Pour une lumière très faible, tu pourrais allumer une seule DEL.
- Il y a plusieurs façons de faire. Teste ton idée, puis compare-la avec l'ampoule.
hint~

```blocks
fwdLights.ledRing1.setBrightness(7)
basic.forever(function () {
    if (fwdSensors.solar1.lightLevel() <= 25) {
        fwdLights.ledRing1.setAllPixelsColor(0xff8000)
    } else if (fwdSensors.solar1.lightLevel() > 25 && fwdSensors.solar1.lightLevel() <= 50) {
        fwdLights.ledRing1.setAllPixelsColor(0x000000)
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel1, 0xff8000)
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel5, 0xff8000)
    } else if (fwdSensors.solar1.lightLevel() > 50 && fwdSensors.solar1.lightLevel() <= 75) {
        fwdLights.ledRing1.setAllPixelsColor(0x000000)
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel1, 0xff8000)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0x000000)
    }
})
```

## Point de contrôle : Excellent travail! @showdialog

Ton éclairage de plage réagit maintenant à quatre niveaux de lumière différents!

**Réfléchis :** Pourquoi est-ce mieux pour les tortues d'avoir une lumière qui diminue par étapes, plutôt qu'une lumière qui est seulement allumée ou éteinte?

Tu peux arrêter ici. Ou clique sur **Suivant** pour passer à la **Partie 3 : Créer**.

## Partie 3 : Créer @showdialog

C'est maintenant à ton tour d'inventer!

**Défi :** Les vraies lumières de plage restent souvent allumées même quand il n'y a personne. Comment pourrais-tu rendre ta lumière encore plus sécuritaire pour les tortues? Ajoute ta propre idée au code.

Il n'y a pas d'étapes cette fois. Teste tes idées, change-les et teste de nouveau. Clique sur l'ampoule si tu as besoin d'idées.

## Créer

Ajoute ta propre idée à l'éclairage de plage. Télécharge-la et teste-la.

~hint Besoin d'idées?
- **Allumer seulement quand des gens sont proches.** Branche le capteur sonar. Utilise ``||fwdSensors:distance de sonar1 (m)||`` pour vérifier si quelqu'un est à moins de 0,1 m (10 cm). Mets le code de ta lumière **à l'intérieur** de cette nouvelle instruction conditionnelle. C'est ce qu'on appelle une **instruction conditionnelle imbriquée**.
- Affiche le niveau de lumière sur l'écran du micro:bit pour choisir de meilleurs nombres.
- Appuie sur le bouton A pour éteindre complètement la lumière.
- Fais en sorte que la lumière s'allume lentement au lieu de s'allumer d'un coup.
hint~

## Réflexion @showdialog

Pense à ton projet :

- Quel défi as-tu rencontré? Comment l'as-tu surmonté?
- Qu'est-ce que tu aimerais apprendre de plus?

## Terminé! @showdialog

Excellent travail! Clique sur `|Terminé|` pour terminer le tutoriel.

# Suivi des glaciers par satellite

```package
fwd-climate-action=github:Forward-Education/pxt-climate-action#v2.1.1
datalogger=datalogger
```

```template
datalogger.mirrorToSerial(true)
datalogger.setColumnTitles("Light Level (%)")
fwdLights.ledRing1.setBrightness(10)
fwdLights.ledRing1.setAllPixelsColor(0xffffff)
basic.forever(function () {
    datalogger.log(datalogger.createCV("Light Level (%)", fwdSensors.solar1.lightLevel()))
    basic.pause(500)
})
```

## Bienvenue! @showdialog

Les satellites aident les scientifiques à suivre les glaciers depuis l'espace. Ils mesurent la quantité de lumière du soleil que la surface de la Terre réfléchit. C'est ce qu'on appelle l'**albédo**.

La neige et la glace blanches réfléchissent beaucoup de lumière du soleil. Les océans et les terres foncés l'absorbent. Quand les glaciers fondent, la Terre réfléchit moins de lumière du soleil et se réchauffe encore plus.

Aujourd'hui, tu vas utiliser un modèle de **satellite d'observation des glaciers** pour mesurer l'albédo.

Construis ton satellite avant de commencer. Tu auras aussi besoin de papier blanc, noir et jaune, et de quelques petits rectangles de papier blanc pliés en deux.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/gr6-glacier-thumbnail-render.webp" alt="Projet de satellite d'observation des glaciers" style="display: block; width: 60%; margin:auto;">

## Trois parties @showdialog

Ce tutoriel a trois parties :

1. **Utiliser :** Ton code est prêt. Recueille des données en direct avec ton satellite.
2. **Modifier :** Change le code pour choisir quand les données sont recueillies, puis fais une expérience.
3. **Créer :** Invente quelque chose de nouveau par toi-même.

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

Le code de ton satellite est déjà dans l'espace de travail. Découvrons comment il fonctionne.

1. Suis les instructions en haut de l'écran.
2. Clique sur **Dis-m'en plus!** pour plus d'information.
3. Clique sur l'ampoule pour de l'aide avec le code.

## Utiliser : étape 1

Regarde ton projet. Quelle pièce représente le **soleil**?

~hint Dis-m'en plus!
- L'**anneau de DEL** représente le soleil. Le code l'allume en blanc très brillant.
hint~

```blocks
fwdLights.ledRing1.setBrightness(10)
fwdLights.ledRing1.setAllPixelsColor(0xffffff)
```

## Utiliser : étape 2

Quelle pièce représente la **surface de la Terre**? Quelle pièce est le **satellite**?

~hint Dis-m'en plus!
- La **plaque de base** représente la surface de la Terre.
- Le **capteur solaire** est le satellite. Il mesure la quantité de lumière qui rebondit vers le haut depuis la surface.
- ``||datalogger:log data||`` enregistre chaque mesure, deux fois par seconde.
hint~

```blocks
basic.forever(function () {
    datalogger.log(datalogger.createCV("Light Level (%)", fwdSensors.solar1.lightLevel()))
    basic.pause(500)
})
```

## Utiliser : étape 3

Regardons les données de ton satellite.

Sous le simulateur du micro:bit, clique sur le bouton **Afficher données** de ton appareil. Un graphique s'ouvre et montre en direct les mesures de ton vrai projet.

~hint Dis-m'en plus!
- Si le bouton dit **Afficher données Simulateur**, ton micro:bit n'est pas jumelé. Le simulateur montre seulement des données inventées. Retourne jumeler ton micro:bit, puis télécharge de nouveau.
- Tu ne vois pas le bouton? Fais un zoom arrière : appuie sur **Ctrl** et **-** (Windows ou Chromebook) ou sur **Commande** et **-** (Mac).
hint~

## Utiliser : étape 4

Regarde le graphique. Place ta main au-dessus de la plaque de base, puis enlève-la. Qu'arrive-t-il à la ligne?

~hint Dis-m'en plus!
- Le graphique montre la quantité de lumière réfléchie vers le capteur solaire au fil du temps.
- Les nombres sont des pourcentages. **100** veut dire toute la lumière que le capteur peut détecter. **0** veut dire aucune lumière.
hint~

## Utiliser : étape 5

Faisons une expérience! D'abord, prédis comment le niveau de lumière va changer quand tu mettras chaque papier sur la plaque de base :

- le papier **blanc** (la neige et la glace)
- le papier **noir** (un océan ou une terre foncés)
- le papier **jaune** (de la neige en partie fondue)

## Utiliser : étape 6

Mets le papier **blanc** sur la plaque de base. Regarde le graphique. Ta prédiction était-elle bonne?

~hint Dis-m'en plus!
- Le blanc réfléchit presque toute la lumière visible, alors le niveau de lumière devrait **monter**.
hint~

## Utiliser : étape 7

Maintenant, mets le papier **noir** sur la plaque de base. Que se passe-t-il?

~hint Dis-m'en plus!
- Le noir absorbe presque toute la lumière visible, alors le niveau de lumière devrait **descendre**.
hint~

## Utiliser : étape 8

Essaie le papier **jaune**. Que remarques-tu?

~hint Dis-m'en plus!
- Le jaune réfléchit **une partie** de la lumière.
- Le niveau de lumière devrait monter, mais pas aussi haut qu'avec le papier blanc.
hint~

## Utiliser : étape 9

Essaie d'autres couleurs et d'autres matériaux, comme du papier d'aluminium ou un essuie-tout. Peux-tu expliquer ce que tu observes?

## Point de contrôle : Bravo! @showdialog

Ton satellite recueille de vraies données sur l'albédo!

**Réfléchis :** Pourquoi les scientifiques utilisent-ils des satellites au lieu d'aller visiter chaque glacier?

Tu peux arrêter ici. Ou clique sur **Suivant** pour passer à la **Partie 2 : Modifier**.

## Partie 2 : Modifier @showdialog

En ce moment, ton satellite enregistre des données **tout le temps**, même quand tu ne fais pas de test. Faisons en sorte qu'il recueille des données seulement quand tu le veux.

Après chaque changement, clique sur `|Télécharger|` pour envoyer ton code au micro:bit.

## Modifier : étape 1

Recueillons des données seulement pendant qu'on appuie sur le bouton **A**.

1. Ouvre ``||logic:Logique||``. Glisse un bloc ``||logic:si alors||`` dans ``||basic:toujours||``.
2. Ouvre ``||input:Entrée||``. Glisse ``||input:bouton A est pressé||`` dans la case du **si**.
3. Déplace ``||datalogger:log data||`` et ``||basic:pause||`` à l'intérieur du bloc **si**.

~hint Dis-m'en plus!
- C'est une **instruction conditionnelle**. Le code à l'intérieur s'exécute seulement quand la condition est vraie.
- Appuyer sur un bouton est une sorte d'**entrée**.
hint~

```blocks
basic.forever(function () {
    // @highlight
    if (input.buttonIsPressed(Button.A)) {
        datalogger.log(datalogger.createCV("Light Level (%)", fwdSensors.solar1.lightLevel()))
        basic.pause(500)
    }
})
```

## Modifier : étape 2

Testons-le. Télécharge ton code, puis débranche ton micro:bit.

Appuie sur **A** pendant 10 secondes, puis relâche. Les mesures sont sauvegardées dans ton micro:bit.

## Modifier : étape 3 @showdialog

Regardons les données que tu as sauvegardées.

1. Rebranche ton micro:bit à ton ordinateur.
2. Ouvre le lecteur **MICROBIT**. Utilise **Finder** sur un Mac, l'**Explorateur de fichiers** sur Windows ou **Fichiers** sur un Chromebook.
3. Ouvre le fichier qui s'appelle **MY_DATA**.
4. Clique sur **Visual preview** pour voir un graphique. L'axe des Y montre le niveau de lumière et l'axe des X montre le temps en secondes.

Reviens ici quand tu as terminé.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/MyDataWalkthrough.webp" style="width: 100%;">

**Besoin de plus d'aide?** Consulte ce [guide micro:bit sur l'enregistrement de données](https://microbit.org/get-started/user-guide/data-logging/#reading-data) (en anglais).

## C'est l'heure du défi! @showdialog

Rendons le satellite plus facile à utiliser. Nous allons :

1. Montrer une icône pour savoir quand des données sont recueillies.
2. Ajouter une façon d'effacer les anciennes données.

## Défi : étape 1

En ce moment, tu dois croire que les données sont sauvegardées. Montrons un signe sur le micro:bit.

Ouvre ``||basic:Base||``. Glisse ``||basic:montrer l'icône||`` à l'intérieur du bloc **si**, au-dessus de ``||datalogger:log data||``.

~hint Dis-m'en plus!
- Choisis l'icône que tu veux. L'exemple utilise un crochet.
- Télécharge et teste ton code!
hint~

```blocks
basic.forever(function () {
    if (input.buttonIsPressed(Button.A)) {
        // @highlight
        basic.showIcon(IconNames.Yes)
        datalogger.log(datalogger.createCV("Light Level (%)", fwdSensors.solar1.lightLevel()))
        basic.pause(500)
    }
})
```

## Défi : étape 2

As-tu remarqué que l'icône reste allumée, même après avoir relâché **A**? Le micro:bit ne sait pas quoi montrer quand on n'appuie pas sur **A**.

Clique sur le **+** en bas du bloc **si** pour ajouter un **sinon**. Mets un autre ``||basic:montrer l'icône||`` à l'intérieur.

~hint Dis-m'en plus!
- **Si** on appuie sur A, montre un crochet et recueille des données. **Sinon**, montre un X.
hint~

```blocks
basic.forever(function () {
    if (input.buttonIsPressed(Button.A)) {
        basic.showIcon(IconNames.Yes)
        datalogger.log(datalogger.createCV("Light Level (%)", fwdSensors.solar1.lightLevel()))
        basic.pause(500)
    } else {
        // @highlight
        basic.showIcon(IconNames.No)
    }
})
```

## Défi : étape 3

Ton journal est plein de données de test dont tu n'as pas besoin. Faisons en sorte que le bouton **B** les efface.

1. Glisse un autre bloc ``||logic:si alors||`` dans ``||basic:toujours||``, sous le premier.
2. Mets ``||input:bouton A est pressé||`` dans sa case. Tu le trouveras dans ``||input:Entrée||``. Change **A** pour **B**.
3. Ouvre ``||datalogger:Data Logger||``. Mets ``||datalogger:delete log||`` à l'intérieur du nouveau bloc **si**.

~hint Dis-m'en plus!
- ``||datalogger:delete log||`` efface toutes les données sauvegardées.
- Télécharge ton code. Ensuite, débranche le micro:bit, enregistre des données avec **A** et efface-les avec **B**.
hint~

```blocks
basic.forever(function () {
    if (input.buttonIsPressed(Button.A)) {
        basic.showIcon(IconNames.Yes)
        datalogger.log(datalogger.createCV("Light Level (%)", fwdSensors.solar1.lightLevel()))
        basic.pause(500)
    } else {
        basic.showIcon(IconNames.No)
    }
    // @highlight
    if (input.buttonIsPressed(Button.B)) {
        datalogger.deleteLog()
    }
})
```

## Défi : étape 4 @showdialog

Est-ce que ça a fonctionné? Rebranche ton micro:bit et ouvre **MY_DATA** de nouveau. Le journal devrait être vide.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/MyDataWalkthrough.webp" style="width: 100%;">

## Expérience @showdialog

Tu es maintenant prête ou prêt pour une vraie expérience sur l'albédo! Tu vas mesurer la lumière réfléchie vers le satellite dans sept situations :

1. La plaque de base seule
2. Du papier blanc (un glacier enneigé)
3. Du papier noir avec **quatre** rectangles blancs (des glaciers qui fondent)
4. Du papier noir avec **trois** rectangles blancs
5. Du papier noir avec **deux** rectangles blancs
6. Du papier noir avec **un** rectangle blanc
7. Du papier noir seul (un océan ou une terre sans glacier)

**Prédis :** Comment le niveau de lumière va-t-il changer d'une situation à l'autre?

Appuie sur **B** pour effacer ton journal avant de commencer.

## Expérience : étape 1

Débranche ton projet. Assure-toi que la plaque de base est vide.

Appuie sur **A** pendant 10 secondes, puis relâche.

~hint Dis-m'en plus!
- C'est ton **témoin** : ce à quoi ressemble la situation « normale » avant que tu changes quoi que ce soit.
hint~

## Expérience : étape 2

Couvre la plaque de base avec le papier **blanc**. Appuie sur **A** pendant 10 secondes, puis relâche.

~hint Dis-m'en plus!
- Le papier blanc représente un glacier en santé, couvert de neige. Il a un **albédo élevé**, alors il réfléchit beaucoup de lumière du soleil.
hint~

## Expérience : étape 3

Mets le papier **noir** sur la plaque de base. Disperse les quatre rectangles blancs par-dessus. Appuie sur **A** pendant 10 secondes.

~hint Dis-m'en plus!
- Le papier noir représente un océan ou une terre foncés. Il a un **albédo faible** et absorbe beaucoup de lumière du soleil.
- Les rectangles blancs sont des glaciers qui commencent à fondre.
hint~

## Expérience : étape 4

Enlève un rectangle à la fois. Après chacun, appuie sur **A** pendant 10 secondes.

~hint Dis-m'en plus!
- Cela représente des glaciers qui fondent au fil du temps.
- Qu'arrive-t-il à la lumière réfléchie chaque fois qu'un glacier disparaît?
hint~

## Expérience : étape 5

Quand tous les rectangles sont enlevés, appuie sur **A** pendant 10 secondes une dernière fois, avec seulement le papier noir.

## Expérience : étape 6 @showdialog

Comparons tes données avec tes prédictions.

1. Rebranche ton micro:bit à ton ordinateur.
2. Ouvre le lecteur **MICROBIT**, puis **MY_DATA**.
3. Clique sur **Visual preview** pour voir tes résultats sous forme de graphique.

Vois-tu le niveau de lumière descendre par étapes à mesure que les glaciers fondent?

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/MyDataWalkthrough.webp" style="width: 100%;">

## Point de contrôle : Excellent travail! @showdialog

Tu as fait une vraie expérience sur l'albédo!

**Réfléchis :** Comment tes données se comparent-elles à tes prédictions? Peux-tu expliquer les différences?

Tu peux arrêter ici. Ou clique sur **Suivant** pour passer à la **Partie 3 : Créer**.

## Partie 3 : Créer @showdialog

C'est à ton tour d'inventer!

**Défi :** Comment ton satellite pourrait-il en apprendre encore plus aux scientifiques sur la fonte des glaciers? Ajoute ta propre idée au code.

Il n'y a pas d'étapes cette fois. Teste tes idées, modifie-les et teste de nouveau. Clique sur l'ampoule si tu as besoin d'idées.

## Créer

Ajoute ta propre idée à ton satellite. Télécharge et teste-la.

~hint Besoin d'idées?
- Montre le niveau de lumière sur l'écran du micro:bit pendant que tu appuies sur **A**.
- Fais une « alerte de fonte » : joue un son ou montre une icône d'avertissement quand le niveau de lumière descend sous un nombre que tu choisis.
- Enregistre une deuxième colonne, comme ``||input:température (° C)||`` du micro:bit, pour comparer les surfaces.
- Teste de nouvelles « surfaces », comme du sable, de la terre ou des boules de coton, et compare leur albédo.
hint~

## Réflexion @showdialog

Pense à ton projet :

- Quel a été un défi? Comment l'as-tu résolu?
- Qu'est-ce que tu aimerais apprendre de plus?

## Terminé! @showdialog

Excellent travail! Clique sur `|Terminé|` pour terminer le tutoriel.

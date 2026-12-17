# Protéger les pollinisateurs avec un compteur d'abeilles

```package
fwd-climate-action=github:Forward-Education/pxt-climate-action#v2.1.1
```

```template
let bugVisits = 0
// Quand une abeille se pose sur le capteur tactile, ajoute 1 au compte et montre-le.
fwdButtons.touch1.onEvent(jacdac.ButtonEvent.Down, function () {
    bugVisits += 1
    basic.showNumber(bugVisits)
})
// Quand le programme démarre, remets le compte à 0 et montre-le.
bugVisits = 0
basic.showNumber(bugVisits)
```

## Bienvenue! @showdialog

Les abeilles transportent le pollen d'une fleur à l'autre. Cela aide les plantes à produire des fruits et des graines. Les scientifiques comptent les visites des abeilles pour savoir quelles fleurs elles préfèrent.

Aujourd'hui, tu vas utiliser un **compteur d'abeilles**. Chaque fois qu'une abeille se pose, le compteur ajoute 1.

Construis ton compteur d'abeilles avant de commencer.

![Projet de compteur d'abeilles](https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/gr4-bees-projectrender.webp)

## Trois parties @showdialog

Ce tutoriel a trois parties :

1. **Utiliser :** Ton code est prêt. Fais fonctionner ton compteur d'abeilles.
2. **Modifier :** Change le code pour voir à quoi sert chaque partie.
3. **Créer :** Invente quelque chose de nouveau par toi-même.

Tu peux arrêter après n'importe quelle partie. Ton travail est sauvegardé.

## Prépare-toi @showdialog

Allume ta plaque de connexion. Branche ton micro:bit à ton ordinateur.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/pluganim.webp" width="400">

## Jumelle ton micro:bit @showdialog

Clique sur les trois points à côté du bouton `|Télécharger|`. Clique sur **Connecter l'appareil**. Suis les étapes pour jumeler ton micro:bit.

![Jumelle ton micro:bit](https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/DownloadButtonGIF.webp)

## Télécharger

Clique sur `|Télécharger|` pour envoyer le code à ton micro:bit.

## Partie 1 : Utiliser @showdialog

Le code de ton compteur d'abeilles est déjà dans l'espace de travail. Voyons ce qu'il fait!

## Utiliser : étape 1

Regarde ton micro:bit. Il montre **0**.

Maintenant, touche le capteur tactile, comme une abeille qui se pose sur une fleur. Touche-le encore quelques fois. Que se passe-t-il?

~hint Dis-m'en plus!
- Chaque toucher ajoute 1 au nombre sur le micro:bit.
- Le nombre est le compte des visites d'abeilles.
hint~

## Utiliser : étape 2

Quelles sont les pièces de ton compteur d'abeilles? À quoi sert chaque pièce?

~hint Dis-m'en plus!
- Le **micro:bit** est le cerveau. Il prend des décisions et dit aux autres pièces quoi faire.
- La **plaque de connexion** est la colonne vertébrale. Elle relie le micro:bit aux autres pièces.
- Le **capteur tactile** est comme un organe des sens. Il sent quand une abeille se pose.
- Les **blocs de construction** sont le squelette. Ils tiennent tout en place.
hint~

## Utiliser : étape 3

Lis le code dans ton espace de travail. Trouve le bloc ``||fwdButtons:quand touch1 appui||``.

Le code à l'intérieur de ce bloc s'exécute **chaque fois** que le capteur est touché. Quelque chose qui arrive, comme une abeille qui se pose, s'appelle un **événement**.

~hint Dis-m'en plus!
- ``||variables:modifier bugVisits de 1||`` ajoute 1 au compte.
- ``||basic:montrer nombre||`` montre le nouveau compte sur le micro:bit.
hint~

```blocks
let bugVisits = 0
fwdButtons.touch1.onEvent(jacdac.ButtonEvent.Down, function () {
    bugVisits += 1
    basic.showNumber(bugVisits)
})
```

## Utiliser : étape 4

Clique de nouveau sur `|Télécharger|`. Qu'arrive-t-il au nombre?

Selon toi, quel bloc remet le compte à zéro?

~hint Dis-m'en plus!
- Le compte revient à **0**.
- ``||variables:définir bugVisits à 0||`` est dans ``||basic:au démarrage||``. Il s'exécute une fois, quand le programme démarre.
- C'est comme ça que les scientifiques commencent un nouveau compte chaque jour.
hint~

```blocks
let bugVisits = 0
bugVisits = 0
basic.showNumber(bugVisits)
```

## Point de contrôle : Bravo! @showdialog

Ton compteur d'abeilles fonctionne!

**Réfléchis :** Pourquoi les scientifiques voudraient-ils compter les visites des abeilles?

Tu peux arrêter ici. Ou clique sur **Suivant** pour passer à la **Partie 2 : Modifier**.

## Partie 2 : Modifier @showdialog

Maintenant, tu vas changer le code pour comprendre comment il fonctionne.

Après chaque changement, clique sur `|Télécharger|` pour envoyer ton nouveau code au micro:bit.

## Modifier : étape 1

Ton code utilise une **variable** appelée **bugVisits** pour garder le compte.

~hint Dis-m'en plus!
- Une variable garde de l'information dans ton code.
- Une variable, c'est comme une tirelire. L'argent peut entrer et sortir. Pour savoir combien tu as, tu regardes à l'intérieur.
- **bugVisits** veut dire « visites d'insectes » en anglais. Les noms des variables restent en anglais, comme dans le reste du code.
hint~

```blocks
let bugVisits = 0
bugVisits = 0
```

## Modifier : étape 2

Change le nombre dans ``||variables:définir bugVisits à 0||`` pour n'importe quel nombre de 1 à 5. Télécharge ton code.

Quel nombre vois-tu sur le micro:bit maintenant?

~hint Dis-m'en plus!
- Le micro:bit commence maintenant à compter à partir de ton nouveau nombre.
- L'exemple ci-dessous utilise 3. Ton nombre peut être différent.
- Tu ne vois pas de changement? N'oublie pas de télécharger ton code.
hint~

```blocks
let bugVisits = 0
// @highlight
bugVisits = 3
basic.showNumber(bugVisits)
```

## Modifier : étape 3

Maintenant, change le nombre dans ``||variables:modifier bugVisits de 1||`` pour **3**. Télécharge ton code et touche le capteur.

Que se passe-t-il?

~hint Dis-m'en plus!
- Chaque toucher ajoute maintenant 3 au compte.
- C'est comme mettre 3 pièces de monnaie dans ta tirelire en même temps.
hint~

```blocks
let bugVisits = 0
fwdButtons.touch1.onEvent(jacdac.ButtonEvent.Down, function () {
    // @highlight
    bugVisits += 3
    basic.showNumber(bugVisits)
})
```

## Modifier : étape 4

Chaque abeille devrait compter pour une seule visite. Remets les nombres comme avant :

- ``||variables:définir bugVisits à||`` de nouveau à **0**
- ``||variables:modifier bugVisits de||`` de nouveau à **1**

~hint Dis-m'en plus!
- Si chaque toucher ajoute 3, chaque abeille compte pour 3 abeilles. Ça mélangerait notre compte!
hint~

```blocks
let bugVisits = 0
fwdButtons.touch1.onEvent(jacdac.ButtonEvent.Down, function () {
    bugVisits += 1
    basic.showNumber(bugVisits)
})
bugVisits = 0
basic.showNumber(bugVisits)
```

## Modifier : étape 5

**Défi :** Fais allumer les DEL quand une abeille se pose.

Ouvre ``||fwdLights:Lumières||``. Glisse ``||fwdLights:définir tous les pixels de ledRing1 à||`` dans ``||fwdButtons:quand touch1 appui||``. Mets-le sous ``||variables:modifier bugVisits de 1||``.

~hint Dis-m'en plus!
- Le code à l'intérieur de ``||fwdButtons:quand touch1 appui||`` s'exécute quand une abeille se pose.
- Donc les lumières s'allument tout de suite après qu'on compte la visite.
hint~

```blocks
let bugVisits = 0
fwdButtons.touch1.onEvent(jacdac.ButtonEvent.Down, function () {
    bugVisits += 1
    // @highlight
    fwdLights.ledRing1.setAllPixelsColor(0xff0000)
    basic.showNumber(bugVisits)
})
```

## Modifier : étape 6

Le vert veut dire « vas-y »! Clique sur la bulle de couleur et rends les lumières **vertes** quand une abeille se pose.

Télécharge ton code et teste-le.

```blocks
let bugVisits = 0
fwdButtons.touch1.onEvent(jacdac.ButtonEvent.Down, function () {
    bugVisits += 1
    // @highlight
    fwdLights.ledRing1.setAllPixelsColor(0x00ff00)
    basic.showNumber(bugVisits)
})
```

## Modifier : étape 7

Maintenant, fais devenir les lumières **rouges** quand l'abeille s'envole.

Ouvre ``||fwdButtons:Boutons||``. Glisse un autre bloc ``||fwdButtons:quand touch1 appui||``. Change **appui** pour **relâchement**. Ensuite, ajoute un bloc ``||fwdLights:définir tous les pixels de ledRing1 à||`` à l'intérieur, réglé à rouge.

~hint Dis-m'en plus!
- **Appui**, c'est quand une abeille se pose. **Relâchement**, c'est quand l'abeille s'en va.
- Télécharge ton code et teste-le.
hint~

```blocks
let bugVisits = 0
fwdButtons.touch1.onEvent(jacdac.ButtonEvent.Down, function () {
    bugVisits += 1
    fwdLights.ledRing1.setAllPixelsColor(0x00ff00)
    basic.showNumber(bugVisits)
})
fwdButtons.touch1.onEvent(jacdac.ButtonEvent.Up, function () {
    fwdLights.ledRing1.setAllPixelsColor(0xff0000)
})
bugVisits = 0
basic.showNumber(bugVisits)
```

## Point de contrôle : Excellent travail! @showdialog

Tu as changé ton code pour rendre ton compteur d'abeilles encore meilleur!

**Réfléchis :** Comment les lumières aident-elles une personne qui observe la fleur?

Tu peux arrêter ici. Ou clique sur **Suivant** pour passer à la **Partie 3 : Créer**.

## Partie 3 : Créer @showdialog

C'est à ton tour d'inventer!

**Défi :** Comment ton compteur d'abeilles pourrait-il aider encore plus les scientifiques? Ajoute quelque chose de nouveau à ton code.

Il n'y a pas d'étapes cette fois. Teste tes idées, modifie-les et teste de nouveau. Clique sur l'ampoule si tu as besoin d'idées.

## Créer

Ajoute ta propre idée au compteur d'abeilles. Télécharge et teste-la.

~hint Besoin d'idées?
- Montre un visage content quand 10 abeilles sont venues.
- Appuie sur le bouton A pour remettre le compte à zéro sans télécharger.
- Change la couleur des lumières à mesure que plus d'abeilles viennent.
- Joue un son quand une abeille se pose.
hint~

## Réflexion @showdialog

Pense à ton projet :

- Quel a été un défi? Comment l'as-tu résolu?
- Qu'est-ce que tu aimerais apprendre de plus?

## Terminé! @showdialog

Excellent travail, scientifique! Clique sur `|Terminé|` pour terminer le tutoriel.

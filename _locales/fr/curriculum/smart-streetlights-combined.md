# Lampadaires intelligents

```package
fwd-climate-action=github:Forward-Education/pxt-climate-action#v2.1.1
```

```template
basic.forever(function () {
    basic.showNumber(input.temperature())
    basic.pause(100)
})
basic.forever(function () {
    if (fwdSensors.sonar1.isPastThreshold(0.2, fwdEnums.OverUnder.Under)) {
        fwdLights.ledRing1.setAllPixelsColor(0xffffff)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0x000000)
    }
    basic.pause(100)
})
```

## Bienvenue! @showdialog

La plupart des lampadaires restent allumés toute la nuit, même quand il n'y a personne autour. Ça gaspille beaucoup d'énergie.

Un **lampadaire intelligent** s'allume seulement quand quelqu'un est proche. Aujourd'hui, tu vas en programmer un!

Construis ton lampadaire avant de commencer.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/es-smartstreetlight-render.webp" alt="Projet de lampadaire intelligent" style="display: block; width: 70%; margin:auto;">

## Trois parties @showdialog

Ce tutoriel a trois parties :

1. **Utiliser :** Ton code est prêt. Fais fonctionner ton lampadaire.
2. **Modifier :** Change le code pour le personnaliser.
3. **Créer :** Conçois un lampadaire pour un événement spécial.

Tu peux arrêter après n'importe quelle partie. Ton travail est sauvegardé.

## Prépare-toi @showdialog

Allume ta plaque de connexion. Branche ton micro:bit à ton ordinateur.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/pluganim.webp" alt="Branche le micro:bit dans un port USB de l'ordinateur" style="display: block; width: 40%; margin:auto;">

## Jumelle ton micro:bit @showdialog

Clique sur les trois points à côté du bouton `|Télécharger|`. Clique sur **Connecter l'appareil**. Suis les étapes pour jumeler ton micro:bit.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/pairmicrobitGIF.webp" alt="Jumelle ton micro:bit" style="display: block; width: 60%; margin:auto;">

## Télécharger

Clique sur `|Télécharger|` pour envoyer le code à ton micro:bit.

## Partie 1 : Utiliser @showdialog

Le code de ton lampadaire est prêt. Voyons ce qu'il fait!

Clique sur **Dis-m'en plus!** si tu as besoin d'aide.

## Utiliser : étape 1

Regarde ton lampadaire. Peux-tu nommer toutes ses pièces?

~hint Dis-m'en plus!
- Le **micro:bit** est le cerveau. Il exécute le code qui dit au lampadaire quoi faire.
- Le **capteur sonar** peut savoir quand quelque chose est proche, comme une personne ou une voiture.
- L'**anneau de DEL** est la lumière.
hint~

## Utiliser : étape 2

Selon toi, pourquoi notre lampadaire a-t-il un [**capteur sonar**](https://learn.forwardedu.com/sonar-sensor/) (en anglais)?

~hint Dis-m'en plus!
- Un capteur sonar fonctionne comme une chauve-souris! Il envoie un son et écoute l'écho. Ça lui dit à quelle distance sont les objets.
- On veut que la lumière s'allume quand des personnes ou des voitures s'approchent.
hint~

## Utiliser : étape 3

Lis le code dans ton espace de travail, de haut en bas.

Selon toi, que va-t-il se passer quand tu vas approcher ta main du capteur sonar?

## Utiliser : étape 4

Testons-le!

1. Approche lentement ta main du capteur sonar. Que se passe-t-il?
2. Éloigne ta main. Que se passe-t-il?
3. Garde ta main devant le capteur pendant quelques secondes. Que se passe-t-il?

Ta prédiction était-elle bonne?

## Utiliser : étape 5

Le lampadaire utilise une **instruction conditionnelle** pour décider **quand** s'allumer. Peux-tu la trouver dans le code?

~hint Dis-m'en plus!
- **Si** quelque chose est plus proche que 0.2 m (20 cm), l'anneau de DEL s'allume.
- **Sinon** (s'il n'y a rien de proche), l'anneau de DEL s'éteint.
hint~

```blocks
basic.forever(function () {
    // @highlight
    if (fwdSensors.sonar1.isPastThreshold(0.2, fwdEnums.OverUnder.Under)) {
        fwdLights.ledRing1.setAllPixelsColor(0xffffff)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0x000000)
    }
    basic.pause(100)
})
```

## Utiliser : étape 6

Regarde l'écran du micro:bit. Il montre la **température** en °C.

Dans les vraies villes, les lampadaires intelligents peuvent aussi partager de l'information, comme la météo, des avertissements de circulation ou des événements de la communauté.

```blocks
basic.forever(function () {
    // @highlight
    basic.showNumber(input.temperature())
    basic.pause(100)
})
```

## Point de contrôle : Bravo! @showdialog

Ton lampadaire intelligent fonctionne!

**Réfléchis :** Comment un lampadaire intelligent aide-t-il à économiser de l'énergie?

Tu peux arrêter ici. Ou clique sur **Suivant** pour passer à la **Partie 2 : Modifier**.

## Partie 2 : Modifier @showdialog

Maintenant, tu vas changer le code pour personnaliser ton lampadaire.

Après chaque changement, clique sur `|Télécharger|` et teste ton lampadaire.

## Modifier : étape 1

En ce moment, la lumière s'allume seulement quand quelque chose est plus proche que **0.2 m** (20 cm).

Comment pourrais-tu la faire réagir à des choses plus **éloignées**?

~hint Dis-m'en plus!
- Change **0.2** dans ``||fwdSensors:sonar1 est en dessous de 0.2 m||`` pour un nombre plus grand, comme **0.5** ou **1**.
- N'oublie pas de télécharger ton nouveau code!
hint~

```blocks
basic.forever(function () {
    // @highlight
    if (fwdSensors.sonar1.isPastThreshold(1, fwdEnums.OverUnder.Under)) {
        fwdLights.ledRing1.setAllPixelsColor(0xffffff)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0x000000)
    }
    basic.pause(100)
})
```

## Modifier : étape 2

Les lampadaires n'ont pas besoin d'être d'un blanc brillant. Certaines villes utilisent des couleurs plus chaudes pour réduire la **pollution lumineuse**.

Clique sur le cercle blanc dans le premier bloc ``||fwdLights:définir tous les pixels de ledRing1 à||``. Choisis une nouvelle couleur.

~hint Dis-m'en plus!
- Laisse le deuxième bloc en noir. C'est lui qui éteint la lumière.
hint~

```blocks
basic.forever(function () {
    if (fwdSensors.sonar1.isPastThreshold(1, fwdEnums.OverUnder.Under)) {
        // @highlight
        fwdLights.ledRing1.setAllPixelsColor(0xffff00)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0x000000)
    }
    basic.pause(100)
})
```

## Modifier : étape 3

Et si ton lampadaire montrait un message ou une image au lieu de la température?

Remplace ``||basic:montrer nombre||`` par ``||basic:afficher texte||`` ou ``||basic:montrer l'icône||``.

~hint Dis-m'en plus!
- Change seulement le bloc qui montre la température. Garde ton code de lumière tel quel!
- L'exemple montre un message. Tu pourrais montrer une icône à la place.
- Le micro:bit n'affiche pas bien les accents, alors écris ton message sans accents.
hint~

```blocks
basic.forever(function () {
    // @highlight
    basic.showString("Circulation devant!")
    basic.pause(100)
})
```

## Point de contrôle : Excellent travail! @showdialog

Tu as personnalisé ton lampadaire!

**Réfléchis :** Quelle information serait la plus utile à partager par un lampadaire dans ton quartier?

Tu peux arrêter ici. Ou clique sur **Suivant** pour passer à la **Partie 3 : Créer**.

## Partie 3 : Créer @showdialog

Les lampadaires ne servent pas seulement à la sécurité. Ils peuvent aussi apporter de l'art et de la fête dans une ville!

**Défi :** Conçois ton lampadaire pour célébrer une fête ou un événement qui est important pour toi.

Il n'y a pas d'étapes cette fois. Essaie tes idées, teste-les et modifie-les. Clique sur l'ampoule si tu as besoin d'idées.

## Créer

Conçois ton lampadaire thématique. Télécharge et teste-le.

~hint Besoin d'idées?
- Choisis une couleur et un message ou une icône qui vont avec ton thème.
- Fais un clic droit sur tes nouveaux blocs et choisis **Ajouter un commentaire**. Explique le lien avec ton thème.
- Décore le poteau avec du papier de construction et d'autre matériel de bricolage.
hint~

## Réflexion @showdialog

Pense à ton projet :

- Quelle partie était difficile? Comment as-tu trouvé la solution?
- De quelle autre façon pourrais-tu améliorer ton lampadaire?

## Terminé! @showdialog

Excellent travail! Clique sur `|Terminé|` pour terminer le tutoriel.

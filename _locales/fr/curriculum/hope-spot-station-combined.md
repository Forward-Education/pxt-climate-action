# Station de surveillance d'un Hope Spot

```package
fwd-climate-action=github:Forward-Education/pxt-climate-action#v2.1.1
radio=radio
```

```template
// Le bouton A allume la station de surveillance
input.onButtonPressed(Button.A, function () {
    stationOn = true
})
// Fonction qui fait tourner le capteur sonar par bonds de 10 degrés
function rotateSensor () {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, angle)
    angle += 10
    if (angle >= 210) {
        angle = 0
    }
}
// Le bouton B éteint la station de surveillance
input.onButtonPressed(Button.B, function () {
    stationOn = false
})
let angle = 0
let stationOn = false
stationOn = false // S'assurer que la station est éteinte au départ
angle = 0 // Faire démarrer le servomoteur à 0 degré
fwdLights.ledRing1.setAllPixelsColor(0x000000)
// Boucle principale pour surveiller les navires
basic.forever(function () {
    // Le reste du code s'exécute seulement si stationOn est VRAI. C'est comme ça que les boutons allument et éteignent la station.
    if (stationOn == true) {
        // Vérifier qu'il n'y a rien à proximité (distance > 0.1 m)
        if (fwdSensors.sonar1.distance() > 0.1) {
            fwdLights.ledRing1.setAllPixelsColor(0x000000) // Éteindre l'anneau de DEL (zone sécuritaire)
            rotateSensor() // Continuer à balayer la zone
        } else {
            fwdLights.ledRing1.setAllPixelsColor(0xff0000) // Mettre l'anneau de DEL en rouge (zone dangereuse)
        }
        basic.pause(100)
    } else {
        fwdBase.rightServo.setEnabled(false) // Éteindre le servomoteur quand la station est éteinte
    }
})
```

## Bienvenue! @showdialog

Les **Hope Spots** (« points d'espoir ») sont des zones de l'océan particulièrement importantes pour la vie marine. Plusieurs sont protégées, mais des navires peuvent quand même les endommager en y entrant, en y jetant l'ancre ou en les polluant.

Aujourd'hui, tu vas programmer une **station de surveillance d'un Hope Spot** qui balaie l'eau à la recherche de navires et envoie un avertissement quand l'un d'eux s'approche trop.

Construis ta station avant de commencer.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/hs-hopespots-station-render.webp" alt="Station de surveillance d'un Hope Spot" style="display: block; width: 60%; margin:auto;">

## Trois parties @showdialog

Ce tutoriel a trois parties :

1. **Utiliser :** Ton code est prêt. Fais balayer ta station à la recherche de navires.
2. **Modifier :** Règle le balayage et ajoute des niveaux d'avertissement.
3. **Créer :** Invente quelque chose de nouveau par toi-même.

Tu peux arrêter après n'importe quelle partie. Ton travail est sauvegardé.

## Prépare-toi @showdialog

Allume ta plaque de connexion. Branche ton micro:bit à ton ordinateur.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/pluganim.webp" alt="Branche le micro:bit dans un port USB de l'ordinateur" style="display: block; width: 40%; margin:auto;">

## Jumelle ton micro:bit @showdialog

Clique sur les trois points à côté du bouton `|Télécharger|`. Clique sur **Connecter l'appareil**. Suis les étapes pour jumeler ton micro:bit.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/pairmicrobitGIF.webp" alt="Jumelle ton micro:bit" style="display: block; width: 60%; margin:auto;">

## Télécharger

Clique sur `|Télécharger|` pour envoyer le code de départ à ton micro:bit.

## Partie 1 : Utiliser @showdialog

Le code de ta station est déjà dans l'espace de travail. Découvrons comment il fonctionne.

1. Suis les étapes en haut de l'écran.
2. Clique sur **Dis-m'en plus!** pour plus de détails.
3. Clique sur l'ampoule pour de l'aide avec le code.
4. Clique sur la bulle sur un bloc pour lire son commentaire.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/tellmore_hintbox_gif.webp" style="display: block; width: 80%; margin:auto;">

## Utiliser : étape 1

Regarde ta station. Quelles pièces électroniques peux-tu trouver? Selon toi, comment fonctionnent-elles ensemble?

~hint Dis-m'en plus!
- Le **servomoteur de position** tourne jusqu'à des angles précis, entre 0° et 270°.
- Le **capteur sonar** mesure la distance en envoyant des ondes sonores et en calculant le temps que prend l'écho pour revenir.
- L'**anneau de DEL** peut montrer différentes couleurs.
- Ces pièces sont reliées à la **plaque de connexion** par des câbles.
- Le **micro:bit** contient le code qui dit à chaque pièce quoi faire et quand.
hint~

## Utiliser : étape 2

Lis le code dans l'espace de travail, y compris les commentaires.

Selon toi, que va-t-il se passer quand tu vas exécuter le programme? Quelles parties du code t'ont aidé à faire cette prédiction?

## Utiliser : étape 3

Appuie sur **A** pour allumer la station.

A-t-elle réagi comme tu l'avais prédit? Sinon, qu'est-ce qui était différent? Essaie d'expliquer pourquoi.

## Utiliser : étape 4

Le servomoteur fait tourner le capteur sonar pour qu'il puisse balayer la zone à la recherche de navires. Observe-le attentivement. Quels angles balaie-t-il?

Quelle partie du programme contrôle ce mouvement?

~hint Dis-m'en plus!
- La **fonction** ``||functions:rotateSensor||`` déplace le capteur sonar jusqu'à l'``||variables:angle||`` actuel, puis ajoute 10°.
- Quand l'angle atteint 210°, il revient à 0° et un nouveau balayage commence.
- Ça peut aider de regarder aussi le servomoteur dans le simulateur!
hint~

```blocks
function rotateSensor () {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, angle)
    angle += 10
    if (angle >= 210) {
        angle = 0
    }
}
```

## Utiliser : étape 5

Une **fonction** est un groupe de blocs avec un nom, que tu peux exécuter en l'**appelant**. À quel endroit du code ``||functions:rotateSensor||`` est-elle appelée?

~hint Dis-m'en plus!
- Elle est appelée dans une **instruction conditionnelle** dans ``||basic:toujours||``.
- Elle s'exécute seulement quand ``||fwdSensors:distance de sonar1 (m)||`` est **plus grande que 0.1 m**. Autrement dit, le capteur continue de balayer tant qu'aucun navire n'est proche.
hint~

```blocks
// @hide
function rotateSensor () {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, angle)
    angle += 10
    if (angle >= 210) {
        angle = 0
    }
}
basic.forever(function () {
    if (stationOn == true) {
        if (fwdSensors.sonar1.distance() > 0.1) {
            fwdLights.ledRing1.setAllPixelsColor(0x000000)
            // @highlight
            rotateSensor()
        } else {
            fwdLights.ledRing1.setAllPixelsColor(0xff0000)
        }
        basic.pause(100)
    } else {
        fwdBase.rightServo.setEnabled(false)
    }
})
```

## Utiliser : étape 6

Les fonctions rendent le code plus facile à lire, et on peut les **réutiliser**.

Quels autres projets pourraient utiliser une fonction de balayage comme celle-ci?

~hint Dis-m'en plus!
- Le balayage est utile chaque fois qu'on doit chercher dans un intervalle, comme pour [suivre la lumière du soleil avec un panneau solaire](https://learn.forwardedu.com/make-your-solar-panel-look-like-the-real-world-version/) (en anglais).
hint~

## Utiliser : étape 7

Imagine qu'un objet est un navire. Approche-le lentement du capteur sonar pendant que la station balaie.

Que se passe-t-il? Quelle partie du programme cause cela?

~hint Dis-m'en plus!
- Quand quelque chose est **à 0.1 m ou moins**, l'anneau de DEL devient **rouge**.
- Le capteur arrête aussi de balayer, alors il reste pointé vers le navire.
hint~

```blocks
// @hide
function rotateSensor () {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, angle)
    angle += 10
    if (angle >= 210) {
        angle = 0
    }
}
basic.forever(function () {
    if (stationOn == true) {
        if (fwdSensors.sonar1.distance() > 0.1) {
            fwdLights.ledRing1.setAllPixelsColor(0x000000)
            rotateSensor()
        } else {
            // @highlight
            fwdLights.ledRing1.setAllPixelsColor(0xff0000)
        }
        basic.pause(100)
    } else {
        fwdBase.rightServo.setEnabled(false)
    }
})
```

## Utiliser : étape 8

Appuie sur **B** pour éteindre la station. Qu'arrive-t-il au servomoteur?

~hint Dis-m'en plus!
- Quand ``||variables:stationOn||`` est faux, le code dans la partie **sinon** éteint le servomoteur.
- Cela économise la batterie pendant que la station ne balaie pas.
hint~

## Utiliser : étape 9

Imagine que cette station est construite sur une ancienne [plateforme pétrolière](https://fr.wikipedia.org/wiki/Plate-forme_p%C3%A9troli%C3%A8re) réutilisée.

Pourquoi les anciennes plateformes pétrolières pourraient-elles être utiles pour protéger la vie marine? Fais une petite recherche pour appuyer ta réponse.

## Point de contrôle : Bravo! @showdialog

Ta station balaie l'eau à la recherche de navires et envoie un avertissement quand l'un d'eux s'approche trop!

**Réfléchis :** Comment des systèmes comme celui-ci pourraient-ils être utilisés à grande échelle pour protéger de nombreux Hope Spots?

Tu peux arrêter ici. Ou clique sur **Suivant** pour passer à la **Partie 2 : Modifier**.

## Partie 2 : Modifier @showdialog

Maintenant, tu vas régler ta station, puis ajouter des avertissements plus détaillés.

Après chaque changement, clique sur `|Télécharger|` et teste ta station.

## Modifier : étape 1

Commençons par changer la façon dont la fonction ``||functions:rotateSensor||`` balaie.

Change le nombre dans ``||variables:modifier angle de 10||``. Essaie **20**, puis **5**. Comment le mouvement du capteur change-t-il?

~hint Dis-m'en plus!
- Un **plus grand** bond balaie la zone plus **rapidement**, mais pourrait manquer un navire entre deux bonds.
- Un **plus petit** bond balaie plus **lentement**, mais de façon plus **complète**.
- Lequel choisirais-tu pour une vraie station? Pourquoi?
hint~

```blocks
function rotateSensor () {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, angle)
    // @highlight
    angle += 20
    if (angle >= 210) {
        angle = 0
    }
}
```

## Modifier : étape 2

En ce moment, le balayage revient à 0° quand il atteint **210°**. Essaie quelques limites maximales différentes.

Comment chaque changement modifie-t-il le balayage? Quelle limite voudrais-tu pour une vraie station?

~hint Dis-m'en plus!
- Une limite **plus grande** fait couvrir une zone **plus large** au balayage. Une limite plus petite la rétrécit.
- Le servomoteur de position peut tourner jusqu'à **270°**. Pour couvrir le plus possible du Hope Spot, essaie **270**.
hint~

```blocks
function rotateSensor () {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, angle)
    angle += 20
    // @highlight
    if (angle >= 270) {
        angle = 0
    }
}
```

## Modifier : étape 3

Maintenant, change la distance de détection. Dans l'**instruction conditionnelle** principale, change **0.1** dans ``||fwdSensors:distance de sonar1 (m)||`` **> 0.1**.

Essaie quelques valeurs. Laquelle fonctionne le mieux?

~hint Dis-m'en plus!
- Un nombre **plus grand** avertit des navires quand ils sont encore plus loin.
- Quel est l'inconvénient d'avertir trop tôt, ou trop tard?
hint~

```blocks
// @hide
function rotateSensor () {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, angle)
    angle += 20
    if (angle >= 270) {
        angle = 0
    }
}
basic.forever(function () {
    if (stationOn == true) {
        // @highlight
        if (fwdSensors.sonar1.distance() > 0.3) {
            fwdLights.ledRing1.setAllPixelsColor(0x000000)
            rotateSensor()
        } else {
            fwdLights.ledRing1.setAllPixelsColor(0xff0000)
        }
        basic.pause(100)
    } else {
        fwdBase.rightServo.setEnabled(false)
    }
})
```

## C'est l'heure du défi! @showdialog

Tu as réglé la fonction ``||functions:rotateSensor||`` et la distance de détection.

Maintenant, améliorons la station avec des **avertissements plus détaillés**.

## Défi : étape 1

En ce moment, l'anneau de DEL est soit éteint, soit rouge. Peux-tu ajouter un niveau de **prudence**?

- **Éteint :** distance sécuritaire
- **Jaune :** prudence (le navire s'approche)
- **Rouge :** danger (très proche)

Essaie d'abord par toi-même, puis passe à l'étape suivante pour vérifier.

## Défi : étape 2

Clique sur le **+** en bas du bloc **si** principal pour ajouter un **sinon si**. Ensuite, crée trois zones :

- **Éteint** quand la distance est plus de **1 m**
- **Jaune** quand elle est plus de **0.1 m** et jusqu'à **1 m**
- **Rouge** quand elle est de **0.1 m** ou moins

Continue d'appeler ``||functions:rotateSensor||`` dans les zones éteinte et jaune, pour que la station continue de balayer. Ajuste les distances selon ta station.

~hint Dis-m'en plus!
- La zone jaune utilise une **condition composée** avec ``||logic:et||`` : les deux parties doivent être vraies.
hint~

```blocks
// @hide
function rotateSensor () {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, angle)
    angle += 20
    if (angle >= 270) {
        angle = 0
    }
}
basic.forever(function () {
    if (stationOn == true) {
        if (fwdSensors.sonar1.distance() > 1) {
            fwdLights.ledRing1.setAllPixelsColor(0x000000)
            rotateSensor()
        } else if (fwdSensors.sonar1.distance() > 0.1 && fwdSensors.sonar1.distance() <= 1) {
            // @highlight
            fwdLights.ledRing1.setAllPixelsColor(0xffff00)
            rotateSensor()
        } else {
            fwdLights.ledRing1.setAllPixelsColor(0xff0000)
        }
        basic.pause(100)
    } else {
        fwdBase.rightServo.setEnabled(false)
    }
})
```

## Défi : étape 3

C'est le temps de tester! Télécharge ton code, puis débranche ta station.

Utilise des objets comme « navires » à différentes distances et à différents angles. L'anneau de DEL devient-il jaune quand un navire s'approche, puis rouge quand il est très proche?

Ajuste tes distances jusqu'à ce que chaque zone fonctionne comme tu le veux.

## Point de contrôle : Excellent travail! @showdialog

Ta station a maintenant trois niveaux d'avertissement!

**Réfléchis :** Pourquoi est-ce utile d'avertir les navires tôt, avant qu'ils arrivent dans la zone dangereuse?

Tu peux arrêter ici. Ou clique sur **Suivant** pour passer à la **Partie 3 : Créer**.

## Partie 3 : Créer @showdialog

C'est à ton tour d'inventer!

**Défi :** Comment ta station pourrait-elle protéger son Hope Spot encore mieux? Ajoute ta propre idée au code.

Il n'y a pas d'étapes cette fois. Teste tes idées, modifie-les et teste de nouveau. Clique sur l'ampoule si tu as besoin d'idées.

## Créer

Ajoute ta propre idée à ta station. Télécharge et teste-la.

~hint Besoin d'idées?
- **Alertes radio :** utilise des blocs ``||radio:Radio||`` pour envoyer une alerte à un deuxième micro:bit, dans une « base de patrouille », quand un navire entre dans la zone dangereuse.
- **Alarme sonore :** joue un son d'avertissement quand un navire est dans la zone rouge.
- **Compteur de navires :** compte combien de navires sont entrés dans la zone dangereuse et montre le total sur le micro:bit.
- **Balayage plus intelligent :** fais aller le capteur d'un côté à l'autre, au lieu de revenir d'un coup à 0°.
hint~

## Réflexion @showdialog

Pense à ton projet :

- Quel a été un défi? Comment l'as-tu surmonté?
- Comment des systèmes comme celui-ci pourraient-ils aider à protéger les Hope Spots partout dans le monde?
- Qu'est-ce que tu aimerais apprendre de plus?

## Terminé! @showdialog

Excellent travail! Clique sur `|Terminé|` pour terminer le tutoriel.

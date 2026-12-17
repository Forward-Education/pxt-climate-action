# Turbidimètres

```package
fwd-climate-action=github:Forward-Education/pxt-climate-action#v2.1.1
```

```template
input.onButtonPressed(Button.A, function () {
    basic.showNumber(fwdSensors.solar1.lightLevel())
})
fwdLights.ledRing1.setBrightness(10)
fwdLights.ledRing1.setAllPixelsColor(0xffffff)
```

## Bienvenue! @showdialog

La **turbidité** nous indique à quel point l'eau est trouble. L'eau trouble est remplie de minuscules particules, comme de la terre, des algues ou de la pollution. Les scientifiques mesurent la turbidité pour vérifier si les rivières et les lacs sont en santé, et si l'eau est potable.

Aujourd'hui, tu vas utiliser un modèle de **turbidimètre** pour comparer des échantillons d'eau.

Construis ton turbidimètre avant de commencer. Il te faut aussi deux échantillons d'eau dans des verres transparents :

1. **De l'eau du robinet** (faible turbidité)
2. **De l'eau du robinet avec 15 mL (1 cuillère à soupe) de bicarbonate de soude** bien mélangé (turbidité élevée)

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/ms-turbidity-render.webp" alt="Projet de turbidimètre" style="display: block; width: 100%; margin:auto;">

## Trois parties @showdialog

Ce tutoriel a trois parties :

1. **Utiliser :** Ton code est prêt. Mesure tes échantillons d'eau.
2. **Modifier :** Change le code pour que ton turbidimètre te dise si l'eau est claire ou trouble.
3. **Créer :** Invente quelque chose de nouveau.

Tu peux arrêter après n'importe quelle partie. Ton travail est sauvegardé.

## Prépare-toi @showdialog

Allume ta plaque de connexion. Branche ton micro:bit à ton ordinateur.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/pluganim.webp" alt="Branche le micro:bit dans le port USB de l'ordinateur" style="display: block; width: 40%; margin:auto;">

## Jumelle ton micro:bit @showdialog

Clique sur les trois points à côté du bouton `|Télécharger|`. Clique sur **Connecter l'appareil**. Suis les étapes pour jumeler ton micro:bit.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/pairmicrobitGIF.webp" alt="Jumelle ton micro:bit" style="display: block; width: 60%; margin:auto;">

## Télécharger

Clique sur `|Télécharger|` pour envoyer le code de départ à ton micro:bit.

## Partie 1 : Utiliser @showdialog

Le code de ton turbidimètre est déjà dans l'espace de travail. Découvrons comment il fonctionne.

1. Suis les instructions en haut de l'écran.
2. Clique sur **Dis-m'en plus!** pour plus d'information.
3. Clique sur l'ampoule pour de l'aide avec le code.

## Utiliser : étape 1

Regarde ton turbidimètre. Peux-tu trouver la **source de lumière** et le **capteur de lumière**?

~hint Dis-m'en plus!
- L'**anneau de DEL** est la source de lumière. Il fait briller la lumière à travers l'échantillon d'eau.
- Le **capteur solaire** est le capteur de lumière.
- Le capteur solaire est placé à **angle droit** (90°) par rapport à l'anneau de DEL. Il capte seulement la lumière qui **rebondit** sur les particules dans l'eau.
- Plus il y a de particules dans l'eau, plus la lumière est dispersée vers le capteur.
hint~

![La lumière est dispersée par les particules dans un échantillon trouble](https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/NTUsensor-cloudysample.png)

## Utiliser : étape 2

Regarde le code dans l'espace de travail. Que penses-tu qu'il va faire?

~hint Dis-m'en plus!
- Les deux blocs de l'anneau de DEL dans ``||basic:au démarrage||`` allument l'anneau en blanc brillant.
- Quand tu appuies sur **A**, le micro:bit affiche la mesure du capteur solaire. C'est ta **mesure de turbidité**.
hint~

```blocks
fwdLights.ledRing1.setBrightness(10)
fwdLights.ledRing1.setAllPixelsColor(0xffffff)
input.onButtonPressed(Button.A, function () {
    basic.showNumber(fwdSensors.solar1.lightLevel())
})
```

## Utiliser : étape 3

Place l'échantillon d'**eau du robinet** entre l'anneau de DEL et le capteur solaire, comme dans l'image ci-dessous. Assure-toi que le verre est stable et ne se renversera pas.

![Échantillon d'eau du robinet dans le turbidimètre](https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/ms-turbidity-water-render.webp)

## Utiliser : étape 4

Appuie sur **A**. Quelle est la mesure pour l'eau du robinet? Note-la.

## Utiliser : étape 5

Maintenant, place l'échantillon avec le **bicarbonate de soude** dans le turbidimètre, comme dans l'image ci-dessous.

Comment penses-tu que sa mesure sera différente? Pourquoi?

![Échantillon d'eau trouble dans le turbidimètre](https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/ms-turbidity-dirty-render.webp)

## Utiliser : étape 6

Appuie sur **A**. Note la mesure. Ta prédiction était-elle bonne?

## Utiliser : étape 7

Compare tes deux mesures :

1. Quel échantillon avait la mesure de turbidité la plus élevée?
2. Qu'est-ce que cela te dit sur la clarté de chaque échantillon?
3. Qu'est-ce que cela te dit sur la quantité de particules dans chaque échantillon?

~hint Dis-m'en plus!
- L'échantillon trouble devrait avoir une mesure **plus élevée**. Plus il y a de particules, plus la lumière est dispersée vers le capteur.
- Ton turbidimètre mesure le niveau de lumière en **%**. Les vrais turbidimètres mesurent la turbidité en **NTU** (unités de turbidité néphélométriques). Ils fonctionnent de la même façon, mais ils sont étalonnés avec des échantillons standards.
hint~

## Point de contrôle : Bravo! @showdialog

Ton turbidimètre peut faire la différence entre de l'eau claire et de l'eau trouble!

**Réfléchis :** Pourquoi est-il important de tester plus d'un échantillon d'eau?

Tu peux arrêter ici. Ou clique sur **Suivant** pour passer à la **Partie 2 : Modifier**.

## Partie 2 : Modifier @showdialog

Maintenant, tu vas changer le code pour que ton turbidimètre te dise si l'eau est **claire** ou **trouble**.

Après chaque changement, clique sur `|Télécharger|` et teste ton turbidimètre.

## Modifier : étape 1

Remets l'**eau du robinet** dans le turbidimètre. Appuie sur **A** plusieurs fois et note chaque mesure.

Ensuite, calcule la **moyenne** : additionne les mesures et divise par le nombre de mesures.

~hint Dis-m'en plus!
- Les mesures changent un peu chaque fois. Les scientifiques prennent plusieurs mesures et en font la moyenne pour obtenir un résultat plus fiable.
hint~

## Modifier : étape 2

Les mesures ont beaucoup de décimales, ce qui les rend difficiles à lire. Arrondissons-les à des nombres entiers.

Ouvre ``||math:Maths||``. Glisse le bloc ``||math:arrondi||`` sur le bloc ``||fwdSensors:niveau de lumière de solar1 (%)||``, pour qu'il l'entoure.

```blocks
input.onButtonPressed(Button.A, function () {
    // @highlight
    basic.showNumber(Math.round(fwdSensors.solar1.lightLevel()))
})
```

## Modifier : étape 3

Un nombre tout seul ne nous dit pas si l'eau est claire ou trouble. Faisons en sorte que le turbidimètre décide pour nous!

Nous allons utiliser la moyenne de l'eau du robinet comme référence pour l'eau **claire**. Si une mesure est égale ou inférieure à cette moyenne, l'eau est **CLAIRE**. Si elle est plus élevée, l'eau est **TROUBLE**.

~hint Dis-m'en plus!
- Nous allons utiliser une **instruction conditionnelle**. Elle permet au programme de prendre une décision.
- Le code à l'intérieur s'exécute seulement quand la condition est vraie.
hint~

## Modifier : étape 4

Ouvre ``||logic:Logique||``. Glisse un bloc ``||logic:si vrai alors||`` dans ``||input:lorsque le bouton A est pressé||``, sous ``||basic:montrer nombre||``.

```blocks
input.onButtonPressed(Button.A, function () {
    basic.showNumber(Math.round(fwdSensors.solar1.lightLevel()))
    // @highlight
    if (true) {

    }
})
```

## Modifier : étape 5

Glisse un bloc de comparaison ``||logic:0 < 0||`` dans la case du **si**. Change **<** pour **≤** (plus petit ou égal à).

```blocks
input.onButtonPressed(Button.A, function () {
    basic.showNumber(Math.round(fwdSensors.solar1.lightLevel()))
    // @highlight
    if (0 <= 0) {

    }
})
```

## Modifier : étape 6

Mets un bloc ``||fwdSensors:niveau de lumière de solar1 (%)||`` dans la première case. Dans la deuxième case, écris ta **moyenne pour l'eau du robinet** de l'étape 1.

~hint Dis-m'en plus!
- L'exemple utilise **70**. Utilise ta propre moyenne!
- Les mesures de l'eau du robinet sont parfois un peu plus élevées que la moyenne. Ajouter quelques points, comme la moyenne **+ 5**, empêche que l'eau du robinet soit classée trouble par erreur.
hint~

```blocks
input.onButtonPressed(Button.A, function () {
    basic.showNumber(Math.round(fwdSensors.solar1.lightLevel()))
    // @highlight
    if (fwdSensors.solar1.lightLevel() <= 70) {

    }
})
```

## Modifier : étape 7

Ouvre ``||basic:Base||``. Mets un bloc ``||basic:afficher texte||`` dans le **si**. Change « Hello! » pour **CLAIRE**.

```blocks
input.onButtonPressed(Button.A, function () {
    basic.showNumber(Math.round(fwdSensors.solar1.lightLevel()))
    if (fwdSensors.solar1.lightLevel() <= 70) {
        // @highlight
        basic.showString("CLAIRE")
    }
})
```

## Modifier : étape 8

Clique sur le **+** au bas du bloc **si** pour ajouter un **sinon**. Mets un autre bloc ``||basic:afficher texte||`` dedans qui dit **TROUBLE**.

```blocks
input.onButtonPressed(Button.A, function () {
    basic.showNumber(Math.round(fwdSensors.solar1.lightLevel()))
    if (fwdSensors.solar1.lightLevel() <= 70) {
        basic.showString("CLAIRE")
    } else {
        // @highlight
        basic.showString("TROUBLE")
    }
})
```

## Modifier : étape 9

Ajoutons une alarme pour l'eau trouble. Ouvre ``||music:Musique||``. Mets un bloc ``||music:jouer tonalité||`` sous **TROUBLE**.

Teste les deux échantillons. Est-ce que le turbidimètre affiche CLAIRE pour l'eau du robinet et TROUBLE pour l'échantillon trouble?

```blocks
input.onButtonPressed(Button.A, function () {
    basic.showNumber(Math.round(fwdSensors.solar1.lightLevel()))
    if (fwdSensors.solar1.lightLevel() <= 70) {
        basic.showString("CLAIRE")
    } else {
        basic.showString("TROUBLE")
        // @highlight
        music.play(music.tonePlayable(262, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
    }
})
```

## Point de contrôle : Excellent travail! @showdialog

Ton turbidimètre classe maintenant l'eau et fait sonner une alarme!

**Réfléchis :** Si tu trouvais une mesure de turbidité élevée dans une rivière près de chez toi, quelle pourrait en être la cause?

Tu peux arrêter ici. Ou clique sur **Suivant** pour passer à la **Partie 3 : Créer**.

## Partie 3 : Créer @showdialog

C'est maintenant à ton tour d'inventer!

**Défi :** Comment ton turbidimètre pourrait-il être plus utile pour une ou un scientifique, ou pour une personne qui travaille dans une usine de traitement de l'eau? Ajoute ta propre idée au code.

Il n'y a pas d'étapes cette fois. Teste tes idées, change-les et teste de nouveau. Clique sur l'ampoule si tu as besoin d'idées.

## Créer

Ajoute ta propre idée à ton turbidimètre. Télécharge-la et teste-la.

~hint Besoin d'idées?
- **Alarme personnalisée :** utilise des blocs ``||music:Musique||`` et ``||loops:Boucles||`` pour créer une mélodie d'alarme facile à remarquer.
- **Trois niveaux :** ajoute un **sinon si** pour un niveau intermédiaire, comme **MOYENNE**, entre CLAIRE et TROUBLE.
- **Code de couleurs :** change la couleur de l'anneau de DEL pour chaque niveau, comme vert pour claire et rouge pour trouble. (N'oublie pas que l'anneau de DEL est aussi ta source de lumière!)
- **Teste d'autres échantillons :** essaie de l'eau boueuse, du jus ou du lait dilué dans l'eau. Classe-les du plus clair au plus trouble.
hint~

## Réflexion @showdialog

Pense à ton projet :

- Quel est le lien entre la quantité de lumière dispersée et la turbidité?
- Dans quelles situations de la vie réelle est-il important de mesurer la turbidité?
- Qu'est-ce que tu aimerais apprendre de plus?

## Terminé! @showdialog

Excellent travail! Clique sur `|Terminé|` pour terminer le tutoriel.

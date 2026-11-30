# SmeggTuner: Guide d’utilisation

SmeggTuner 1.4.9

[Guide d’utilisation (smeggtuner.com)](https://smeggtuner.com/fr/docs/)

1. [Première utilisation](#première-utilisation)
2. [L'écran de réglage](#lécran-de-réglage)
3. [Chaque bouton de la barre d'outils](#chaque-bouton-de-la-barre-doutils)
4. [Paramètres](#paramètres)
5. [Générateur de signal](#générateur-de-signal)
6. [Enregistrements WAV](#enregistrements-wav)
7. [Étalonnage de la carte son](#étalonnage-de-la-carte-son)
8. [Clavier et petites fenêtres](#clavier-et-petites-fenêtres)
9. [Si rien n'apparaît](#si-rien-napparaît)

Passez la souris sur un bouton et attendez un moment pour voir ce qu'il fait. Aucun clic nécessaire. Cliquez sur une image pour l'agrandir. Un bouton coloré est sélectionné ; un bouton pâle n'est pas disponible dans le mode actuel.

Ce guide et ses images sont disponibles hors ligne via **Aide** ou À propos → Comment utiliser SmeggTuner. À propos → La politique de confidentialité explique comment l'application gère vos données, également sans connexion Internet.

Sur Android, autorisez l’accès au microphone lorsque vous y êtes invité. Vous pouvez toujours analyser un fichier WAV si vous refusez. La capture audio s'arrête lorsque vous quittez l'application. Sur un téléphone, le tuner affiche un tracé à la fois : les onglets au-dessus basculent entre Entrée, Notes et Spectre. Le volume de sortie se trouve là dans **Paramètres**, et **Aide** et **À propos** sont des pièces à part entière à côté de **Accorder** et **Paramètres**. Les paramètres réservés au bureau, tels que la barre d'état système, ne s'appliquent pas sur Android.

## Première utilisation

1. [Téléchargez et installez](https://smeggtuner.com/fr/#downloads) → ouvrez **SmeggTuner** à partir du menu de vos applications.
2. Branchez votre microphone → ouvrez le menu du microphone → choisissez-le.
3. Pour un premier essai, choisissez un registre à anche unique sur l'accordéon. Laissez **Auto**, **Note seule** et **Anches** 1 sélectionnés.
4. Cliquez sur le triangle vert **Démarrer la mesure au micro**. Si demandé : **Étalonner maintenant** → attendez environ une minute → **Retour** → **Démarrer la mesure au micro** à nouveau.
5. Restez silencieux pendant les premières secondes → jouez une note régulièrement → lisez le numéro sous **Anche 1**. Une lecture négative signifie que le billet est plat. Une lecture positive signifie que la note est nette. Zéro signifie que la note est juste.
6. Cliquez sur le carré **Arrêter** lorsque vous avez terminé.

Les anches du trémolo sont délibérément décalées. Il n’est pas nécessaire qu’ils lisent tous zéro.

## L'écran de réglage

Dans cet exemple, les trois anches d'accordéon sont sélectionnées, de sorte que chaque carte de résultat est visible.

[![Toutes les cartes sur l'écran de réglage, marquées de A à G](../../assets/screenshots/usage-fr.png)](../../assets/screenshots/usage-fr.png)

| Carte | Ce qu'il montre ou fait |
|---|---|
| A - Entrée | Le son atteignant le microphone. Son en-tête affiche le niveau d'entrée pendant l'exécution. **Signal trop fort** signifie que le son surcharge l'entrée ; éloignez-vous ou diminuez le niveau d’entrée. |
| B - Notes | La plage de notes. Cliquez sur une note pour la choisir manuellement. Maintenir la souris enfoncée joue également cette note à moins que la sortie ne soit coupée ; glisser se déplace entre les notes. **Auto** revient à la détection automatique. En mode Accords, cliquer joue une note mais ne la fixe pas. |
| C - Spectre | Les fréquences du son. Les pics vous aident à voir les anches et leurs harmoniques. Il s'agit d'un affichage, pas d'un bouton. |
| D - Note et A4 | Le nom de la note, la fréquence en Hz et l'état. **Stable** apparaît lorsque le tuner a une lecture stable. Cliquez sur le numéro **A4**, saisissez le pas de référence et appuyez sur **Enter**. La plage est de 430 à 450 Hz ; **Esc** annule la modification. Laissez-le à 440, sauf si vous avez besoin d'une autre référence. |
| E - Échelle d'écart | Indique la distance entre le son et la hauteur sélectionnée : la gauche est plus basse, la droite est plus haute, le centre est zéro. |
| F - Anche 1 / Anche 2 / Anche 3 | Chaque carte montre la déviation de ce roseau. Un résultat vide ou **non détectée** n’est pas nul. Les octaves et les accords changent les sons représentés par ces cartes. |
| F - Battement 1 à 2 | La vitesse de battement entre la première et la deuxième anches. |
| F - Battement 2 à 3 | La vitesse de battement entre la deuxième et la troisième anche. |
| G - Barre inférieure | Nom de l'application, version, messages, **Aide** et **À propos**. Un message d'erreur explique ici une action qui a échoué. |

Sur une petite fenêtre, Entrée/Notes/Spectre deviennent des onglets. Le bouton des commandes de réglage ouvre les commandes supplémentaires de la barre d'outils. Les boutons gauche/droite à côté des cartes de résultats affichent les autres résultats lorsqu'ils ne correspondent pas tous.

## Chaque bouton de la barre d'outils

[![Barre d'outils agrandie avec chaque contrôle numéroté de 1 à 22](../../assets/screenshots/usage-toolbar-fr.png)](../../assets/screenshots/usage-toolbar-fr.png)

| Non. | Bouton ou commande | Que faire |
|---|---|---|
| 1 | Démarrer la mesure au micro / Arrêter | Triangle vert : écoutez le micro. Carré : arrêtez d’écouter. Pour un fichier WAV, utilisez son propre bouton Lecture. |
| 2 | Menu micro/fichier | Choisissez **Microphone par défaut du système**, un microphone nommé ou **Analyser un enregistrement…** pour ouvrir un fichier WAV. **Actualiser la liste des périphériques** recherche un microphone nouvellement connecté. Arrêtez-vous d'abord pour modifier l'entrée. |
| 3 | Horloge / calibrage | Ouvrez l'étalonnage de la carte son. Ce rappel apparaît lorsque l'étalonnage est manquant, peu fiable ou en cours d'exécution. Vous pouvez également ouvrir l'étalonnage à partir des paramètres. |
| 4 | Auto | Laissez l'application choisir la note que vous jouez. |
| 5 | Flèche gauche | Avec une note épinglée, choisissez la note inférieure suivante. |
| 6 | Nom de la note | Cliquez pour épingler la note actuelle. Cliquez à nouveau ou utilisez **Auto** pour le libérer. |
| 7 | Flèche droite | Avec une note épinglée, choisissez la note immédiatement supérieure. |
| 8 | Note seule | Mesurez une note avec jusqu'à trois anches qui sonnent ensemble. |
| 9 | Octaves | Mesurez une note avec ses octaves supérieures. |
| 10 | Accords | Mesurez un accord de trois notes. Les boutons d’épinglage de notes et de sélection de roseaux sont désactivés ici. |
| 11 | Roseaux 1 | Incluez le premier roseau. En octaves, c'est la note de base et elle reste active. |
| 12 | Roseaux 2 | Incluez le deuxième roseau. Dans Octaves, incluez la note une octave plus haut. |
| 13 | Roseaux 3 | Incluez le troisième roseau. Dans Octaves, incluez la note deux octaves plus haut. Au moins une anche doit rester sélectionnée en Single note. |
| 14 | Haut-parleur | Coupez ou réactivez le son de l'application : tonalités de référence et lecture WAV. Cela ne coupe pas le microphone. |
| 15 | Curseur de volume | Modifiez le volume du son émis par l'application. Passez la souris pour voir le pourcentage. Réactivez d'abord le son si le curseur est désactivé. |
| 16 | Symbole de vague | Ouvrez ou fermez le générateur de signal décrit ci-dessous. |
| 17 | Flocon de neige | Maintenez chaque lecture stable jusqu'à la fin de la note. Cliquez à nouveau pour désactiver cette option. |
| 18 | Oreille | Apprenez à nouveau le bruit de fond de la pièce. Restez silencieux pendant environ quatre secondes. Disponible pendant que le microphone est en marche et qu'il n'est pas encore en apprentissage. |
| 19 | Accorder | Revenez à l’écran de réglage. |
| 20 | Paramètres | Ouvrez les paramètres décrits ci-dessous. |
| 21 | Aide | Affichez les instructions intégrées et les raccourcis clavier. Fermez avec **X**. |
| 22 | À propos | Afficher la version, le guide d'utilisation hors ligne, la politique de confidentialité et la licence. Utilisez le lien e-mail pour contacter le support technique, ou Ko-fi pour faire un don. Fermez avec **X**. |

## Paramètres

Les modifications sont enregistrées automatiquement. Cliquez sur **Accorder** pour revenir.

[![Les quatre groupes de réglages élargis : microphone, détection, lectures et apparence](../../assets/screenshots/usage-settings-fr.png)](../../assets/screenshots/usage-settings-fr.png)

| Groupe | Contrôle | Signification |
|---|---|---|
| A - Microphone | Périphérique d'entrée + flèche d'actualisation | Choisissez le microphone ; actualisez la liste après en avoir branché une. Arrêtez le réglage avant de la modifier. |
| A | Bourdonnement secteur : Aucun / 50 Hz / 60 Hz | Quittez **Aucun** à moins que vous n'entendiez un bourdonnement secteur. Choisissez la fréquence appropriée pour la filtrer. Arrêtez le réglage avant de modifier cela. |
| A | Calibrage de la carte son : Ouvert | Afficher l’écran d’étalonnage sans démarrer une mesure. |
| A | Étalonner / Annuler | Démarrez l’étalonnage ou annulez celui en cours. Le texte à proximité indique son statut. |
| A | Volume d'entrée automatique | Laissez l'application ajuster le niveau du microphone pendant la mesure, si l'appareil le prend en charge. |
| B - Détection | Rapide / Équilibrée / Stable | **Rapide** suit les changements rapidement mais peut choisir la mauvaise note. **Équilibrée** est un paramètre intermédiaire. **Stable** change les notes plus lentement. |
| B | Transposition : moins / plus | Définissez le nombre de demi-tons que l'instrument sonne au-dessus de ses noms de notes, de 0 à 11. Utilisé en mode Note unique. Laissez 0 pour un instrument non transposé. |
| B | Mesure continue en sélection manuelle | Afficher les mises à jour avant que la note choisie manuellement ne soit verrouillée. |
| B | Verrouiller la fréquence du la4 | Empêchez les modifications du champ A4 sur l’écran de réglage. |
| C - Mesures | Tolérances : Reed / Beat | Tapez le degré d'écart que vous acceptez. Des nombres plus petits signifient un jugement plus strict. Ces paramètres ne modifient pas le son. |
| C | Unité d'écart : unités/centimes | Choisissez la manière dont la déviation Reed est affichée. Une unité représente 0,06 % de la fréquence de la note ; un cent équivaut à un centième de demi-ton. |
| C | Unité des battements | Choisissez **Hz** pour lire la fréquence de battement en hertz. L'autre bouton affiche l'unité sélectionnée pour la déviation Reed. |
| C | Noms des notes | Choisissez les noms internationaux B, allemand **H**, Do Re Mi ou polonais C Cis D... H. |
| D - Apparence | Thème : Système/Lumière/Obscurité | Suivez le thème du bureau ou choisissez un écran clair ou sombre. |
| D | Accent : Bureau / Personnalisé | Suivez la couleur du bureau ou choisissez la vôtre. Sous **Personnalisée**, cliquez sur le carré de couleur pour ouvrir le sélecteur. Choisissez une couleur → **Accepter**. **Annuler** ou **X** rejette le choix. |
| D | Sélecteur de couleurs | Cliquez sur un carré prédéfini, saisissez un code couleur dans #rrggbb ou faites glisser **Teinte** (couleur), **Saturation** (intensité de la couleur) et **Valeur** (luminosité). Le carré d'aperçu montre votre choix. **Accepter** l'applique ; Annuler / X le supprime. |
| D | Langue | Choisissez la langue d'affichage dans la liste. |
| D | Réduire dans la zone de notification à la fermeture | La fermeture de la fenêtre laisse l'application s'exécuter à côté de l'horloge du bureau. Cliquez sur son icône dans la barre d'état pour le masquer/afficher ; le menu de la barre d'état contient **Afficher** et **Quitter**. |

## Générateur de signal

Cliquez sur le bouton 16 de la barre d'outils pour l'ouvrir. Il joue un son de référence pour comparaison à l'oreille. Cliquez à nouveau sur 16 pour revenir aux lectures.

[![Générateur de signaux avec ses six groupes de commandes marqués](../../assets/screenshots/usage-signal-fr.png)](../../assets/screenshots/usage-signal-fr.png)

| Non. | Contrôle | Ce que ça fait |
|---|---|---|
| 1 | Flèches gauche/droite et note | Choisissez une note inférieure ou supérieure. La note et les fréquences en dessous montrent ce qui sera joué. L'en-tête montre la référence A4. |
| 2 | Moins / nombre / plus | Définissez le décalage de chaque tonalité en cents. Le moins le diminue d'un centime ; plus il l'élève. Vous pouvez également saisir le numéro et appuyer sur Entrée. Plage : -100 à +100. **Esc** annule la saisie. |
| 3 | X à côté d'un ton | Supprimez ce ton. La dernière tonalité ne peut pas être supprimée. |
| 4 | Ajouter un son | Ajoutez un autre son, jusqu'à quatre ensemble. Chacun obtient son propre décalage. |
| 5 | Sinusoïde / Son d’anche | **Sinusoïde** joue un ton pur. **Son d’anche** ajoute des harmoniques pour imiter une anche. |
| 6 | Lire / Arrêter | Démarrez ou arrêtez le son de référence. Si aucune note n'est choisie, Play attend la première note détectée. Pendant que la tonalité retentit, la mesure du microphone s'arrête. |

Le haut-parleur supérieur et le curseur de volume contrôlent également ce son. La carte **Entrée** reste au dessus du générateur.

## Enregistrements WAV

Menu Microphone 2 → **Analyser un enregistrement…** → sélectionnez un fichier WAV → **Ouvrir**. **Annuler** laisse l’entrée actuelle inchangée. La fiche remplace **Entrée**.

[![Boutons de lecture WAV et forme d'onde avec commandes numérotées](../../assets/screenshots/usage-file-fr.png)](../../assets/screenshots/usage-file-fr.png)

| Non. | Contrôle | Ce que ça fait |
|---|---|---|
| 1 | Lire / Pause | Jouer et mesurer l'enregistrement ; faire une pause à la position actuelle. |
| 2 | Arrêter | Arrêtez-vous et revenez au début de la partie sélectionnée. |
| 3 | Passer pour commencer | Aller au début de la partie sélectionnée. |
| 4 | Passer à la fin | Sautez jusqu'au bout. |
| 5 | Boucle | Répétez la partie sélectionnée, ou tout le fichier si rien n'est sélectionné. |
| 6 | Loupe moins | Effectuez un zoom arrière pour voir davantage de l'enregistrement. |
| 7 | Loupe plus | Zoomez pour voir une partie plus petite en détail. |
| 8 | Développer les flèches | Afficher l'intégralité de l'enregistrement. |
| 9 | Effacer la sélection | Sélectionnez à nouveau l’intégralité de l’enregistrement. |
| A | Forme d'onde et ligne temporelle | Cliquez pour déplacer la position de lecture. Faites glisser sur la forme d’onde pour sélectionner une partie. Faites glisser la tête de lecture ou la ligne temporelle pour vous déplacer dans le son. La molette de la souris effectue un zoom ; Maj + molette déplace la vue latéralement. |
| B | Bande de présentation inférieure | Cliquez ou faites glisser pour déplacer la fenêtre visible dans l'enregistrement. |
| - | Nom du fichier et compteur de temps | L'en-tête indique le nom du fichier, la position actuelle et la durée totale. |

Utilisez le haut-parleur supérieur et le curseur de volume pour lire le son. Dans une petite fenêtre, les contrôles supplémentaires du fichier se trouvent sous son bouton de contrôle de réglage. Pour revenir au réglage en direct : arrêtez la lecture → menu microphone → choisissez votre microphone → **Démarrer la mesure au micro**.

## Étalonnage de la carte son

Ouvrez le bouton horloge 3, ou Paramètres → Calibrage de la carte son → Ouvrir. Il corrige le timing de la carte son, séparément pour chaque microphone. Aucune note ne doit être jouée.

[![Étapes d'étalonnage, statut, mesures et boutons d'action](../../assets/screenshots/usage-calibration-fr.png)](../../assets/screenshots/usage-calibration-fr.png)

| Non. | Zone ou contrôle | Ce que cela signifie |
|---|---|---|
| 1 | Échauffement → Mesure → Terminé | L'étape actuelle. Un indicateur de progression apparaît pendant la mesure. |
| 2 | Statut et résultat | Indique si l'étalonnage est manquant, en cours d'exécution, réussi ou peu fiable. Suivez le message s'il vous demande de réessayer. |
| 3 | Chiffres et graphique de l'horloge | Décalage d'horloge : erreur de synchronisation mesurée. Stabilité : dans quelle mesure elle varie. Taux d'échantillonnage : échantillons audio par seconde. Écoulé : temps passé. Dropouts : blocs audio manquants. Ce sont des lectures, pas des paramètres. |
| 4 | Retour / Annuler | Revenir à l'écran précédent ; pendant la mesure, ce bouton annule l'étalonnage. |
| 5 | Étalonner / Étalonner à nouveau | Commencez une mesure ou répétez-la. Attendez la fin, généralement environ une minute. |

Au premier démarrage, **Étalonner maintenant** s'ouvre et démarre ce processus. **Continuer sans correction** commence le réglage sans cette correction. Après l'étalonnage, revenez à Tune et appuyez sur Start.

## Clavier et petites fenêtres

| Où | Clés | Action |
|---|---|---|
| Écrans principaux | 1 / 2 | Réglage / Paramètres. Ces touches ne sélectionnent pas le nombre d'anches. |
| Accordeur | A | Basculez la sélection automatique/manuelle des notes. |
| Note épinglée | Gauche/Droite, ou virgule/point final | Note précédente/suivante. |
| Accordeur | **H** ; **Space** avec entrée microphone | Basculer en attente. |
| Générateur de signal | **Space** ; Gauche/Droite ; Bas / Haut | Jouer/arrêter ; changer un demi-ton ; changer d'une octave. |
| Fichier WAV | **Space**, **Home** / **End**, **L**, **M** | Lecture/pause, début/fin sélectionné, boucle, muet. |
| Fichier WAV | + / -, **F**, **S** | Zoom avant/arrière, ajuster le fichier entier, ajuster la partie sélectionnée. |

Les raccourcis ne prennent pas le relais lorsque vous tapez dans un champ ou utilisez une boîte de dialogue ouverte. Dans une petite fenêtre, utilisez les onglets Saisie / Notes / Spectre, le menu des contrôles supplémentaires de la barre d'outils et les flèches à côté des cartes de résultats.

## Si rien n'apparaît

Arrêter → vérifier le microphone → Démarrer. Restez silencieux pendant que l'application apprend le bruit de la pièce, puis maintenez une note de manière constante. **Trop faible** signifie qu'il n'entend pas suffisamment de son. **Signal peu fiable** signifie que l'entrée n'est pas fiable. Un contrôle gris devient souvent disponible après un arrêt, un changement de mode ou la sélection d'une note ; survolez-le pour la raison.

Si une fenêtre de rapport d'erreur s'ouvre, le message et les détails décrivent l'échec. Ses boutons disponibles sont :

| Bouton | Action |
|---|---|
| Copier le rapport / Enregistrer le rapport | Copiez le rapport ou enregistrez-le dans un fichier. |
| Rapport par e-mail / Afficher le fichier journal | Ouvrez votre application de messagerie avec le rapport ou ouvrez le fichier journal. |
| Attendre/Fermer et signaler | Donnez plus de temps à une application qui ne répond pas, ou fermez-la et préparez son rapport. |
| Fermer / Relancer | Fermez la fenêtre du rapport ou essayez de redémarrer l'application. |

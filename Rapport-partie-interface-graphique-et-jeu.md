0)Définitions.

Activité:
Élément de base lors du développement d'application Android, cela représente un écran sur lequel on peut afficher divers éléments graphiques.

Layouts:
Eléments essentiels lors de la programmation d'application Android, ils servent à structurer les éléments graphiques présents dans une activité. Il en existe différentes sortes, le choix est fait en fonction du besoin.

RelativeLayout:
Il s'agit d'un layout dont les éléments se comportent en fonction des autres éléments présents dans le layout,
utile quand l'application doit supporter plusieurs tailles d'écran.

Toast:
Élément visuel servant à afficher un message temporairement, et indépendamment des éléments graphiques présents dans l'activité courante.

Thread:
Outil de développement permettant de faire tourner une tache en arrière plan, en plus de la tache principalle.

Texture:
Image rassemblant plusieurs éléments d'affichage d'image. Utilisé afin de limiter l'utilisation de ressources

Fichier xml:
Fichier servant a structurer des données a l'aide d'un langage a balise(xml).

IDE:
Environnement de développement intégré. Comporte tous mes outils nécessaires au développement logiciel.

1)Moteur de jeu.

Pour rappel il s'agit du jeu "la dame de pique".
Le moteur a été codé de manière à pouvoir être intégré à d'autres modules.
Il inclut le fonctionnement du jeu(les règles), le comportement que peuvent avoir les joueurs et peut renvoyer les données concernant le déroulement global des parties jouées.
Pour qu'une partie puisse être joué, il faut instancier un plateau les 4 joueurs(plusieurs classes dérivées), leurs attribuer leur main de 13 cartes ainsi que la partie.
Afin d'accéder au contenu des classes désirées des interfaces ont été créés.
Une classe a été spécialement conçue pour renvoyer un compte rendu en fin de partie.

2)Interface graphique Android.

Plusieurs activités ont été créées afin de représenter les menus et le tapis de jeu.
Le menu principal comporte 3 boutons permettant respectivement de lancer une partie, d'aller dans les options et de quitter l'application.
Le menu des options permet de d'activer/désactiver le son.
/*
A compléter quand le menu sera étoffer
*/

Lorsque qu'une partie est lancée, l'application initialise tous les éléments nécessaires au déroulement d'une partie, dans un premier temps les layouts* qui vont servir à stocker tous les éléments graphiques(servant à l’interaction utilisateur ou non), suivie de la représentation graphique des cartes en provenance du moteur de jeu(main du joueur et tapis de jeu).
Les interfaces graphiques ont été éditées a l'aide de fichier xml* qui permettent de structurer les activités Android.
Les éléments présents dans ces fichiers sont récupérés dans le code à l'aide de l'API Android.

Tous les éléments graphiques(Android) ont été insérés dans un RelativeLayout* afin de pouvoir adapter l'application à différentes tailles d'écran(élément présent dans le cahier des charges).
Les ressources graphique sont stockées dans le dossier "res" du répertoire du projet android. Chaque image est affiché directement, l'application n'utilise pas de texture*, la encore afin de pouvoir adapter les images aux différentes tailles d'écrans.

Une fois le contexte initialisé un thread* est déclenché afin de faire tourner le moteur de jeu.
Une classe joueur a été spécialement créée pour interagir avec l'interface Android.
Lorsque que l'utilisateur doit être nominé cette classe envoie un signal à l'interface, qui va attendre la réception des évènements utilisateurs nécessaires afin de pouvoir continuer la partie.

Pour jouer l'utilisateur doit sélectionner la ou les cartes(phase d'échange) à jouer et appuyer sur le bouton valider.
Les cartes peuvent bien sur être désélectionner. Une carte sélectionnée est mise en transparent.

/*
La pause est a implémenté
*/

/*
Implémenter un menu permettant de voir les stats d'une partie
Fusion avec la pause?
*/

Des Toasts ont été utilisés pour les retours utilisateurs, cela permet d'informer l'utilisateur des actions à effectuer ou de communiquer simplement des informations au joueur du déroulement de la partie.
Android bloque l'utilisation de nombreuses fonctionnalités sur les thread auxiliaires, c'est pourquoi il a fallu créé une fonction spécifique au sein de la classe thread pour pouvoir afficher les toasts sur l'activité du tapis de jeu.

Lorsque le joueur doit choisir les cartes à jouer, l'interface va griser les cartes non-jouables afin de faciliter le choix. Les cartes non jouables étant désactivées(pas d'interactions possibles).

A la fin de chaque tour l'application afficher les 4 cartes jouées et va demander à l'utilisateur d'appuyer sur la bouton valider afin de continuer le jeu. Cela pour que le joueur puisse regarder les cartes qui ont été jouées durant le tour.
A la fin de la partie un compte rendu est affiché au joueur.

Le développement de l'application s'est fait à l'aide de l'IDE* Android studio


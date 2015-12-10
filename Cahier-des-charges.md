CAHIER DES CHARGES



Auteurs :
Charbonneau Cyril
Lonjon David
Poujade Anthony
Baudson Guillaume














Jeu de cartes sous Android.

0)Sommaire.

(Cour Gestion projet)
I)Cadrage.
	1)Déterminer objectifs.
	2)Définir le périmètre
	3)Analyser les parties prenantes.
	4)Organiser l'élaboration du CdC.
II)Recueil.
	1)Rassembler la doc existante.
	2)Exprimer les besoins.
III)Analyse.
	1) Analyser l'existant.
	2)Structurer et organiser les exigences.
	3)Evaluer la faisabilité et les couts.

I) Introduction.

1.1) Présentation Globale.

Le projet "Jeu de cartes pour Android" a été initié en septembre 2015, il se poursuivra jusqu'à juin 2016. Il est dans le cadre de la formation du Master 1 ILSEN (Ingénierie du Logiciel pour la SociétÉ Numérique) au CERI (Centre d'Enseignements et de Recherches en Informatique) université d'Avignon.




1.2) Objectifs.

L'objectif de ce projet est de réaliser un jeu de cartes (choisi par le groupe d'étudiants), pour la plateforme Android. Le jeu devra comporter une Intelligence Artificielle par apprentissage. Concernant les aspects techniques le logiciel devra pouvoir s'adapter à n'importe quelle taille d'écran. Le moteur du jeu sera réalisé par les étudiants.

Le jeu choisis par le groupe d'étudiant est "la dame de pique".

Le logiciel sera codé avec l'IDE* SDK d'android et en java le langage principal d'android.
Le module NDK* permettra de coder certaines parties du logiciel en c++ afin d'obtenir de meilleures performances pour les parties qui en auront besoin.
La partie graphique se fera à l'aide de fichier xml et d'images matricielle(jpeg, png), le format d'image se choisira en fonction du besoin de transparence.
Les fichiers xml seront compilés dans le code donc il ne sera pas possible de les générer dynamiquement en fonction de la taille décran de l'appareil hôte.
La solution consistera à prédéfinir les tailles d'écran les plus utilisés via les fichiers xml et éventuellement par des mêmes images de taille différentes.

Pour la partie algorithmique des bibliothèques java seront utilisées pour aider à appliquer l'IA par apprentissage.
Pour parvenir à réaliser ce type d'apprentissage il est nécessaire de définir des états, afin d'aider l'IA à identifier des situations similaires passées, et ainsi jouer de la meilleure façon possible.
L'IA commencera par jouer mal et progressera au fil du temps.
Ces expériences seront stockés via une structure de données, l'IA viendra identifier les similitude d'un état existants, si ce dernier existe. Dans le cas contraire il ajoutera la situation dans la structure de données et y inserera toutes les connaissances qu'elle possedera à ce moment là. 

1.3)Bibliographie.

Le site openclassrooms fournis une base de documentation pour le fonctionnement et le  developpement sous android.




II) Contraintes.

2.1) Coûts.

Le logiciel sera développé avec des outils gratuits.

2.2) Délais.

Le projet devra être rendu à la fin de l'année universitaire 2015/2016.

2.3) Autres.

La plateforme SDK sera utilisé pour le développement, le moteur du jeu sera développé en c++ à l'aide du module prévu à cet effet.
Le logiciel devra être supporté par un smartphone android.

III) Déroulement du projet

3.1 ) Planification

Premier semestre: Réalisation du cahier des charges.
Expérimentation et choix des outils de developpement android en fonction des objectifs.
Etude des algorithme à utiliser pour satisfaire les objectifs.
Livraison de la documentation (voir ci-dessous).
Deuxième semestre: Implémentation et test du logiciel.

3.1.1) Installation des outils pour le developpement




3.1.3) Documentation spécifications fonctionnelles



3.1.2) Documentation UML


3.1.4) Développement du logiciel réel.

3.1.5) Mise en place de la procédure d'installation du logiciel.
 
3.1.6) Etablissement des procédures de test.



3.1.8) Génération de la documentation


IV) Fonction du logiciel .

V) Glossaire.

IDE(Integrated development environment): Ensemble d'outils permettant le developpement d'un logiciel. 

NDK(Native Development Kit): Module android permettant d'inclure du code c++ pour le développement d'une application.

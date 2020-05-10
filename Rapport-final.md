# Projet d’électronique digitale et analyse des signaux : Rapport final
## Objectifs du projet 
Dans le cadre du cours d’électronique digitale et analyse de signaux, la bonne connaissance des PIC’s devient presque incontournable dû à la grande utilisation de celles-ci. En effet, ces PIC’s deviennent des composant universels au sein des différents systèmes électroniques. Le but de ce projet est donc de créer un télémètre à ultrasons dont le résultat sera envoyé au PIC. Pour un affichage efficace, une application Java sera liée à ce projet afin de gérer le seuil limite de distance tolérée, ainsi que d’avoir un autre rendu de la distance reçue.  

## Répartition du travail au sein du groupe

Lors des premiers jours d’avancement du projet, nous nous sommes tous penchés sur la compréhension des différents logiciels et des différentes applications utilisées lors de l’élaboration de ce projet, principalement Proteus et Eagle. Cette découverte n’a pas été de tout repos, car ces logiciels ne sont pas faciles à utiliser (ou du moins lorsque l’on débute dessus) pour des étudiants comme nous n’ayant jamais utilisé de programmes électroniques comme ceux-ci. Après quelques temps, les premiers résultats fonctionnels apparaissent, chaque membre du groupe apportant sa propre pierre dans la construction de l’édifice.
     Tandis que Matthieu et Lucas se sont plus penchés sur Eagle, Nathan et Gauthier se sont plus penchés sur Proteus et le programme en C, chacun ayant rempli sa partie pour l’échéance convenue. 
     C’est seulement 1 mois plus tard que nous nous sommes relancés dans le projet. La route était encore longue. Le programme en C comportait encore quelques erreures et nous devions encore nous lancer dans le code Java, pour l’interface graphique, et la connexion entre cette interface et la simulation. Lucas et Matthieu se sont donc intéressés au code Java, tandis que Gauthier a apporté les modifications nécessaires au code C. Une fois les deux parties terminées, nous avons travaillés à 4 sur la liaison entre l’interface graphique et proteus ainsi que sur le rapport. 

Résumé par partie : [Répartition des tâches.xlsx](https://github.com/PastoriLucas/Projet_Elec_grp4/files/4606784/Gestion.Projet.Electronique.xlsx)


## Schéma électronique finalisé et définitif de la carte

![Board](https://cdn.discordapp.com/attachments/555871606145155092/709115468287311953/board.png)
![schema](https://cdn.discordapp.com/attachments/555871606145155092/709115533391298560/schema_eagle.png)

## Les codes : 
### Code C : 
https://github.com/PastoriLucas/Projet_Elec_grp4/tree/master/C
### Code Java : 
https://github.com/PastoriLucas/Projet_Elec_grp4/tree/master/Java/src/Final
## Tests : 

[Tests.pdf](https://github.com/PastoriLucas/Projet_Elec_grp4/files/4606774/RapportFinal_11-05-2020.pdf)

## Conformité :
Les conditions un peu particulières de la fin de cette année académique ont rendu la réalisation de la partie physique de ce projet impossible. Nous nous sommes donc concentrés sur la simulation avec proteus et l’interface java. Notre projet ne suit donc pas totalement le cahier des charges, car celui-ci n’a pas été modifié malgré les changements dues aux conditions.
## Planning
La première partie a été achevée dans les temps pour la remise du rapport intermédiaire. Nous n’avions cependant pas encore entamés la programmation de l’interface Java et le code pour la simulation n’était pas encore complet. 
## Problèmes rencontrés et solutions
Lors de l’affichage des valeurs envoyées par proteus vers le 
NATHAN A TROUVÉ LE EQUALS




## Améliorations
Il y a beaucoup d’améliorations possibles avec l’interface Java. Nous avons simplement fait une interface fonctionnelle sans se soucier de l’aspect visuel. Elle reste simple d’utilisation et correctement structurée. Du point de vue fonctionnel, nous pourrions ajouter un système de limite maximale et minimale pour pouvoir vérifier si la distance est dans une tranche de valeurs. Une autre amélioration possible est d’afficher les valeurs sur plus de segments ou encore utiliser un écran pour afficher celles-ci. De plus, nous pourrions implémenter un système de sonnerie ou du moins une alerte sonore lorsque la distance dépasse le seuil maximal.
## Conclusion
Nous attendions beaucoup la partie pratique avec la carte. Pour nous, elle aurait été la partie la plus ‘ludique’ et chouette à faire. Néanmoins, à cause des conditions exceptionnelles, cette partie du projet a été abandonnée, ce qui a découragé une partie du groupe. Malgré cela, le projet a été très instructif, nous a permis d’approfondir nos connaissances en programmation mais aussi à travailler avec des datasheets et de découvrir de nouveaux programmes. Ce projet nous a également ouvert les yeux sur un nouveau domaine d’application de l’informatique auquel nous n’avions jamais eu affaire. En tant qu’étudiants, c’est toujours un point positif de découvrir de nouveaux horizons dans notre domaine de prédilection.

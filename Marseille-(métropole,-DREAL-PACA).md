Dans le cadre d'un premier marché piloté par la DREAL PACA en 2013, un serveur OTPA a été mis en oeuvre avec les données de voirie et d'offre de transport collectif (TC) du périmètre métropolitain sur une plate-forme publique. La prestation a été confiée au groupement Conveyal / Mecatran / Modulaweb.
Une mise à jour a été effectuée début 2015, qui a permis de compléter les données et de développer les possibilités de scriptings pour le calcul d'indicateurs d'accessibilité.
Le projet est documenté ici : 
[[http://mim.cete-aix.fr/spip.php?article360]]

La mise en place du prototype a été rendue possible dans un délai rapide (un mois pour la mise en ligne, deux mois pour les améliorations) à la fois grâce à la disponibilité de données open data normalisées publiées par le Syndicat Mixte des Transports, et par la maturité acquise depuis 2 ou 3 ans par le logiciel libre OTP.
Le prototype se présente sous la forme d’une carte web avec un menu d’options permettant de lancer un calcul et l’affichage de surfaces isochrones :
- Départ à (par défaut) / Arriver à: indique l'heure et le jour pour le calcul depuis le point Origine (ou vers ce point);
- Mode: choix des modes de transport (pour Voiture - les données ne tiennent pas compte de la congestion, dans la version actuelle)
- Durée max.: extension maximale des surfaces isochrones calculées (par défaut 1H);
- Pour les modes TC, les paramètres supplémentaires Marche max. / Vitesse permettent de définir la distance maximale de marche au total, et la vitesse de marche;
- Pour les modes TC également, il est possible de choisir d'autres «Données à afficher» que le temps de parcours: nombre d'embarquements TC, distance de marche.
On peut aussi afficher les contours isochrones à partir du point d'origine, pour des durées en minutes séparées par un point-virgule (par défaut 30;60).

Il est en outre possible de télécharger :
- l'image des surfaces isochrones au format PNG, qui peut être ensuite utilisée avec des logiciels de bureautique ;
- le fichier vecteur GEOJSON correspondant (similaire au contenu d’un fichier Shapefile, importable dans tout SIG).

Enfin, à titre de test, un premier calcul d’exemples d'indicateurs d'accessibilité illustre les possibilités d'OTP Analyst, à partir de 2 fichiers fournis par l'Agence d'Urbanisme (AGAM) localisant les collèges et les lycées sur le territoire métropolitain: nombre de collèges, nombre de places en collège, nombre de lycées, à moins de: 30 et 60 minutes, 0 et 1 correspondances, 400 et 800m de marche (en fonction du type de donnée affichée). Pour savoir comment fonctionne le calcul techniquement, il est possible d'étudier le code source (javascript) de la page.

 
prototype OpenTripPlanner Analyst pour la métropole Marseillaise (février 2014)

L'apport du projet se situe à 2 niveaux : d'une part il met en évidence la pertinence des indicateurs d'accessibilité transport, d'autre part il se place dans un cadre de travail en « innovation ouverte ».
Un des intérêts est que les développements conduits pour le site de Marseille (librairie javscript de calcul d’indicateurs) sont mutualisés : réciproquement, nous pouvons bénéficier d’évolutions qui auront pu être développées pour un projet à Mexico ou Washington. 


Le prototype est en ligne depuis janvier 2014. La présentation proposée démontrera le fonctionnement d'OTP Analyst, avec les améliorations qui auront pu être apportées d'ici fin janvier 2015. 
Ce prototype a été présenté à plusieurs acteurs métropolitains à Marseille en février 2014, et il a été jugé pertinent de l'améliorer notamment dans 2 directions:
-1- mettre en place un site destiné au grand public et aux décideurs permettant comparer l'accessibilité depuis un point donné, de calculer un certain nombre d'indicateurs pré-définis et le cas échéant de comparer quelques scénarios d'offre de déplacements pré-définis.
-2- fournir aux différents services d'études une boite à outils leur permettant de calculer leurs propres indicateurs et d'effectuer leurs propres analyses.
De manière évidente mais qu’il semble utile de rappeler, les résultats des calculs sont dépendants des données utilisées ; plus on voudra modéliser finement l’offre multimodale, plus il sera difficile d’obtenir et de qualifier ces données. C’est une composante majeure du coût de tout projet d’outil d’accessibilité transport, qui dépend d’un investissement à faire en amont par les collectivités partenaires impliquées sur un territoire .

Fin 2014, la DREAL PACA a confirmé la décision de prolonger le prototype et de lancer les actions suivantes :
- actualisation du site (hébergement d’une nouvelle version d’OTP) ;
- remise à jour des données TC et OSM ;
- définition de données associées et d’indicateurs d’accessibilité à calculer ;
- modélisation a minima de la saturation routière.

Dans un deuxième temps, au printemps 2015, il est envisagé de lancer un marché de maintenance permettant de pérenniser le dispositif et d’effectuer un travail plus lourd sur les données, les développements logiciels, la représentation des résultats sur le web et la communication. 

Plus largement, cet outil nous semble répondre à certains besoins récurrents d’études Mobilité/Transport des agences d’urbanisme, et l’équipe projet est intéressée à développer des échanges techniques et des collaborations avec d’autres agglomérations qui travaillent avec ce type d’outils.


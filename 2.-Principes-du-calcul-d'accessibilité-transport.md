Les études d’accessibilité transport font partie des outils de plus en plus utilisés pour diagnostic et évaluer l’offre de transport sur un territoire, et font l’objet de nombreux travaux. Un récent rapport du CEREMA fait le point sur les pratiques en France en termes des méthodes, données et logiciels pour les études d’accessibilité multimodale des territoires. Nous renvoyons le lecteur intéressé vers ce document, et nous nous limiterons ici à décrire les principes de fonctionnement d’OTPA pour le calcul d’indicateurs d’accessibilité.

Open Trip Planner est d’abord un logiciel de recherche d’itinéraires multimodaux, qui a atteint un niveau de maturité suffisant depuis 2 ou 3 ans pour être utilisé en production par plusieurs réseaux comme outil internet de services d’information transport.
Le moteur de calcul d’itinéraires peut aussi être utilisé, en dehors des applications de préparation d’un déplacement, pour répondre à des questions d’analyse spatiale et d’urbanisme, en particulier des études sur l’accessibilité des transports.

Les algorithmes de calcul du plus court chemin  produisent une grande quantité d’informations intermédiaires, inutiles pour la recherche d’un point A à un point B, mais qui sont utiles et peuvent être conservés pour des besoins d’analyse spatiale, quitte à faire tourner le calcul à peine plus longtemps pour explorer un peu loin les noeuds du graphe de transport. C’est précisément ce que fait OTP Analyst (et la plupart des outils d’analyse de réseaux de transport) : lors d’une recherche d’itinéraires, tous les chemins au départ d’un point origine sont en fait explorés, et le calcul produit non seulement les plus courts  chemins (PCC), mais en fait aussi **un arbre des plus courts chemins** (APC) partant du point origine.

L’arbre des plus courts chemins depuis un point A contient donc beaucoup d’information sur l’accessibilité au départ de ce point : par exemple, le temps de parcours de A vers n’importe quel point (ou du moins vers la projection de ce point vers le segment routier le plus proche), et de même pour toute autre quantité produite lors du calcul d’itinéraire (nombre de changements, prix du déplacement, distance de marche à pied, etc.). A partir de là, le temps de parcours depuis A est une fonction définie depuis tout point du plan autour de A, fonction que l’on peut stocker en cache mémoire afin de pouvoir la recalculer très rapidement (en pratique, de manière interactive pour l’utilisateur) après modification de divers paramètres. 

Un calcul d’itinéraire est une fonction qui dépend de l’offre de transport (réseau routier, avec les détails concernant le cas échéant la marche ou le vélo, le stationnement, la congestion routière, et transports collectifs), des modes et combinaisons de modes, et de diverses options (horaires de départ, préférences de modes, etc.), et qui fournit un ou quelques trajets optimaux d’un point Origine à un point Destination :
**PCC (offre, modes, options) (O, D) -> trajets de O à D : durée, feuille de route, nombre de changements, etc.**

De même, l’arbre des plus courts chemins est une fonction du point origine qui dépend de l’offre, des modes et des options de transport choisies et fournit - en chaque noeud du réseau multimodal - les résultats du chemin optimal : temps de trajet, nombre de changements, etc.
On peut dériver facilement de cet arbre, par interpolation, une fonction fournissant - pour tout point (x,y) - les valeurs des résultats du PCC (temps de trajet, etc.) depuis l’origine O.

**Accessibilité (offre, modes, options) (O) (x,y) -> résultats PCC depuis O (durée, feuille de route, nb de changements, etc.) interpolés de l’arbre des PCC à partir du point x,y**

A partir de là, on peut en déduire aussi des courbes ou des surfaces iso-valeurs, notamment les isochrones partant du point Origine : par exemple la surface contenant les points que l’on peut rejoindre depuis O en moins de 30 minutes, pour l’offre de transport et la combinaison de modes choisies.
Plus généralement, on peut aussi calculer des scores d’accessibilité, en croisant l’arbre du plus court chemin avec des données localisées sur le territoire étudié  : emplois, services, etc. , par exemple :
- nombre d’hôpitaux à moins de 30 minutes en TC+marche, depuis un point O ;
- nombre d’emplois à moins de 30 minutes tous modes confondus, à l’heure de pointe du matin, depuis un point O ;
- nombre d’habitants à moins de 400 mètres d’une station de métro ;
- etcetera.

On peut ensuite combiner des scores, pour autant que les données localisées sous-jacentes soient du même niveau de détail (ou ramenées à un même niveau d’agrégation).
**SCORE (offre, modes, options) (O) (x,y) : croisement de résultats de calcul d’itinéraire avec des données localisées en tout point x,y du territoire, ou somme pondérée de scores**

La manière la plus naturelle de représenter l’accessibilité est sans doute sous forme de carte (ou de couche, semi-transparente) où le temps de parcours (ou tout autre indicateur ou score) est un code couleur calculé sur une grille régulière de points (les pixels de la carte).
Néanmoins, il existe bien d’autres représentations possibles, ne serait-ce que directement l’arbre des plus courts chemins lui même, ou par des tableaux et graphiques associés (par exemple pour comparer des scores agrégés sur quelques zones du territoire étudié, ou pour comparer différents résultats obtenus selon le mode de transport ou leur combinaisons, ou selon des variantes de l’offre de transport, dans le cadre de scénarios pour un projet de TCSP par exemple).
On voit que l’accessibilité dépend d’une grande combinaison de facteurs, d’un grand « espace de paramètres » possibles:
- localisation sur le territoire 
- jour ou heure
- variantes d’offre de transport
- modes et combinaisons de modes
- variables socio-économiques localisées (emplois, population, services, etc.).

Par conséquent, une caractéristique essentielle d’un outil d’étude de l’accessibilité est son degré d’interactivité : la facilité avec laquelle un utilisateur final peut explorer les différents résultats calculés.
Les développements récents d’OTP Analyst se sont faits essentiellement dans cette direction, c’est ce que nous allons voir dans le point suivant sur l’architecture du logiciel.

OTP Analyst permet de produire des scores et cartes d’accessibilité selon les principes généraux décrits.

### LES BRANCHES
Le code source d’OTP  est publié sur https://github.com/opentripplanner (et pour les développements en cours sur le projet marseillais, sur une branche https://github.com/otp-dreal-paca/OpenTripPlanner dont les évolutions "factorisables" seront fusionnées avec la branche principale une fois la réalisation achevée).

### vue d'ensemble d'OTP
OpenTripPlanner est essentiellement une bibliothèque Java de recherche d’itinéraires multi-modaux à partir de réseaux de transport multimodaux construits avec des données [GTFS](http://www.normes-donnees-tc.org/format-dechange/autres-normes/gtfs-correspondance-avec-neptune-et-autres-normes/) (pour la partie TC) et [OpenStreetMap](http://wiki.openstreetmap.org/wiki/Map_Features) (pour la partie voirie). 
L’architecture d’OTP a été conçue dès le départ pour pouvoir utiliser également le serveur via le web ([API REST](http://dev.opentripplanner.org/apidoc/)), et les évolutions récentes renforcent cette orientation.

Initialement, OTP est un programme java destiné à fonctionner sur un serveur où sont hébergées les données d’offre de transport (réseau routier au format OpenStreetMap, réseau TC au format GTFS).
L’application de recherche d’itinéraires est une application web qui s’utilise depuis un navigateur, qui fait appelle à ce serveur java.

### OTP Analyst
OTP Analyst a d’abord été développé comme un outil associé au programme de calcul d’itinéraires, utilisable sur le serveur, pour des utilisateurs maîtrisant la ligne de commandes Linux  et connaissant java ; l’outil batch-analyst permet de lancer des calculs par lots (batches, en anglais) sur des jeux de points d’intérêt (listes d’hôpitaux, grille de points, etc.), afin de calculer des scores et autres indicateurs, et produire les cartes correspondantes.

La fonction principale de OTP Analyst est de calculer un [arbre des plus courts chemins](http://en.wikipedia.org/wiki/Shortest-path_tree) à partir d'un point origine, puis d'interpoler les valeurs de durée d'itinéraire à partir de cette origine, sur une grille (bitmap) et de les produire sous forme de tuiles cartographiques (images à afficher sur le navigateur du client) ou de couches SIG (contours isochrones).

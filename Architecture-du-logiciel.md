Vue d'ensemble

Open Trip Planner (OTP) est un logiciel libre qui permet de produire en mode web des calculs d'itinéraires et d'en dériver des indicateurs d'accessibilité transport (c'est le module Analyst, OTP-A), selon les principes généraux décrits ci-dessus.

Le code source OpenTripPlanner comprend essentiellement

- une bibliothèque Java de recherche d’itinéraires multi-modaux, qui permet également les calculs d'accessibilité (isochrones) et inclut un serveur web

- le client (qui permet d'utiliser OTP depuis un navigateur)

Les communications entre le client et le serveur se font par une interface web (API REST) ; plusieurs clients peuvent interroger un même serveur. Le client « de base » d'OTP permet d'utiliser les fonctions de recherche d'itinéraires et de calcul d'isochrones (Analyst), et est traduit en plusieurs langues dont le français.

Les données utilisées pour construire le graphe sur lequel OTP calcule des itinéraires sont des fichiers aux formats GTFS (pour la partie TC) et OpenStreetMap (pour la partie voirie). Un même serveur OTP peut gérer plusieurs graphes (paramètre Router).

Même si ces derniers mois (1er trimestre 2015), la documentation a été nettement améliorée, en même temps que l'architecture du logiciel était consolidée, et si la plupart des questions posées sur le forum (Google Group OTP) trouvent une réponse rapidement, on peut dire qu’OTPA n'existe pas (encore) en tant que produit « packagé », il s’agit plus d’un ensemble d’outils fournis autour d’OTP et ses différentes versions, qu’il faut assembler, maintenir et documenter dans le cadre de chaque projet. Un des points forts aussi est que deux développeurs majeurs d'OTP sont en France.
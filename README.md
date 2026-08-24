# SportBenMounas-Application_Web_temps_reel

SportBenMounas est une application web développée dans le cadre d'un projet de Licence 2 Informatique.
L'objectif principal était de mettre en œuvre des interactions en temps réel entre plusieurs utilisateurs.
J'ai choisi le contexte du football afin de créer une application permettant aux utilisateurs d'interagir autour de matchs, de communiquer via un chat et de participer à un quiz en temps réel.

# Objectifs
Mettre en place une communication en temps réel entre plusieurs utilisateurs.
Comprendre le fonctionnement de Socket.IO.
Permettre l'échange instantané de données entre les clients.
Développer un chat en temps réel.
Créer un quiz multijoueur.
Synchroniser les questions, réponses et scores entre les utilisateurs.
  Fonctionnalités
  Gestion des utilisateurs connectés
  Chat en temps réel
  Interaction autour des matchs
  Quiz en temps réel
  Gestion des scores
  Synchronisation des événements entre plusieurs utilisateurs
  Technologies utilisées
  HTML — Structure des pages
  CSS — Mise en forme et interface
  JavaScript — Logique côté client
  Node.js — Serveur
  Socket.IO — Communication en temps réel
  JSON — Stockage des données
  
# Fonctionnement du temps réel
Le projet utilise Socket.IO pour permettre aux différents utilisateurs de communiquer avec le serveur en temps réel.

Par exemple, lorsqu'un utilisateur envoie un message :

Utilisateur A
      │
      │ message
      ▼
  Socket.IO
      │
      ▼
 Serveur Node.js
      │
      ├──────────► Utilisateur B
      ├──────────► Utilisateur C
      └──────────► Utilisateur D

Le message est donc transmis aux utilisateurs connectés sans avoir besoin de recharger la page.

Le même principe est utilisé pour le quiz : les questions et les résultats peuvent être transmis aux différents utilisateurs connectés.

# Ce que j'ai appris

Ce projet m'a permis de travailler sur :

la communication client / serveur ;
la programmation événementielle avec Node.js ;
l'utilisation de Socket.IO ;
les communications entre plusieurs clients ;
la gestion des événements en JavaScript ;
la transmission de données en temps réel ;
la conception d'une application web interactive.
# Contexte
Projet universitaire — Licence 2 Informatique
Thème : Interaction et communication en temps réel dans une application web

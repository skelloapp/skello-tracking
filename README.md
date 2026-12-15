# skello-tracking

Fichier construit de la bibliothèque de suivi de skello.io (origine du visiteur, lien vers l'application, `submission_id`, contrôle du dataLayer).

Ce dépôt ne contient que les fichiers construits, publiés pour être chargés par le site. Le code source et les tests sont dans le dépôt privé `skelloapp/skello-plan-marquage`, dossier `site/tracking/`.

Chaque version a son propre fichier et son tag : un fichier publié n'est jamais modifié.

    <script src="https://cdn.jsdelivr.net/gh/skelloapp/skello-tracking@1.0.0/skello-tracking-1.0.0.js"></script>

## skello-demo-hubspot

Envoi de la demande de démo à HubSpot, avec Zapier en secours (MAR-8). Source : `site/demo-hubspot.js` du même dépôt privé. Tags `demo-hubspot-<version>`.

    <script src="https://cdn.jsdelivr.net/gh/skelloapp/skello-tracking@demo-hubspot-1.1.1/skello-demo-hubspot-1.1.1.js"></script>

## skello-page

    <script src="https://cdn.jsdelivr.net/gh/skelloapp/skello-tracking@page-1.0.0/skello-page-1.0.0.js"></script>

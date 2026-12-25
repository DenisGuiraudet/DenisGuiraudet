# Profil LinkedIn, français

## Titre

Ingénieur full-stack, équipe fondatrice d'Osmopolis · Réservation, vente en ligne et caisse pour les loisirs · TypeScript, Vue, React Native

---

## Infos

Je développe des logiciels pour les escape games, les kartings et les parcs d'aventure : réservation, vente en ligne et caisse. Plus de 8 ans de métier, aujourd'hui dans l'équipe fondatrice d'Osmopolis.

Trois problèmes que j'ai résolus en chemin :

• Deux produits fusionnés, qui ne s'accordaient pas sur ce qu'est une réservation. Ils partagent maintenant une seule plateforme, multi-tenant dès le premier commit, où un seul schéma vérifie les requêtes, type le code et écrit la doc de l'API.
• Un tunnel d'achat qui devait vivre dans des sites que nous ne contrôlons pas. Il tient en une balise script, et garde la même tête quel que soit le CSS de la page.
• Une caisse, avec la queue derrière. Elle partage un seul modèle de commande avec la boutique en ligne, donc les comptes tombent juste, et elle traite les remboursements et les titres-restaurant comme des cas normaux.

J'écris les specs d'abord, et je répare le process avant de réparer le bug. Avec l'IA, j'en fais plus tous les jours. Les choix d'architecture restent les miens.

Mes projets s'essaient ici : https://denis.guiraudet.fr/fr

---

## Expérience

### Ingénieur full-stack (équipe fondatrice), Osmopolis
**Mai 2025 à aujourd'hui**

Guidap et 4escape ont fusionné, et il fallait une seule plateforme pour deux clientèles.

• Le problème : deux modèles de données, et une API pour un back-office, une application mobile et des intégrateurs externes.
• Ce que j'ai fait : une API OpenAPI-first où un seul schéma Zod donne la validation, les types et la doc. Une application React Native sur ce même contrat. Une CLI qui installe toute la stack.
• Ce que ça change : quand le code et la doc se contredisent, le build échoue. Un nouveau dev clone le projet, lance une commande, et tout tourne.

**Tech :** TypeScript, Hono, Bun, React Native, Tailwind CSS, MongoDB, Storybook

---

### Tech lead frontend / Ingénieur full-stack, Guidap
**Juillet 2021 à avril 2025**

Guidap tournait sur un monolithe PHP. J'en ai sorti le front-end, et j'ai construit la boutique en ligne et la caisse.

• Une boutique dans le site des autres : un web component aux styles isolés, du catalogue au paiement. Le visiteur ne quitte jamais la page, et le même composant sert le public et les revendeurs.
• Une caisse avec la queue derrière : un seul modèle de commande pour le guichet et le web, des billets à code-barres, et des paiements Adyen avec remboursements, même partiels, et titres-restaurant.
• Trois applications, trois versions du même bouton : un monorepo Vue 3, Vite et Nx avec un UI kit partagé, pour qu'un changement se fasse à un seul endroit.
• Plusieurs façons de se connecter : j'ai conçu le passage à Keycloak (SSO), pour n'en garder qu'une.

**Tech :** Vue 3, Nuxt, TypeScript, Vite, Nx, NestJS, PostgreSQL, Docker, Keycloak, Adyen

---

### Développeur full-stack (alternance), AirSaas
**Janvier 2021 à juin 2021**
France

Un produit de gestion de projet. J'ai apporté la recherche Algolia à toute la plateforme, et développé des fonctionnalités en React et Django.

**Tech :** React, Django, Python, Algolia

---

### Ingénieur full-stack (freelance), Guidap
**Avril 2021**
Toulouse, Occitanie, France

J'ai construit le module de réservation de la plateforme B2B, avec son panier.

**Tech :** Vue.js, NestJS, JavaScript

---

### Ingénieur full-stack (freelance et alternance), IoT Valley
**Septembre 2019 à décembre 2020**
Labège, Occitanie, France

Développement full-stack en React et Django.

**Tech :** React, Django, JavaScript

---

### Développeur front-end (alternance et stage), Guidap
**Mai 2018 à juillet 2019**
Labège, Occitanie, France

Mes premières années dans la réservation : la logique de réservation et les écrans du quotidien, en Vue.js dans le monolithe PHP.

**Tech :** Vue.js, PHP, JavaScript

---

### Développeur logiciel (stage), ISAE-SUPAERO
**Avril 2017 à juin 2017**
France

Un environnement de recherche, et un logiciel de gestion des vols écrit par d'autres. J'y ai ajouté des fonctionnalités en Visual Basic, et dessiné ses graphismes 3D en OpenGL.

**Tech :** Visual Basic, OpenGL

---

## Formation

### Master ICE, Informatique Collaborative en Entreprise
**Université Toulouse Jean Jaurès** · 2019 à 2021
Ingénierie logicielle, systèmes d'entreprise et technologies collaboratives.

---

### Licence MIASHS
**Université Toulouse Jean Jaurès** · 2015 à 2018
Mathématiques et informatique.

---

### DUT Informatique
**IUT de Blagnac** · 2015 à 2017
Algorithmique, bases de données, réseaux et développement logiciel.

---

## Projets

### Site personnel
Une mer, des îles à rejoindre en bateau, et des projets à essayer en débarquant. Nuxt, et un moteur de voxels en WebGL 2. https://denis.guiraudet.fr/fr

### Serveur Minecraft
D'une machine OVH nue à un monde où l'on joue, avec un seul playbook Ansible. Docker, BlueMap, Portainer, Uptime Kuma.

### Centre multimédia
Un service de streaming que je fais tourner moi-même. Jellyfin, Sonarr, Radarr, Bazarr, Traefik, Grafana, Prometheus.

### Télémétrie voiture (projet de bac)
Une application Android qui lit les capteurs d'une voiture électrique : vitesse, puissance et batterie restante. Arduino, MIT App Inventor.

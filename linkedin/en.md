# LinkedIn profile, English

## Headline

Full-stack engineer, founding team at Osmopolis · Bookings, online shops and tills for the leisure industry · TypeScript, Vue, React Native

---

## About

I build software for escape rooms, karting tracks and adventure parks: bookings, online shops and tills. 8+ years in, now on the founding team at Osmopolis.

Three problems I solved along the way:

• Two merged products that did not agree on what a booking is. They now share one platform, multi-tenant from its first commit, where a single schema checks the requests, types the code and writes the API docs.
• A checkout that had to live inside websites we do not control. It ships as one script tag, and looks the same whatever CSS it lands in.
• A till with a queue behind it. It shares one order model with the online shop, so the reports add up, and it takes refunds and meal vouchers as normal cases.

I write the specs first, and I fix the process before I fix the bug. AI tools multiply what I do every day. The architecture stays mine.

Try my projects: https://denis.guiraudet.fr

---

## Experience

### Full-Stack Engineer (Founding Team), Osmopolis
**May 2025 to present**

Guidap and 4escape merged, and needed one platform for two sets of customers.

• The problem: two data models, and one API for a back office, a mobile app and outside integrators.
• What I did: an OpenAPI-first API where one Zod schema gives the validation, the types and the docs. A React Native app on that same contract. A CLI that sets up the whole stack.
• What it changed: when code and docs disagree, the build fails. A new engineer goes from a fresh clone to a running stack with one command.

**Tech:** TypeScript, Hono, Bun, React Native, Tailwind CSS, MongoDB, Storybook

---

### Frontend Tech Lead / Full-Stack Engineer, Guidap
**July 2021 to April 2025**

Guidap ran on a PHP monolith. I led the front end out of it, and built the online shop and the till.

• A shop inside other people's websites: a web component with isolated styles, from the catalog to the payment. The visitor never leaves the page, and the same component serves the public and the resellers.
• A till with a queue behind it: one order model for the counter and the web, barcode tickets, and Adyen payments with refunds, partial refunds and meal vouchers.
• Three applications, three versions of the same button: a Vue 3, Vite and Nx monorepo with a shared UI kit, so a change lands in one place.
• Several ways to log in: I designed the move to Keycloak single sign-on, to bring them down to one.

**Tech:** Vue 3, Nuxt, TypeScript, Vite, Nx, NestJS, PostgreSQL, Docker, Keycloak, Adyen

---

### Full-Stack Developer (Apprenticeship), AirSaas
**January 2021 to June 2021**
France

A project management product. I brought Algolia search to the whole platform, and built features in React and Django.

**Tech:** React, Django, Python, Algolia

---

### Full-Stack Engineer (Freelance), Guidap
**April 2021**
Toulouse, Occitanie, France

I built the booking module of the B2B platform, with its cart.

**Tech:** Vue.js, NestJS, JavaScript

---

### Full-Stack Engineer (Freelance & Apprenticeship), IoT Valley
**September 2019 to December 2020**
Labège, Occitanie, France

Full-stack development in React and Django.

**Tech:** React, Django, JavaScript

---

### Front-End Developer (Apprenticeship & Internship), Guidap
**May 2018 to July 2019**
Labège, Occitanie, France

My first years with bookings: the core booking logic and the screens of daily operations, in Vue.js inside the PHP monolith.

**Tech:** Vue.js, PHP, JavaScript

---

### Software Developer (Internship), ISAE-SUPAERO
**April 2017 to June 2017**
France

A research environment, and a flight management program that others had written. I added features to it in Visual Basic, and drew its 3D graphics with OpenGL.

**Tech:** Visual Basic, OpenGL

---

## Education

### Master ICE, Collaborative IT in Enterprise
**Université Toulouse Jean Jaurès** · 2019 to 2021
Software engineering, enterprise systems, and collaborative technologies.

---

### Licence MIASHS
**Université Toulouse Jean Jaurès** · 2015 to 2018
Math and computer science.

---

### DUT Informatique
**IUT de Blagnac** · 2015 to 2017
Algorithms, databases, networking, and software foundations.

---

## Projects

### Personal website
A sea with islands to sail to, and projects to try when you land. Nuxt, and a voxel engine on WebGL 2. https://denis.guiraudet.fr

### Minecraft server
From a bare OVH machine to a world you can play in, with a single Ansible playbook. Docker, BlueMap, Portainer, Uptime Kuma.

### Media center
A streaming service that I run myself. Jellyfin, Sonarr, Radarr, Bazarr, Traefik, Grafana, Prometheus.

### Car telemetry (high school project)
An Android app that reads the sensors of an electric car: speed, power, and battery left. Arduino, MIT App Inventor.

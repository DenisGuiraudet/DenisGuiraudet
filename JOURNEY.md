<img src="img/worked.webp" width="100%" alt="The rabbit at the foot of a mountain with four terraces: a biplane, a project board, a canoe on a lake, and a castle at the top." />

# My journey

From an internship on flight software to the founding team of a booking platform. The latest comes first, with what I built at each step.

<br />

## Osmopolis, founding team

*Product engineer, since May 2025*

Guidap and 4escape merged, and wanted one platform for all their customers. I have been building it since its first week: the specs, the architecture, the apps, and the tools that help the whole team ship. More than 1,000 of my pull requests are in it, and I reviewed more than 1,000 from my teammates.

### The architecture

- **One base for every feature.** Its permission, its inputs and its errors are always in the same place, so whoever opens the code finds their way.
- **An API that documents itself.** The pages that partners read are generated from the code, and a test keeps the error codes stable.
- **Speed where it counts.** Long exports run in the background, and a small Rust program merges all the tickets of an order into one PDF.
- **A mobile app that is quick to review.** The React Native app is made of small components, and each one can be looked at alone in Storybook.

[The full story of the platform](https://denis.guiraudet.fr/work/osmopolis-platform)

### Grandline, the platform of our developers

- **From an empty laptop to a running product.** I started the command line in my first month. It clones the projects, installs the certificates, fills in the settings and starts everything.
- **A doctor.** It examines the machine in about twenty chapters, from Docker to the phone simulators, and gives the cure for what it finds.
- **Tests that go shopping.** Every night they go through all the apps the way a customer would, and a report is there in the morning.
- **Releases that prepare themselves.** GitHub Actions do the work, and post in Slack how far they are.

### The superadmin, our control room

- **The health of each customer on one page:** their setup, their data and their sales, and what needs attention.
- **Permissions down to the single button.** People can only hand out the rights that their own role allows.
- **The engine room too.** Migrations, queues, caches, statistics on ClickHouse, and the reports of the nightly tests.

I started it from an empty folder, and it has become the place where the platform is run.

### AI agents that know the house

- **About fifty skills.** Short guides that I wrote for the agents: how we add a feature, an endpoint, a test or a migration.
- **One vocabulary.** A shared glossary, so that people and agents give the same name to the same thing.
- **Proof before trust.** A bug fix comes with a test that fails on the old code, and agents run the whole product to check their own work.

<br />

## Guidap, from intern to frontend tech lead

*May 2018 to July 2019, then 2021 to April 2025*

Guidap sells tickets for canoe trips, treetop parks and caves. I started there as an apprentice, on the core booking logic and the screens of daily operations, in Vue.js inside a PHP monolith. I came back in 2021 for a month as a freelancer, to build a booking module, then as frontend tech lead, to lead the move from that monolith to Vue 3 and NestJS.

### The products

- **A ticket shop that fits into any website.** I built it as a web component, with its styles sealed off from the page. One script tag brings all of it, from the catalog to the payment. [The full story of the shop](https://denis.guiraudet.fr/work/embeddable-commerce-component)
- **A till that keeps the queue moving.** I built it on the same order model as the shop, with barcode tickets, refunds and meal vouchers. [The full story of the till](https://denis.guiraudet.fr/work/pos-and-payments)
- **One UI kit for three applications.** I led the move to a Vue 3, Vite and Nx monorepo, where a change to a button or a form lands everywhere at once.

### My first steps in infrastructure

- **A setup that works the same for everyone.** I reworked the Docker setup and the internal tools of the team, and that is why the rest shipped at a good pace.
- **One way to log in.** I designed the move to Keycloak.
- **Up to production.** Then came the build pipelines, and releases with Argo CD.

<br />

## AirSaas

*Full-stack developer, at IoT Valley then AirSaas, September 2019 to June 2021*

Nearly two years on a project management tool, in React and Django. I brought Algolia search to the whole platform, wrote my thesis on how search engines work, and built core features.

<br />

## ISAE-SUPAERO

*Software developer, internship, April to June 2017*

My first internship, in a research environment: new features for a flight management program in Visual Basic, and its 3D graphics in OpenGL.

<br />

## On my own time

- **[A Minecraft server](https://denis.guiraudet.fr/projects/minecraft-server)** that one Ansible playbook builds, from a bare machine to a world you can play in.
- **[A media center](https://denis.guiraudet.fr/projects/media-center)** at home: a streaming service of my own, behind Traefik and watched by Grafana.
- **[My website](https://denis.guiraudet.fr)**, islands in 3D that also serve to test what AI can do.
- **[An Android app](https://denis.guiraudet.fr/projects/car-telemetry)** that reads the sensors of a car.

<br />

## School

Master ICE (collaborative IT in enterprise) and Licence MIASHS (math and computer science) at Université Toulouse Jean Jaurès, after a DUT in computer science at the IUT de Blagnac.

<br />

[Back to my profile](README.md) · [Climb the mountain on my website](https://denis.guiraudet.fr/experience)

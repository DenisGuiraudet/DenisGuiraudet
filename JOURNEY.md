<img src="img/worked.webp" width="100%" alt="The rabbit at the foot of a mountain with four terraces: a biplane, a project board, a canoe on a lake, and a castle at the top." />

# My journey

From my first internship to the founding team of a booking platform. The latest job comes first, with what I built each time.

<br />

## Osmopolis, founding team

*Product engineer, since May 2025*

Guidap and 4escape merged, and needed one platform for all their customers. I have been building it since its first week: the specs, the architecture, the apps, and the tools that help the whole team. More than 1,000 of my pull requests are in it, and I reviewed more than 1,000 from my teammates.

### The architecture

- **Every feature is built the same way.** Permissions, inputs and errors are always in the same place, so any developer can find their way in the code.
- **Documentation that writes itself.** The pages that partners read are generated from the code, and a test makes sure the error codes do not change by accident.
- **Fast where it matters.** Long exports run in the background, and a small Rust program puts all the tickets of an order into one PDF.
- **A mobile app that is easy to review.** The React Native app is made of small parts, and each one can be looked at alone in Storybook.

[The full story of the platform](https://denis.guiraudet.fr/work/osmopolis-platform)

### Grandline, the tool of our developers

- **One command to start.** I started the command line in my first month. It downloads the projects, installs the certificates, fills in the settings and starts everything.
- **One command to check a computer.** It goes through about twenty checks, from Docker to the phone simulators, and says how to fix what is wrong.
- **A test customer every night.** Automatic tests use all the apps like a real customer, and a report is there in the morning.
- **Automatic releases.** GitHub Actions do the work, and post their status in Slack.

### The superadmin, our admin app

- **One page for each customer:** their setup, their data, their sales, and what needs attention.
- **The right access for each person.** Permissions are set button by button, and nobody can give more rights than their own role has.
- **The technical side too.** Database changes, background jobs, caches, statistics with ClickHouse, and the reports of the nightly tests.

I started it from an empty folder. Today the team runs the platform from it.

### AI agents that know how we work

- **About fifty short guides, called "skills".** I wrote them for the agents: how we add a feature, a test or a database change.
- **The same words for everyone.** People and agents share one word list, so they use the same name for the same thing.
- **Tests before trust.** Every bug fix comes with a test that fails on the old code, and agents run the whole product to check their own work.

<br />

## Guidap, from intern to frontend tech lead

*May 2018 to July 2019, then 2021 to April 2025*

Guidap sells tickets for canoe trips, adventure parks and caves. I started there as an apprentice, on the booking code and the screens that the teams use every day, in Vue.js inside a PHP monolith. I came back in 2021, first for a month as a freelancer, to build a booking module. Then I became frontend tech lead, and led the move from that monolith to Vue 3 and NestJS.

### The products

- **A ticket shop that fits into any website.** One line of code adds all of it, from the catalog to the payment. I built it as a web component, so the style of the website cannot break it. [The full story of the shop](https://denis.guiraudet.fr/work/embeddable-commerce-component)
- **A cash register made for speed.** It uses the same orders as the shop, with barcode tickets, refunds and meal vouchers. [The full story of the cash register](https://denis.guiraudet.fr/work/pos-and-payments)
- **The same buttons and forms in three apps.** I led the move to one shared UI kit, with Vue 3, Vite and Nx: change a button once, and it changes everywhere.

### My first steps in infrastructure

- **The same setup for everyone.** I improved the Docker setup and the internal tools of the team, which helped us deliver the rest at a good pace.
- **A single login.** I designed the move to Keycloak.
- **Releases.** Then came the build pipelines, and releases with Argo CD.

<br />

## AirSaas

*Full-stack developer, at IoT Valley then AirSaas, September 2019 to June 2021*

Nearly two years on a project management tool, in React and Django. I added Algolia search to the whole platform, wrote my thesis on how search engines work, and built key features.

<br />

## ISAE-SUPAERO

*Software developer, internship, April to June 2017*

My first internship, in a research environment: new features for a flight management program in Visual Basic, and its 3D graphics in OpenGL.

<br />

## On my own time

- **[A Minecraft server](https://denis.guiraudet.fr/projects/minecraft-server)** that one Ansible script installs on an empty machine, ready to play.
- **[A media center](https://denis.guiraudet.fr/projects/media-center)** at home: my own streaming service, with Traefik and Grafana.
- **[My website](https://denis.guiraudet.fr)**, islands in 3D. It is also where I test what AI can do.
- **[An Android app](https://denis.guiraudet.fr/projects/car-telemetry)** that reads the sensors of a car.

<br />

## School

Master ICE (collaborative IT in enterprise) and Licence MIASHS (math and computer science) at Université Toulouse Jean Jaurès, after a DUT in computer science at the IUT de Blagnac.

<br />

[Back to my profile](README.md) · [Climb the mountain on my website](https://denis.guiraudet.fr/experience)

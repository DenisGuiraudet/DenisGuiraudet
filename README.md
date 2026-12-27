<p>
<a href="https://denis.guiraudet.fr">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="img/hero-still.webp" />
    <img src="img/hero.webp" width="100%" alt="Denis Guiraudet, product engineer. A rabbit in a straw hat stands in front of its burrow, on an island made of small blocks. Visit my islands." />
  </picture>
</a>
</p>

**I'm a product engineer with 8+ years of experience, on the founding team of Osmopolis.** Escape rooms, karting tracks and adventure parks sell their tickets with the software I build. I take it from the spec to the server: the architecture, the apps, the tests, and the internal tools that help a whole team ship.

- **Best at:** code architecture, internal tools for developers, and AI agents that follow the house rules.
- **Today:** building Osmopolis since its first week. It is the platform that came out of the merger of Guidap and 4escape.
- **Before:** frontend tech lead at Guidap for almost four years. I led the move from a PHP monolith to Vue 3 and NestJS.
- **Expert in:** TypeScript, Vue and Nuxt, NestJS and Hono, Bun and Node.js, Docker, CI/CD.
- **Based in:** Toulouse, France. I work in French and English.

**[Read my CV](https://denis.guiraudet.fr/cv)** · **[Find me on LinkedIn](https://www.linkedin.com/in/denis-guiraudet/)** · **[Write me an email](mailto:denisguiraudet@gmail.com)**

<br />

## One platform for two merged companies

<img src="img/osmopolis.webp" width="100%" alt="The rabbit stands by a giant calendar and says: canoe trips and escape rooms, on one platform." />

Guidap takes bookings for canoe trips and treetop parks, 4escape for escape rooms. When they merged, I joined the founding team to design and build the platform that brings them together.

- **One way to build a feature.** Each one starts from the same base, with its permission, its inputs and its errors in their place. Whoever opens the code finds their way.
- **An API that partners can trust.** Its documentation is generated from the code, and a test keeps its error codes stable.
- **Quick, even on big days.** Long exports run in the background, and a small Rust program puts all the tickets of an order into one PDF.

**The result:** customers of both companies move to a platform designed for them, and the code stays easy to extend as it grows.

[The full story of the platform](https://denis.guiraudet.fr/work/osmopolis-platform) · [Play with its API](https://denis.guiraudet.fr/projects/osmopolis)<br />
<sub>Osmopolis, founding team, since 2025. TypeScript, Hono, Bun, Zod, MongoDB, BullMQ, Rust, React Native, Tailwind CSS</sub>

<br />

## Tools that help a whole team ship

<img src="img/tools.webp" width="100%" alt="The rabbit stands by a giant computer and a red toolbox, and says: one command, and the whole stack is up and running." />

Osmopolis is made of several projects that run together. Grandline, our internal developer platform, turns them into one: I started its command line, and I keep adding to it.

- **One command to start.** It clones the projects, installs the certificates, fills in the settings and starts everything.
- **A doctor on call.** Another command examines the machine, from Docker to the phone simulators, and gives the cure for what it finds.
- **A customer who shops every night.** Automatic tests go through all the apps the way a customer would, down to a gift card bought online and spent on an order.

**The result:** a new engineer is ready to code with one command, and every morning a report confirms that customers can buy.

<sub>Osmopolis, since 2025. Bun, TypeScript, Docker, Playwright, GitHub Actions, VitePress</sub>

<br />

## AI agents, tamed

<img src="img/agents.webp" width="100%" alt="Three robots in a circus ring, one of them jumping through a hoop. The rabbit in front of them says: AI agents are fast. I teach them the house rules." />

An AI agent is fast. What makes it good is what it has been taught: how we build, how we test, what we call things. That is the part I take care of.

- **About fifty skills.** Each one is a short guide that I wrote for the agents: how to add a feature, an endpoint, a test or a migration our way.
- **Proof before trust.** A bug fix comes with a test that fails on the old code, and agents can run the whole product to check their own work.
- **One vocabulary.** A shared glossary, so that people and agents give the same name to the same thing.

**The result:** agents speed up the work every day, and the architecture stays my call.

<sub>Osmopolis, since 2026. Claude Code, agent skills, AGENTS.md, MCP, Playwright</sub>

<br />

## A control room for the platform

<img src="img/control.webp" width="100%" alt="The rabbit stands at a control desk full of buttons, in front of three screens, and says: every customer and every payment, at a glance." />

The team needs to see how each customer is doing, and to act on it safely. I started our superadmin from an empty folder, and it has become the place where the platform is run.

- **The health of each customer.** One page checks their setup, their data and their sales, and shows what needs attention.
- **The right button for the right person.** Permissions go down to the single button, and people can only hand out the rights that their own role allows.
- **The engine room too.** Database migrations, queues, caches, statistics and the reports of the nightly tests have their page.

**The result:** what the team needs to look after its customers is one page away.

<sub>Osmopolis, since 2025. Nuxt, Vue 3, TypeScript, Tailwind CSS, ClickHouse, Storybook</sub>

<br />

## All the way down to the servers

<img src="img/servers.webp" width="100%" alt="The rabbit stands by two server racks and a yellow crane that lifts a container, and says: I take my code all the way to the servers." />

Infrastructure is where I am growing now. It began with the Docker setup of my team at Guidap, and I keep going one level deeper.

- **For the team:** the Docker setup that developers work in, and the move to Keycloak, for one way to log in.
- **Up to production:** releases with Argo CD at Guidap, then GitHub Actions that prepare the releases of Osmopolis and post their status in Slack.
- **At home:** [a Minecraft server](https://denis.guiraudet.fr/projects/minecraft-server) that one Ansible playbook builds from a bare machine, and [a media center](https://denis.guiraudet.fr/projects/media-center) behind Traefik, watched by Grafana.

**The result:** I can follow a feature from its spec to the machine it runs on.

<sub>Docker, GitHub Actions, Argo CD, Keycloak, Ansible, Traefik, Grafana, Prometheus</sub>

<br />

## A ticket shop and a till that work as one

<img src="img/shop.webp" width="100%" alt="The rabbit stands by a giant shopping bag and says: one script tag, and any website sells tickets." />

Parks sell tickets on their own website and at the counter. At Guidap, I built both: a shop that lives inside any web page, and a till made for speed.

- **Quick to install.** One script tag brings the whole shop, from the catalog to the payment, with a look that holds on any site.
- **Ready for the queue.** The till takes cards and meal vouchers, gives full or partial refunds, and sells tickets with a barcode.
- **One order model for both,** so the reports always add up.

**The result:** a ticket bought online and one sold at the counter are the same thing at the gate, and in every report.

[The full story of the shop](https://denis.guiraudet.fr/work/embeddable-commerce-component) · [The full story of the till](https://denis.guiraudet.fr/work/pos-and-payments) · [Try them both](https://denis.guiraudet.fr/projects/guidap)<br />
<sub>Guidap, frontend tech lead, 2021 to 2025. Vue 3, TypeScript, Web Components, Vite, Nx, NestJS, PostgreSQL, Adyen</sub>

<br />

## How I work

- **Specs first.** I settle what the product should do and how its parts fit together, then I cut the work into steps that can each go live.
- **Tests that prove something.** They fail when the feature breaks, and they run on every change.
- **A bit faster each time.** Tests split over several machines, exports moved to the background, checks that run side by side: gains that the whole team feels.
- **As much review as code.** At Osmopolis, more than 1,000 of my pull requests are merged, and I reviewed more than 1,000 from my teammates.

From an internship on flight software to a founding team: the whole road is in [my journey](JOURNEY.md).

<br />

## On my own time

<img src="img/park.webp" width="100%" alt="The square of a theme park made of small blocks: a merry-go-round, a crowd, and a roller coaster that starts in the mouth of a giant rabbit. A signpost shows the way to five lands." />

[My website](https://denis.guiraudet.fr) is a set of islands in 3D. You sail from one to the next, and try my projects when you land. Finish the tour and a theme park opens, with a land for each thing I like: World of Warcraft, anime, tabletop RPGs, Counter-Strike, SimCity and Civilization. It is also where I test what AI can do.

<br />

<a href="mailto:denisguiraudet@gmail.com"><img src="img/contact.webp" width="100%" alt="At night, under a lighthouse, the rabbit says: your turn! Write to me." /></a>

A product to build, a question about any of this, or the best One Piece arc: [write me an email](mailto:denisguiraudet@gmail.com), or say hello on [LinkedIn](https://www.linkedin.com/in/denis-guiraudet/). My CV is [in English](https://denis.guiraudet.fr/cv) and [in French](https://denis.guiraudet.fr/fr/cv).

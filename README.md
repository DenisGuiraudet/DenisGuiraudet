<p>
<a href="https://denis.guiraudet.fr">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="img/hero-still.webp" />
    <img src="img/hero.webp" width="100%" alt="Denis Guiraudet, product engineer. A rabbit in a straw hat stands in front of its burrow, on an island made of small blocks. Visit my islands." />
  </picture>
</a>
</p>

**I'm a product engineer with 8+ years of experience, on the founding team of Osmopolis.** Escape rooms, karting tracks and adventure parks sell their tickets with the software I build. I work on all of it: the code architecture, the apps, the tests, the servers, and the internal tools that help the whole team.

- **Best at:** code architecture, internal tools for developers, and teaching AI agents how a team works.
- **Today:** building Osmopolis since its first week. It is the new platform of Guidap and 4escape, two companies that merged.
- **Before:** frontend tech lead at Guidap for almost four years. I led the move from a PHP monolith to Vue 3 and NestJS.
- **Expert in:** TypeScript, Vue and Nuxt, NestJS and Hono, Bun and Node.js, Docker, CI/CD.
- **Based in:** Toulouse, France. I work in French and English.

**[Visit my website](https://denis.guiraudet.fr)** · **[Read my CV](https://denis.guiraudet.fr/cv)** · **[Find me on LinkedIn](https://www.linkedin.com/in/denis-guiraudet/)** · **[Write me an email](mailto:denisguiraudet@gmail.com)**

<br />

## One platform for two companies

<img src="img/osmopolis.webp" width="100%" alt="The rabbit stands by a giant calendar and says: canoe trips and escape rooms, on one platform." />

Guidap handles bookings for canoe trips and adventure parks, 4escape for escape rooms. When they merged, I joined the founding team to design and build one platform for both.

- **Every feature is built the same way.** Permissions, inputs and errors are always in the same place, so any developer can find their way in the code.
- **An API that partners can trust.** Its documentation is generated from the code, and a test makes sure the error codes do not change by accident.
- **Fast, even on busy days.** Long exports run in the background, and a small Rust program puts all the tickets of an order into one PDF.

**The result:** customers of both companies move to one platform made for them, and the code stays easy to change as it grows.

[The full story of the platform](https://denis.guiraudet.fr/work/osmopolis-platform) · [Play with its API](https://denis.guiraudet.fr/projects/osmopolis)<br />
<sub>Osmopolis, founding team, since 2025. TypeScript, Hono, Bun, Zod, MongoDB, BullMQ, Rust, React Native, Tailwind CSS</sub>

<br />

## Tools that help the whole team

<img src="img/tools.webp" width="100%" alt="The rabbit stands by a giant computer and a red toolbox, and says: one command, and everything is up and running." />

Osmopolis is made of several projects that run together. Grandline, our internal tool for developers, starts them all. I started its command line, and I keep adding to it.

- **One command to start.** It downloads the projects, installs the certificates, fills in the settings and starts everything.
- **One command to check a computer.** It looks at everything, from Docker to the phone simulators, and says how to fix what is wrong.
- **A test customer every night.** Automatic tests use all the apps like a real customer. For example, they buy a gift card online, then spend it on an order.

**The result:** a new developer is ready to code after one command, and every morning a report shows that customers can buy.

<sub>Osmopolis, since 2025. Bun, TypeScript, Docker, Playwright, GitHub Actions, VitePress</sub>

<br />

## AI agents, tamed

<img src="img/agents.webp" width="100%" alt="Three robots in a circus ring, one of them jumping through a hoop. The rabbit in front of them says: AI agents are fast. I teach them how we work." />

AI agents write code fast. To write it well, they need to know how our team builds, tests and names things. I teach them.

- **About fifty short guides.** I wrote one for each common task, such as adding a feature, a test or a database change our way. They are called "skills".
- **Tests before trust.** Every bug fix comes with a test that fails on the old code, and agents can run the whole product to check their own work.
- **The same words for everyone.** People and agents share one word list, so they use the same name for the same thing.

**The result:** agents save us time every day, and I still make the architecture decisions.

<sub>Osmopolis, since 2026. Claude Code, agent skills, AGENTS.md, MCP, Playwright</sub>

<br />

## One place to run the platform

<img src="img/control.webp" width="100%" alt="The rabbit stands at a desk full of buttons, in front of three screens, and says: every customer and every payment, at a glance." />

The team needs to see how each customer is doing, and to help them safely. I started our internal admin app, the superadmin, from an empty folder. Today the team runs the platform from it.

- **One page for each customer.** It checks their setup, their data and their sales, and shows what needs attention.
- **The right access for each person.** Permissions are set button by button, and nobody can give more rights than their own role has.
- **The technical side too.** Database changes, background jobs, caches, statistics and the reports of the nightly tests all have their page.

**The result:** everything the team needs to look after its customers is in one place.

<sub>Osmopolis, since 2025. Nuxt, Vue 3, TypeScript, Tailwind CSS, ClickHouse, Storybook</sub>

<br />

## From the code to the servers

<img src="img/servers.webp" width="100%" alt="The rabbit stands by two server racks and a yellow crane that lifts a container, and says: I take my code all the way to the servers." />

Infrastructure is where I am growing now. It started with my team's Docker setup at Guidap, and I keep learning more.

- **For the team:** the Docker setup that developers work in, and the move to Keycloak, for a single login.
- **For releases:** Argo CD at Guidap, then GitHub Actions that prepare the releases of Osmopolis and post their status in Slack.
- **At home:** [a Minecraft server](https://denis.guiraudet.fr/projects/minecraft-server) that one Ansible script installs on an empty machine, and [a media center](https://denis.guiraudet.fr/projects/media-center) that runs with Traefik and Grafana.

**The result:** I can follow a feature from the first idea to the server it runs on.

<sub>Docker, GitHub Actions, Argo CD, Keycloak, Ansible, Traefik, Grafana, Prometheus</sub>

<br />

## A ticket shop and a cash register that work together

<img src="img/shop.webp" width="100%" alt="The rabbit stands by a giant shopping bag and says: one line of code, and any website sells tickets." />

Parks sell tickets on their website and at the counter. At Guidap, I built both: a shop that fits into any website, and a cash register made for speed.

- **Easy to install.** One line of code adds the whole shop to a website, from the catalog to the payment, and it looks right on any site.
- **Ready for the queue.** The cash register takes cards and meal vouchers, gives full or partial refunds, and prints tickets with a barcode.
- **The same orders for both,** so the numbers in the reports always match.

**The result:** a ticket bought online and a ticket bought at the counter work the same way at the entrance, and in every report.

[The full story of the shop](https://denis.guiraudet.fr/work/embeddable-commerce-component) · [The full story of the cash register](https://denis.guiraudet.fr/work/pos-and-payments) · [Try them both](https://denis.guiraudet.fr/projects/guidap)<br />
<sub>Guidap, frontend tech lead, 2021 to 2025. Vue 3, TypeScript, Web Components, Vite, Nx, NestJS, PostgreSQL, Adyen</sub>

<br />

## How I work

- **Specs first.** I write down what the product should do and how its parts fit together, then I split the work into steps that can each go live.
- **Useful tests.** They fail when a feature breaks, and they run on every change.
- **A bit faster each time.** Tests that run on several machines at once, exports that run in the background: the whole team saves time.
- **I review as much as I code.** At Osmopolis, more than 1,000 of my pull requests are merged, and I reviewed more than 1,000 from my teammates.

From my first internship to a founding team: [read my journey](JOURNEY.md).

<br />

## On my own time

<img src="img/park.webp" width="100%" alt="The square of a theme park made of small blocks: a merry-go-round, a crowd, and a roller coaster that starts in the mouth of a giant rabbit. A signpost shows the way to five lands." />

[My website](https://denis.guiraudet.fr) is a set of islands in 3D. You sail from one to the next and try my projects. After the tour, a theme park opens, with an area for each thing I like: World of Warcraft, anime, tabletop RPGs, Counter-Strike, SimCity and Civilization. It is also where I test what AI can do.

<br />

<a href="mailto:denisguiraudet@gmail.com"><img src="img/contact.webp" width="100%" alt="At night, under a lighthouse, the rabbit says: your turn! Write to me." /></a>

A product to build, a question, or the best One Piece arc: [write me an email](mailto:denisguiraudet@gmail.com), or say hello on [LinkedIn](https://www.linkedin.com/in/denis-guiraudet/). My CV is [in English](https://denis.guiraudet.fr/cv) and [in French](https://denis.guiraudet.fr/fr/cv).

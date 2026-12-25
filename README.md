<a href="https://denis.guiraudet.fr">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="img/hero-still.webp" />
    <img src="img/hero.webp" width="100%" alt="Denis Guiraudet, full-stack engineer in Toulouse. A rabbit in a straw hat waves in front of its burrow, on a voxel island. Visit my islands." />
  </picture>
</a>

I build software for escape rooms, karting tracks and adventure parks: bookings, online shops and tills. 8+ years in, now on the founding team at Osmopolis.

Here are three problems from that work, and how I solved them.

<br />

## One platform for two merged products

<img src="img/osmopolis.webp" width="100%" alt="The rabbit sits on a giant calendar and says: two products, and they don't agree on what a booking is." />

**The problem.** Guidap and 4escape merged. Two customer bases had to end up on one platform without losing their history, and the two products disagreed on things as basic as what a booking is. The same API also had to serve a back office, a mobile app, and integrators who cannot read our code.

**How I solved it.** The platform is multi-tenant from its first commit, because adding that later costs far more. For the API, I made one Zod schema do three jobs: check the requests, type the code, and write the documentation. The React Native app is built on that same contract. Then I wrote a CLI that sets up the certificates, the environment and the whole stack.

**What it changed.** When the code and its documentation disagree, the build fails. We find out before an integrator does. A new engineer goes from a fresh clone to a running stack with one command.

[Read the whole story](https://denis.guiraudet.fr/work/osmopolis-platform) · Osmopolis, founding team, since 2025<br />
<sub>TypeScript, Hono, Bun, Zod, MongoDB, React Native, Tailwind CSS, Storybook</sub>

<br />

## A ticket shop that lives in other people's websites

<img src="img/shop.webp" width="100%" alt="The rabbit stands by a shopping bag and says: my checkout, inside a page with someone else's CSS." />

**The problem.** Leisure parks sell most of their tickets on their own website: WordPress, Wix, or something an agency made by hand in 2014. The checkout had to live inside those pages. An iframe would have been the easy way out, but it is awkward on a phone and looks bolted on, right when the visitor decides whether to trust it with a card number.

**How I solved it.** I built the shop as a web component: one script tag, a couple of attributes, and a full Vue 3 application runs inside the page, from the catalog to the payment. Most of the work went into isolating its styles, and I tested it on real client sites, because every surprising bug came from a page we had not written.

**What it changed.** The checkout looks the same whatever CSS it lands in, and the visitor never leaves the page. The same component serves the public and the resellers: prices, permissions and payment terms are configuration, so there is no second codebase to keep in sync.

[Read the whole story](https://denis.guiraudet.fr/work/embeddable-commerce-component) · [Try to break it](https://denis.guiraudet.fr/what-i-built/guidap) · Guidap, frontend tech lead, 2021 to 2025<br />
<sub>Vue 3, TypeScript, Web Components, Vite, Nx, NestJS, PostgreSQL</sub>

<br />

## A till with a queue behind it

<img src="img/till.webp" width="100%" alt="The rabbit stands by a giant cash register and says: there is a queue. It has to be fast, vouchers and all." />

**The problem.** Selling at a counter looks like selling online, and it is not. There is a queue. The staff use the same three screens hundreds of times a day, and work around anything slow. And people pay in ways the web never sees. A separate application would have been faster to ship, but then online and counter sales drift apart, and the reports stop adding up.

**How I solved it.** I kept one order model for the shop and the till, and only let them differ where the counter really does: payment methods, ticket printing, and a screen made for speed. With Adyen, a card that goes through is a week of work. The rest of the year went into refunds, partial refunds and French meal vouchers, so I treated those as normal cases from the start.

**What it changed.** A ticket bought online and one sold at the counter are the same thing when they reach the scanner at the door. Reports, refunds and capacity all read a single definition of an order.

[Read the whole story](https://denis.guiraudet.fr/work/pos-and-payments) · [Serve three customers](https://denis.guiraudet.fr/what-i-built/guidap) · Guidap, frontend tech lead, 2021 to 2025<br />
<sub>Vue 3, TypeScript, NestJS, PostgreSQL, Adyen, Docker</sub>

<br />

## On my own time

<img src="img/home.webp" width="100%" alt="The rabbit stands by a block of grass with servers inside, next to a yellow television." />

**[My website](https://denis.guiraudet.fr)** shows what I do without yet another page to scroll. It is a small sea: you sail a boat from island to island, and you can try my projects when you land. Its voxel engine runs on WebGL 2, and every island is drawn by code. It is also my test bench for what AIs can do, so it often gets replaced by a new one.

**My Minecraft server** goes from a bare OVH machine to a world you can play in with a single Ansible playbook. BlueMap draws that world as a map in the browser, and Uptime Kuma tells me when something is down.

**My media center** is a streaming service that I run myself: Jellyfin plays, Sonarr, Radarr and Bazarr keep films, series and subtitles in order, Traefik gives each service its address, and Grafana shows how it is all doing.

<br />

## How I work

**Specs first.** I draw clean lines between the parts of a system before I write any business logic.

**The process before the bug.** If something slows the team down or breaks silently, I fix the process first. The setup CLI, the shared UI kit and the Docker environments are all that kind of work.

**AI every day, architecture by me.** AI tools multiply what I do. The decisions stay mine.

The rest of the road, from an internship on flight software to a founding team, is in [my journey](JOURNEY.md).

<br />

<a href="mailto:guiraudet@live.fr"><img src="img/contact.webp" width="100%" alt="At night, under a lighthouse, the rabbit says: your turn! Write to me." /></a>

Web architecture, the best One Piece arc, or my WoW main: [write me an email](mailto:guiraudet@live.fr), or find me on [LinkedIn](https://www.linkedin.com/in/denis-guiraudet/). In a hurry? Here is [my CV](https://denis.guiraudet.fr/cv), also [in French](https://denis.guiraudet.fr/fr/cv).

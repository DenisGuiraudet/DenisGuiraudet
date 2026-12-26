<p>
<a href="https://denis.guiraudet.fr">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="img/hero-still.webp" />
    <img src="img/hero.webp" width="100%" alt="Denis Guiraudet, full-stack engineer. A rabbit in a straw hat stands in front of its burrow, on an island made of small blocks. Visit my islands." />
  </picture>
</a>
</p>

I'm a full-stack engineer in Toulouse. I build booking and ticketing software for escape rooms, karting tracks and adventure parks. I joined Guidap in 2018, and today I'm on the founding team of Osmopolis, the platform that came out of its merger with 4escape.

Here are three problems from that work, and how I solved them.

<br />

## One platform for two merged companies

<img src="img/osmopolis.webp" width="100%" alt="The rabbit stands by a giant calendar and says: two products, and they don't agree on what a booking is." />

Guidap takes bookings for canoe trips and treetop parks, 4escape for escape rooms. After the merger, both had to end up on one platform, without any customer losing their history.

- **Room for both from the first commit,** because adding it later costs far more.
- **An API that partners can trust:** its documentation comes out of the code, so it never goes out of date.
- **A mobile app** in React Native, next to the web back office.

Today, customers of both products move to a platform that was designed for them, and a new engineer has it running with one command.

[The full story of the platform](https://denis.guiraudet.fr/work/osmopolis-platform) · [Change one field and see what breaks](https://denis.guiraudet.fr/what-i-built/osmopolis)<br />
<sub>Osmopolis, since 2025. TypeScript, Hono, Bun, Zod, MongoDB, React Native, Tailwind CSS, Storybook</sub>

<br />

## A ticket shop inside other people's websites

<img src="img/shop.webp" width="100%" alt="The rabbit stands by a giant shopping bag and says: my ticket shop, in a page with someone else's CSS." />

Parks sell their tickets on their own websites: WordPress, Wix, or something an agency made by hand in 2014. The checkout had to live in those pages, and an iframe looks bolted on, right when the visitor decides whether to trust it with a card number.

- **One script tag:** a whole Vue 3 application runs in the page, from the catalog to the payment.
- **Styles sealed off** from the page, and tested on real client sites, where every surprising bug came from.
- **One shop for the public and for resellers:** prices, permissions and payment terms are settings.

Today, the shop looks the same whatever page it lands in, and the visitor never leaves it.

[The full story of the shop](https://denis.guiraudet.fr/work/embeddable-commerce-component) · [Try to break it](https://denis.guiraudet.fr/what-i-built/guidap)<br />
<sub>Guidap, frontend tech lead, 2021 to 2025. Vue 3, TypeScript, Web Components, Vite, Nx, NestJS, PostgreSQL</sub>

<br />

## A till with a queue behind it

<img src="img/till.webp" width="100%" alt="The rabbit stands by a giant cash register and says: there is a queue. It has to be fast, vouchers and all." />

At a counter, the staff use the same three screens hundreds of times a day, and work around anything slow. A separate application would have shipped sooner, but then online and counter sales drift apart, and the reports stop adding up.

- **One order model** behind the shop and the till.
- **Refunds, partial refunds and meal vouchers** as normal cases, from the start. Cards go through Adyen.
- **A screen made for speed,** and tickets with a barcode.

Today, a ticket bought online and one sold at the counter are the same thing at the gate.

[The full story of the till](https://denis.guiraudet.fr/work/pos-and-payments) · [Serve three customers](https://denis.guiraudet.fr/what-i-built/guidap)<br />
<sub>Guidap, frontend tech lead, 2021 to 2025. Vue 3, TypeScript, NestJS, PostgreSQL, Adyen, Docker</sub>

<br />

## On my own time

<img src="img/park.webp" width="100%" alt="The square of a theme park made of small blocks: a merry-go-round, a crowd, and a roller coaster that starts in the mouth of a giant rabbit. A signpost shows the way to five lands." />

- **[My website](https://denis.guiraudet.fr)** is a small sea: you sail from island to island, and try my projects when you land. Finish the tour, and a theme park comes up, with a land for each thing I like: World of Warcraft, anime, tabletop RPGs, Counter-Strike, SimCity and Civilization. It's also where I test what AI can do, so it gets replaced often.
- **[My Minecraft server](https://denis.guiraudet.fr/what-i-built/minecraft-server)** goes from a bare machine to a playable world with one Ansible playbook.
- **[My media center](https://denis.guiraudet.fr/what-i-built/media-center)** is my own streaming service: Jellyfin plays, Sonarr and Radarr tidy the shelves, Grafana tells me how it is doing.

<br />

## How I work

- **Specs first.** I settle how the parts fit together before I write any business logic.
- **AI every day.** It speeds me up. The architecture stays my call.
- **Easy to pick up.** Clean code, solid CI/CD, and nothing that slows down the next developer.

The rest of the road, from an internship on flight software to a founding team, is in [my journey](JOURNEY.md).

<br />

<a href="mailto:guiraudet@live.fr"><img src="img/contact.webp" width="100%" alt="At night, under a lighthouse, the rabbit says: your turn! Write to me." /></a>

Web architecture, the best One Piece arc, or my WoW main: [write me an email](mailto:guiraudet@live.fr), or find me on [LinkedIn](https://www.linkedin.com/in/denis-guiraudet/). In a hurry? Here is [my CV](https://denis.guiraudet.fr/cv), also [in French](https://denis.guiraudet.fr/fr/cv).

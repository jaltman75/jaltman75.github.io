# Science Interactives

Grade 8 science interactives, published with GitHub Pages at **https://jaltman75.github.io**

## How it's organized

- `index.html` is the homepage. It shows the **Today** card, a search box, and a card for every interactive grouped by subject. You don't need to edit it.
- `interactives.js` is **the only file you edit** to change the homepage.
- `interactives/` holds the interactives themselves, one `.html` file each.

## Change today's interactive

Open `interactives.js`, click the pencil icon, and change the id on this line:

```js
const TODAY = "electromagnet-lab";
```

Use `""` to hide the Today card.

## Add a new interactive

1. Upload the `.html` file into the `interactives` folder.
2. In `interactives.js`, copy one block and paste it at the top of the list:

```js
  {
    id: "moon-phases",
    title: "Moon Phases",
    subject: "astronomy",
    file: "interactives/moon-phases.html",
    description: "One or two sentences students will see on the card.",
    added: "2026-12-15"
  },
```

The `subject` must be one of: `forces-motion`, `astronomy`, `magnetism`, `cells`, `genetics`, `reproduction`, `ecology`, `evolution`.

Cards added in the last 10 days show a **New** badge. Each subject only appears on the homepage once it has at least one interactive.

Direct links to a subject also work, for example `https://jaltman75.github.io/#astronomy`.

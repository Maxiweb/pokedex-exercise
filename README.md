# Pokédex exercise

Build a small web app that pulls data from the free, public [PokéAPI](https://pokeapi.co/) and lets someone browse and look up Pokémon.

## Timings

Spend about **As long or as little as you want** on it. It doesn't need to be finished. It's fine to stop and note what you'd do next.

## What to build

### Must have

1. **A list of Pokémon.** Show the first 20, with each Pokémon's name and picture.
2. **Pagination.** "Next" and "Previous" buttons, or "Load more", to page through the rest.
3. **A detail view.** Clicking a Pokémon shows:
   - its name, number and picture
   - its type or types (for example Grass, Poison)
   - its height and weight, in units a person would understand (see the note below)
   - its base stats (HP, Attack, Defense and so on)
4. **Search.** Type a name, such as `pikachu`, and go straight to that Pokémon. Show a friendly message if it doesn't exist.
5. **Loading and error states.** Show something sensible while data is loading, and if a request fails.
6. **A README** saying how to install and run your app.

### Nice to have (pick any, or none)

- Filter the list by type
- Show the base stats as bars instead of plain numbers
- Avoid fetching the same Pokémon twice (caching)
- Tests
- Works well on a phone
- Deployed somewhere it can be opened, such as Vercel, Netlify or GitHub Pages
- Anything else you think would make it better

## The API

No sign-up or API key is needed. Useful endpoints:

| What | Request |
| --- | --- |
| A page of Pokémon | `GET https://pokeapi.co/api/v2/pokemon?limit=20&offset=0` |
| One Pokémon by name or number | `GET https://pokeapi.co/api/v2/pokemon/pikachu` or `/pokemon/25` |
| All Pokémon of one type | `GET https://pokeapi.co/api/v2/type/fire` |

Things worth knowing:

- The list endpoint only returns a name and a URL for each Pokémon. You'll need to work out how to get the pictures.
- `height` is in **decimetres** and `weight` is in **hectograms**. Pikachu is `height: 4` and `weight: 60`, which is 0.4 m and 6.0 kg.
- Pictures are under `sprites.front_default`, or `sprites.other["official-artwork"].front_default` for bigger ones.
- The API is free and run by volunteers, so please don't send thousands of requests in a loop.

Full docs: https://pokeapi.co/docs/v2

## Tech

- **React and TypeScript** preferred. Any other language or framework is fine if you're more comfortable with it.
- Use any libraries you like.
- **AI tools are allowed.** Make sure you understand and can explain every line of your code.

## How to submit

1. Create your own **public** GitHub repository for your code. Don't open a pull request against this repository.
2. Commit as you go rather than in one big commit.
3. Share the link to your repository (and the live link, if you deployed it).

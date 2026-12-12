# Showcase: spec (DRAFT, not yet approved)

## §1 Goal
One public page linking to everything Jordan has built and will build. Hosted on Netlify from this repo.

## §2 What is listed (proposed)
| Project | Links |
| --- | --- |
| My Brain | https://myadhdbrain.netlify.app, repo |
| Catacombs of Despair | https://catacombsofdespair.netlify.app |
| Worst Games | https://worst-games.netlify.app |
| Grid Explorer (D&D tool) | https://github.com/blargoflatsome/grid-explorer (its README covers install and use) |

- Cards are grouped: Apps, Games, D&D tools.
- Adding a project means adding one entry to a single data file.

## §3 Look
Follows the [Brand breakdown](https://claude.ai/artifact/G8TooDn18TWU57zw5rYsqH) (Jordan's private doc).

- Background `#14181d`, accent `#8FB5D3` for everything clickable.
- Each card carries its project's colour. These are still suggestions: Catacombs and D&D tools `#E0A04A`, Worst Games `#FF4FA3` or `#B6E61E`, My Brain none.
- Dark only. The brand doc allows an optional light mode; the coding rules forbid one.
- Voice: gentle, self-aware, never salesy.

## §4 Support
A Ko-fi tip link (one-time tips). Not shown until Jordan provides the link.

## §5 Stack and standards
- The wiki's coding rules: Vue, TypeScript, Tailwind, Vitest, Playwright. GitHub and Netlify.
- Lint as My Brain does: ESLint (Vue recommended, TypeScript recommended, template before script), `jscpd` with threshold 0, `--max-warnings 0`. My Brain's app-specific rules are left out.

## §6 Open questions
1. Is the list in §2 right? Should `fourshame`, `despair`, `urroth` or jordanbuermann.com be on it?
2. Worst Games colour: pink or lime?
3. Site name, Netlify address and headline. The brand doc offers "Things I made, things I shouldn't have made, and things I haven't made yet."
4. A footer credit like My Brain's? A licence file?

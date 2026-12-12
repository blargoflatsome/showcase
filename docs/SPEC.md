# Showcase: spec

## Goal
A static site that people can find through search. It shows what Jordan has built, links to each project's repo, explains what each tool does and how to use it, and offers free D&D maps.

**Site Name:** TBD
**URL:** TBD
**Headline:** TBD

## Projects to showcase
| Project | Group | Repo |
| --- | --- | --- |
| My Brain | Apps | https://github.com/blargoflatsome/myBrain |
| Worst Games | Games | https://worst-games.netlify.app |
| Grid Explorer | D&D tools | https://github.com/blargoflatsome/grid-explorer |

- Each project has its own page: what it does, how to use it, screenshots and the repo link if it is a tool, or A link to the website if it's a website like Worst Games. When in doubt, ask.
- A home page lists a card for each project.
- Adding a project means adding one Markdown file and its screenshots.

## About Me
A page that says a little about me and why I've built these tools and this showcase of them. The fact that I used AI as a tool should be very clear.

## Search SEO
- Every page is generated as HTML at build time, with its own address, title and description.
- Sitemap, `robots.txt`, canonical addresses, link previews and structured data.
- Images have alt text and are resized and compressed.
- Choose the final address before launch.

## Look
Follows Mentok's brand page (`rules/brand.md`).

## Support
A Ko-fi tip link (one-time tips). Not shown until Jordan provides the link.

## Stack and standards
- Nuxt, generated as a static site, with TypeScript and Tailwind.
- Nuxt Content for the write-ups, Nuxt Image for screenshots and previews, Nuxt SEO.
- Skip Vitest and Playwright, as that is overkill for a basic site like this.
- Lint: ESLint (Vue recommended, TypeScript recommended, template before script)

## Footer Credit
Conceived of by Jordan Buermann 
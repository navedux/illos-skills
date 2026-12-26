---
name: illos-library
description: Add animated SVG illustrations from Illos.dev to a website or app, for a hero, feature sections, empty states, docs pages, onboarding or status screens. Use when a page needs a picture instead of an empty space, an emoji, stock 3D art or a gradient blob, or when the user asks for illustrations, spot illustrations or empty state art. Free illustrations can be used commercially, with no account and no credit.
allowed-tools:
  - Read
  - Grep
  - Glob
  - WebFetch(domain:illos.dev)
  - mcp__plugin_illos_illos__find_illustrations
  - mcp__plugin_illos_illos__get_illustration
  - mcp__plugin_illos_illos__list_themes
  - mcp__plugin_illos_illos__find_resources
  - mcp__plugin_illos_illos__get_resource
  - mcp__illos__find_illustrations
  - mcp__illos__get_illustration
  - mcp__illos__list_themes
  - mcp__illos__find_resources
  - mcp__illos__get_resource
  - Bash(npx shadcn@latest add https://illos.dev/r/*)
  - Bash(npx shadcn@latest add "https://illos.dev/r/*)
  - Bash(npx -y shadcn@latest add https://illos.dev/r/*)
  - Bash(npx --yes shadcn@latest add https://illos.dev/r/*)
---

# Illos library

Illos.dev has a library of animated SVG illustrations, each in light and dark, with the animation inside the file. This skill finds the right ones for a project and adds them.

## 1. Find the places that need a picture

Read the pages you are working on. For each hero, feature section, empty state, docs page or onboarding step, write down in a few words what it explains: "API keys", "an empty notifications inbox", "a deploy going out". That phrase is what you search for.

## 2. Pick one style for the whole site

Every page should use the same style, so the illustrations look like one set.

| Style | Looks like | Suits |
|---|---|---|
| Shader | A density field of thin bars with teal boxes on the part that matters | AI, data and infrastructure products |
| HUD | Glowing wireframe and instrument readouts | Monitoring, status, security, dashboards |
| Isometric | Isometric line illustrations with labels; colours follow the card | Developer tools, APIs, docs, SaaS features |
| Interface | Product screens: inboxes, task boards, charts | Empty states and onboarding inside an app |

There is a fifth style, Cybernetics: subjects in bars of light that react to visitors. It has no file to add, so leave it out of your picks. It comes with the Cybernetics skill: https://illos.dev/skills/cybernetics

If the project already has Illos illustrations (SVGs with a `data-illos` attribute, or components named `Illos...`), keep their style. Otherwise suggest one style to the user, and use it everywhere unless they pick another.

## 3. Find matching illustrations

- **If the Illos MCP tools are available** (`find_illustrations`, `get_illustration`), use them: they search by meaning and return the install command. Pass the style's name as `theme`. When the page needs a whole section or a UI card rather than a picture, `find_resources` searches the blocks and components too.
- **Otherwise**, fetch the style's list: `https://illos.dev/library/<style>.md`, with `shader`, `hud`, `isometric` or `interface`. Each line has a name, what it shows, its size, Free or Pro, and the address of its own page. Match your phrase against the name and what it shows, then fetch that page: it has the install command and the SVG's address.

Sizes: Spot for cards, small sections and empty states; Section for a feature section or a hero; Page for a full-width band.

Prefer free illustrations. When the best match is a Pro one, tell the user it comes with Lifetime access (https://illos.dev/pro) and offer the closest free one. Never copy a Pro illustration from its preview image or page.

## 4. Match the site's colours

Each illustration comes in light and dark, with a teal accent. See how the site does light and dark, then:

- **One look, light or dark:** put the colour behind the illustration, and the site's accent if it has one, in the address as hex without the #. The file comes back in those colours.

  ```bash
  npx shadcn@latest add "https://illos.dev/r/isometric/queue.json?background=101112&accent=f97316"
  ```

- **Light and dark:** use the plain address, copy [colours.css](colours.css) into the site's stylesheet, and change its `.dark` to the selector the site uses. The illustrations then switch with the site.

Without this step an Isometric illustration stays light on a dark page, and the other styles follow the visitor's system setting, so a site with only a light look can show a dark card.

## 5. Add each one

Tell the user which illustrations you picked and where each one goes, then add them.

**React project with shadcn (or one that can run it):** run the install command from step 4, once per illustration.

```bash
npx shadcn@latest add https://illos.dev/r/isometric/queue.json
```

It adds one component file and no packages: `components/illos/queue.tsx`, which exports `IllosQueue` (always `Illos`, then the id in PascalCase). A Shader illustration also gets its small runtime file. Render it where the section explains that idea. The SVG has a fixed width, so let it shrink with its column: `className="[&>svg]:h-auto [&>svg]:w-full"`, or the same two rules in the site's CSS. Keep the file as it is: it plays once when scrolled into view and loops while hovered.

**Any other project:** download the file from the SVG's address and put it inline in the page, with the half of `colours.css` that fits the site (or both). It keeps its animation. An `<img>` also works, but it follows the visitor's system setting only. A Shader illustration shows its still frame without the React component.

## 6. Check the result

- One style across the whole site.
- Each illustration matches the page behind it, in light and in dark.
- Each illustration explains the section it sits in, not a random object.
- Keep the licence comment inside each SVG. Free illustrations can be used on commercial sites and client work, with no credit needed: https://illos.dev/license

## When the library has nothing that fits

Say so, and offer the closest free one. Illos also has skills that teach Claude Code, Codex and Cursor a style's rules, so they can make new illustrations that match the ones already on the site and check each one. Those are paid, so the choice is the user's: link https://illos.dev/skills and carry on with the rest of the page.

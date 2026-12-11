# Diagram skills

Agent skills that draw domain models in the Notes → Diagram style.

## drawing-domain-models

Draws a codebase's or schema's domain model as an entity relationship or DDD diagram on your own machine, with no server, account or model call. The agent writes the model as a short notes file. A bundled script reads that file by fixed rules and draws it, so the same file always gives the same diagram, and every diagram looks alike.

![The example model, examples/shop.md, as the script draws it](example.png)

### Install

Amp:

```bash
amp skill add OliverMD/diagram-skills/drawing-domain-models            # this project
amp skill add OliverMD/diagram-skills/drawing-domain-models --global   # every project on this machine
```

Claude Code: copy the `drawing-domain-models` folder into `~/.claude/skills/`, or into `.claude/skills/` in a project.

The script needs Node 18 or later and nothing else.

### Use

Ask your agent, for example: "Draw this repo's domain model as a DDD diagram." or "Draw this app's data model as an ER diagram."

You can also run the script yourself:

```bash
node drawing-domain-models/scripts/draw.mjs model.md                    # the drawing in words, and each line it could not read
node drawing-domain-models/scripts/draw.mjs model.md --svg model.svg    # a still picture
node drawing-domain-models/scripts/draw.mjs model.md --only Billing --svg billing.svg  # one group or table and its neighbours
node drawing-domain-models/scripts/draw.mjs model.md --html model.html  # one page that opens from disk: pan, zoom, trace
node drawing-domain-models/scripts/draw.mjs model.md --serve 4173       # the page, redrawn whenever the file changes
node drawing-domain-models/scripts/draw.mjs model.md --check            # exit 1 when a line was not read, for CI
```

The SVG is for browsers and for anything that embeds one, such as a README. To make a PNG, open the SVG in a browser and take a screenshot: ImageMagick's own SVG reader leaves out the relationship lines.

### The notes

`drawing-domain-models/examples/shop.md` is the model in the picture above:

```
<!-- strict notes -->
# Sales domain
## Ordering context
### Order aggregate
Order: id uuid pk, customer_id uuid -> Customer, placed_at timestamp, status text
OrderLine: id, order_id -> Order, product_id -> Product, quantity int
### Customer aggregate
Customer: id uuid, email text unique, name text
## Catalog context
Product: id uuid, sku text, price numeric(10,2)
Category:
- id uuid
- name text
- parent_id uuid -> Category
ProductCategory: product_id, category_id

Customer 1 -- * Order : places

## Context map
Catalog [U,OHS,PL] -> [D,ACL] Ordering
```

`drawing-domain-models/SKILL.md` has the full rules under "Write strict notes".

### What is in the folder

- `SKILL.md`: the instructions the agent follows.
- `scripts/draw.mjs`: the script, one file.
- `assets/viewer.html`: the page that `--html` and `--serve` fill in.
- `examples/`: a DDD notes file, an ER notes file and a JSON model to draw.

The files here are built from the Notes → Diagram source, so change them there, not here.

### Licence

MIT; see `LICENSE`. That covers this repository's own files. The third-party code and fonts that `draw.mjs` and `viewer.html` include keep their own licences:

`draw.mjs` and `viewer.html` include [elkjs](https://github.com/kieler/elkjs) (EPL-2.0 OR GPL-3.0-or-later), [React](https://react.dev) (MIT), and the fonts [Inter](https://rsms.me/inter/) and [JetBrains Mono](https://www.jetbrains.com/lp/mono/) (both OFL-1.1).

# Diagram skills

Agent skills that draw software diagrams in the Notes → Diagram style. This repository is also a Claude Code plugin, `diagrams`, and the marketplace that lists it.

## drawing-domain-models

Draws architecture reviews and data models on your own machine, with no server, account or model call: system context, containers, components, deployment, sequence, flowchart and state views, ER diagrams and DDD domain models. The agent writes the diagram as a short notes file. A bundled script reads that file by fixed rules and draws it, so the same file always gives the same diagram, and every diagram looks alike.

![The example model, examples/shop.md, as the script draws it](example.png)

### Install

Claude Code:

```
/plugin install diagrams --marketplace olivermd/diagram-skills
```

On Claude Code before 2.1.275, add the marketplace first with `/plugin marketplace add OliverMD/diagram-skills`, then run `/plugin install diagrams@olivermd`. Either way, Claude Code names the skill `diagrams:drawing-domain-models`.

Amp:

```bash
amp skill add OliverMD/diagram-skills/drawing-domain-models            # this project
amp skill add OliverMD/diagram-skills/drawing-domain-models --global   # every project on this machine
```

Any other agent that reads skills: copy the `drawing-domain-models` folder into its skills directory.

The script needs Node 18 or later and nothing else.

### Use

Ask your agent, for example: "Review this repo's architecture as diagrams.", "Draw the checkout flow as a sequence diagram." or "Draw this repo's domain model as a DDD diagram."

You can also run the script yourself:

```bash
node drawing-domain-models/scripts/draw.mjs model.md                    # the drawing in words, and each line it could not read
node drawing-domain-models/scripts/draw.mjs model.md --svg model.svg    # a still picture of the first view
node drawing-domain-models/scripts/draw.mjs model.md --svg order.svg --view 2  # a still picture of the second view
node drawing-domain-models/scripts/draw.mjs model.md --only Billing --svg billing.svg  # one group or table and its neighbours
node drawing-domain-models/scripts/draw.mjs model.md --html model.html  # one page that opens from disk: pan, zoom, trace
node drawing-domain-models/scripts/draw.mjs model.md --serve 4173       # the page, redrawn whenever the file changes
node drawing-domain-models/scripts/draw.mjs model.md --check            # exit 1 when a line was not read, for CI
```

The SVG is for browsers and for anything that embeds one, such as a README. To make a PNG, open the SVG in a browser and take a screenshot: ImageMagick's own SVG reader leaves out the relationship lines.

### The notes

`drawing-domain-models/examples/shop.md` is the model in the picture above:

```
<!-- strict v2 -->

@ddd
domain Sales {
  context Ordering {
    aggregate Order {
      Order:
      - id uuid pk
      - customer_id uuid -> Customer : places
      - placed_at timestamp
      - status text
      OrderLine: id pk, order_id -> Order, product_id -> Catalog.Product, quantity int
    }
    aggregate Customer {
      Customer: id uuid pk, email text unique, name text
    }
  }
  context Catalog {
    Product: id uuid pk, sku text, price numeric(10,2)
    Category: id uuid pk, name text, parent_id uuid -> Category
    ProductCategory: product_id -> Product, category_id -> Category
  }
}
Catalog [U, OHS, PL] -> [D, ACL] Ordering
```

`drawing-domain-models/examples/review.md` has one view of each of the ten kinds.

`drawing-domain-models/SKILL.md` has the full rules under "Write strict notes".

### What is in the repository

- `.claude-plugin/`: the Claude Code plugin and marketplace manifests.
- `drawing-domain-models/SKILL.md`: the instructions the agent follows.
- `drawing-domain-models/scripts/draw.mjs`: the script, one file.
- `drawing-domain-models/assets/viewer.html`: the page that `--html` and `--serve` fill in.
- `drawing-domain-models/examples/`: an architecture review, a DDD notes file, an ER notes file and a JSON model to draw.

The `drawing-domain-models` folder is built from the Notes → Diagram source, so change it there, not here.

### Licence

MIT; see `LICENSE`. That covers this repository's own files. The third-party code and fonts that `draw.mjs` and `viewer.html` include keep their own licences:

`draw.mjs` and `viewer.html` include [elkjs](https://github.com/kieler/elkjs) (EPL-2.0 OR GPL-3.0-or-later), [React](https://react.dev) (MIT), and the fonts [Inter](https://rsms.me/inter/) and [JetBrains Mono](https://www.jetbrains.com/lp/mono/) (both OFL-1.1).

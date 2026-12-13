---
name: drawing-domain-models
description: "Draws software diagrams from code, schemas or a design as local strict notes, an interactive offline presentation or SVG. Use for an architecture review, system context, services, containers, components, deployment, sequence, flowchart, state machine, ER diagram, domain model, entities, aggregates or bounded contexts. For a shared Notes → Diagram link ending in /d/<id> use diagramming-domain-models instead."
---

# Drawing software diagrams offline

Write strict v2 Markdown (first line `<!-- strict v2 -->`) and run `scripts/draw.mjs` in this skill's directory. It draws the same views as Notes → Diagram, with Node 18 or later and no dependencies, server or Jev. Use the script for every view instead of writing SVG, HTML or Mermaid yourself.

For software diagrams, default to `docs/architecture.md`. See `examples/review.md` for all ten view kinds. For an architecture review, start with an overview and follow one concrete path through the system. For a single data model, default to `docs/domain-model.md` and see `examples/shop.md` (DDD) or `examples/er.md` (ER). Keep an existing file's declaration and any unrelated views. A file in the older `<!-- strict notes -->` or `<!-- strict architecture -->` grammar still draws; keep its grammar unless the person asks you to rewrite it as v2.

## Steps

1. Ground the elements as described below. For data models, mark each field you will draw differently or leave out in the ledger. Step 7 reports every mark.
2. Write the requested file using the forms under "Write strict notes". Run the bundled script, which is minified, rather than searching it for rules.
3. Run `node <this skill's directory>/scripts/draw.mjs <notes file> --check`. Read the whole output without a pipe: the script prints the drawing in words, then any `Not drawn` errors and `Warnings, still drawn`. A pipe can hide the failure status.
4. Fix every error and resolve or explain each warning, then check again. Compare each view with the evidence: names, links, direction, branch labels, message order, group membership and context roles. Add `-> Table` only to fields the ledger confirms are references.
5. **Create an interactive preview in this turn.** Check which preview tools the environment provides. Use an available tool to open the diagram for the person, even if they also asked for an SVG, unless they explicitly ask to skip the preview.
   - If the preview tool can expose a server, run `scripts/draw.mjs` on the notes with `--serve <port>` under that tool so the diagram redraws when the file changes. In an Amp orb, use `amp orb service start <name> --command 'node <draw.mjs path> <notes path> --serve "$PORT"' --portal`. Open the returned portal URL and check that it draws the diagram. Leave the service running and give the person that URL, never the orb's localhost address.
   - For offline use or when there is no server preview, generate `--html <file>` and give the person the file to open in a browser. It embeds all views. They can edit the copy, save Markdown, present and export PNG, SVG, PowerPoint or PDF. The live preview follows edits on disk instead. Keep generated HTML out of the repository unless requested.
6. Generate any requested exports in addition to the preview. `--svg docs/diagram.svg` draws the first view with embedded fonts. Add `--view 2` to draw the second view instead, or `--plain-fonts` for system fonts. Use a browser to inspect an SVG: ImageMagick's SVG reader leaves out relationship lines.
   A large model, about 25 tables or more, is too dense to read as one picture. Lead with the interactive preview, and export an overview of the whole model with `--svg` plus one still per group with `--only <group> --svg <file>`, such as `--only Billing --svg docs/billing.svg`. When the ledger justifies no groups, make one still per table that many lines meet instead. `--only` takes a group or table named as the notes name it and draws it in full with every table one relationship away and the relationships that touch it; relationships between two of those neighbouring tables are left out.
7. Lead with the working preview link or interactive HTML. Give the files, the views or counts the script printed, the code behind each context link and any uncertainties. For data models, list every judgement call from the ledger:
   - Each type you left out, and why.
   - Each link you inferred rather than read.
   - Each type drawn other than as the code defines it: several types merged into one table, one type split into several, or a wrapper type drawn as a relationship.
   - Each field of a type you drew that the notes do not have as the code declares it: left out, moved to another table, merged with another field, replaced by the fields of the type it holds, reduced (such as a map drawn without its key), added from somewhere else (such as a storage column), or renamed. Name the type, the field as the code writes it, and what the notes have instead, such as "`version` is on each of `AvailableBook`, `BookOnHold` and `CheckedOutBook`; the notes have it once, on `Book`". Fields that one reason covers, such as the surrogate `id` of every storage table, can share an item that names each of them.

   A category such as "infrastructure left out" does not count as a judgement call, and neither does a reason written only in the ledger or in a comment in the notes: the person reads your answer, not those.

`--er` hides groups in single-model files only. `--tables` draws every join table as a box. `--only` applies to a data view. `--check` exits 1 when a line was not drawn, for CI; warnings do not fail it.

When a program produces the model, such as a script that reads a database schema, have it write `model.json` instead and draw that the same way: `{"entities": [{"name": "Order", "fields": [{"name": "id", "type": "uuid", "pk": true}]}], "relationships": [{"from": "Order", "to": "Customer", "fromCard": "many", "toCard": "one", "via": "customer_id"}], "groups": [{"kind": "context", "name": "Ordering", "members": ["Order"], "groups": []}], "contextLinks": []}`.

## Ground every element in the code

For an architecture view, trace the requested path through callers, handlers, configuration and storage. Record where you found each participant, boundary and connection. A service in the same deployment is not evidence of a call. Follow actual message order, directions, branch conditions and retries. For a proposed design, use the person's stated requirements and distinguish proposals from what runs today.

For a data or domain model, make a ledger in your scratch notes with one line per element and the code that justifies it:

- A table is a type the code defines and keeps, with its file, such as `Order` in `src/orders/order.ts`. Kept means stored, or held in state between calls.
- A field is a property of that type.
- A relationship is a field or parameter in the code that holds or names the other element, such as `Order.customerId` or `Order.lines`. Write a field that names the other element as that field: `Order: id, customer_id`. Write a collection whose items hold no reference back, such as `Order.lines: OrderLine[]`, as a stated relationship, `Order 1 -- * OrderLine : lines`, and add no key to `OrderLine`.
- A group (domain, bounded context, aggregate) is a boundary you can point at: an aggregate is a type that enforces rules over the types inside it and is saved as one unit; a bounded context owns its own vocabulary and model.
- A context link (how two bounded contexts relate) is code in one context that calls or imports the other's interface. The code decides the pattern and roles:
  - Upstream/downstream: the downstream context uses what the upstream one offers; the upstream context never imports the downstream one.
  - Open host service (OHS) and published language (PL), upstream: a public API or a documented shared format other contexts read.
  - Anticorruption layer (ACL), downstream: a function or module that translates the upstream model into the downstream one's own types, such as a `toReading(diagram)`.
  - Conformist (CF), downstream: it uses the upstream types as they are, with no translation.
  - Customer/supplier: the supplier changes its interface for the customer's needs. Only claim it when the code or its history shows that.
  - Shared kernel: types both contexts import from one shared module.
  - Partnership and separate ways are decisions about teams, not code. Draw them only when the person or the repository's docs state them.

Choose the kind of diagram from the request. When the person asks for an ER diagram, a data model, a schema or the tables, draw tables and relationships only: no `domain`, `context` or `aggregate` headings and no context map, even when the code is split into apps or modules. Put where a table lives in a comment line, `<!-- accounts app -->`, and use `@er` rather than `@ddd`. Draw groups and context links only when the person asks for a domain model, DDD, bounded contexts or aggregates.

Draw only what the ledger justifies. When a type is linked to nothing in the code, leave its table unconnected. Never add an id or foreign key to connect a table, to keep a chain intact after removing tables from it, or to make the picture read better. A DDD rule such as "reference other aggregates by id" says how to draw a reference the code has, not that one should exist.

A foreign key between tables in two contexts is not a context link, and a context link is not a reason to add one.

Mistakes this rule comes from: a `room_id` added to a `Diagram` table so it was not left alone, when the code built each diagram from its text alone; and a chain of `request_id` and `tab_id` keys that no type in the code held.

## Model the domain, not the module list

When asked for a domain model or for DDD, the code's types grouped by folder are not one. Leave these out of the notes:

- Adapters to outside systems (an SDK client, a queue, storage), which are not bounded contexts.
- Presentation state (view models, layout, UI sessions).
- Pipeline scratch data with no lifecycle of its own.
- Messages, commands, the results a function returns, and interfaces that only have methods: nothing keeps them.
- Value objects: immutable values identified by their content. Draw them as tables only when the reader needs their fields, and put them inside the aggregate that holds them.

In your answer, list every judgement call: the types you left out and why, the links you inferred rather than read, and every naming or modelling choice the code did not make for you, such as several types drawn as one table, one type split into several, or a name written other than the code writes it.

## Write strict notes

Code reads strict notes without Jev. Write new notes in the unified v2 grammar: the first line is `<!-- strict v2 -->`, and each `@` heading starts a view in presentation order. Give each view a title and optionally one takeaway on a line starting with `>`. Use just the views the person needs; a single diagram is a one-view document.

Older notes that start with `<!-- strict architecture -->` or `<!-- strict notes -->` still draw. Keep their declaration and grammar when you edit them. The person can rewrite them as v2 with **Upgrade to v2**, which keeps comment lines.

Comments are whole lines that start with `//` or `<!--`, in every view. A `//` inside a line is text, so `PUT //bucket/key` is a label. `#` is never a comment or heading. Put a name in backticks when it holds an arrow, `:`, `[`, `{` or a backtick: `` `A -> B` `` or ` ``Tick`s`` `.

### Software views

```text
<!-- strict v2 -->
@system Checkout
> The API saves each order before it sends a receipt.
app Web [React]
external Payments
boundary Shop {
  api Checkout [Go]
  database Orders [PostgreSQL]
}
Web -> Checkout: HTTPS
Checkout -> Payments: Authorise card
Checkout -> Orders: SQL

@containers After payment
boundary Shop {
  Checkout
  queue Dispatch [SQS]
}
Checkout ~> Dispatch: Order paid

@sequence Place an order
Web -> Checkout: Submit
Checkout -> Orders: Insert
Orders --> Checkout: Saved
Checkout --> Web: Receipt

@state Order lifecycle
start Pending
end Shipped
end Cancelled
Pending -> Shipped: Dispatch
Pending -> Cancelled: Decline
```

- Choose `@context` for people and systems, `@system` for dependencies, `@containers` for applications and stores, `@components` for internals or `@deployment` for infrastructure. These map views group elements with `boundary`, `region`, `zone` or `cluster` `Name {`, closed by `}` on its own line, at most six levels deep. Use `direction down` for a vertical map.
- In a map view, declare every element before an arrow names it: `kind Name [technology]: detail`, with technology and detail optional. Kinds: `person`, `system`, `external`, `app`, `service`, `api`, `component`, `worker`, `function`, `gateway`, `server`, `database`, `cache`, `storage`, `queue`. An arrow to an undeclared name is an error, so a typo is reported rather than drawn. Give a name one kind in every view; its technology and detail carry over wherever its declarations agree.
- Inside a boundary, a bare name on its own line places an element declared in another map view, as `Checkout` above.
- Arrows: `->` call, `~>` event, `-->` reply, `<->` two-way, always written left to right. `A -> B -> C` is two connections and takes no label; write a labelled hop on its own line.
- In `@sequence`, write one message per line in time order, without boundaries or `direction`. Names need no declaration and reuse the maps' declarations; a name no map declares is a warning when the document has maps. First mention sets column order; `participant Name` lines before the messages set it explicitly.
- In `@flow`, declare `start`, `decision` and `end` steps; other names in arrows are ordinary steps. Label each branch of a decision, e.g. `Approved? -> Ship: Yes`. In `@state`, declare one `start` and any `end` states, and label each transition with its trigger. Both use `->` only, and nothing leaves an `end`. A state with no way out, such as a misspelt target, is a warning.

### Data and domain views

`@er` draws tables and relationships; `@ddd` also draws domains, bounded contexts, aggregates and context links.

```text
<!-- strict v2 -->
@ddd Sales
domain Sales {
  context Ordering {
    Customer: id uuid pk, email text unique, name text
    aggregate Order {
      Order: id uuid pk, customer_id uuid -> Customer, placed_at timestamp, status text
      OrderLine:
      - id pk
      - order_id -> Order : lines
      - product_id -> Catalog.Product
      - quantity int
    }
  }
  context Catalog {
    Product: id uuid pk, sku text unique, price numeric(10,2)
    Category:
    - id uuid pk
    - name text
    - parent_id uuid -> Category : parent
    ProductCategory: product_id pk -> Product, category_id pk -> Category
  }
}
Catalog [U, OHS, PL] -> [D, ACL] Ordering
```

An ER diagram is the same tables under `@er`, without groups or context links:

```text
<!-- strict v2 -->
@er Accounts
<!-- accounts app -->
Project: id pk, owner_id -> User, name text
User: id pk, email text unique
<!-- api app -->
Check: id pk, project_id -> Project, name text, last_ping timestamp
Ping: id pk, owner_id -> Check, created timestamp
```

- A table is `Name: field, field` on one line, or `Name:` followed by one `- field` bullet per line. `Name:` alone is a table with no fields yet.
- A field is its name, then its type as the code writes it (optional), then `pk` and `unique`, then `-> Table`, in that order. Types may hold spaces and commas inside brackets: `Selection | null`, `numeric(10,2)`, `Map<string, Order>`, `CHECK (x < 5)`. Put a type that holds a mark word or an arrow in backticks: `` sku `CharField(unique=True)` unique ``.
- Names are letters, marks, digits and `_`, not starting with a digit; a table name may have single spaces between words. Use backticks for anything else, e.g. `` `Import::Row`: id pk, `created on` date ``. The reader compares field names ignoring case and `_`.
- Only `pk` makes a primary key, and only `-> Table` makes a foreign key. A field named like `customer_id` beside a `Customer` table without an arrow is drawn as a plain field and flagged as a hint: add `-> Customer` only when the code confirms the reference.
- A foreign key is many-to-one, or one-to-one when the field is `unique` or the table's only `pk`. Each column of a composite key (`product_id pk -> Product, category_id pk -> Category`) is many-to-one. Write other cardinalities on the arrow: `home 1 -> 1 City`, `tag_ids * -> * Tag`.
- Give a key a verb after it, on its own bullet line only: `- product_id -> Catalog.Product : contains`. A field that holds the other object itself is written the same way: `shipping Address unique -> Address`.
- A relationship no field implements is its own line, `A 1 -- * B : verb`, with `1`, `*` or nothing at each end and the verb optional. A many-to-many the code keeps without a table is `Author * -- * Book : books`. A `--` line never folds into a key; one that repeats a key is flagged.
- In `@ddd`, `domain`, `context` and `aggregate` blocks open with `kind Name {` and close with `}` on its own line. They nest by rank, domain > context > aggregate, and any of them can hold tables. Write each group once. An aggregate's root is its first table; name another on the header: `aggregate Hold root Book {`.
- A bare table name means the table in the line's own context, else the one outside every context. Refer to another context's table as `Context.Table`, such as `Catalog.Product`, even when only one context has it. Two contexts may each declare a table of one name. Never write `Catalog.Product:` to declare a table; its block says whose it is.
- Context links come after the groups, one per pair, left to right, in ContextMapper syntax, naming contexts exactly as declared:
  - Upstream/downstream: `Catalog [U, OHS, PL] -> [D, ACL] Ordering`, or `Catalog -> Ordering` without roles. OHS and PL go upstream, ACL or CF (not both) downstream.
  - Customer/supplier: `Catalog [U, S] -> [D, C] Ordering`, supplier first. ContextMapper allows PL upstream and ACL downstream, but no OHS or CF.
  - Shared kernel and partnership: `Ordering [SK] <-> [SK] Billing`, `Ordering [P] <-> [P] Shipping`.
  - Separate ways: `Research -/- Billing`.
- Never rename or leave out a table or field to get past the reader; rewrite the line instead.

### Errors and warnings

The reader reports two kinds of problem. An error, such as an undeclared endpoint or table, a duplicate, or a misplaced role, leaves its line undrawn and blocks presenting; fix every error. A warning, such as an empty boundary or aggregate, a missing start, a decision with fewer than two labelled branches, or a field that looks like an unwritten key, leaves the diagram drawn and editable. Resolve each warning or say in your answer why it stands.

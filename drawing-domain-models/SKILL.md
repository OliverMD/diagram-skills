---
name: drawing-domain-models
description: "Draws software diagrams from code, schemas or a design as local strict notes, an interactive offline presentation or SVG. Use for an architecture review, system context, services, containers, components, deployment, sequence, flowchart, state machine, ER diagram, domain model, entities, aggregates or bounded contexts. For a shared Notes → Diagram link ending in /d/<id> use diagramming-domain-models instead."
---

# Drawing software diagrams offline

Write strict Markdown and run `scripts/draw.mjs` in this skill's directory. It draws the same views as Notes → Diagram, with Node 18 or later and no dependencies, server or Jev. Use the script for every view instead of writing SVG, HTML or Mermaid yourself.

For software diagrams, default to `docs/architecture.md`. See `examples/review.md` for all ten view kinds. For an architecture review, start with an overview and follow one concrete path through the system. For a single data model, default to `docs/domain-model.md` and see `examples/shop.md` (DDD) or `examples/er.md` (ER). Keep an existing strict file's declaration and any unrelated views.

## Steps

1. Ground the elements as described below. For data models, mark each field you will draw differently or leave out in the ledger. Step 7 reports every mark.
2. Write the requested file using the forms under "Write strict notes". Run the bundled script, which is minified, rather than searching it for rules.
3. Run `node <this skill's directory>/scripts/draw.mjs <notes file> --check`. Read the whole output without a pipe: the script prints the drawing in words, then any `Not drawn` errors and `Drawn as plain fields` hints. A pipe can hide the failure status.
4. Fix unread lines and check again. Compare each view with the evidence: names, links, direction, branch labels, message order, group membership and context roles. Add `-> Table` only to fields the ledger confirms are references.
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

`--er` hides groups in single-model files only. `--tables` draws every join table as a box. `--only` applies to a data view. `--check` exits 1 when a line was not read, for CI.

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

Choose the kind of diagram from the request. When the person asks for an ER diagram, a data model, a schema or the tables, draw tables and relationships only: no `domain`, `context` or `aggregate` headings and no context map, even when the code is split into apps or modules. Put where a table lives in a comment line, `<!-- accounts app -->`. Draw groups and context links only when the person asks for a domain model, DDD, bounded contexts or aggregates.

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

Code reads strict notes without Jev. Keep the first line, including when editing a file generated from prose. Choose one of the following forms.

### A software view or review

Start with `<!-- strict architecture -->`. Each `@` heading starts a view in presentation order. Give it a title and optionally one takeaway starting with `>`. Use just the views the person needs.

```text
<!-- strict architecture -->
@system Checkout
> The API saves each order before it sends a receipt.
app Web [React]
boundary Shop {
  api Checkout [Go]
  database Orders [PostgreSQL]
}
Web -> Checkout: HTTPS
Checkout -> Orders: SQL

@sequence Place an order
Web -> Checkout: Submit
Checkout -> Orders: Insert
Orders --> Checkout: Saved
Checkout --> Web: Receipt
```

- Choose `@context` for people and systems, `@system` for dependencies, `@containers` for applications and stores, `@components` for internals or `@deployment` for infrastructure. Group elements with `boundary`, `region`, `zone` or `cluster` as above. Use `direction down` for a vertical map.
- Write `kind Name [technology]: detail`. Technology and detail are optional. Kinds: `person`, `system`, `external`, `app`, `service`, `api`, `component`, `worker`, `function`, `gateway`, `server`, `database`, `cache`, `storage`, `queue`.
- An arrow creates both endpoints: `->` call, `~>` event, `-->` reply, `<->` two-way. Check spelling: a typo creates an extra element. Maps and sequences reuse matching declarations across views. Boundaries and arrows belong to one view.
- In `@sequence`, write one message per line in time order, without boundaries. First mention sets column order. Use `participant Name` before the messages to set it explicitly.
- Use `@flow` for steps and decisions, `@state` for a lifecycle. Declare `start`, `step`, `decision`, `state` or `end` followed by the name. Label each branch or transition, e.g. `Approved? -> Ship: Yes`.
- In `@er` and `@ddd` write the table forms below without another declaration. Use `@ddd` to draw groups and context links.

### A single data or domain model

Start with `<!-- strict notes -->` for tables alone or a grouped model:

```
<!-- strict notes -->
# Sales domain
## Ordering context
Customer: id uuid, email text, name text
### Order aggregate
Order: id uuid pk, customer_id uuid -> Customer, placed_at timestamp, status text
OrderLine: id, order_id, product_id, quantity int
## Catalog context
Product: id uuid, sku text, price numeric(10,2)
Category:
- id uuid
- name text
- parent_id uuid -> Category
ProductCategory: product_id, category_id

Order 1 -- * OrderLine : lines

## Context map
Catalog [U,OHS,PL] -> [D,ACL] Ordering
```

An ER diagram is the same notes without headings or a context map:

```
<!-- strict notes -->
<!-- accounts app -->
Project: id, owner_id -> User, name text
User: id, email text unique
<!-- api app -->
Check: id, project_id, name text, last_ping timestamp
Ping: id, owner_id -> Check, created timestamp
```

- A table is `Name: field, field` on one line, or `Name:` followed by one `- field` bullet per field. A blank line ends a bulleted table.
- A field is its name, then its type as the code writes it (optional), then its marks in this order: `pk`, `unique`, `-> Table`. Types may have spaces, and commas inside brackets: `Selection | null`, `numeric(10,2)`, `Map<string, Order>`.
- Write names as the code does. Bare names use letters, digits and `_`, and do not start with a digit. A table name can also have spaces between words. Use backticks for literal names, e.g. `` `Import::Row`: id, `created on` date ``. For a type containing marks or an arrow, enclose the whole field, e.g. `` `sku: CharField(unique=True)` unique ``.
- The reader ignores case, spaces and `_` when it compares names, so `OrderLine`, `order_line` and `Order Line` are one table. Declare each table once, with all its fields: a second declaration of a name in the same bounded context is reported as not read, with its fields.
- When two bounded contexts each define a type of one name, declare it under each context's heading with its name as written, `Book:` both times. A line that refers to it says whose, `Lending.Book`, unless it can only mean one: `-> Book` means the table in the field's own context first, then the one table of that name anywhere. A relationship line names a shared table as `Lending.Book` wherever it stands, and a key named after it, such as `book_id`, links neither until you write `-> Lending.Book`. Never write `Lending.Book:` to declare a table; its heading says whose it is.
- A field named `id` is the primary key without `pk`, and so is one named `<table>_id` or `<table>Id` in its own table when no other field is the key. Mark a field `not pk` when its name would make it the key and the code has no key there, such as an outside id on a row the code keeps without one: `AuditEntry: audit_entry_id text not pk, message text`.
- A field is a foreign key when it says `-> Table`, or when it is named `<table>_id` or `<table>Id` after another declared table. No other name links: write `author_id -> User`, `parent_id -> Category`, `reading -> Reading`. Mark a field `not fk` when its name matches another table but it holds no key of it, such as a copy's own `bookId` beside a `Book` keyed by ISBN: `bookId BookId pk not fk`. `not fk` also keeps the field off the reader's list of fields that look like references.
- Never rename or leave out a table or field to get past the reader. When it draws a key the code does not have, mark the field; when two contexts share a table's name, write `Context.Table`; when anything else is not read, rewrite the line, not the name.
- A foreign key is many-to-one. Marked `unique`, or when it is also the primary key, it is one-to-one. On a field that is not a foreign key, `unique` is drawn as `UQ` beside the name and links nothing. A field that holds the other object itself, not its key, is written the same way: `shipping Address unique -> Address` when each order has its own address, without `unique` when orders share one.
- A relationship no field implements is `A 1 -- * B : verb`, with `1`, `*` or nothing at each end and the verb optional. A many-to-many the code keeps with no table of its own is `Author * -- * Book : books`; add no join table for it. When one foreign key already joins the two tables and the line's `1` and `*` agree with it, the line only gives that key its verb; when they disagree, it is drawn as a second relationship.
- Name a particular key to give it a verb or override its cardinality: `Book * -- 1 Member [via author_id] : written by`. Use `[stated]` instead of `[via field]` to keep a separate relationship even when it agrees with the key.
- A table with exactly two foreign keys and nothing else but `id` or timestamps can be drawn as a many-to-many line labelled with its name. Keep its fields as the code declares them.
- A heading that ends in `domain`, `context` or `aggregate` opens a group. The kind word decides the nesting, not the number of `#`. Tables after a heading belong to it until the next heading of the same or an outer kind, so write a context's own tables before its aggregates. A context needs no domain around it, and one with no tables can still be named in the context map.
- `# /domain` or `## /context` ends the group before the next heading would. An aggregate's root defaults to its namesake or first table. Override it with `### Hold aggregate (root: Loans.Book)` or `### Hold aggregate (no root)`.
- Context links go under a `## Context map` heading, one per pair of contexts, in ContextMapper syntax. Name each context exactly as its heading does. A link naming a domain, an aggregate or a misspelled context is not read.
  - Upstream/downstream: `Catalog [U,OHS,PL] -> [D,ACL] Ordering`, or `Catalog [U] -> [D] Ordering` without roles. OHS and PL go only in the upstream brackets, ACL and CF only in the downstream ones.
  - Customer/supplier: `Catalog [S] -> [C] Ordering`, supplier first.
  - Shared kernel and partnership: `Ordering [SK]<->[SK] Billing`, `Ordering [P]<->[P] Shipping`.
  - Separate ways: `Research and Billing go separate ways.`
- A comment line like `<!-- from src/orders -->` is skipped. Fix unread lines in Strict. They never switch the reader to Jev.

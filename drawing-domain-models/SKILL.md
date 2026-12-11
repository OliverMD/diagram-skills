---
name: drawing-domain-models
description: "Draws a codebase's or schema's domain model as an interactive ER or DDD diagram from a local notes file, with optional SVG export. Use when asked to diagram, draw, map or visualise tables, entities, aggregates or bounded contexts, whether or not a file is requested. Not for flowcharts, sequence or architecture diagrams, or for editing a Notes → Diagram link ending in /d/<id>, which the diagramming-domain-models skill handles."
---

# Drawing domain models

You write a model file; `scripts/draw.mjs` in this skill's directory draws it. The script reads the file by fixed rules, so the same file always draws the same diagram, and it lists every line it could not read instead of guessing at it. Draw every diagram with the script. Do not write SVG, HTML or Mermaid for a domain model yourself: these diagrams are meant to look and read alike wherever they are made.

Every table, field and edge the reader sees is a claim about the code, so each one must come from something you read in the code. A diagram that looks tidy but invents links is worse than one with loose tables.

## Steps

1. Make the ledger described under "Ground every element in the code", in your own scratch notes, not in the repository. Under each type you keep, list every field the code declares on it, and mark each one you will not draw as the code writes it with what the notes have instead. Step 7 reports every mark.
2. Write the model as strict notes (below) in `docs/domain-model.md`, unless the person names another file. `examples/shop.md` in this skill's directory is a complete DDD one, and `examples/er.md` an ER one; which to write is set out under "Ground every element in the code". The forms under "Write strict notes" are every rule the reader has; `scripts/draw.mjs` is a minified bundle with nothing more to learn from, so do not search it.
3. Run `node <this skill's directory>/scripts/draw.mjs docs/domain-model.md`. It needs Node 18 or later and nothing else. It prints the drawing in words, then under `Not drawn` each line it did not read and why, then under `Drawn as plain fields` each field that reads like a reference but names no table. Read its whole output: those two lists come last, so `head`, `tail`, `sed` or `grep` can cut them off, and a pipe replaces the script's exit code with its own.
4. Rewrite the notes until `Not drawn` is gone, and add `-> Table` to each plain field the ledger has as a reference. Then check the words against the ledger: every table and field present and named as written, every edge one the ledger justifies, and no edge missing; for a DDD diagram also every table in its group and every context link with its direction and roles.
5. **Create an interactive preview in this turn.** Check which preview tools the environment provides. Use an available tool to open the diagram for the person, even if they also asked for an SVG, unless they explicitly ask to skip the preview.
   - If the preview tool can expose a server, run `scripts/draw.mjs` on the notes with `--serve <port>` under that tool so the diagram redraws when the file changes. In an Amp orb, use `amp orb service start <name> --command 'node <draw.mjs path> <notes path> --serve "$PORT"' --portal`. Open the returned portal URL and check that it draws the diagram. Leave the service running and give the person that URL, never the orb's localhost address.
   - If the preview tool opens HTML files instead, generate the page with `--html <file>` and preview that file. If no tool can give the person a working preview, give them the generated HTML to open in a browser. Both are interactive snapshots with pan, zoom and relationship tracing. Keep this roughly 2 MB file out of the repository unless the person asks to keep it there.
6. Generate any requested exports in addition to the preview. `--svg docs/domain-model.svg` makes a picture to embed in a README or document. The fonts are inside it (about 250 kB); add `--plain-fonts` for a 15 kB file that uses the reader's own fonts. To look at it or make a PNG of it, open it in a browser: ImageMagick's own SVG reader leaves out the relationship lines.
   A large model, about 25 tables or more, is too dense to read as one picture. Lead with the interactive preview, and export an overview of the whole model with `--svg` plus one still per group with `--only <group> --svg <file>`, such as `--only Billing --svg docs/billing.svg`. When the ledger justifies no groups, make one still per table that many lines meet instead. `--only` takes a group or table named as the notes name it and draws it in full with every table one relationship away and the relationships that touch it; relationships between two of those neighbouring tables are left out.
7. Lead with the working preview link or interactive HTML. Then give the files you wrote, the counts the script printed (tables, relationships, and for DDD groups and context links) and the code behind each context link. Then list every judgement call, one item each, taken from the ledger:
   - Each type you left out, and why.
   - Each link you inferred rather than read.
   - Each type drawn other than as the code defines it: several types merged into one table, one type split into several, or a wrapper type drawn as a relationship.
   - Each field of a type you drew that the notes do not have as the code declares it: left out, moved to another table, merged with another field, replaced by the fields of the type it holds, reduced (such as a map drawn without its key), added from somewhere else (such as a storage column), or renamed. Name the type, the field as the code writes it, and what the notes have instead, such as "`version` is on each of `AvailableBook`, `BookOnHold` and `CheckedOutBook`; the notes have it once, on `Book`". Fields that one reason covers, such as the surrogate `id` of every storage table, can share an item that names each of them.

   A category such as "infrastructure left out" does not count as a judgement call, and neither does a reason written only in the ledger or in a comment in the notes: the person reads your answer, not those.

`--er` draws a DDD file's tables and relationships only, without groups or the context map; an ER request gets notes with no groups, not this flag. `--tables` draws every join table as a box. `--only <group or table>` draws the `--svg` picture of that part alone. `--check` makes the run fail when a line was not read, for a CI step that keeps the diagram's file valid.

When a program produces the model, such as a script that reads a database schema, have it write `model.json` instead and draw that the same way: `{"entities": [{"name": "Order", "fields": [{"name": "id", "type": "uuid", "pk": true}]}], "relationships": [{"from": "Order", "to": "Customer", "fromCard": "many", "toCard": "one", "via": "customer_id"}], "groups": [{"kind": "context", "name": "Ordering", "members": ["Order"], "groups": []}], "contextLinks": []}`.

## Ground every element in the code

Before you write notes, make a ledger in your scratch notes with one line per element and the code that justifies it:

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

Strict notes are the forms below and nothing else. Code reads them by fixed rules, with no model, so the same notes always draw the same diagram. Make the first line `<!-- strict notes -->`: it is what tells the reader the notes are strict.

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
- A field is its name, then its type as the code writes it (optional), then its marks in this order: `pk`, `unique`, `-> Table`. Field names have no spaces. Types may have spaces, and commas inside brackets: `Selection | null`, `numeric(10,2)`, `Map<string, Order>`.
- Names are drawn exactly as written, so write them as the code does. A name is letters, digits and `_`, and does not start with a digit; a table name may also have single spaces between words, `Order Line`. A field name ends at the first other character and the rest is read as its type. Drop any other character from a name and keep the rest as written: `ImportRow` for the Rails class `Import::Row`.
- The reader ignores case, spaces and `_` when it compares names, so `OrderLine`, `order_line` and `Order Line` are one table. Declare each table once, with all its fields: a second declaration of a name in the same bounded context is reported as not read, with its fields.
- When two bounded contexts each define a type of one name, declare it under each context's heading with its name as written, `Book:` both times. A line that refers to it says whose, `Lending.Book`, unless it can only mean one: `-> Book` means the table in the field's own context first, then the one table of that name anywhere. A relationship line names a shared table as `Lending.Book` wherever it stands, and a key named after it, such as `book_id`, links neither until you write `-> Lending.Book`. Never write `Lending.Book:` to declare a table; its heading says whose it is.
- A field named `id` is the primary key without `pk`, and so is one named `<table>_id` or `<table>Id` in its own table when no other field is the key. Mark a field `not pk` when its name would make it the key and the code has no key there, such as an outside id on a row the code keeps without one: `AuditEntry: audit_entry_id text not pk, message text`.
- A field is a foreign key when it says `-> Table`, or when it is named `<table>_id` or `<table>Id` after another declared table. No other name links: write `author_id -> User`, `parent_id -> Category`, `reading -> Reading`. Mark a field `not fk` when its name matches another table but it holds no key of it, such as a copy's own `bookId` beside a `Book` keyed by ISBN: `bookId BookId pk not fk`. `not fk` also keeps the field off the reader's list of fields that look like references.
- Never rename or leave out a table or field to get past the reader. When it draws a key the code does not have, mark the field; when two contexts share a table's name, write `Context.Table`; when anything else is not read, rewrite the line, not the name.
- A foreign key is many-to-one. Marked `unique`, or when it is also the primary key, it is one-to-one. On a field that is not a foreign key, `unique` is drawn as `UQ` beside the name and links nothing. A field that holds the other object itself, not its key, is written the same way: `shipping Address unique -> Address` when each order has its own address, without `unique` when orders share one.
- A relationship no field implements is `A 1 -- * B : verb`, with `1`, `*` or nothing at each end and the verb optional. A many-to-many the code keeps with no table of its own is `Author * -- * Book : books`; add no join table for it. When one foreign key already joins the two tables and the line's `1` and `*` agree with it, the line only gives that key its verb; when they disagree, it is drawn as a second relationship.
- A table with exactly two foreign keys and nothing else but `id` or timestamps is a join table: it is drawn as a many-to-many line labelled with its name. Give it a field of its own to see it as a box.
- A heading that ends in `domain`, `context` or `aggregate` opens a group. The kind word decides the nesting, not the number of `#`. Tables after a heading belong to it until the next heading of the same or an outer kind, so write a context's own tables before its aggregates. A context needs no domain around it, and one with no tables can still be named in the context map.
- An aggregate's root is the table named like the aggregate, else its first table, so write the root first.
- Context links go under a `## Context map` heading, one per pair of contexts, in ContextMapper syntax. Name each context exactly as its heading does. A link naming a domain, an aggregate or a misspelled context is not read.
  - Upstream/downstream: `Catalog [U,OHS,PL] -> [D,ACL] Ordering`, or `Catalog [U] -> [D] Ordering` without roles. OHS and PL go only in the upstream brackets, ACL and CF only in the downstream ones.
  - Customer/supplier: `Catalog [S] -> [C] Ordering`, supplier first.
  - Shared kernel and partnership: `Ordering [SK]<->[SK] Billing`, `Ordering [P]<->[P] Shipping`.
  - Separate ways: `Research and Billing go separate ways.`
- A line that is only a comment, `<!-- from src/orders -->`, is skipped. Nothing else is read: a sentence, any other heading, or a field in another order is reported as not read, and the notes are then not strict.

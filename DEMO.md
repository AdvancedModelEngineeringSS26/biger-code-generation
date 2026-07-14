# BiGER Demo Flow

## Show the ER Editor

Open [`examples/library.er`](examples/library.er).

- Briefly show syntax highlighting.
- Run **Open in Diagram** from the Command Palette.

## Generate PostgreSQL

Run **Generate PostgreSQL**.

Point out:

- `WrittenBy`: junction table for the N:M relationship.
- `Copy`: weak entity with `PRIMARY KEY (isbn, copyNumber)` and `ON DELETE CASCADE`.
- `Publisher_phone`: side table generated from the multivalued `phone` attribute.

## Compare MySQL

Run **Generate MySQL**.

Compare types:

- PostgreSQL: `DOUBLE PRECISION`, `BYTEA`
- MySQL: `DOUBLE`, `BLOB`

## Show Inheritance

Open [`examples/school.er`](examples/school.er).

1. Set `"biger.export.inheritanceStrategy": "joined"` and generate PostgreSQL.
2. Change it to `"tablePerClass"` and regenerate.
3. Change it to `"singleTable"` and regenerate.
4. Highlight how the `Person`, `Student`, and `Teacher` tables change each time.

## Show Reserved-Keyword Handling

Return to `examples/library.er`.

1. Rename `title` to `order`.
2. Hover over the warning squiggle.
3. Regenerate the PostgreSQL and MySQL outputs.

Show that:

- PostgreSQL outputs `"order"`.
- MySQL outputs `` `order` ``.

Explain that BiGER warns the user but still generates valid quoted SQL.

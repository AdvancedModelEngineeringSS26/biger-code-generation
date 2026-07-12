# Final Deliverable: ER-to-SQL Generator for bigER

## 1. Overview

This report documents our work on extending the bigER Langium-based VS Code
extension with ER-to-SQL code generation.

The original project provides a textual and graphical editor for
Entity-Relationship models using `.er` and `.erd` files. Our task focused on
making these ER models usable as input for relational database schema
generation.

The main goal was to transform ER models into executable SQL Data Definition
Language (DDL), with support for PostgreSQL and MySQL as concrete target
dialects.

## 2. What We Implemented

We implemented the generator part of bigER: an ER-to-SQL generation pipeline
that transforms supported ER models into executable SQL schemas.

The detailed list of supported ER concepts is maintained on the separate wiki
page for supported concepts:

```text
TODO: add link to the "Supported ER Concepts" wiki page
```

This page documents which concepts are supported textually, graphically, and by
the generator. To avoid duplicating that matrix here, this section focuses only
on the main implementation contributions of our work:

- PostgreSQL export support
- MySQL export support
- a shared SQL export pipeline inside the language server
- dialect-specific SQL emitting for datatypes and identifiers
- VS Code commands for generating SQL files from `.er` models
- CLI support for exporting ER models without using the VS Code UI
- configuration options for `DROP TABLE` generation, datatype mappings, and
  inheritance strategies
- test infrastructure for validating generated SQL output against fixtures,
  parsers, and database engines where available

## 3. How It Works

The generator follows the existing architecture of the bigER Langium project.

At a high level, the workflow is:

```text
.er file
  |
  v
Langium parser
  |
  v
ER abstract syntax tree
  |
  v
Export request
  |
  v
Export service
  |
  v
SQL exporter
  |
  v
Dialect-specific SQL emitter
  |
  v
.sql output file
```

The user writes an ER model in a `.er` or `.erd` file. The Langium language
server parses this file into an abstract syntax tree. When the user triggers
code generation, the VS Code extension sends an export request to the language
server.

The language server delegates the request to the export service. The export
service selects the correct exporter depending on the requested target. For SQL
generation, the SQL exporter parses the model and passes it to the SQL DDL
emitter. The emitter transforms the ER model into SQL statements according to
the selected SQL dialect.

The main implementation is located in:

- `packages/language-server/src/export/export-service.ts`
- `packages/language-server/src/export/sql/sql-exporter.ts`
- `packages/language-server/src/export/sql/ddl-emitter.ts`
- `packages/language-server/src/export/sql/dialects.ts`
- `packages/extension/src/export/commands.ts`
- `packages/extension/src/export/cli.ts`

## 4. Mapping Rules

This section describes how ER modeling concepts are translated into relational
database schemas.

### Entities

Each regular entity is translated into a SQL table.

Example ER model:

```er
entity Customer {
    id: INT key
    name: VARCHAR(100)
}
```

Generated SQL:

```sql
CREATE TABLE Customer(
    id INT,
    name VARCHAR(100) NOT NULL,
    PRIMARY KEY (id)
);
```

### Attributes

Entity attributes are translated into table columns.

The datatype written in the ER model is mapped to a datatype supported by the
selected SQL dialect.

Attributes are generated as `NOT NULL` by default. If an attribute is marked as
`optional`, the column is generated without `NOT NULL`.

### Primary Keys

Attributes marked with `key` become primary key columns.

Composite primary keys are supported by marking multiple attributes as keys.

### Relationships

Relationships are translated into relational structures using foreign keys and
relationship tables.

For many-to-many relationships, a separate table is generated. This table
contains foreign keys referencing the participating entities.

Example:

```er
relationship Writes {
    Author[N] -> Book[N]
}
```

This produces a relationship table containing the key columns of both
participating entities.

### Cardinalities

Cardinalities are used to decide whether additional constraints are required.

For example, if one side of a binary relationship has an at-most-one
cardinality, the generated relationship table may include a `UNIQUE` constraint
for the corresponding foreign key columns.

### Weak Entities

Weak entities are handled by including the owner entity's primary key as part of
the weak entity table.

A weak entity receives:

- columns from its owner entity key
- its own partial key
- a combined primary key
- a foreign key to the owner entity

### Multivalued Attributes

Multivalued attributes are represented using separate tables.

For example, an entity `Person` with a multivalued attribute `phoneNumber`
generates an additional table such as `Person_phoneNumber`.

This table contains:

- the primary key of the owning entity
- the multivalued attribute column
- a foreign key back to the owning entity

### Inheritance

The generator supports multiple inheritance mapping strategies:

- `joined`
- `tablePerClass`
- `singleTable`

The default strategy is `joined`.

With `joined`, each entity in the inheritance hierarchy gets its own table.
Subclass tables reuse the parent primary key and reference the parent table with
a foreign key.

With `tablePerClass`, only concrete leaf subclasses get tables. Inherited
columns are flattened into the generated subclass tables.

With `singleTable`, the whole inheritance hierarchy is represented by one table
rooted at the parent entity. Subclass-specific columns are generated as
nullable columns.

## 5. Dialect Support

The generator currently supports two SQL dialects:

- PostgreSQL
- MySQL

Dialect support is implemented in:

```text
packages/language-server/src/export/sql/dialects.ts
```

The dialect layer handles differences such as:

- datatype mapping
- identifier quoting
- reserved keyword handling

For example, PostgreSQL uses double quotes for quoted identifiers:

```sql
"user"
```

MySQL uses backticks:

```sql
`user`
```

The generator also maps ER datatypes to dialect-specific SQL datatypes. For
example, `DOUBLE` is emitted as `DOUBLE PRECISION` for PostgreSQL and `DOUBLE`
for MySQL.

## 6. Configuration and Usage

SQL generation can be triggered from inside VS Code or through the CLI.

### VS Code Usage

The extension contributes generation commands for ER files:

- Generate PostgreSQL
- Generate MySQL

The relevant command identifiers are:

```text
biger.generate.postgres
biger.generate.mysql
```

A user can trigger generation from:

- the command palette
- the editor context menu
- the explorer context menu

The generated SQL file is written next to the source `.er` file. If a file with
the preferred name already exists, the exporter creates a generated variant
instead of overwriting it.

### CLI Usage

The project also provides CLI export support. The following commands are run
from the repository root. Since `yarn --cwd packages/extension` executes the
script from inside `packages/extension`, the input model path is written
relative to that directory.

Example for PostgreSQL:

```bash
yarn --cwd packages/extension export:cli export sql ../../packages/language-server/test/fixtures/dialect-types.er --dialect postgres --destination ../../examples/dialect-types.postgres.sql
```

Example for MySQL:

```bash
yarn --cwd packages/extension export:cli export sql ../../packages/language-server/test/fixtures/dialect-types.er --dialect mysql --destination ../../examples/dialect-types.mysql.sql
```

### Configuration Options

The generator supports several configuration options.

#### Generate DROP Statements

```json
{
  "biger.generateDrop": true
}
```

When enabled, the generated SQL includes `DROP TABLE IF EXISTS` statements
before the `CREATE TABLE` statements.

#### Inheritance Strategy

```json
{
  "biger.export.inheritanceStrategy": "joined"
}
```

Supported values:

```text
joined
tablePerClass
singleTable
```

#### Type Mappings

Datatype mappings can be customized using:

```json
{
  "biger.export.typeMappings": {
    "sql": {
      "postgres": {
        "types": {
          "int": "BIGINT"
        }
      }
    }
  }
}
```

This allows users to override the default datatype mapping for a specific SQL
dialect.

## 7. Testing and Validation

A major part of the implementation is the test infrastructure for validating
generated SQL.

The tests are located mainly in:

```text
packages/language-server/test/
```

The testing approach is based on fixture files.

Each SQL test case contains:

- an input `.er` model
- an expected PostgreSQL `.sql` file
- an expected MySQL `.sql` file

The SQL exporter tests check that the generated SQL exactly matches the
expected output.

The test pipeline includes:

- fixture coverage checks
- SQL grammar validation
- exporter output comparison
- real database execution where available
- cross-dialect schema comparison
- behavioral constraint tests

The main test files are:

```text
packages/language-server/test/sql-exporter.test.ts
packages/language-server/test/behavioural.test.ts
packages/language-server/test/unit/generate-drop.test.ts
packages/language-server/test/unit/inheritance-strategy.test.ts
packages/language-server/test/unit/export-type-mappings.test.ts
```

The test strategy is useful because it validates both the textual output and
the actual behavior of the generated database schema.

Running the tests:

```bash
yarn test
```

## 8. What Parts Are Missing

The generator covers the main ER-to-SQL use cases, but some parts are still
missing or outside the current scope.

- **Only PostgreSQL and MySQL are supported.**
  We focused on PostgreSQL and MySQL as the two SQL dialects. Other SQL
  dialects such as SQLite, Oracle, MSSQL, or DB2 are not implemented.

- **No migration generation or versioning is supported.**
  The generator creates schema files from the current ER model, but it does not
  compare different model versions or generate incremental migration scripts.

- **The generated SQL is schema-focused only.**
  The generator creates tables, primary keys, foreign keys, and constraints
  required by the supported ER concepts. It does not generate additional indexes
  beyond those constraints, views, triggers, stored procedures, or seed data.

- **Some ER/EER concepts are still missing.**
  Some advanced concepts, such as composite attributes, n-ary relationships
  beyond ternary relationships, and more detailed specialization constraints,
  are not supported by the generator.

## 9. Future Work

Possible future work follows directly from the current limitations of the
generator.

- **Support migration generation.**
  Instead of only generating a full schema from the current model, the tool
  could compare two model versions and generate incremental migration scripts.

- **Support more ER/EER concepts.**
  Missing concepts such as composite attributes, relationships beyond ternary
  relationships, and more detailed specialization constraints could be added.

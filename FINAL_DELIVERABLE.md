# Final Deliverable: ER-to-Database Generator for bigER

## 1. Overview

This report documents our work on extending the bigER Langium-based VS Code
extension with database code generation.

The original project provides a textual and graphical editor for
Entity-Relationship models using `.er` and `.erd` files. Our task focused on
making these ER models usable as input for database schema generation.

The main goal was to transform ER models into executable database schema
artifacts: SQL Data Definition Language (DDL) for PostgreSQL and MySQL, and
MongoDB initialization scripts.

## 2. What We Implemented

We implemented the generator part of bigER: an ER-to-database generation
pipeline that transforms supported ER models into executable schema artifacts.

For the detailed list of supported ER and EER concepts, see [Section 10](#10-supported-ereer-concepts) below.

This page documents which concepts are supported textually, graphically, and by
the generator. To avoid duplicating that matrix here, this section focuses only
on the main implementation contributions of our work:

- PostgreSQL export support
- MySQL export support
- MongoDB export support
- a shared export pipeline inside the language server
- dialect-specific SQL emitting for datatypes and identifiers
- BSON datatype mapping and MongoDB JSON schema validators
- VS Code commands for generating output files from `.er` models
- CLI support for exporting ER models without using the VS Code UI
- configuration options for `DROP TABLE` generation, datatype mappings, and
  inheritance strategies
- test infrastructure for validating generated output against fixtures,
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
  +--> SQL exporter   --> PostgreSQL/MySQL .sql file
  |
  +--> Mongo exporter --> MongoDB .mongo.js file
```

The user writes an ER model in a `.er` or `.erd` file. The Langium language
server parses this file into an abstract syntax tree. When the user triggers
code generation, the VS Code extension sends an export request to the language
server.

The language server delegates the request to the export service. The export
service selects the correct exporter depending on the requested target. For SQL
generation, the SQL exporter passes the model to the SQL DDL emitter. For
MongoDB generation, the Mongo exporter creates a MongoDB initialization script
with collection validators and indexes.

The main implementation is located in:

- `packages/language-server/src/export/export-service.ts`
- `packages/common/src/export/protocol.ts`
- `packages/language-server/src/export/sql/sql-exporter.ts`
- `packages/language-server/src/export/sql/ddl-emitter.ts`
- `packages/language-server/src/export/sql/dialects.ts`
- `packages/language-server/src/export/mongo/mongo-exporter.ts`
- `packages/language-server/src/export/mongo/mongo-emitter.ts`
- `packages/language-server/src/export/mongo/bson-types.ts`
- `packages/extension/src/export/commands.ts`
- `packages/extension/src/export/cli.ts`

## 4. SQL Mapping Rules

This section describes how ER modeling concepts are translated into relational
SQL database schemas.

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

The SQL generator supports three inheritance mapping strategies:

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

MongoDB is supported as a separate export target, not as a SQL dialect.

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

Database generation can be triggered from inside VS Code or through the CLI.

### VS Code Usage

The extension contributes generation commands for ER files:

- Generate PostgreSQL
- Generate MySQL
- Generate MongoDB

The relevant command identifiers are:

```text
biger.generate.postgres
biger.generate.mysql
biger.generate.mongo
```

A user can trigger generation from:

- the command palette
- the editor context menu
- the explorer context menu

The generated output file is written next to the source `.er` file. SQL targets
produce `.sql` files, while MongoDB export produces `.mongo.js` files. If a file
with the preferred name already exists, the exporter creates a generated variant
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

Example for MongoDB:

```bash
yarn --cwd packages/extension export:cli export mongo ../../packages/language-server/test/fixtures/dialect-types.er --destination ../../examples/dialect-types.mongo.js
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

MongoDB type mappings can be configured under `biger.export.typeMappings.mongo`.
This allows users to override the default datatype mapping for a specific SQL
dialect or MongoDB BSON type.

## 7. Testing and Validation

A major part of the implementation is the test infrastructure for validating
generated output.

The tests are located mainly in:

```text
packages/language-server/test/
```

The testing approach is based on fixture files.

Each SQL test case contains:

- an input `.er` model
- an expected PostgreSQL `.sql` file
- an expected MySQL `.sql` file

MongoDB test cases use expected `.mongo.js` scripts.

The exporter tests check that generated output exactly matches the expected
fixture files.

The test pipeline includes:

- fixture coverage checks
- SQL grammar validation
- exporter output comparison
- real database execution where available
- cross-dialect schema comparison
- behavioral constraint tests
- MongoDB script validation and structural shape checks

The main test files are:

```text
packages/language-server/test/sql-exporter.test.ts
packages/language-server/test/mongo-exporter.test.ts
packages/language-server/test/behavioural.test.ts
packages/language-server/test/unit/generate-drop.test.ts
packages/language-server/test/unit/inheritance-strategy.test.ts
packages/language-server/test/unit/export-type-mappings.test.ts
```

The test strategy is useful because it validates both the textual output and
the actual behavior of the generated database schemas where engines are
available.

Running the tests:

```bash
yarn test
```

## 8. What Parts Are Missing

The generator covers the main ER-to-database use cases, but some parts are still
missing or outside the current scope.

- **Only PostgreSQL and MySQL are supported as SQL dialects.**
  MongoDB is supported as a separate export target, but additional SQL dialects
  and other database targets are outside the current scope.

- **No migration generation or versioning is supported.**
  The generator creates schema files from the current ER model, but it does not
  compare different model versions or generate incremental migration scripts.

- **The generated SQL is schema-focused only.**
  The generator creates tables, primary keys, foreign keys, and constraints
  required by the supported ER concepts. It does not generate additional indexes
  beyond those constraints, views, triggers, stored procedures, or seed data.

- **Some ER/EER concepts are still missing.**
  Some advanced concepts, such as composite attributes, relationships beyond the
  tested ternary cases, and more detailed specialization constraints, are not
  covered by the current generator fixtures and validation.

## 9. Future Work

Possible future work follows directly from the current limitations of the
generator.

- **Support migration generation.**
  Instead of only generating a full schema from the current model, the tool
  could compare two model versions and generate incremental migration scripts.

- **Support more ER/EER concepts.**
  Missing concepts such as composite attributes, relationships beyond the tested
  ternary cases, and more detailed specialization constraints could be added.

## 10. Supported ER/EER concepts

The table below provides an overview of the supported ER concepts in bigER.

> ✅ - Supported  
> ⏺ - Partly supported  
> ❌ - Not supported

| ER Concept | Textual | Graphical | Generator | Additional information |
| --- | --- | --- | --- | --- |
| **Entities** |  |  |  |  |
| Strong Entity | ✅ | ✅ | ✅ | Generated as a SQL table. |
| Weak Entity | ✅ | ✅ | ✅ | Generated as a SQL table with owner key columns and `ON DELETE CASCADE` when connected through a weak relationship. |
| **Relationships** |  |  |  |  |
| Binary Relationship | ✅ | ✅ | ✅ | `A -> B`; generated as a bridge table with primary and foreign keys. |
| Unary Relationship | ✅ | ✅ | ⏺ | Supported when roles disambiguate repeated entity columns, e.g. <code>Employee[1&#124;"manager"] -> Employee[N&#124;"reports"]</code>. |
| Ternary Relationship | ✅ | ✅ | ✅ | `A -> B -> C`; generated as a bridge table with all participant keys. |
| N-ary Relationship | ❌ | ❌ | ❌ | Up to ternary (3-ary) relationships are documented and tested. |
| Cardinality Constraints | ✅ | ✅ | ⏺ | `1`, `N`, `0..1`, `0..N`; binary max-one constraints are generated as `UNIQUE` constraints. |
| Participation Constraints | ✅ | ✅ | ❌ | Optional/mandatory participation is expressible textually/graphically, but mandatory participation is not enforced in generated SQL. |
| Roles | ✅ | ✅ | ⏺ | <code>A[N&#124;"role"]</code>; used by the generator mainly to name columns in self-referential relationships. |
| **Attributes** |  |  |  |  |
| Entity Attributes | ✅ | ✅ | ✅ | Generated as table columns. |
| Relationship Attributes | ✅ | ⏺ | ✅ | Generated as columns on the relationship bridge table. |
| Keys | ✅ | ✅ | ✅ | `attr key`; weak entities use `attr partial_key` in the generated composite primary key. |
| Datatypes | ✅ | ✅ | ✅ | `attr1: INT` or `attr2: VARCHAR(50)`; PostgreSQL/MySQL dialect mapping and decimal precision are supported. |
| Composite Attribute | ❌ | ❌ | ❌ |  |
| Multi-valued Attribute | ✅ | ✅ | ✅ | `attr multivalued`; generated as a separate side table named `<Entity>_<attr>`. |
| Derived Attribute | ✅ | ✅ | ✅ | `attr derived`; omitted from generated SQL because derived values are not stored. |
| **EER Concepts** |  |  |  |  |
| Generalization | ✅ | ✅ | ✅ | `A extends B`; generated as a child table whose primary key is also a foreign key to the parent table. |

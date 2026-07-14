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

A substantial part of our work went into designing and implementing a robust
testing infrastructure around this pipeline. The generator is verified at
multiple levels, from parser-backed syntax checks and exact output comparisons
to execution, schema inspection, and behavioral constraint tests against
database engines. This infrastructure was a key contribution because it makes
the generated artifacts reproducible, dialect-correct, and maintainable as the
generator evolves.

For the detailed list of supported ER and EER concepts, see [Section 9](#9-supported-ereer-concepts) below.

For details about the multi-stage testing infrastructure, real database
verification, and additional test layers, see [Section 7](#7-testing-and-validation).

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
- comprehensive test infrastructure for validating generated output against
  fixtures, dialect parsers, live schema structures, and database behavior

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

A major part of our implementation is a fixture-driven, multi-stage testing
infrastructure. It checks not only whether generated files contain the expected
text, but also whether they are valid for their target dialect, execute on a
database engine, produce the expected schema, and enforce the intended
constraints.

### Fixture-Based Specifications

The test suite currently contains 15 representative `.er` models. Every model
must have a hand-authored expected output for each supported target:

- `<name>.postgres.sql` for PostgreSQL
- `<name>.mysql.sql` for MySQL
- `<name>.mongo.js` for MongoDB

These expected files act as executable specifications. The test suite discovers
fixtures automatically and fails its coverage check if an ER model is missing
an output for any supported target. Adding a new SQL dialect to the central
dialect registry therefore also requires an expected file for every existing
fixture.

The fixtures cover mapping cases such as entities, attributes, composite keys,
relationships, cardinalities, weak entities, self-references, multivalued
attributes, datatype differences, decimal precision, and inheritance.

### Five-Stage Validation Pipeline

The testing infrastructure is organized into five complementary validation
stages. Fixture-based checks cover stages 1 through 4, while stage 5 uses
representative fixtures to verify each class of database constraint. Earlier
syntax or static-validation failures prevent dependent fixture checks from
producing misleading secondary errors.

| Stage | SQL targets | MongoDB target |
| --- | --- | --- |
| 1. Grammar or static validity | Parse PostgreSQL with `libpg-query` and MySQL with `dt-sql-parser`. | Compile and statically validate the supported MongoDB script operations. |
| 2. Exporter output | Generate SQL from the ER model, compare it byte-for-byte with the expected file, and parse the generated result again. | Generate the initialization script, compare it byte-for-byte with the expected file, and validate it again. |
| 3. Engine execution | Execute the schema using the target database engine. | Execute the initialization script against MongoDB. |
| 4. Structural verification | Inspect the live PostgreSQL and MySQL schemas, normalize dialect-specific differences, and verify that both represent the same relational structure. | Inspect live collections, JSON schema validators, and indexes and compare them with the script's expected structure. |
| 5. Behavioral verification | Attempt valid and invalid inserts to verify primary keys, foreign keys, inheritance references, self-references, and multivalued-attribute constraints. | Verify `_id` uniqueness, compound unique indexes, required fields, and BSON datatype validation using database operations. |

Stages 3 through 5 exercise database engines rather than relying only on text
or parser checks. PostgreSQL runs in-process through PGlite. MySQL 8.4 and
MongoDB 7 run in isolated Testcontainers on Linux CI. If Docker-backed engines
are unavailable on a developer machine, those tests are reported as skipped
while parser, exporter, PostgreSQL, and unit tests continue to run.

### Additional Test Layers

Focused unit tests verify configuration and generator behavior independently of
the fixture pipeline. They cover:

- all three inheritance strategies
- default and custom SQL and MongoDB datatype mappings
- invalid and partial configuration fallback behavior
- `DROP TABLE` generation and dependency-safe ordering
- validation diagnostics, including reserved-keyword warnings
- duplicate names, missing keys, and notation-specific rules

Property-based tests generate random valid ER models and verify that the full
export pipeline and SQL emitter are deterministic. CLI smoke tests additionally
run PostgreSQL, MySQL, and MongoDB exports through the command-line entry point
and compare the files written to disk with the expected specifications.

### Test Suite Size

Vitest currently collects 273 test cases across the language server and
extension. The tests are not divided evenly by target because some validate one
dialect, while others verify shared behavior or compare multiple targets.

The current suite consists of:

- 45 fixture tests for PostgreSQL and 45 for MySQL across grammar, golden-output,
  and engine-execution stages
- 15 shared PostgreSQL/MySQL schema-equivalence tests and one SQL fixture
  coverage test
- 10 SQL behavioral tests, with five constraint classes tested per dialect
- 4 SQL property-based tests, with two properties tested per dialect
- 66 MongoDB exporter, static-validation, engine, structural, and behavioral
  tests
- 39 focused generator and validator unit tests
- 3 extension CLI tests, one for each export target
- 45 intentionally gated tests used only to regenerate golden files

On Linux CI, 228 tests normally execute and the 45 golden-file regeneration
tests remain skipped unless regeneration is explicitly enabled. On development
machines without the required containers, MySQL and MongoDB engine-dependent
tests skip cleanly while the remaining suite continues to run.

### Continuous Integration

GitHub Actions runs the complete test command on every push and pull request to
`main` using Node.js 22 on Ubuntu, macOS, and Windows. Linux runs the
container-backed MySQL and MongoDB stages, while the full cross-platform matrix
also verifies that parsing, generation, unit tests, and the extension CLI work
consistently across operating systems.

The implementation and detailed testing instructions are located in:

```text
packages/language-server/test/
packages/extension/test/
TESTING.md
```

Running the tests:

```bash
yarn test
```

## 8. Future Work

Possible future work follows directly from the current limitations of the
generator.

- **Support migration generation.**
  Instead of only generating a full schema from the current model, the tool
  could compare two model versions and generate incremental migration scripts.

- **Support more ER/EER concepts.**
  Missing concepts such as composite attributes, relationships beyond the tested
  ternary cases, and more detailed specialization constraints could be added.

## 9. Supported ER/EER concepts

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

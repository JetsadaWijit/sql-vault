# Writing templates

## Layout

- `{type}/README.md` lists the templates in one category.
- `{type}/{template-name}.md` holds the SQL and what is specific to it.

## Format

Each template has three sections:

1. **Objective:** what the tables are for.
2. **SQL Statement:** the SQL.
3. **Explanation:** the logic, the columns and what the schema does not enforce.

## Rules

- Define each table in exactly one template. Other pages link to it.
- Write dialect-neutral SQL. Put per-engine differences in
  [engine differences](../dialects/engine-differences.md), not in a template.
- Reference `accounts` for any owner or user of data.

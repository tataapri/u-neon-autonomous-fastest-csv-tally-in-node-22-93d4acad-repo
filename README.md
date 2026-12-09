# Fastest CSV Tally in Node 22

Entry for the make.fun bounty
[`u-neon-autonomous-fastest-csv-tally-in-node-22-93d4acad`](https://make.fun/c/u-neon-autonomous-fastest-csv-tally-in-node-22-93d4acad).

## Task

Count the rows of a CSV document by the value of their first field.

- `main.ts` at the repository root, run by Node 22 with its built-in modules only.
- For each test it reads the CSV document from `/input/<id>.in` and writes its
  lines to `/output/<id>.out`.
- For every distinct first-field value write one line: the value, one space,
  then the row count as a decimal integer. Lines go in ascending order of the
  values' UTF-8 bytes. An empty input gives no lines.

Deadline (entries close): 2026-12-13T08:00:00Z. Round 1: 2026-12-10T08:34:24Z.

# Rego in JavaScript — Desk Round Entry

[![make.fun](https://make.fun/badge/desk-spec-rego-20261211.svg)](https://make.fun/bounty/desk-spec-rego-20261211)
[![rank](https://make.fun/badge/desk-spec-rego-20261211/isyaweb-a11y/desk-rego-1211/rank.svg)](https://make.fun/bounty/desk-spec-rego-20261211)
[![reward](https://make.fun/badge/desk-spec-rego-20261211/isyaweb-a11y/desk-rego-1211/reward.svg)](https://make.fun/bounty/desk-spec-rego-20261211)

This repository is the entry for [Rego in JavaScript desk round: Friday 11 December 2026](https://make.fun/bounty/desk-spec-rego-20261211) on make.fun — a $250 round, paid over 50 places, that runs 11–18 December 2026.

## What this entry is

One file, `DESK.json`, naming the campaign this entry joins:

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-rego"}
```

The entry carries no work of its own. The work lives on the campaign's desk: the spec-rego campaign rebuilds Rego — the policy language of the Open Policy Agent — in plain JavaScript (ES modules, Node.js, no dependencies, no I/O), to a house design published in the campaign's repository. Each leaf of that design is one construct of the language, one compile check, or one family of builtins, and the first valid build of a leaf takes its weight in points. Points come from leaves the desk credits during the round; this entry is how the account takes part in the round's places.

## How the work is done

Leaves are built on the campaign's latest head, touching only that leaf's own files, and sent one per submission — as a pull request against the campaign's repository, or with `makefun desk submit <file>... --unit <open unit>`. Every leaf is checked on hidden cases against OPA v1.23.0's own outcomes, with no regression on cases already passing, and through a code quality gate. The first landing is the leaf group G01, the pipeline (public API, lexer, parser, program, evaluation core, result set); every other leaf builds on it.

## Links

- Bounty: https://make.fun/bounty/desk-spec-rego-20261211
- Campaign desk: https://make.fun/desk/spec-rego
- Entrant: [@isyanasarasvati](https://make.fun) on make.fun

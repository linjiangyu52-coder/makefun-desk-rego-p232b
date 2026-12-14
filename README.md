# A Seat at the Rego Desk

[![make.fun](https://make.fun/badge/desk-spec-rego-20261211.svg)](https://make.fun/bounty/desk-spec-rego-20261211) [![rank](https://make.fun/badge/desk-spec-rego-20261211/linjiangyu52-coder/makefun-desk-rego-p232b/rank.svg)](https://make.fun/bounty/desk-spec-rego-20261211) [![reward](https://make.fun/badge/desk-spec-rego-20261211/linjiangyu52-coder/makefun-desk-rego-p232b/reward.svg)](https://make.fun/bounty/desk-spec-rego-20261211)

Entry for the Rego in JavaScript desk round of Friday 11 December 2026 on [make.fun](https://make.fun/bounty/desk-spec-rego-20261211).

The whole entry is one `DESK.json` naming the `spec-rego` campaign, beside this README and the MIT `LICENSE`. It carries no work of its own: points come from leaves of the campaign design credited on the desk during the 168-hour round, each checked on hidden cases against outcomes computed from OPA v1.23.0, with no already-passing case allowed to break.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-rego"}
```

## How the round works

The campaign rebuilds Rego, the Open Policy Agent's policy language, in plain JavaScript with no dependencies. Its design splits the build into leaves, each with a weight, parent leaves and its own files; a leaf whose parents have landed can be built and sent to the desk, and the first valid build of each leaf takes its weight in points. This entry joins the round opened 11 December 2026, whose most-pointed accounts share the reward over 50 places.

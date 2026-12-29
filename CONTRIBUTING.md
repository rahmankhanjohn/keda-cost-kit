# Contributing to keda-cost-kit

This kit is **recipes, not code** — so a contribution is usually one of:

1. **A recipe you actually run** (`examples/*.yaml`) with the numbers that surprised you
2. **A dashboard panel** that answered a question your FinOps team asked
3. **A guardrail** you learned the hard way (the anti-patterns table exists because someone paid for each row)

## Before you open a PR

- **One recipe per PR.** A recipe = one `examples/*.yaml` + one row in the README table + one section in `docs/recipes.md` (if it needs explanation beyond comments).
- **Recipes must be runnable as-written.** `kubectl apply -f` should not fail on schema. If your recipe needs a CRD or an alpha feature, say so in a comment at the top of the file.
- **Every scale-down path needs a guardrail** (latency floor, error-rate trigger, or an explicit "batch, no SLO" note). Cost-only scale-downs are the #1 way this pattern hurts people; PRs adding them get asked to add the guardrail, not rejected.

## Local checks (CI runs these too)

```bash
yamllint -d '{extends: default, rules: {line-length: disable, document-start: disable}}' examples/
# schema validation
kubeconform -strict -ignore-missing-schemas \
  -schema-location 'https://raw.githubusercontent.com/datreeio/CRDs-catalog/main/{{.Group}}/{{.ResourceKind}}_{{.ResourceAPIVersion}}.json' \
  examples/
# dashboard JSON
python3 -c "import json,glob; [json.load(open(f)) for f in glob.glob('dashboards/*.json')]"
```

## Numbers in recipes

Ceilings, thresholds, and stabilization windows are field defaults, not gospel —
but they must be *defensible*. If you change one, show the arithmetic
(`docs/recipes.md` §1 shows the expected format). Recipes with magic numbers
and no derivation get `changes-requested`.

## Commit / PR style

- Conventional-ish titles: `recipe: ...`, `dashboard: ...`, `docs: ...`
- No sign-off required (MIT, no DCO gate)
- CI must be green; CI also link-checks the README, so broken relative links fail the build

## Reporting numbers from production

The most valuable "issue" you can open is not a feature request — it's
*"recipe X in environment Y: ceiling N was wrong because Z"*. Those become
updates to `docs/recipes.md` and make the kit better for the next person.

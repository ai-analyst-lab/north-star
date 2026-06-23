# Verb: /north-star drivers `["<nsm>"] [over <window>]`

**Guardrail:** `input_tree.py` (the inputs must be genuine drivers, none restating the NSM)
**Output:** a North Star report (`templates/north-star-report.md`) with the driver decomposition

## Purpose

Decompose **what actually drove your North Star** over a period, then write the report.
A throughput North Star factors into a small set of multiplicative drivers. The
classic shape for a transaction product is:

```
Completed transactions  =  Breadth × Frequency × Efficiency
  Breadth     = how many distinct customers acted
  Frequency   = how often each one acted
  Efficiency  = how reliably the action completed
```

with **Depth** (value per action, e.g. average order value) tracked as a *guardrail* —
it drives revenue-per-action, not the count, so don't let it erode while you chase the
others. Other North Stars factor differently; the job is to find the factors that
multiply back to *your* metric.

## Workflow

### 1. Resolve the North Star and the window

Take the NSM from the argument or the saved profile. Pick the time window. If the user
didn't say, **ask once**: "What window should I read, and is there a spike (a holiday,
a launch) you want me to read around rather than through?" A clean window in, clean
attribution out.

### 2. Map the metric to its drivers from the connected data

Look at the dataset the user has connected. Identify the columns that give you the
factors (e.g. a customer id for Breadth, an action count for Frequency, a status field
for Efficiency, a value field for the Depth guardrail). State the exact definitions
you're using before computing, so the decomposition is reproducible and the user can
correct a mapping.

The factors **must multiply back to the North Star exactly**. If they don't reconcile,
your factor set is wrong or incomplete. Fix it before reporting.

### 3. Decompose the growth

Compare the start and end of the window and attribute the change to each factor (a
log-share decomposition is exact: `share_i = ln(end_i / start_i) / ln(end_NSM / start_NSM)`,
and the shares sum to 100%). Report each factor's share of the growth, plus the Depth
guardrail's movement.

### 4. Run the input-tree guardrail (do not skip)

Confirm no factor is the North Star restated (the cardinal rule: an input is a *driver*,
never a relabel of the metric). Pass the per-period series:

```
{"nsm": [...], "inputs": {"Breadth": [...], "Frequency": [...], "Efficiency": [...]}}
```
through `check-input-tree` (see `verbs/inputs.md`). Expect `ok: true`. If a factor
restates the NSM — common when the NSM is a *headcount* — recast the North Star as a
throughput count so the factors become genuinely separate.

### 5. Write the report

Fill `templates/north-star-report.md`: the headline (the growth and what it looks like
on the surface), the driver breakdown, the Depth guardrail, the root cause (which
factor carried it and which didn't), and a recommendation. End on the judgment the
number alone couldn't give: where the growth is fragile and which lever to move next.

## Failure modes

| Failure | Response |
|---|---|
| Factors don't multiply back to the NSM | factor set is wrong/incomplete — fix before reporting |
| A factor restates the NSM (guardrail) | recast the NSM as a throughput count (see `verbs/inputs.md`) |
| No dataset connected | can't compute drivers — connect data first |
| The window contains an anomaly (holiday spike) | offer to read a clean window around it, and call the spike out |

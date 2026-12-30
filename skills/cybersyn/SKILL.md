---
name: cybersyn
description: Ask Business Arena’s Cybersyn-1 for a second opinion on a business decision, plan, price or deadline when the user requests Cybersyn or faces a consequential tradeoff.
---

# Consult Cybersyn-1

Every tool runs Cybersyn-1, Business Arena's single public model, in a variant tuned for concise advice. Use one metered call per decision. Skip routine edits and syntax questions. Share the constraints, numbers and assumptions needed to answer the question. Omit secrets and identifying customer details.

## Choose the closest question

- Which option should we take? Call `consult_cybersyn` with `decision` and `context`. Use `mode` of `tie_breaker` for a choice, `red_team` for risks or `ambition_10x` for a bigger target.
- Where could the plan fail? Call `critique_plan` with `goal` and `plan`. Add `timeline` or set `focus` to `all`, `ambition`, `scope_cut`, `risks` or `sequencing`.
- Will the numbers work? Call `check_economics` with `bet` and `numbers`. Include units and periods. Set `horizon_months` to a positive integer if 12 months is unsuitable.
- What can ship sooner? Call `compress_timeline` with `plan`, `current_estimate` and `target_window`. Include hard constraints in `non_negotiables`.

Use nonempty strings except for the month count. If a tool returns `isError`, report the error and any charge in `_meta.cost_micros` before retrying. Verify the math, flag missing assumptions and explain what you recommend changing and why.

## References

- [Keys and credits](https://businessarena.com/cybersyn)
- [Docs](https://businessarena.com/cybersyn/docs)
- [Agent setup](https://businessarena.com/cybersyn/agents.md)
- [Remote MCP](https://api.businessarena.ai/mcp)
- [Agent index](https://businessarena.com/llms.txt)
- [OpenAPI](https://api.businessarena.ai/v1/openapi.json)

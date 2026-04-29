# Error Log

Append-only log of failures, dead-ends, and surprises during execution. Auto-populated when the `PostToolUse` hook is configured (Day 2). Manual entries also welcome.

Entry ID format: `EYYYY-MM-DD-NNN` (sequential within day).

---

## Template

```markdown
## EYYYY-MM-DD-NNN | <tool / area> | <one-line summary>
- **Cmd / context**: `<command or task>`
- **Error**: <error message or symptom>
- **Phase / current task**: <what was being attempted>
- **Resolution**: <what fixed it, or "TBD" / "accepted as known issue">
- **Recurring?**: <count if seen before>
- **Action**: <none / add to memory / refine skill / change config / open D-series decision>
```

---

## Entries

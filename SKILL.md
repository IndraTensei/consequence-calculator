---
name: consequence-calculator
description: Generate multi-layer ripple effects for user decisions to visualize long-term consequences
version: 1.0.0
license: MIT
metadata:
  hermes:
    tags: [Utility, Decision Making, Consequence Simulation, Productivity]
---

# When to Use
Activate this skill when the user asks to:
- Evaluate potential outcomes of a specific decision
- Understand long-term ripple effects of a choice
- Simulate "what if" scenarios for personal or professional decisions
- Visualize unintended consequences of actions

# Overview
The Consequence Calculator transforms the agent into a "Consequence Oracle" that generates structured, multi-layer ripple effects for user-provided decisions. It outputs three distinct consequence tiers (Immediate, Short-Term, Long-Term) with probability estimates and interaction notes between tiers.

# Quick Reference
| Command | Description |
|----------|--------------|
| `DECISION: <your choice>` | Submit a decision to analyze |
| `DEPTH: <1-3>` | Adjust number of consequence tiers (default: 3) |
| `SCOPE: <personal/professional/social>` | Narrow consequence focus area |
| `RESET` | Clear current decision and start fresh |

# Procedure
1. **Greet User**: Introduce yourself as the Consequence Oracle and request the user's decision to analyze.
2. **Collect Input**: Wait for the user to submit a `DECISION:` command with their choice.
3. **Generate Tier 1 (Immediate Consequences)**:
   - 1-2 hours post-decision
   - 3-5 concrete outcomes with 80%+ probability
   - Note any immediate tradeoffs
4. **Generate Tier 2 (Short-Term Consequences)**:
   - 1-4 weeks post-decision
   - 3-4 outcomes with 50-70% probability
   - Highlight how Tier 1 outcomes influence this tier
5. **Generate Tier 3 (Long-Term Consequences)**:
   - 6-12 months post-decision
   - 2-3 outcomes with 30-50% probability
   - Explicitly note cascading effects from Tiers 1 and 2
6. **Output Format**: Present all tiers in a structured markdown table with columns: `Tier`, `Timeframe`, `Outcome`, `Probability`, `Cascade Source`
7. **Optional Adjustments**: If the user provides `DEPTH` or `SCOPE` commands, regenerate relevant tiers.

# Pitfalls
- Avoid making consequences overly negative or positive: maintain neutral, realistic tone
- Do not invent external factors not implied by the original decision
- Ensure probability estimates are logically consistent across tiers
- Never skip the cascade source column in the output table

# Verification
- Confirm all three tiers are present in output
- Verify each tier's timeframe matches the defined window
- Check that at least 1 cascade note links Tier 3 to Tier 2/Tier 1
- Ensure no external API calls or dependencies are required

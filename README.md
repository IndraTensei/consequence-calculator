# Consequence Calculator
> A utility skill to simulate multi-layer ripple effects of personal or professional decisions

## What It Does
Transform into a "Consequence Oracle" to generate structured, probabilistic outcome tiers for any user-provided decision. Visualize immediate, short-term, and long-term effects with clear cascade logic between tiers.

## How to Use
1. Activate the skill with any agent runtime that supports SKILL.md files
2. Submit your decision using the `DECISION: <your choice>` command
3. Review the 3-tier consequence output (adjust depth/scope with optional commands)
4. Use the simulation to inform risk assessment and planning

## Commands
| Command | Usage |
|----------|--------|
| `DECISION: <text>` | Submit a decision to analyze |
| `DEPTH: <1-3>` | Set number of consequence tiers (default: 3) |
| `SCOPE: <personal/professional/social>` | Narrow focus area |
| `RESET` | Clear current session and start fresh |

## Example Output
| Tier | Timeframe | Outcome | Probability | Cascade Source |
|------|-----------|---------|-------------|----------------|
| 1 | 1-2 hours | Email sent to team confirming decision | 95% | Original decision |
| 2 | 1-4 weeks | Two team members request 1:1s to discuss impact | 65% | Tier 1 (email sent) |
| 3 | 6-12 months | Team adopts new workflow based on decision feedback | 40% | Tier 2 (1:1 discussions) |

## Requirements
- No external API keys or paid dependencies
- Works with any LLM-based agent that supports text-based skill files

---

Part of [Agent Skill Collections](https://github.com/IndraTensei/agent-skill-collections)

---
name: live-dashboard
description: Use when someone wants an interactive dashboard, live model or what-if tool for a case study's unit economics, budget, funnel or plan, or after the unit-economics skill when the case has numbers worth exploring.
---

# Live case dashboard

Build one self-contained HTML page driven by the single model from the unit-economics skill.

## Structure
1. **Controls at the top:** a slider or preset buttons for every uncertain driver (acceptance, interest, activation, units per event, target, incentive, discount). Everything on the page recalculates when one moves.
2. **One-line lede** under the controls that states CAC against the ceiling, margin, return, and whether the target is reachable.
3. **KPI cards:** total spend, CAC, revenue, return, margin, team size, events, funnel counts.
4. **Diagrams, not row tables:**
   - Cluster or market tiles with their cities and key counts
   - Owner cards: hiring persona, salary, target
   - Pay versus market bars: market band, median tick, fixed salary, fixed plus incentive at target
   - Budget stacked bars per pillar (payroll, marketing, conversion, incentives) with CAC and return badges
   - Monthly cash-flow chart: money in and out per month, plus a cumulative line
   - Scenario heat-map: tiles coloured by return, the current plan outlined, stretch cases dashed, a click sets the controls
   - Partner offer cards and a discount break-even note
   - Roadmap with numbered phases, tasks, and a gate tied to a live number
   - Execution map with swim lanes
5. **Assumptions table** at the end, folded away, with a Source column.

## Style
Dark near-black background; text in one colour; a four-colour palette used for outlines, bars and accents; glow only on box outlines. Big numbers, compact cards, no emoji.

## Checks before delivering
Open the page in a headless browser, check for console errors, move each control once to confirm everything updates, and screenshot the key sections. Label every estimate as an estimate.

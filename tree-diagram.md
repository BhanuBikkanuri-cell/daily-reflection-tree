# Reflection Tree — Structure Diagram

```mermaid
flowchart TD
    START([🌙 START\nOpening greeting]) --> A1_OPEN

    subgraph AXIS1 ["AXIS 1: Locus of Control — Victim vs Victor"]
        A1_OPEN[Q: Weather metaphor\nfor today] --> A1_D1{Route on\nweather}
        A1_D1 -- Positive/Mixed --> A1_Q_AGENCY_HIGH[Q: Why did things\ngo well?]
        A1_D1 -- Negative/Stormy --> A1_Q_AGENCY_LOW[Q: What was your\nfirst instinct?]
        A1_Q_AGENCY_HIGH --> A1_D2_HIGH{Route on\nagency}
        A1_Q_AGENCY_LOW --> A1_D2_LOW{Route on\nagency}
        A1_D2_HIGH -- Internal --> A1_Q_FOLLOW_INT
        A1_D2_HIGH -- External --> A1_Q_FOLLOW_EXT
        A1_D2_LOW -- Internal --> A1_Q_FOLLOW_INT
        A1_D2_LOW -- External --> A1_Q_FOLLOW_EXT
        A1_Q_FOLLOW_INT[Q: One small choice\nyou made\n🔵 axis1:internal] --> A1_D3
        A1_Q_FOLLOW_EXT[Q: A choice you had\nbut didn't take\n🔴 axis1:external] --> A1_D3
        A1_D3{Route on\naxis1 signal} -- internal --> A1_R_INT[💬 Reflection:\nYou stayed in\nthe driver's seat]
        A1_D3 -- external --> A1_R_EXT[💬 Reflection:\nHard days pull\nattention outward]
    end

    A1_R_INT --> BRIDGE_1_2
    A1_R_EXT --> BRIDGE_1_2
    BRIDGE_1_2[🌉 Bridge:\nFrom how you moved\nto what you brought]

    subgraph AXIS2 ["AXIS 2: Orientation — Contribution vs Entitlement"]
        A2_OPEN[Q: Morning energy\nand intention] --> A2_D1{Route on\norientation}
        A2_D1 -- Giving/Curious --> A2_Q_CONTRIB[Q: Real moment of\ngiving today\n🔵 axis2:contribution]
        A2_D1 -- Self-focused --> A2_Q_ENTIT[Q: Frustrations\naround fairness\n🔴 axis2:entitlement]
        A2_Q_CONTRIB --> A2_Q_FOLLOW
        A2_Q_ENTIT --> A2_Q_FOLLOW
        A2_Q_FOLLOW[Q: Moment of choice\nabout how much to give] --> A2_D2
        A2_D2{Route on\naxis2 signal} -- contribution --> A2_R_CONTRIB[💬 Reflection:\nYou moved with a\ngiving posture]
        A2_D2 -- entitlement --> A2_R_ENTIT[💬 Reflection:\nNaming the gap\nis step one]
    end

    BRIDGE_1_2 --> A2_OPEN
    A2_R_CONTRIB --> BRIDGE_2_3
    A2_R_ENTIT --> BRIDGE_2_3
    BRIDGE_2_3[🌉 Bridge:\nFrom what you gave\nto who you gave it for]

    subgraph AXIS3 ["AXIS 3: Radius — Self-Centrism vs Altrocentrism"]
        A3_OPEN[Q: Who was in the\npicture with you?] --> A3_D1{Route on\nradius}
        A3_D1 -- Just me --> A3_Q_SELF[Q: What prompted\nthinking of others?\n🔴 axis3:self]
        A3_D1 -- Team/Others --> A3_Q_OTHER[Q: How did holding\nothers change things?\n🔵 axis3:altro]
        A3_Q_SELF --> A3_Q_FOLLOW
        A3_Q_OTHER --> A3_Q_FOLLOW
        A3_Q_FOLLOW[Q: What was\ntoday for?] --> A3_D2
        A3_D2{Route on\naxis3 signal} -- self --> A3_R_SELF[💬 Reflection:\nThe bigger frame\nis there when ready]
        A3_D2 -- altro --> A3_R_ALTRO[💬 Reflection:\nSelf-transcendence:\nyou felt it today]
    end

    BRIDGE_2_3 --> A3_OPEN
    A3_R_SELF --> SUMMARY
    A3_R_ALTRO --> SUMMARY

    SUMMARY[📋 SUMMARY\nInterpolated reflection\nacross all 3 axes] --> END([👋 END\nSee you tomorrow.])
```

## Node Count Summary

| Type | Count |
|------|-------|
| start | 1 |
| question | 10 |
| decision | 7 |
| reflection | 6 |
| bridge | 2 |
| summary | 1 |
| end | 1 |
| **Total** | **28** |

## Signal Tallying Logic

```
Each question node is tagged with a signal: "axis1:internal" or "axis1:external" etc.
As the employee answers, state accumulates:

state.signals = {
  axis1: { internal: 0, external: 0 },
  axis2: { contribution: 0, entitlement: 0 },
  axis3: { self: 0, altro: 0 }
}

Decision nodes with routes_on_signal:true compare:
  state.signals.axis1.internal > state.signals.axis1.external → route to A1_R_INT
  else → route to A1_R_EXT
```

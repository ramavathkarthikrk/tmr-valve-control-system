# Fault-Tolerant Hardware Control System for Rocket Propulsion Valves
**Internship · Satish Dhawan Space Centre (SDSC-SHAR), ISRO · Jan 2025 – Feb 2025**
Guide: Mr. Chiranjeevi Santosh Kumar, Sci/Engr 'SF'

> Summary only. ISRO design details are not published.

## What I did
- Developed a **fault-tolerant motorized valve control system** using **Triple Modular Redundancy (TMR)** for high-reliability actuation
- Designed and implemented the **hardware control system** for precise valve actuation in propulsion and fluid-flow systems

## Triple Modular Redundancy
Three identical controllers compute the same command. A **majority voter** passes on whatever at least two of them agree on, so any single faulty channel is outvoted.

```mermaid
flowchart LR
    IN[Command input] --> C1[Controller A]
    IN --> C2[Controller B]
    IN --> C3[Controller C]
    C1 --> V{Majority voter<br/>2-out-of-3}
    C2 --> V
    C3 --> V
    V --> DRV[Motor driver] --> VALVE[Motorized valve]
    VALVE -. position feedback .-> IN
```

Voter logic: **out = A·B + B·C + A·C**

| A | B | C | out |
|---|---|---|---|
| 0 | 0 | 1 | 0 ← C faulty, outvoted |
| 1 | 0 | 1 | 1 ← B faulty, outvoted |
| 1 | 1 | 1 | 1 |

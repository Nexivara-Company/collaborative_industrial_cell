# 04 · System architecture

[← Back to README](../README.md)

## Control layers

```mermaid
flowchart LR
    subgraph Sensing
        CAM["Overhead depth camera<br/>15 Hz"]
        ENC["Belt encoder<br/>0.1 mm/count"]
        EYE["Photo-eye"]
        VAC["Vacuum switch"]
    end
    subgraph Perception
        POSE["Pose estimation<br/>standing / lying, centre, axis"]
        TRK["Line tracker<br/>encoder-stamped tracks"]
    end
    subgraph Coordination
        CLM["Can claiming<br/>belt halves, pick spacing"]
        SLT["Slot allocation<br/>tray halves"]
        ZON["Zone interlocks<br/>belt zone, tray zone"]
    end
    subgraph Motion
        PRG["Robot programs<br/>R1 · R2"]
        MOT["Motion layer<br/>IK, straight-line and joint moves,<br/>cobot speed limits"]
    end
    SSM["Speed and separation<br/>monitoring"]
    BELT["Conveyor drive"]

    CAM --> POSE --> TRK
    ENC --> TRK
    TRK --> CLM --> PRG
    SLT --> PRG
    ZON <--> PRG
    VAC --> PRG
    PRG --> MOT --> ROB["Robot arms"]
    SSM -. "speed override" .-> MOT
    ROB -. "arm geometry" .-> SSM
    EYE --> BELT
```

The **perception** layer turns pixels into tracked can poses. **Coordination** decides who does what and where. **Motion** turns decisions into safe, speed-limited trajectories. **Speed and separation monitoring** sits underneath everything as the safety backstop.

## Robot cycle

```mermaid
stateDiagram-v2
    [*] --> Waiting
    Waiting --> Approach: claim a ready track on own half
    Approach --> TouchAndSeal: line-track the can, descend
    TouchAndSeal --> Approach: no seal (retry once)
    TouchAndSeal --> Lift: vacuum confirmed
    Lift --> StandUp: can was lying
    Lift --> Staging: can was standing
    StandUp --> Staging: rotate 90° in place
    Staging --> Place: tray zone granted
    Place --> Return: release, retract high
    Return --> Waiting
```

| Phase | What happens |
|---|---|
| **Approach** | The target pose is predicted from the track plus encoder travel. The tool lines up above the moving can at full height before descending, so it never cuts across a can. |
| **Touch and seal** | The cup advances slowly along the approach axis until the vacuum switch confirms the seal, then holds where it sealed. |
| **Stand-up** | A lying can, gripped on its lid, is rotated 90° by one joint move solved for the best posture. It now hangs upright under the cup. |
| **Place** | The tool pose is corrected using where the can sits in the tool: lateral offset from vision, depth from the touch event. The can lands centred and vertical. |

## Two-robot coordination

| Layer | Rule | Why |
|---|---|---|
| **Work division** | Each robot owns its half of the belt and the matching three columns of the tray | Paths stay on the robot's own side; the robots never target the same slot |
| **Belt-zone interlock** | One robot works the belt at a time, from claiming a can until it reaches its staging point | Stand-up moves of lying cans sweep a large volume next to the belt |
| **Tray-zone interlock** | One robot at a time inside the tray zone; released only when the departing tool has left it | Adjacent slots leave only ~22 mm between cups |
| **Own-side routing** | Long moves are straight lines in space, executed as chains of short joint moves | Single joint-space moves swing in wide arcs across the centreline |
| **Speed and separation monitoring** | Both arms are modelled as capsules. Each arm's intended motion is predicted 40–200 ms ahead, and the arm closing the gap is slowed; if both stall, the yielding arm backs off along its path | Safety backstop under the interlocks |
| **Cobot speed limits** | Joint and tool speed caps | At higher speeds no monitor can brake in time |

Priority for speed and separation monitoring: picking on the belt > standing still > carrying > returning. A stationary arm keeps right of way, so a moving arm can never drive into a parked one.

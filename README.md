# Examination Response System

A software simulation of a four-team quiz response system implemented with digital logic—no microcontroller.

> **[▶ Open the Live Demo](https://http://muneebch.me/Examination-Response-System//Examination-Response-System/)**

## Overview and features

The Examination Response System accepts answers from four independent teams. Each team's answer is encoded, stored, and locked on submission. A teacher selects the correct answer and evaluates the round; matching locked answers receive one point.

- Four independent teams select answers **A, B, C, or D**, encoded as **00, 01, 10, or 11**.
- **SUBMIT** locks the selected answer.
- The teacher selects the correct answer using the control panel.
- **EVAL** scores correct locked answers once per question.
- **Question Reset** clears selections and locks while keeping scores.
- **Score Reset** clears all scores.
- Scores range from **0–9** and are displayed in BCD on 7-segment displays.
- The web simulator includes a 14-check self-test and a scripted demo.

This is a solo project for the **Digital Logic Design Lab** at COMSATS University Islamabad, Sahiwal Campus. The instructor approved a software-only submission.

## System block diagram

```mermaid
flowchart LR
    A["Team answer buttons<br/>A, B, C, D"] --> ENC["Encoder<br/>74LS32"]
    ENC --> SEL["Selection register<br/>74LS175"]
    SEL --> LOCK["Lock flip-flop<br/>74LS74"]
    LOCK --> CMP["Comparator<br/>74LS86 + 74LS02"]
    CMP --> GATE["Score gate<br/>74LS10"]
    GATE --> CTR["BCD counter<br/>74LS90"]
    CTR --> DEC["Decoder<br/>74LS47"]
    DEC --> DISP["7SEG-COM-ANODE"]

    TEACH["Teacher correct-answer selector"] -- "T1 / T0" --> CMP
    EVAL["Evaluate-once logic"] -- EVP --> GATE
    QRST["Q_RST"] -- "clear" --> SEL
    QRST -- "clear" --> LOCK
    QRST -- "clear" --> EVD["Evaluated flag"]
    SRST["S_RST"] -- "clear" --> CTR
```

## DLD concepts used

- **Combinational logic:** OR-gate answer encoder, XOR/NOR comparator, and NAND score gating.
- **Sequential logic:** D flip-flops and edge-triggered clocking.
- **Binary encoding:** four answers represented by two bits.
- **Asynchronous reset:** question reset clears selection, lock, and evaluated state.
- **BCD ripple counter:** per-team score counts from 0 through 9 and wraps to 0.
- **BCD-to-7-segment decoding:** 74LS47 drives each common-anode display.
- **Common-anode display** operation and segment current-limiting resistors.
- **TTL input biasing:** pull-down resistors provide defined button-input levels.

## Components

The allocation column describes the circuit function by team or shared control. See the Proteus schematic for the exact placed instances and wiring.

| IC / component | Role | Quantity / allocation |
|---|---|---|
| 74LS32 | OR logic for answer encoding and answer-present detection | One per team |
| 74LS08 | AND logic for selection clocking and shared EVP generation | One team clock gate per team; one shared EVP gate |
| 74LS175 | Stores the selected two-bit answer and selected flag | One per team |
| 74LS74 | Team answer lock and shared evaluate-once state | One lock flip-flop per team; one shared evaluated flip-flop |
| 74LS86 | XOR comparison of stored and teacher-answer bits | One per team |
| 74LS02 | NOR combination for the match signal | One per team |
| 74LS10 | NAND score-clock gate | One score gate per team |
| 74LS90 | BCD score counter | One per team |
| 74LS47 | BCD-to-7-segment decoder/driver | One per team |
| 74LS04 | Inverts EVAL to produce EVAL_N | Shared |
| 7SEG-COM-ANODE | Displays the team's BCD score | One per team |
| LED-GREEN | Indicates stored bits, selection, and lock | Four per team |
| 330 ohm resistors | 7-segment segment current limiting | Display segment paths |
| 1k pull-down resistors | Keep TTL button inputs at a defined low level when released | Button inputs |
| BUTTON | Team answer/submit controls and teacher controls | Five per team; shared EVAL, Q_RST, and S_RST |
| LOGICSTATE | Proteus simulation logic source where used | As placed in the schematic; one driver per net |

## Logic equations

```text
CD = C + D ; BD = B + D ; ANY = A + B + C + D ; CLK_SEL = ANY . NLOCK
S1 <- CD, S0 <- BD, SELD <- 1   on rising edge of CLK_SEL
LOCK <- SELD                    on rising edge of SUBMIT
MATCH_RAW = NOR(S1 xor T1, S0 xor T0)
EVP = EVAL . NEVD ; evaluated flag set when EVAL is released
SCORE_CLK_N = NAND(MATCH_RAW, LOCK, EVP) -> 74LS90 clock (falling edge)
```

## Evaluate-once circuit

The shared evaluate-once path uses these Proteus designators and pins:

1. The **EVAL** button (**R62**, **1k pull-down**) drives **U33:A**, a 74LS04 inverter that produces **EVAL_N**.
2. **EVAL_N** clocks **U5:B**, the second flip-flop in a 74LS74. Pins **10** and **12** are tied to **+5V**, pin **13** (**/CLR**) is **Q_RST**, and pin **11** (**CLK**) is **EVAL_N**.
3. Pin **8** (**/Q**) provides **NEVD**.
4. **U34**, an AND gate, combines **EVAL** and **NEVD** to produce **EVP**, which is shared by all four teams.

The evaluated flag is set when EVAL is released. Consequently, the first EVAL press enables scoring; additional presses do not score again until Question Reset clears the flag.

## Design notes

- Use **1k pull-down resistors** (including R6, R62, etc.) on all 74LS button inputs. A 74LS input sources about **0.4 mA**; a **10k** resistor can leave the input near **4 V**.
- Every net must have exactly one driver. A duplicate LOGICSTATE on **U8 (74LS175) pin 1** caused contention on Q_RST and was removed.
- After starting the Proteus simulation, press **Q_RST** and **S_RST** once.
- Press one answer button at a time.
- Do not change the teacher answer or press **SUBMIT** while **EVAL** is held.
- The score wraps from **9 to 0**.

## Screenshots and demo

![Proteus schematic for the Examination Response System](assets/schematic.png)

*Proteus circuit schematic.*

- [View or download the schematic PDF](assets/schematic.pdf).
- [Watch the Proteus demo video](assets/demo.mp4). The demo shows all four 7-segment displays incrementing to 1 on evaluation. GitHub does not play this video inline in a README.

## How to run

### Proteus 8 Professional

1. Open [`proteus/Examination_Response_System.pdsprj`](proteus/Examination_Response_System.pdsprj) in Proteus 8 Professional.
2. Press **Play**.
3. Press **Q_RST**, then **S_RST**.
4. Select team answers, submit them, set the teacher answer, and evaluate.

### Web simulator

Open the [live simulator](https://http://muneebch.me/Examination-Response-System//Examination-Response-System/) or open [`docs/index.html`](docs/index.html) locally in a browser. Click **Run self-test** to run its 14 checks.

## Verification

The web simulator's self-test checks the following behaviors:

| # | Test |
|---:|---|
| 1 | Reset state is clean |
| 2 | Submit without a selection does not lock |
| 3 | A–D encode as 00, 01, 10, and 11 |
| 4 | Last answer press wins before submission |
| 5 | Submit locks the selected answer |
| 6 | Answer presses and extra Submit are ignored after lock |
| 7 | A wrong teacher answer gives no score |
| 8 | Question Reset clears locks but keeps the score |
| 9 | A correct answer scores +1 on EVAL press |
| 10 | A second EVAL press does not score again |
| 11 | A team that did not submit does not score |
| 12 | Answer A (00) scores correctly |
| 13 | The score wraps from 9 to 0 |
| 14 | Score Reset clears scores but keeps locks |

## Repository structure

```text
Examination-Response-System/
├── assets/
│   ├── demo.mp4
│   ├── schematic.pdf
│   └── schematic.png
├── docs/
│   └── index.html
├── proteus/
│   └── Examination_Response_System.pdsprj
├── .gitignore
└── README.md
```

## Author and acknowledgements

- **Author:** Muhammad Muneeb Ur Rehman
- **Roll number:** FA25-BCS-118
- **Project:** Solo project
- **Course:** Digital Logic Design Lab
- **Institution:** COMSATS University Islamabad, Sahiwal Campus
- **Instructor:** Sir Kashif Rao
- **GitHub:** [M-Muneeb118](https://github.com/M-Muneeb118)
- **Software-only submission:** Approved by the instructor

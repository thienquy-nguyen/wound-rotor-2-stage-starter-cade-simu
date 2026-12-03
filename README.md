# ⚡ Two-Stage Rotor Resistance Starter for a Wound-Rotor Induction Motor

Automatic two-stage starting control for a 3-phase wound-rotor induction
motor using time-delayed rotor resistance cut-out, with thermal overload
protection. Designed and simulated in **CADe SIMU**.

## 📌 Project Overview
- **Application:** Industrial motor control, high-torque / low-inrush starting
- **Software:** CADe SIMU v4.0
- **Components:** CB1/CB2 breakers, K1–K3 contactors, T2/T3 on-delay
  timers, OL overload relay, rotor resistor banks R2/R3, ON/OFF
  pushbuttons, indicator lamp

## 🎬 Simulation Demonstration
![Demo](wound-rotor-2-stage-starter.gif)

## 📐 Operation Principle
1. **Start:** ON energizes K1 (self-holding). The stator is supplied with
   full rotor resistance (R2 + R3) inserted: low inrush, high starting torque.
2. **Stage 1:** After T2 elapses, K2 shorts resistor bank R2.
3. **Stage 2:** After T3 elapses, K3 shorts resistor bank R3; the rotor is
   fully short-circuited and the motor runs at rated speed.
4. **Protection:** OFF or an OL trip de-energizes the whole control circuit.

## 🚀 How to Run
Download and launch CADe SIMU (Default Access Code: 4962).

Clone or download this repository:

Bash git clone https://github.com/thienquy-nguyen/wound-rotor-2-stage-starter-cade-simu.git. Open the wound-rotor-2-stage-starter file in CADe SIMU.

Press Play (Simulation Mode) to interact with push buttons and test.

✉️ Contact & Portfolio Thien Quy Nguyen
Automation & Control Engineering Student | Vietnam Aviation Academy (VAA)

Email: quynt.automation@gmail.com

LinkedIn: Thien Quy Nguyen

GitHub: thienquy-nguyen

## 📂 Repository Structure
├── wound-rotor-2-stage-starter      # CADe SIMU source
├── wound-rotor-2-stage-starter.pdf  # Schematic export
├── wound-rotor-2-stage-starter.gif  # Demo
└── README.md

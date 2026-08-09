# Interview Presentation Guide: Temperature Alert System

## 🎤 How to Present This Project (Elevator Pitch)
"The **Temperature Alert System** is a SystemVerilog hardware module designed to monitor sensor signals and filter out transient electromagnetic noise. My partner Varun and I implemented a parameterized counter-based glitch filter to prevent false alarms, verified RTL logic with Icarus Verilog testbenches, and automated test regression checks using GitHub Actions CI."

---

## 💡 Key Architectural & Technical Highlights
- **Parameterized Design**: Easily adjustable filter duration (`FILTER_CYCLES`) via SystemVerilog parameter overriding.
- **Glitch Immunity**: Rejects high-frequency noise spikes shorter than the parameterized threshold.
- **Automated CI Workflow**: Self-checking testbenches run automatically on GitHub Actions upon every code update.

---

## ❓ Common Interview Questions & Prepared Humble Answers

### Q1: "How does the parameterized glitch filter work in hardware?"
> **Answer**: *"We designed an internal counter that increments on every system clock edge as long as the raw sensor alert signal is HIGH. If the signal drops LOW before reaching `FILTER_CYCLES`, the counter resets immediately to zero. The filtered output alert is asserted only when the signal persists continuously for the full `FILTER_CYCLES` duration."*

### Q2: "How did you verify this design against noise in simulation?"
> **Answer**: *"I wrote self-checking SystemVerilog testbenches that feed simulated noise pulses (1-2 clock cycles wide) followed by true temperature alerts. The testbench asserts that noise pulses produce zero output transitions, while valid alerts trigger the expected output after exact clock delays."*

### Q3: "What challenges did you face when configuring automated CI?"
> **Answer**: *"Integrating Icarus Verilog into GitHub Actions required ensuring non-zero exit codes were properly returned whenever a testbench assertion failed. Setting up automated VCD waveform dumping helped us quickly debug failing test cases during regression runs."*

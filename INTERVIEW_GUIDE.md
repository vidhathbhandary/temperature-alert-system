# Interview Presentation & Deep Technical Q&A Guide: Temperature Alert System

## 🎤 How to Present This Project (Elevator Pitch)
"The **Temperature Alert System** is a SystemVerilog hardware module designed to monitor sensor signals and filter out transient electromagnetic noise. My partner Varun and I implemented a parameterized counter-based glitch filter to prevent false alarms, verified RTL logic with Icarus Verilog testbenches, and automated test regression checks using GitHub Actions CI."

---

## 💡 Key Architectural & Technical Highlights
- **Parameterized Design**: Easily adjustable filter duration (`FILTER_CYCLES`) via SystemVerilog parameter overriding.
- **Glitch Immunity**: Rejects high-frequency noise spikes shorter than the parameterized threshold.
- **Automated CI Workflow**: Self-checking testbenches run automatically on GitHub Actions upon every code update.

---

## ❓ Deep Technical Interview Questions & Prepared Humble Answers

### Q1: "How does your glitch filter distinguish between real temperature spikes and transient noise?"
> **Humble Answer**: *"We designed a parameterized counter that increments as long as the sensor alert line stays high. If the alert signal drops low before the counter reaches a pre-configured threshold parameter `FILTER_CYCLES`, the counter resets immediately, ignoring the brief pulse as noise. The output alert only triggers if the signal remains continuously active across all `FILTER_CYCLES`. This allowed us to tune noise immunity without modifying the core state machine."*

### Q2: "Did your module use synchronous or asynchronous reset, and why is that choice important?"
> **Humble Answer**: *"We implemented active-low asynchronous reset with synchronous de-assertion (`always_ff @(posedge clk or negedge rst_n)`). Asynchronous reset guarantees that registers immediately enter a safe default state upon power-up without waiting for an active clock edge, while synchronous release prevents reset recovery and removal timing violations across clock cycles."*

### Q3: "If the temperature alert signal comes from an asynchronous clock domain, how do you prevent metastability?"
> **Humble Answer**: *"An asynchronous input signal can violate flip-flop setup/hold times. To prevent metastability, we route the raw sensor signal through a two-flip-flop synchronizer (`2FF synchronizer`) before feeding it into the counter logic. This allows transient voltage states to settle safely before driving the internal digital logic."*

### Q4: "What SystemVerilog constructs in your testbench are NOT synthesizable into physical hardware gates?"
> **Humble Answer**: *"In our testbench, we used non-synthesizable simulation constructs like `#10` time delays, `initial` blocks, `$display()`, and `$finish`. In our synthesizable RTL module (`temperature_filter.sv`), we strictly adhered to synthesizable constructs such as `always_ff`, `always_comb`, `if-else`, and parameterized logic."*

### Q5: "How did you structure your testbench to verify this RTL design in CI?"
> **Humble Answer**: *"I wrote self-checking SystemVerilog testbenches that generate both clean temperature signals and high-frequency noise spikes. The testbench asserts expected state transitions against hardware outputs. Varun and I integrated Icarus Verilog into GitHub Actions CI so every pull request automatically runs our test suite, catching regression bugs early."*

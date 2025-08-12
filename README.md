🚦 4-Way Traffic Light System – Logisim Simulation
📌 Project Overview
This project is a digital logic simulation of a 4-way traffic light control system, built in Logisim. It demonstrates how digital electronics, counters, and clock signals can be used to automate traffic signal control for an intersection.

The system uses:

Synchronous counters for timing

Flip-flops for state memory

Decoders for selecting the correct light outputs

Clock circuits to manage timing intervals

The circuit ensures non-conflicting light sequences for all four directions, simulating real-world traffic control logic.

🎯 Objectives
Implement a realistic 4-way traffic light using digital logic.

Learn and apply concepts of:

Sequential circuits

Synchronous counters

Flip-flops

Clock generation

Output decoding

Demonstrate the role of timing and synchronization in embedded systems.

🛠 Components Used
Clock Signal Generator – Sets the base timing for light changes.

Two Flip-Flops – Used for storing and updating traffic light states.

Synchronous Counter – Controls timing intervals for each light phase.

Decoder (e.g., 2-to-4) – Selects which light is active based on counter output.

LEDs – Represent red, yellow, and green lights for each direction.

Logic Gates – For controlling transitions and ensuring safe sequences.

🔄 Working Principle
Clock Generation:

A clock pulse drives the synchronous counter.

Pulse frequency determines how long each light stays active.

Counting & State Transition:

The synchronous counter changes its binary output on every clock pulse.

The binary output represents the current phase of the traffic lights.

Decoding:

A decoder translates counter output into specific control signals for each set of lights.

Light Control:

LEDs are activated according to the decoded signals:

Green for one road while Red for others.

Yellow for transition between Green and Red.

Safety Delay:

Yellow lights give a buffer time before another road’s green light activates.

📋 Features
Fully synchronous clocking for precise timing.

No conflicting signals — prevents two green lights for crossing directions.

Adjustable clock speed to simulate different traffic conditions.

Modular design for easy modification (e.g., adding pedestrian signals).

⚙️ Clock & Counter System
Type of Counter: Synchronous counter (all flip-flops triggered simultaneously by the same clock).

Why Synchronous? Avoids ripple delays, ensures predictable light switching, and prevents unsafe brief states.

Two Flip-Flops: Used to hold and update the traffic light state reliably without glitches.

📂 File Contents
4 way traffic simulation.circ → The Logisim project file.

README.md → This documentation.

▶️ How to Run
Install Logisim (Download here).

Open the traffic_light.circ file in Logisim.

Start the simulation by toggling the clock or running it automatically.

Observe the light sequence for all four directions.


<img src="images/banner.svg" width="100%" alt="Arpit Aggarwal, making electrons behave">

Hi, I'm Arpit. I study Electronics and Electrical Communication Engineering at IIT Kharagpur.

I work in three domains of electronics: analog circuits, digital design on FPGAs, and circuit boards for robots. Analog is my favourite, because I have an intuition for it and I try to learn it from the fundamentals. I like to design a circuit and then work out where, and why, it behaves differently from the textbook.

## Projects

<table>
<tr>
<td width="46%"><a href="https://github.com/arpitaggarwal9584/winter_proj_2026"><img src="images/card_analog.svg" alt="Cartoon of an amplifier chip making a small wave bigger"></a></td>
<td>
<b><a href="https://github.com/arpitaggarwal9584/winter_proj_2026">Analog chip design</a></b><br>
<i>Taking textbook circuits all the way to a chip layout</i><br><br>
Textbooks draw an amplifier and an oscillator with ideal parts and perfect wires. This project designed both for a real chip process, down to the shapes a factory would print.<br><br>
Both work in simulation. The surprise was the wiring: the first oscillator layout was far too slow until its transistors moved closer together. No chip was made.
</td>
</tr>
<tr>
<td><a href="https://github.com/arpitaggarwal9584/IGVC_pcb_pdb_board"><img src="images/card_power.svg" alt="Cartoon of a battery feeding a power board, which feeds a small vehicle"></a></td>
<td>
<b><a href="https://github.com/arpitaggarwal9584/IGVC_pcb_pdb_board">Power board for a self-driving vehicle</a></b><br>
<i>Keeping a vehicle's electronics safe when something goes wrong</i><br><br>
The computer, the sensors and the safety electronics of a student team's vehicle share one battery. This board gives each the voltage it needs. A fault in one 12 V cable blows only that cable's fuse, and the rest keeps running.<br><br>
The circuit passes its design checks. The board is still being laid out.
</td>
</tr>
<tr>
<td><a href="https://github.com/arpitaggarwal9584/AGV_marathon_final"><img src="images/card_fpga.svg" alt="Cartoon of a camera sending a picture to a screen"></a></td>
<td>
<b><a href="https://github.com/arpitaggarwal9584/AGV_marathon_final">Camera to screen, on an FPGA</a></b><br>
<i>Helping a vehicle see, without a processor</i><br><br>
A vehicle must find the outlines of things in its camera picture quickly. In this team project, a circuit finds them while the pixels are still arriving, and shows them on a screen.<br><br>
The first version used a separate memory chip and was never reliable. A smaller picture that fits inside the FPGA works in simulation. The next step is a real board.
</td>
</tr>
</table>

**Also built:** a RISC-V processor in Verilog, for the e-Yantra competition at IIT Bombay.

**Tools**

- Analog: ngspice, xschem, Magic, LTspice
- Digital: Verilog, Icarus Verilog, ModelSim, Quartus
- Boards and robots: KiCad, SimulIDE, ROS 2, Gazebo
- Programming: Python, C

**Say hello:** [LinkedIn](https://linkedin.com/in/arpit-agg)

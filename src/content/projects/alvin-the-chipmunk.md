---
title: 'alvin'
type: 'project'
headline: 'alvin the CHIPmunk'
searchDescription: 'haha get it (its an ai chip)'
date: '2026-12-21'
tech:
  - 'Digital logic · Computer architecture · Verilog · AI hardware · Systolic arrays'
---

heyo

been a bit! finals were kicking my butt but I was able to make good progress in the past 4 days on my CPU build...

which completely pivoted lol. but hey, plus side is i got to accelerate my learning and jump to the stuff i actually was interested in. good lesson for me on how this is actually my project, why do things that aren't guiding me to where i wanna go.

anyways...

### **i'd like to introduce alvin 🤠**

![image](/blog-img/alvin-the-chipmunk-1797903687252.png)

#### What alvin is

alvin is a tiny AI coprocessor: a 4×4 grid of multiply-accumulate (MAC) units called a systolic array. It's the same idea Google used in their first TPU, just wayyy smaller (theirs had 65,536 MACs, mine has 16).

Every clock tick, each MAC unit does three things at the same time:

- passes its input number to the unit on its right
- passes its weight to the unit below it
- multiplies the two and adds the result to its running total

The numbers ripple through the grid like a wave, and at the end every unit is holding one answer of a matrix multiply. That's basically all a neural network is under the hood: a LOT of matrix multiplies (which are good brain exercises tbh)


![image](/blog-img/alvin-the-chipmunk-1797903836290.png)

### How it's built

I built it one module at a time, each with its own tests:

- **mac_pe**: one multiply-accumulate unit (8-bit signed inputs, 32-bit running total)
- **register8**: my breadboard register lol
- **skew**: delays each row of inputs by one extra tick, so the right numbers meet at the right MAC at the right time. This was the trickiest part to wrap my head around
- **systolic_array**: 16 copies of mac_pe, all wired to their neighbours
- **matmul_unit**: skew + array, so you can feed it plain matrices
- **relu_quant**: turns each 32-bit answer back into an 8-bit number for the next layer (negative → 0, then scale it down)
- **layer_unit**: one full neural net layer

Everything is tested with Python (cocotb). I also wrote a "golden model" in Python that does the exact same integer math as the chip, so I could check the chip's answers number for number.

### Teaching it to read

The model is tiny on purpose: it takes an 8×8 picture of a handwritten digit (64 numbers) and goes 64 → 16 → 10, one score per digit. Very beginner neural net.

1. trained it in PyTorch: 96.67% accuracy
2. squished all the weights down to 8-bit integers so they fit the chip: 96.39%, so barely any accuracy lost
3. ran all 360 test digits through alvin in simulation: the chip matched the Python model on every single number, and got 347/360 right

Then I built a little demo page: you draw a digit, it gets shrunk to 8×8, sent through the simulated chip, and alvin answers. It takes 361 clock cycles per digit. In simulation, that's about 2 seconds because simulating hardware is slow, but on a real chip running at 27 MHz it'd be around 13 microseconds.

### Some numbers I found interesting
When I feed it 4 digits at once, the MACs are busy 84% of the time. One digit at a time? Only 21%, because 3 of the 4 rows sit there doing nothing. This is the same reason GPUs like big batches.

When I ran it through the FPGA build tools, it came out to 16 hardware multipliers and about 800 flip-flops. Small enough to fit on a cheap FPGA board (which also aren't that cheap).


### Being honest about scale

alvin is hundreds to thousands of times slower than the plug-in AI accelerators you can buy, like Google's Coral. And that's ok! Those are custom chips with thousands of MACs, made by big teams over years. Mine has 16 and runs in a simulator.

What I really got out of this is understanding why they're fast: bigger arrays, faster clocks, custom silicon, and a ton of on-chip memory so the math never waits for data. Now I can actually see where the gap comes from.

### What's next

So now we have this adorable thing, obviously we have to make it do *something* important. the plan: turn alvin into a pluggable mini TPU for Arduino.

1. Put it on a real FPGA (a Tang Nano 20K dev board) so it runs in real hardware, not a simulator
2. Teach it gestures: strap a motion sensor (an IMU) to my wrist, record swipes and circles, and train alvin to recognize them
3. Plug it into an Arduino so any Arduino project can ask alvin "what gesture was that?" in microseconds
4. Make it move something: swipe and a servo motor turns. Gesture-controlled robots, here we come
5. Make it faster: pipeline the MACs, grow the grid, and keep the array busy more of the time
6. Maybe even make it a real chip through Tiny Tapeout 👀

The code is all open source on [GitHub](https://github.com/rumezaa/alvin/) if you want to poke around.

### Ruminations ~~

Hardware is all about time. In software, things happen one line after another. In a chip, everything happens at once, and the hard part is making sure the right numbers show up at the right place on the right clock tick. 

Built with Verilog, Icarus Verilog + GTKWave, Python + cocotb, PyTorch, and all of the marvel cinematic universe as background noise.

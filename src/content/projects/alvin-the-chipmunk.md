---
title: 'alvin'
type: 'project'
headline: 'alvin the CHIPmunk'
searchDescription: 'haha get it (its an ai chip)'
date: '2026-12-21'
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

        weights ↓
  inputs → [MAC] → [MAC] → [MAC] → [MAC]
             ↓       ↓       ↓       ↓
  inputs → [MAC] → [MAC] → [MAC] → [MAC]
             ...   (4×4 = 16 MACs)

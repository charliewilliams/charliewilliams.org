+++
title = 'Organ Donor'
period = '2018'
tools = 'Teensy, Arduino, custom PCB, MIDI over USB and DIN'
weight = 40
image = '/img/projects/organ-donor-pedals.jpg'
image_alt = 'Wooden organ bass pedals in a dovetailed pine case'
blurb = 'Vintage electronic organ parts rebuilt as standalone MIDI instruments. Featured on Hackaday and in HackSpace.'
summary = 'Two instruments built from the remains of a 1970s Viscount electronic organ.'
+++

**#1, Pedals.** The organ’s bass pedals, in a dovetailed pine and hardwood case, rebuilt as a standalone MIDI controller. A Teensy on a custom PCB scans the pedals and sends MIDI over USB or 5-pin DIN. A status LED breathes when idle and shows a colour per note. The [code is on GitHub](https://github.com/charliewilliams/Arduino-Viscount-Bass-Pedals).

**#2, Beats.** The organ’s rhythm-machine circuitry and its internal valve amplifier, rehoused in iroko and sapele offcuts.

<figure class="fig"><img src="/img/projects/organ-donor-beats.jpg" alt="The Beats unit in a hardwood case" loading="lazy"></figure>

Both were written up on [Hackaday](https://hackaday.io/project/158596-organ-donor-1-pedals) and in *HackSpace* magazine, issue 8. I bring them up because most installation work eventually comes down to the physical end: switches, debouncing, cables that get kicked, and a controller that has to be readable by a machine and by a person.

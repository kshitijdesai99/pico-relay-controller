# Raspberry Pi Pico relay controller

I used a Raspberry Pi Pico 2 W and a relay to switch a battery-powered light on and off every two seconds.

[View the circuit and demo on my website](https://www.kshitijdesai.com/projects/pico-relay-controller)

## How it works

The Pico controls the relay. A separate battery powers the light.

The [MicroPython loop](main.py) sets GP15 high for two seconds. An S8050 transistor energises the relay coil, closing the circuit and turning the light on. When GP15 goes low, the circuit opens and the light turns off for two seconds.

## Run the example

I used the low-voltage circuit shown on my website. With MicroPython installed, save the script as `main.py` on the Pico and restart it. A full cycle takes four seconds.

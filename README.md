# Raspberry Pi Pico relay controller

I used a Raspberry Pi Pico 2 W and a relay to switch a battery-powered light on and off every two seconds.

[Watch the demo](https://vga15jd6etgf6lll.public.blob.vercel-storage.com/projects/1-pico-relay-controller/relay-demo.mp4) · [View the circuit](https://vga15jd6etgf6lll.public.blob.vercel-storage.com/projects/1-pico-relay-controller/wiring-diagram.webp)

## How it works

The Pico controls the relay. A separate battery powers the light.

The [MicroPython loop](main.py) sets GP15 high for two seconds. An S8050 transistor energises the relay coil, closing the circuit and turning the light on. When GP15 goes low, the circuit opens and the light turns off for two seconds.

## Run the example

I used the low-voltage circuit in the [SunFounder relay guide](https://docs.sunfounder.com/projects/pico-2w-kit/en/latest/pyproject/py_relay.html). With MicroPython installed, save the script as `main.py` on the Pico and restart it. A full cycle takes four seconds.

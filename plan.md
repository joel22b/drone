# Drone Plan

## Objective

Makea a micro drone (under 250g) that can hover and be controlled.

- VERY BASIC THING!!
- < 250g
- Create real time OS to control it

## Legal

Don't need a licsence or anything fancy if drone weights less than 250g.
- [Canadian Drone Laws](https://tc.canada.ca/en/aviation/drone-safety/learn-rules-you-fly-your-drone/flying-your-drone-safely-legally)
- [Microdrone rules](https://tc.canada.ca/en/aviation/drone-safety/learn-rules-you-fly-your-drone/drone-operation-categories-pilot-certificates/microdrones)

## Design

Needs:
- Microcontroller (probs some rasberry pi or arduino)
- 4 motors
- 3D printed chasis
- Gyroscopes and accelerometers
- Battery
- Communication (Wifi/Bluetooth/ELRS)

Bonuses:
- LEDs for directions
- Distance sensors to avoid hitting things
- Maybe over 250g version?
- Camera?
- Speaker?
- Barometer for altitude (for holding at one)
- Magnetometer for heading

### Weight Budget

Total Budget: 250g

| Type | Component | Weight(g) |
| ---- | --------- | --------- |
| Microontroller | Raspberry Pi Pico W | 4 |
| IMU | GY-521 | 4 |
| 4 Motors | BetaFPV 1102 | 12 |
| Total | | 20 |

### Lift Capacity

Want to have at least 2:1 ratio of lift to weight (higher the better for agility)

Thrust-to-wieght-ratio = (Max-motor-thrust * 4) / Takeoff-weight
Hover-throttle = Takeoff-weight / (Max-motor-thrust * 4)

### Flight Time

Flight-time = Baterry-capacity / Current-draw

In reality it will be about 60-70% of that.

### Controller

Start with keyboard on computer, then make a controller when needed.

This will be a later addition.

### Communication

Start with preprogrammed commands, then to bluetooth/wifi, then proper solution like ELRS.

```
📡 ELRS (ExpressLRS) — Recommended
This is the current gold standard for DIY drone RC links. It runs on 2.4GHz or 900MHz and offers:

Sub-5ms latency (critical for responsive flight control)
Range of kilometers at low power
Open source firmware, huge community
Receivers are tiny and cheap (~$10–15), e.g. the BetaFPV ELRS Nano or Radiomaster ER4
Requires a compatible transmitter (e.g. Radiomaster Pocket, Zorro)

You'd connect an ELRS receiver to the Pico via UART using the CRSF protocol — very straightforward to implement in custom firmware.
```

This will be a later addition.

### Microcontroller

Raspberry Pi Pico W since it is already built board for simplicity. Has Wifi and Bluetooth. Lightweight and small. Also has micro usb for programming.

Other options for chips:
- STM32F405 (STM32F405RGT6)
- STM32G4
- RP2040 / RP2350
- ESP32-S3

### Inertial Measurement Unit

SPI is prefered over I2C for polling speed and deterministic latency.

Sampling rate should be minimum 1kHz. Ideal is 4-8kHz.

Noise performance is very important since motors create lots of vibration and saves lots of work in the firmware.

Main options:
- ICM-42688-P (Current industry standard)
- MPU-6050 (Older but solid) (Breakout board: GY-521)
- ICM-20689 (Middle ground)

Plan to start with MPU-6050 since lots of existing resources, then upgrade to ICM-42688-P.

#### GY-521

3-5 volts

### Barometer

Separate barometer (like the BMP280, ~$2) for altitude.

### Motors

- BetaFPV 1102 (I like these, from 45g to 130g(LAVA) thrust)
- Happymodel EX1102

#### KV Rating
KV means RPM per volt. A 2300KV motor on a 3.7V (1S) battery spins at ~8,500 RPM unloaded. For a sub-250g micro:
- Higher KV (2000–4000KV) = smaller props, faster response, more suited to indoor/micro builds
- Lower KV (1000–1800KV) = larger props, more efficient, better for outdoor/longer flight time

#### Motor Size (Stator Dimensions)
Expressed as 4 digits, e.g. 1102 means 11mm stator diameter, 2mm stator height. For microdrones:
- 08xx–11xx — true micro/nano class, very light (~2–4g each)
- 13xx–16xx — mini class, good for 100–250g builds (~5–8g each)

#### Brushed vs Brushless
- Brushed — simpler to drive (direct PWM, no ESC needed), cheaper, but wear out faster and less efficient. Common in nano drones.
- Brushless — require ESCs, but far more efficient, powerful, and durable. Recommended for any serious build.

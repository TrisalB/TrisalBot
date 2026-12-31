# TrisalBot

  TrisalBot is a controller operated robot that drives throughout a house and extends its central linear actuator to cause general mayhem. The extended actuator delivers rhythmic solenoid taps directly to the ceiling and can be used to wake people up, or send morse code messages upstairs when you feel too lazy to walk up there yourself. All in all it's just an annoying robot designed to make as much noise as possible :)
  Me and my friend both live in the same apartment building, his flat above mine, so it would be cool to send secret morse code messages to him, since I can hear his taps but never tap myself (too short to reach the ceiling). That idea inspired me to design this.
  It has a RPLIDAR sensor in the front to avoid obstacles when driving, and there is a custom designed electronics holder in the center to keep a low center of gravity, and also serve as a base for the linear actuator that rises to make the sounds and stuff. Messages would be fed to the robot before it translates them to morse code to send upstairs. 
  The translation and motion would be powered by audio sensors providing information to a Raspberry Pi that in turn controls the actuator's taps.

# CAD (Design-only project)

[Onshape Link](https://cad.onshape.com/documents/3d1203cc16db38c838dc290e/w/d563f96f26dbfd6be4a294c2/e/9231e5d4316538b8b991594d?renderMode=0&uiState=6b3644d1f3f7649c9cc7f5e3)

**Drivetrain**

<img width="1200" height="803" alt="image" src="https://github.com/user-attachments/assets/b36b51ff-d469-41d9-b16e-a24c90fb71df" />

**Full assembly**

<img width="655" height="688" alt="Screenshot 2026-12-31 at 7 05 21 AM" src="https://github.com/user-attachments/assets/d0099e41-7840-4489-a59a-30586151d274" />

This is a **Design-only** project due to its high cost and knowledge barrier between the prototype and finished product. I'll build it in the future when I have more money and know how to code autonomous movement, adaptive sampling, and AI capabilities so that it could run around talking, speaking morse code, or just other things. Right now I have neither the funds nor the knowledge to build such a robot, so I have just designed it.

# Credits

* The drivetrain was modeled after Vex Robotics Clawbot I built at a intro to robotics class, but everything besides the wheels and chassis were of my own addition.
* Gemini was used to create blueprints for the actuator arm that I followed when building the CAD
* Parts and assemblies were imported from GrabCad when developing the CAD

# Hazards

* **12V 6000mAh Li-Ion Battery Pack (TalentCell):** Power is stepped down to 5V via an Adafruit UBEC DC/DC buck converter (3A max) for logic electronics, and high-current loads (actuator and solenoid) are isolated behind dedicated drivers (BTS7960 and MOSFET driver). Will be kept away from water :)
* **High-Force Linear Actuator (VEVOR 12V, 40" stroke) & Solenoid Tapper:** The actuator is capable of high linear force and pinch hazards during extension/retraction, so I'll make sure to not get in it's way when it extends.

# Bill of Materials

| Item | Qty | Cost |
|:-----|:---:|-----:|
| [2020 T-Slot Aluminum Extrusion (500 mm, 4-pack)](https://industrialmonitordirect.com/products/2020-t-slot-aluminum-extrusion-500mm-black-anodized-4-pack) | 1 | $79.00 |
| [M5 T-Nuts, Corner Brackets & Bolt Hardware](https://vxb.com/products/20-sets-2020-aluminum-extrusion-t-slot-corner-brac) | 1 | $44.98 |
| [12V 150 RPM DC Gearmotor w/ Encoder](https://www.robotshop.com/products/e-s-motor-compact-size-dc-worm-gear-motor-with-dual-shaft-and-encoder-12v-150rpm) | 4 | $50.52 |
| [100 mm Aluminum Omni Wheel w/ Polyurethane](https://www.studica.com/100mm-omni-wheel) | 2 | $44.98 |
| [100 mm High-Traction Robot Wheels (pair)](https://andymark.com/products/higrip-wheels) | 1 | $20.00 |
| [Adafruit TB6612 1.2A Dual Motor Driver Breakout](https://www.adafruit.com/product/2448) | 2 | $13.90 |
| [Raspberry Pi 4 Model B (4 GB RAM)](https://www.microcenter.com/product/637834/raspberry-pi-4-model-b) | 1 | $94.99 |
| [Espressif ESP32 Development Board](https://www.adafruit.com/product/3269) | 1 | $15.00 |
| [Slamtec RPLIDAR A1 (360° Laser Range Scanner)](https://www.adafruit.com/product/4010) | 1 | $99.95 |
| [TalentCell 12V 6000mAh Rechargeable Li-Ion Battery Pack](https://www.ebay.com/itm/257913435378) | 1 | $24.62 |
| [Adafruit UBEC DC/DC Step-Down Buck Converter (5V @ 3A)](https://www.adafruit.com/product/1385) | 1 | $9.95 |
| [VEVOR 12V Linear Actuator (40" stroke) w/ Brackets](https://www.vevor.com/linear-actuators-c_11633/vevor-12v-linear-actuator-40-inch-ip65-waterproof-linear-actuator-675lbs-3000n-0-2-s-motion-actuators-with-mounting-bracket-for-outdoor-use-p_010660643790) | 1 | $119.90 |
| [Adafruit Small Push-Pull Solenoid (12VDC)](https://www.adafruit.com/product/412) | 1 | $7.50 |
| [Adafruit I2S MEMS Microphone Breakout (SPH0645LM4H)](https://www.adafruit.com/product/3421) | 2 | $13.90 |
| [Adafruit SCD-40 True CO2, Temperature & Humidity Sensor](https://www.adafruit.com/product/5187) | 1 | $44.95 |
| [Indoor Air Velocity / Hot-Wire Wind Sensor](https://moderndevice.com/products/wind-sensor-rev-p) | 1 | $39.95 |
| [BTS7960 Motor Driver (2-pack)](https://www.walmart.com/ip/2Pcs-BTS7960-43A-High-Power-Motor-Driver-Module-Smart-Car-Driver-Module-for-Current-Limit/8983063581) | 1 | $18.99 |
| [Micro Switch with Lever (Limit Switch)](https://www.adafruit.com/product/818) | 1 | $1.50 |
| [Wood Lath, 4 ft (50-pack)](https://www.homedepot.com/p/ProWood-5-16-in-x-1-1-2-in-x-4-ft-Wood-Lath-50-Pack-234629/206436225) | 1 | $29.98 |
| [Structo-Lite Plaster, 50 lb](https://www.acehardware.com/departments/paint-and-supplies/patch-and-repair/joint-compound/1529932) | 2 | $53.98 |
| [Spring Assortment (200-piece)](https://www.homedepot.com/p/Performance-Tool-200-Piece-Spring-Assortment-W5200/300167331) | 1 | $12.30 |
| [Adafruit MOSFET Driver (powers the solenoid)](https://www.adafruit.com/product/5648) | 1 | $3.95 |
| **Total (before tax & shipping)** | | **$844.79** |

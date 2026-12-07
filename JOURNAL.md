---
title: "Reaction Wheel Inverted Pendulum "
github: "https://github.com/Duhfined/Reaction-Wheel-Inverted-Pendulum-"
description: "This is a PID Control System which balances a pendulum on one joint by adjusting speed and torque on a spinning Wheel.\n\nOptionally, I have decided to add \"personality\" to the machine. Unlike most PID systems, where power and torque is based off of a difference in angle, I want it to also react based off of touch and force.\n\nThis means instead of fighting hard when tugged or pushed, it negotiates and adds softness to the calibration, just like how a human would. \n\nI have always loved Dynamic Systems, and progressing and learning about different ways to balance seemingly impossible systems is a blast to do.\n\nAdditionally, I am building this to understand more of the Theory, Math, and Physics that goes behind a System as complicated as this.\n\n"
created_at: "2026-12-01"
total_time: "3h 30m"
---

# December 1, 2026: Researched Hardware Components and Planned a Timeline
<!-- fabricate:entry 4335 -->

## 2026-12-01

I have focused on researching possible hardware choices the project.

I have already landed on a few essential general parts including:

- Motor & Driver

- 3D Printed Chassis (Pendulum, Base, etc.)

- Battery (`3 Li-Ion 18650`) - Assuming around `12V` for a stable motor power supply

- Force Sensor (`YZC-131` load cell) & (`HX711` module)

- MCU (`ESP32`)

- Buck Converter (`LM2596`)

Additionally, I have quickly planned out a timeline of what I want to complete each week:

- **Week 1-2:** Fully design a CAD model, hardware models, sanity check, Software/Firmware written
- **Week 3-4:** Submit Package. Virtual Simulations for debugging.
- **Week 5:** Mechanical Assembly Part 1 (electronics + motor + sensors)
- **Week 6:** Mechanical Assembly Part 2 (PID or LQR Tuning)
- **Week 7-8:** Final Debugging
- **Week 9:** Submission

Attached on this journal is an quick example of what it could look like. Today is only the first day so I want to keep it as open as possible.

---

> **AI Disclosure:**
>
> Some of the more specific models and parts were recommended by AI (`HX711` module, `YZC-131` load cell).

![](https://fabricate.hackclub-assets.com/3336d822093c68ac22b2ec911058c15ed553f863877a143881dbf58bcb639b29/image-png/image_2026-12-01_210408098.png)

**Total time spent: 1h**

# December 2, 2026: Plant Model and Theory Research
<!-- fabricate:entry 4479 -->

## 2026-12-02

Today I researched a ton about how I should be approaching this project. I have decided to stop CAD and BOM for the first few days to focus on the virtual simulation. This way, I can model a design based on the values of the simulation that seem realistic enough.

For this, I will be using Google Collab as it has the quickest way to setup a Python Environment.

Upon additional research on the web, looking into other repositories, I have came to a conclusion of the 3 main angles I need to learn and understand.

- **Theta** - The Tilt Angle
- **Theta Dot** - The rate of change in the Tilt Angle
- **Phi Dot** - The speed of the wheel

Additionally, I will need to learn about Matrixes for the simulation.

> **AI Disclosure:**
>
> The research was assisted with AI in order to find the most optimal Program and theories to learn to understand Plant Models.

![](https://fabricate.hackclub-assets.com/0b526737374f074c0e179ea0dfa3268c10a0b20abdb03153f0d655201906ae41/image-png/image_2026-12-02_230300920.png)

**Total time spent: 1h**

# December 6, 2026: Finished Plant Model and Researched How LQR Works
<!-- fabricate:entry 4999 -->

## 2026-12-06

---

During my research of LQR, I have come to understand a general idea of how the system works.

It is not quite the same as PID, which I have done and used before, but operates in a more reward/penalty system.

The Firmware was assisted with AI, but the values I have chosen myself:

* **m = 0.290** (Pendulum mass in kg)
* **l = 0.15** (Height of center of mass in meters)
* **Jp = 0.02** (Pendulum rotational inertia)
* **Jw = 0.00073** (Wheel rotational inertia, based on 13 cm radius/mass)

These values will effect the LQR (K value) if I do decide to change it, I will have to recalibrate off of my CAD design.

## LQR

**Q** - Penalty for getting things wrong. Inside the firmware, my Q is written as `Q = np.diag([1000, 1, 1])`. The `Q[0]` describes how much I care about being on target (0 degrees). `Q[1]` describes the falling speed and `Q[2]` describes the wheel speed.

---

**R** - Penalty for trying too hard. `R = np.array([[1.0]])`

**U** - `u = -K @ (x - x_ref)`: The LQR controller. It looks at the error between the actual angle and the target angle and outputs motor torque.

---

### Algebraic Riccati Equation

**K** - It essentially is a world renowned discovery which proves mathematically the perfect balance for torque and efficacity. This outputs the K value for our system.

---

### Admittance Layer

This part is where the "personality" of the robot comes in. This takes the input of a force sensor and tells to robot to behave compliantly, similar to a dampener.

---

![](https://fabricate.hackclub-assets.com/e6fc68803668ab5c07744b24fb2309a00cc6402e7d79ddd26d13e49eb8a2c71b/image-png/image_2026-12-06_113745892.png)

**Total time spent: 1h 30m**

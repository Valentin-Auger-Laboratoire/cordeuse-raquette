# Racket stringing machine: worm gear reducer and force control loop

**Try the demo:** https://valentin-auger-laboratoire.github.io/portfolio/demos/cordeuse/

## The lab
Engineering science lab, **CPGE TSI (French preparatory class), September 2024**, done on my own, on a force-controlled racket stringing machine.

**Energy chain:** DC motor → worm → two 29-tooth wheels in parallel → 15-tooth pinions → large wheel → chain sprocket → chain → pusher → calibrated spring → carriage → string.

**Information chain:** a potentiometer measures the compression λ of the spring, which gives the tension T = K_r·λ. The board compares this tension with the set point and drives the motor through a chopper.

## My change
The SolidWorks digital model of the geared motor is supplied with the bench. I reworked the **large wheel**: I revised its number of teeth so that the reduction ratio gives the required torque. The modified file was not kept. Photos of my screen remain:

| The reducer | The assembly | The reworked large wheel |
|---|---|---|
| ![Worm and 29-tooth wheels](images/reducteur-maquette.jpg) | ![Full assembly](images/assemblage-maquette.jpg) | ![Large wheel selected](images/roue-modifiee.jpg) |

The large wheel has **about 60 teeth**, counted on the photo: 10 pitches over a 60° sector. The other tooth counts (29 and 15) are given by the bench. Reduction ratio:
- **with a single-start worm:** N = (29 / 1) × (60 / 15) = **116**;
- **with a two-start worm,** it would be half that.

The lab handout is not published.

## The demo (`demo/`)
- **Animated reducer:** a single- or two-start worm, the two identical stages and the large wheel with Z teeth.
- **Worm gear:**
  - lead angle γ and friction angle φ;
  - efficiency tan γ / tan(γ + φ);
  - **self-locking if γ ≤ φ:** the string stays tight with the motor off (single-start worm). With two starts, it slackens.
- **Trade-off depending on the number of teeth:** force held at rated current versus chain speed. Their product stays constant. With a 30-tooth wheel, the motor can no longer hold 250 N without exceeding its rated current: this is why the wheel had to be revised.
- **Simulated force loop** (0.1 ms step):
  - proportional controller, saturation at ±12 V, 10-bit measurement;
  - final error e = T·a/(1 + a), with a = r·R/(N·η·k·Kp), because the worm locks as soon as the motor torque is no longer sufficient;
  - at standstill, the proportional controller keeps a current Kp·e/R;
  - scenarios: pressing the button, power cut, carriage return.

**Assumptions** (values not measured, adjustable):
- 12 V motor, R = 0.8 Ω, k = 0.03 V·s/rad, rated current 4 A;
- worm Ø 10 mm, module 0.8, friction 0.1;
- chain sprocket Ø 30 mm;
- spring 10 N/mm, string 2 N/mm;
- 30 mm potentiometer.

```bash
node demo/tests/test.js   # 70 tests
```

---

← [Portfolio](https://valentin-auger-laboratoire.github.io/portfolio/#projets)

Parallel Robotic Gripper with Z-Axis Lift: Design, Calculations and Motion Planning
Project Description
Type: Mechanical design study combined with Python calculation and motion planning
Mechanism: Parallel two-jaw gripper (rack and pinion) on a lead-screw Z axis
Manufacturing method: 3D printing (PETG body, TPU pads)
Language: Python 3 (standard library only, no installs needed)
Status: Design and calculations completed. Physical prototype not built yet.
This project documents how I designed a simple industrial-style parallel gripper that can open, close, move up and move down, and how I used Python to check that the design is strong enough before building anything.
> **Transparency note:** This report is a design study. I prepared it with the help of an AI assistant (Claude, by Anthropic), which helped me write the Python scripts, structure the calculations, draft the text and plan the illustrations. The images are AI-generated conceptual illustrations, not CAD output. Every number comes from the scripts in this document and from typical material values that I assumed. Nothing here is a measurement from a physical test, and no prototype has been built yet.

## Key Results

| Question | Result |
| --- | --- |
| Maximum jaw opening | about 73 mm |
| Grip force per jaw | 34.7 N |
| Does the steel cube (212 g) slip while lifting? | No, safety factor 16.7 with TPU pads |
| First finger design (6 mm thick) | Fails, factor of safety 0.93 |
| Revised finger (8 mm thick) | Passes, factor of safety 1.66 |
| Rack and pinion teeth | Factor of safety 3.45 |
| Z-axis motor margin | 14.2 times the needed torque |
| Lead screw self-locking? | No, motor must hold position |
| Backlash uncertainty of jaw gap | up to 0.5 mm |
---
Contents
Goal and Scope
Design Decisions
Parts List
Step 1: Kinematics
Step 2: Torque and Gripping Force
Step 3: Friction and Slip Check
Step 4: Stress Analysis and Factor of Safety
Step 5: The Z Axis
Step 6: Tolerances and Backlash
Step 7: Motion Planning Code
Problems I Hit and How I Solved Them
Limitations
Next Steps
How to Run the Code
---
1. Goal and Scope
I wanted a project that sits between mechanical engineering and computer engineering. A gripper is a good example because the mechanical side (forces, stress, materials, tolerances) decides what the software is allowed to command, and the software side (angles, steps, limits) decides how the mechanism is actually used.
The gripper must:
open and close with parallel jaws,
move up and down on a vertical axis,
hold three different objects without slipping,
stay inside the strength limits of 3D-printed plastic.
I kept the first version deliberately simple: no sensors, no force control, no feedback loop. The mechanism is controlled open-loop.
<p>
<img src="images/09-Benchtop Robotic Gripper Holding Cube.png" alt="Full assembly of the parallel gripper on its Z axis" width="800">
</p>
<p><em>Figure 1: Conceptual view of the complete gripper and Z-axis assembly (AI-generated illustration).</em></p>
---
2. Design Decisions
Question	My choice	Reason
Gripper type	Parallel, two jaws	Jaws stay parallel to the object, which is typical for industrial grippers and simple to analyze
Gripper actuator	Hobby servo (MG996R class, metal gear)	Cheap, easy to command with an angle, enough torque for light objects
Jaw drive	One pinion, two racks	One servo moves both jaws equally in opposite directions
Z-axis actuator	NEMA 17 stepper + T8 lead screw	Precise positioning in steps, simple to calculate
Material	PETG for the structure, TPU for the grip pads	PETG is stronger and less brittle than PLA; TPU is soft and gives more friction
Test objects	Steel cube, aluminium cylinder, ball bearing	Three different shapes, masses and sizes
Sensors	None	Keeps the first version simple
Test objects
Object	Size	Mass
Steel cube	30 mm edge	about 212 g
Aluminium cylinder	25 mm diameter, 40 mm long	about 53 g
Ball bearing 6201	32 mm outer diameter	about 37 g (typical value)
<p>
<img src="images/05-Metal Objects and Technical Drawings.png" alt="The three test objects" width="800">
</p>
<p><em>Figure 2: The three test objects (AI-generated illustration).</em></p>
---
3. Parts List
Part	Role	Notes
MG996R-class servo	Opens and closes the jaws	Stall torque about 10 kgf·cm at 6 V (typical datasheet value)
Pinion gear	Drives both racks	Module 1.5, 16 teeth, 3D printed
2 x rack	Carry the jaws	Module 1.5, 10 mm face width, 3D printed
2 x finger with TPU pad	Touch the object	50 mm long, 10 mm wide, 8 mm thick (final design)
Gripper body and guides	Hold everything in line	PETG
NEMA 17 stepper	Moves the gripper up and down	About 0.4 N·m holding torque (typical)
T8 lead screw and nut	Converts rotation to vertical motion	8 mm lead
2 x 8 mm smooth rod with linear bearings	Guide the vertical motion	Prevents the screw carrying side loads
Stepper driver (A4988 type)	Drives the stepper	1/16 microstepping
Raspberry Pi Pico (or similar)	Future controller	Not used in this report
6 V and 12 V power supplies	Servo and stepper	Separate supplies recommended
<p>
<img src="images/01-Exploded Mechanical Gripper Assembly Diagram.png" alt="Exploded view of the gripper" width="800">
</p>
<p><em>Figure 3: Exploded view of the gripper head (AI-generated illustration).</em></p>
Planned electronics and test bench
The electronics are simple because there are no sensors. A microcontroller sends an angle to the servo and step pulses to the stepper driver. The servo and the stepper use separate power supplies with a common ground, so the stepper does not cause voltage dips that reset the controller.
<p>
<img src="images/10-Desktop CNC Robotics Workbench.png" alt="Planned electronics test bench" width="800">
</p>
<p><em>Figure 3b: Planned test bench layout (AI-generated illustration).</em></p>
<p>
<img src="images/11-Microcontroller Stepper and Servo Wiring Diagram.png" alt="Wiring diagram" width="800">
</p>
<p><em>Figure 3c: Conceptual wiring diagram (AI-generated illustration; check against the real datasheets before wiring anything).</em></p>
---
4. Step 1: Kinematics
The servo turns a pinion. The pinion sits between two racks, so when it rotates, one rack moves left and the other moves right by the same distance.
For a pinion with module `m` and `z` teeth, the pitch radius is:
```text
r = m * z / 2 = 1.5 * 16 / 2 = 12 mm
```
If the pinion turns by an angle `theta` (in radians), one rack moves `r * theta`, so the total change in jaw gap is `2 * r * theta`.
<p>
<img src="images/03-Exploded Rack and Pinion Mechanism.png" alt="Rack and pinion detail" width="800">
</p>
<p><em>Figure 4: Rack and pinion drive, one pinion and two racks (AI-generated illustration).</em></p>
The usable servo range of 160 degrees gives a maximum total jaw travel of 67.0 mm. With the 6 mm gap between the pads at zero angle, the maximum opening is about 73 mm, which is enough for all three test objects (largest is 32 mm).
<p>
<img src="images/13-Robotic Gripper Open and Closed Positions.png" alt="Jaws open and closed" width="800">
</p>
<p><em>Figure 5: Fully open and closed jaw positions (AI-generated illustration).</em></p>
---
5. Step 2: Torque and Gripping Force
I do not trust the stall torque of a hobby servo. In real use I only allow 50 % of it. I also assume the printed rack and pinion is 85 % efficient.
```text
T_usable = 0.981 N·m * 0.5 = 0.490 N·m
F_grip   = T_usable * efficiency / r = 0.490 * 0.85 / 0.012 = 34.7 N per jaw
```
Because the pinion is balanced between two racks, both jaws push on the object with the same force.
<p>
<img src="images/06-Technical Gripper Force Diagram.png" alt="Free body diagram of the grip" width="800">
</p>
<p><em>Figure 6: Forces on a gripped object (AI-generated conceptual illustration).</em></p>
---
6. Step 3: Friction and Slip Check
The object is held only by friction. Two pads press on it, so the friction force is:
```text
F_friction = 2 * mu * F_grip
```
The object must not slip while the Z axis accelerates upward, so the load I check is the weight plus the acceleration (assumed 2 m/s²):
```text
F_load = m * (g + a)
Safety factor = F_friction / F_load
```
I compared bare PETG (assumed friction coefficient 0.30) with a TPU pad (assumed 0.60). These friction coefficients are typical assumed values, not measured.
Object	Mass (g)	Safety factor, bare PETG	Safety factor, TPU pad
Steel cube 30 mm	212	8.3	16.7
Aluminium cylinder D25	53	33.3	66.6
Ball bearing 6201	37	47.7	95.4
Even the heaviest object has a large margin. I still chose TPU pads because the real friction coefficient of printed plastic on metal is uncertain, and a softer pad also protects the object surface.
<p>
<img src="images/04-Exploded Orange Lever and Ribbed Pad Drawing.png" alt="Finger with TPU pad" width="800">
</p>
<p><em>Figure 7: Finger with replaceable TPU pad (AI-generated illustration).</em></p>
---
7. Step 4: Stress Analysis and Factor of Safety


<<< at first My first estimate used a 6 mm thick finger. The calculation shows it would fail under the grip force the servo can produce. Making it 8 mm thick (a 33 % increase) reduced the stress by almost half, because stress depends on the thickness squared. But here is the calculations...>>

Finger as a cantilever beam
The finger is a beam fixed at the rack and loaded at the tip by the grip force. This is the worst case.
```text
Bending moment  M = F * L              = 34.7 * 50   = 1737 N·mm
Section modulus Z = b * t^2 / 6
Stress          sigma = M / Z
```
Material strength
Printed PETG has a nominal tensile yield of about 45 MPa, but printed parts are weaker between layers. I applied a knock-down factor of 0.6:
```text
Allowable stress = 45 MPa * 0.6 = 27 MPa
```
Design	Thickness	Section modulus	Stress	Factor of safety	Result
First design	6 mm	60.0 mm³	29.0 MPa	0.93	FAIL
Revised design	8 mm	106.7 mm³	16.3 MPa	1.66	PASS
The first finger I drew would have failed under the grip force the servo can produce. Making it 8 mm thick (a 33 % increase) reduced the stress by almost half, because stress depends on the thickness squared.
<p>
<img src="images/07-Engineering Beam Stress Comparison.png" alt="Finger bending stress concept" width="800">
</p>
<p><em>Figure 8: Conceptual comparison of the 6 mm and 8 mm finger (AI-generated illustration, not an FEA result).</em></p>
Rack and pinion teeth
I checked the teeth with the Lewis bending equation:
```text
sigma_tooth = F_t / (b * m * Y) = 34.7 / (10 * 1.5 * 0.296) = 7.8 MPa
Factor of safety = 27 / 7.8 = 3.45
```
The teeth have more margin than the fingers. The Lewis form factor `Y = 0.296` is interpolated for 16 teeth and a 20 degree pressure angle.
---
8. Step 5: The Z Axis
The gripper head rides on two smooth rods and is moved by a T8 lead screw (8 mm of travel per revolution).
<p>
<img src="images/08-Exploded Z-Axis Mechanism Assembly.png" alt="Z axis exploded view" width="800">
</p>
<p><em>Figure 9: Z-axis lift with stepper, lead screw, guide rods and carriage (AI-generated illustration).</em></p>
The moving mass is the gripper assembly (assumed 0.35 kg) plus the heaviest object (0.212 kg). With 2 m/s² of upward acceleration the axial load is 6.64 N.
The torque to raise a load on a screw depends on the lead angle `lambda` and friction angle `phi`:
```text
lambda = atan(lead / (pi * d_mean)) = 20.0 deg
phi    = atan(mu)                   = 11.3 deg (mu = 0.20)
T_raise = F * (d_mean / 2) * tan(lambda + phi)
```
Result	Value
Screw efficiency	60 %
Torque needed to raise	14.1 N·mm
Torque available (50 % of holding torque)	200 N·mm
Margin	14.2 times
Self-locking	No
Resolution (1/16 microstep)	400 steps per mm
Steps for the full 100 mm stroke	40 000
The motor is far stronger than needed. The important finding is that the screw is not self-locking: because the lead angle (20.0°) is larger than the friction angle (11.3°), the load can turn the screw backwards when the motor is off.
---
9. Step 6: Tolerances and Backlash
3D printing is not precise, so I wrote the tolerances into the design instead of ignoring them.
Item	Value
Assumed print tolerance	±0.2 mm
Sliding guide clearance	0.30 mm per side
Printed holes	Draw 0.20 mm larger than the real diameter (printed holes come out smaller)
Assumed backlash per gear mesh	0.25 mm
Worst-case jaw gap uncertainty	0.50 mm
Equivalent pinion free play	1.19 degrees
<p>
<img src="images/12-Precision Gear Tooth Clearance Diagram.png" alt="Backlash between rack and pinion" width="800">
</p>
<p><em>Figure 10: Backlash is the small gap between the teeth of the pinion and the rack (AI-generated illustration).</em></p>
Backlash does not reduce the grip force, because the servo keeps pushing the teeth together while holding an object. It only reduces how accurately I know the jaw gap when the jaws are open.
---
10. Step 7: Motion Planning Code
The second script turns a pick-and-place plan into servo angles and stepper steps, and refuses commands that are outside the mechanical limits. It does not drive hardware.
The jaw gap is converted to a pinion angle:
```text
gap = zero_gap + 2 * r * theta     ->     theta = (gap - zero_gap) / (2 * r)
```
For each object the plan is: open, go down, close, go up, go down, open, go up. When closing, I command the jaws to 1 mm narrower than the object, so the servo keeps pressing the pads against it.
Output of the motion planner
```text
--- Steel cube 30 mm ---
step command     target         value   time s
   1 open       40.0 mm       81.2 deg     0.68
   2 down       10.0 mm     28000 stp     3.50
   3 close      29.0 mm       54.9 deg     0.22
   4 up         80.0 mm     28000 stp     3.50
   5 down       10.0 mm     28000 stp     3.50
   6 open       40.0 mm       81.2 deg     0.22
   7 up         80.0 mm     28000 stp     3.50

Total cycle time = 15.11 s

--- Aluminium cylinder D25 ---
step command     target         value   time s
   1 open       35.0 mm       69.2 deg     0.58
   2 down       10.0 mm     28000 stp     3.50
   3 close      24.0 mm       43.0 deg     0.22
   4 up         80.0 mm     28000 stp     3.50
   5 down       10.0 mm     28000 stp     3.50
   6 open       35.0 mm       69.2 deg     0.22
   7 up         80.0 mm     28000 stp     3.50

Total cycle time = 15.01 s

--- Ball bearing D32 ---
step command     target         value   time s
   1 open       42.0 mm       85.9 deg     0.72
   2 down       10.0 mm     28000 stp     3.50
   3 close      31.0 mm       59.7 deg     0.22
   4 up         80.0 mm     28000 stp     3.50
   5 down       10.0 mm     28000 stp     3.50
   6 open       42.0 mm       85.9 deg     0.22
   7 up         80.0 mm     28000 stp     3.50

Total cycle time = 15.15 s

--- Limit test: 80 mm object (too wide) ---
step command     target         value   time s
Rejected: gap 90.0 mm needs 200.5 deg, outside 0.0-160.0
```

The last test is a boundary test. ...

The last test is a boundary test. An 80 mm object would need a gap of 90 mm, which would require 200.5 degrees of rotation. The code rejects it before anything could move.
<p>
<img src="images/14-Seven-Step Robotic Pick-and-Place Sequence.png" alt="Pick and place sequence" width="800">
</p>
<p><em>Figure 11: The seven-step pick-and-place sequence (AI-generated illustration).</em></p>
---
11. Problems I Hit and How I Solved Them
Each problem below was found while checking the design with the calculations.
Problem 1: The first finger was too thin
What happened: With a 6 mm finger, the stress was 29.0 MPa against an allowable 27 MPa, giving a factor of safety of 0.93.
Fix: I made the finger 8 mm thick, which gives 16.3 MPa and a factor of safety of 1.66.
Problem 2: Servo stall torque is not usable torque
What happened: The datasheet number (0.981 N·m) is the stall torque. Designing with it would overestimate the force.
Fix: I only used 50 % of it and included an 85 % efficiency, which gives 34.7 N per jaw.
Problem 3: The grip is much stronger than needed
What happened: The heaviest object needs about 4.2 N per jaw but the servo can push with 34.7 N. With no force sensor I cannot control this, so a fragile object could be crushed.
Fix (for now): The jaws are commanded to only 1 mm narrower than the object, and I use TPU pads that deform slightly. Real force control needs a sensor, which is listed as a next step.
Problem 4: The lead screw is not self-locking
What happened: **What happened:** With a safety factor of 2 and TPU pads, the heaviest object needs only about 4.2 N per jaw, but the servo can push with 34.7 N. With no force sensor I cannot control this, so a fragile object could be crushed.
Fix: Keep the stepper energized while holding position (holding torque is far above what is needed), and consider adding a brake or a screw with a smaller lead.
Problem 5: Printed parts do not match the drawing
What happened: FDM prints shrink holes and vary by about ±0.2 mm, which can make the racks bind.
Fix: I added 0.30 mm clearance per side on the guides and made holes 0.20 mm oversized.
Problem 6: Backlash makes the open gap uncertain
What happened: Worst-case uncertainty is 0.50 mm.
Fix: I left 5 mm of clearance per side when opening, so a 0.5 mm error cannot cause a collision. Always approaching a position from the same direction would reduce the error further.
<p>
<img src="images/02-Monochrome Mechanical Gripper Blueprint.png" alt="Engineering drawing of the gripper" width="800">
</p>
<p><em>Figure 12: Three-view drawing of the revised gripper (AI-generated illustration; use real CAD for final dimensions).</em></p>
---
12. Limitations
Nothing has been built or physically tested. Material and friction values are typical assumptions and must be verified by testing.
The finger stress is a hand calculation (simple cantilever), not a finite element analysis.
The load on the fingers is simplified to a single force at the tip.
There are no sensors, so the gripper cannot detect an object, measure force or know its own position.
Dynamic effects (vibration, impact when the jaws touch the object) are ignored.
The images are conceptual illustrations. Small details such as screw count may differ from image to image.
---
13. Next Steps
Model the parts in CAD and print the first prototype.
Measure the real friction coefficient of the TPU pad against each object.
Weigh the gripper and replace the assumed 0.35 kg.
Measure real backlash and compare it with the 0.25 mm assumption.
Add a force sensor or motor current sensing to control the grip force.
Port the motion sequence to a Raspberry Pi Pico.
---
14. How to Run the Code
Both scripts use only the Python standard library.
```bash
python3 gripper_calc.py
python3 motion_sequence.py
```
Script 1: Design calculations (`gripper_calc.py`)
```python
"""
Parallel Gripper - design calculations (pure Python, no external packages).
All inputs are ASSUMED typical values. Change them in the INPUTS section.
"""
import math

G = 9.81  # m/s^2

# ---------------- INPUTS ----------------
# Servo (MG996R-class, metal gear) - typical datasheet value, derated
SERVO_STALL_TORQUE = 0.981      # N*m  (10 kgf*cm at 6 V)
SERVO_DERATE       = 0.5        # use only 50 % of stall torque
ETA_RACK_PINION    = 0.85       # mechanical efficiency of 3D-printed rack & pinion

# Rack and pinion (3D printed)
MODULE_MM  = 1.5
PINION_Z   = 16                 # teeth
FACE_W_MM  = 10.0               # gear face width
LEWIS_Y    = 0.296              # Lewis form factor, 16 teeth, 20 deg pressure angle (interpolated)
SERVO_RANGE_DEG = 160.0         # usable pinion rotation

# Finger (cantilever, PETG)
FINGER_LEN_MM   = 50.0
FINGER_W_MM     = 10.0
FINGER_T_OLD_MM = 6.0           # first design
FINGER_T_NEW_MM = 8.0           # revised design

# Material (printed PETG, layers along the finger = worst case is across layers)
PETG_YIELD_MPA   = 45.0         # nominal XY tensile yield
PRINT_DERATE     = 0.6          # layer-adhesion / print-quality knock-down
ALLOWABLE_MPA    = PETG_YIELD_MPA * PRINT_DERATE

# Friction (pad on object)
MU_PETG_STEEL = 0.30            # conservative, bare printed PETG
MU_TPU_STEEL  = 0.60            # TPU pad (assumed typical value)

# Motion
LIFT_ACCEL = 2.0                # m/s^2 (vertical acceleration)
SAFETY_GRIP = 2.0               # required factor on friction grip

# Objects  (name, mass in kg, width between jaws in mm)
STEEL_DENSITY = 7850.0
AL_DENSITY    = 2700.0
cube_mass = STEEL_DENSITY * (0.030 ** 3)                      # 30 mm steel cube
cyl_mass  = AL_DENSITY * math.pi * (0.0125 ** 2) * 0.040      # D25 x 40 aluminium
bearing_mass = 0.037                                          # 6201 bearing (typical ~37 g)
OBJECTS = [
    ("Steel cube 30 mm",       cube_mass,    30.0),
    ("Aluminium cylinder D25", cyl_mass,     25.0),
    ("Ball bearing 6201 (D32)", bearing_mass, 32.0),
]

# Z axis (lead screw)
GRIPPER_ASSEMBLY_MASS = 0.35    # kg (assumed)
LEAD_MM        = 8.0            # T8 lead screw, 8 mm per rev
MEAN_DIA_MM    = 7.0
MU_SCREW       = 0.20           # bronze nut on steel screw
NEMA17_HOLD_TORQUE = 0.40       # N*m
NEMA17_USE         = 0.5        # use 50 % of holding torque while moving
Z_STROKE_MM    = 100.0
STEPS_PER_REV  = 200
MICROSTEP      = 16

# Tolerances (FDM)
PRINT_TOL_MM   = 0.2
BACKLASH_PER_MESH_MM = 0.25     # assumed rack/pinion backlash at printed accuracy


def section(title):
    print("\n" + "=" * 60)
    print(title)
    print("=" * 60)


def main():
    section("1. KINEMATICS - pinion angle to jaw opening")
    r = MODULE_MM * PINION_Z / 2.0              # pitch radius, mm
    print(f"Pinion pitch radius r = m*z/2 = {r:.1f} mm")
    for deg in (0, 40, 80, 120, 160):
        x_one = r * math.radians(deg)           # travel of ONE rack
        print(f"  angle {deg:3d} deg -> each jaw moves {x_one:5.1f} mm, total travel {2*x_one:5.1f} mm")
    print(f"Max total jaw travel = {2*r*math.radians(SERVO_RANGE_DEG):.1f} mm")
    
    section("2. TORQUE AND GRIPPING FORCE")
    t_use = SERVO_STALL_TORQUE * SERVO_DERATE
    f_grip = t_use * ETA_RACK_PINION / (r / 1000.0)
    print(f"Usable servo torque = {t_use:.3f} N*m")
    print(f"Gripping force per jaw F = T*eta/r = {f_grip:.1f} N")

    section("3. FRICTION CHECK - will the object slip while lifting?")
    print(f"{'Object':26s}{'mass g':>8s}{'F needed N':>12s}{'SF (PETG)':>11s}{'SF (TPU)':>10s}")
    for name, m, w in OBJECTS:
        weight_dyn = m * (G + LIFT_ACCEL)                       # N
        f_need = SAFETY_GRIP * weight_dyn / (2 * MU_TPU_STEEL)  # per jaw, with required factor, TPU
        sf_petg = (2 * MU_PETG_STEEL * f_grip) / weight_dyn
        sf_tpu  = (2 * MU_TPU_STEEL  * f_grip) / weight_dyn
        print(f"{name:26s}{m*1000:8.0f}{f_need:12.2f}{sf_petg:11.1f}{sf_tpu:10.1f}")
    print("(SF = available friction force / dynamic weight; needs to be > 2.0)")

    section("4. FINGER BENDING STRESS (cantilever)")
    print(f"Allowable stress = {PETG_YIELD_MPA} MPa * {PRINT_DERATE} = {ALLOWABLE_MPA:.1f} MPa")
    for label, t in (("First design", FINGER_T_OLD_MM), ("Revised design", FINGER_T_NEW_MM)):
        M = f_grip * FINGER_LEN_MM                  # N*mm
        Z = FINGER_W_MM * t ** 2 / 6.0              # mm^3
        sigma = M / Z
        fos = ALLOWABLE_MPA / sigma
        verdict = "PASS" if fos >= 1.5 else "FAIL"
        print(f"{label:15s} t={t:.0f} mm  M={M:7.0f} N*mm  Z={Z:6.1f} mm^3  stress={sigma:5.1f} MPa  FoS={fos:4.2f}  {verdict}")

    section("5. RACK / PINION TOOTH STRESS (Lewis equation)")
    sigma_tooth = f_grip / (FACE_W_MM * MODULE_MM * LEWIS_Y)
    print(f"Tooth bending stress = Ft/(b*m*Y) = {sigma_tooth:.1f} MPa")
    print(f"Factor of safety = {ALLOWABLE_MPA / sigma_tooth:.2f}")

    section("6. Z AXIS - LEAD SCREW LIFT")
    max_obj = max(o[1] for o in OBJECTS)
    load_mass = GRIPPER_ASSEMBLY_MASS + max_obj
    F_axial = load_mass * (G + LIFT_ACCEL)
    lead = LEAD_MM / 1000.0
    dm = MEAN_DIA_MM / 1000.0
    lam = math.atan(lead / (math.pi * dm))
    phi = math.atan(MU_SCREW)
    T_raise = F_axial * (dm / 2) * math.tan(lam + phi)
    eff = math.tan(lam) / math.tan(lam + phi)
    T_avail = NEMA17_HOLD_TORQUE * NEMA17_USE
    print(f"Moving mass = {load_mass:.3f} kg, axial load = {F_axial:.2f} N")
    print(f"Lead angle = {math.degrees(lam):.1f} deg, friction angle = {math.degrees(phi):.1f} deg")
    print(f"Screw efficiency = {eff*100:.0f} %")
    print(f"Raising torque = {T_raise*1000:.1f} N*mm, available = {T_avail*1000:.0f} N*mm, margin = {T_avail/T_raise:.1f}x")
    selflock = lam < phi
    print(f"Self-locking? {'YES' if selflock else 'NO - motor needs holding current or a brake'}")
    steps_per_mm = STEPS_PER_REV * MICROSTEP / LEAD_MM
    print(f"Resolution = {steps_per_mm:.0f} microsteps/mm -> full {Z_STROKE_MM:.0f} mm stroke = {int(steps_per_mm*Z_STROKE_MM)} steps")

    section("7. TOLERANCES AND BACKLASH")
    jaw_error = 2 * BACKLASH_PER_MESH_MM
    print(f"Assumed FDM tolerance = +/-{PRINT_TOL_MM} mm")
    print(f"Backlash per mesh = {BACKLASH_PER_MESH_MM} mm -> worst-case jaw opening uncertainty = {jaw_error:.2f} mm")
    angle_play = math.degrees(BACKLASH_PER_MESH_MM / r)
    print(f"Equivalent pinion free play = {angle_play:.2f} deg")
    print("Sliding guide clearance = 0.30 mm per side; print holes 0.20 mm oversize")


if __name__ == "__main__":
    main()
```
Output of the calculations
```text
============================================================
1. KINEMATICS - pinion angle to jaw opening
============================================================
Pinion pitch radius r = m*z/2 = 12.0 mm
  angle   0 deg -> each jaw moves   0.0 mm, total travel   0.0 mm
  angle  40 deg -> each jaw moves   8.4 mm, total travel  16.8 mm
  angle  80 deg -> each jaw moves  16.8 mm, total travel  33.5 mm
  angle 120 deg -> each jaw moves  25.1 mm, total travel  50.3 mm
  angle 160 deg -> each jaw moves  33.5 mm, total travel  67.0 mm
Max total jaw travel = 67.0 mm

============================================================
2. TORQUE AND GRIPPING FORCE
============================================================
Usable servo torque = 0.490 N*m
Gripping force per jaw F = T*eta/r = 34.7 N

============================================================
3. FRICTION CHECK - will the object slip while lifting?
============================================================
Object                      mass g  F needed N  SF (PETG)  SF (TPU)
Steel cube 30 mm               212        4.17        8.3      16.7
Aluminium cylinder D25          53        1.04       33.3      66.6
Ball bearing 6201 (D32)         37        0.73       47.7      95.4
(SF = available friction force / dynamic weight; needs to be > 2.0)

============================================================
4. FINGER BENDING STRESS (cantilever)
============================================================
Allowable stress = 45.0 MPa * 0.6 = 27.0 MPa
First design    t=6 mm  M=   1737 N*mm  Z=  60.0 mm^3  stress= 29.0 MPa  FoS=0.93  FAIL
Revised design  t=8 mm  M=   1737 N*mm  Z= 106.7 mm^3  stress= 16.3 MPa  FoS=1.66  PASS

============================================================
5. RACK / PINION TOOTH STRESS (Lewis equation)
============================================================
Tooth bending stress = Ft/(b*m*Y) = 7.8 MPa
Factor of safety = 3.45

============================================================
6. Z AXIS - LEAD SCREW LIFT
============================================================
Moving mass = 0.562 kg, axial load = 6.64 N
Lead angle = 20.0 deg, friction angle = 11.3 deg
Screw efficiency = 60 %
Raising torque = 14.1 N*mm, available = 200 N*mm, margin = 14.2x
Self-locking? NO - motor needs holding current or a brake
Resolution = 400 microsteps/mm -> full 100 mm stroke = 40000 steps

============================================================
7. TOLERANCES AND BACKLASH
============================================================
Assumed FDM tolerance = +/-0.2 mm
Backlash per mesh = 0.25 mm -> worst-case jaw opening uncertainty = 0.50 mm
Equivalent pinion free play = 1.19 deg
Sliding guide clearance = 0.30 mm per side; print holes 0.20 mm oversize
```
Script 2: Motion planner (`motion_sequence.py`)
```python
"""
Open / close + up / down motion planner for the parallel gripper.
Pure Python. It does NOT drive hardware: it converts a pick-and-place
plan into servo angles and stepper steps, and checks the limits.
"""
import math

R_PINION_MM   = 12.0     # pitch radius (module 1.5, 16 teeth)
SERVO_MIN_DEG = 0.0
SERVO_MAX_DEG = 160.0
JAW_ZERO_GAP  = 6.0      # mm gap between jaw pads when pinion angle = 0
STEPS_PER_MM  = 400      # 1/16 microstepping, 8 mm lead screw
Z_MIN_MM, Z_MAX_MM = 0.0, 100.0
Z_SPEED_MM_S  = 20.0
SERVO_SPEED_DEG_S = 120.0


def gap_to_angle(gap_mm):
    """Jaw gap (mm) -> pinion angle (deg). Gap = zero gap + 2 * r * theta."""
    theta = math.degrees((gap_mm - JAW_ZERO_GAP) / (2 * R_PINION_MM))
    if not (SERVO_MIN_DEG <= theta <= SERVO_MAX_DEG):
        raise ValueError(f"gap {gap_mm} mm needs {theta:.1f} deg, outside {SERVO_MIN_DEG}-{SERVO_MAX_DEG}")
    return theta


def z_to_steps(z_mm):
    if not (Z_MIN_MM <= z_mm <= Z_MAX_MM):
        raise ValueError(f"z = {z_mm} mm outside {Z_MIN_MM}-{Z_MAX_MM} mm")
    return round(z_mm * STEPS_PER_MM)


def build_plan(object_width_mm):
    open_gap = object_width_mm + 10.0       # 5 mm clearance per side
    close_gap = object_width_mm - 1.0       # command slightly closed -> servo pushes, pads press
    return [
        ("open",  open_gap),
        ("down",  10.0),
        ("close", close_gap),
        ("up",    80.0),
        ("down",  10.0),
        ("open",  open_gap),
        ("up",    80.0),
    ]


def run(plan, z_start=80.0, angle_start=0.0):
    z, ang, total_t = z_start, angle_start, 0.0
    print(f"{'step':>4} {'command':8s}{'target':>10s}{'value':>14s}{'time s':>9s}")
    for i, (cmd, val) in enumerate(plan, 1):
        if cmd in ("open", "close"):
            new_ang = gap_to_angle(val)
            t = abs(new_ang - ang) / SERVO_SPEED_DEG_S
            print(f"{i:>4} {cmd:8s}{val:>7.1f} mm {new_ang:>10.1f} deg{t:>9.2f}")
            ang = new_ang
        else:
            new_steps = z_to_steps(val)
            moved = abs(new_steps - z_to_steps(z))
            t = abs(val - z) / Z_SPEED_MM_S
            print(f"{i:>4} {cmd:8s}{val:>7.1f} mm {moved:>9d} stp{t:>9.2f}")
            z = val
        total_t += t
    print(f"\nTotal cycle time = {total_t:.2f} s")


if __name__ == "__main__":
    for name, width in (("Steel cube 30 mm", 30.0), ("Aluminium cylinder D25", 25.0), ("Ball bearing D32", 32.0)):
        print("\n--- " + name + " ---")
        run(build_plan(width))
    print("\n--- Limit test: 80 mm object (too wide) ---")
    try:
        build = build_plan(80.0)
        run(build)
    except ValueError as e:
        print("Rejected:", e)
```
---
Conclusion
Starting from a simple idea, the calculations showed that the first finger design would have failed, that friction is not the limiting factor for these objects, and that the Z-axis screw needs holding current to stay in place. The Python scripts make every number repeatable: change an input, run the script again, and the whole report can be re-checked.

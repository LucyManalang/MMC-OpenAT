Lazy Susan Dice Roll Returner - revision 5 (left-handed layout, 80% size)
Units mm, all files in print orientation, no supports needed.

Revision 5 (this set): motor drive
NEW PARTS
- Drive_box       gearbox housing; sits on the table against Wall_segment_2
- Drive_lid       lifts off for battery changes
- Idler_gear_x    compound gear: 80-tooth fine pinion (meshes the turntable) + small gear on top
- Motor_gear_x    presses onto the motor's upper shaft stub (double-D bore 5.55 / 3.85)
- Lock_clip (x2)  drop over the dovetail lugs to lock the box to the wall
- Button_cap      sits in the lid over the tactile switch
CHANGED PART
- Wall_segment_2  gear slot narrowed to 34 mm (was 68) to fit the pinion; two dovetail
                  lugs added outside for the clips. Reprint this piece.

GEAR SETS - print one matching pair (same letter). All three fit the same box.
  Set  Motor gear  Idler gear  Turntable speed per motor speed   At ~84 motor rpm
  A    50T         14T         0.714                             60 rpm   <- start here
  B    52T         12T         0.867                             73 rpm   (use if A is slow)
  C    42T         22T         0.382                             32 rpm   (slower, 1.9x torque)
Motor speed on 2 AA is not certain: the seller measured 140 rpm at 4.5 V (about 85-93 rpm
at 3 V); the maker's sheet says 90 rpm at 4.5 V (about 60 rpm at 3 V). Set A gives 60 rpm
if the motor runs at 84 rpm under load; set B gives 60 rpm if it runs at 69 rpm.
The gears speed the motor UP, so torque at the turntable is low. The turntable must spin
freely. If it stalls or struggles, use set C.

ASSUMED PURCHASED PARTS - check against yours before printing
- Motor: DAGU DG01D straight "TT" gearmotor, body 22.5 wide x 18.8 thick, about 70 long,
  5.4 mm double-D shaft (3.7 across flats) sticking out about 9 mm on both sides.
- Battery holder: bay is 73 x 38 mm, 10 mm high ribs (holder up to about 20 mm thick).
- Tactile switch: 6 x 6 mm body, total height 4.3 to 7 mm.
- 3.5 mm jack: panel-mount, threaded nose through a 6.3 mm hole in a 2 mm wall.

ASSEMBLY
1. Motor: lower shaft stub into the hole in the box floor, body between the two guides.
2. Idler gear onto the post, fine pinion down. A little grease on the post helps.
3. Motor gear onto the upper shaft stub, hub up, until it lines up with the small idler gear.
4. Battery holder into the bay; switch into the channel on top of the square post
   (legs/wires out the open sides); jack through the side hole from inside, nut outside.
5. Slide the box straight in to the wall so the pinion enters the slot and meshes.
   The box lugs end up facing the wall lugs.
6. Drop a Lock_clip over each pair of lugs. Put the Button_cap in the lid hole from below
   and fit the lid.
Wiring (as in your diagram): battery + -> switch and jack in parallel -> motor -> battery -.
Viewed from above the turntable must turn CLOCKWISE so dice are pushed along the fence to
the exit. If it turns the other way, swap the two motor wires.

Box size: about 150 x 88 mm on the table (165 long including the lugs), 41 mm tall.

PARTS LIST
Part               Qty  Size on bed (mm)
Wall_segment_1      1   210 x 47 x 58
Wall_segment_2      1   210 x 45 x 32   (CHANGED)
Wall_segment_3      1   210 x 45 x 32
Wall_segment_4      1   210 x 45 x 32
Platform_1..4       1ea 133 x 130 x 19
Center_post         1   34 x 34 x 32
Beam                1   130 x 17 x 5
Fence               1   131 x 75 x 2.7
Ramp                1   130 x 20 x 122  (prints standing on its side; use a brim)
Peg                16   9 x 9 x 11      (8 used; spares)
Wedge               8   10 x 3.6 x 1.7
Bearing_axle        8   8 dia x 14.2
Drive_box           1   113 x 165 x 39  (NEW)
Drive_lid           1   100 x 149 x 9   (NEW, prints top face down)
Idler_gear_A/B/C    1   53 dia x 20     (NEW, print one; fine teeth - 0.4 mm nozzle,
                                         0.12-0.16 mm layers, slow outer walls)
Motor_gear_A/B/C    1   55-67 dia x 8   (NEW, print the matching letter)
Lock_clip           2   16 x 16 x 14    (NEW)
Button_cap          1   11 dia x 8      (NEW)

Earlier revisions
4: ramp widened to 121.6 mm, beam ears moved to mid-span.
3: 608 bearings (8 x 22 x 7), 7.95 x 14.2 mm axles, new holders; floor stays 23.9 mm up.
2: stationary parts 4 mm lower; ramp 14 deg, top 64 mm; sloped dice exit.

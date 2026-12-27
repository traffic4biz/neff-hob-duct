# Neff V58NHQ4L0 island hob duct (3D printed)

Low-profile, push-fit replacement ducting for the **Neff V58NHQ4L0 venting induction hob** fitted in a **kitchen island**, where there isn't enough room behind the hob for Neff's own plinth ducting kit (it needs at least 100 mm; this design fits in **85 mm**).

The duct runs from the hob's rear outlet, down the gap between the two back-to-back base units, along the floor of the plinth void, and out through a **centred grille slot in the kickboard**. It is printed in **ASA** on a Bambu Lab H2S (340 x 320 x 340 mm bed) and needs no glue: every joint is a 15 mm snap-fit spigot, and both the height and the floor run are adjustable in 5 mm clicks. Every socket mouth and spigot tip has a lead-in chamfer, so the blind joints (made down the gap and inside the plinth void) find their own way in.

![Exploded view](images/exploded-view.png)

## What it is designed for

Check your kitchen against these before printing:

| Item | Value |
|---|---|
| Hob | Neff V58NHQ4L0, outlet on the left as you face the kickboard |
| Hob position | centred over the kickboard grille |
| Space behind the hob (hob rear face to rear unit wall) | 90 mm (Neff plate 5 + foam ~5 + top elbow 80) |
| Gap between front and rear base units | about 100 mm, at least 90 mm at the base boards |
| Front base unit depth | 525 mm (front of unit to back face of its rear wall) |
| Kickboard | 15 mm thick, recessed 40 mm, grille slot about 501 x 65 mm |
| Worktop height | about 878 - 938 mm (vertical adjustment +-30 mm) |

If your kitchen differs, the editable STEP files are available from the author on request.

## Parts

Every part has its number and name engraved on an outside wall. The bottom elbow also has **HOB** and **FLARE** arrows showing which way round it goes.

| File | Part | Qty | Approx. ASA |
|---|---|---|---|
| `01_Top_Elbow_Flat_Face.stl` | Top elbow - flat front face that the original Neff hob fitting's foam seals against; turns the air down | 1 | 392 g (as printed) |
| *(not printed)* | The **original Neff fitting** supplied with the hob (45 mm spigot into the hob, 240 x 105 plate, 8 mm foam frame) | 1 | - |
| `03A_Slider.stl` | Vertical slider - collar + sliding tube | 1 | 375 g |
| `03B_Sleeve.stl` | Vertical sleeve - 13 click grooves, 5 mm apart (+-30 mm) | 1 | 600 g |
| `04_Bottom_Elbow.stl` | Bottom elbow - turns the air forward under the unit | 1 | 260 g |
| `06A_Floor_Offset_Slider.stl` | Floor offset slider - steps 74 mm sideways, ends in a sliding tube | 1 | 310 g |
| `06B_Floor_Offset_Sleeve.stl` | Floor offset sleeve - 7 click grooves (floor run 285 - 315 mm), steps another 74 mm | 1 | 345 g |
| `05_Flare_Outlet_L.stl` + `05_Flare_Outlet_R_lap.stl` | Flare outlet - two halves, lap-joined, screwed to the kickboard | 1 pair | 460 g |
| `00_Snap_Test_Female.stl` + `00_Snap_Test_Male.stl` | Optional narrow test pair to try the snap feel | 1 each | 58 g |

Total about 2.8 kg of ASA (three 1 kg spools with some to spare).

## Printing (Bambu H2S, ASA)

- 100% infill, 6 walls, 15 top and 15 bottom layers, 0.2 mm layers, **Standard** speed (not Sport).
- Load each STL as it comes: the files are already the right way up **for printing**.
- **Printing orientation is not the fitted orientation.** 03A, 03B, 06A and 06B print upside down: in Bambu Studio the spigot or tube is at the top, but when fitted it points DOWN (03A, 03B) or FORWARD (06A, 06B). Fitted rule: sockets and ridged sleeve ends face UP or to the REAR, spigots and tubes point DOWN or FORWARD.
- **01 and 04** print on their sides and need supports (they have an internal roof).
- **03A, 03B, 06A, 06B** are tall and hollow and stand on a 3 mm wall, so they can be knocked off the plate. Use a **3-layer raft with 5 mm initial layer expansion**, glue stick on a clean plate, bed at **100 C** (textured PEI), chamber closed and warmed for 10 - 15 minutes, supports **off**, one part per plate.
- **05 flare halves** print flange down, no supports.
- Check layer 1 in Preview before every print.

## Assembly

![Plan view](images/plan-view.png)

1. **Floor run** (kickboard off): tape 06A on to the bottom elbow's front spigot and slide the pair into the plinth void from the front, with the elbow socket up under the gap. Tape 06B to the flare, then slide the 06B sleeve on to the 06A tube until the flare sits flat against the kickboard line. Both offsets must step **towards the centre** - turning one over reverses its step.
2. **03B**: lower it down the gap and push its spigot into the bottom elbow socket until it clicks. Check from the front that it is home and centred past the base boards.
3. **01 + 03A**: tape 03A to the top elbow, lower the 03A tube into 03B, starting on the middle click.
4. **Hob**: push the original Neff fitting fully into the hob outlet, foam facing back, then lower the hob **straight down**. The foam rides over the lead-in lip on top of 01 and seals on its flat face (the 226 x 92 opening allows +-6 mm misalignment). If it doesn't line up, lift the hob, lift out 01 + 03A and move one or two clicks (5 mm each).
5. Dry-run everything with the hob unplugged first. Foil-tape the joints you can reach; the 03A/03B slip joint needs none (the upper part sits inside the lower, so condensation runs inwards).

Full details are in the `Drawings` folder:

- **Assembly Drawing** - side view, top view and parts list
- **Exploded View** - every part and which way round it goes
- **Plan View** - positions and dimensions of all parts
- **Fit and Adjustment** - how the vertical and floor adjustments work
- **Design Notes** - joint design, heights, printing and assembly

![Assembly drawing](images/assembly.png)

## Disclaimer

This is a home project, shared as is. Check the fit in your own kitchen, follow Neff's installation instructions for the hob, and make sure the duct does not restrict the hob's airflow. ASA is used for its heat and moisture resistance; do not substitute PLA.

## Licence

Designed by Howard Baker, December 2026.

Licensed under [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/): you may print, share and adapt it with credit, not for commercial use, and adapted versions must be shared under the same licence.

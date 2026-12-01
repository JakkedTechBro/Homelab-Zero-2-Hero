# Ep02 · Design and 3D print the rack

> Every homelab needs a home. In this episode we pick a rack size, grab a proven open design, remix it, and print a 10" rack on a home 3D printer.
>
> 🎬 **Watch the episode:** [Instagram](https://www.instagram.com/reel/DgahttshO_i/)

## ✅ Prerequisites

- A 3D printer with a build plate of about 256 × 256 mm (smaller printers: see the note in Step 2)
- About 1.1 kg of PETG filament (PLA works too, but PETG handles heat from gear better)
- A slicer (we use Bambu Studio)
- **M6 × 12 mm** button head screws and **M6 nuts** (or **#10-32 × 1/2"** and #10-32 nuts). A 5U frame takes 24 of each, and our 7U took 32. Get 4–6 extra per rack unit for mounting gear.
- Finished: [Ep00](ep00-documentation-setup.md)

## 🎯 What you'll learn

- What a **rack unit (U)** is
- **10" vs 19"** racks, and which one a homelab actually needs
- How to find, credit and remix an open design
- Slicing basics: layer height, plates, multi-color
- How to troubleshoot common print failures

> [!NOTE]
> **The idea in one sentence:** a rack unit (U) is 1.75 inches of height, and a 10" rack is half the width of a data-center rack, which is perfect for mini PCs and small switches.

## 📏 Rack units and rack widths

| | 10" rack | 19" rack |
|---|---|---|
| Width | About half | Data-center standard |
| Fits | Mini PCs, Pis, small switches | Full-size servers and switches |
| Best for | Desks, corners, small labs | Closets, basements, big labs |
| Standardized? | Loosely. Always check gear dimensions | Yes |

**1U = 1.75 in (44.45 mm).** A "2U server" is 3.5 inches tall. Our rack is **7U**, enough room to grow episode by episode.

## 🛠️ Steps

### Step 1 · Pick a design (and credit it)

We started from **Lab Rax (bolted version) by mklements** → [MakerWorld](https://makerworld.com/en/models/1464819). It's modular, and it bolts together with standard screws and nuts instead of brass inserts.

> [!IMPORTANT]
> Always credit the original designer, and check the model's **license** before sharing files. Many models don't allow re-uploading. Link to the original instead.

### Step 2 · Remix it (optional)

We added a custom sign panel and went 7U tall, using the designer's extension parts. Remixing ideas: a name or logo plate, a different height, vent panels.

> [!NOTE]
> This design uses the **MakerWorld Exclusive License**: remixes are allowed, but they have to be published **on MakerWorld** with credit. That's why there are no print files in this repo. Grab them from MakerWorld instead.

<details>
<summary><b>Small printer?</b></summary>

Search MakerWorld for "Lab Rax A1 mini". Community remixes split the parts to fit smaller beds.

</details>

### Step 3 · Slice it

Our settings (Bambu Lab P2S):

| Setting | Value |
|---|---|
| Nozzle | 0.4 mm |
| Layer height | 0.2 mm |
| Filament | PETG, two colors |
| Walls | 2 |
| Infill | 15%, grid |
| Supports | None needed |
| Plates | 13 |
| Total time | ≈30 hours |
| Filament | ≈1.1 kg |

**Why PETG?** It handles heat better than PLA, and a rack sits next to warm gear all day.

### Step 4 · Print, then check every part

Before assembling, check that the **hex pockets on the posts are hollow**. The nuts press into them from the inside, with the screws going in from the outside. The fit is snug **on purpose** so the nuts don't fall out while you assemble, so press them in firmly. Test-fit one screw and nut per part as it comes off the printer.

## ⚠️ Common mistakes

<details>
<summary><b>"Unable to feed filament into the extruder"</b></summary>

Usually old or broken filament is stuck somewhere in the feed path.

- **Stuck in the printer:** power off, open the access panel on the back (follow your printer's official guide) and pull the jammed piece out.
- **Stuck in the AMS / multi-material unit:** open it up and clear the filament from the feed tube.

Then cut a clean, angled tip on the filament and load it again.

</details>

<details>
<summary><b>Hex nut pockets print solid</b></summary>

If you remixed the model, the pockets may have been filled in. Check them in the slicer preview before printing, and fix the model if they look solid. Catching it in the preview saves a multi-hour reprint.

</details>

<details>
<summary><b>Parts don't fit together</b></summary>

Printers aren't perfectly accurate, so tight-tolerance parts like handles can come out slightly too big or too small. Test-fit early, and print one part before committing to a full set.

> [!NOTE]
> My top handles didn't fit on the first print. The fix is coming in a follow-up, and this section gets updated when it's done.

</details>

## 🧪 Check it worked

- [ ] Every post takes a nut and bolt
- [ ] The frame is square (measure the diagonals; they should match)

**Try this:** measure your gear before you buy rack mounts. Width × height in U tells you if it fits.

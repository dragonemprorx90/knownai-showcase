<p align="center">
  <img src="images/hero_doorbell.jpg" alt="The KnownAI doorbell on the wall of the model house, rendered from our Fusion 360 model" width="100%">
</p>

<h1 align="center">KnownAI</h1>
<p align="center"><b>A privacy-first, low-power edge-AI doorbell and smart lock.</b><br>
It knows who's at the door, and the faces never leave the house.</p>

<p align="center">
  <img alt="Prototype" src="https://img.shields.io/badge/status-working%20prototype-2ea043">
  <img alt="Software" src="https://img.shields.io/badge/software-v1.14.1-1f6feb">
  <img alt="Hardware" src="https://img.shields.io/badge/runs%20on-Raspberry%20Pi%204-c51a4a">
  <img alt="AI" src="https://img.shields.io/badge/AI-on%20device-8957e5">
  <img alt="Award" src="https://img.shields.io/badge/BEEAH%20Future%20Pioneers%20Award-Sustainability%20Prototype-0a7c66">
</p>

<p align="center">
  <b>Omar Shuhail · Khalid Alhammadi · Ibrahim Alali · Salim Alburaimi</b><br>
  Supervisors: Mr Salif Ndiaye · Mr Muhammad Siddiqui<br>
  Applied Technology School Sharjah · 2026
</p>

---

## The problem

A front door sees moments that matter, but today's doorbells only record them. A young child can open the door and walk out while the parents are busy in another room. A delivery driver can ring, get no answer and drive away, and the parcel makes a second trip. A normal doorbell sees both moments and understands neither. Many smart doorbells answer by uploading video of every visitor to cloud servers all day: that uses energy and data-centre capacity, puts families' faces on someone else's servers, and the devices are often sealed, so one failed part means replacing the whole unit.

We wanted a door that knows who is there and tells the family what matters, without sending a single picture out of the house.

## What KnownAI does

<p align="center"><img src="images/slide_03.jpg" alt="What KnownAI does: knows the household, tells you about strangers, see talk and open, a lock that checks" width="90%"></p>

- **Knows the household.** It recognises the people enrolled in the house and greets them by name, in an offline voice.
- **Tells you about strangers.** Your phone gets "Someone unknown is at the door" with an **Open door** button. The link works once, for 10 minutes.
- **See, talk, open.** Live video, a two-way intercom and unlock from the phone, or from the touch panel in the hall.
- **A lock that checks.** The bolt only moves when a switch has said where it is, and it locks again by itself.

<p align="center"><img src="images/demo.gif" alt="A few seconds of the KnownAI showcase video" width="70%"><br>
<sub>From our showcase video: <a href="docs/KnownAI_video.mp4">watch the full video (81 s)</a></sub></p>

## How it can help in these cases

- **A child going out alone.** KnownAI already knows each family member by face, so it can help parents by alerting them when a child is seen at the door without an adult.
- **A delivery driver waiting.** The family is told the moment someone is at the door and can answer through the intercom, so the driver does not have to leave. The same camera can help further by recognising a courier's uniform or a parcel in their hands, and a package compartment can hold the delivery.
- **Still private.** These uses stay inside the house like every other feature, and the system only wakes when the radar sees someone.

## How a visit works

<p align="center"><img src="images/slide_04.jpg" alt="How it works: someone walks up, it checks the face, family hear their name, you decide who comes in" width="90%"></p>

1. **Someone walks up.** A 24 GHz LD2410C radar notices them, even standing still, and wakes the face search.
2. **It checks the face.** YuNet finds the face; SFace on the Pi, or ArcFace on the optional Jetson, compares it with the people enrolled.
3. **Name or alert.** Known: greeted by name. Unknown: one phone alert per visit, not one per frame.
4. **The owner decides.** Unlock from the phone or the hall panel. If nobody opens the door, it locks again.

## Sustainability: AI at the edge, only when needed

> Award themes: **AI or digital tools for sustainability** · **energy efficiency and conservation**

| | What we did | Evidence |
|---|---|---|
| ☁️ **No cloud video** | Recognition runs on a Raspberry Pi 4 inside the house. No video is streamed out; phone alerts are one line of text, never a photo. | Design + code |
| 📡 **Work only when someone is there** | The radar says when a person is at the door. With nobody there, the face search is skipped, so the processor isn't analysing an empty doorstep all day. | Code (`watch.py`) |
| ⚡ **Lowest power mode that keeps up** | The optional Jetson Orin Nano runs in its **7 W** mode: we measured it against full power and saw no difference (14.2 ms vs 14.3 ms per face). | Measured |
| 🧮 **Fix software before adding hardware** | Two software fixes saved **63 ms per face**, four times more than a faster cable. | Measured |
| ♻️ **Less material** | The doorbell went from **13 printed parts and 28 screws to 6 parts and 16 screws**. Every circuit part we didn't need was removed: only four 220 Ω resistors are left. | CAD + schematic |
| 🔧 **Built to be repaired** | It hangs on two keyhole screws and lifts off with its cables connected; the speaker drops out through a hatch for charging. | CAD |
| 🎯 **Right-sized scope** | After teacher feedback we cut gait, voice and an on-device language model on a Pi 5 down to face recognition on a Pi 4. | Proposal history |

**Next:** measure the whole system's power with and without the radar gating to put a number on the saving, and add the package compartment our supervisor suggested, which aims to cut failed deliveries and repeat delivery trips.

## Measured, not guessed

<table>
<tr>
<td width="50%"><img src="images/jetson_latency.png" alt="Time per face from the Pi alone to the Jetson on a direct cable"></td>
<td width="50%"><img src="images/sface_vs_arcface.png" alt="Why ArcFace separates two of us when SFace cannot"></td>
</tr>
<tr>
<td><b>15.4× faster</b> per face with the Jetson: 21.3 ms against 326 ms on the Pi.</td>
<td>SFace scored two of us 0.467, above its own 0.46 line. ArcFace's closest different pair is <b>0.313</b>, under its 0.35 line.</td>
</tr>
</table>

| Measurement | Result |
|---|---|
| Pi 4 alone | 10.5–11 frames a second |
| Per face, Pi under load | 326 ms |
| Per face, Jetson (direct cable, clocks pinned, 7 W) | 21.3 ms |
| Normal-distance face width | 89–95 px (our limit was 150 px; lowered to 80) |
| Lock code tests | 191 automated checks against a simulated lock |

## The system

<p align="center"><img src="images/architecture.png" alt="How the parts fit together: doorbell, Raspberry Pi 4, lock box, optional Jetson, phone" width="100%"></p>

Four programs on the Pi, one job each: `watch.py` (the doorbell and recognition), `dashboard.py` (the website), `intercom.py` (two-way audio) and `door.py` (the only program allowed to touch the lock's pins). They talk through small files, so one busy part can't stall the others.

<p align="center"><img src="images/recognition_flow.png" alt="How a visitor is recognised, from the radar to the greeting or alert" width="85%"></p>

## The hardware

<table>
<tr>
<td width="50%"><img src="images/doorbell_parts.jpg" alt="The six printed parts of the version 6 doorbell, pulled apart"></td>
<td width="50%"><img src="images/lock_cutaway.jpg" alt="The lock with its cover cut away"></td>
</tr>
<tr>
<td><b>Doorbell v6:</b> one body in two parts, 6 printed parts instead of 13.</td>
<td><b>The lock:</b> a DS3225 servo slides a bolt; a switch at each end says where it is.</td>
</tr>
</table>

<p align="center"><img src="images/doorbell_redesign.png" alt="The doorbell redesign from a stack of modules to one body in two parts" width="85%"></p>

**A lock that never guesses.** On our bench test, code that guessed the bolt's start position slammed it. Now the lock only moves from an end a switch confirms, in 10-microsecond steps every 15 ms, stops the moment the other switch clicks, then lets the servo go limp. Its four status lights are wired straight to the switches, so they stay right even if the software stops.

<p align="center"><img src="images/wiring.png" alt="Wiring schematic, revision 11" width="100%"><br>
<sub>Wiring schematic rev 11 · <a href="docs/KnownAI_wiring_full_rev11.pdf">full sheet (PDF)</a> · <a href="docs/KnownAI_wiring_lock_rev11.pdf">lock sheet (PDF)</a></sub></p>

| Part | Job |
|---|---|
| Raspberry Pi 4 | Runs everything at the door |
| NVIDIA Jetson Orin Nano (optional) | ArcFace on its GPU, and the 7-inch hall panel |
| USB camera with microphone | Sees the face; the intercom's microphone |
| LD2410C 24 GHz radar | Notices people; its distance feeds the liveness check |
| DS3225 servo, 2 end switches, door reed switch | The lock |
| Bluetooth speaker, USB LED light bar, push button | Greetings, light, the bell |
| PLA parts, 12 mm MDF house | Designed in Fusion 360 |

## The apps

<table>
<tr>
<td width="34%" align="center"><img src="images/phone_open_door.jpg" alt="The Open door page on a phone" width="90%"><br><sub>The Open door page: one button, works once</sub></td>
<td width="66%" align="center"><img src="images/hall_panel.png" alt="The hall panel showing Locked" width="95%"><br><sub>The hall panel inside the house</sub></td>
</tr>
</table>

<p align="center"><img src="images/slide_08.jpg" alt="Open the door from your phone or the hall panel" width="90%"></p>

## Privacy and safety by design

- Faces are recognised inside the house; the face templates stay there.
- Greetings are made offline (Piper voice, on the Pi).
- Phone alerts are a line of text. Photo email is optional and only to your own address.
- **Face unlock** needs a liveness check: the radar's distance must match the face, the head must turn like a real 3D head, and every check must name the same person. A flat photo fails it. It opened the real door in November 2026.
- The website has a login when it's reachable from outside the house, with lockouts against guessing.

<p align="center"><img src="images/slide_11.jpg" alt="Recognition runs inside the house" width="90%"></p>

## Status and timeline

<p align="center"><img src="images/gantt.png" alt="Project timeline from the proposal in April to the showcase" width="100%"></p>

- **Working prototype:** recognition, greetings, phone alerts with one-time Open door links, two-way intercom, hall panel, servo lock, face unlock with a liveness check.
- **Software v1.14.1**, 22 tagged versions by October 2026.

## Documents

| Document | |
|---|---|
| 📊 Presentation slides | [KnownAI_slides.pdf](docs/KnownAI_slides.pdf) |
| 🧠 How the code works | [KnownAI_how_the_code_works.pdf](docs/KnownAI_how_the_code_works.pdf) |
| 🔌 Wiring schematics | [full](docs/KnownAI_wiring_full_rev11.pdf) · [lock](docs/KnownAI_wiring_lock_rev11.pdf) |
| 📄 Leaflet | [KnownAI_leaflet.pdf](docs/KnownAI_leaflet.pdf) |
| 🖼️ Poster | [KnownAI_poster.pdf](docs/KnownAI_poster.pdf) |
| 🎬 Showcase video | [KnownAI_video.mp4](docs/KnownAI_video.mp4) |

<sub>Renders are from our Fusion 360 model. Hall panel screen housing: "JRP7002" by daolcer, Thingiverse, CC BY. The source code is kept in a private repository.</sub>

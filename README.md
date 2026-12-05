<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:1f6feb,100:39d353&height=180&section=header&text=calebjohndan-hoop&fontSize=42&fontColor=ffffff&fontAlignY=38&desc=From%20logic%20gates%20to%20LLM%20agents&descAlignY=58&descSize=16" width="100%" alt="header" />

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=18&duration=2800&pause=900&color=39D353&center=true&vCenter=true&width=640&lines=Gate-level+simulators+in+C;Custom+PCBs+on+ESP32-S3;A+22-car+F1+sim+at+60%2B+FPS+in+one+HTML+file;AI+where+the+rules+make+the+call" alt="typing summary" />

<br/>

<img src="https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white" />
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" />
<img src="https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white" />
<img src="https://img.shields.io/badge/ESP32--S3-E7352C?style=flat-square&logo=espressif&logoColor=white" />
<img src="https://img.shields.io/badge/KiCad-314CB0?style=flat-square&logo=kicad&logoColor=white" />
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" />
<img src="https://img.shields.io/badge/Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" />
<img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" />
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" />

<br/><br/>

<table width="100%">
<tr>
<td align="center" width="25%"><h3>7</h3><sub>featured builds</sub></td>
<td align="center" width="25%"><h3>165+</h3><sub>automated tests</sub></td>
<td align="center" width="25%"><h3>4</h3><sub>live demos</sub></td>
<td align="center" width="25%"><h3>3</h3><sub>hackathon builds</sub></td>
</tr>
</table>

<sub><a href="#-hardware-and-digital-logic">Hardware</a> · <a href="#-real-time-simulation">Simulation</a> · <a href="#-applied-ai-and-agents">AI and agents</a> · <a href="#-up-next">Up next</a></sub>

</div>

## 🔌 Hardware and digital logic

### ⚡ [GateSim](https://github.com/calebjohndan-hoop/gatesim) · gate-level digital logic simulator
`C` · `Kahn's topological sort` · `Makefile` · `shell tests`

Write a circuit as a plain text netlist; GateSim validates it, orders the gates, and prints the full truth table.
- Catches multiply driven wires, undriven wires, and combinational loops, and names the gates in the loop
- `MODULE` / `INSTANCE` reuse: a 4-bit ripple carry adder built from one full adder
- Adder verified against real arithmetic for **all 512 inputs**; `--stats` reports critical path depth

### 🎧 [ANCHOR v2](https://github.com/calebjohndan-hoop/anchor-v2) · selective noise cancelling earmuff
`ESP32-S3` · `I2S audio` · `KiCad 7` · `CadQuery` · `Edge Impulse` · *design stage*

Cancels steady machine noise but lets alarms and voices through, using an on-device sound classifier.
- v1 prototype built: active cancelling on machine hum, measured **3.5 to 4.5 ms** mic to speaker delay
- v2: two ears, three custom PCBs (routed, DRC clean), LiPo with USB-C, sub 1 ms latency target
- Fully costed BOM (about **$275**) aimed at a version Indian factories could actually afford

## 🏎️ Real-time simulation

### 🏁 [OVERTAKE 26](https://github.com/calebjohndan-hoop/overtake26) · F1 race weekend simulator in one HTML file
`JavaScript` · `Three.js / WebGL 2` · `Web Audio AudioWorklet` · `WebRTC` · `Node test harness` · **[Play it](https://calebjohndan-hoop.github.io/overtake26/)**

22 cars, 24 circuits rebuilt from real telemetry, 2026 rules, race control and live pit crews, tuned to hold **60+ FPS on integrated graphics**.
- Fixed 120 Hz simulation with 240 Hz player physics, interpolated rendering so handling is identical at 30 or 144 FPS
- Profiled and optimised: up to **2.6x FPS gains** (Spielberg cockpit 39 → 103 FPS) via LOD, instancing, async shader compiles, and self-checking dynamic resolution
- Collision detection bounded to **≤ 8.3 ms** with no tunnelling; AI rework cut opening-lap contacts to **0 hard hits in 528 starts**
- Fixed a GPU texture leak that slowed track loads from ~6 s to 50 s+; V8 engine sound synthesised per cylinder, pitch within 3% of revs

## 🤖 Applied AI and agents

### 🚩 [Flagsmith Experiment Closeout](https://github.com/calebjohndan-hoop/flagsmith-experiment-closeout) · Agent Skill that finishes A/B tests safely
`Python` · `Flagsmith CLI + API` · `Agent Skills spec` · `GitHub Actions` · *WeMakeDevs Toggle Wars*

Reads an experiment's results, decides if there is a real winner, ships it only after human approval, verifies the live flag, and writes a decision record.
- **Found a gap in Flagsmith:** its sample ratio mismatch check is silently skipped for API-created experiments, so the skill computes SRM itself (matches scipy to 15 decimal places)
- Verified on a live experiment: verdict matched Flagsmith's dashboard exactly (+87.4% lift, 99.8% chance to win)
- Read-only by default; shipping needs a typed confirm token, production needs a second yes, rollback saved
- **40 offline tests** with CI on Ubuntu and Windows, Python 3.9 to 3.12

### 🩺 [Clinical Note Auditor](https://github.com/calebjohndan-hoop/clinical-note-auditor) · the LLM reads, the rules decide
`Python` · `FastAPI` · `Groq / Gemini` · `pytest` · **[Live demo](https://clinical-note-auditor.onrender.com)**

Messy clinical note in; SOAP note, safety flags, and a prioritised action checklist out.
- Hybrid regex + LLM raised medication recall from **61% to 100%** on 10 held-out real notes
- Every safety decision comes from deterministic, sourced rules; the LLM can add findings but never remove one
- **97 offline tests**; failures are loud, never a silent "all clear"

### 🎓 [TeachBack](https://github.com/calebjohndan-hoop/teachback) · learn by teaching an AI student
`Python` · `Streamlit` · `Gemini structured output` · `pytest` · **[Live demo](https://teachback-ai.streamlit.app)** · *SLAY HACKS 2026*

You explain a topic, an AI student keeps questioning you, and you are marked live against a scheme built from your own notes.
- Every mark needs a quote from your text, verified in Python; the score is arithmetic, never model output
- Prompt injection attempts are caught in code before reaching the examiner
- **28 tests**; accessible by design (Atkinson Hyperlegible, screen reader labels, no colour-only marks)

### 🗣️ [Audio Accessibility Communicator](https://github.com/calebjohndan-hoop/Audio-Accessibility-Communicator) · a voice for people who temporarily lost theirs
`Python` · `Streamlit` · `Gemini text + vision` · `gTTS` · **[Live demo](https://audio-accessibility-communicator-aac.streamlit.app/)**

One tap emergency and daily phrases spoken aloud instantly.
- Gemini rewrites rough ideas into clear sentences; camera mode lets the user point and speak
- Works fully offline without an API key; AI features degrade gracefully

## 🧭 Up next

| Project | Next milestone |
|---|---|
| GateSim | Clocked flip flops and a parser for a small subset of Verilog |
| ANCHOR v2 | Second-person PCB review, then order boards and measure real noise reduction |

<details>
<summary><b>More builds</b></summary>

<br/>

| Repo | What it is |
|---|---|
| [Personalized-language-tutor](https://github.com/calebjohndan-hoop/Personalized-language-tutor) | Speech to text with Whisper, translation and grammar feedback with GPT-4o-mini, pronunciation scoring |

</details>

## 📈 Contributions

<p align="center">
<img src="https://ghchart.rshah.org/39d353/calebjohndan-hoop" width="100%" alt="calebjohndan-hoop contribution chart" />
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:39d353,50:1f6feb,100:0d1117&height=90&section=footer" width="100%" alt="footer" />

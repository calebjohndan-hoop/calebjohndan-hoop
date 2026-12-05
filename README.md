<div align="center">

<h1>calebjohndan-hoop</h1>
<p><b>Digital logic, embedded hardware, C, and applied AI. Small tools built properly, tested, and shipped with live demos.</b></p>

<img src="https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white" />
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/ESP32--S3-E7352C?style=flat-square&logo=espressif&logoColor=white" />
<img src="https://img.shields.io/badge/KiCad-314CB0?style=flat-square&logo=kicad&logoColor=white" />
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" />
<img src="https://img.shields.io/badge/Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" />
<img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" />

</div>

---

## Hardware and digital logic

### ⚡ [GateSim](https://github.com/calebjohndan-hoop/gatesim): gate-level digital logic simulator
`C` · `Kahn's topological sort` · `Makefile` · `shell test suite`

Describe a circuit in a plain text netlist and GateSim validates it, orders the gates, and prints the full truth table.
- Detects multiply driven wires, undriven wires, and combinational loops, and names the gates in the loop
- Reusable `MODULE` / `INSTANCE` blocks: a 4-bit ripple carry adder is built from one full adder
- Test suite checks the 4-bit adder against real arithmetic for **all 512 inputs**
- `--stats` reports critical path depth (9 gates for the 4-bit adder)

### 🎧 [ANCHOR v2](https://github.com/calebjohndan-hoop/anchor-v2): selective noise cancelling earmuff for factory workers
`C / Arduino` · `ESP32-S3` · `I2S audio` · `KiCad 7` · `CadQuery` · `Edge Impulse` · *design stage*

Cancels steady machine noise but passes alarms and voices through, using an on-device sound classifier.
- v1 prototype built and tested: active cancelling on machine hum with a measured **3.5 to 4.5 ms** mic to speaker delay
- v2 redesign: two ears, three custom PCBs (routed and DRC clean), LiPo with USB-C charging, sub 1 ms latency target
- Firmware compiles for ESP32-S3 with both ears running the v1 cancelling engine and classifier
- Full BOM costed at about **$275**, aimed at a low cost version Indian factories could actually buy

---

## Applied AI

### 🩺 [Clinical Note Auditor](https://github.com/calebjohndan-hoop/clinical-note-auditor): the LLM reads, the rules decide
`Python` · `FastAPI` · `Groq / Gemini` · `pytest` · **[Live demo](https://clinical-note-auditor.onrender.com)**

Turns a messy clinical note into a SOAP note, safety flags, and a prioritised action checklist.
- Hybrid regex + LLM extraction raised medication recall from **61% to 100%** on 10 held-out real notes
- Every safety decision comes from deterministic rules over a sourced reference table; the LLM can add findings but never remove one
- **97 offline tests**; LLM failures fail loudly, never with a silent "all clear"

### 🎓 [TeachBack](https://github.com/calebjohndan-hoop/teachback): learn by teaching an AI student
`Python` · `Streamlit` · `Gemini structured output` · `difflib` · `pytest` · **[Live demo](https://teachback-ai.streamlit.app)** · *SLAY HACKS 2026*

You explain a topic, an AI student keeps questioning you, and your explanation is marked live against a scheme built from your own notes.
- Every mark needs a quote from your text, and Python verifies the quote exists; invented evidence is rejected
- The score is plain arithmetic in code, never model output; prompt injection attempts are caught before reaching the examiner
- Model fallback plus an offline backup brain that can talk but never marks
- **28 tests**, accessible design (Atkinson Hyperlegible, screen reader labels, no colour-only marks)

### 🗣️ [Audio Accessibility Communicator](https://github.com/calebjohndan-hoop/Audio-Accessibility-Communicator): voice for people who temporarily lost theirs
`Python` · `Streamlit` · `Gemini text + vision` · `gTTS` · **[Live demo](https://audio-accessibility-communicator-aac.streamlit.app/)**

One tap emergency and daily phrases spoken aloud instantly.
- Gemini rewrites rough typed ideas into clear sentences, and a camera mode describes a scene so the user can point and speak
- Cached text to speech, persistent session state, and a usage log with KPI charts
- Works fully offline without an API key; AI features degrade gracefully

---

## Contributions

<p align="center">
<img src="https://ghchart.rshah.org/39d353/calebjohndan-hoop" width="100%" alt="calebjohndan-hoop contribution chart" />
</p>

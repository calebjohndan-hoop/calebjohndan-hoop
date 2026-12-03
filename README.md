<div align="center">

<h1>calebjohndan-hoop</h1>
<p><b>Digital logic, C, and applied AI. Small tools built properly, tested, and shipped with live demos.</b></p>

<img src="https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white" />
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" />
<img src="https://img.shields.io/badge/Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" />
<img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" />

</div>

---

## Featured projects

### ⚡ [GateSim](https://github.com/calebjohndan-hoop/gatesim): gate-level digital logic simulator
`C` · `Kahn's topological sort` · `Makefile` · `shell test suite`

Describe a circuit in a plain text netlist and GateSim validates it, orders the gates, and prints the full truth table.
- Detects multiply driven wires, undriven wires, and combinational loops, and names the gates in the loop
- Reusable `MODULE` / `INSTANCE` blocks: a 4-bit ripple carry adder is built from one full adder
- Test suite checks the 4-bit adder against real arithmetic for **all 512 inputs**
- `--stats` reports critical path depth (9 gates for the 4-bit adder)

### 🩺 [Clinical Note Auditor](https://github.com/calebjohndan-hoop/clinical-note-auditor): the LLM reads, the rules decide
`Python` · `FastAPI` · `Groq / Gemini` · `pytest` · **[Live demo](https://clinical-note-auditor.onrender.com)**

Turns a messy clinical note into a SOAP note, safety flags, and a prioritised action checklist.
- Hybrid regex + LLM extraction raised medication recall from **61% to 100%** on 10 held-out real notes
- Every safety decision comes from deterministic rules over a sourced reference table; the LLM can add findings but never remove one
- **97 offline tests**; LLM failures fail loudly, never with a silent "all clear"

### 🗣️ [Audio Accessibility Communicator](https://github.com/calebjohndan-hoop/Audio-Accessibility-Communicator): voice for people who temporarily lost theirs
`Python` · `Streamlit` · `Gemini text + vision` · `gTTS` · **[Live demo](https://audio-accessibility-communicator-aac.streamlit.app/)**

One tap emergency and daily phrases spoken aloud instantly.
- Gemini rewrites rough typed ideas into clear sentences, and a camera mode describes a scene so the user can point and speak
- Cached text to speech, persistent session state, and a usage log with KPI charts
- Works fully offline without an API key; AI features degrade gracefully

---

## Activity

<picture>
  <source media="(prefers-color-scheme: light)" srcset="https://www.gitskins.com/api/section/heatmap?username=calebjohndan-hoop&theme=github-dark&avatar=https%3A%2F%2Favatars.githubusercontent.com%2Fu%2F291513400%3Fv%3D4&v=recruiter-heatmap-1&mode=light" />
  <img src="https://www.gitskins.com/api/section/heatmap?username=calebjohndan-hoop&theme=github-dark&avatar=https%3A%2F%2Favatars.githubusercontent.com%2Fu%2F291513400%3Fv%3D4&v=recruiter-heatmap-1&mode=dark" width="100%" alt="heatmap" />
</picture>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:1f6feb,100:39d353&height=180&section=header&text=calebjohndan-hoop&fontSize=42&fontColor=ffffff&fontAlignY=38&desc=From%20logic%20gates%20to%20LLM%20agents&descAlignY=58&descSize=16" width="100%" alt="header" />

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=18&duration=2800&pause=900&color=39D353&center=true&vCenter=true&width=620&lines=Gate-level+simulators+in+C;Custom+PCBs+on+ESP32-S3;AI+where+the+rules+make+the+call;Tested%2C+shipped%2C+with+live+demos" alt="typing summary" />

<br/>

<img src="https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white" />
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/ESP32--S3-E7352C?style=flat-square&logo=espressif&logoColor=white" />
<img src="https://img.shields.io/badge/KiCad-314CB0?style=flat-square&logo=kicad&logoColor=white" />
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" />
<img src="https://img.shields.io/badge/Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" />
<img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" />
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" />

</div>

<br/>

<table>
<tr>
<td align="center" width="25%"><b>6</b><br/><sub>featured builds</sub></td>
<td align="center" width="25%"><b>165+</b><br/><sub>automated tests across them</sub></td>
<td align="center" width="25%"><b>3</b><br/><sub>live demos</sub></td>
<td align="center" width="25%"><b>3</b><br/><sub>hackathon builds</sub></td>
</tr>
</table>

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

## 🤖 Applied AI and agents

### 🚩 [Flagsmith Experiment Closeout](https://github.com/calebjohndan-hoop/flagsmith-experiment-closeout) · Agent Skill that finishes A/B tests safely
`Python` · `Flagsmith CLI + API` · `Agent Skills spec` · `GitHub Actions` · *WeMakeDevs Toggle Wars*

Reads an experiment's results, decides if there is a real winner, ships it only after human approval, verifies the live flag, and writes a decision record.
- **Found a gap in Flagsmith:** its sample ratio mismatch check is silently skipped for API-created experiments, so the skill computes SRM itself (matches scipy to 15 decimal places)
- Verified on a live experiment: verdict output matched Flagsmith's dashboard exactly (+87.4% lift, 99.8% chance to win)
- Read-only by default; shipping needs a typed confirm token, production needs a second yes, rollback command saved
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

## 📈 Contributions

<p align="center">
<img src="https://ghchart.rshah.org/39d353/calebjohndan-hoop" width="100%" alt="calebjohndan-hoop contribution chart" />
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:39d353,50:1f6feb,100:0d1117&height=90&section=footer" width="100%" alt="footer" />

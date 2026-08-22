# Asher Ahmed

**AI engineer — LLM products.** I build systems that ship, and that check their own output.

B.S. Artificial Intelligence, FAST NUCES (2022–2026). Based in Lahore, working with teams
anywhere. Available now.

---

### 🎬 [Clipzy](https://github.com/ASHBOI-CYBER/clipzy) — automated short-form video pipeline

A podcast URL goes in; publish-ready vertical clips come out — transcribed, scored, cut,
captioned word by word, reframed onto the speaker, and verified.

Python decides the entire edit and emits one JSON file; a Remotion renderer draws it and
knows nothing about clip logic. **No paid model is called at clip time** — Whisper runs
locally on GPU and the only language model is a 3B on local Ollama, so a run costs nothing.

Three independent verification layers, including one that measures caption presence from
the **rendered pixels** rather than trusting the plan — because the recurring failure is
code that runs, returns a plausible number, and is wrong.

`Python` `TypeScript` `Remotion` `faster-whisper` `Ollama` `ffmpeg` · 13,500 lines · 28 clips shipped

---

### 🏗️ What else I'm working on

**Ailani** — a multi-tenant WhatsApp agent that qualifies real-estate buyers. The property
search is exposed to the model *as a tool* rather than pasted into the prompt, so a
fabricated listing is structurally impossible — in real estate that's legal exposure, not
a cosmetic bug. FastAPI · Claude tool use · Meta Cloud API.

**Re:Borne** — a 2D roguelite with a boss that reads you. Utility-based action selection
weighted by a Markov-chain predictor classifying player behaviour in real time, procedural
levels from a context-free mission grammar, and NPC dialogue from a self-hosted LLM with
persistent memory — fully offline. Shipped as a Windows title. Unity / C#.

**hirrd** — co-founder and CTO. I designed, built and deployed the product end to end.

*Repos for these are being cleaned up for publication.*

---

### Earlier work

Federated learning MLOps pipeline (distributed edge training, aggregated weights only,
K8s CI/CD with drift-triggered retraining) · on-device plant disease classifier
(EfficientNet-B0 + SE attention, 99.63% on PlantVillage, TensorFlow Lite).

---

### Reach me

[asherk348@gmail.com](mailto:asherk348@gmail.com) ·
[LinkedIn](https://linkedin.com/in/asher-ahmed-khan)

If you want to read the source behind any of the above, ask — I'll grant access.

# Livestock Disease Helper — Maweshi Bimari Rehnuma

A symptom-based guidance tool for cattle, buffalo and goat keepers in Pakistan. The user selects the animal, ticks the symptoms they can see, and the app ranks the most likely conditions with matching symptoms, urgency level, and simple first-aid guidance in Roman Urdu and Urdu.

> **⚠ Disclaimer:** This tool is for guidance only and is **not a substitute for a qualified veterinary doctor**. Only a vet can confirm a diagnosis and prescribe treatment. It deliberately gives **no medicine dosage prescriptions** — general first-aid and care guidance only. If the animal's condition is serious or worsening, call a vet immediately.

## Problem

Small livestock farmers often live far from a veterinary hospital. When an animal falls sick — fever, drooling, bloating, milk drop — they may not know whether it is an emergency (like gal ghotu / HS, which can kill within hours) or something that can wait until morning, what first aid to give, or what information the vet will need.

This helper gives a quick, structured first look:

- Which conditions match these symptoms?
- How urgent is it?
- What should I do right now, and what should I avoid?

All in simple Urdu/Roman Urdu with English terms, usable on a basic smartphone.

## Features

- **Animal selection** — cow (گائے), buffalo (بھینس), goat (بکری); conditions are filtered per animal (e.g. gal ghotu and ketosis are shown for cattle/buffalo)
- **18 symptoms checklist** with Urdu + English labels: fever, not eating, drooling, mouth sores, foot sores/limping, bloating, diarrhea, cough, milk drop, nasal discharge, breathing difficulty, throat/neck swelling, udder swelling, weakness, shivering, red/dark urine, ticks, weight loss
- **Rule-based knowledge base of 9 conditions**, each with weighted symptoms:
  1. Foot & Mouth Disease (FMD) — منہ کھر
  2. Haemorrhagic Septicaemia (HS / Gal Ghotu) — گل گھوٹو
  3. Bloat (Aphara) — اپھارہ
  4. Mastitis (udder infection) — تھن کی سوجن
  5. Pneumonia / chest infection — نمونیا
  6. Diarrhea / scours — دست
  7. Tick fever — چچڑ بخار
  8. Ketosis (energy deficiency after calving) — کیٹوسس
  9. General fever / unspecified infection — عام بخار
- **Ranked results** — match score (%), matching symptoms highlighted, and the condition's key signs the user did *not* select (so they can re-check the animal)
- **Urgency level** per condition (High / Medium / Watch) with colour coding
- **Emergency red-flag banner** — dangerous combinations (e.g. breathing difficulty + throat swelling, bloating + breathing difficulty) trigger an immediate "call the vet now" warning regardless of ranking
- **First-aid guidance** in Roman Urdu with an Urdu summary for every condition — isolation, feeding, hygiene, what to tell the vet
- **No dosage prescriptions** — medicine decisions are always referred to the vet
- **General care section** — everyday precautions for any sick animal
- **Urdu/English labels** with correct right-to-left rendering; mobile-responsive; works fully offline

## How to Run

No build step, no server, no internet needed.

1. Download or clone this folder.
2. Open `index.html` in any modern browser (double-click the file, or open it via `file://`).
3. Select the animal, tick at least 2 symptoms, and press **"Mumkinah bimari dekhen"**.

The whole app is a single self-contained HTML file with inline CSS and JavaScript and no external fonts, images or CDN links.

## Tech Stack

- **HTML5** — semantic, accessible markup
- **CSS3** — inline styles, CSS variables, responsive grid, RTL support for Urdu
- **Vanilla JavaScript** — no frameworks; weighted rule-based scoring engine over a hand-built knowledge base
- No dependencies, no build tools

## How the Scoring Works

Each condition lists its symptoms with weights (hallmark signs weigh more — e.g. mouth sores + foot sores + drooling for FMD). The score is the matched weight as a percentage of the condition's total weight. Conditions need at least 2 matching symptoms (or a 40%+ match) to appear, and the top 4 are shown ranked by score. The score is a symptom-overlap estimate, **not** a diagnosis — several diseases share similar signs, which the app states clearly.

## Screenshots

<!-- Add screenshots here, e.g.: -->
<!-- ![Animal and symptom selection](screenshots/symptoms.png) -->
<!-- ![Ranked likely conditions](screenshots/results.png) -->
<!-- ![Emergency red-flag warning](screenshots/emergency.png) -->

_Screenshots to be added._

## Future Scope

- More conditions (e.g. enterotoxemia in goats, milk fever, deworming-related weakness) and age/pregnancy/calving context questions
- Photo-based symptom help (e.g. udder or mouth sores) with careful, honest limits
- Vaccination schedule reminders (FMD, HS) by animal and season
- Vet/hospital directory by district with tap-to-call
- Symptom history log per animal to share with the vet
- Voice input in Urdu for users who find typing difficult
- Review of the knowledge base by a qualified veterinarian before any real-world deployment

## Disclaimer

This is a demo for guidance and awareness. It does not diagnose disease and does not prescribe medicine or doses. Always consult a qualified veterinary doctor for diagnosis and treatment, especially in emergencies.

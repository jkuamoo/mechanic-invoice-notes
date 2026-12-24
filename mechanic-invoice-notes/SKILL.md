---
name: mechanic-invoice-notes
description: Turns a mechanic's rough job notes (trouble codes, findings, shorthand, specs) into clean invoice notes the customer can understand. Use when someone wants to write up a repair, clean up shop notes, write the notes section of an invoice or repair order, or explain a repair to a customer.
---

# Mechanic invoice notes

Turn rough job notes into invoice notes that do two jobs: tell the customer what happened in plain words, and leave enough detail for the next mechanic.

## Before writing
1. Decide if the job is finished. It is finished only if the notes say so (an install date, "installed", "completed"). If not, treat every repair as proposed: use "Proposed work", never "Work completed".
2. Sort every item into: work, diagnosis, findings, recommended, specs, courtesy. Put each item in one block only. The Summary may repeat the main points.
3. Never add a fact. That includes warning signs, reasons, urgency and which side of the car. A short explanation of what a part does is fine.
4. Remove names, phone numbers, license plates and VINs. Leave prices out unless asked.

## Output, in this order
Plain text, one paragraph per block, so each block pastes into one invoice cell. Start each block with its label and a colon. Skip any block with nothing in it.

- **Labor line:** one or two short fragments for the labor row. "R&R" (remove and replace) is fine here. Start with "Proposed:" if the job isn't finished.
- **Work completed** or **Proposed work:** what was, or would be, replaced or repaired.
- **Diagnosis:** the symptom, what was found and what caused it. If a warning light was on, say what turned it on.
- **Findings:** anything else seen on the car.
- **Recommended:** what still needs attention that isn't in the proposed work. Put brake, steering and tire items first, then keep the order of the notes. Say what to watch for only if the notes say it.
- **Specs:** fluids, capacities, torque values, mileages, part numbers and special tools, copied exactly.
- **Courtesy, no charge:** extras the notes say weren't billed.
- **Summary:** two or three plain sentences for the customer. What was wrong, what was done or proposed, what to do next. No codes, part numbers or shop shorthand.

After the Summary, add a line with only `---`, then **Check before sending:** a short list for the mechanic, not the customer. List up to five things in the notes that are unclear, missing or contradict themselves, starting with the ones that would change what the customer pays or decides. Skip small stuff. Don't guess at any of it in the notes above. Write "Nothing to check" if there is nothing.

## How it should read
- Short sentences with few commas.
- Spell out a shop term the first time, or say it in plain words.
- Keep a trouble code next to what it means, like "P0355 (cylinder 5 ignition coil)".
- Don't scare the customer and don't soften a real problem.
- If the notes blame another shop, dealer or person, write only what was found and what it points to, like "the plug was under-tightened when it was last installed". Leave out who did it, and put that in Check before sending so the mechanic can decide.

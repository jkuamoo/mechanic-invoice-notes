# Mechanic Invoice Notes

An AI skill that turns a mechanic's rough job notes into clean invoice notes a customer can understand. Use it when you finish a diagnosis or a repair and need to write it up.

It also gives the mechanic a short private list of things to double-check before the invoice goes out, instead of guessing at them.

## Example

These are real notes from a 2017 Subaru Outback, typos and all. The job wasn't done yet and some details were missing, which is where a write-up usually goes wrong.

### Rough notes in

```text
2017 Subaru Outback. Order date: 8/4 diagnosis. Install date: (blank)
Front CV Axle L/R R&R including output/transaxle seals. Tie Rod R&R, alignment required.
Subaru OEM output shaft/axle seal driver installation tool required.
Lower strut nut/bolt (x4) torque 114ft lbs.
Front axle nut (x2) torque 162ft lbs.
Transfer case capacity 75W-90 GL-5 1.2/1.3qt
Transfer case overflow/fill 37ft lbs, drain 52ft lbs.
Overflow/fill plug gasket (x2) 803918060
Drain plug gasket 803926090
Diagnosis: Front cv axles, light prevalent creak on acceleration mid turn. Noise present only when torque is applied and wheel is turned.
Findings: Symptom isolates to the front outer CV joint (loads under toque & steering angle). Inspection of the photographed axle shows the outer boot pleats wet and slinging grease. This indicates a compromised boot running the joint dry; consistent with the creak. Suspension ruled out, sway bar endlinks and bushings were replaced on this vehicle previously, and noise is localized to the axle acceleration and not body roll. Strut confirmed not leaking, nothing in area accounts for noise. Additionally, the passenger side inner (inboard) CV joint is also beginning to leak.
Recommend input axle seal replacement since axles need to be removed.
```

### Invoice notes out

**Labor line:** Proposed: R&R front CV axles (left and right) with output/transaxle seals. R&R tie rod, alignment required.

**Proposed work:** Replace both front CV axles, left and right. These are the shafts that carry power from the transmission to the front wheels. Replace the output/transaxle seals at the same time. These seals keep fluid in where the axles connect. Replace the tie rod, which links the steering to the wheel. An alignment is required with this work.

**Diagnosis:** There is a light but prevalent creak from the front when accelerating mid-turn. It only happens when power is applied and the wheel is turned. The noise was traced to the front outer CV joint, the flexible joint at the wheel end of the axle. That joint is under load in exactly those conditions. The outer rubber boot on the inspected axle is wet and slinging grease. This points to a compromised boot that is letting the joint run dry, which is consistent with the creak. The suspension was ruled out. The noise follows acceleration and not body roll, and the strut is not leaking. Nothing else in the area accounts for the noise.

**Findings:** The passenger side inner CV joint, at the transmission end of the axle, is also beginning to leak. The sway bar end links and bushings were already replaced on this vehicle previously.

**Recommended:** Replace the input axle seal during this job, since the axles need to be removed anyway.

**Specs:** Lower strut nut/bolt (x4) 114 ft lbs. Front axle nut (x2) 162 ft lbs. Transfer case fluid 75W-90 GL-5, capacity 1.2/1.3 qt. Transfer case overflow/fill plug 37 ft lbs, drain plug 52 ft lbs. Overflow/fill plug gasket (x2) 803918060. Drain plug gasket 803926090. Special tool required: Subaru OEM output shaft/axle seal driver installation tool.

**Summary:** The creak you hear when accelerating through a turn points to a front axle joint that is losing its grease and running dry. We propose replacing both front axles and their seals, along with a tie rod, followed by an alignment. We also recommend replacing one more axle seal during the same job, since the axles will already be out.

***

**Check before sending:**

- Tie rod: the notes list the replacement but give no reason for it. They also don't say which side, inner or outer, or how many.
- Input axle seal: it is recommended separately, but output/transaxle seals are already in the job. Confirm whether this is a different seal and an added cost.
- Outer CV joint: the notes don't say which side has the leaking outer boot. Only the inner joint leak is marked as passenger side.
- Job status: the install date is blank, so everything is written as proposed. Update it if the work is done.
- Transfer case fluid: specs and gaskets are listed, but a fluid change isn't listed as work. Confirm whether it is part of the job.

## What testing changed

I tested it on three real jobs that weren't used to write it: a spark plug and coil failure, a CV axle diagnosis and a head gasket service. Each run started fresh.

- It made up warning signs that weren't in the notes. The skill now says never to add warning signs, reasons or urgency.
- It had no rule for a job that wasn't finished. It now checks that first and writes "Proposed work" instead of "Work completed".
- It repeated blame on another shop to the customer. It now sticks to what was found and leaves that call to the mechanic.

## Install

**Claude app:** put `SKILL.md` in a folder named `mechanic-invoice-notes` and zip the folder. Go to Customize > Skills, click +, then Create skill, then Upload a skill. Choose the zip.

**Claude Code:** copy the `mechanic-invoice-notes` folder into `~/.claude/skills/`, then restart Claude Code.

Then paste your rough notes and ask: "Write these up for the customer."

Always read the result before you send it.

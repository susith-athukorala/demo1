# Integration Engine · Patient Journey Replay

A teaching demo of how a hospital integration engine moves messages between clinical systems. It follows one fictional patient over 35 hours, from ED to discharge to home monitoring. It shows HL7 v2, FHIR R4 and CDA messages, terminology mapping, acknowledgements, an error and its recovery, and a queued delivery to an offline GP practice.

Everything is simulated: the patient, the hospital, the identifiers and the messages. The message structures are simplified for teaching.

## What it shows

| Step | Message | Teaching point |
|---|---|---|
| ED arrival | ADT^A04 | One message fanned out to five subscribers (publish/subscribe) |
| Triage | FHIR Condition | Free text coded to SNOMED CT 29857009 through the terminology server |
| Orders | ORM^O01 (lab and imaging) | ORC/OBR pairs, STAT priority, portable X-ray (OBR-30), full ACK messages |
| Aspirin order | RDE^O11 + RXR → MSA\|AE | Rejected: ERR-1 points to PID-3 with code 204, unknown key identifier (table 0357) |
| Record linkage | ADT^A40 | Merging a temporary ED number into the permanent MRN |
| Replay | RDE^O11 | The engine rewrites PID-3 using the merge, gives the message a new control ID and replays it |
| Results | ORU^R01 | A local lab code mapped to LOINC 89579-7; a PACS image link |
| Admission | ADT^A06 | Changing an ED attendance into an inpatient stay |
| Discharge | ADT^A03 | Closing the episode everywhere |
| My Health Record | CDA discharge summary | LOINC 18842-5 document, SNOMED CT-AU coded diagnosis |
| GP copy | REF^I12 | The receiver is offline, so the message is queued and retried |
| Home monitoring | FHIR ServiceRequest, Observation | LOINC 85354-9 BP panel, abnormal flag routed to EMR and GP |

## HL7 v2 detail

The HL7 v2 messages follow the v2.4 structures (ADT_A01, ADT_A39, ADT_A06, ADT_A03, ORM_O01, RDE_O11, ORU_R01, REF_I12 and ACK). They include the segments you usually see in Australian messages: MSH, EVN, PID, PD1, NK1, PV1, PV2, AL1, DG1, MRG, ORC, OBR, OBX, NTE, RXE, RXR, RF1, PRD, MSA and ERR. Every field is placed by its field number, so positions are correct. Some Australian conventions are included: PID-3 repeats for MRN, Medicare (AUSHIC^MC) and IHI (AUSHIC^NI); PID-10 for Indigenous status; SNOMED CT coded as SCT; and LOINC as LN, with the local code kept as the alternate.

**Tap or hover on any field** in the inspector to see its field number and name (for example PID-3 · Patient Identifier List), the segment it belongs to, and its components broken out (.1, .2 …).

The messages are still simplified. Optional fields that a real site might fill (financial class, insurance IN1/IN2, guarantor GT1, and so on) are left empty. Check site- and jurisdiction-specific profiles, such as the AS 4700 series and state health specifications, before treating any field as required.

## Using it

- **Play / Next / Prev** step through the narrated messages. The **message inspector** shows the message itself with the key field highlighted.
- **Timeline:** one row per system. Hollow circles are sent messages, filled circles are received ones, diamonds are terminology lookups, and a dashed gold line means the message waited in a queue. Tap the timeline to jump.
- Long quiet periods, such as overnight, fast-forward automatically.
- Drag the globe to rotate it. Keyboard: Space plays or pauses, and the arrow keys step.

## Host on GitHub Pages

Upload `index.html` to a repository, or to a folder such as `/interop-demo/` in `susith-athukorala.github.io`. Then turn on **Settings → Pages → Deploy from a branch** if it isn't already on.

## Editing the scenario

In the script:

- `SYS` holds the ten systems.
- `MSGS` holds the narrated messages. Each has a time (`t`, in minutes from Day 1 07:30), source, destinations with status (`ack`, `nack`, or `queued` with an `at` time), message type, standard, narration text, raw message and the field to highlight.
- `BG` generates the background traffic from other patients.

## Caveats for teaching

- The codes are shown for illustration. Check them against the current SNOMED CT-AU and LOINC releases before reusing them.
- Real My Health Record uploads use a signed CDA package through a conformant B2B gateway. That is shown here only in outline.
- The "routing mesh" inside the globe is a visual device. Real engines route by channels and rules, not by a neural network.

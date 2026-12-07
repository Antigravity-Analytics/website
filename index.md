# Antigravity Analytics — Intelligence for work that happens in the physical world.

Antigravity Analytics Private Limited builds operational software for real-world businesses, deploys inside live workflows, and structures the physical truth machines will eventually learn from.

- **01 / Live Deployments** — Active
- **02 / Universal Capture** — R&D
- **03 / Embodied Intelligence** — Horizon

Links: [Research Log](/research) | [Explore Mise](/mise) | [Partner](/partner)

## 01 / The Gap — Real work is still unmeasured where it happens.

Enterprise software tracks invoices, orders, and payroll. It has no visibility into what hands actually did, what was wasted, or how an operator fixed a failure mid-shift. We build systems from inside the operation to close that gap—and keep a human in charge of every final call.

- **Kitchens:** Food prepped, sold, and wasted are three different numbers. Most systems only see one.
- **Construction:** Contracted, claimed, accepted, and paid are four different states tracked as one.
- **Mechanics:** A vehicle logs its own fault; almost none of it reaches the job log, estimate, or parts list.

## 02 / Live Deployments — Earning the right to sit inside the operation.

Both our flagship product and custom field deployments run inside active physical businesses today, solving concrete operational bottlenecks while grounding our architecture in real-world variance.

### Mise — Kitchen Back-Office System (Live · Product 01 · Kitchens)

Every POS sale deducts exact grammage recipes from live stock. When inventory drops below threshold, Mise drafts the purchase order and an operator approves it in one tap.

- Explore Mise: https://antigrav.si/mise
- Live interactive demo: https://demo.mise.antigrav.si/

### Modular Field Deployments (Active · Field Systems · Multi-Sector)

We deploy tailored operational systems directly into physical businesses using repeatable, deterministic infrastructure primitives—never silent AI guesswork.

Flow: Field Input (POS / Counts) → Ledger (BOM Math) → Gate (1-Tap Human) → Audit Log (Verified)

Primitives:
- **Primitive 01:** Deterministic BOM Ledger
- **Primitive 02:** Shift Variance & Audit
- **Primitive 03:** Human Approval Gate
- **Primitive 04:** Vendor Procurement Sync

## 03 / The Staircase — Each step funds the next, and feeds it.

We do not start with a robot looking for a job. We start inside real work, structure how it happens, and only then give that intelligence a body.

1. **01 Deploy the software (Active):** Mise and modular field systems running live jobs, earning trust and ground-truth records.
2. **02 Capture inside work (R&D):** One trade-agnostic sensor kit (wearable vision, hand kinematics, room state) tied to outcomes.
3. **03 Unify the format (Research):** Standardizing Physical Work Episodes across trades and benchmarking against clean lab corpora.
4. **04 Train one brain (Horizon):** Cross-trade physical skills—grasping, sequencing, error recovery—tested in live operations.
5. **05 Give it a body (Horizon):** Partner with mechatronics leaders first, deploying general systems into the trades we already serve.

### Step 02 Direction — Universal Capture Kit (One Case, Every Trade)

Hardware concept direction (R&D). Final sensor package is governed by field trial validation.

- **01 / Wearable Vision (Mask / Safety-Glasses Camera):** First-person sightline, head orientation, voice callouts. Kitchen mask / Safety glasses. RGB 60fps + Audio + Head IMU. Concept direction (R&D).
- **02 / Sensor Gloves (Hand Kinematics):** Finger articulation, grip transitions, tool contact, hold duration. 60–120 Hz synchronized. Concept direction (R&D).
- **03 / Rugged Field Recorder (Edge Synchronization):** Local edge compute node with hardware PTP (<2ms drift) and multi-shift NVMe buffering. Concept direction (R&D).
- **04 / Torso IMU Sensor Shirt (Body Mechanics):** Upper-body posture, reach vectors, shift exertion. Washable textile IMU panels. Concept direction (R&D).
- **05 / Overhead & Room Cameras (Spatial Context):** Station overhead + wide scene multi-agent & object tracking. Concept direction (R&D).
- **06 / Business Record Link (Commercial Ground Truth):** Binds sensor streams directly to POS tickets, BOM deductions, supplier invoices, and human approval logs. Software layer active today. Format: Physical Work Episode v0.1.

### Schema Spec — Physical Work Episode (PWE v0.1)

A 10.0s reference trace across four synchronized layers:
- **01 / Operational Trigger:** POS ledger ticket events
- **02 / Physical State:** 60Hz hand/tool IMU kinematics
- **03 / Inventory Delta:** Exact deterministic recipe BOM deductions and shift variance flags
- **04 / Outcome & Gate:** Explicit human 1-tap commit gate and immutable audit log

## 04 / Method — Built from inside real work.

- **01 / Evidence — Measure before we claim:** Nothing ships on this site or inside operational software without deterministic arithmetic and field evidence underneath it.
- **02 / Proximity — Inside, not outside:** A physical business is a living cell, not a rock to watch from the curb. Software has to operate inside the membrane to learn the work.
- **03 / Command — The human stays in charge:** Our systems observe, calculate, and propose. An operator explicitly approves before anything is ordered, accepted, or paid.

### Research Log // Working Specifications

Lab data teaches clean examples. Real jobs teach the work. Read working engineering notes on commercial variance, deterministic approval gates, the Physical Work Episode format, and commercial dataset licensing boundaries at https://antigrav.si/research.

### Leadership

A small company, led by the people who run it.

- **Founder:** Ganga Singh — Founded Antigravity Analytics and runs it day to day, as the company's founder and only executive. (https://www.linkedin.com/in/g-singh-01)
- **Director:** Gurbachan Singh Grover — Director of Antigravity Analytics Private Limited.
- **Director:** Gurpreet Singh — Director of Antigravity Analytics Private Limited.

Antigravity Analytics Private Limited is incorporated in India and recognised by DPIIT as a startup. It operates from Ontario, Canada.

## 05 / The Horizon

> "When robots land on Mars, someone has to teach them to cook. We're writing the cookbook."

Earth is the training ground. We are partnering with patient capital, technical collaborators, and robotics and hardware teams building what comes after software.

## The Dispatch & Direct Channels

- **The Dispatch:** Field notes on operations, deterministic records, and the work behind Mise.
- **General & Field Deployments:** hello@antigrav.si
- **Investors / Patient Capital:** endowing@antigrav.si
- **Hardware & Proving Grounds:** https://antigrav.si/partner

## Institutional Recognition & Startup Grants

- **NVIDIA Inception Program:** Program Member (https://antigrav.si/#recognition)
- **Microsoft for Startups Founders Hub:** Microsoft Startup Grant Recipient
- **AWS Activate (Amazon Web Services):** Amazon Startup Grant Recipient
- **Cartesia Startups Grant:** Grant Recipient (https://cartesia.ai)
- **DPIIT Authorised Startup:** Department for Promotion of Industry and Internal Trade, Startup India (Government of India)

## Governance & Measurement

- Privacy notice: https://antigrav.si/privacy
- Analytics: Simple Analytics (privacy-first, cookie-free, honors DNT) and consent-gated Meta Pixel (`ag-consent-v1` in localStorage; no TikTok pixel).
- Error monitoring: Sentry (technical browser error reporting).

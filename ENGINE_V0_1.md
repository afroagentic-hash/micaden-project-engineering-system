# MPES Shared Operating Engine v0.1

**Date:** 2026-07-16  
**Status:** Working design  
**Purpose:** Create one reliable working system for Codex, Claude, and Gemini so source material, assignments, outputs, evidence, and decisions do not need to be repeatedly copied between chats.

## 1. The practical design

The engine is deliberately small. It is not a separate productisation programme and it is not a substitute for product evidence. It creates the shared working conditions needed to process the first two live cases well.

```text
Google Drive project vault
   ├─ original files and source documents
   ├─ current control documents
   ├─ model assignments and handoffs
   └─ approved deliverables
            │
            ▼
        MPES control record
  decisions · assumptions · evidence · workstreams
            │
     ┌──────┼──────┐
     ▼      ▼      ▼
   Codex  Claude  Gemini
  integrate verify research
     └──────┴──────┘
            │
            ▼
     reviewed project output
```

## 2. Source of record

Google Drive will be the **project vault**: it holds the original materials, working documents, evidence files, handoff notes, and approved deliverables. The MPES registers are the **control record**: they state what is decided, what remains assumed, what can be claimed, and what happens next.

Until Drive access is active, this repository holds the working control record. Once the shared Drive vault is established, the control documents will be maintained there with clear links from the repository; source files must not be duplicated merely to give a model access.

## 3. Drive structure to establish

```text
DRC Transformation Initiative/
├── 00_CONTROL/       project state, decisions, assumptions, evidence, workstreams
├── 01_SOURCES/       original founder, product, partner, and institutional material
├── 02_HANDOFFS/      bounded task briefs and model outputs
├── 03_REVIEW/        verification, red-team, and research notes
├── 04_CASES/         Permazyme and Ecozyme records
├── 05_DELIVERABLES/  approved executive material only
└── 99_ARCHIVE/       superseded material; never silently overwrite evidence
```

## 4. Roles and boundaries

| System | Role | Required output |
|---|---|---|
| Codex | Operating integrator and knowledge manager | Updates the control record, turns source material into structured work, assembles decision-ready artifacts. |
| Claude | Verification and challenge | A bounded review: supported claims, unsupported claims, questions, risks, and a clear recommendation. |
| Gemini | File-grounded research and comparison | Sourced research note, options, relevant comparisons, and confidence limits. |
| Founder | Authority and primary facts | Confirms facts, makes decisions, owns relationships, and approves external communication. |

No model may silently convert an assumption into a fact. No output becomes a deliverable until its sources, status, and owner are recorded.

## 5. The standard handoff

Every assignment and every returned model output uses this short structure:

1. **Purpose / decision supported**
2. **Named source files and links**
3. **Question or task**
4. **Expected output and evidence standard**
5. **Claims supported, claims uncertain, and claims unsupported**
6. **Recommended next action and owner**

This makes a review reproducible even when different models are used.

## 6. The no-copy-paste test

The first test is a small real task from the existing Drive material:

1. Codex indexes a chosen source folder and prepares a handoff record.
2. Gemini produces a file-grounded synthesis or comparison in the shared project area.
3. Claude reviews the defined claims and records challenges against the same source set.
4. Codex reconciles the outputs into the control record and identifies the founder decision required.

The test succeeds only if the source files and model outputs can move through this sequence without the founder manually transferring text between tools. If a service cannot write directly to Drive, its remaining manual step will be explicitly documented and automated only after the first workflow is proven useful.

## 7. Delivery sequence

1. Install and authorise Google Drive for Codex.
2. Locate the existing DRC project materials and create the vault structure around them.
3. Set up the control record and handoff template in Drive.
4. Confirm access and practical limitations for Claude and Gemini.
5. Run the first end-to-end test on a real project subset.
6. Use the proven engine to process Permazyme and Ecozyme; pursue a formal API automation layer only where the live test shows it removes a real repeated step.

## 8. External requests

If source material is insufficient after the first evidence pass, draft a specific information request to the relevant product company. The founder approves the recipient and message before anything is sent. The request should ask for technical evidence, references, ownership/IP and authorised representation, cost logic, delivery capability, pilot parameters, and applicable risks—not make unverified claims about the programme.

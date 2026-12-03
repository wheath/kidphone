# kidphone

A simple "dumb" phone with GPS for kids in Nepal: takes a SIM, sends and receives SMS right away, reports GPS location, and treats voice as a carrier-approval question.

## Goals

1. SMS works as soon as a SIM registers.
2. GPS works (receive-only, no carrier involvement).
3. Data connection for location reports and optional messaging over IP.
4. Voice: depends on carrier (VoLTE) approval for the device. Not a design choice.
5. Hardware first, approvals second (but approvals gate selling the device).

## Status

Early research. No hardware tested yet. See `docs/`.

## Where things are

| Path | What |
|---|---|
| `docs/research.md` | What we learned about modules, Nepal networks, approvals |
| `docs/hardware.md` | Candidate chips and boards, variant warnings |
| `docs/approvals.md` | NTA type approval, IMEI registration, carrier VoLTE |
| `docs/test-plan.md` | First hardware test on a live Nepal Telecom SIM |
| `docs/action-items.md` | Who to contact and in what order |
| `docs/contacts.md` | Organizations and where to find them (verify before use) |
| `outreach/` | Email drafts (placeholders, no personal details) |
| `firmware/` | Firmware notes and test scripts (empty for now) |

## Recommended first step

Buy one A7670E board with GPS, insert a Nepal Telecom 4G SIM, and run `docs/test-plan.md`.

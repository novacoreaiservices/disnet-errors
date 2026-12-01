# Disnet errors

Error and incident log for the Novacore disNet / Dispersed fleet (three nodes, all disNet v1.9.6):

- ghelmen-sakpel = x570 (RTX 5090)
- hedmehg-megsegh = x870 (RTX 5090)
- drewwegh-domster = adam5070 (RTX 5070 Ti)

## Files

- `stopping-episodes.csv` — ghelmen-sakpel stuck in console status "Stopping" after a session ends. Six episodes so far (Nov 20, 23, 24, 25, 27, Dec 1, 2026).
- `adverse-runs.csv` — runs that ended Failed, Cancelled, or Completed with an adverse classification.
- `nvidia-container-errors.csv` — "Unknown error running Nvidia container, please check your configuration" occurrences.
- `gpu-drop-offs.csv` — Xid 79 GPU drop-offs on x870.
- `gateway-drops.csv` — gateway drop/reconnect events.

## Watchdog rules (standing, user-granted 2026-11-27)

- x570's disNet only. Trigger: Stopping seen + 15 minutes elapsed (changed from 30 min on 2026-12-01). Fresh console confirmation read + rig check (service active, no job working) before restarting. One restart per episode. An emergency chat alert fires the moment a new episode is first seen.
- Never touches any Sogni worker. The Nvidia-container-error restart watch covers adam5070 only; the 4-errors/hour Sogni guard covers #478 only.

## Notes

- No wallet addresses, API keys, or other secrets are stored in this repo.
- Earnings figures live in the sibling repo `novacoreaiservices/disnet-income-history`.
- Data is appended by the watchdog and the hourly audit; older rows come from the operator's incident notes.

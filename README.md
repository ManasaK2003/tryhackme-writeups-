# TryHackMe: Snow Trail

**Room:** https://tryhackme.com/room/snowtrail
**Category:** Digital forensics / incident response (interactive 3D lab)
**Status:** Completed (160 points)
**Date completed:** 2026-12-15

> Spoiler-free writeup. In line with TryHackMe's writeup rules, it contains no flags or answers (no IPs, aliases or locations), only the approach and what I learned.

## Overview

Snow Trail puts you in the shoes of a security analyst on night shift in a festive SOC office. A digital assistant on your phone briefs you: the town has gone quiet overnight, there is a breach, and evidence from the affected systems is on its way to your inbox.

The lab has two phases:

1. **Investigation**: work through five evidence tasks, each adding a clue to a case file (5/5 clues).
2. **Containment**: disconnect the devices that were being abused to stop the intrusion (3/3 devices).

## Phase 1: Investigation

Each task arrives as an email from the Digital Assistant, and each one has you pick the right tool or device for the job.

### Task 1: Repair the 4K footage
- The email asks you to repair damaged 4K surveillance video.
- Used a **Video Processor** tool: adjusted denoise, stabilization, sharpness, artifact removal and frame repair on the corrupted CCTV clip.
- Noted the camera label and **timestamp** on the footage. That timestamp became the pivot for the next task.

### Task 2: Search the network log
- The log lives on the server that manages the office network and has to run 24/7 to record every connection.
- Used `grep` to search the network log for the timestamp from the footage.
- The matching entries listed several connecting hosts. Comparing the internal address ranges with the external one identified the suspicious source.
- **Takeaway:** correlating a timestamp from one source (video) with another (logs) is a classic forensic pivot.

### Task 3: Recover the browser profile
- The damaged computer from the breach was in the meeting room and could not be moved.
- Brought a portable laptop that runs on its own battery, connected it to the damaged machine, and searched the recovered evidence files.
- Found a suspect-profile file with the user identity details, including the attacker's alias.
- **Takeaway:** choose the right hardware for on-site evidence recovery, and work from a copy where possible.

### Task 4: Restore the evidence image
- A scrambled image had been recovered from a mobile device.
- Rebuilt it on a machine that can handle heavy processing without overheating, then inspected the repaired image for where it was taken.
- **Takeaway:** image metadata and content can reveal location, which helps attribute an intrusion.

### Task 5: Case file review
- Combined the clues from the earlier tasks to answer the room's questions.

## Phase 2: Containment

- After the investigation, the assistant has you stop the intrusion by disconnecting devices from the network.
- Three everyday office devices were involved: a **printer**, a **smart speaker** and a **smart climate control panel**.
- Each device screen offers a connect/disconnect control, and the assistant explains why each one is a risk (always on, always connected, joined to the office network so others can send it data).
- **Takeaway:** convenience devices are often unmanaged and rarely patched, so they widen the attack surface and need to be inventoried and segmented.

## Key takeaways

- Correlate evidence across sources (video, network logs, recovered files, images) to build a timeline.
- Pick the right tool and hardware for each evidence type.
- Containment matters as much as investigation. Know what is on your network.
- Unmanaged connected devices are a real intrusion path.

## Skills practised

- Evidence triage and artefact recovery
- Log searching with `grep`
- Timeline building and attribution
- Incident containment

## References

- TryHackMe room: https://tryhackme.com/room/snowtrail

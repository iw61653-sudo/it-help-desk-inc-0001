# INC-0001 | Troubleshooting Small Text in Microsoft Edge

In this simulated help desk ticket, I traced unusually small
webpage text to reduced page zoom in Microsoft Edge. The key
clue was that the Windows taskbar icons stayed the same size.

## Ticket Information

| Ticket Detail | Value |
|---|---|
| Technician | Omar Lopez |
| Environment | Microsoft Edge on Windows, home lab |
| Category | Browser display |
| Priority | Low |
| Status | Resolved |

## Reported Issue

The user reported unusually small text on a webpage.
I assigned low priority because the issue appeared limited
to that page.

## Troubleshooting

1. **Reproduce the issue.**

   I held `Ctrl` and pressed the minus key (`-`) in Edge
   to reduce page zoom.

2. **Compare the page with Windows.**

   The webpage text shrank while the taskbar icons
   stayed the same size.

3. **Narrow down the cause.**

   Since only the page changed, I focused on Edge's
   page zoom. It was below its original level.

## Root Cause

Microsoft Edge page zoom was set below its original level,
causing webpage text to appear unusually small.

## Resolution and Verification

With the affected page open, I pressed `Ctrl + 0` (zero)
to restore the browser's default zoom.

I confirmed that the text returned to its original size
and marked the ticket resolved.

## Skills Demonstrated

- Technical troubleshooting
- Problem isolation
- Microsoft Edge configuration
- Incident classification and prioritization
- Technical documentation
- Resolution verification

## What I Learned

Comparing the affected page with a part of the screen
that stayed the same helped me decide which setting
to check first.

I could resolve the issue in Edge without changing
Windows display settings.
## Supporting Documentation

View the original simulated IT Help Desk ticket,
including troubleshooting steps, root cause analysis,
resolution, and verification.

[📄 View Original IT Support Ticket (PDF)](./INC-0001-Edge-Zoom.pdf)

## Author

**Omar Lopez**

Cybersecurity AAS Student | Harper College

CompTIA Tech+ Certified

---

This project was completed as a simulated IT support
home lab for educational and professional development.

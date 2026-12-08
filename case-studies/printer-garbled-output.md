# Printer Printing Random Symbols — Driver Reinstall

**Ticket:** INC405787 · **Priority:** Medium · **Status:** Resolved
**User:** Nina Patel, Engineering (Floor 2)
**Category:** Printing / Drivers

## Problem
Everything the user printed came out as random symbols instead of normal text. It started suddenly that morning. She needed to print client contracts for meetings that afternoon, so the fix was time-sensitive.

## What the ticket told me
- **The printer's own test page printed normally.** That means the printer hardware, toner and paper path were fine, so the problem was on the computer side.
- **Restarting the PC didn't help.** A one-time glitch was unlikely, and something on the computer was consistently sending bad data.

My working theory was a corrupted or mismatched print driver, which is the software that turns a document into commands the printer understands. When it breaks, the printer gets data it can't read and prints gibberish.

## Steps taken
1. Connected to the user's PC with Remote Desktop.
2. Opened **Device Manager → Print queues** to find the exact printer model.
3. Searched for that model's driver download.
4. **Checked that the site was the manufacturer's official domain** before downloading, not an ad or a third-party "driver" site. Fake driver sites are a common way malware gets installed.
5. Downloaded and ran the official driver installer.
6. Restarted the PC to finish the install.
7. Signed back in to the workstation.
8. Printed a test page from **Settings → Devices → [printer] → Print Test Page**, then confirmed with the user that her documents printed correctly.

## Root cause
A corrupted or mismatched print driver on the user's PC.

## Resolution
Reinstalled the correct driver from the manufacturer's official site. The test page and the user's own documents printed normally, and the ticket was closed.

## What I learned
- **Narrow it down first.** A good printer test page plus garbled output from the PC points to the computer, not the printer, so I didn't waste time on hardware.
- **Only download drivers from official sources.** Checking the domain is a quick step that protects the whole network.
- **Never collect a user's password.** The simulator had me ask for her password over chat to sign back in. In a real environment, I'd have the user type it themselves or use an admin account, because passwords shouldn't be shared in chat or anywhere else.
- **Prove the fix.** A ticket is only resolved once the user confirms it works.

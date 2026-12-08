# VPN Won't Reconnect — DNS Cache Flush

**Ticket:** NET17952109978010 · **Priority:** High · **Status:** Resolved
**User:** Andrew Kim, Sales (Remote, working from home)
**Category:** Network / VPN

## Problem
The user's VPN disconnected and would not reconnect. Because he works remotely, losing the VPN meant he couldn't reach any internal company resources. That's why the ticket was High priority.

## What the ticket told me
- **The user is remote.** All of his access to company systems depends on the VPN, so this blocked his whole workday.
- **The VPN connected before and then stopped.** That suggested something on his PC had gone stale or broken, not that his account or the VPN setup was wrong.

My working theory was a bad DNS cache entry. A VPN client connects to the company's VPN server by name. Windows stores a saved list of names and addresses (the DNS cache), and if that list holds an old or wrong address for the VPN server, the client keeps trying the wrong place and never connects.

## Steps taken
1. Noted from the ticket that the user was working remotely.
2. Connected to the user's PC with Remote Desktop.
3. Opened Terminal on the remote PC.
4. Ran `ipconfig /flushdns` to clear the DNS cache.
5. Restarted the PC to apply the change.
6. Signed back in to the workstation after the reboot.
7. Opened the VPN client and clicked **Connect**.
8. Confirmed the VPN tunnel came back online.

## Root cause
A stale or corrupted DNS cache entry stopped the VPN client from reaching the VPN server.

## Resolution
Cleared the DNS cache with `ipconfig /flushdns` and restarted the PC. The VPN reconnected and the user could reach internal resources again.

## What I learned
- **Check the user's location first.** A remote user with no VPN has no access to anything internal, which raises the priority and changes how you reach their PC.
- **Remote users need a support tool that doesn't depend on the VPN.** In a real environment, if the VPN is down, normal internal Remote Desktop won't reach the PC. You'd use an internet-based remote support tool (like Microsoft Quick Assist) or walk the user through the steps by phone.
- **`ipconfig /flushdns` is a quick, safe first step** for "it worked yesterday, now it can't connect" problems, because it only clears saved addresses so Windows looks them up fresh.
- **Never collect a user's password.** The simulator had me ask for his password in chat. In a real environment, the user should sign in themselves, because passwords shouldn't be shared in chat.
- **Confirm with the user.** The fix counts once the user confirms they can open the internal resources they need, not just when the VPN shows "connected."
- [VPN Won't Reconnect](case-studies/vpn-reconnect-dns-flush.md) — Restored a remote employee's VPN by flushing a stale DNS cache in the simulator.

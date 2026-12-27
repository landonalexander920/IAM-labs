# Entra ID Lab: SpyTech Part 2, Identity Lifecycle

In [Part 1](../entra-spytech-part1-foundation/) I built SpyTech in Entra ID. Part 2 is what happens after people get hired. Someone changes jobs, someone leaves, and I fix the gap I found in Part 1.

---

## Mover: Maya moves from Finance to HR

I changed her department and job title, added her to `sg-hr`, then took her out of `sg-finance`.

**Why:** you add the new access first, then take away the old. If you skip taking away the old, people just keep piling up access every time they move. That's privilege creep.

![Maya now in sg-hr](screenshots/01-mover-maya-in-sg-hr.png)

---

## Leaver: Leo gets let go

I disabled his account, revoked his sessions, and took him out of `sg-sales`.

![Leo disabled with 0 groups and 0 roles](screenshots/02-leaver-leo-disabled-no-groups.png)

**Why I did all three:**
- **Disable, don't delete,** so the audit trail is still there.
- **Revoke sessions,** because disabling only stops him from logging in again. Any session he already had would keep working until it runs out.
- **Remove his groups,** because if he somehow gets back in, like someone turning his account back on by mistake, he'd have all his old access again. With no groups, he can't do anything.

---

## Fixing the Part 1 gap: guest invites

In Part 1, Chris (Help Desk) could still invite outside guests because of a default setting. I changed it so it tightens the scope. Instead of anyone in SpyTech being able to invite guests, now it's only admins, for hardening.

![Guest invites limited to admin roles](screenshots/03-guest-invites-admin-roles-only.png)

Then I logged in as Chris and tried to invite a test guest. It failed: **"Insufficient privileges."**

![Chris's guest invite denied](screenshots/04-chris-guest-invite-denied.png)

The Invite button never went grey. It let him fill out the whole thing and then blocked him when he hit invite. So the real check happens behind the scenes, and that's why I test it instead of just trusting the screen.

---

## Summary

- **Mover:** I moved Maya from Finance to HR, removed her from the Finance group, and updated her job title and department.
- **Leaver:** I disabled Leo, revoked his sessions, and removed him from his groups.
- **Guest invites:** anyone in SpyTech could invite guests by default, so I changed it to only admins. Then I tested it as Chris and it blocked him.

**Up next, Part 3:** using a security group to control who gets access to an app.

---

*Tenant domains, tenant IDs, and account details are blacked out.*

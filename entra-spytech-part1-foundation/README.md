# Entra ID Lab: SpyTech Part 1, Identity Foundation

In my Okta lab I built a fake company called SpyTech. For this lab I rebuilt SpyTech in **Microsoft Entra ID** so I could compare the two identity platforms myself. Part 1 lays the foundation: departments, employees, and admin access set up with least privilege, then tested to show it holds up.

**Tools:** Microsoft Entra ID (Free tier), Entra admin center, CSV bulk operations

---

## The scenario

SpyTech has 4 departments and 6 employees. Two of them are IT staff who need some admin power, but not the keys to everything.

| Employee | Job title | Department | Group | Admin role |
|---|---|---|---|---|
| Maya Brooks | Accountant | Finance | sg-finance | None |
| Jordan Reed | Finance Manager | Finance | sg-finance | None |
| Tasha Grant | HR Specialist | HR | sg-hr | None |
| Chris Vale | Help Desk Technician | IT | sg-it | Helpdesk Administrator |
| Devon Price | IT Admin | IT | sg-it | User Administrator |
| Leo Carter | Sales Rep | Sales | sg-sales | None |

---

## Step 1: Groups before people

I made the security groups first: `sg-finance`, `sg-hr`, `sg-it`, `sg-sales`.

**Why:** I think of a security group like a special club. You give the club access to something, and everyone in the club gets it. In IAM you give access to groups, never straight to a person. When someone changes jobs, you move them to a new group and their access goes with them.

**Why "Assigned" membership:** with Assigned, I add people to the group myself, so nobody ends up in a club by accident. The other option, Dynamic, adds people automatically based on things like their department. That's on my list for later.

The `sg-` prefix is a naming habit so security groups are easy to spot in a big tenant.

![Security groups](screenshots/01-security-groups.png)

---

## Step 2: One employee by hand, then the rest in bulk

I created Maya by hand first so I'd understand every field. The **user principal name** is just the username she signs in with. On the **Properties** tab I filled in her job title, department, and usage location (country).

**Why fill these in:** those details are what make automation possible later. A dynamic group can add anyone whose department is Finance on its own, so new hires get the right access on day one without anyone clicking anything.

![Creating Maya by hand](screenshots/02-create-user-maya.png)

Once I knew what each field did, I decided to onboard the other 5 at once with Entra's bulk template. This is closer to how onboarding works at a real company, where nobody creates 20 new hires one at a time.

**Path:** All users → Bulk operations → Bulk create → download the template → fill it out in Excel → save as CSV → upload

Bulk create doesn't assign groups, so afterward I added each new hire to their department group myself.

![Bulk create CSV (passwords and tenant domain redacted)](screenshots/04-bulk-create-csv.png)

### Troubleshooting the upload

The bulk upload failed twice before it worked, and that's where I learned the most.

**Failure 1: usage location.** All 5 rows failed with `Invalid value specified for property 'usageLocation'`. When every row fails the same way, it's one column, not five separate problems. Entra wants the 2-letter country code (`US`), not `United States`.

![Bulk create failed on usageLocation](screenshots/03-bulk-create-failed-usagelocation.png)

**Failure 2: password complexity.** My first temporary password was all lowercase plus a number. Entra needs 3 of these 4: uppercase, lowercase, number, symbol. I made it stronger and the upload went through.

**What I'd do differently in production:** I used one shared temporary password because this is a lab. At a real company, every new hire gets a unique temporary password and has to change it the first time they sign in. A sanitized copy of my CSV is in [`BulkUsers_sanitized.csv`](BulkUsers_sanitized.csv).

---

## Step 3: Least privilege admin roles

Only the IT staff got admin roles, and each one got only what the job needs.

- **Chris (Help Desk) → Helpdesk Administrator.** He can reset passwords for regular employees. That's the whole job.
- **Devon (IT Admin) → User Administrator.** He can manage users and groups, but he is not a Global Administrator.
- **Global Administrator stays with me, the tenant owner, and nobody else.**

**Why not just make Devon Global Admin?** If his account ever gets compromised, the attacker only gets what his role allows instead of the whole tenant. Keeping roles small keeps the damage small.

![Chris assigned Helpdesk Administrator](screenshots/05-chris-helpdesk-admin.png)
![Devon assigned User Administrator](screenshots/06-devon-user-admin.png)

---

## Step 4: Proving it works

Assigning a role is easy. The real skill is proving the role is actually limited. I opened a private browser window, signed in as **Chris**, and tried things inside his role and outside it.

| Test (signed in as Chris) | Expected | Result |
|---|---|---|
| Reset Leo's password (regular employee) | Allowed | ✅ Password reset |
| Reset Devon's password (an admin) | Denied | ❌ "Incorrect level of administrative privilege" |
| Create a new user | Denied | ❌ "Create new user" greyed out |

![Chris resets Leo's password: allowed](screenshots/07-test-chris-resets-leo-allowed.png)
![Chris tries to reset Devon's password: denied](screenshots/08-test-chris-resets-devon-denied.png)
![Chris can't create users](screenshots/09-test-chris-create-user-greyed-out.png)

Same person, same button, different results. That's least privilege working the way it should.

### Something I noticed

While I was signed in as Chris, **Create new user** was greyed out, but **Invite external user** was still clickable. Entra's default settings let regular members invite guests into the tenant. A guest invite is a way for an outsider to get in, so I locked that setting down in [Part 2](../entra-spytech-part2-lifecycle/).

---

## What I took away

- Groups first, people second. Access should follow the job, not the person.
- Build one by hand to learn it, then automate it. Bulk create is the step toward PowerShell and HR-driven provisioning.
- Error messages are the answer key. Both upload failures told me exactly what to fix.
- Always test the "no." A role isn't least privilege until you've watched it get denied.

## Part 2: Lifecycle (done)

[SpyTech Part 2: Identity Lifecycle](../entra-spytech-part2-lifecycle/). I moved an employee between departments, offboarded someone by disabling the account, revoking sessions, and removing access, and locked down guest invites.

---

*Tenant domains, passwords, and personal account details are redacted from all screenshots.*

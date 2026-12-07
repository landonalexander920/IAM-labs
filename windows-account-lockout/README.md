# Windows 11 Account Lockout

In my SpyTech Okta lab I set a cloud lockout rule. Here I wanted to see the same control on a single Windows machine: set the policy, lock an account on purpose, and then unlock it the way a help desk or IAM admin would.

**Environment:** Windows 11 Pro VM (VMware Fusion), local admin account, built-in tools only. I took a snapshot first so I could roll back.

---

## What I set up

**secpol.msc > Account Policies > Account Lockout Policy**

- Account locks after **3 failed logon attempts**
- Lockout lasts **30 minutes**, then unlocks on its own
- The failed attempt count resets after **10 minutes**
- Lockout also applies to the built-in Administrator account

**Why I did it:** Lockout stops someone from guessing passwords forever. I picked 3 so I could see it trigger quickly in the lab. In a real company the number comes from the security team's standard, usually somewhere around 5 to 10. A lower number stops guessing faster, but it also locks real users out more often and lets an attacker lock people out on purpose.

![Lockout policy in secpol.msc](01_lockout_policy.png)

I confirmed the policy took effect from the command line:

```
net accounts
```

- `net accounts` = show the password and lockout policy for local accounts

![net accounts output](02_net_accounts.png)

---

## Proving it works

### Locking the account

I used `runas` to try logging in as a test user with the wrong password:

```
runas /user:testuser1 cmd
```

- `runas` = run a program as a different user
- `/user:testuser1` = the account to log in as
- `cmd` = the program to open if the login works

The first 3 attempts returned error **1326** (wrong username or password). The 3rd failure is what locked the account, so the 4th attempt returned error **1909** (account is locked out). Windows blocked it before even checking the password.

![runas lockout](03_runas_locked_out.png)

### Unlocking as admin

In **lusrmgr.msc > Users > testuser1**, the account showed as locked out:

![testuser1 locked](04_testuser1_locked.png)

I unchecked **Account is locked out** and clicked OK:

![testuser1 unlocked](05_testuser1_unlocked.png)

Then I ran `runas` again with the correct password, and a command prompt opened as testuser1:

![runas success](06_runas_success.png)

---

## What I learned

- **The policy covers the whole machine.** It applies to every local account, including new ones and my own admin account. Being an admin doesn't exempt you.
- **Windows and Okta handle unlocking differently.** In Okta I left auto-unlock off, so an admin has to look into every lockout. This Windows policy unlocks after 30 minutes. Auto-unlock means fewer help desk tickets, but repeated guessing can slip by without anyone noticing.
- **Every lockout leaves a record.** Windows logs it as event **4740**. I'll go find these lockouts in Event Viewer in a later lab.

## What I'd tighten for a real company

- **Password rules.** `net accounts` shows a minimum length of 0 and no password history. Those are the Windows defaults and they're weak. I'll set a real password policy in my Group Policy lab.
- **Central management.** In a company this policy would be pushed to every machine through Group Policy in Active Directory, not set one machine at a time.

## Skills used

Windows Local Security Policy, account lockout policy, `net accounts`, `runas`, Local Users and Groups, unlocking accounts, and explaining a security tradeoff in plain language.

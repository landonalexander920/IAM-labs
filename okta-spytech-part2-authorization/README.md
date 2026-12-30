# SpyTech IAM Lab Part 2: Authorization in Okta

In [Part 1](../okta-spytech-part1-authentication/) I set up how SpyTech's people sign in. Part 2 is about what they're allowed to get into. I gave Salesforce to only the people who need it, using a group, and put an MFA policy on the app.

---

## Giving Salesforce access with a group

I first assigned Tyler and Kevin straight to the Salesforce app by name. Then I realized I should've used a group, so I made a Salesforce group. Okta showed both of them as **Group**, so I thought I was done.

![Tyler and Kevin showing Group](screenshots/02-users-access-comes-from-group.png)

**Why a group:** you manage access in one place. If someone leaves, you just take them out of the group and the app goes with them. For a leaver, I'd also end their session in the app, since removing the group doesn't kick out someone who's already logged in.

---

## The mistake I caught

To test it, I removed the IT and HR groups from the app. Tyler and Kevin lost Salesforce.

That's when I realized the app was also assigned to **all of IT and HR**, and Tyler and Kevin weren't even in the Salesforce group yet. Their access was coming from their department groups the whole time.

![Salesforce assigned to IT, HR, and Salesforce](screenshots/01-before-app-assigned-to-it-hr-and-salesforce.png)

So anyone new in IT or HR would've gotten Salesforce automatically, even if they didn't need it. That's giving access to way too many people.

**The fix:** I added Tyler and Kevin to the Salesforce group, so now that group is the only thing giving access to the app.

![Only the Salesforce group assigned now](screenshots/07-after-only-salesforce-group.png)

---

## MFA on the app

I put an app sign-in policy on Salesforce. Anyone opening it needs **2 factors**, and one of them has to be phishing-resistant, like Okta Verify FastPass or a passkey.

![MFA policy rule](screenshots/03-mfa-policy-2-factors-phishing-resistant.png)
![Policy attached to Salesforce](screenshots/04-mfa-policy-attached-to-salesforce.png)

---

## Testing it with Maria

Maria wasn't in the Salesforce group, so when I signed in as her, she didn't have the app.

![Maria with no apps](screenshots/05-maria-not-in-group-no-app.png)

Then I added her to the Salesforce group, refreshed, and the app showed up.

![Maria sees Salesforce after being added](screenshots/06-maria-added-to-group-sees-app.png)

Salesforce isn't a real connected account in my lab, so I didn't test signing all the way into it. The point was to prove the access and the policy are set up right on the Okta side.

---

## Summary

- **Group access:** I moved Tyler and Kevin from being assigned by name to getting Salesforce through a Salesforce group.
- **The mistake:** the app was also assigned to all of IT and HR. I found it by testing, then fixed it so only the Salesforce group gives access.
- **MFA:** Salesforce requires 2 factors, one of them phishing-resistant.
- **Test:** Maria couldn't see Salesforce until I added her to the group.

---

*Org URLs, account names, and emails are blacked out.*

# Jira Access Restoration After Acquisitions

**Gets employees back into Jira after an acquisition changes their email domain, with a short-term fix that restores access first and a long-term fix that stops the problem from coming back.**

After acquisitions, employees moved to new email domains. About 2,500 of them could no longer log in to Jira, on an instance with roughly 23,000 users. An outdated account in the old domain stopped Jira from recognizing the active account in the new domain, so login failed. Earlier efforts ran for about six months without a fix.

The root cause was traced with API queries, and candidate fixes were tested before anything in Jira was changed.

> This is a portfolio case study by Edge With AIS. All counts are estimates.

## What it does

| Need | What the solution does |
| --- | --- |
| **Find the cause** | Uses API queries to see why new accounts were not being added. |
| **Test before changing** | Tests candidate solutions in Softerra LDAP Browser before touching Jira. |
| **Restore access quickly** | A short-term fix checks the other domains when Jira rejects a user, marks the outdated user inactive, and uses the active account. |
| **Fix the cause** | A long-term fix combines the LDAP servers for all domains and queries them together, returning only active users. |

## Why it can be trusted

- **Directory accounts were left alone.** The short-term fix changed only Jira, since only certain admins or an automated process can change directory accounts.
- **Tested outside Jira first.** Candidate changes were tested in LDAP before they reached the live system.
- **Two-step recovery.** Access was restored first, and the lasting fix followed separately.

## Engineering overview

The work spans identity, directory services, API diagnosis and coordination across teams.

### Stack

| Area | Technology |
| --- | --- |
| Application | Jira |
| Directory | LDAP, with multiple domain servers |
| Testing | Softerra LDAP Browser |
| Diagnosis | API queries |

### Engineering challenges solved

- **Accounts in two domains.** Jira could not tell that one person had an outdated account in the old domain and an active one in the new domain.
- **Many teams.** The long-term fix involved 11 teams.
- **Restore versus fix.** The short-term fix bought time, and the long-term fix removed the cause.

## Results

- Access was restored within two weeks through the short-term fix.
- The long-term fix followed about three weeks later, for about five weeks in total.
- Affected people: about 2,500. Users on the instance: about 23,000. Teams involved: 11.

## Limitations

- The page does not list any limitations beyond the fact that the counts are estimates.

## Lessons

- Plan for identity early in an acquisition, since an email domain change is also an account change.
- Check what the system does through its API, not only what the admin screens show.
- Separate the fix that restores work from the fix that lasts, and do both.

---

The source code and client details are private. For a demo or a walkthrough, please get in touch.

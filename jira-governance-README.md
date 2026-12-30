# Jira Data Protection and Access Governance

**Keeps regulated data out of Jira and removes unneeded users on a repeatable schedule, developed with information security.**

Work trackers like Jira can collect regulated data that does not belong there, such as health, personal and payment card data (PHI, PII and PCI). They can also accumulate user accounts nobody needs. That is a security risk and adds license costs.

The case study describes two practices: finding and removing regulated data, and reviewing access every six months.

> This is a portfolio case study by Edge With AIS. The results are self-reported estimates.

## What it does

| Need | What the practice does |
| --- | --- |
| **Find regulated data** | Searches for regulated data patterns using SQL and JQL. |
| **Remove it completely** | Removes the data from current fields and from change history, then checks downstream systems that received it. |
| **Limit who knows** | Keeps findings within a small need-to-know group. |
| **Review access** | Managers confirm who on their team still needs Jira, and access is removed for anyone who no longer does. |
| **Remove leavers automatically** | Active Directory group membership drives account and license removal when someone leaves. |

## Why it can be trusted

- **Developed with information security.** The practices were built with the security team, not only with Jira administrators.
- **Managers decide.** Access is removed on managers' direction after they confirm who still needs it.
- **Repeats on a schedule.** Reviews run every six months, so the practice does not depend on one cleanup.
- **Downstream systems are checked.** Regulated data is traced to other systems that received it from Jira.

## Engineering overview

The work spans data security, access control, identity automation and Jira administration.

### Stack

| Area | Technology |
| --- | --- |
| Application | Jira, Jira plugins |
| Search | SQL, JQL |
| Identity | Active Directory |

### Engineering challenges solved

- **Data in change history.** Removing data from current fields is not enough, so the practice also removes it from history.
- **Finding data in the wrong place.** Regulated data is searched for in the tracker itself, not assumed to be absent.
- **License cost.** Removing unneeded users lowers Jira and plugin license costs.

## Results

Results are estimates, as stated on the page.

- 100 to 150 active users removed at each review, on managers' direction.
- 200 to 300 users removed per year.
- Reviews every six months.
- Lower license costs for Jira and its plugins. No figures are given.

## Limitations

- The counts are estimates and no exact figures are given.
- The page does not describe the organization, its size, or the specific regulations or plugins involved.
- The results are self-reported, and the supporting testimonials come from colleagues on LinkedIn.

---

The source code and client details are private. For a demo or a walkthrough, please get in touch.

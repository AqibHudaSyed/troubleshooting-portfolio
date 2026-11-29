# Priority and Severity

How I decide how urgent a problem is.

## Priority (IT tickets)

You don't start from P1 or P2. You answer **two questions** and the priority comes out.

### Question 1: How many are affected?

| Answer | Size |
|---|---|
| All customers, the whole website, or production | **Big** |
| One team, or one feature | **Medium** |
| One person | **Small** |

### Question 2: Can they still work?

| Answer | Work |
|---|---|
| No, work has stopped | **Stopped** |
| Yes, it is only slow or there is a workaround | **Can work** |

### Put the two answers together

| Size | Work | Priority | Example |
|---|---|---|---|
| Big | Stopped | **P1** | Website down for all customers |
| Big | Can work | **P2** | Website is slow for all customers, but orders still go through |
| Medium | Stopped | **P2** | The payment page is down, the rest of the site works |
| Medium | Can work | **P3** | One team's report tool is slow, they can still do their work |
| Small | Stopped | **P3** | One developer cannot log in to a server, everyone else can |
| Small | Can work | **P4** | One user says the laptop feels a bit slow |

P2 and P3 each have two rows. That is fine: you never go backwards from "P2". You always go forward: answer the two questions, find the row, read the priority.

If you are not sure, pick the higher priority. Lowering it later is easy.

### What each level means

| Priority | Example | Response |
|---|---|---|
| **P1 Critical** | Website fully down, production database down, server hacked | Right away. Drop other work and update the manager |
| **P2 High** | A big feature is down (payments, API), many users affected | Within a few hours |
| **P3 Medium** | One team or one user is blocked, but others are fine or there is a workaround | Same day or next day |
| **P4 Low** | Small issue, "a bit slow sometimes", cosmetic problem | When there is time |

### Example

| Ticket | Size | Work | Priority |
|---|---|---|---|
| Company website returns 500 for all customers | Big (all customers) | Stopped (nobody can order) | **P1** |
| One developer cannot SSH into a test server, others are fine | Small (one person) | Stopped (he can't work on it) | **P3** |
| One user says the laptop feels a bit slow | Small (one person) | Can work | **P4** |

I always work on the highest priority first and tell the others when I will get to them.

## Severity (security incidents)

Severity is about how much damage happened.

| Severity | When |
|---|---|
| Low | Attempts happened, all failed, no real user was hit |
| Medium | Many failed attempts on real users, no success |
| High | Successful login, but limited access |
| **Critical** | Successful login + root or admin access + data or password theft, or a backdoor |

**Priority vs severity:** priority = how fast I must act. Severity = how bad the damage is. For security incidents I give both.

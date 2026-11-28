# Priority and Severity

How I decide how urgent a problem is.

## Priority (IT tickets)

Priority comes from two things:

| | Question |
|---|---|
| **Impact** | How many people or how much of the business is affected? |
| **Urgency** | How fast must it be fixed? Has work stopped, or is there a workaround? |

### Matrix

| | **Urgency high** (work has stopped) | **Urgency medium** | **Urgency low** (work can go on) |
|---|---|---|---|
| **Impact high** (all users, whole website, production) | P1 | P2 | P3 |
| **Impact medium** (one team, one feature) | P2 | P3 | P4 |
| **Impact low** (one user) | P3 | P4 | P4 |

### What each level means

| Priority | Example | Response |
|---|---|---|
| **P1 Critical** | Website fully down, production database down, server hacked | Right away. Drop other work and update the manager |
| **P2 High** | A big feature is down (payments, API), many users affected | Within a few hours |
| **P3 Medium** | One team or one user is blocked, but others are fine or there is a workaround | Same day or next day |
| **P4 Low** | Small issue, "a bit slow sometimes", cosmetic problem | When there is time |

### Example

| Ticket | Impact | Urgency | Priority |
|---|---|---|---|
| Company website returns 500 for all customers | High (all customers, lost business) | High | **P1** |
| One developer cannot SSH into a test server, others are fine | Low (one user, test server) | Medium | **P3** |
| One user says the laptop feels a bit slow | Low | Low (can still work) | **P4** |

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

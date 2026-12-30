# IT Support & IAM Labs – Okta + Jira Service Management

Hands-on labs I built to practise IT support and Identity and Access Management (IAM) tasks.
I am a 2nd-year Computer Engineering student at Vistula University, Warsaw.

**Tools:** Okta Workforce Identity (Integrator Free Plan) · Jira Service Management (Free plan) · Okta Verify

---

## Lab 1 – Okta: users, groups, RBAC, SSO and MFA

**Goal:** set up a small company in Okta and control who can open which app, using groups (role-based access control).

### What I did
- Created an Okta org and worked as the admin.
- Onboarded 3 test users: Alice (Finance), Bob (HR), Charlie (IT).
- Set temporary passwords, so users must choose their own password at first login.
- Created role-based groups: **Finance-Team**, **HR team**, **IT ADMIN**.
- Added a **Finance Portal** app and assigned it to **Finance-Team only** (not to single users).
- Logged in as each user to test access (SSO from the Okta dashboard).
- Set up **MFA** with Okta Verify.

### Result
| User | Group | Sees Finance Portal? |
|---|---|---|
| Alice | Finance-Team | Yes |
| Bob | HR team | No |

This shows **RBAC** and **least privilege**: access comes from the user's role (group), and people only get the apps they need.

### Screenshots
**Users and their status** (Active, Password expired, Pending user action – the user lifecycle)
![Users](screenshots/1-users.png)

**Role-based groups** (Finance-Team has 1 app)
![Groups](screenshots/2-groups.png)

**Finance Portal assigned to Finance-Team**
![App assigned to group](screenshots/3-app-assigned.png)

**Alice has the app through her group (Type: Group)**
![Alice via group](screenshots/3b-alice-via-group.png)

**Alice's dashboard – she can open Finance Portal (SSO)**
![Alice dashboard](screenshots/4-alice-dashboard-sso.png)

**Bob's dashboard – no apps (no access)**
![Bob no app](screenshots/5-bob-no-app.png)

---

## Lab 2 – Jira Service Management + Okta: helpdesk tickets

**Goal:** work like a first-line IT / IAM support agent. Requests come in as tickets in Jira, and I fix identity requests in Okta.

### Setup
- Created an IT service desk in Jira Service Management.
- Raised requests through the employee portal, then handled them as the IT agent.
- Added the resolution value "Done" in Jira admin settings, because the free project had none.

### Tickets
| Ticket | Request | Type | What I did |
|---|---|---|---|
| IT-1 | "Locked out of my account" (Alice) | Password reset | Reset the password in Okta with a temporary password. User must set a new one at login. |
| IT-2 | "New employee David starts Monday" | Joiner / onboarding | Created David in Okta and added him to Finance-Team. He got Finance Portal automatically through the group. |
| IT-3 | "Outlook not receiving new emails" (Bob) | Troubleshooting | Checked internet and webmail, found Outlook in "Work Offline" mode, explained the fix. |

### How I handled each ticket
1. **Assign** the ticket to myself.
2. Set **priority** by impact and urgency (for example IT-1 = High: the user cannot work; IT-3 = Medium: one user, can still send emails).
3. Move the status to **In progress**.
4. Do the work (in Okta, or troubleshoot).
5. Write a **reply to the customer** and a separate **internal note** for IT.
6. **Resolve** the ticket.

**Security note:** I never wrote passwords in tickets. Tickets can be read by many people, so a temporary password is shared through a separate channel after checking the user's identity.

### Screenshots
**IT-1: temporary password created in Okta** (password blurred for security)
![Okta reset](screenshots/jira-2-okta-reset.png)

**IT-1 resolved, with customer reply and internal note**
![IT-1 resolved](screenshots/jira-3-it1-resolved.png)

**IT-2: David got Finance Portal through Finance-Team**
![David app](screenshots/jira-4-david-app.png)

**IT-2 resolved**
![IT-2 resolved](screenshots/jira-5-it2-resolved.png)

**IT-3 completed – the "All open" queue is now 0 (all 3 tickets closed)**
![IT-3 resolved](screenshots/jira-6-it3-resolved.png)

---

## What I learned
- The difference between **authentication** (who you are) and **authorization** (what you can access).
- Why access should be given to **groups (roles)** and not to single users.
- The **user lifecycle**: a new user is pending, then active; a password reset makes the password expire until the user sets a new one.
- How a **ticket lifecycle** works: open → in progress → waiting for customer → resolved.
- How IAM work connects with the helpdesk: the request comes in Jira, and the change is made in the identity system.

## Next steps
- Active Directory lab (Windows Server): users, groups, OUs, password policy
- Microsoft Entra ID basics
- PowerShell basics (create users from a CSV file)
- Microsoft SC-900 certification

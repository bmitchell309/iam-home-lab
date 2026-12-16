# Project 7: Multi-Factor Authentication in Microsoft Entra ID

**Date:** October 21, 2026

## Objective
Get a test user signing in with multi-factor authentication (MFA) in my Entra ID tenant, then prove it is working from the admin side using the user's registered methods, the sign-in logs, and the audit log.

## Environment
The same free Microsoft Entra ID tenant from Project 6, managed in the Entra admin center. Test user: Sarah Tech (Help Desk Technician, IT). MFA method: Microsoft Authenticator push notifications on my phone.

## Starting point
I checked the tenant's security defaults first. They were already enabled, which means Microsoft requires users to register for MFA. I left them on. Conditional Access would allow finer rules, but it needs a paid Premium license, so security defaults are the right control for this tenant.

## What I did
1. As the admin, reset Sarah's password so I had a known password to sign in with, the same way a help desk would hand a new hire a temporary password.
2. Signed in as Sarah. Entra prompted her to set up MFA.
3. Registered Microsoft Authenticator on my phone and approved a test push notification.

## Problem and fix
The registration kept failing in a private browser window, with BadRequest errors and timeouts. I switched to a normal window in a different browser and it worked on the first try. Private windows block some of the cookies the sign-in flow depends on, so they are not a good place to do MFA setup.

## Verification
I checked the result from three places, not just one:

| Where | What it showed |
|---|---|
| Sarah's Authentication methods page (admin view) | Microsoft Authenticator registered |
| Sign-in logs | Password checked, MFA requirement satisfied by a claim in the token |
| Audit logs | "User registered security info" for Sarah |

"Satisfied by claim in the token" means Sarah had already completed MFA in that session, so her token carried the proof and she was not prompted again.

## IAM principles
- A password is something you know and can be stolen. MFA adds something you have, so a stolen password alone is not enough to get in.
- The user registers their own MFA method. The admin's job is to make sure MFA is required and to confirm it actually got done.
- Do not take a setting's word for it. The logs are the evidence that a control is working, and they are what an auditor would ask to see.
- Checking more than one source (methods page, sign-in logs, audit log) gives a stronger proof than any one of them alone.

## Notes on scope
This lab used security defaults, which apply MFA to everyone. Conditional Access policies (for example, requiring MFA only from outside a trusted location) need an Entra ID P1 license and are a possible later step on a trial.

# Microsoft Entra Smart Lockout Lab

In this short lab, I adjusted password protection settings in Microsoft Entra ID.
I set the smart lockout duration to 120 seconds and looked at how lockout helps
slow down password-guessing attacks without locking out real users for too long.

> **Environment:** A temporary training lab. No production systems or real user
> data were involved.

## Table of Contents
- [Skills Demonstrated](#skills-demonstrated)
- [Tools Used](#tools-used)
- [Exercises](#exercises)
- [Key Takeaways](#key-takeaways)
- [What I'd Do Differently in Production](#what-id-do-differently-in-production)
- [My Reflection](#my-reflection)
- [Glossary](docs/glossary.md)

## Skills Demonstrated
- Navigating authentication settings in Microsoft Entra ID
- Configuring smart lockout duration
- Weighing security against user productivity
- Telling cloud lockout settings apart from on-premises password protection

## Tools Used
- Microsoft Entra admin center
- Microsoft Entra ID (custom smart lockout settings need P1 or higher)

## Exercises
| # | Exercise | Write-up |
|---|----------|----------|
| 1 | Configure smart lockout values | [Read](docs/01-configure-smart-lockout.md) |

## Key Takeaways
- Smart lockout is on by default. Customizing it is what requires P1.
- The public cloud defaults are 10 failed attempts and a 60-second lockout.
- A longer lockout slows attackers but can also frustrate real users.
- Lockout is one layer of defense. It does not replace MFA.
- The "Mode" setting on the same page applies to on-premises banned password
  protection, not to cloud smart lockout.

## What I'd Do Differently in Production
- Use a least-privilege role, such as Authentication Policy Administrator,
  instead of Global Administrator.
- Start on-premises password protection in **Audit** mode, review the results,
  and then move to **Enforced**.
- Choose lockout values based on risk, help desk data, and company policy.
- In a hybrid setup using pass-through authentication, coordinate these values
  with the on-premises Active Directory lockout policy.
- Require MFA and enable self-service password reset.
- Monitor sign-in logs for password spray and repeated lockouts.
- Test with a dedicated test account, and document the change and rollback plan.

## My Reflection
_[ADD: 2-3 sentences. What surprised you? What do you want to learn next?]_

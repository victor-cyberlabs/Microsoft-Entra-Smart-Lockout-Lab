# Exercise 1: Configure Smart Lockout Values

## Goal
Adjust how long an account stays locked after too many failed sign-ins.

## Steps
1. I signed in to the Microsoft Entra admin center with the lab admin account
   and completed MFA if prompted.
2. I went to **Entra ID > Authentication methods > Password protection**.
3. I set **Lockout duration in seconds** to **120**.
4. I set **Mode** to **Enforced**, as the lab instructed.
5. I saved the changes.

![Password protection settings](../images/01-password-protection-settings.png)

_[ADD: Screenshot of your settings. Hide tenant names, domains, and usernames.]_

## Optional Test
To test the setting, I could use a test user in a private browser window and
enter wrong passwords until the account locks. Each guess should be different,
because repeating the same wrong password may not raise the lockout count.

_[ADD: If you ran this test, rewrite this section to say what you did. If not,
keep it as a planned test.]_

## What I Observed
_[ADD: Did the settings save? What were the values before you changed them?
If you tested it, how many attempts did it take and what message appeared?]_

## Lesson Learned
Lockout settings are a tradeoff. I want to make password guessing slow and
difficult without creating extra problems for people who just mistyped.

_[ADD: Your own takeaway in one or two sentences.]_

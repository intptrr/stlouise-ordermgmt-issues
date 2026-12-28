[Русский](README.md) · **English** · [中文](README.zh.md)

# ST.LOUISE order portal: bugs and feature requests

This repository collects bug reports and feature requests for the ST.LOUISE lab's order portal. It holds no code; the code lives in a separate private repository.

To report something, [open a new issue](https://github.com/intptrr/stlouise-ordermgmt-issues/issues/new/choose) and pick a form in your language:

- **Bug report**: something in the portal doesn't work as it should.
- **Feature request**: something new, or a change to how the portal works.

You need a (free) GitHub account to open an issue.

> [!IMPORTANT]
> This repository is public: everyone on the internet can read its issues and comments.

## Before you open an issue

- **Search first.** Look through [open and closed issues](https://github.com/intptrr/stlouise-ordermgmt-issues/issues?q=is%3Aissue). If your problem is already there, don't open a new issue: add your details in a comment, or a 👍 reaction if you have nothing to add.
- **One problem per issue.** Two bugs on the same page are still two issues, because they may be fixed at different times.
- **Write a specific title**: what is wrong and where. "Order page: Send to 1C shows an error for order 1042" is easy to find later; "Bug in orders" isn't.
- **Keep secrets and personal details out.** Never post passwords, login certificate files (`.cert`) or session cookies, not even part of them. Refer to orders by number and to companies by name. Don't post personal details of patients or clients, and crop or blur them in screenshots. Exports (1C, workshop sheets) contain customer data, so attach one only when the problem is in the export itself.
- **Security problems** don't belong in issues; see [Security](#security).

## Reporting a bug

A good bug report lets someone else see the problem without having to ask you questions. Include:

1. **Steps to reproduce**, starting from the sign-in page or the menu: which account type (manager or client), which page, what you clicked or typed.
2. **What you expected** and **what happened instead**, with the exact text of any error message.
3. **Where and when**: the order number or company, the date and approximate time (Moscow time), the interface language and your browser.
4. **Screenshots or a short screen recording**, especially for layout and printing problems.
5. **How much it affects your work**: does it stop work, is there a workaround, or is it cosmetic?

If the problem doesn't happen every time, report it anyway and say how often you see it.

## Requesting a feature

Start with the problem rather than the solution: describe what you're trying to do and what makes it hard today. Then add:

- who needs it (lab managers, clients or both) and how often;
- what you'd like to happen, with an example;
- how you work around it now;
- how the old portal did it, if it did.

## What happens next

1. New issues get the `needs triage` label.
2. The maintainer reviews them, confirms the bug or asks for details (`needs info`), and sets a priority.
3. Confirmed bugs and planned features get `accepted`. A declined request is closed as `wontfix` with an explanation, and a repeat is closed as `duplicate` with a link to the original.
4. An issue is closed once the fix or feature is live in the portal. If the problem comes back, comment on the issue.

When an issue has `needs info`, answer in a comment. Issues that never get the missing details may be closed.

## Labels

| Label                | Meaning                                                                                |
| -------------------- | -------------------------------------------------------------------------------------- |
| `bug`                | Something doesn't work as it should                                                    |
| `feature`            | A new feature or a change in behaviour                                                 |
| `accessibility`      | A barrier for people with disabilities, such as a control that only works with a mouse |
| `needs triage`       | Not reviewed yet                                                                       |
| `needs info`         | Waiting for details from the reporter                                                  |
| `accepted`           | Confirmed and planned                                                                  |
| `priority: critical` | Set during triage; see [Priorities](#priorities)                                       |
| `priority: high`     | Set during triage                                                                      |
| `priority: medium`   | Set during triage                                                                      |
| `priority: low`      | Set during triage                                                                      |
| `duplicate`          | Already reported in another issue                                                      |
| `wontfix`            | Won't be done; the issue explains why                                                  |

## Priorities

| Priority   | Meaning                                                    | Examples                                                                                      |
| ---------- | ---------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `critical` | Work stops for many users and there is no workaround       | Nobody can sign in; orders can't be created or accepted; wrong prices in orders or 1C exports |
| `high`     | An important function is broken; the workaround is painful | Orders can't be sent to 1C; labels print with wrong data                                      |
| `medium`   | A noticeable problem with a reasonable workaround          | A journal filter is ignored; a report needs fixing by hand                                    |
| `low`      | Minor or cosmetic                                          | Typos, translations, misaligned fields                                                        |

Critical problems are handled first. For those, also tell the maintainer directly, so nobody waits for the issue to be noticed.

## Templates

The forms ask for the same information as these templates. Use them when you report outside GitHub, for example by e-mail or in a chat.

### Bug report

```markdown
**Title:** <page>: <what is wrong>

**What happened**
<what you saw, with the exact text of any error message>

**Steps to reproduce**

1. Sign in as <manager / client>
2. Open <page, order number>
3. <what you clicked or typed>

**What I expected**
<what should have happened>

**Details**

- Page: <e.g. Orders journal, order 1042>
- Account type: <manager / client>
- When: <date and approximate time, Moscow>
- Interface language: <Русский / English / 中文>
- Browser and device: <e.g. Chrome 131, Windows 11>
- Impact: <stops work / serious, with a workaround / annoying / cosmetic>

**Screenshots**
<attach, with personal details blurred>
```

### Feature request

```markdown
**Title:** <page>: <what you want to be able to do>

**Problem**
<what you're trying to do and what makes it hard today>

**What I'd like**
<the change you have in mind, with an example>

**Who needs it**
<lab managers / clients / both>, <how often>

**How I manage today**
<your current workaround, if any>

**Anything else**
<examples, screenshots, how the old portal did it>
```

## Security

If you find a way to see or change data you shouldn't have access to, to act as another user, or any other vulnerability, don't open an issue: everyone would see it. Report it privately through the [form on the Security tab](https://github.com/intptrr/stlouise-ordermgmt-issues/security/advisories/new) or directly to the maintainer ([@intptrr](https://github.com/intptrr)), and don't share the details until it's fixed.

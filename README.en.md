[Русский](README.md) · **English** · [中文](README.zh.md)

# ST.LOUISE order portal: bugs and feature requests

This repository tracks bugs and feature requests for the ST.LOUISE lab's order portal. It holds no code; the code lives in a separate private repository.

You don't need a GitHub account: [all issues](https://github.com/intptrr/stlouise-ordermgmt-issues/issues?q=is%3Aissue) can be read without signing in.

> [!IMPORTANT]
> This repository is public: everyone on the internet can read its issues and comments.

## How to report a bug or request a feature

1. Check whether [the issue already exists](https://github.com/intptrr/stlouise-ordermgmt-issues/issues?q=is%3Aissue). If it does, include its number in your report along with your details.
2. Fill in the [online form](https://tally.so/r/M1LDG8) ([Русский](https://tally.so/r/QodMj1), [中文](https://tally.so/r/e5LDyQ)). You don't need an account, only the administrator sees your answers, and you can attach screenshots in the form.
3. The administrator files the issue and, if you left your contact details, sends you its link, where you can follow its progress. If you have more details later, fill in the form again and mention the issue number.

If you can't use the form, copy the matching [template](#templates), fill it in and send it to the portal administrator or to your contact at the lab, the way you usually reach them (e-mail, messenger).

If you have a GitHub account, you can [open the issue yourself](https://github.com/intptrr/stlouise-ordermgmt-issues/issues/new/choose) with the form in your language.

## What a good report needs

- **One problem per report.** Two bugs on the same page are still two issues, because they may be fixed at different times.
- **A specific subject**: what is wrong and where. "Order page: Send to 1C shows an error for order 1042" is easy to find later; "Bug in orders" isn't.
- **No passwords or personal details.** Never send anyone your password or your login certificate file (`.cert`); nobody needs them to look into a problem. Refer to orders by number and to companies by name. Leave out personal details of patients and clients, and crop or blur them in screenshots, because your report becomes a public issue. Exports (1C, workshop sheets) contain customer data, so attach one only when the problem is in the export itself.
- **Security problems are reported in person only**; see [Security](#security).

### Bugs

A good bug report lets someone see the problem without having to ask you questions. Include:

1. **Steps to reproduce**, starting from the sign-in page or the menu: which account type (manager or client), which page, what you clicked or typed.
2. **What you expected** and **what happened instead**, with the exact text of any error message.
3. **Where and when**: the order number or company, the date and approximate time (Moscow time), the interface language and your browser.
4. **Screenshots or a short screen recording**, especially for layout and printing problems.
5. **How much it affects your work**: does it stop work, is there a workaround, or is it cosmetic?

If the problem doesn't happen every time, report it anyway and say how often you see it.

### Feature requests

Start with the problem rather than the solution: describe what you're trying to do and what makes it hard today. Then add:

- who needs it (lab managers, clients or both) and how often;
- what you'd like to happen, with an example;
- how you work around it now;
- how the old portal did it, if it did.

## What happens next

1. New issues get the `needs triage` label.
2. The issue is reviewed: the bug is confirmed or more details are needed (the issue gets `needs info` and the administrator contacts you), and a priority is set.
3. Confirmed bugs and planned features get `accepted`. A declined request is closed as `wontfix` with an explanation, and a repeat is closed as `duplicate` with a link to the original.
4. An issue is closed once the fix or feature is live in the portal. If the problem comes back, send the administrator the issue number.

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

Critical problems are handled first. Tell the administrator about them right away, for example by phone, not only by e-mail.

## Templates

If you can't use the online form, copy a template into your e-mail or message and fill it in. The forms ask for the same information.

### Bug report template

```markdown
**Subject:** <page>: <what is wrong>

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

### Feature request template

```markdown
**Subject:** <page>: <what you want to be able to do>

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

If you find a way to see or change data you shouldn't have access to, to act as another user, or any other vulnerability, tell only the portal administrator, in person, and don't share the details with anyone else until it's fixed. Don't post it in an issue: everyone would see it. GitHub users can report it privately through the [form on the Security tab](https://github.com/intptrr/stlouise-ordermgmt-issues/security/advisories/new).

## For whoever files the issues

- Reports sent through the online forms arrive by e-mail and in the Tally dashboard. Never copy the reporter's contact details into the issue.
- Pick the form in the language of the report and copy the reporter's text into it, keeping their words where you can.
- Remove passwords and personal details, including from screenshots, and leave out the reporter's name: the issue is public.
- If the issue already exists, add the new details there instead of opening another one.
- Send the reporter the link to the issue, if they left contact details.

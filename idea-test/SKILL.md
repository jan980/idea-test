---
name: idea-test
description: Test a new idea in about 1,000 cold emails, end to end, every weekday. Finds leads from one fresh public trigger, sends one plain email per lead, reads and sorts every reply, prepares the free sample for people who say yes, runs one test at a time and reports the funnel. Stops the test when the kill rule is met. Use for "/idea-test", "run today's outreach", "send today's emails", "how is the test going".
---

# Idea test

The point is to learn whether anyone pays, in as few emails as possible. It is a test, not a campaign: one trigger, one email, one offer, and a number written down in advance that ends it.

This loop ran one real test: 708 emails, 55 replies, 16 yes, 0 paid. The owner called it there, before the 1,000 in the kill rule. The numbers and the worked sourcing example are in the repository's README and `examples/zillow-sourcing.md`.

## Fill this in before the first run

Ask the owner for anything missing. Do not guess.

| Field | Meaning | Example |
|---|---|---|
| Offer | What they would pay for, and the price | Listing videos from listing photos, $149 a listing |
| Buyer | Who decides and pays | Solo real estate agents |
| Trigger | A public event from the last 7 days that makes the offer relevant today, and that no lead tool already sells | Put a new listing on a portal |
| Trigger source | Where that event can be read | Portal search by area, newest first |
| The thing | The one detail of the trigger the buyer cares about | The street address |
| Sample | What they get free if they say yes, within a day | Two short videos of that listing |
| Mailboxes | Sending addresses, and the daily cap for each | 3 mailboxes, 25 a day each |
| CRM | Where leads, emails and stages live | Any CRM with an API or a browser tab |
| Kill rule | Emails sent, and the result below which the test stops | 1,000 emails: under 10 yes or under 2 paid |

## Rules that never bend

1. The owner approves every sample before it is sent. Everything else runs without asking.
2. One email per cold lead. No follow-up sequence unless a test (below) has earned it.
3. "Stop", "unsubscribe" or "no" means that person is never contacted again, by any mailbox.
4. Emails come only from the person's own site or their employer's profile page. No bought lists, no guessed addresses.
5. Never send from a mailbox over its daily cap. What does not fit goes out tomorrow.
6. Never type a password. If the CRM or a mailbox is signed out, stop and tell the owner.
7. Every email carries one plain opt-out line.

## The email

Plain text. No link, no image, no signature block.

```text
Subject: [the thing]

Hey [first name],

Are you doing any [what the offer replaces] for [the thing]?

I can make you [sample] by tomorrow, free. Reply "yes" and I'll send it over.

[sender first name]
[opt-out line]
```

Why it is built this way: the subject is only the thing they already care about, the body is one question and one offer, and the reply costs them one word.

## Daily run (weekdays)

### 1. Read the replies first

Read every reply since the last run and sort it. When unsure between "no" and "other", use "other".

| Reply | Stage | What to do |
|---|---|---|
| stop, unsubscribe, remove me | Stop | Mark do-not-contact. Close open tasks. |
| no, not interested, already have someone | No | Mark do-not-contact. Keep their words. |
| yes, sure, send it | Yes | Go to step 4. |
| out of office, auto-reply | Auto-reply | Nothing. |
| bounce, address not found | Bounced | Note the reason. |
| likes the sample | Liked | Note their words. |
| sample is not for them | Not for me | Mark lost. Keep their words. |
| asks the price | Asked price | Send the owner's approved pricing answer, word for word. |
| anything else | Other | Put on hold, draft an answer, ask the owner. |

Keep the person's own words on the lead every time. The words are the result of the test.

### 2. Check the trigger still holds

Before sending, check each queued lead's trigger is still true (the listing is still live, the job is still open, the page still exists). A lead whose trigger is gone goes on hold with a note.

### 3. Send

Fill each mailbox to its cap: newest trigger first, one email a minute, mailboxes taking turns. Right before each send, check the lead again: not on hold, no reply, not already emailed. Stop the loop on the first send error and report it.

### 4. Samples

For each "yes": build the sample from the lead's own material, show it to the owner, and send it only after the owner says so. Three working days of silence after a sample: one short check-in, once.

### 5. Find new leads when the pool runs low

When fewer than about two days of unsent leads remain, read the trigger source again. One lead = one person + the thing + their own email. Skip anyone already in the CRM. Set a charge cap on every run of a paid data tool.

### 6. Report

One short report a day:

```text
Emailed today / total
Replies today: yes, no, stop, other
Funnel: emailed > replied > yes > sample sent > liked > asked price > paid
Running test: arm A vs arm B, sent and replies each
Waiting on you: samples to approve, questions to answer
```

## Tests

One change at a time, about 100 leads per arm, the same kind of lead in both arms. Write down what would count as a win before starting. Drop whatever loses and say so in the report.

Worth testing: the offer wording, the price, a different sample, a different kind of buyer, a second email after three days, a preview image in the email. Not worth testing: several of those at once.

Stop rates count as much as yes rates. A change that adds two yeses and seven stops lost.

## Kill rule

When the email count in the kill rule is reached, compare the result with it.

- Met: say so, and keep going.
- Not met: stop sending. Write the owner a one-page close-out: the funnel, each test and what it showed, and the reasons people gave for saying no, in their own words, grouped.

The close-out is the product of the test. A "no" with a reason is worth more than a "yes" to something free.

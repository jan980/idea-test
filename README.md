# idea-test

Test your next idea in about 1,000 cold emails. A Claude Code skill that finds the leads, sends the email, sorts the replies, runs one test at a time and stops when your kill rule says so.

I built it to find out whether real estate agents would pay for listing videos. They would not. The kill rule was set at 1,000 emails; I called it at 708, and this is the loop that ran them.

## What you need

- Claude Code
- A CRM that Claude can reach, by API or in a browser tab (I used Close)
- One to three sending mailboxes, warmed up (I used 3, at 25 emails a day each)
- A way to read your trigger (I used Apify for Zillow, about $3 a run)
- You, for about ten minutes a day, to approve the samples or other deliverables you send after people say yes

## What it did for me

One offer, one trigger, one email, seven weeks (7 October to 24 November 2026).

| Step | Count |
|---|---|
| Emailed | 708 |
| Replied | 55 |
| Said no or stop | 26 |
| Said yes and got two sample videos within a day | 16 |
| Asked the price | 1 |
| Paid | 0 |

Three tests ran inside it, one at a time. All three lost and were dropped:

| Test | Result |
|---|---|
| A second email on day 3 | 341 sent, 2 yes, 7 stops |
| A GIF of the video in the first email | 3 replies per 100, against 6 without |
| Team leads and broker-owners instead of solo agents | 114 sent, 0 yes |

I got 11 of the 16 who said yes on the phone, and they told me the same thing: they already had something cheaper that did the job. That answer is what the test was for.

## How it works

1. **A trigger nobody else is using.** Not "just raised" or "hiring for X". Mine was: this agent put a new listing on Zillow in the last three days.
2. **One email, three lines.** The subject is the street address of their own listing. One question, one free offer, reply "yes".
3. **A daily loop.** Read and sort every reply, check each trigger still holds, send the day's emails inside each mailbox's cap, prepare samples for the people who said yes.
4. **One test at a time.** The offer wording, the price, the sample, the buyer. About 100 leads per arm. Stops count as much as yeses.
5. **A kill rule written down first.** When it is reached and the result is under the line, sending stops and you get the reasons people said no, in their own words.

The only thing I did by hand was approve each sample before it went out.

## What is in this repository

| File | What it is |
|---|---|
| [`idea-test/SKILL.md`](idea-test/SKILL.md) | The skill: the fill-in table, the fixed rules, the email, the daily run, the tests and the kill rule |
| [`examples/zillow-sourcing.md`](examples/zillow-sourcing.md) | The worked sourcing example: how the Zillow trigger was read, filtered and costed |
| [`prompt.txt`](prompt.txt) | The same loop as one short prompt, for any model or tool |

## Using it

1. Copy the `idea-test` folder into `~/.claude/skills/`.
2. Open Claude Code and say `/idea-test`. It asks for the fields in the table at the top of the skill before it does anything.
3. Give it access to your CRM and your sending mailboxes. I used Close for both, with Apify for the trigger.

## What it does not include

This is the recipe, not my wiring. My own version drives Close through a script with my account's fields and templates in it, and that part is not here. The skill tells Claude what to do and in what order; connecting it to your CRM is your first session with it.

## Licence

MIT. See [`LICENSE`](LICENSE).

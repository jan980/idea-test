# Worked example: sourcing from a Zillow trigger

This is how the leads for the ListingKit test were found. Use it as a pattern for your own trigger: a public event, read fresh, filtered hard, with a spending cap.

## The trigger

An agent put a home on Zillow in the last three days. A fresh listing is the one week an agent is thinking about how to market that address.

## The steps

1. **Search.** The Apify actor `maxcopell/zillow-scraper` on a Zillow for-sale map search, sorted by newest, limited to three days on Zillow. One search per area, drawn as a map box. About $0.0023 per listing, with a charge cap of $0.60 per search.
2. **Filter the results.** Keep ordinary homes. Drop land, new-build communities and anything listed by a builder: the videos need rooms and an agent.
3. **Details.** The Apify actor `maxcopell/zillow-detail-scraper` on the kept listings: agent name, phone, brokerage, status, photo count. About $0.0036 each. Drop anything no longer for sale, and listings with fewer than 8 photos (not enough for a video).
4. **Skip anyone already in the CRM.** Match on email, phone and name.
5. **Flag team leads and broker-owners.** They were emailed as their own tracked group: 114 sent, 0 yes.
6. **Find the email.** From the agent's own site or their brokerage profile page first. Later also from a public agent directory page that shows the address in full, tracked as its own group with a bounce limit. Never guessed, never bought.
7. **Import the same day.** Each lead carries the street address, the listing link and the listing date, so the email can name the address.
8. **Check again on the morning of the send.** A listing that went under contract gets a different email. Sold or off the market gets none.

## What it cost

About $3 for a run across six areas, which gave around 37 usable leads. Every search had a charge cap set in the tool, so a bad run could not cost more than that.

## What to copy

- The trigger is checked again right before each email. The first batch sat for a week, and 5 of the first 14 listings were already under contract by then.
- One lead holds the one detail the person cares about. Here it was the street address, and it became the subject line.
- Every filter is there because of a reply. Land listings came out after three agents said yes and none could get a sample.

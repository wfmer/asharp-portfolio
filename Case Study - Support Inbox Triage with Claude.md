# Case Study: Support Inbox Triage with Claude

## Problem Statement
Our shared support inbox kept growing, and one person (me) covered it along with phone and text. Most of it was account requests: staff asking for a login or an admin password reset. Each one meant checking whether the facility was live, looking the person up, and then either creating the account or forwarding the request to the facility's scheduler.

This led to:

* About 1.5 hours or more a day just to get through the inbox (my estimate, around December 2025, at lower volume).
* Slow, repetitive lookups across a customer tracker and the product database.
* No room to work on anything else while volume kept rising.

## Process & Analysis
I looked at what the inbox actually contained and sorted requests by what they needed:

1. Account requests, the largest group (roughly 60% of support tickets).
2. How-to questions that a video or help article could answer.
3. Customer-specific issues that need a person.

For account requests I wrote down the rules I follow by hand, including the edge cases: when to wait for the HR system sync before forwarding, what to do when the person already exists at another facility in the same network, and when a facility is not yet live.

## Solution Implementation
I turned those rules into a Claude-based triage workflow that checks the facility's go-live status, looks up the requester, then creates the login, resets the password, or drafts a forward to the facility scheduler.

Guardrails:

* **Tiered autonomy:** routine actions run automatically and are reported to me after. Risky ones, like changing someone's phone number or email, wait for my approval.
* **Drafts, not auto-sends:** forwards to customers are drafted for my approval.
* **Tickets stay in sync:** every request has a ticket in our tracker that closes when the email is handled.

I also built a monthly support report from the ticket data.

## Results & Impact

* 📈 **Time:** about 30 minutes a day to process the inbox, down from 1.5+ hours (my estimates), and the volume is higher now. The real saving is larger than the numbers suggest.
* ⚙️ **Automation:** account creation is largely automated. About 3 of 15 daily emails still need human judgment (from my notes, not a formal count).
* 📊 **Scale:** at least 250 account-request tickets handled through the workflow since October.

## Next Steps & Lessons Learned

* **Limits:** the workflow has no persistent knowledge base, so a new kind of question needs context supplied by hand.
* **Next:** moving to a dedicated support tool with an AI agent, so teammates can see and contribute context.
* **Lesson:** writing the rules down was most of the work. Once the edge cases were explicit, automating them was the easy part.

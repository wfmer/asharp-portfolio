# Case Study: Self-Service Program and Pop-Up A/B Test

## Problem Statement
We trained each facility once, live, then answered the same how-to questions across email, text, and phone. Each new admin needed 1 to 3 hours of follow-up, and scheduler turnover reset that cost. That model does not scale as the number of buildings grows.

Our previous in-app guidance tool was not good enough for what support needed and was too expensive to show to staff. As a result, most users, including staff, got no in-app help.

## Process & Analysis

1. Wrote a vision for user education: every user can learn the product on their own, at the moment they need it, and live training becomes where learning starts rather than the only place.
2. Wrote requirements for a hosted, searchable video library as the first step.
3. Pulled usage data on our first pop-ups. They ran 63 to 97 words, but most admins closed them in about 3 seconds, enough to read one line. Only 2% to 7% played the video.

## Solution Implementation

* **Library and pop-ups:** a searchable in-app video library and pop-ups that point to it, built with product and engineering.
* **Shorter copy:** a new format of an opener, one or two lines of what it does, and where to find it, under 40 words.
* **A/B test:** short text plus video versus one line plus video, with the same video, trigger, and size so text is the only difference.
* **Success measure:** the share of admins who use the feature within 7 days of seeing the pop-up. Time open and plays favor longer copy, so I did not use them as the measure.
* **Sample size:** about 260 admins per version, to detect a jump from 8% to 16%.
* **Tracking:** requested that video plays record which pop-up they came from, so I can see where people find help.
* **Committee:** started a cross-team Self-Service Committee to align on the problem and success criteria.

## Results & Impact

* 📈 **Library:** live since late October with about 40 published videos.
* 🧪 **Pop-ups:** went live December 7 for the A/B test. First read is December 14, so results are pending.
* 📊 **Baseline:** the share of staff logins added by admins themselves (instead of by us) was 32%, 61%, and 68% across three weeks, against a target of about 70%. Weeks are lumpy because of bulk loads, and this is before pop-ups.
* 💸 **Cost:** cancelled the previous in-app tool.

## Next Steps & Lessons Learned

* **Next:** a running list of features to promote with pop-ups, tied to the release schedule, and a trend chart of actions done by users vs by us.
* **Questions I want the data to answer:** do videos change behavior, where do people go for help, do they come back, and do videos reduce support contacts?
* **Lesson:** early data was informational. The work now is turning it into data that points to a decision.

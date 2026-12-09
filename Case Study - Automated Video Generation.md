# Case Study: Automated Video Generation

## Problem Statement
Our product changes quickly, so hand-recorded walkthrough videos go stale. Recording each one live meant re-doing it every time wording or buttons changed, which made a video library hard to keep current.

## Process & Analysis
I estimated the effort of the manual approach: at least 20 minutes of hands-on time per video to get one right when filming live. A library of dozens of videos, each re-recorded on every change, would not be sustainable.

I also catalogued what the library needed: title, audience, target length, tags, which support questions each video deflects, and its status.

## Solution Implementation
I built a Python script that records walkthroughs automatically in a demo facility. After about 2 hours of one-time setup, producing a video is one prompt. I start it, work on something else, and come back to a finished video uploaded to the app.

Quality guardrails:

* Recording happens in a demo environment, not on real customer data.
* I check pace (words per minute) and re-record when a video runs too fast or too long.
* I re-record after feedback, for example to blur names or remove an on-screen environment banner.

A shared catalog sheet tracks every video from idea to published.

## Results & Impact

* 🎬 **Output:** 54 videos recorded and about 40 published, out of 64 catalogued.
* ⚡ **Speed:** 11 new videos recorded in under two weeks (Nov 25 to Dec 6).
* ⏱️ **Time saved:** 54 videos at 20 minutes each is about 18 hours of live filming. Less the 2-hour setup, about 16 hours of hands-on time saved so far, and more with each re-record. These are my estimates.

## Next Steps & Lessons Learned

* **Next:** use the video views and plays now being tracked to decide which topics deserve more videos.
* **Lesson:** I was advised not to over-invest in videos until I knew people would click them. Automation let me build the library cheaply and learn from usage first.

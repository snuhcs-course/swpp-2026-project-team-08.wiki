# NurtureBites Beta Testing Plan

NurtureBites helps caregivers record a child's meals and decide what to try next.

## Beta objectives and measurements

| Beta objective | Primary measures |
| --- | --- |
| Do parents use the meal suggestions they see? | **Confirmed try rate (S1).** Of all suggestions shown, what share have at least one confirmed try? We count each suggestion once, even if a caregiver tries it more than once. |
| Does meal logging ask caregivers to enter too much information? | **Check-in completion (L1).** Saved check-ins ÷ started check-ins. **Review completion (L2).** Saved check-ins with a completed after-meal review ÷ saved check-ins. |

## Participants and distribution

- **In-class testers.** We have four in-class testers. We will send them a link to the deployed beta app.
- **External caregivers.** We made 130+ recruitment contacts and did not recruit any external testers.
- **LLM personas.** We plan to test with at least five simulated caregiver personas on December 2–4, 2026. We are still designing the profiles and test procedure.

## Telemetry and instrumentation

We will use Firebase Analytics to collect events from the beta app. Our planned events use counts, durations, predefined choices and flags for optional fields. For example, we will record whether a caregiver entered ingredients without including the ingredient names in the event.

**Suggestion use.** We count a try when the app successfully links a suggestion to an existing meal or saves a new check-in with the suggestion attached. If few displayed cards lead to a try, we will compare the share of displayed cards saved with the share of saved cards later tried. Dismissal reasons can explain why caregivers pass on a card. Feedback after a try tells us whether they found it helpful. We will track request failures and wait times separately because requests that never produce a card are absent from S1.

**Logging effort.** We will record when check-ins and reviews start and save, which steps testers reach and where they press Back or leave the app. For each step, we will divide the number of testers who press Back or leave there by the number who reach it. We will also measure the median time from start to save for check-ins and reviews separately. Together these measures show where to investigate. A tester may go back to correct a field or resume an interrupted meal later.

**Privacy and consent.** Before sharing the beta app link, we will post a notice on Slack explaining to the four in-class testers what usage data Firebase Analytics will collect and why. The notice will state that by using the beta app, testers agree to participate in the beta test.

Only team members responsible for beta analysis will have access to event data. We will set the retention period for user-level and event-level data to two months and share only aggregate results in our course report and poster.

The [telemetry specification](https://app.notion.com/p/her-she-y-personal/Telemetry-422582b3bbeb80ee998aec307491dedc) lists all 19 metrics and 13 event types.

## App-specific AI quality evaluation

We will assess each AI-generated recommendation card by whether testers return to its suggestion and use it in a meal. We will use confirmed tries linked to that card as evidence and report results separately for human testers and LLM personas.

## Feedback and bug handling

In-class testers can report bugs and share their impressions on Slack. After each simulated test, we will ask the LLM persona, “Thinking back over the last few meals, was there a meal you prepared or served differently from usual?” If it recalls one, we will ask, “What did you do differently that time?” and “What gave you the idea?” We will report these answers as simulated feedback.

We will use Firebase Analytics to see where requests fail and where testers leave a task.

We will prioritize bugs by their impact on the two beta tasks. Bugs that prevent testers from saving a meal record or using a suggestion come first. Problems that make either task harder but still allow completion come next, followed by minor wording or visual issues.

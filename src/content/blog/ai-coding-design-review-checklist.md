---
title: "How to Run a 20-Minute Design Review Before AI Writes the Code"
description: "Run a 20-minute design review before AI writes the code. Use a worked example and a checklist to pin down scope, failure behavior, tests, and rollback."
date: "2026-11-23"
author: "Joel Karr"
tags: ["software-craft", "ai", "engineering-leadership"]
slug: "ai-coding-design-review-checklist"
---

The ticket says, “Email account owners when their weekly report is ready.”

One engineer reads that as “send one email for each report.” Another reads it as “send an email every time a report finishes generating.” Both interpretations pass the happy-path test. The difference shows up when somebody reruns a report on Friday and customers get another email.

Put that ticket into a coding agent and you can get a worker, an email template, and passing tests without ever answering the question. By the time someone spots it in the pull request, the decision is already embedded in the code.

Before asking AI to implement a feature like this, spend 20 minutes deciding what you don’t want the code to decide for you. Here’s how I’d run that review.

## Minutes 0–4: Agree on what the user should see

Ask the person requesting the feature to describe one normal run and one repeat. Use actual sentences:

> When this week’s report is first ready, notify the account owner. If we regenerate the same report to fix a number, don’t send another email.

That second sentence changes the implementation. A new version of the report doesn’t count as a new notification. If someone in the room expected a second email, stop there and decide before talking about workers or queues. This is the kind of disagreement that’s easy to miss when [everyone thinks they’re aligned](https://www.joelkarr.com/blog/why-engineering-teams-think-they-are-aligned).

## Minutes 4–10: Decide what other code will depend on

Draw three boxes: report job, notification worker, email provider. Pick the decisions that would be expensive to change after the boxes are connected.

For this example, the report job tells the worker which account and reporting week are ready. The worker uses the account and week to identify the notification, rather than using a job-run ID that changes on every rerun. The worker owns the send record. The email links to the report in the application, where the account owner signs in as usual. It doesn’t attach the report.

Leave choices like the template filename and the worker’s internal class names to the person or tool doing the work. Those can change without asking another team to rewrite anything.

## Minutes 10–16: Walk through the failure you’d hate to explain

The worker sends the email request. The provider times out. Did the email go out?

You don’t know. As the [Amazon Builders’ Library explains](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/), a timeout doesn’t tell you whether the remote system already performed the action. A local send record helps with duplicate events, but it can’t tell you what happened at the provider.

For this first version, say what you’ll do: if the provider doesn’t offer a verified way to retry without sending twice, record the result as unknown and surface it to the team. Don’t let the worker automatically send again. That’s a tradeoff. Some emails may need a manual check. In this example the report is still available in the application, and the team would rather check a few uncertain sends than send duplicates.

Decide how you’ll stop it, too. Start with one internal account. If something goes wrong, disable new sends and leave the reports available. Turning it off won’t recall an email that’s already gone out.

## Minutes 16–20: Write down what the agent can build

End with a short note in the ticket. For this example:

- **Build:** Notify the account owner when the weekly report is first ready. Treat account and reporting week as one notification, including when two jobs finish at the same time.
- **Leave out:** Attachments, automatic resends after an uncertain result, and changes to report generation.
- **Test:** A first report sends once. A rerun for the same week doesn’t send. Two workers processing the same notification don’t both call the provider. A provider timeout is recorded as unknown, with no automatic resend.
- **Roll out:** Enable for one internal account first. The switch stops new sends without turning off reports.
- **Revisit if:** We confirm the provider supports safe retries, or product decides that corrected reports should trigger another notification.

Put that note in front of the agent and ask it to show where each test belongs before it makes edits. If it finds that the existing worker retries on every exception, stop and decide how to handle that path. That’s new information worth bringing back to the team, and a good reason to [write down what would change a decision](https://www.joelkarr.com/blog/how-to-make-engineering-decisions-stick).

Try this on the next ticket that writes data, sends something, or changes a contract another team uses. At the end of 20 minutes, you should be able to say what happens the second time the code runs, what happens when it fails, and how you’d turn it off. If the team still disagrees on one of those answers, give someone that question instead of giving the agent the whole feature.

I go deeper on how to practice this kind of judgment in [*Don’t Think When You Code: Training Your Engineering Instincts for AI*](https://www.joelkarr.com/#book), coming soon from Apress.

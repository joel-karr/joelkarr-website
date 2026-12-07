---
title: "How to Turn Business Rules Into Acceptance Tests Before AI Writes the Code"
description: "Turn ambiguous business rules into acceptance tests before AI writes the code. Use a worked decision table to test cutoffs, exceptions, and missing data."
date: "2026-12-07"
author: "Joel Karr"
tags: ["software-craft", "ai", "task-templates"]
slug: "business-rules-acceptance-tests"
image: "/images/blog/business-rules-acceptance-tests.svg"
imageAlt: "A return policy decision table allows a standard return at exactly 30 days but declines it one second later."
---

“Customers can return items within 30 days. Final-sale items are excluded, but damaged items go to support.”

Give that ticket to an AI coding assistant and it can turn it into working code. Give it to two engineers and ask them what happens when a final-sale item arrives damaged. One might send the customer to support. The other might deny the return. Both can point to the same sentence to explain why.

Start there. Put the case that could go either way in front of the person who owns the policy. Get the answer before you ask for the implementation.

## Write the decisions the ticket leaves out

Take a fictional online store. In this example, the policy owner makes three decisions:

- **Start the clock at delivery.** A standard return is allowed through exactly 30 elapsed days after delivery, including the cutoff itself.
- **Damage takes priority.** Reported damage goes to support, even for final-sale items or requests outside the standard window. Support review does not approve a refund.
- **Missing delivery data needs a separate outcome.** If an otherwise eligible standard return has no confirmed delivery time, ask for manual verification. Don’t assume it’s late.

None of those answers is universal. The point of asking is to find out which rules this store actually wants. If the policy owner meant “through the end of the 30th calendar day,” the acceptance tests should say that instead. You’ll need to agree on which time zone defines the end of the day, too.

This is a narrower version of [shaping the problem before you plan](https://www.joelkarr.com/blog/why-software-estimates-go-wrong). Here, you’re shaping it one case at a time.

## Put the answers in a decision table

Write each outcome in terms that support or a customer could recognize. For a first pass, you don’t need a row for every possible input. Start with the cases that settle a disagreement or would send someone down the wrong path.

| Item | Damage reported? | Time since delivery | Expected outcome |
|---|---|---|---|
| Standard | No | 29 days, 23:59:59 | Allow standard return |
| Standard | No | Exactly 30 days | Allow standard return |
| Standard | No | 30 days + 1 second | Decline: window expired |
| Final sale | No | 10 days | Decline: final sale |
| Final sale | Yes | 35 days | Route to support; no refund approved |
| Standard | No | Delivery time unknown | Route for manual verification |

The first three rows catch an off-by-one or rounding mistake. The fifth is the one I’d read aloud in a review. It tells you whether the damage rule actually wins when both reasons to refuse a standard return are present. The last row prevents an empty field from silently turning into a denial.

The [ISTQB testing syllabus](https://www.istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf) describes decision tables for combinations of conditions and boundary-value analysis for cutoff cases. You can use both on a single ticket. Keep the examples that would catch a meaningful policy mistake, and expand them when the policy has more outcomes than the table covers.

## Give AI the examples and keep the answers fixed

Once the policy owner agrees, put the table in the ticket. Ask the assistant to turn each row into a named test, using fixed timestamps rather than the current clock. Ask it to show you the assertions before it writes the rule. For example:

> **Given** a final-sale item delivered 35 days ago\
> **And** the customer reports damage\
> **When** the customer requests a return\
> **Then** the request is routed to support\
> **And** no refund is approved

You don’t need Cucumber to write a case like that. Its [Given/When/Then reference](https://cucumber.io/docs/gherkin/reference/) makes a useful distinction: assert a result someone can observe. In this example, the test should check the routing outcome and that no refund was approved. Checking that a particular helper function ran won’t tell you whether the customer got the right result.

Here’s a short instruction to use with the table:

> Write a test for each approved row. Use fixed input values and assert the listed outcomes. Flag missing cases as questions. Don’t change the expected results to match the current code, and don’t implement the rule yet.

Then read the generated tests. If the 30-day row is still missing, or “no refund approved” disappeared from the damage case, you’ve caught the mistake before it gets into the feature. Once those checks are right, let the assistant implement the rule and rerun them. [Review the resulting code](https://www.joelkarr.com/blog/how-to-review-ai-generated-code) with the same examples in front of you.

## Try it on your next rule change

Pick one ticket with a cutoff, an exception, or a missing field. Find the first input where two reasonable people might give different answers. Ask the policy owner to call it, then write one more example on either side of the decision. If your team sees the same type of rule often, turn the exercise into a [task template](https://www.joelkarr.com/blog/task-templates-predictable-engineering-teams) and reuse it.

A good question to bring to the next planning meeting: **Which one of these examples would we be most embarrassed to get wrong?** Put that one in the tests first.

I cover how to build habits like this in [*Don’t Think When You Code: Training Your Engineering Instincts for AI*](https://www.joelkarr.com/#book).

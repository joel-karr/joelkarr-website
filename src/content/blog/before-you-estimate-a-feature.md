---
title: "Before You Estimate a Feature, Ask These Three Questions"
description: "A one-click checkout story and three questions to uncover hidden costs and clarify scope before giving a software estimate."
date: "2026-11-30"
author: "Joel Karr"
tags: ["software-craft", "engineering-leadership", "communication"]
slug: "before-you-estimate-a-feature"
image: "/images/blog/before-you-estimate-a-feature.svg"
imageAlt: "One combined checkout costs 30 cents in fixed fees, compared with $1.50 for five separate checkouts."
---

We thought one-click checkout would take two weeks. We already had code that could charge a saved card. All we had to do was put one item in a cart and pass it to the checkout code.

Then an engineer pointed out that every payment cost us at least 30 cents. Five items in one cart cost us 30 cents in fixed fees. Five separate one-click purchases cost $1.50. The code was still straightforward. The economics had changed.

What brought that out was a comparison to Pop-A-Shot. A full checkout was a basketball game. A quick purchase was a minute at the arcade machine. Once we pictured paying a fee every time someone stepped up to play, it was obvious what the original estimate had missed.

## 1. What is the user trying to do?

In our case, the customer wanted to buy an item without going through the whole cart. Charging the card immediately was part of our proposed solution. Once we separated those two things, we could ask whether several purchases could be combined into one charge without making the customer go back through checkout.

Try finishing this sentence before you estimate: **The user wants to ___ without having to ___.** If the team fills in the blanks differently, spend your time there before talking about dates.

## 2. What changes when they do it five times?

One purchase worked in our heads. Five in a row exposed a cost we hadn’t accounted for. Combining purchases raised another question: what if a customer tried to use what they bought before we’d charged them?

Take the scenario you just agreed on and run it twice: once as expected, once with a real customer doing it repeatedly or out of order. Bring in somebody who sees the consequences, whether that’s support, finance, or the team that runs the system. In our case, the payment engineer knew a fact several people in the room already knew. He was the first one to apply it to the new flow.

## 3. What can we estimate today?

We could estimate adding a button and routing it through checkout. We still needed to decide when to charge the card and what happened if the customer tried to redeem a purchase first. Those were separate pieces of work, and they deserved separate answers.

Here’s how I’d give the estimate now:

> We can build the basic checkout flow in about two weeks if we charge each purchase separately. That adds a fixed fee each time. Before we commit to the full feature, let’s decide whether to combine purchases and agree on when payment has to happen.

That gives product something useful to plan around. It also gives them a choice they didn’t have when the answer was just “two weeks.”

## Try it at your next planning meeting

Set aside 15 minutes before anyone gives a date. Write down what the user is trying to do, walk through one scenario that could change the scope, and put the biggest remaining assumption next to the estimate. After you ship, look back at what actually changed. The question you wish you’d asked is the one to bring to the next meeting.

This story comes from “The Question Behind the Ask” in [*Don’t Think When You Code*](https://www.thriftbooks.com/w/dont-think-when-you-code-the-software-engineering-skills-that-matter-when-ai-writes-the-code_joel-karr/60602498/), available for preorder.

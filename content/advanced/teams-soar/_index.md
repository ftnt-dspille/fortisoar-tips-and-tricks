---
title: "Microsoft Teams and FortiSOAR"
linkTitle: "Teams and FortiSOAR"
weight: 90
description: "What FortiSOAR does with Microsoft Teams: approvals, multi-question forms, channel cards, threads and chat commands, with the playbooks behind each one."
---

FortiSOAR runs the playbook. Teams is where the people are. Together they let an analyst or an on-call engineer
answer a decision that a playbook needs, in the chat tool they already have open, while the playbook waits.

Each page below shows one use case: the playbook behind the flow, what the channel shows, and how to check the run.

## What the bot does and why

Microsoft's app-only Graph permissions cannot post channel or chat messages: Microsoft returns **401** for those
calls. So the cards come from a **FortiSOAR Lab Bot** registered in Teams, and the bot carries every card,
thread and reply. The FortiSOAR side sends the manual input; the bot posts the card; a click resumes the run.

## The pages

1. [Setup](setup/): the Microsoft tenant side, the FortiSOAR side, and the card-delivery path between them.
2. [NOC change and outage](noc-change-and-outage/): a maintenance-window approval, then an outage acknowledgement.
3. [SOC containment and handoff](soc-containment-and-handoff/): a containment approval with a reason, a phishing verdict, then severity and assignee.
4. [Teams Ask One Question](ask-one-question/): the reusable child that asks one question and returns the answer.
5. [Channel cards and answers](channel-cards/): the controls a card shows, and how an answer updates the card in place.
6. [Chat commands: status and ack](chat-commands/): reading an incident and acknowledging it from the channel.
7. [Connector reference](connector-reference/): posting through the bot, team and channel lookup, and why app-only Graph posting is blocked.
8. [Build a new use case](build-a-use-case/): when a prompt needs Manual Input and when connector operations are enough.

## Before you start

- A FortiSOAR appliance with the three playbooks in the **Teams Forms Lab** collection.
- The **Microsoft Teams v2** connector configured against the tenant.
- The card sender and the click listener running (see [Setup](setup/)), so clicks reach FortiSOAR.

---
title: "Build a new use case"
linkTitle: "Build a new use case"
weight: 80
description: "How a new Teams use case gets built: when a prompt needs Manual Input and when plain connector operations are enough, what a card carries, where the card lands, and who the answer says it came from."
---

Every Teams use case on these pages is one of two shapes: a playbook that **waits for a person**, or a playbook that
**acts in Teams**. Pick the shape first. The rest follows.

## First decision: does the run need an answer?

- The run **waits**: an approval, a filled form, or a choice that routes the flow. That is a **Manual Input** step
  wired to the Teams channel (see [section 3.2 of the setup]({{% relref "/advanced/teams-soar/setup#32-wire-every-manual-input-step-to-the-teams-channel" %}})).
  The platform pauses the run, renders the form as a card, resumes on the click, deletes the card, and runs the
  timeout branch if nobody answers.
- The playbook **acts**: create the team or channel, post a notice, look up a team, or schedule a meeting. That is a
  connector operation step, and no manual input is involved.

A connector cannot replace the manual-input half. A card that a connector operation posts is a static message. Its
buttons carry no routing, nothing listens for the click, and nothing resumes a run. The wait (the pause, one click
per answer, the in-place card update, and the timeout) is what the manual-input machinery provides. The connector
handles everything around the wait. The [connector reference]({{% relref "/advanced/teams-soar/connector-reference" %}}) lists what it can do on its own.

| You want | Use |
|----------|-----|
| A person to answer, and the run to wait for it | Manual Input wired to the Teams channel |
| A notice in a channel, no answer expected | the bot operation, `Text Message` type |
| A team or channel stood up, or found by name | connector operations (`create_team`, `create_channel`, the lookups) |
| What happened in a channel or chat since the last look | the read operations |
| A meeting scheduled from a run | the meeting operations |

## The answer path, two shapes

**Direct.** Add the Manual Input step, build its form (the questions and the buttons the answers route on), and wire
the channel list. This suits a one-off prompt inside one playbook.

**Reusable.** Pass a card spec to **Teams Ask One Question** and take the answer back as the child's output. The spec
holds a title, a description, one input variable with its kind (`text`, `textarea`, `integer`, `email`, `url`,
`checkbox`, or `datetime`), and the buttons. A multi-question flow calls the child once per question. The sample
playbooks are the worked examples: open one in the designer and read the spec it passes.

## Where the card lands

The connector resolves the target conversation in this order: the bot operation's explicit `conversation_id`
parameter when a step calls it directly, then the bot context of the conversation the run started from, then the
step's recipients field. For the Teams channel, that field holds the conversation ID, not an email address.

Then the audience rule applies. A card in a 1:1 chat can only be answered by its recipient. A card in a channel can be
answered by anyone in it. A prompt that needs a named approver goes to that person's chat, which is per-recipient
delivery and also settles the identity question below.

## What the card carries, and what a click does

- Each input variable becomes the matching Adaptive Card input: a text box, a choice set, the date and time pickers,
  or a toggle.
- Each response-mapping option becomes a submit button whose payload carries the step routing. That is how **Approve**
  and **Reject** take different paths in the same run.
- A required control blocks submit until it has a value.
- The card is deleted the moment a submit lands. A second click answers **This input request is already submitted or
  the relevant playbook is terminated!**, which is the de-duplication working as designed.

## Who the answer says it came from

The audit trail does not name the Teams responder by default. Bot-channel resumes are machine calls, and the clicker's
identity stops at the listener. There are three ways to keep it:

1. **Per-recipient delivery.** Send one card into each approver's 1:1 chat. The conversation identifies the responder.
2. **Keep the approval in FortiSOAR.** Deliver to internal users through the UI or authenticated email, and use Teams
   for notification only. The audit trail then names the responder.
3. **The listener.** The click listener in [section 4.2 of the setup]({{% relref "/advanced/teams-soar/setup#42-inbound-click-to-resume" %}}) injects the
   clicker's identity into the resume, so the step's variables carry `responder_aad_object_id` and
   `responder_display_name`.

Choose per use case. An approval that must be provable wants option 2. An acknowledgement wants option 1 or 3.

## Test it

1. Trigger the playbook against a demo record.
2. Answer the card in the demo team. The [channel cards]({{% relref "/advanced/teams-soar/channel-cards" %}}) page shows what each control does and how
   the answer updates the card in place.
3. Check the run. The step's variables carry the submitted values, and the responder keys when the listener resumed it.
4. Nothing arrives? Work through the [troubleshooting table]({{% relref "/advanced/teams-soar/setup#7-troubleshooting" %}}) from the top. The unwired
   `CHANNEL_IRI` placeholder and the missing personal install are the two most common causes.

## You are done when

- A new or copied playbook asks its question in Teams and resumes on the click.
- You know which of your steps wait on a person and which just act, and why a connector-posted card cannot do the waiting.

---
title: "Channel cards and answers"
linkTitle: "Channel cards and answers"
weight: 50
description: "How a FortiSOAR manual input reaches a Teams channel as a card, which controls the card shows, how the answer updates the card in place, and how the card is delivered as a channel post, a chat or a thread."
---

A manual input in these playbooks reaches the **alerts** channel as a card from the **FortiSOAR Lab Bot**. Each card
asks one question. The run waits on the card until someone answers it, then the run moves to its next step.

![The containment card in the alerts channel](alerts-channel-card.png?height=600px)

## The controls a card shows

The control on the card follows the kind of question:

- **Text area** for a reason or a note, as in the containment reason.
- **Choice set** for a fixed list, as in the severity dropdown.
- **Date and time** for a window or a deadline: a date picker and a time list.
- **Checkbox** for a yes or no, as in the escalation and customer-impact questions.

![A text answer filled in before submit](card-inputs-filled.png?height=600px)

A choice set renders as the card's dropdown: open it, pick, and the value stays until **Submit**.

![The severity dropdown open](severity-choice-set.png?height=600px)

Date and time arrive as two controls side by side: the picker for the date, and the scrolling list for the time.

![The maintenance window's date and time pickers](date-time-pickers.png?height=600px)

## How an answer lands

1. Fill the control and select the card's button, for example **Approve** or **Submit**. The bot replies
   **Input submitted successfully**.
2. The card changes in place to **Answered by** your name, then the input ID, then each question with its answer.

![A card updated in place to Answered by](card-answered-in-place.png?height=600px)

A card with a required control does not submit until the control has a value. A checkbox left unticked shows a
required-field message on the card.

## Where a card can go

The same delivery path sends a card to other places a step can name:

- a 1:1 chat with the person, for an approval that only one person should answer;
- a channel card that @mentions the on-call engineer;
- one thread per incident, so a multi-question run stays in one conversation.

![The 1:1 chat delivery: the card in the operator's personal chat with the bot](personal-chat-card.png?height=600px)

![The @mention delivery: the card in the channel, with the on-call engineer named](oncall-mention-card.png?height=600px)

![The thread-per-incident delivery: an incident's questions kept in one conversation](thread-per-incident.png?height=600px)

## You are done when

- The card shows **Answered by** and the answer under each question.
- The next card for the run appears in the channel, or the run finishes.

---
title: "NOC change and outage"
linkTitle: "NOC change and outage"
weight: 20
description: "The NOC Change and Outage playbook: a maintenance-window approval, an outage acknowledgement with an ETA, and customer impact that notifies a team."
---

**NOC Change and Outage** is one playbook for a network change and, if the change goes wrong, the outage that
follows. It starts from a manual trigger and runs its approval in Teams.

![NOC Change and Outage in the designer](noc-designer.png?height=600px)

## What the flow does

1. **Window Start** references a child playbook that asks for the maintenance window's start.
2. **Change Approval** is an approval step. **Approve** continues; **Reject** goes to **Change Rejected**, a Set Variable step that records the rejection.
3. **Outage Ack** is a manual input: the on-call engineer acknowledges the outage.
4. **ETA** and **Customer Impact** reference the same child question playbook used on the SOC side.
5. **Impact Decision** routes on the answer: the **Customer impact** branch continues to the notification steps, and **Else** takes the other path.

The branch a run takes is visible in its step list. A rejected change never reaches the outage questions.

## What the channel shows

**Change Approval** posts a card with a reason box and **Approve** and **Reject**. Once you answer, the card changes
in place to **Answered by**, with the reason under the question.

![The change approval card](noc-approve-card.png?height=600px)

Answer it the way any responder does: type the reason, then select **Approve** or **Reject**. The card changes to its
answered rendering in place. The channel shows one card per approval, not the answer as a second message.

![The approval card after the answer](noc-approval-answered.png?height=600px)

**Outage Ack** asks you to acknowledge the outage. The card's one button takes ownership, and the next card asks for the ETA.

![The Outage Ack card: Acknowledge the outage, with the Acknowledge button](outage-acknowledge-card.png?height=600px)

**ETA** asks for the time service is expected back. Its answer lands on the card the same way.

![The ETA card answered](eta-answered.png?height=600px)

**Customer Impact** asks whether customers are affected. A **true** answer continues to the notification steps.

![The Customer Impact card answered: Customer-facing impact? true, with the response sent to the app](customer-impact-answered.png?height=600px)

When customers are affected, the run asks **On-call escalation**. **Accept** takes the escalation and then asks
for the minutes until you acknowledge. **Decline** asks for a reason instead.

![The on-call escalation card](oncall-escalation-card.png?height=600px)

## You are done when

- The card for **Change Approval** appears in the channel, and a click on **Approve** or **Reject** moves the run on.
- The run's steps show the branch taken.

---
title: "SOC containment and handoff"
linkTitle: "SOC containment and handoff"
weight: 30
description: "The SOC Containment and Handoff playbook: a containment approval with a reason, a phishing verdict that picks the next card, then severity, assignee and a Microsoft Teams team lookup."
---

**SOC Containment and Handoff** is a multi-question flow. Each answer picks the next card, so an analyst answers
only the questions that apply.

![SOC Containment and Handoff in the designer](soc-designer.png?height=600px)

## What the flow does

1. **Containment Approval** is an approval step with a reason. **Reject** records the rejection.
2. **Phishing Verdict** is a manual input with three answers: **Phishing**, **Benign**, and **Unsure**.
   **Phishing** runs **Action Detail**, a child playbook. **Benign** and **Unsure** skip it.
3. **Severity and Assignee** is a manual input. **Severity Decision** then routes on severity: **High or critical**
   leads to **Escalation Team**, a manual input, then **Find Escalation Team**, a Microsoft Teams v2 step.

**Action Detail** is a child playbook. The reusable question child that the question cards are built on is described
on the [Teams Ask One Question]({{% relref "/advanced/teams-soar/ask-one-question" %}}) page.

The execution log shows the branch a finished run took. In the run below, the containment was approved, the verdict
was **Phishing**, and the severity answer routed to the **Else** branch, so **Find Escalation Team** did not run.

![The finished run's branch in the execution log](run-branch-taken.png?height=600px)

## You are done when

- Each card appears in the channel in turn, and each answer updates the card in place.
- The run's steps show which branch the verdict took.

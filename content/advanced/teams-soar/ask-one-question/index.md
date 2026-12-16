---
title: "Teams Ask One Question"
linkTitle: "Teams Ask One Question"
weight: 40
description: "The reusable child playbook that turns one card spec into one Teams question and returns the answer to the parent flow."
---

**Teams Ask One Question** is a reusable child. A parent playbook passes it a card spec, and it returns the answer.
Two playbooks in the collection reference it, so a change to the question types changes both flows.

![Teams Ask One Question in the designer](ask-one-question-designer.png?height=600px)

## How it works

1. **Start** is a referenced start: the parent passes the card spec in.
2. **Route Kind** is a decision on the question kind: **text**, **textarea**, **integer**, **email**, **url**,
   **checkbox**, or **datetime**. Each kind has its own manual input, so the card shows the right control.
3. Each **Ask** step submits its answer to an **Export** set-variable step, and the export becomes the child's output.

The card spec is the card in miniature: a title, a description, one input variable with its kind, and the buttons.
A parent that needs several questions calls the child once per question. The parent reads the answer from the
child's output and routes on it.

## You are done when

- The parent receives the answer as the child's output, and its next step runs on that value.

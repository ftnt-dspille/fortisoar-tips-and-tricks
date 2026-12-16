---
title: "FortiSOAR sizing calculator"
linkTitle: "Sizing calculator"
weight: 40
description: "Answer a few questions about your SOC and get a recommended FortiSOAR box size, with the settings to apply"
---

This calculator recommends a FortiSOAR box for your SOC. Answer the questions, read the recommendation, and copy the settings if you want to apply them to a box.

{{% notice info %}}
The calculator is a model built from measured runs and the FortiSOAR 8.0.1 deployment guide. It is a planning aid. Confirm a sizing you will depend on with a test on your own box.
{{% /notice %}}

## Using the calculator

1. **How big is your SOC?** Enter the number of analysts who sign in to FortiSOAR, and the alerts you expect per day.
2. **What is this for?** Pick a typical size, or open **More workload detail** to set incidents, playbook steps, connectors and how long data is kept.
3. Read the recommendation. It names one of the four sizes:

| Size | vCPU | RAM | Use |
|------|------|-----|-----|
| Lab | 4 | 12 GB | Labs and demos only, below the guide minimum |
| Standard | 8 | 32 GB | The guide minimum for a standard install |
| Medium | 12 | 48 GB | The guide's recommended box |
| Large | 16 | 64 GB | Workloads that reach a limit Medium does not cover |

The calculator recommends Standard unless the workload needs more. It goes above Standard only when a measured limit is reached, and it names that limit.

Click a size under **Four sizes** to see what was measured on it.

## Applying the settings

The settings blob the calculator produces can be applied to a box with pyfsr:

```bash
pyfsr appliance tune apply --from fortisoar-sizing-scenario.json
```

Without `--apply` the command is a dry run. It shows what would change and checks the box (vCPU, RAM, disk, Elasticsearch, version and licence) against the recommendation. Add `--apply` to set the values. The command backs up the settings, edits them, restarts the services and verifies the result.

## Calculator

<iframe src="sizing/index.html" title="FortiSOAR sizing calculator" style="width:100%;height:1400px;border:0;" loading="lazy"></iframe>

[Open the calculator on its own page](sizing/index.html)

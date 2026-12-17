---
title: "Serve FortiSOAR threat intel to a FortiGate over STIX/TAXII"
linkTitle: "STIX/TAXII to FortiGate"
weight: 70
description: "How FortiSOAR serves threat intel as a TAXII 2.1 collection and a FortiGate pulls it as an external connector: the stock pages on both ends, then a dataset, an indicator, an API key and a feed built end to end."
---

FortiSOAR can publish threat intelligence as a TAXII 2.1 collection, and a FortiGate can pull that collection as an
external feed. The feed then drives a deny policy: indicators that arrive in FortiSOAR are blocked on the gate
without editing the policy by hand.

This guide has three parts:

1. What FortiSOAR already serves: the TAXII server page and its datasets.
2. What a FortiGate shows for a feed it already pulls: the external connector and the deny policy that uses it.
3. The whole chain built: a dataset, an indicator, an API key and an external feed on the FortiGate.

## 1. What FortiSOAR already serves

The TAXII server is built into FortiSOAR. Go to **Intelligence** > **Feed Configurations** > **TAXII Server**. The
**Server Address** ends in `/api/taxii/1/`, and **Available Datasets** lists one collection per saved feed dataset.

![The TAXII Server page: the server address, the discovery address, the authentication options and the available datasets](taxii-server.png?height=600px)

The table is the same list a TAXII client sees at `/api/taxii/1/collections`:

![The Available Datasets table: one row per saved feed dataset](taxii-datasets.png?height=600px)

Each dataset is a saved filter over the Threat Feeds module. Expanding **Block List (IP Address)** shows the
conditions its collection serves records by:

![The Block List (IP Address) dataset expanded, with its filter conditions](taxii-dataset-filter.png?height=600px)

## 2. The FortiGate end of a feed

A FortiGate pulls a block list through an external connector. Its page is **Security Fabric** > **External
Connectors**, under **External Feeds**.

![The External Feeds section of the External Connectors page: the feeds this gate pulls from FortiSOAR and FortiSOC, with their statuses and entry counts](fortigate-external-feeds.png?height=600px)

Double-click a connector to open its edit panel: the URL it polls, how it
authenticates (HTTP basic authentication, with the username `X-API-KEY-<key-name>` and the API key as the password)
and the refresh rate.

![The FortiGate connector's edit panel: the external resource URL, HTTP basic authentication, refresh rate and the Connection and Entry Count status](fortigate-connector-edit.png?height=600px)

**View Entries** lists what the connector has pulled, one address per row, with its validity:

![The entries a FortiGate external feed has pulled from FortiSOAR, each marked Valid](fortigate-connector-entries.png?height=600px)

A firewall deny policy whose destination is the feed's addresses blocks new indicators as they arrive, so the policy
itself never changes.

![The firewall policies table: one deny policy per feed, each with the feed's address object as its destination](fortigate-deny-policy.png?height=600px)

## 3. Build the feed end to end

The steps below build their own objects, so nothing else on the box changes: a dataset named `FortiGate Block List`,
an indicator `198.51.100.50` from the source `blocklist`, an API key named `fortigate-threat-feed`, and an external
feed on the FortiGate. Delete all four when you are done, the FortiGate feed first.

Build the dataset in the Threat Feeds form: a label and one condition, **Source** `Equals` `blocklist`, so the
collection serves only records with that source.

![The Add Dataset form: the label FortiGate Block List and the condition Source Equals blocklist](add-dataset.png?height=600px)

Save it. The dataset then appears in the **Saved Feed Datasets** panel:

![The saved dataset expanded in the Saved Feed Datasets panel](dataset-saved.png?height=600px)

Create the indicator over the REST API, as a playbook or a feed connector does, with its STIX pattern set. Creating an
indicator through the **Threat Feeds** Add form saves no STIX pattern, and a FortiGate rejects a feed whose objects
carry no pattern.

![The Threat Feeds grid filtered to the new indicator](threat-feeds-indicator.png?height=600px)

{{% notice note %}}
A FortiGate rejects a feed whose indicators carry no STIX pattern. Create indicators through the API, a playbook or a
connector, anything that sets the pattern. The Add form in Threat Feeds does not.
{{% /notice %}}

Create the API key as a key user, bound to a team and a role, with a short validity. Its value is shown once:

![The New API Key form: the name fortigate-threat-feed, valid for one day, with the team and role selected](api-key-form.png?height=600px)

Check the key before the gate uses it. Authenticate to the TAXII endpoints with the same login the FortiGate will use
(`X-API-KEY-<key-name>` as the username and the key as the password) and read the collection back: the collections
list contains the new dataset, and its objects contain the indicator with its pattern. That proves the FortiSOAR half
before the gate is involved.

On the FortiGate, create an external feed of the IP address type. Point its resource at the dataset's objects URL
with the `stix://` scheme and `stix=2.1`:

```text
stix://<fortisoar-host>/api/taxii/1/collections/<collection-id>/objects?stix=2.1
```

Use the FortiSOAR host name in place of `<fortisoar-host>`, and the collection ID from the Available Datasets table.
Set the username and password to the key login above and a refresh rate of one minute.

![The new feed in the External Feeds list: status Up, one entry pulled from the dataset](fortigate-feed-up.png?height=600px)

Within one refresh interval the feed shows **Up**, and its entries contain the indicator:

![The FortiGate feed's entries: the indicator 198.51.100.50 marked Valid and Accepted](fortigate-feed-entries.png?height=600px)

## You are done when

- The TAXII collections list shows your dataset, and its objects include the indicator with its pattern.
- The FortiGate external feed shows **Up**, and **View Entries** lists the indicator as **Valid**.
- A deny policy whose destination is that feed blocks the indicator's address.

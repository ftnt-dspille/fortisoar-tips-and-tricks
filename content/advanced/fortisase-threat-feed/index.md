---
title: "FortiSOAR threat feed to FortiSASE"
linkTitle: "FortiSASE threat feed"
weight: 80
description: "Serve a FortiSOAR threat intel dataset as a plain IP list over HTTPS and pull it into FortiSASE as an external threat feed, entirely in the FortiSASE GUI, with the size and count limits that decide how far it scales."
---

FortiSASE pulls a FortiSOAR threat intel dataset as an ordinary **external IP feed**: an `https://` address
and an API key login, created entirely in the FortiSASE GUI. The trick is three query parameters on the
FortiSOAR TAXII address that return the indicators as a plain, one-IP-per-line list instead of STIX JSON,
which is exactly the format a FortiSASE external feed reads. No `stix://` address and no portal API call are
needed. This page sets up both ends and checks that every indicator arrived. It reuses the FortiSOAR half of
the [STIX/TAXII to FortiGate guide]({{% relref "/advanced/stix-taxii-fortigate" %}}): a dataset, indicators, and an API key.

## 1. Prepare FortiSOAR

1. Turn the TAXII server on: **Intelligence** > **Feed Configurations** > **TAXII Server**.
2. Create a dataset that selects the indicators to publish, for example **Source** `Equals` `blocklist`.
   Note its collection ID in the **Available Datasets** table.
3. Create an API key bound to **SOC Team** with the **Threat Intel Management** role. Copy the key when it is
   shown; it is not shown again.

FortiSASE reaches FortiSOAR from the internet, so the FortiSOAR TAXII address must be publicly reachable.

## 2. Build the feed address

Start from the TAXII collection's objects URL and add three query parameters:

```text
https://fortisoar.example.com/api/taxii/1/collections/<collection-id>/objects?$limit=5000&$__selectFields=value&$format=csv&$includeHeaders=false
```

| Parameter | What it does |
|-----------|--------------|
| `$format=csv` | Returns `text/csv` instead of the STIX JSON envelope. |
| `$__selectFields=value` | Keeps only the indicator value column (the IP). |
| `$includeHeaders=false` | Drops the `value` header row, leaving one bare IP per line. |
| `$limit=5000` | How many indicators the fetch returns in one page (see [Limits](#6-limits)). |

The result is a plain list FortiSASE reads directly:

```text
198.51.100.61
198.51.100.62
198.51.100.63
```

## 3. Create the feed in FortiSASE

The external feeds live under **Security** > **Resources** > **External feeds**. Each feed shows its last
fetch: a **success** feed is green, and **Create** opens a new one.

![The External feeds list: each feed with its last fetch status and the Create button](fortisase-external-feeds.png?height=600px)

In the **External Feed** form:

1. **Name**: a name for the feed.
2. **Feed type**: **External hosts**.
3. **URI**: paste the `https://` address you built in step 2.
4. **HTTP basic authentication**: on. **Username** is `X-API-KEY-` followed by the API key's name;
   **Password** is the key.
5. **Refresh rate**: how often FortiSASE re-fetches.
6. Leave **Block in Threat Feed Deny policy** off until the entries are checked.

Save with **OK**. The feed address is a normal `https://` URL, so the whole form works in the GUI. There is
nothing to set through the API.

![The External Feed form: the feed type, the sample file format, and the URI and basic authentication fields](fortisase-feed-form.png?height=600px)

## 4. Check the entries

Open the feed's **View entries** in the portal. The count is the number of lines the last fetch parsed.

![The feed's entries after the fetch: one valid address per row](fortisase-feed-entries.png?height=600px)

**You are done when** the feed status is **success** and the number of valid entries equals the number of
indicators in the FortiSOAR dataset. A **success** status alone does not prove the feed is complete.

## 5. Enforce the feed

Turning the feed's **auto-block** on adds it to the Threat Feed Deny policy, so the addresses it pulls are
blocked in the outbound internet-access policies (**Security** > **Traffic** > **Policies**) without editing
a policy by hand. New indicators arriving in the feed are blocked as they land.

## 6. Limits

The number of indicators a single feed carries is bounded by the FortiSOAR TAXII page size, not by `$limit`.

| Limit | Value | What to do |
|-------|-------|------------|
| Indicators per fetch, FortiSOAR without a TIM license | 100 | The TAXII server caps a non-TIM response at 100. Use a TIM-licensed FortiSOAR for larger feeds. |
| Indicators per fetch with no `$limit` | 30 | Add `$limit` to the address. |
| **Indicators in one feed** | **5,000 (one TAXII page)** | The TAXII page is capped server-side at 5,000. `$limit` above 5,000 is ignored, and FortiSASE fetches one URL (it does not follow paging), so one feed holds at most 5,000. For more, split across feeds (see below). |
| Feed file size | Up to about 14 MB arrives whole | Not the binding limit here: 5,000 plain IPs is well under 1 MB. |

**The 5,000 cap is the real ceiling, and it is a FortiSOAR backend setting.** `$limit=5000`, `10000`,
`15000` and `20000` against a 12,004-indicator dataset all returned exactly 5,000 rows, and FortiSASE parsed
5,000 valid / 0 invalid. Raising `$limit` past 5,000 does nothing from the URL. The cap is API Platform
pagination, set in `/opt/cyops-api/config/packages/api_platform.yaml` on the FortiSOAR appliance:

```yaml
pagination:
  items_per_page: 30                        # the default when $limit is absent
  maximum_items_per_page: 5000              # the hard cap -- $limit is clamped to this
  items_per_page_parameter_name: "$limit"
```

To raise it, set `maximum_items_per_page` to a larger value in **both** `api_platform.yaml` and
`/opt/cyops-api/config/parameters_prod.yaml` (the production override), then rebuild the compiled config and
restart PHP. Restarting alone is not enough: the old value stays in the compiled Symfony cache.

```bash
sudo sed -i 's/maximum_items_per_page: 5000/maximum_items_per_page: 20000/' \
  /opt/cyops-api/config/packages/api_platform.yaml /opt/cyops-api/config/parameters_prod.yaml
cd /opt/cyops-api && sudo -u nginx php bin/console cache:clear --env=prod
sudo systemctl restart php-fpm
```

After that, `$limit=10000` returned 10,000 rows and `$limit=15000` returned all 12,003 indicators of the test
dataset, and FortiSASE ingested all 12,003 as valid from one feed. No license change is involved. Keep a copy
of both files first, and re-check them after a FortiSOAR upgrade, which can restore the default.

To carry **more than 5,000** indicators **without** editing the appliance, split across feeds. The TAXII
endpoint does page: the same address with `&$page=1`, `&$page=2`, `&$page=3` returned the first 5,000,
the next 5,000 and the final 2,004 of the 12,004 (every record, no overlap). Create one FortiSASE feed per
page (or one per dataset), each with its own `$page`. All of this was verified live on an 8.0.0 FortiSOAR.

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| The feed holds one invalid entry, no valid ones | The address returns STIX JSON, not plain text | Add `$format=csv`, `$__selectFields=value` and `$includeHeaders=false` to the address. |
| The feed holds exactly 30 entries | No `$limit` in the address | Add `$limit` large enough for the dataset. |
| The feed holds exactly 100 entries | FortiSOAR has no TIM license | License TIM, or split into datasets of 100. |
| The feed holds exactly 5,000 entries, dataset has more | The TAXII page is capped at 5,000 and FortiSASE does not page | Raise `maximum_items_per_page` and clear the cache, or split across feeds with `&$page=1`, `&$page=2`, ... |
| A new feed shows **error** for a moment | The first fetch has not finished | Wait for the first refresh; it settles to **success**. A larger list takes longer. |

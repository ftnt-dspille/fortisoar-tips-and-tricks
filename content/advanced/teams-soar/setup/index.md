---
title: "Setup: Microsoft Teams approvals for FortiSOAR"
linkTitle: "Setup"
weight: 10
description: "The setup behind the Teams use cases: the Microsoft tenant side (two Entra apps, the Azure Bot, the app package, a test team) and the FortiSOAR side (connector, manual-input channels, and the card-delivery path that carries a prompt out to Teams and a click back to the box)."
---

These pages show a working system. This page shows what stands it up: the pieces on the Microsoft tenant side,
the pieces on the FortiSOAR side, and the card-delivery path between them. Nothing here needs an inbound
endpoint on the FortiSOAR appliance or on your workstation. The only public URL in the path is the Azure
Function that receives card clicks.

## 1. What you need before you start

- A Microsoft 365 tenant with Teams and Exchange Online mailboxes for your test users.
- An Azure subscription in the **same** tenant. The bot path runs on free tiers: an Azure Bot F0, a
  consumption Function, and a Storage queue.
- A FortiSOAR appliance with the Microsoft Teams v2 connector installed, reachable from your workstation over HTTPS.
- Test users: a team owner and at least one member, both with mailboxes.

## 2. The Microsoft side

### 2.1 Register two Entra apps, and keep them separate

Create two app registrations under **App registrations** in the [Azure portal](https://portal.azure.com).
They have different jobs:

- **The connector app** drives Microsoft Graph. Register it single-tenant and create a client secret. Under
  **API permissions**, add **Microsoft Graph** > **Application permissions** for the roles your operations need,
  then select **Grant admin consent**. Graph names any role you missed in the 403 an operation returns.
- **The bot app** is the bot's identity on the Bot Framework. Register it separately with its own client secret.
  Give it **no** Graph permissions. It never calls Graph, so any role it carried would be extra exposure.

The demo collection's operations need these application permissions, grouped by what they serve:

| Area | Application permissions | What the playbooks run through them |
|------|-------------------------|-------------------------------------|
| Teams and channels | `Team.Create`, `Team.ReadBasic.All`, `Group.ReadWrite.All`, `TeamMember.ReadWrite.All`, `Channel.Create`, `ChannelSettings.ReadWrite.All`, `Channel.Delete.All`, `ChannelMember.ReadWrite.All` | standing up the demo team and channels, membership changes, teardown |
| Channel messages | `ChannelMessage.Read.All` | reading the messages in those channels |
| App installs | `TeamsAppInstallation.ReadWriteForTeam.All`, `TeamsAppInstallation.ReadWriteForUser.All`, `TeamsAppInstallation.ReadWriteForChat.All` | installing the app into a team, a user's personal scope, and a chat |
| Chats | `Chat.Create`, `Chat.ReadBasic.All`, `Chat.ReadWrite.All`, `ChatMember.Read.All`, `ChatMember.ReadWrite.All` | the 1:1 and group-chat delivery options |
| People | `Presence.Read.All`, `Directory.Read.All` | presence and directory lookups |

Keep the two registrations separate because they authenticate differently. The connector app exchanges its
tenant ID, client ID and secret for a Graph token. The bot app gets its tokens from the Bot Framework, as itself.
If one identity held both, every holder of the bot's secret would also hold the Graph application permissions.
The connector configuration has two credential blocks for this reason.

Grant the connector app its Graph roles from **API permissions** > **Add a permission**. Search for each role,
tick it, and select **Add permissions** once to apply the whole selection. Then select **Grant admin consent for**
your tenant and confirm. Every row should show **Granted for** your tenant. A row that shows **Not granted** is the
403 you have not had yet.

Create the connector's client secret under **Certificates & secrets** > **Client secrets** > **New client secret**.
The **Value** shows once, right after **Add**. Copy it before you leave the page. A lost value means a new secret.

The bot app's **API permissions** page stays empty, showing **No permissions configured**. Leave it that way.

### 2.2 Allow custom app upload

In the [Teams admin center](https://admin.teams.microsoft.com), open **Teams apps** > **Setup policies**, and allow
custom app upload (or turn it on org-wide). In a new tenant this can take up to half an hour to take effect.

![The Global (Org-wide default) setup policy with Upload custom apps turned on](setup-policy.png?height=600px)

### 2.3 Create the Azure Bot and enable its Teams channel

Create an Azure Bot in the [Azure portal](https://portal.azure.com) (**Create an Azure Bot**, free **F0** tier). Give
it a handle that is unique across Azure, place it in a resource group, and under **Microsoft App ID** select
**Use existing app registration**. Paste the bot app's client ID. The form then fixes the app as **Single Tenant**.

Enable the bot's **Teams** channel on its **Channels** page, and point the messaging endpoint at the receiver you
deploy in [section 4](#4-the-card-delivery-path). The endpoint is the one public URL in the path.

Check that the channel's accepted-terms flag is true before you test. A new bot starts with it false, and a false
flag blocks card delivery without any error. The portal has no toggle for it. Set it by reading the channel
resource back, setting `acceptedTerms` to true inside its `properties`, and writing the whole resource back. A PUT
that carries only the flag is refused with `CHANNEL_NOT_SUPPORTED`, so the resource must go back complete.

The Azure side ends up as three free-tier pieces: the bot, the receiver function, and its storage account.

### 2.4 Build, upload, and install the app package

1. Build the app package with the bot app's ID embedded. The connector repository ships the build tool. Pass
   `--icon` with a 192 by 192 PNG of your logo, or the package ships with a generated placeholder icon.
2. Upload it to your org's app catalog. The Teams admin center's app detail page has the **Upload file** control
   for a new version. The [Teams client](https://teams.cloud.microsoft) always works too: **Store** > **Manage your
   apps** > **Upload an app** > **Upload an app to your org's app catalog**. A fresh upload is available to everyone.

![The app's catalog page: published version 1.0.1, and the Upload file control that publishes a package](upload-app.png?height=500px)

![The Teams client's upload dialog: publish to your org's app catalog, or submit the package for approval](teams-client-upload.png?height=500px)

3. Install the app into the test team, **and** install it personally for every test user who clicks cards. The
   personal install is required. The Teams client sends card submits only for an app the clicking user has
   installed personally, even when the team already has it. Without it, the bot's Teams channel health log shows
   `Bot is not installed in user's personal scope`.

![The Manage apps table with the FortiSOAR Lab Bot row: supported on Teams, available to Everyone, app status Unblocked](manage-apps-table.png?height=300px)

Both installs start from the app's store dialog. Find the app in the org's catalog, open it, and choose **Add**. The
dialog's team picker adds it to the test team and one of its channels. An installed app's dialog shows **Open**,
which doubles as the check that the personal install is still there.

![The app's store dialog for a test user: Open, because the app is already installed for them](store-dialog.png?height=500px)

### 2.5 Seed the test team

Create the team and the channels your playbooks address, with the owner and members from
[section 1](#1-what-you-need-before-you-start).

![The test team in the Teams client: the team with the alerts and General channels the demo playbooks address](test-team.png?height=500px)

## 3. The FortiSOAR side

Confirm the connector is installed. In Content Hub, the **Manage** tab lists **Microsoft Teams v2**:

![Content Hub's Manage tab filtered to connectors: Microsoft Teams v2 is installed](connector-installed.png?height=500px)

If you upload a package over a connector of the same name, the **Upload Connector** dialog refuses it with
**Connector with same name is already active**. Tick **Replace existing version** to upgrade the connector in place
rather than install a second copy.

![The Upload Connector dialog refusing a package whose connector name is already active, with Replace existing version below](connector-upload.png?height=500px)

### 3.1 Configure the connector

Open the **Microsoft Teams v2** connector, select **Configure**, and fill in its two blocks. They map to the two apps
from [section 2.1](#21-register-two-entra-apps-and-keep-them-separate).

| Field | Value |
|-------|-------|
| Get Access Token | **Without a User - Application Permission** |
| Server URL | `https://graph.microsoft.com` |
| Tenant ID, Client ID, Client Secret | the connector app's |
| Enable Bot Communication | on |
| App Service URL | the default |
| App ID, App Password | the bot app's |
| Verify SSL | on |

Run **Health Check** and expect **Available**.

![The connector's configuration with the Health Check badge answering Available](setup-health-available.png?height=600px)

Older builds of the connector hard-coded the `botframework.com` token endpoint, which rejects single-tenant bot apps
with `AADSTS700016`. Check that your connector version reads the tenant from its configuration before you rely on it.

### 3.2 Wire every Manual Input step to the Teams channel

A Manual Input step's delivery wiring is its `external_channel_list` argument: a list of External Channel picklist
IRIs, one per channel the prompt can travel through. The Microsoft Teams value's IRI (`/api/3/picklists/<uuid>` on
your box) puts a prompt on the Teams path.

In the designer, the step's **Medium** section holds this list. Select **Collect input from External users** and the
section shows the **Communication Modes** chips (Slack, Email, Microsoft Teams). Each active chip is one IRI in the
list. The same section holds the form-link controls: the recipients field, the form-page hosting node, and the option
to render rich input forms inline on the external messaging apps.

The recipients field changes meaning with the channel. For Email it holds the addresses the form link goes to. For
Microsoft Teams, the connector resolves the card's target in this order: the bot operation's explicit
`conversation_id` parameter, then the bot context of the conversation the run started from, then this field. Here the
Teams channel expects the target conversation's ID, not an email address. A run started by a bot command already
carries the target, so the field can stay empty. A schedule- or record-triggered run needs the ID pasted here.

![The Containment Approval step: the Medium section limits the request form to FortiSOAR, with No specific assignee selected](containment-approval-medium.png?height=500px)

![The Manual Input Medium section with Collect input from External users selected: the Communication Modes chips and the form-link controls](input-delivery-medium.png?height=500px)

The sample playbooks keep their prompts addressed to internal users, so an internal approval stays internal. Turn
on a step's Teams chip only when you want its audience to move to the external form-link flow.

{{% notice note %}}
The sample playbooks ship with the literal placeholder `CHANNEL_IRI` in each step's external channel list. A prompt
sent with the placeholder never reaches Teams. If a pending input's channel list shows `CHANNEL_IRI`, the step was
never wired. Put the Microsoft Teams picklist value's IRI in the step.
{{% /notice %}}

## 4. The card-delivery path

Two directions, two movers. FortiSOAR pauses a run at the prompt. Something must carry the card out to Teams, and
something must carry the click back.

![The card-delivery path: the outbound chain from the paused prompt through the sender to the Teams card, and the inbound chain from the card click through the Azure Function and queue to the resume call](setup-delivery-path.png?height=400px)

### 4.1 Outbound: prompt to card

The connector's send path expects a relay service on the box. You have two options: deploy that relay, or run a
small sender outside the box. The sender:

1. polls the manual-input queue on the box,
2. selects the rows whose External Channel list contains the Microsoft Teams picklist value's IRI,
3. renders the prompt's form as an Adaptive Card and posts it through the Bot Connector REST API to the target
   conversation. The default is a plain card in a channel. The sender can also @mention a user, keep one thread per
   incident, or open a 1:1 chat,
4. records where each card landed, so the click path can delete it later.

While the sender runs, FortiSOAR's own delivery attempt fails quietly in the background, and the paused run waits for
a resume.

### 4.2 Inbound: click to resume

1. The Teams client POSTs the card click to the Azure Bot's messaging endpoint, the Azure Function from
   [section 2.3](#23-create-the-azure-bot-and-enable-its-teams-channel). This is the only public HTTPS endpoint.
2. The receiver validates the Bot Framework JWT: issuer allow-list, audience equal to the bot app ID, RS256 signature
   through JWKS, and a service URL claim that matches the activity. It checks that the activity is a Teams message,
   puts the raw body on a Storage queue, and returns 200 inside the Teams client's 10 to 15 second budget.
3. A listener on your workstation polls the queue. It only makes outbound connections. It de-duplicates on the
   activity ID and checks the clicker's tenant ID and AAD object ID. A click without an object ID is rejected.
4. The listener resumes the paused run through the manual-input resume API. The card's action ID carries the workflow,
   input and step IDs, so the resume lands on exactly the prompt that was clicked.
5. The resume carries the responder's identity as input keys, because the bot channels do not tell FortiSOAR who
   clicked. The listener supplies the identity it validated: `responder_aad_object_id` and `responder_display_name`.
6. The listener replies **Input submitted successfully** in the conversation, answers a double click with the
   already-submitted message, and deletes the consumed card.

A click that lands leaves two artifacts. In the conversation, the listener's reply, with the consumed card deleted:

![The alerts channel after a click: the card is gone and its reply shows Input submitted successfully](input-submitted-ack.png?height=400px)

The sender, receiver and listener read one environment file. The names that matter:

| Variable | Used by | Meaning |
|----------|---------|---------|
| `M365_TENANT_ID` | all | the tenant ID |
| `M365_BOT_CLIENT_ID`, `M365_BOT_CLIENT_SECRET` | all | the bot app's credentials |
| `M365_BOT_APP_ID` | receiver | the audience the JWT must carry; defaults to the client ID |
| `M365_EXPECTED_TENANT_ID` | both | the tenant the JWT and the clicker must match |
| `AZURE_STORAGE_QUEUE_NAME`, `AZURE_STORAGE_QUEUE_CONNECTION_STRING` | both | the queue handoff between receiver and listener |
| `TEAMS_QUEUE_BACKEND` | both | `azure` in production; `memory` for offline tests |
| `TEAMS_EXTERNAL_CHANNEL_IRIS` | sender | the Microsoft Teams picklist value's IRI, the same value the steps declare |
| `TEAMS_TARGET_CONVERSATION_ID` | sender | the conversation the default card lands in |
| `TEAMS_SERVICE_URL` | sender | the Bot Framework service URL; the schema default serves most tenants |
| `FSR_INSTANCE` | listener | the FortiSOAR instance the listener resumes against |
| `TEAMS_DEDUPE_DB`, `TEAMS_CARD_MAP_FILE` | listener | restart-safe state for de-duplication and card deletion |
| `TEAMS_POISON_AFTER`, `TEAMS_POLL_INTERVAL` | listener | poison threshold and idle poll seconds |

## 5. The sample playbooks

The connector ships a sample collection with its operations: the three form playbooks (`NOC Change and Outage`,
`SOC Containment and Handoff`, `Teams Ask One Question`) and the operational helpers. The pages that follow use this
collection against a demo team. Earlier builds named the collection `Teams Forms Lab`, so a box that hosted those
builds may show both names.

After the import, the **Playbooks** module lists the collection with its three form playbooks:

![The Teams Forms Lab collection in Playbooks: NOC Change and Outage, SOC Containment and Handoff and Teams Ask One Question](forms-imported.png?height=500px)

Wire the form playbooks' channels as described in [section 3.2](#32-wire-every-manual-input-step-to-the-teams-channel).

## 6. You are done when

1. You trigger `Teams Ask One Question` and the card lands in the configured conversation.
2. You select **Submit**, the run finishes, and the run's step variables carry the responder identity keys.
3. The consumed card disappears from the conversation.

## 7. Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| Health check fails with `AADSTS700016` | the token endpoint is fixed to the Bot Framework tenant | use the configuration's tenant (see [section 3.1](#31-configure-the-connector)) |
| The custom-app upload is disabled | the org policy has not propagated yet | wait out the new-tenant delay, then recheck **Setup policies** |
| Cards never arrive; the pending input's channel list shows `CHANNEL_IRI` | the step was never wired to a real channel | put the Microsoft Teams picklist value's IRI in the step's `external_channel_list` |
| Cards never arrive; the channel list is right | the app is not installed for the clicking user personally | install the app personally ([section 2.4](#24-build-upload-and-install-the-app-package)) |
| A click does nothing; the receiver logs a 401 or 403 | JWT validation refused the click | check the messaging endpoint, the bot app ID as audience, and the tenant expectations ([section 4.2](#42-inbound-click-to-resume)) |
| A second click answers **This input request is already submitted or the relevant playbook is terminated!** | de-duplication working as designed | none; this is the expected reply |
| The run resumes with no responder identity | the listener did not inject the identity keys | resume through the listener, not a bare API call |

---
title: "Configure Teams App in SOAR"
description: "Steps to configure Teams and SOAR bi-directional communication"
weight: 20
---
1. Create the User
Assuming you’re using Azure AD (now Entra ID):

Go to Azure Portal → Microsoft Entra ID → Users
![img_1.png](img_1.png)
![img_2.png](img_2.png)

Click + New user

Fill in user details and create the user.

![img_3.png](img_3.png)

2. Create a Custom Role with Required Permissions
Because your required permissions (Microsoft.BotService/*/read, etc.) are not part of built-in roles, you must create a custom role:

Go to Subscriptions or the resource group where you want this role applied.

Navigate to Access control (IAM) → Roles → + Add → Add custom role

In the wizard:

Name: BotService Manager

Permissions tab → Click + Add permissions

Search for: Microsoft.BotService

Select:

Microsoft.BotService/*/read

Microsoft.BotService/*/write

Microsoft.BotService/*/delete

Review & Create

3. Assign the Role to the User
Go to the resource group or subscription where the bots are managed.

Navigate to Access control (IAM) → + Add → Add role assignment

Choose your custom role (e.g. BotService Manager)

Assign it to the new user under Members.


### Create Azure Bot
1. Log in to the [Azure portal.](https://portal.azure.com/)
1. Search for Azure Bot in the search box on the top, then click on the link under the Marketplace section.
![img_5.png](img_5.png)

2. In the left panel, provide a unique name at the Bot handle, then select the Subscription, the Resource group. Set the Type of App to either Single Tenant or Multi Tenant. If the Bot will be used by multiple tenants, then select Multi Tenant.
![img_6.png](img_6.png)

3.  Click on the Review + Create button and if the configuration is correct the Create button again. Creating the Azure Bot may take some seconds. Azure will actually create an App Registration and a Bot Service assigned to it.

After deployment, Click **Go to Resource** ![img_7.png](img_7.png)

### Manual inputs & approvals over Teams — know the limits

Once the app is connected, FortiSOAR can deliver manual input / approval prompts to Teams as interactive Adaptive Cards (the "Microsoft Teams" channel on a Manual Input step). Two things to know before you rely on this for approvals:

- **FortiSOAR cannot tell you who clicked.** The card buttons carry only the playbook routing ids, and when someone submits, the bot resumes the playbook with just the submitted values. FortiSOAR records the resume against its own integration service account — not the Teams user — so the approval audit trail will not name a person. (The bot receives the clicker's identity from Teams internally, but current connector versions drop it.)
- **Who it was sent to is what you know.** The prompt is delivered to one conversation. In a 1:1 bot chat the responder is effectively the recipient; in a group chat or channel, anyone in that chat can click.

If the approval needs a provable responder, keep the approve/reject step on a FortiSOAR-authenticated surface (UI prompt or authenticated email link — those record the responding user) and use the Teams card for notification, or send each approver their own card in a 1:1 chat. The card disappears after the first submit, which prevents double-clicks but not identity.
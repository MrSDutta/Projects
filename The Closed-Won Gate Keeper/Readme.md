# The Closed-Won Gate Keeper

An automated HubSpot deal-handoff gatekeeper built with **n8n**, **Slack**, and **Google Sheets**. It stops incomplete deals from reaching delivery by validating 7 required handoff fields the moment a deal is marked **Closed-Won**, automatically reverting incomplete deals to **Pending Handoff**, alerting the team in Slack, and logging every check in a live audit queue.

## The Problem
Sales teams often mark deals **Closed-Won** before delivery has what it needs—missing start dates, service tiers, assigned CSMs, or scope exclusions. That creates messy kickoffs and forces delivery managers to chase sales reps for the same details after the fact.

## The Outcome
* **Incomplete deals get blocked automatically:** If any required field is missing, the deal is reverted to **Pending Handoff** in HubSpot and flagged with a checklist in Slack so the rep knows exactly what to fix.
* **Clean deals move straight to delivery:** When all 7 checks pass, the deal stays **Closed-Won** and Slack receives a green-light handoff alert with the deal value and assigned CSM.
* **Live audit trail:** Every execution logs to Google Sheets (`Handoff Queue`) as either `Queued` / `APPROVED` or `Blocked` / `REJECTED`.

## Demo
* **Loom Walkthrough:** *[Paste your Loom link here]*

## Tools Used
* **CRM:** HubSpot (Deal stage webhook + CRM API v3)
* **Automation:** n8n
* **Alerts:** Slack (`#project_101`)
* **Audit Log:** Google Sheets (`Handoff Tabs` → `Handoff Queue`)

## How It Works
1. **Webhook** listens for HubSpot `deal.propertyChange` events when `dealstage` changes to `closedwon`.
2. **Code in JavaScript** filters for valid Closed-Won transitions and includes a self-revert guard (`changeSource !== "CRM_UI"`) to prevent infinite loops when the workflow reverts a deal to **Pending Handoff** (`4905437945`).
3. **Fetch Deal** pulls the deal properties and contact associations from HubSpot (`https://api.hubapi.com/crm/v3/objects/deals/{dealId}`).
4. **Validate 7 Fields** checks:
   * **Contract Value** (`amount`)
   * **Signed Date** (`closedate`)
   * **Service Tier** (`service_tier`)
   * **Estimated Start Date** (`estimated_start_date`)
   * **CSM Owner** (`csm_owner`)
   * **Exclusions Note** (`exclusions_note`)
   * **Primary Contact Email** *(verifies an associated contact ID exists)*
5. **If** routes the execution based on `isValid`:
   * **False (Missing fields):** **Update a deal** reverts the HubSpot deal stage to `4905437945` (**Pending Handoff**), then **Send a message** posts the missing-field checklist to Slack.
   * **True (All fields present):** **Send a message** posts a `Closed-Won Handoff Ready` confirmation to Slack.
6. **Structurize → Append row in sheet** formats and logs the result (`Checked At`, `Deal Name`, `Contract Value`, `Service Tier`, `Estimated Start Date`, `CSM Owner`, `Handoff Status`, `Validation Result`, `Missing Fields`) to Google Sheets.

## Repository Contents
* `The Closed-Won Gate Keeper_2.json` — Exported n8n workflow blueprint.

## Setup Notes (If Importing)
1. Import `The Closed-Won Gate Keeper_2.json` into your n8n instance.
2. Connect your own credentials for **HubSpot**, **Slack**, and **Google Sheets**.
3. Update the hardcoded IDs to match your environment:
   * **Pending Handoff Stage ID:** `4905437945` (in `Code in JavaScript` and `Update a deal`)
   * **Slack Channel ID:** `C0D1GDQ5124` (in `Send a message`)
   * **Google Sheet Document ID:** `1WoueL1UvfpiYFNA_GvHj0sfysA1Ms2shYojDvxGD5NY` (in `Append row in sheet`)
4. Confirm your HubSpot portal's internal property names match `service_tier`, `estimated_start_date`, `csm_owner`, and `exclusions_note`.

# Insurance Claims Processing Workflow

A workflow template that opens a claim record from first-notice details and routes the settlement for approval, with a second approval for large payouts.

## Contents

1. [Quick start](#1-quick-start)
2. [What it does and does not do](#2-what-it-does-and-does-not-do)
3. [Requirements](#3-requirements)
4. [Install and configure](#4-install-and-configure)
5. [Troubleshooting](#5-troubleshooting)
6. [What it stores and where it sends data](#6-what-it-stores-and-where-it-sends-data)
7. [Limits](#7-limits)
8. [Placeholders](#8-placeholders)

## 1. Quick start

There is no code example: the package is a workflow template and contains no function or route to call.

1. Install the extension.
2. Make sure the project has the `insurance_claim_runs` collection ([Requirements](#3-requirements)).
3. In the workflow draft, map each approver slot to a role, then activate.
4. Start the workflow by hand with `claimId`, `claimant`, `policyNumber`, `claimType`, `lossDate` and `payoutEstimate`.

## 2. What it does and does not do

The package contains one template, **Insurance claim processing** (`insurance_claim_processing`), with a manual trigger.

1. Inserts a row into `insurance_claim_runs` with status `opened`.
2. Requests approval from the **Settlement reviewer** slot (`settlement_reviewer`).
3. If the payout estimate is 25000 or more, also requests approval from the **Payout authority** slot (`payout_authority`).
4. Sets the status of the rows with that `claim_id` to `settlement_approved`.

It does not verify identity or coverage, guide intake, estimate a payout, assign an adjuster, gather evidence, pay, handle subrogation or produce a closed-claim file. Add those steps on the workflow canvas.

## 3. Requirements

- A project with the extension installed.
- A collection named `insurance_claim_runs` with the columns `claim_id`, `claimant`, `policy_number`, `claim_type`, `loss_date`, `payout_estimate` and `status`. The package does not create it.
- A role for each of the two approver slots.
- No credential role.
- Versions: `@k9o/extension-runtime` and `@k9o/extension-manifest` `^1.7.0`; the extension version is `1.0.0`.

## 4. Install and configure

The manifest declares no settings, no permissions, no feature flags and no schedules. The template runs as a workflow of your project.

Map both approver slots to roles before activating. To change the threshold, edit the value in the draft.

## 5. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| The workflow cannot be activated | An approver slot has no role | Map both slots |
| The second approval is not requested | `payoutEstimate` is below the threshold | Check the input, or edit the threshold in the draft |
| The branch step fails with `condition_unevaluatable` | `payoutEstimate` is a string that starts with `subject.`, `resource.`, `resource_new.` or `environment.` | Pass a number |

## 6. What it stores and where it sends data

The `insurance_claim_runs` rows hold claimant, policy and loss details; treat that collection as personal data. The package declares no tables of its own, and the template contains no step that sends data outside the project.

## 7. Limits

| Limit | Value |
|---|---|
| Second-approval threshold | 25000 by default, edited in the draft |

## 8. Placeholders

None.

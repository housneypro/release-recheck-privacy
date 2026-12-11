# Release Recheck — Privacy Policy

_Last updated: December 11, 2026_

Release Recheck ("the app") is a Forge app for Jira Cloud built by Housney. This policy covers the public release and versions shared for testing. Available features depend on the installed version.

## Summary

- The app runs entirely on Atlassian Forge infrastructure.
- It does **not** send any data to servers outside Atlassian.
- It stores Jira issue IDs and baseline values in Forge app storage. Baselines can include workflow status, fix version and resolution IDs, timestamps, and an internal revision ID.
- It does not store issue titles, descriptions, comment text, attachments, or user account information.

## What the app stores

When a user records a review baseline, the app saves the following in Forge app storage (Atlassian-hosted key-value storage scoped to your site and this app):

| Data | Purpose |
| --- | --- |
| Jira issue ID of the review issue | Identify which review the baseline belongs to |
| Jira issue IDs of the selected evidence issues | Know which issues to compare later |
| Workflow status ID and status name, fix version IDs, and resolution ID of each evidence issue at the time of the review | Detect status, fix version, and resolution changes after the review |
| Time the baseline was recorded and an internal version identifier | Show when the review was confirmed and prevent outdated updates |
| Time the app last detected a status, fix version, resolution, or link change on an evidence issue | Show the "Recheck needed" badge (automatically deleted after 30 days) |
| Whether the reviewer enabled Jira filter visibility | Update the review status in Jira filters when opted in |

## What the app reads but does not store

The app uses the signed-in user's Jira permissions to read issue keys, summaries, statuses, fix versions, resolutions, issue links, and evidence change history. When available, the Rovo action uses the displayed author name and timestamp from relevant Jira history entries. The app does not store those names or history entries. Baseline values retained in Forge are listed above. Issues the user cannot access are shown only as "unavailable", with no details.

## Issue links

When a user explicitly approves linking selected evidence, the app creates the chosen Jira issue links with that user's Jira permissions. Jira stores the links.

## Jira filter status

For an opted-in review, the app can use its Jira permissions after an event to check issue links, status, fix versions, and resolution. This check updates the generic Jira filter status and retrieves no issue summaries, descriptions, or change history. The status can reflect evidence that some viewers of this review cannot open.

If a reviewer enables Jira filter visibility when recording a baseline, the app stores a status value on the Jira review issue. Detected evidence changes update that value. The property contains only the generic review status and is available to people who can browse the review issue. It contains no evidence names, descriptions, history, or author information. The app removes the property when the reviewer clears the baseline or saves a baseline with visibility turned off. A property still present after uninstall remains in Jira.

## Comments

The app posts a comment to Jira only when a user writes or reviews the text, checks the approval box, and selects "Post approved comment". The comment is posted as that user and is stored by Jira, not by the app.

## Rovo

If Rovo is enabled on your site, the Release Recheck agent uses a read-only action that returns the comparison described above to Rovo. Rovo is an Atlassian service; its processing is governed by Atlassian's own terms and privacy policy. The agent cannot post comments.

## Logs

The app writes operational logs to Atlassian's Forge logging service. These logs contain only outcome labels and counts (for example, how many evidence items were checked). They do not contain issue IDs, account IDs, titles, or comment text.

## Data retention and deletion

Stored data remains in Forge app storage while the app is installed. Users can replace or clear a baseline at any time from the panel. Change markers expire automatically after 30 days. When the app is uninstalled, its Forge app storage is handled according to Atlassian's Forge data retention rules.

## Sharing

The app does not sell, share, or transfer data to any third party.

## Contact

Questions about this policy: hyeonsu1013@gmail.com

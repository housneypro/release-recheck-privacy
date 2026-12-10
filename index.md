# Release Recheck — Privacy Policy

_Last updated: December 11, 2026_

Release Recheck ("the app") is a Forge app for Jira Cloud built by Housney. This policy explains what data the app handles and how.

## Summary

- The app runs entirely on Atlassian Forge infrastructure.
- It does **not** send any data to servers outside Atlassian.
- It stores only Jira issue IDs, workflow status values, and timestamps in Forge app storage.
- It does not store issue titles, descriptions, comment text, attachments, or user account information.

## What the app stores

When a user records a review baseline, the app saves the following in Forge app storage (Atlassian-hosted key-value storage scoped to your site and this app):

| Data | Purpose |
| --- | --- |
| Jira issue ID of the review issue | Identify which review the baseline belongs to |
| Jira issue IDs of the selected evidence issues | Know which issues to compare later |
| Workflow status ID and status name of each evidence issue at the time of the review | Detect status changes after the review |
| Time the baseline was recorded and an internal version identifier | Show when the review was confirmed and prevent outdated updates |
| Time the app last detected a status or link change on an evidence issue | Show the "Recheck needed" badge (automatically deleted after 30 days) |

## What the app reads but does not store

To show the panel and answer Rovo questions, the app reads issue keys, summaries, statuses, and issue links from Jira **with the permissions of the signed-in user**. This information is shown to that user only and is not saved by the app. Issues the user cannot access are shown only as "unavailable", with no details.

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

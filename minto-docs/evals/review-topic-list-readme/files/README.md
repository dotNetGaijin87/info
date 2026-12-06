# snyk-ignore-sync

## Overview

This document describes snyk-ignore-sync, a tool developed by the AppSec team. It covers the background, architecture, installation, configuration, usage, troubleshooting and frequently asked questions.

## Background

In 2023 we started using Snyk for dependency scanning. At first every team managed their own ignores in .snyk files in their repositories. In 2024 we added the Snyk GitHub integration for 120 repositories, and in 2025 the CLI integration in Jenkins for another 60. Over time, ignores started to be stored in different places: some in .snyk files, some in the Snyk UI, and some in both. This led to several problems. An audit in Q3 2026 found that 35% of ignores had no reason and 20% had expired without anyone noticing.

## Architecture

The tool consists of several components. The collector reads .snyk files from all repositories through the GitHub API. The policy store is a YAML file in the appsec-policy repo. The sync job runs nightly in Jenkins and pushes the policy to the Snyk org through the Snyk API. The reporter sends a weekly Slack summary to #appsec.

## Installation

Teams don't need to install anything. The sync job runs centrally.

## Configuration

Ignores are defined in appsec-policy/ignores.yaml. Each ignore needs: id (Snyk issue ID), path, reason, expires (max 90 days), owner. Pull requests to appsec-policy need approval from AppSec.

## Usage

To add an ignore, open a PR to appsec-policy. To see current ignores, look at ignores.yaml or the Snyk UI.

## Troubleshooting

- My ignore doesn't show up in Snyk: the sync runs nightly, wait until the next day.
- The sync job failed: check the Jenkins job appsec/ignore-sync.
- My PR was rejected: the reason field is probably missing or too vague.
- The ignore disappeared: it probably expired.

## FAQ

**Do we still use .snyk files?** No. From 1 March 2027, the sync job will remove ignores that exist only in .snyk files, so builds may start failing if your repo relies on them. Please move your ignores to appsec-policy before then.

**Why was this tool created?** See Background.

**Who do I ask?** #appsec on Slack.

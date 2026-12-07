![Sigil Factory: tag a work item, get a pull request](images/banner.png)

Sigil Factory is a software factory for Azure DevOps. A service watches work items for `factory:*` tags, runs a Claude agent for each stage of the work, writes the results back as comments, branches and pull requests, and has a dashboard for jobs, costs, transcripts and settings.

<picture><source media="(prefers-color-scheme: dark)" srcset="https://github.com/Sigil-Suite/sigil-factory/wiki/images/jobs-dark.png"><img alt="The dashboard's Jobs screen: today's counts and spend, and each job with its work item, stage and status" src="images/jobs.png"></picture>

New here? Start with [Installing](Installing), then [Setting up and troubleshooting](Setting-up-and-troubleshooting).

## Getting started

- [Installing](Installing): The ways to install, and which playbook to follow
- [Linux and WSL2](Linux-and-WSL2): Linux and WSL2: install, run, upgrade, back up, remove
- [macOS](macOS): macOS: the same
- [Windows](Windows): Windows: the same
- [Setting up and troubleshooting](Setting-up-and-troubleshooting): First sign-in, configuring, troubleshooting; the same on every platform
- [Validating the factory](Validating-the-factory): Validating the factory with the reference suite, and keeping the evidence

## Using the factory

- [Using the factory](Using-the-factory): Tags, stages, plan approval, limits and the other rules for what runs
- [Plans as work items](Plans-as-work-items): Plans as work items: adding the Plan type to a process, approving a plan, the Task fallback
- [The work item skill](The-work-item-skill): The Claude skill that writes and checks work items for the factory and explains its tags: installing it, using it, keeping it in step with the docs
- [The Claude Code plugin](The-Claude-Code-plugin): The Claude Code plugin that carries the skill, and its marketplace: installing and updating it, where it is, publishing it at a release
- [The dashboard](The-dashboard): The screens, users and roles, sensitive changes, the audit log
- [Settings](Settings): Every setting a project or repo can set differently: what it takes, where it is changed, what it records
- [Notifications and webhooks](Notifications-and-webhooks): Slack and Teams notifications, Azure DevOps webhooks
- [The admin command](The-admin-command): Configuring from a terminal, and every command

## Reference

- [Dashboard API](Dashboard-API): The dashboard's HTTP API
- [Live checks](Live-checks): What the live checks against the real services have verified, and when

## Changing the factory

The guides for developers are in the repository: [testing.md](https://github.com/Sigil-Suite/sigil-factory/blob/main/docs/testing.md), [internals.md](https://github.com/Sigil-Suite/sigil-factory/blob/main/docs/internals.md), [publishing.md](https://github.com/Sigil-Suite/sigil-factory/blob/main/docs/publishing.md), and [CONTRIBUTING.md](https://github.com/Sigil-Suite/sigil-factory/blob/main/CONTRIBUTING.md).

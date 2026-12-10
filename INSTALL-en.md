[راهنمای فارسی](INSTALL.md) · [English overview](README-en.md)

# Install NEXUM v0.5

## Requirements

Use a host that supports folder-based [Agent Skills](https://agentskills.io/specification), explicit skill invocation and local references. The package has no project runtime, package dependencies, startup service or API key of its own. The host may require its own sign-in or model connection.

## Codex

1. Download [NEXUM-v0.5-Skill.zip](releases/NEXUM-v0.5-Skill.zip) and extract it. Keep the folder `nexum-software-delivery-acceptance` intact, including `SKILL.md` and `references/`.
2. Copy that folder into the workspace's `.agents/skills/` or your user-home `.agents/skills/`. On Windows the user location is `%USERPROFILE%\.agents\skills\`. Do not leave two versions of the same Skill active in a single workspace.
3. Open a new Codex session for that workspace (restart if the host does not pick up the new folder). In a host supporting explicit invocation, call `$nexum-software-delivery-acceptance`.

See [Codex Skills documentation](https://developers.openai.com/codex/skills) for host-specific setup. Other hosts may use a different folder or import flow. This package does not claim native import in every ChatGPT interface.

## First check

```text
$nexum-software-delivery-acceptance
بتا تحویل شده و شرط قسط بتا فقط تحویل است. پرداخت مانده به پذیرش
نهایی وابسته است و آزمون یکپارچه مردود شده. وضعیت دو قسط، مدارک
لازم و یک اصلاح قابل درج را جدا بنویس.
```

Look for two separate milestone outcomes and a distinction between entitlement and payment. The result should not convert beta delivery into product acceptance or assume that either amount has been paid.

For a confidential document, first verify both your authorization to use it and the host's data-handling settings.

# Maintainer reference

User documentation starts with [Quick setup](https://github.com/Alshival-Ai/neural-labs/wiki/Home) and the
[guide directory](https://github.com/Alshival-Ai/neural-labs/wiki/navigation). This page holds implementation history,
project planning, and documentation maintenance.

## Maintain the documentation

Edit the task guide when behavior changes. Add an architecture decision when a
trust boundary or significant design choice changes; avoid a new ADR for a
routine UI adjustment or bug fix. Keep dated validation evidence in a release
or upgrade record. Readers should not need an ADR to complete a user task.

- [Publishing the wiki](https://github.com/Alshival-Ai/neural-labs/wiki/wiki-publishing)
- [Documentation audit and follow-ups](https://github.com/Alshival-Ai/neural-labs/wiki/documentation-audit)
- [Release history](https://github.com/Alshival-Ai/neural-labs/wiki/release-history)
- [Roadmap](https://github.com/Alshival-Ai/neural-labs/wiki/roadmap) and [work tracker](https://github.com/Alshival-Ai/neural-labs/wiki/tracker)
- [Web frontend development](https://github.com/Alshival-Ai/neural-labs/wiki/web-frontend)

## Historical and future references

- [Retired Editor](https://github.com/Alshival-Ai/neural-labs/wiki/editor): VS Code is the current source editor.
- [Standalone web deployment transition](https://github.com/Alshival-Ai/neural-labs/wiki/web-deployment): use Compose for new deployments.
- [Future public MCP](https://github.com/Alshival-Ai/neural-labs/wiki/mcp-entra-oauth): not exposed by the supported stack.
- [Site-generation workflow history](https://github.com/Alshival-Ai/neural-labs/wiki/reference-site-generation-history): optional workflow and deployment notes, separated from general Automations help.

## Architecture decision history

These records explain why decisions were made. Their dates, original UI names,
and superseded implementation details remain historical. The **Current guide**
column below is the source for present-day instructions. “Accepted” records can
contain details amended by later records; it does not mean every original
sentence still describes the current runtime.

We retain the records and their URLs for security/design traceability. In
particular, shared workspace trust, ingress authorization, credential ownership,
and media isolation remain useful decisions even after the UI changes.

Known amendments: 0002's admin console moved into the desktop in 0004; 0003's
shared chat/account and permanent-delete behavior was amended by later privacy,
account, and Files work; 0006's authoring restrictions were superseded by 0011;
0013's Team account routing was amended by 0023; 0023's runtime replacement and
API-key text-account decisions were superseded by 0028 and 0032; 0033's September
12 amendment permits member manual AI runs while schedule management stays admin-only.

### Deployment and access

| Decision record | Current guide |
|---|---|
| [ADR 0001: Containerize application services behind loopback ingress](https://github.com/Alshival-Ai/neural-labs/wiki/adr-0001-loopback-web-ingress) | [Deploy your Neural Labs instance](https://github.com/Alshival-Ai/neural-labs/wiki/container-deployment) |
| [ADR 0002: Embed the control-plane console](https://github.com/Alshival-Ai/neural-labs/wiki/adr-0002-embedded-control-plane-console) | [Authentication and administrator model](https://github.com/Alshival-Ai/neural-labs/wiki/authentication) |
| [ADR 0003: Use one shared developer workspace](https://github.com/Alshival-Ai/neural-labs/wiki/adr-0003-shared-developer-workspace) | [Sharing and privacy](https://github.com/Alshival-Ai/neural-labs/wiki/sharing-and-privacy) |
| [ADR 0004: Move administrator settings into the workspace desktop](https://github.com/Alshival-Ai/neural-labs/wiki/adr-0004-desktop-admin-settings) | [Settings](https://github.com/Alshival-Ai/neural-labs/wiki/desktop-settings) |
| [ADR 0009: Run provider MCP inside the trusted shared workspace](https://github.com/Alshival-Ai/neural-labs/wiki/adr-0009-workspace-local-provider-mcp) | [Workspace-local provider MCP](https://github.com/Alshival-Ai/neural-labs/wiki/workspace-provider-mcp) |
| [ADR 0014: Microsoft-bootstrapped passkeys](https://github.com/Alshival-Ai/neural-labs/wiki/adr-0014-microsoft-bootstrapped-passkeys) | [Passkeys](https://github.com/Alshival-Ai/neural-labs/wiki/passkeys) |

### AI accounts and conversations

| Decision record | Current guide |
|---|---|
| [ADR 0007: Make Alshival conversations private by default](https://github.com/Alshival-Ai/neural-labs/wiki/adr-0007-private-neura-sessions) | [Alshival desktop app](https://github.com/Alshival-Ai/neural-labs/wiki/neura) |
| [ADR 0008: Store Team Chats as explicit control-plane channels](https://github.com/Alshival-Ai/neural-labs/wiki/adr-0008-explicit-team-chat-channels) | [Team Chats](https://github.com/Alshival-Ai/neural-labs/wiki/team-chats) |
| [ADR 0013: Bind interactive Alshival to personal OpenAI accounts](https://github.com/Alshival-Ai/neural-labs/wiki/adr-0013-personal-neura-openai-accounts) | [AI accounts and models](https://github.com/Alshival-Ai/neural-labs/wiki/ai-accounts) |
| [ADR 0018: Relay generated Alshival media with short-lived capabilities](https://github.com/Alshival-Ai/neural-labs/wiki/adr-0018-private-neura-generated-media) | [Alshival desktop app](https://github.com/Alshival-Ai/neural-labs/wiki/neura) |
| [ADR 0019: Scope Alshival voice by private and team chat boundaries](https://github.com/Alshival-Ai/neural-labs/wiki/adr-0019-neura-openai-voice) | [AI accounts and models](https://github.com/Alshival-Ai/neural-labs/wiki/ai-accounts) |
| [ADR 0020: Isolated managed browser for Alshival QA](https://github.com/Alshival-Ai/neural-labs/wiki/adr-0020-neura-managed-browser) | [Alshival desktop app](https://github.com/Alshival-Ai/neural-labs/wiki/neura) |
| [ADR 0023: Scoped model connections and versioned workload defaults](https://github.com/Alshival-Ai/neural-labs/wiki/adr-0023-model-provider-policies) | [AI accounts and models](https://github.com/Alshival-Ai/neural-labs/wiki/ai-accounts) |
| [ADR 0026: Explicitly save chat attachments into the shared workspace](https://github.com/Alshival-Ai/neural-labs/wiki/adr-0026-chat-attachment-workspace-saves) | [Files desktop app](https://github.com/Alshival-Ai/neural-labs/wiki/files) |
| [ADR 0028: Unmodified upstream OpenClaw runtime](https://github.com/Alshival-Ai/neural-labs/wiki/adr-0028-upstream-openclaw-boundary) | [Updating the OpenClaw runtime](https://github.com/Alshival-Ai/neural-labs/wiki/openclaw-upgrades) |
| [ADR 0032: Restrict the workspace OpenAI API key to audio](https://github.com/Alshival-Ai/neural-labs/wiki/adr-0032-audio-only-workspace-api-key) | [AI accounts and models](https://github.com/Alshival-Ai/neural-labs/wiki/ai-accounts) |

### Files, terminals, and desktop

| Decision record | Current guide |
|---|---|
| [ADR 0010: Embed code-server in the authenticated desktop](https://github.com/Alshival-Ai/neural-labs/wiki/adr-0010-embedded-vscode) | [VS Code desktop app](https://github.com/Alshival-Ai/neural-labs/wiki/vscode) |
| [ADR 0015: WebRTC Team Terminal voice](https://github.com/Alshival-Ai/neural-labs/wiki/adr-0015-team-terminal-webrtc-voice) | [Terminal desktop app](https://github.com/Alshival-Ai/neural-labs/wiki/terminal) |
| [ADR 0016: Scope Team Chat terminals to channel membership](https://github.com/Alshival-Ai/neural-labs/wiki/adr-0016-team-chat-scoped-terminals) | [Terminal desktop app](https://github.com/Alshival-Ai/neural-labs/wiki/terminal) |
| [ADR 0017: Launch static-site previews inside the authenticated desktop](https://github.com/Alshival-Ai/neural-labs/wiki/adr-0017-private-desktop-site-previews) | [Files desktop app](https://github.com/Alshival-Ai/neural-labs/wiki/files) |
| [ADR 0021: Recoverable Files operations and isolated image editing](https://github.com/Alshival-Ai/neural-labs/wiki/adr-0021-files-explorer-image-editor) | [Files desktop app](https://github.com/Alshival-Ai/neural-labs/wiki/files) |
| [ADR 0025: Alshival participation in interactive terminals](https://github.com/Alshival-Ai/neural-labs/wiki/adr-0025-neura-terminal-participation) | [Terminal desktop app](https://github.com/Alshival-Ai/neural-labs/wiki/terminal) |
| [ADR 0027: Team Terminal GIF reactions and browser media access](https://github.com/Alshival-Ai/neural-labs/wiki/adr-0027-team-terminal-reactions) | [Terminal desktop app](https://github.com/Alshival-Ai/neural-labs/wiki/terminal) |

### Skills, automations, and integrations

| Decision record | Current guide |
|---|---|
| [ADR 0005: Give the desktop Automations app a dedicated admin ingress](https://github.com/Alshival-Ai/neural-labs/wiki/adr-0005-admin-gated-automations-ingress) | [Run and manage automations](https://github.com/Alshival-Ai/neural-labs/wiki/automations) |
| [ADR 0006: Split Skills reads from administrator mutations](https://github.com/Alshival-Ai/neural-labs/wiki/adr-0006-skills-permission-split) | [Skills and graphical builder](https://github.com/Alshival-Ai/neural-labs/wiki/skills) |
| [ADR 0011: Direct personal and team skills](https://github.com/Alshival-Ai/neural-labs/wiki/adr-0011-direct-personal-and-team-skills) | [Skills and graphical builder](https://github.com/Alshival-Ai/neural-labs/wiki/skills) |
| [ADR 0012: Collaborative skill builder and automation read model](https://github.com/Alshival-Ai/neural-labs/wiki/adr-0012-collaborative-skill-builder-and-automation-read-model) | [Skills and graphical builder](https://github.com/Alshival-Ai/neural-labs/wiki/skills) |
| [ADR 0022: Private profile phone verification](https://github.com/Alshival-Ai/neural-labs/wiki/adr-0022-profile-phone-verification) | [Settings](https://github.com/Alshival-Ai/neural-labs/wiki/desktop-settings) |
| [ADR 0024: Global Twilio SMS/MMS channel](https://github.com/Alshival-Ai/neural-labs/wiki/adr-0024-twilio-sms-channel) | [Settings](https://github.com/Alshival-Ai/neural-labs/wiki/desktop-settings) |
| [ADR 0029: Settings-managed provider credentials](https://github.com/Alshival-Ai/neural-labs/wiki/adr-0029-settings-provider-credentials) | [Workspace-local provider MCP](https://github.com/Alshival-Ai/neural-labs/wiki/workspace-provider-mcp) |
| [ADR 0030: Preference-aware automation notifications](https://github.com/Alshival-Ai/neural-labs/wiki/adr-0030-automation-notification-subscriptions) | [Run and manage automations](https://github.com/Alshival-Ai/neural-labs/wiki/automations) |
| [ADR 0031: Authorized saved-item context actions](https://github.com/Alshival-Ai/neural-labs/wiki/adr-0031-skill-context-actions) | [Skills and graphical builder](https://github.com/Alshival-Ai/neural-labs/wiki/skills) |
| [ADR 0033: Personal accounts for manual automation runs](https://github.com/Alshival-Ai/neural-labs/wiki/adr-0033-personal-manual-automation-runs) | [Run and manage automations](https://github.com/Alshival-Ai/neural-labs/wiki/automations) |
| [ADR 0034: Owner-scoped Claude connections](https://github.com/Alshival-Ai/neural-labs/wiki/adr-0034-claude-account-connections) | [AI accounts and models](https://github.com/Alshival-Ai/neural-labs/wiki/ai-accounts) |

- [ADR 0045: Workspace communications](https://github.com/Alshival-Ai/neural-labs/wiki/adr-0045-workspace-communications)

- [ADR 0046: Native automation completion](https://github.com/Alshival-Ai/neural-labs/wiki/adr-0046-native-automation-completion)

- [ADR 0048: Conversation-bound live voice](https://github.com/Alshival-Ai/neural-labs/wiki/adr-0048-delegated-live-voice)

- [ADR 0050: Shared project tools](https://github.com/Alshival-Ai/neural-labs/wiki/adr-0050-shared-project-tools)

- [ADR 0052: Optional Codex terminal sign-in sharing](https://github.com/Alshival-Ai/neural-labs/wiki/adr-0052-optional-codex-terminal-auth)

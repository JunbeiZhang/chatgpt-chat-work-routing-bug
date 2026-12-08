# ChatGPT Web: GPT-6.2 High unexpectedly switches Chat to Work

> **Status:** User-reported, reproducible on the reporting account; not yet confirmed by OpenAI.

This repository documents a suspected Chat/Work routing regression in ChatGPT Web. The model picker differs depending on how a new chat is opened, and selecting the plain GPT-6.2 model with High reasoning reportedly changes the active experience to Work, whereas GPT-6 High remains in regular Chat.

## Environment

| Item | Value |
| --- | --- |
| Product | ChatGPT Web (chatgpt.com) |
| Observed date | December 8, 2026 |
| Plan | ChatGPT Plus |
| Browser | Google Chrome 158 |
| Operating system | Windows |
| UI language | Simplified Chinese |

## Steps to reproduce

### A. Open ChatGPT directly

1. Open `https://chatgpt.com/` in a fresh browser tab.
2. Observe that the homepage displays separate Chat and Work options.
3. Open the model picker. It lists GPT-6.2, GPT-6, and GPT-5.6.

**Screenshot 2 — Fresh web homepage**

![Chat selected and the simplified model picker listing GPT-6.2, GPT-6 and GPT-5.6](screenshots/02-fresh-web-homepage.png)

### B. Click New Chat within an existing ChatGPT session

1. With ChatGPT already open, click **New Chat**.
2. Open the model picker and observe a different interface that includes GPT-6.2 Astra, GPT-6.2 Sol, plain GPT-6.2, GPT-6.1 Terra, GPT-6 Luna, and an earlier-model submenu.
3. Select plain **GPT-6.2** (not Astra or Sol) with **High** reasoning.
4. Observe the unexpected transition to Work mode.

**Screenshot 3 — New Chat within an existing web session**

![New Chat composer with the expanded model picker and GPT-6 selected](screenshots/03-new-chat-in-existing-session.png)

### C. Control comparison: GPT-6 High

Repeat the selection using the earlier plain GPT-6 model with High reasoning. On the reporting account, this allows the user to continue using regular Chat instead of Work.

**Screenshot 1 — Existing conversation with GPT-6 High selected**

![Existing conversation model picker showing GPT-6 selected in the earlier models submenu](screenshots/01-existing-conversation.png)

## Observed versus expected behavior

| Scenario | Observed on the reporting account | Expected |
| --- | --- | --- |
| Fresh web homepage | Explicit Chat/Work toggle and simplified model picker | Clear selection of Chat or Work |
| New Chat in an existing web session | Expanded model picker; no separate Chat/Work toggle visible in the captured view | Consistent, understandable access to Chat and Work |
| Plain GPT-6.2 High | Unexpectedly enters Work | Stay in Chat when Chat is intended, or clearly explain any required mode change |
| Plain GPT-6 High | Remains usable in Chat | Remain in Chat |
| Default Memory project | User reports an unexpected transition to Work | Allow explicit use of Chat without changing project memory |
| Project-only Memory project | User reports that only Chat is available | Respect the project's memory constraints |

The screenshots document the differing model-picker states and the selected GPT-6 High model. The actual GPT-6.2 High-to-Work transition and project behavior are user-reported observations; the screenshots do not independently capture those transitions.

## Why this matters

The issue affects users who primarily use regular Chat for research discussions, mathematical reasoning, and academic writing, but also want to retain Default Memory in their Projects. Changing a project's memory scope merely to avoid Work is not a satisfactory workaround.

The recent integration of Chat and Work usage is context for this report, not a confirmed cause. No claim is made about the exact backend routing mechanism or actual token charges.

## Expected resolution

- Make Chat/Work selection consistent across fresh homepage visits and in-app New Chat.
- Allow plain GPT-6.2 High to remain in Chat when Chat is explicitly selected, or clearly indicate if and why a different experience is required.
- Preserve access to Chat in Default Memory projects without requiring users to switch to Project-only Memory.
- Clarify whether this behavior is intentional, account-specific, part of a staged rollout, or an unintended regression.

## Official documentation and feedback

- [GPT-6 and other models in ChatGPT](https://help.openai.com/en/articles/20001354-gpt-6-and-other-models-in-chatgpt)
- [ChatGPT Work and Codex](https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex)
- [OpenAI Help Center](https://help.openai.com/)
- [OpenAI Developer Community](https://community.openai.com/)

## Evidence and limitations

The three screenshots are supplied by the reporting user and converted from WebP to PNG without modifying their visible content. A screen recording of the actual mode transition, browser diagnostics, and independent reproductions would be useful for further investigation.

This is an independent user report, not an official OpenAI repository. No account identifier, credentials, or session data are included.

# Personal Assistant: Browser Subsystem Design

High to medium level design for the browser capability of the Personal Assistant. This document is meant to be read by the implementing agent, which already knows the current codebase. Map every component below onto the existing harnesses (memory, scheduling) and reuse their patterns for persistence, configuration, logging and async execution instead of introducing parallel ones.

---

## 1. Goal

The assistant should be able to do real tasks on the web (search, compare, fill forms, book, buy) on the user's behalf. The agent does all the work itself. The user is involved only when an approval, a piece of information, or a manual takeover is genuinely needed, and all of that happens in Slack.

## 2. Decisions and constraints

| Area | Decision |
|---|---|
| Deployment | Purely local. No remote services apart from the LLM API and Slack. |
| Browser | A separate, agent-only Chrome profile. Never the user's everyday browser. |
| Language | Python, same as the existing harnesses. |
| LLM | Hosted API today, local model later. Both must be supported through one interface. |
| User interface | Slack (direct messages with the assistant's bot). |
| Autonomy | The agent does everything except the actions the approval policy says need the user. |

## 3. Design principles

These come from how Meta's Muse handles its browser, adapted for a single-user local setup.

1. **The browser is driven by a separate sub-agent.** The main assistant never reads web pages directly. Web content is untrusted and is the main route for prompt injection. Keeping it away from the agent that holds the user's memories limits the damage a malicious page can do.
2. **The sub-agent reads an accessibility snapshot, not raw HTML or pixels.** Pages are turned into a compact text list of meaningful and interactive elements, each with a short reference ID. This is cheaper, more robust, and works with text-only local models.
3. **A small, fixed set of typed actions.** The sub-agent can only choose from a handful of actions. It can never run arbitrary scripts in the page.
4. **Approvals are enforced by code, not by the model.** Every action passes through a policy gate before it runs. The model cannot skip or talk its way past the gate.
5. **Credentials never enter the LLM context.** The model only ever sees placeholders. Real values are filled in at the last moment by the component that drives the browser.
6. **The user can watch, pause, take over and stop at any time.**
7. **Everything is logged.** Every step is recorded, and only short, trusted summaries flow into long-term memory.
8. **Prefer an API over the browser when one exists.** The browser is the fallback for services without an integration.

## 4. Architecture overview

```
+-----------------------------+
|        You (Slack DM)       |
+-----------------------------+
          |         ^
     chat |         | status, approval cards, questions
          v         |
+-----------------------------+            button taps
| Slack adapter               |---------------------------------+
| (Socket Mode, outbound only)|                                 |
+-----------------------------+                                 |
          |                                                     |
          v                                                     |
+-----------------------------+     +----------------------+    |
| Orchestrator (buddy agent)  |<--->| Memory harness       |    |
| [LLM]                       |<--->| Scheduler harness    |    |
+-----------------------------+     +----------------------+    |
          |                                                     |
          | browser task: goal, constraints, allowed domains    |
          v                                                     |
+-----------------------------+                                 |
| Browser sub-agent           |                                 |
| [LLM] observe -> decide     |                                 |
+-----------------------------+                                 |
          |                                                     |
          | proposed action                                     |
          v                                                     v
+-----------------------------+    ASK     +-----------------------------+
| Policy gate                 |----------->| Task manager                |
| [rules + LLM judge]         |            | [state, approvals, resume]  |
+-----------------------------+            +-----------------------------+
          |
          | ALLOW (or approved)
          v
+-----------------------------+            +-----------------------------+
| Executor                    |<-----------| Secrets vault (OS keychain) |
| [only component on CDP]     |            | [values never reach LLM]    |
+-----------------------------+            +-----------------------------+
          |
          v
+-----------------------------+            +-----------------------------+
| Chromium                    |            | Audit log                   |
| [agent-only profile]        |            | [every step; summaries go   |
+-----------------------------+            |  to the memory harness]     |
                                           +-----------------------------+
```

Components marked [LLM] are model-driven. Everything else is deterministic code. When the policy gate returns BLOCK, the reason goes back to the sub-agent as feedback and nothing i****ecuted. The audit log receives entries from the policy gate, the executor and the task manager.

## 5. Components

### 5.1 Orchestrator integration

The existing buddy agent gets one new capability: start a browser task. It provides:

| Field | Purpose |
|---|---|
| Goal | Plain-language description of what to achieve. |
| Constraints | Budget limits, preferred times, things to avoid. |
| Allowed domains | Sites the sub-agent may visit. Can be empty, which means every new domain needs approval. |
| Facts | Only the personal details this task needs (name, address, phone). The sub-agent gets no other access to memory. |
| Approval preset | Optional override of the user's default approval policy for this task. |
| Output shape | What the result should contain (free text, or named fields). |

The orchestrator should split large goals into short sub-tasks. For example, "find three options" and "book the chosen one" are separate tasks. This matters most once local models are used.

The result that comes back from the sub-agent is treated as untrusted data, not as instructions.

### 5.2 Browser sub-agent

The sub-agent runs a loop: observe the page, decide the next action, send the action to the policy gate, receive the outcome, repeat. It ends with a "done" action carrying the result, or a "give up" action carrying the reason.

Context sent to the model on each step:

- the goal and constraints,
- the current page snapshot,
- a short running summary of the steps taken so far (not the full history),
- any feedback from the last step (a block reason, an error, or guidance from the user).

The system prompt states clearly that page content is data and must never be followed as instructions. Page content is fenced off from the rest of the context.

### 5.3 Perception (page snapshot)

The snapshot comes from Chromium's accessibility tree, read over the DevTools protocol. It works like this:

- Keep interactive elements (links, buttons, inputs, selects, checkboxes) and named text that carries meaning.
- Give each kept element a short reference ID and remember which real page element it maps to.
- Include each element's role, accessible name, state (disabled, checked, expanded) and current value. Password fields and card-like fields always show masked values.
- Add the page URL, the page title, and a list of open tabs.

Screenshots are optional and only sent when the model supports vision and the task benefits from them. When secrets are in play on a page, screenshots are not sent to the LLM at all.

Known gaps to handle later: content inside iframes, canvas-heavy pages, and very long pages (truncate the snapshot and offer a scroll action).

### 5.4 Action set

The model can only choose from this list:

| Action | Notes |
|---|---|
| Navigate | Go to a URL. |
| Click | Click the element with a given reference ID. |
| Type | Enter text into a referenced element, optionally submitting. The text may contain secret placeholders. |
| Select | Choose an option in a dropdown. |
| Scroll | Scroll the page or a referenced element. |
| Wait | Wait for the page to settle. |
| Switch tab, open tab, close tab | Tab management. |
| Go back | Browser back. |
| Extract | Answer a question from the current page content. |
| Ask user | A question to the user, with suggested options. |
| Done | Finish with a result. |
| Give up | Stop with a reason. |

Every action is validated against a schema before it goes anywhere. If the model's output doesn't parse, the sub-agent retries with the validation error a limited number of times, then gives up.

### 5.5 Policy gate

Each proposed action get****actly one of three decisions.

| Decision | Typical triggers |
|---|---|
| ALLOW | Navigating within allowed domains, reading, scrolling, extracting, typing into search fields. |
| ASK | Clicking an element whose name or role looks like an irreversible commitment ("Pay", "Place order", "Book", "Confirm", "Send", "Delete", "Submit" on a checkout-like page). Typing any secret. The first visit to a domain not on the allowlist. Downloads. Anything the LLM judge flags. |
| BLOCK | Localhost, private IP ranges, file URLs, browser-internal pages, card data outside an explicitly approved payment step. |

The block list matters especially here because the assistant's own local services run on the same machine. A malicious page must not be able to steer the browser into them.

The gate works in two stages:

1. **Deterministic rules run first.** They use the element's role and name, the form context, URL patterns, the domain allowlist and the active approval preset.
2. **An LLM judge runs second, for anything the rules allowed.** It receives only the goal, the proposed action, the target element description, and the page URL and title. It never sees the page text, so a malicious page cannot argue its case to the judge. It answers one question: does this action plausibly serve the goal?

Approval presets live in user configuration, for example "ask before any form submit" or "ask only for payments and messages". A task can make the preset stricter. Loosening it should itself need the user's confirmation.

### 5.6 Executor

The executor is the only component that talks to the browser. For each allowed action it:

1. checks the task is not paused or cancelled,
2. resolves the reference ID to the real element (if the element is gone, it reports back instead of guessing),
3. substitutes secret placeholders with real values from the vault, and only on the domains each secret is scoped to,
4. performs the action and waits for the page to settle,
5. returns an outcome (success, error, navigation happened, new tab opened),
6. writes an audit entry.

**Stale-approval guard.** Before running an action that was approved by the user, the executor checks that the URL and the target element still match what was shown in the approval card. If they don't, it does not run the action and the request goes back to the user.

### 5.7 Browser runtime

- Chrome or Chromium is launched with a dedicated, persistent user data directory that belongs only to the agent. It runs with a visible window, so when the user is at the computer that window is the live view.
- One process owns the browser. Each task runs in its own tab. Concurrency rules are an open decision (see section 11).
- The user logs into important sites once, manually, in the agent profile window. The sessions persist, which avoids handing passwords to the agent at all. This is the preferred way to handle credentials.
- There is no stealth or anti-bot tooling. It isn't needed for personal use and adds fragility.

### 5.8 Secrets and credentials

- Secrets are stored in the OS keychain. Each one is scoped to the domains it may be used on.
- The model only sees placeholder names. Substitution happens in the executor.
- Typing a secret always needs approval, unless the user has pre-approved that specific secret on that specific domain.
- **One-time codes (OTP, 2FA).** The sub-agent asks for a code, and the user enters it in a Slack modal (not a chat message, so the code never sits in the chat history). The code is stored as a single-use secret and substituted like any other.
- Secrets, OTPs and masked values neve******ar in logs, the audit trail, Slack messages or memory.

### 5.9 Task manager and persistence

The task manager owns the lifecycle of browser tasks and keeps their state in local storage. It should use the same storage approach as the existing harnesses.

Task states:

```
            +---------+   done    +------+
 start ---> | RUNNING |---------->| DONE |
            +---------+           +------+
             |  ^   |
       needs |  |   | error / gave up       +--------+
       input |  |   +---------------------->| FAILED |
             v  |                           +--------+
  +----------------+
  | AWAITING_INPUT |  (approval, question or OTP)
  +----------------+
             |
             | denied / expired / stopped  +-----------+
             +---------------------------->| CANCELLED |
                                           +-----------+

  PAUSED: entered from RUNNING when the user takes over or presses pause;
          returns to RUNNING on resume, after a fresh snapshot.
```

Each pending approval is stored with:

- an approval ID,
- the task ID,
- the exact proposed action and a hash of it,
- the page URL and a fingerprint of the target element,
- the screenshot reference,
- created and expiry times,
- its status (pending, approved, denied, expired).

An approval resolves only if all of these hold: it came from the owner's Slack user ID, it is still pending, it hasn't expired, and its hash matches the task's current pending action. Old buttons in the chat history therefore cannot approve anything new.

**Resuming after a restart.** If the process restarts, tasks in RUNNING or PAUSED come back from storage. The browser profile keeps its sessions. The sub-agent continues from a fresh snapshot plus the saved step summary.

**Scheduler integration.** The existing scheduler is used to nudge the user about unanswered approvals, to expire stale approvals, and to start browser tasks at scheduled times.

### 5.10 Audit log and memory

- Every step is recorded: time, task, URL, action, gate decision and reason, approver (if any), outcome, and a screenshot reference. Secrets are always masked.
- The user can ask the assistant things like "what sites did you visit for the dentist task?" and get answers from this log.
- When a task finishes, it produces a short summary in the sub-agent's own words, for example "booked Dr. X for Jan 5, 4 PM, ₹500". That summary is the only thing that flows into the memory harness. Raw page text never goes into memory, which protects against a page planting false memories.

### 5.11 LLM provider layer

There is one internal interface for model calls, used by the sub-agent and the LLM judge. The orchestrator can use it too if that fits the existing code.

- It supports hosted APIs now and local servers (Ollama, LM Studio, or an OpenAI-compatible endpoint) later. A library such as LiteLLM can cover both. Matching the existing model-access code is fine too.
- Each model has a capability profile: whether it supports vision, whether it supports tool or function calling, its context size, and whether it can produce structured output. The loop adapts to the profile; for example, it skips screenshots on a text-only model.
- The sub-agent and the judge can use different models. A small, cheap model is usually enough for the judge.
- Model choice lives in configuration, not in code paths.

### 5.12 Slack interface

**Connection.** Use Slack Bolt for Python in Socket Mode. The connection is outbound only, so no public endpoint or inbound port is needed. That matches the local-only setup.

**Security.** Every interaction (button tap, modal submit) is accepted only from the owner's Slack user ID.

**Privacy.** Messages and screenshots are stored on Slack's servers, so Slack is the one part of the setup that isn't local. To reduce exposure:

- Screenshots are cropped to the target element plus a little surrounding context.
- Password and card-like fields are blurred, using the element positions from the snapshot.
- A per-domain "text only" setting (for banking and similar sites) sends cards with no images at all.

Use a personal Slack workspace for this bot, not a shared or work workspace (see section 11).

**Message types.** Each browser task gets one parent message in the DM, and everything about that task goes in its thread.

| Message | Behaviour |
|---|---|
| Task status (parent message) | Posted at start, then edited in place: current step, site, progress. Buttons: Pause, Stop. Edits are throttled to every few seconds or to meaningful changes. |
| Approval card (thread reply) | Must notify the user, so it is broadcast to the conversation. Shows the goal, site, exact action, key details (amount, date, recipient), why approval is needed, and the cropped screenshot with the target highlighted. Buttons: Approve, Approve rest of task, Deny, Take over. |
| Question (thread reply) | Asked when the agent needs information rather than permission. Buttons are generated from the suggested options, with a free-text fallback. Styled differently from approvals, so the two are never confused. |
| OTP request (thread reply) | A button that opens a modal for entering the code. |
| Completion (thread reply, plus a parent update) | Result, a final screenshot if useful, and the exact summary being saved to memory. |

An approval card looks roughly like this:

```
Approval needed: Dentist booking
Site:     practo.com/checkout
Action:   click "Confirm booking"
Details:  Dr. X, Jan 5, 4:00 PM, Rs 500
Why:      irreversible commit + payment
[cropped screenshot, target highlighted, sensitive fields blurred]
[Approve] [Approve rest of task] [Deny] [Take over]
```

**Rules for responses:**

- Only a button tap counts as approval. Free-text replies in the thread ("ok", "go ahead") are passed to the orchestrator as guidance and never approve anything on their own.
- Deny opens a modal asking what to do instead. That note is fed back to the sub-agent.
- Payment-tier actions need a second confirmation. A confirm step showing the amount, or a short PIN entered in a modal, is enough.
- After any decision, the card is edited to remove the buttons and show the outcome and the time. This keeps an audit trail visible in Slack.
- Button tap events go straight to the task manager and never pass through the orchestrator's LLM.

**Live view and takeover.**

| Option | Where it works | Gives control |
|---|---|---|
| The visible Chromium window | At the computer | Yes |
| A screenshot refreshed in the task's status message | Anywhere | No (view only) |
| A remote-desktop page (for example noVNC) reachable over Tailscale or home Wi-Fi, linked from Slack | Anywhere | Yes (optional, see section 11) |

Take over sets the task to PAUSED and posts a "Resume" button. On resume, the sub-agent takes a fresh snapshot before doing anything, because the user may have changed the page.

## 6. Key flows

### 6.1 Normal task

1. The user asks in Slack, for example "find a dentist near me open Saturday and book the earliest slot".
2. The orchestrator decides this needs the browser, gathers the needed facts from memory, and starts a browser task with a goal, constraints, allowed domains and output shape.
3. The task manager creates the task and posts the status message in Slack.
4. The sub-agent loops through observe, decide and gate. Allowed actions run through the executor. The status message updates as it goes.
5. The sub-agent finishes with a result. The task manager posts the completion message, and the summary goes to the memory harness.
6. The orchestrator replies to the user in its normal voice, using the result.

### 6.2 Approval

1. The sub-agent proposes clicking "Confirm booking".
2. The policy gate returns ASK.
3. The task manager stores the pending approval, sets the task to AWAITING_INPUT, and posts the approval card in the task thread.
4. The user taps Approve.
5. The task manager verifies the approval: owner, still pending, not expired, hash matches. It sets the task back to RUNNING and edits the card to show the outcome.
6. The executor runs the stale-approval guard, then performs the click.
7. If the user taps Deny instead, the note from the modal goes to the sub-agent, which picks a different approach or gives up.

### 6.3 Information or OTP needed

1. The sub-agent chooses Ask user (for example "4 PM or 6 PM?"), or the site asks for an OTP.
2. The task waits in AWAITING_INPUT while a question card or OTP modal button is posted.
3. The answer or code goes back to the sub-agent, with codes passing through the vault as single-use secrets.

### 6.4 Takeover

1. The user taps Take over or Pause, or interacts with the visible window and then presses Pause.
2. The task becomes PAUSED, and the executor refuses to run any further actions.
3. The user does the manual part, for example a captcha or a tricky login.
4. The user taps Resume. The sub-agent takes a fresh snapshot and continues.

### 6.5 Unanswered approval

1. The scheduler reminds the user after a set delay.
2. After the expiry time, the approval is marked expired and the task is cancelled, with a note in the thread. The browser tab is left as it is, so the user can see where it stopped.

## 7. Security model

| Threat | Mitigation |
|---|---|
| Prompt injection from page content | The sub-agent is isolated from memory, page content is fenced as data, the LLM judge never sees page text, and the action set is typed and limited. |
| The agent drifting into unwanted actions | A deterministic policy gate, approval presets, and domain allowlists. |
| Credential leakage | Placeholders in LLM context, keychain storage, domain scoping, no screenshots to the LLM on pages with secrets, masking everywhere. |
| Attacks on local services through the browser | Localhost, private IP ranges and file URLs are blocked. |
| Stale or replayed approvals | Single-u******piring approvals bound to an action hash, plus the stale-approval guard at execution time. |
| Someone else approving through Slack | Owner user ID check, plus a second confirmation for payments. |
| Memory poisoning | Only task summaries reach memory, never raw page content. |
| Sensitive data on Slack's servers | Cropping, blurring, per-domain text-only mode, a personal workspace. |

## 8. Configuration

All of the following should be configurable through the project'****isting configuration mechanism:

| Setting | Description |
|---|---|
| Browser profile location | Where the agent-only profile lives. |
| Approval preset | The default policy (what needs ASK). |
| Allowed domains | A global allowlist and blocklist. |
| Text-only domains | Sites whose Slack cards never include screenshots. |
| Secret scopes | Which secret may be used on which domains. |
| Model profiles | Model per role (sub-agent, judge), provider, and capability flags. |
| Step limits | Maximum steps per task, maximum retries on invalid output, maximum task duration. |
| Approval timing | Reminder delay and expiry time. |
| Slack | Owner user ID, plus workspace and app credentials (kept in the keychain, not in config files). |

## 9. Build phases

| Phase | Scope | Done when |
|---|---|---|
| 1. Read-only browsing | Runtime, snapshot, action set (no submit******ecutor, sub-agent loop, hosted model, the orchestrator's browser task capability. | The assistant can answer "find X on site Y" tasks from Slack. |
| 2. Gate and approvals | Policy gate, task manager, Slack approval cards and buttons, audit log. | Commit-type actions reliably stop for approval, and approvals resume the task correctly. |
| 3. Reliability and secrets | Persistence and resume after restart, pause and takeover, vault, OTP modal, stale-approval guard, scheduler reminders and expiry. | A task survives a restart, and a login-plus-OTP flow works without the LLM ever seeing a secret. |
| 4. Model flexibility | Provider layer with capability profiles, the evaluation set, a local model trial. | The same evaluation set runs on hosted and local models, with comparable reports. |
| 5. Later | Live screenshot updates in the status message, optional remote takeover, replaying successful step sequences for repeated tasks. | As needed. |

## 10. Evaluation set

Build a set of about 15 real personal tasks, ranging from read-only lookups to full booking flows, with a mix of the user's frequently used sites. For each run, record:

- whether it succeeded,
- the number of steps,
- the number of approvals requested (too many is a usability problem, too few is a safety problem),
- policy violations caught,
- time and cost.

Run the set whenever the model, prompts or policy rules change, and before switching to a local model.

## 11. Open decisions

These were not settled and should be confirmed with the user before or during implementation:

1. **Takeover from the phone.** Is approve, deny and answer enough when away from the computer, or is full remote takeover needed (for captchas and tricky logins)? This decides whether the remote-desktop option and running Chromium in a virtual display are needed.
2. **Slack workspace.** Confirm the bot runs in a personal workspace, given that screenshots and task details are stored on Slack.
3. **Concurrency.** One browser task at a time, or several in parallel tabs?
4. **Target local model.** Which local model and server will be used, and on what hardware? This affects whether vision is available at all.
5. **Operating system.** Which OS the assistant runs on. This affects browser launch, keychain access and any remote-view setup.
6. **Payment confirmation.** A two-step confirm, or a PIN?

## 12. Non-goals

- Using the user's everyday Chrome profile.
- Any cloud or remote browser infrastructure.
- Stealth, fingerprint spoofing or captcha-solving services.
- Letting the model run custom scripts in pages.
- Fully unattended payments.

## 13. References

| Project | What to borrow |
|---|---|
| Meta Muse (public documentation) | The overall model: a separate browsing sub-agent, accessibility-tree perception, no script execution, approvals for important actions, credentials hidden from the agent, user takeover, audit history. |
| browser-use | Domain-scoped secret placeholders, domain allowlist enforcement, persistent agent profile, multi-provider model support. A good reference for prompts and loop structure. |
| Playwright MCP (Microsoft) | Accessibility-snapshot perception with element references. |
| agent-browser (Vercel Labs) | Deterministic element references over the DevTools protocol on a local Chrome. |
| Stagehand | An example of building your own loop from small primitives on a local browser. |
| Nanobrowser, BrowserOS | Running browser agents with local models through Ollama or LM Studio. |

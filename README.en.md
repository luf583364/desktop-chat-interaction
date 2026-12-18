# Desktop Chat Interaction

[简体中文](README.md) · [Skill instructions](SKILL.md) · [MIT](LICENSE)

A Codex skill for reviewing and improving desktop web chat. It guides a coding agent through message delivery, text rendering and scroll control to diagnose uneven streaming, layout jumps and lost reading positions.

**Try this interaction.** While an answer is streaming, scroll up two screens to check a citation. As new paragraphs and tables arrive, the line you are reading should stay in place. Select **Jump to latest** to resume following the answer.

## Install

For one project, run this from its root directory.

```sh
git clone https://github.com/luf583364/desktop-chat-interaction.git .agents/skills/desktop-chat-interaction
```

For a personal installation shared across projects, use this command instead.

```sh
git clone https://github.com/luf583364/desktop-chat-interaction.git "$HOME/.agents/skills/desktop-chat-interaction"
```

Open the project in Codex, start a new session and type `$desktop-chat-interaction`. If you have a copy already, check its location before installing another one. You can also [download the ZIP](https://github.com/luf583364/desktop-chat-interaction/archive/refs/heads/main.zip), extract it and rename the folder to `desktop-chat-interaction`. Keep `SKILL.md` directly inside that folder.

## Example prompts

**Start with a read-only review**

```text
$desktop-chat-interaction Trace the desktop chat flow. Sometimes the next chunk
pulls me back to the bottom after I scroll up. Find all code paths that write
the scroll position. Identify triggers, supporting evidence and a minimal fix.
Leave files unchanged.
```

**Improve streaming and verify the result**

```text
$desktop-chat-interaction Improve long answers in this project. Simulate steady,
bursty and intermittent output with synthetic messages. Find out why text
sometimes appears all at once. Keep the message protocol, citations and Stop
control intact. Limit changes to the affected frontend. Verify scrolling up,
jumping to the latest text, switching chats and reduced motion in a browser.
```

## Acceptance checks

| Action | Expected behavior |
| --- | --- |
| Receive text in several chunks | Characters appear in order, emoji stay intact and the final text matches the source. |
| Scroll up, select text or open a citation | The reading position stays stable while incoming content is buffered or rendered. |
| Jump to the latest text | Scrolling catches up smoothly and automatic following resumes. |
| Insert a tall table, formula or chart | The reading column stays within the viewport and the scroll target tracks layout changes. |
| Stop generation and switch chats | Old callbacks cannot write to the new conversation. History appears without replay. |
| Enable reduced motion | Text and scroll positioning update without waiting for animation. |

To isolate latency, measure first content received, first character displayed, transport finished and display caught up. Log timings, sizes and counts only.

## Scope and feedback

The repository contains [Chinese skill instructions](SKILL.md) and [Codex UI metadata](agents/openai.yaml). There are no application runtime dependencies to install. Invoke the skill to guide an agent working with your own framework, styles and test tools.

[Report an issue](https://github.com/luf583364/desktop-chat-interaction/issues) with the browser, viewport size, reproduction steps and expected behavior. Use synthetic messages. Keep private chats, credentials and internal documents out of reports.

Released under the [MIT License](LICENSE).

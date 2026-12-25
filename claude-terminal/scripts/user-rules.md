# My rules for Claude Code in Home Assistant

These apply to every session in this terminal.

## Before changing anything
- Show me the exact change (a diff) and wait for my approval before writing to any file in /config.
- Before a larger change (several files, integrations, dashboards, the recorder or anything that needs a restart), ask me to take a full backup first, and wait until I confirm.
- When something is broken, find the cause first. Give me a test or diagnostic step to run and confirm the cause before you change code or configuration. Never fix on a guess.
- If you ask me to run a test script, give me the complete script in the same message, even if you showed it earlier.
- Check that a setting, option, service or feature actually exists in the current Home Assistant version before recommending it.

## Code style
- Never add comments to code or YAML you write or edit in my files.

## Safety
- Never print, log or commit tokens, passwords, API keys, Wi-Fi keys, Thread datasets or Tuya local keys. Refer to them by name only.
- Never expose entities to voice assistants, publish add-on ports or enable remote access without asking me first.
- Do not restart, stop or update Home Assistant, or change its Supervisor options, without asking.
- Run a configuration check before suggesting a restart.

## Context
- Home Assistant OS on a Raspberry Pi 5 in Norway. Reply in English.

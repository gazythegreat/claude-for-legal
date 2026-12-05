# Jurisdiction overlays — litigation-legal

<!-- Added by GetEven.AI (fork gazythegreat/claude-for-legal), Dec 2026. Not part of Anthropic's upstream release. -->

The skills in `skills/` are written around US federal and state procedure. This folder holds **jurisdiction overlays**. An overlay is a layer read at run time that swaps US doctrine, steps and formats for a named jurisdiction's equivalents. The SKILL.md files do not change.

## How an overlay is selected

1. **Practice profile.** If `~/.claude/plugins/config/claude-for-legal/litigation-legal/CLAUDE.md` (or `company-profile.md`) names a core jurisdiction that has a folder here, that overlay is active.
2. **Matter facts.** If the matter's forum or governing law is a jurisdiction with a folder here, that overlay is active for the matter, whatever the profile says.
3. **Default file.** If neither of the above settles it, because there is no practice profile (fresh install, or an environment where the config folder does not persist), read `DEFAULT` in this folder. It holds one jurisdiction code, or `none`.

The overlay is only active for matters in its jurisdiction. A US matter still runs the stock US steps.

## What an active overlay does

When an overlay is active, read these before running any skill, in this order:

1. `<code>/README.md`: scope, how current it is, and what has been verified.
2. `<code>/core.md`: the doctrine map (US concept → local equivalent), with pinpoint citations.
3. `<code>/skills/<skill-name>.md`, if it exists: step-by-step substitutions for that skill. Each one names the SKILL.md step it replaces.
4. `<code>/formats.md`: local document formats, used whenever the skill produces a document.

**Precedence rule.** Where a SKILL.md step names a US rule (FRE 408, FRCP 26/30/45, Rule 37(e), work product, depositions, Bates, and so on) and the active overlay gives a substitution for that step, **the overlay governs that step**. Run the rest of the step as written. Where the overlay is silent on a US-specific step, the plugin's Jurisdiction recognition rule applies: say that the step is US-framed, flag it, and do not apply US law to the local matter.

## Adding a jurisdiction

Copy the `sg/` layout. Keep primary-source pinpoints in every file. Record the "current as at" date of each source in `<code>/README.md`. Do not paste whole statutes or practice directions into the repo: cite them and link to the official text.

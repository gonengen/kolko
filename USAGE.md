# Using Kolko

## Option 1: Copy or attach one file

Open `KOLKO_COMPLETE.md` and copy its entire contents into your chat, or download it and attach it. Then paste:

```text
Read the complete Kolko document, including every inline reference. Follow the workflow for my request below. Start at the relevant stage and preserve decisions I have already approved. State which implementation and preview tools are actually available. If you cannot read the full document, say so before proceeding.

My request: [describe your object, animation or refinement]
```

This applies the guidance in the conversation. It does not by itself install a persistent skill.

## Option 2: Ask a capable host to save a skill

Attach `KOLKO_COMPLETE.md` and paste:

```text
Create and save a personal skill named Kolko from the complete attached document. Preserve all four stages, all 11 reference documents' knowledge, causal-event rules, motion craft, QA requirements and evidence limits. Use your supported skill-creation workflow. Verify that the saved skill can access all its references. If persistent skill creation is unavailable, tell me and use the instructions only in this conversation. Do not claim installation unless it succeeds.
```

Skill creation and availability vary by host, account and workspace settings.

## Option 3: Install the portable skill in Codex CLI or an IDE environment

Codex supports user skills in `~/.agents/skills/` and project skills in `.agents/skills/`. Copy the **entire** `skills/kolko` directory from this repository into the appropriate location. Do not copy `SKILL.md` without its supporting directories.

For a downloaded repository located in your current directory as `kolko`, the following installs a user-level copy. It refuses to overwrite an existing Kolko installation:

```bash
mkdir -p ~/.agents/skills
if [ -e ~/.agents/skills/kolko ]; then
  echo "Kolko already exists. Review it before replacing anything."
else
  cp -R ./kolko/skills/kolko ~/.agents/skills/kolko
fi
```

Adjust the source directory to where you downloaded the repository. Invoke `$kolko` in a new task. Hosts that expose Skill Installer may also install from the actual published GitHub repository and the path `skills/kolko`; consult that host's current instructions.

Official documentation: https://learn.chatgpt.com/docs/build-skills

## Using a GitHub link

After the repository is public, use the URL of `KOLKO_COMPLETE.md`, ideally its Raw view, when asking an assistant to read Kolko. Ask it to verify it read all included sections. Some chats cannot open URLs, read large documents fully or save skills; attaching the complete file is the fallback.

There is no repository URL embedded here because the public repository has not yet been created. Do not substitute a private skill-detail URL or invent a GitHub destination.

## Example requests

```text
Ideas: I have a two-part coupon. Suggest four distinct, simple animation directions. Do not animate yet.
```

```text
Storyboard: Develop the selected coffee-and-hearts idea into a loop. Show the causal events, lid clearance, particle fade and recovery before implementation.
```

```text
Animation: Use the approved storyboard and the current palette. Keep the illustration iconic. Make the movement energetic and smooth, with a consistent displayed 3px stroke.
```

```text
Polish + QA: Preserve the existing concept. Make each letter recover promptly after its own push, coordinate rotation and translation, and check the loop. State which checks you could actually perform.
```

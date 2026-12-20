# Kolko

**From motion ideas to storyboard, animation and self-QA.**

Kolko is a reusable motion-design workflow for AI assistants. Start with an illustration, a reference, a word or an existing animation. Develop the concept, plan the sequence, implement it with the tools available to you, then review the actual result.

Created by **Gonen Maatuk**, a product designer. The name is a tribute to animators Yaron and Noa.

## Start here

**Without installation:** open [KOLKO_COMPLETE.md](KOLKO_COMPLETE.md), copy its full contents or download the file, and give it to your assistant with a task. The file includes the main instructions and all 11 supporting references. Reading this README alone does not load the workflow.

**With a skill-capable host:** use the complete [skills/kolko](skills/kolko) directory. See [usage and installation](USAGE.md).

For a browser-friendly copy interface, [use the public Kolko page](https://kolko-motion.iridescentcraft2.chatgpt.site/use).

## Four stages, one entry point

| Stage | What it does |
| --- | --- |
| Ideas | Proposes four distinct directions grounded in the object's shape, structure and meaning. |
| Storyboard | Develops the selected direction into poses, beats, causal events, spatial constraints and a loop. |
| Animation | Guides implementation and polish: easing, timing, overlap, pivots, reactions and recovery. |
| Self-QA | Checks the implemented result, repairs authorized defects and reports what was actually verified. |

Enter the stage you need. An approved concept does not need to be brainstormed again just to refine its easing.

## What makes the motion feel considered

- Reactions follow visible events: a color change starts when a panel is fully open, and follows that event when opening is retimed.
- An impulse includes its recovery: pushed letters return promptly, with coordinated translation, rotation and settling.
- Primary, secondary and ambient actions have different roles, amplitudes and phases.
- Material and attachment matter. Rigid details inherit movement; flexible parts may lag.
- A fixed interface stage can stay still when that is the brief. Continuous breathing is an illustration direction, not a rule for every UI.
- Displayed stroke width, palette bindings, contrast, masks and loop boundaries are part of motion quality.
- Organic does not mean slow, and a spring does not require repeated bouncing.

## Examples from development

These are Figma source scenes created during Kolko's development. Viewing depends on the file owner's permissions and Figma support in your environment. They are examples, not exported assets included in this repository.

| Example | Motion focus | Figma source |
| --- | --- | --- |
| Coupon tear | Stronger star rotation during line drawing; a distinct reaction at detachment. | [Open frame](https://www.figma.com/design/GAXKLND4n9SZh1NOuayEv1/Coupom-animation?node-id=118-2) |
| Coffee with hearts | Lid clearance, staggered emission, attached highlights and consistent displayed strokes. | [Open frame](https://www.figma.com/design/GAXKLND4n9SZh1NOuayEv1/Coupom-animation?node-id=197-2) |
| Day/night toggle | A stationary track, coordinated symbol/ray reveal and background contrast. | [Open frame](https://www.figma.com/design/GAXKLND4n9SZh1NOuayEv1/Coupom-animation?node-id=160-2) |
| KOLKO typography | Sequential pushes, rotation, short force lines and prompt recovery. | [Open frame](https://www.figma.com/design/GAXKLND4n9SZh1NOuayEv1/Coupom-animation?node-id=220-2) |

See the [worked examples](skills/kolko/references/worked-examples.md) for failure cases and corrections.

## Tools and honest limits

Kolko supplies instructions, not a renderer, model or application connection. Figma implementation requires an authorized Figma integration with suitable write/motion capabilities. Code implementation requires a suitable runtime. If those are unavailable, the assistant can still develop ideas, storyboards, motion specifications and critiques.

A contact sheet can confirm geometry and event order; it does not establish that continuous playback feels smooth. Kolko asks the assistant to distinguish inspected frames, numeric checks and actual playback.

A saved skill, instructions pasted into a conversation and a publicly installed plugin are different delivery modes. This repository does not promise one-click installation across all chat products.

## Contents

- [skills/kolko/SKILL.md](skills/kolko/SKILL.md): main routing and workflow.
- [skills/kolko/references](skills/kolko/references): all 11 stage, craft, review and research documents.
- [KOLKO_COMPLETE.md](KOLKO_COMPLETE.md): one-file edition for reading, copying or attaching.
- [USAGE.md](USAGE.md): simple prompts and installation guidance.
- [docs/PORTFOLIO_PROMPT.md](docs/PORTFOLIO_PROMPT.md): a prompt for presenting Kolko in a portfolio.

## Research and attribution

The [source ledger](skills/kolko/references/research-sources.md) distinguishes accessed source material, user direction and derived implementation guidance. References include public material from Emil Kowalski, Josh W. Comeau, Animation Mentor, School of Motion, Adobe and Figma, plus public Ben Marriott curriculum/process material. No paid-course completion or affiliation is claimed. The internal animator-stage name is a homage, not impersonation or endorsement.

## License

[MIT](LICENSE) for original repository content: use, modify and redistribute it, including commercially, while retaining the copyright and license notice. Third-party articles, brands, fonts, Figma files and other linked materials remain subject to their owners' rights and terms; MIT does not relicense them.

## Feedback

Open an issue after this repository has been published, or email [darealgoni@gmail.com](mailto:darealgoni@gmail.com). Please omit client-confidential content and credentials.

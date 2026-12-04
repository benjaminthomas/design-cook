# design-cook

A Claude Code plugin that runs UI design as a process: references → mockups → numeric bar → slop ban → build/screenshot/independent-judge loop → motion last → user gate.

Based on Leon Lin's AI design workflow as covered by AI LABS ("Creator Of The Best Design Skill Just Unveiled His AI Design Workflow") and his MIT-licensed [Cook](https://github.com/Leonxlnx/cook) skill.

## Install

```
/plugin marketplace add benjaminthomas/design-cook
/plugin install design-cook@design-cook-local
```

Start with `/design-init`: it asks short multiple-choice questions (each with a recommended answer, or type your own) and writes a structured brief to `design-cook/brief.md`. Then `/design-cook` runs the loop from that brief; it calls `design-init` itself if no brief exists. Run state is written to `design-cook/` in your project, so runs resume after a context reset.

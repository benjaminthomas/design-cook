---
name: design-init
description: Start a design job (fresh design, redesign, polish, or audit of existing UI) by asking the necessary questions, each with optional ready-made answers, and turn the answers into a structured brief (design-cook/brief.md) that design-cook then runs. Use when the user says "design-init", "initialise a design", "set up a design brief", "start a new design", "redesign this", "audit this design", or invokes design-cook with no brief yet.
---

# Design Init

Turn a vague design request into a structured brief through short multiple-choice questions. Every question has a recommended answer, and the user can always type their own via "Other" or skip it. Skipped questions take the recommended default and get listed under "Defaults chosen without asking".

## Before asking

1. If `design-cook/brief.md` already exists, show its Goal and Bar sections and ask whether to reuse it, edit it, or start fresh.
2. Read what the user already said (arguments, earlier messages) and look at the project (package.json, framework, Tailwind/theme files, existing brand colours or fonts). **Do not ask anything you can already answer.** Drop that question and put the detected answer in the brief.

## Questions

Ask with `AskUserQuestion`, at most 4 questions per call. Put the recommended option first, labelled "(Recommended)", and adapt the recommendation to what you detected (for example, recommend Redesign when the project already has UI).

**Round 0 - Mode** (always first; it decides which questions follow)
| Header | Question | Options |
|---|---|---|
| Mode | What kind of job is this? | Fresh design (nothing exists yet) · Redesign (rebuild an existing page in a new direction) · Polish (keep structure, fix quality and slop) · Audit only (score it and list fixes, change no code) |
| Target | Which existing page or component? *(skip for Fresh design)* | Detected candidates: a running local URL, a route, or a component path you found · a live URL (Other) |

For anything other than Fresh design, screenshot the target at 1440px and 375px into `design-cook/baseline/` before the next round, so the questions can refer to what exists.

How the mode changes the rounds:
| Mode | Round 1 | Round 2 | Round 3 |
|---|---|---|---|
| Fresh design | ask all | ask all | ask all |
| Redesign | replace "Building" with **Keep** (below); ask the rest | ask all | ask all |
| Polish | ask only **Keep** and **Pain** (below) | skip: the current look is the direction | ask Bar and Rounds only |
| Audit only | ask only **Pain** (below) | ask References only (what to compare against) | ask Bar only |

Extra questions for existing UI:
| Header | Question | Options |
|---|---|---|
| Keep | What must stay as it is? *(multiSelect)* | Brand colours and logo · Copy and content · Page structure and sections · Component library / tokens |
| Pain | What bothers you most about it now? *(multiSelect)* | Looks generic / AI-made · Hierarchy and layout · Typography and spacing · Mobile |

**Round 1 - What**
| Header | Question | Options |
|---|---|---|
| Building | What are we designing? | Landing page · App screen / dashboard · Single section or component · Multi-page site |
| Product | What kind of product is it for? | SaaS / B2B tool · Consumer app · E-commerce / brand · Portfolio / agency |
| Action | What is the one action it must drive? | Sign up / start trial · Book a demo / contact · Buy · Explore / read |
| Stack | Where should the code go? | This project's existing stack · Next.js + Tailwind · Single HTML file · Figma-style static mockup only |

**Round 2 - Look**
| Header | Question | Options |
|---|---|---|
| Style | Which direction fits best? | Minimal editorial · Bold and expressive · Technical and dense · Warm and organic |
| Colour | Which colour mode? | Light · Dark · Both with a toggle |
| Type | Typography approach? | Let the agent choose from references · Serif display + sans body · All sans, strong scale · Sans + mono accents |
| References | Where do references come from? | Find 3-5 for me · I'll paste links or files (Other) · Use the design system already in this repo |

**Round 3 - Bar, time, involvement**
| Header | Question | Options |
|---|---|---|
| Bar | How high is the quality bar? | 90/100 · 80/100 (quick) · 95/100 (demanding) |
| Rounds | How many build rounds can it take? | 6 · 3 (quick) · 10 (full page / demo) |
| Motion | How much motion? | Subtle · None · Rich, from reference videos |
| Content | Where does the copy come from? | Draft it from the product description · I'll provide it (Other) · Use copy already in the repo |

Then ask one free-text follow-up in plain chat only if the product description or brand is still unknown: "Describe the product in one or two sentences, and list any brand colours, fonts, logo, or things you never want to see." Accept "skip".

**Logo** (Fresh design only, and only when there is no existing logo): ask "Create a logo first?" with options: Use a plain text wordmark for now (Recommended) · Yes, design one with the logo-design skill · I'll provide one (Other: path or URL). On "Yes", invoke the `logo-design` skill (install: `/plugin marketplace add kaankiziltug/logo-design-skill`) and let it run to its own checkpoint; put the chosen logo file and its colours in the brief before continuing. If it is not installed, say so and fall back to the wordmark.

## Build the brief

1. Fill `templates/brief.md` and save it as `design-cook/brief.md` in the project. Replace every `{…}` placeholder; nothing is left blank. Keep it under one screen. Write specifics, not adjectives ("serif display at ~80px, sans body 18px", not "elegant typography").
2. If the user gave reference links or files, list them in the References table now. If they chose "Find 3-5 for me", leave the rows as "to find"; design-cook collects them in its Phase 1.
3. Add the user's "never want to see" items to the project-specific bans.
4. Show the finished brief in the reply, then ask a single question: **Start now?** (Start design-cook now, or "Run the audit now" in Audit mode (Recommended) · Edit the brief first · Stop here). On "start", invoke the `design-cook` skill.

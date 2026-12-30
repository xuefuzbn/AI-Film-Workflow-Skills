# Make an AI Short Film with Codex

[简体中文](README.zh-CN.md) · **English**

Have a story but no idea what to put in the first shot? Give Codex the story, the running time, and the details you want the audience to notice. It can plan what to show, how long to hold each shot, and what we should hear. Then it can write prompts for a video generator.

This collection contains **11 independent skills**. Each skill is a set of instructions for Codex. The directing skill breaks a scene into shots. The review skill helps pinpoint the moment a viewer might lose the thread. Start with whichever one you need.

[Try a scene](#try-a-scene) · [Choose a model](#choose-a-model) · [Install](#install) · [Find a skill](#find-a-skill)

## Watch a scene from the film

**Who Will Play the Monkey King? · Chapter 3 · Escape from the Giant Hand**  
24 seconds, silent loop

A giant hand closes around Wukong and a peach. Wukong turns into a flea and tickles the palm. As the fingers loosen, he makes his escape.

![Escape from the Giant Hand, the full 24-second scene](examples/palm.gif)

**How can Codex help plan a scene like this?**

Start with one sentence. “Wukong turns into a flea, tickles the giant hand, and escapes.” Ask Codex to turn that action into shots. Here’s how the finished scene breaks down.

| Time | What to show |
|---|---|
| 0–4.5 s | Look up from the water. A straw hat flips over and becomes a giant hand cradling a peach and a fish. |
| 4.5–9 s | Look out from inside the palm. The fingers close until only a sliver of daylight remains. |
| 9–14 s | Move in close enough to see the tiny flea tickling the palm. |
| 14–19 s | Follow the flea into the sky as it flips over and dives toward the peach. |
| 19–24 s | Cut back to the stands. Someone catches the peach. |

This is a **shot list**. Once you have a plan, you can generate each shot in a tool such as Kling and cut the clips together.

## Try a scene

Download the repository as a ZIP, extract it, and open the folder in Codex. Paste the prompt below. All you need for this exercise is text.

```text
Use en/skills/film-director/SKILL.md to plan a 12-second landscape short.

A girl waves to her father through the window of the last bus home.
He smiles and waves back. Only after the bus pulls away does he open
his other hand. She left her house key with him.

No dialogue. Keep the key hidden until the final two seconds.
Give me a table with timing, picture, and sound. Just plan the shots.
```

Here’s one possible shot list.

| Time | What we see | What we hear |
|---|---|---|
| 0–3 s | Over the girl’s shoulder, her father raises his right hand at the bus stop. | The door chime |
| 3–6 s | From outside the bus, we see her smile and wave. | The doors close |
| 6–10 s | The bus leaves the frame. Her father lowers his right hand and looks down. | The engine fades |
| 10–12 s | Close on his left hand as he opens it to reveal the key. | A faint metallic clink |

Why plan sound? If the key jingles at six seconds, viewers might guess the ending early. Try moving the sound to the instant his hand opens and watch again.

For the next step, ask “Write a video prompt for the first shot. The father waves with his right hand. Keep his left hand out of frame throughout.”

[Continue the exercise with camera placement, generation costs, and an editing test](examples/last-bus.en.md)

## Choose a model

**A text model in Codex is enough for the exercise above.** Video generation requires separate access to a video tool.

| Goal | Capability | Where to start |
|---|---|---|
| Develop a story, revise a script, or plan shots | Text and reasoning | Try your current model for a short scene. For continuity across a long script, choose one that can read the whole draft and reason across scenes. |
| Compare character designs | Image understanding | Supply the approved design and the new image together. Identify the reference. Creating new artwork also requires an image generator. |
| Turn a shot into video | A video generator such as Kling | Use text-to-video for a written prompt. If you have an opening frame, choose image-to-video with first-frame support. Test one shot first. |
| Check dialogue, movement, or pacing | Video and audio playback or analysis | Supply the clip with its original audio. Stills can show composition, but they cannot establish sync. |

Only the Kling skill targets a specific video platform. You can use the shot lists and prompts elsewhere. Before submitting, check the available durations, reference formats, audio options, and prices.

### What the filmmaker used

| Stage | How we made *Who Will Play the Monkey King?* | What to try |
|---|---|---|
| Script and shots | We reread drafts in Codex and planned the action, timing, and sound for each shot. | Start with text alone. |
| Video | We generated individual shots for the scene above with Kling 4.5 on the Chinese platform, then edited them together. | Test one opening frame and check movement and prop continuity. |
| Dialogue | We kept Kling’s original performances where possible. For missing words, we tried the full local version of ZipVoice and compared the result with the original. | Skip this for silent scenes. Use voice material you have permission to use. |
| Editing | We selected portions of each take and matched the action across cuts. | Watch at normal speed first. Find the precise point of confusion before making changes. |

The public clip is silent to showcase the visuals and editing. *The Last Bus* is a separate fictional exercise.

## Install

### Ask Codex to install the skills

Open your film project and paste this request. To install just one skill, replace “all 11 skills” with its name.

```text
From https://github.com/xuefuzbn/AI-Film-Workflow-Skills, copy all 11 skills
from en/skills/ into this project's .agents/skills/ directory.
Skip and list any folders that already exist. Verify that each skill folder
contains SKILL.md. Leave scripts, footage, and unrelated settings untouched.
```

### Install manually

1. Select **Code → Download ZIP** on the [repository homepage](https://github.com/xuefuzbn/AI-Film-Workflow-Skills). Extract the archive and open `en/skills/`.
2. Copy the `film-*` folders you want into `.agents/skills/` at the root of your project. Create the directory if needed. Both languages use the same skill names, so pick one language per skill.
3. Start a new Codex chat in the project. Type `$film-director` followed by your request, or point Codex to the file directly.

Keep each skill directly inside `.agents/skills/`.

```text
your-project/
├── .agents/
│   └── skills/
│       ├── film-director/
│       │   └── SKILL.md
│       └── film-review/
│           └── SKILL.md
└── screenplay.md
```

## Find a skill

Select a task to read the guide. After installation, copy the prompt on the right into Codex and attach your material.

| Task | Prompt to copy |
|---|---|
| [Adapt a true story](en/skills/film-story-research/SKILL.md) | `$film-story-research What does each person want in this account? Turn the conflict into three scenes I can film.` |
| [Compare two endings](en/skills/film-blind-read/SKILL.md) | `$film-blind-read Design a questionnaire to see whether readers understand these endings. Keep the questions spoiler-free.` |
| [Shorten a film](en/skills/film-runtime-cut/SKILL.md) | `$film-runtime-cut Cut this draft from eight minutes to seven. Show what to trim and how many seconds each change saves.` |
| [Plan a scene](en/skills/film-director/SKILL.md) | `$film-director Turn this farewell into a 12-second shot list. Reveal the key only in the last two seconds.` |
| [Place the camera](en/skills/film-cinematography/SKILL.md) | `$film-cinematography Compare shooting from inside the bus and from the curb. How can we keep the key hidden?` |
| [Check a character design](en/skills/film-style-continuity/SKILL.md) | `$film-style-continuity The first image is approved. Check the face, clothes, and hair in the next two images against it.` |
| [Estimate generation costs](en/skills/film-production/SKILL.md) | `$film-production Use this rate card to estimate the cost of generating two takes of each shot.` |
| [Recover a Kling result](en/skills/film-kling/SKILL.md) | `$film-kling My connection dropped after submission. Check the existing job without submitting it again.` |
| [Repair a line](en/skills/film-dialogue-match/SKILL.md) | `$film-dialogue-match I can’t hear the last word. Is the music covering it, or is it missing from the recording?` |
| [Review a cut](en/skills/film-review/SKILL.md) | `$film-review At what point could you guess the ending? How could we delay the reveal?` |
| [Continue in a new Codex chat](en/skills/film-production-handoff/SKILL.md) | `$film-production-handoff I’m starting a new Codex chat. Save our progress, selected clip paths, and next steps in handoff.md.` |

### Continue in a new Codex chat

Suppose you selected three clips yesterday and want to start editing in a fresh Codex conversation today.

1. In yesterday’s chat, use the last prompt in the table to save `handoff.md` in your project.
2. Open a new chat in the same project and ask “Read handoff.md, check the three selected clips, and suggest a cutting order. Don’t regenerate the footage.”

The file gives the new chat the context it needs without making you explain every choice again.

Simulated readers can flag potential misunderstandings. To learn how real viewers react, show the cut to people who haven’t read the script.

Feedback is welcome in Issues. Use fictional or anonymized examples and keep private footage, credentials, and unpublished scripts out of public posts.

# Perso

**An open social layer for robots and virtual characters.**

Perso gives a robot or a 3D character one continuous mood and lets it show
that mood through whatever means it has: movement, face, voice, sound or
light. The robot reacts to its own events and to what people around it
visibly do, so people can read what it is about to do, and the robot can
notice them back. It never infers what people feel.

> **Status: planned.** No code here yet. A first sketch of the mood model and
> mood-timed motion runs in a private prototype of mine (a chess-playing
> SO-101 arm, simulation only). This repo is where the open, general version
> will be built, starting in 2027.

## Why

Robots are moving into labs, classrooms, shops and care settings. People
read a lot from how a robot moves: whether it is about to act, whether it
hesitates, whether it noticed them. Robots built with open tools today mostly
move in a purely functional way, and the ones with character either come
from closed products or have every gesture animated by hand for one body.

Perso is meant to be a layer any builder can add, and anyone can read: what
moves the mood, what it changes, and what limits it.

## How it will work

- **Mood core.** One lasting mood (pleasure, arousal, dominance) that shifts
  with events the robot already knows (a task succeeded, a long wait, a
  strong beat) and with what people visibly do (someone came near, looked,
  spoke, touched, smiled), then fades back according to a personality preset.
  Builders feed these events from the sensors their robot already has.
- **Body file.** Describes the roles a body has (gaze, head tilt, lean,
  gripper, face, voice, speaker, light) and which ones belong to the task.
  Expressions are written once against roles, fall back or skip cleanly when
  a body lacks a role, and setup reports what each body can and cannot show.
- **Motion filter.** Sits between a planner and the robot's controller, or
  around a LeRobot policy. It reshapes timing and easing and adds lead-ins,
  reactions, thinking pauses and idle breathing, only through inputs the task
  controller already accepts.
- **Voice and tone.** The same mood sets voice settings (rate, pitch, volume)
  and a tone line for a language model, where the robot speaks.
- **Viewer.** A browser page that loads a robot or a 3D character, previews
  expressions and follows the live mood, so behavior can be tried on screen
  before it runs on hardware.

Core in plain Python with a thin ROS 2 wrapper, so it also works outside ROS.

## Design rules

1. **Expression can only make the robot more cautious, never less.** It can
   slow a move, never speed it past its planned duration or push it past its
   limits.
2. **Notice, never infer.** The robot reacts to what people visibly do. It
   does not guess what they feel.
3. **Parts owned by the task or by balance are never moved directly.** The
   mood reaches them only through what their controller already accepts.
4. **Everything is inspectable.** Every behavior traces back to a mood, an
   event and a rule you can read.

## Planned bodies

- SO-101 arm (real hardware)
- Reachy Mini (simulation)
- One VRM 3D character

## Install

Not published yet. When it is, it will install as:

```
pip install perso
```

ROS 2 packages: `perso` and `perso_ros`.

## Plan

| Months | Milestone |
|---|---|
| 1-2 | Mood core, event interface, voice and tone outputs, first release |
| 1-4 | Role vocabulary, body file, expression library, setup tool, three bodies, browser viewer |
| 3-5 | Motion filter with safety envelope, LeRobot plugin, real arm |
| 4-6 | Learned style, dancing-arm demo, a small study of how people read the behavior, docs, 1.0 |

## License

Apache-2.0.

Made by Benjamín Arratia, [Auri Labs](https://aurilabs.tech).


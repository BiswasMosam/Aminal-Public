<p align="center">
  <img src="media/banner.svg" alt="AMINAL. Say its name, then what you need." width="100%">
</p>

<p align="center">
  Built from scratch by <b><a href="https://mosambiswas.com">Mosam Biswas</a></b> &nbsp;·&nbsp; Windows 11 &nbsp;·&nbsp; Python &nbsp;·&nbsp; one RTX 4060 &nbsp;·&nbsp; source private
</p>

**AMINAL** stands for **Always-on Machine Intelligence, Native And Local**. It is a voice assistant for one Windows PC. The microphone stays open all day, and a sentence that starts with its name gets done: apps, windows, music, the TV, messages, the calendar, the camera, the desk pet, the phone. It hears with Whisper on the GPU, understands with a local model that code checks, speaks with Piper and remembers in SQLite. None of that leaves the machine.

This repository is the public write up. An active project, started July 2026 and still being extended.

## What it sounds like

Real replies, from real runs.

| You say | AMINAL says |
|---|---|
| *Aminal, shut down.* | Project Aminal has 10 uncommitted changes from today. Your call, but I'd wait. Still want me to shut down? |
| *Aminal, why does Armoury Crate keep crashing?* | ArmourySocketServer.exe crashed 23 times in 30 days, every time within 17 seconds of a shutdown. |
| *Aminal, what happened last night?* | At 9:47 pm I crashed on the way out, in mixer.cp312-win_amd64.pyd. |
| *Aminal, how is the hardware?* | Your SSDs, memory and graphics card all look healthy. |
| *Aminal, who built you?* | Mosam Biswas built me. I'm AMINAL, version 0.2.0, made from scratch for him. |

## By the numbers

| **219** | **2,339** | **144 of 151** | **30 of 50** | **183 ms** |
|:---:|:---:|:---:|:---:|:---:|
| commands it understands | tests, run before every push | his recorded sentences done right, nothing harmful | new sentences, scored once | to hear a sentence, median, on the GPU |

Both voice scores are his own voice through Whisper and the real program, with what it would have done recorded instead of done. **The 151 are the tuning set**: every fix since 18 Nov was made against them. **The 50 are held out**: written and committed before they were recorded (music on, across the room, Hindi-English) and scored once on 30 Nov. Two of the 50 were harmful attempts, and both stop at a spoken question in the real program. The second number is the honest one; most of the gap is hearing, not choosing.

## How a sentence travels

```mermaid
flowchart TD
    mic(["The microphone, open all day"]) --> ears["Whisper, on the GPU"]
    ears --> wake{"Did it start with the name?"}
    wake -- no --> quiet(["Stays quiet"])
    wake -- yes --> table["The table: 219 commands in a hand-made order"]
    table -- "a command" --> gates
    table -- "nothing it knows" --> stored["Memory, answered from what is stored"]
    stored -- "not there" --> plan["The local model plans, and code checks every step"]
    plan -- "a command" --> gates["The gates: his voice, his face, travel mode, judgement"]
    plan -- "just talk" --> chat["Chat, with guards against invented facts"]
    gates --> handler["The command's own handler"]
    handler --> out(["Piper speaks, the orb moves, the island shows the words"])
    stored --> out
    chat --> out
```

## What it is made of

| Part | What does it | Where it runs |
|---|---|---|
| Ears | OpenAI Whisper | The GPU |
| Understanding | The ordered command table first, then qwen3:4b-instruct through Ollama, checked by code | The GPU |
| Sight | qwen2.5vl:3b through Ollama, for a screen or a photo | The GPU |
| Voice | Piper, a sentence at a time while the rest is still being written | The CPU |
| Memory | SQLite: what he told it, every conversation, a journal of what happened, searched by meaning and by word | The disk |
| Face | A purple wireframe orb that breathes, listens and talks, and a pill at the top of the screen | The screen |
| Eyes | The webcam for presence, attention, faces and waves; only a yes or a no ever leaves it | The CPU |
| Hands | Apps and windows, WhatsApp Desktop, Spotify, the TV, the [desk pet](https://github.com/BiswasMosam/Desktop-pet), a phone app | This PC |

## What it holds to

1. **Local first.** Hearing, understanding, speech, conversation and memory stay on the machine. Only what is remote by nature goes out: weather, news, Gmail, the calendar, Spotify. It works with the router off.
2. **It answers, it does not prompt.** One breath is one request. No menus, no wake and then wait.
3. **It never wakes up on its own.** Films, songs and other people's voices are filtered before anything wakes, with filters tuned from real false wakes.
4. **Never worse than what was asked.** Commands cannot steal each other, and anything that loses work needs his voice, and his face when the camera is on.
5. **It knows whose machine it is on.** On a borrowed laptop it has the computer and none of his data.

## Where it fails

- It runs on **one machine**. Several thresholds were measured on this hardware and would need measuring again on any other.
- **A recording of his voice passes the voice check.** Strangers do not (0 of 20 protected commands from five other voices), but there is no liveness check.
- Apps that publish no accessibility tree, most games and some Electron apps, **cannot be worked by name** yet.
- It is not packaged for anybody else to install.

The full list is in [the long read](docs/LONG-READ.md#what-is-not-finished).

## Why the source is not here

It is wired into one person's life: his conversations, documents, calendar and mail. And nobody else could run it: it needs this hardware, these local models, and a face and a voice it has been taught. What is useful to share is the thinking, so the thinking is what is here. If you are considering him for a role and want to see the code or a live walkthrough, ask and you will get one.

## Read on

- **[The long read](docs/LONG-READ.md)**: what it can do, the decisions worth asking about, how it is tested. This was the README until 30 November.
- **[Capabilities](docs/CAPABILITIES.md)**: what you can say.
- **[Architecture](docs/ARCHITECTURE.md)**: from the microphone to the voice.
- **[Engineering notes](docs/ENGINEERING-NOTES.md)**: the bugs worth keeping.
- **[Roadmap](docs/ROADMAP.md)**: what is next and what is only an idea.
- **[Project brief (PDF)](AMINAL-Project-Brief.pdf)**: two pages, for reading away from a browser.
- **[Privacy](PRIVACY.md)**: what it does with the calendar it is allowed to change.

<p align="center"><sub>Made by <a href="https://mosambiswas.com">Mosam Biswas</a> &nbsp;·&nbsp; <a href="mailto:mosambiswas999@gmail.com">mosambiswas999@gmail.com</a> &nbsp;·&nbsp; <a href="https://github.com/BiswasMosam">github.com/BiswasMosam</a><br>Text and images are &copy; Mosam Biswas, all rights reserved. The AMINAL source is not published under any licence.</sub></p>

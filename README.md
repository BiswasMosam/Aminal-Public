<p align="center">
  <img src="media/aminal_256.png" alt="The AMINAL orb" width="140" />
</p>

<h1 align="center">AMINAL</h1>

<p align="center">
  A voice controlled desktop assistant for Windows that does its hearing,<br />
  its understanding, its remembering and its speaking on the machine it sits on.
</p>

<p align="center">
  <strong>Built by <a href="https://mosambiswas.com">Mosam Biswas</a></strong><br />
  <sub>Active project, started July 2026. This repository is the public write up. The source is private.</sub>
</p>

---

## What it is

Say **"Aminal"**, then say what you want. It hears you with OpenAI Whisper on the GPU, works out what you meant with a small language model on the same GPU, answers in a neural voice on the CPU, and writes the exchange to a database on the same disk. None of that path touches the internet.

It runs, daily, on one desktop: Windows 11, an RTX 4060, a webcam, two monitors. It is the thing I open a terminal for least, because it is already running.

| | |
| --- | --- |
| Voice commands | **219**, every one of them documented |
| Tests | **2,339**, green, about 80 seconds, standard library only |
| Its own recorded voice, sentences done right | **144 of 151** on the set every fix was made against, **30 of 50** on a held-out set scored once |
| Code | about **75,000** lines of Python across 232 modules, plus 31,000 lines of tests |
| Cloud services in the voice path | **none** |
| Started | 20 July 2026, still being extended |

## Everything that matters runs on the machine

This is the part I would want a reader to take away, and it is a design decision rather than a side effect.

| Job | What does it | Where it runs |
| --- | --- | --- |
| Hearing you | OpenAI Whisper | Your GPU |
| Understanding you | qwen3:4b-instruct through Ollama | Your GPU |
| Looking at a screen or a photo | qwen2.5vl:3b through Ollama | Your GPU |
| Speaking | Piper, a neural voice | Your CPU |
| Remembering | SQLite files | Your disk |
| Recognising a face or a voice | YuNet and a local embedding | Your CPU |

The internet is reached for four things and they are all things the internet is for: weather, news headlines, Spotify playback, and read only checks of mail and calendar. Every one of them is optional and named. Nothing about your conversations, your screen, your face or your voice is sent anywhere, because there is nowhere for it to be sent to.

A knock on effect worth stating plainly: it works with the router off. Ask it the time, open an app, set a timer, work a window by name, wave at it, and none of it needs a connection.

## What it can do

The full list is in [docs/CAPABILITIES.md](docs/CAPABILITIES.md). A fair sample:

**The computer.** Open and close any installed app, including Microsoft Store apps and games behind Steam and Epic. Find and open files. Make folders. Take screenshots. Read out your specs, your monitors, your battery. Clear the Windows temp folders. Lock, restart or shut down, with a voice confirmation first.

**Working a window, not just opening one.** Ask what you can click in the window in front of you, then click it by its name. No pixel coordinates, no recorded macros. Anything irreversible is read back and confirmed before it is pressed.

**Four volumes, kept apart.** The computer's, Spotify's, the television's, and how loudly AMINAL itself speaks. They are four different requests and it is wrong to treat them as one.

**Memory.** It logs every exchange, learns facts about people you mention, answers questions from those facts later, and brings a birthday up on its own a few days out. It also searches your own documents, by keyword and by meaning.

**Things that happen later.** Reminders, timers, alarms, countdowns. Standing orders: "when my battery drops below twenty percent, close Chrome" is filed and acted on when it happens. Taught phrases: "when I say work mode, open VS Code and mute Spotify".

**Eyes, when you ask for them.** Read what is on a screen you name. Look through the webcam at what you are holding. Take a selfie, developed from a whole burst rather than a single frame. Wave a hand to clear the desk, and wave again to bring the windows back.

**A privacy mode that actually covers the glass.** Say "for my eyes only" and every monitor frosts over the moment it cannot confirm that the person in the chair is you, or the moment a second face appears behind you.

## The parts worth reading about

Full versions in [docs/ENGINEERING-NOTES.md](docs/ENGINEERING-NOTES.md). Short versions here, because these are the decisions I would actually want to be asked about.

**It is not allowed to take credit for things it cannot do.** Asked four times to call a family member, back when there was no way to call anybody, the language model produced four different fake outcomes in one minute, including a reply from the person it had never contacted. The prompt already forbade exactly that. A prompt is not a guard. There are now three checks on the way out that do not depend on the model cooperating, and anything it has no hands for is answered before the model is asked at all.

**A tint is not a privacy shield.** The obvious frosted glass is a dark translucent overlay. I built that, put it over a screen full of text, photographed it, and read the text straight through it. What ships throws the pixels away instead: each screen is sampled down to about a fourteenth of its size, blurred there, and scaled back up. The same photograph caught a second bug, which is that a shield sized from the primary monitor covered a little over half of my actual desktop, because the second monitor here is portrait and sits at negative coordinates.

**Six things that are not a wave.** A head turning to answer the door, a hand reaching for a mug, the desk lamp coming on, a curtain in an empty room, a clap, and the run up into your own sweep. The last one was the interesting one: to sweep right to left you must first carry your hand over to the right, and that is a perfectly good left to right sweep, so a version that fired on the first sweep it saw hid the windows at the exact moment somebody was gesturing to bring them back. Nothing is decided now until the hand stops.

**The feature that should not have been possible.** WhatsApp Desktop is WinUI 3 with a WebView2 inside it, and apps of that shape publish almost nothing through UI Automation. I measured before writing anything, and the first measurement said it was hopeless: one child under the document and nothing else. That reading was wrong, and the way it was wrong is the interesting part. Chromium builds its accessibility tree only once it believes something is watching, and it does it asynchronously, so looking is what starts it. A second look moments later found 167 nodes. The retry is not defensive coding, it is the entire reason the feature exists.

**The only thing in here that reaches another person.** A wrong screenshot costs a second. A wrong call rings somebody's phone in another building at whatever time it happens to be, and nothing undoes it. So the confirmation is not optional and there is no setting to switch it off, and it reads back the name in WhatsApp's own chat header rather than the name Whisper guessed, because confirming with a misheard name would confirm the mishearing along with the call.

## How I know it works

2,339 tests, and the rule for them is that **every case comes from something that actually went wrong once**, where the log said one thing and a person expected another. That keeps a later fix from quietly undoing an earlier one. Nothing in the suite touches the real database, the microphone, the network or the model, so it is safe to run while the assistant itself is running.

The documentation is tested too. The user guide claims to list every command AMINAL has, and the command table is the only thing that really knows, so a test holds the two sets equal. A command cannot be added without being written up, and a command that was renamed cannot leave the guide promising a sentence that no longer does anything.

**Tests are not the voice, so the voice is measured too.** I read sentences into the microphone, and each recording goes through Whisper and the real program, with what it would have done recorded instead of done. Two numbers, and they mean different things. On 151 sentences that every fix since has been made against, it does **144** right and **nothing harmful** (a harmful action is one that cannot be undone and was not asked for). On **50 new sentences, written and committed before a single one was recorded**, with music on, from across the room and in Hindi-English, and scored once: **30 of 50**, and two harmful attempts, both of which stop at a spoken question in the real program. The second number is the honest one. Most of the gap is hearing, not choosing: across the room it missed its own name on five of sixteen.

**And the commands are counted by a witness.** A ledger gives every command a mark that only saying it aloud on the real machine can turn into "proven". Most of the 219 do not have one yet, and the list of those that do is short on purpose.

Neither of those catches everything. A `NameError` once shipped past 835 green tests, because the tests drove the module and nothing drove the app. That is its own lesson and it is in the notes.

## What is not finished

It is a personal project I use every day, not a product, and the honest list matters more than the feature list.

- It runs on **one machine**. One GPU, one webcam, one set of monitors, one enrolled face and voice. Several thresholds were measured on this hardware and would need measuring again on yours.
- Three capabilities have **never run in anger**: routine learning finds nothing in my log and is correct to, camera presence has never auto locked anything for real, and head turn detection has not been calibrated anywhere but this desk.
- **A recording of my own voice passes the voice check.** Strangers do not (0 of 20 protected commands from five other voices, with a speaker model and, when the camera is already on, my face), but there is no liveness check.
- Apps that publish no accessibility tree, which is most games and some Electron apps, **cannot be worked by name** yet.
- It is not packaged for anybody else to install. There is an `.exe` build, and it still expects the models, a particular Python, and a GPU.

Where it goes next is in [docs/ROADMAP.md](docs/ROADMAP.md).

## Why the source is not here

Two reasons, neither of them shyness.

It is wired into one person's life. It holds my conversation history, my documents, notes about people I know, my calendar and my mail. A repository that made any of that easy to lift out would be a worse project than one that does not exist.

And nobody could run it anyway. It needs this hardware, these local models, and a face and a voice it has been taught. What is useful to share is the thinking, so the thinking is what is here.

If you are considering me for a role and want to see the code or a live walkthrough, ask and you will get one.

## More

- [Architecture](docs/ARCHITECTURE.md), from microphone to speech
- [Capabilities](docs/CAPABILITIES.md), what you can say
- [Engineering notes](docs/ENGINEERING-NOTES.md), the bugs worth keeping
- [Roadmap](docs/ROADMAP.md), what is next and what is only an idea
- [Project brief (PDF)](AMINAL-Project-Brief.pdf), two pages, for reading away from a browser
- [Privacy](PRIVACY.md), what it does with the calendar it is allowed to change

## Contact

**Mosam Biswas** &middot; [mosambiswas.com](https://mosambiswas.com) &middot; [mosambiswas999@gmail.com](mailto:mosambiswas999@gmail.com) &middot; [github.com/BiswasMosam](https://github.com/BiswasMosam)

<sub>Text and images in this repository are &copy; Mosam Biswas. All rights reserved. The AMINAL source code is not published under any licence.</sub>

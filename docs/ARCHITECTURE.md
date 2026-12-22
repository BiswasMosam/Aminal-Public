# Architecture

How AMINAL is put together, at the level of what decides what. The code is private, so this is the shape rather than the source.

## From microphone to speech

```
        microphone
            |
      ambient calibration          measures the room once, so the
            |                      threshold is not a guess
       wake word "Aminal"
            |
     Whisper on the GPU            speech to text, locally
            |
     understanding, 5 layers       the first layer that claims the
            |                      sentence wins
            |
         an action                 one of 251, or a conversation
            |
          say()                    the single hook every reply leaves through
          /     \
   Piper voice   the island        spoken on the CPU, and written on screen
                     |
              the orb             a 3D visualiser that moves to the reply
```

Three processes, on purpose. The assistant, the island (the pill at the top of the screen) and the privacy shield each own their own window and their own process, so a slow frame in a decoration cannot stall the thing that is listening to you.

## Five layers of understanding, in this order

The order is load bearing. Almost every rule in it exists because the other order shipped once and did something wrong.

1. **Who is talking.** Settled before anything is allowed to write to memory.
2. **Pronouns and follow ups.** "Who sings it" becomes "who sings Kesariya" before anything else looks at the sentence.
3. **Answers to its own questions.** A yes or a no belongs to whatever it just offered.
4. **Shapes of sentences.** Teaching a phrase, then filing a standing order, then running a taught phrase, then splitting a compound request.
5. **The command table, then memory, then the model.** 251 entries and 797 patterns, first match wins. Personal facts are answered from the knowledge base directly. The language model is reached only when nothing above claimed the sentence.

Three of those orderings are worth the space:

**Teaching sits above filing.** Both open with the word "when". "When I say work mode, open VS Code" was once read as a standing order about a program called *i say work mode*.

**Filing sits above the parser.** A standing order contains a command. "When the battery drops below twenty percent, close Chrome" contains "close Chrome", and the parser searches anywhere in a sentence, so read a word at a time it closes Chrome immediately. That is not a small bug, it is the command doing the opposite of what was asked. The shape of a whole sentence has to be settled before any part of it is.

**The knowledge base sits above the model.** A birthday is a lookup, not a generation. Personal facts are answered locally and exactly, and are never handed to a model to paraphrase.

## The command table

One ordered list of actions, each with its own patterns, first match wins. Anything specific has to sit above anything general, which is why opening an application is the very last entry in the file: a pattern as broad as *open, launch or start, followed by anything* would otherwise eat "open Netflix on the TV".

The trap that comes with an ordered table is shadowing. A table entry gets first refusal over the knowledge base, so adding a pattern as innocent as *who is somebody* would silently steal every question about every person you know. That has happened once. A test now refuses two entries that share an action name, because a collision of that kind turned a whole handler into dead code without failing anything.

## Where understanding comes from

Fast patterns run first and the local language model fills the gaps, so "could you knock the volume down a bit" lands on the same action as "volume down" without anybody writing a pattern for it. The model is given the list of real actions and can only choose from it, so it cannot invent a capability. If Ollama is not installed at all, AMINAL falls back to pattern matching alone and keeps working.

## What it remembers

Separate stores, because they answer separate questions.

| Store | Holds | Answers |
| --- | --- | --- |
| Conversation log | every exchange, with timestamps | "what did I ask you yesterday", and the usage stats |
| Knowledge base | people, birthdays, likes, relationships, as subject and predicate and value | "when is her birthday" |
| Document index | full text of your own documents | "what were my notes about" |
| Semantic index | the same documents as vectors | the same question asked in words the document never used |
| Tasks, orders, macros | things due, things waiting for a condition, phrases you taught | "show my tasks", and everything that fires later |

All of it is SQLite on the local disk, opened one way, with write ahead logging and a busy timeout, because two processes and a handful of background sweeps will otherwise find the one race that matters at the worst moment.

The semantic index embeds prose only. Embedding source code as well made the results confidently wrong, which is worse than finding nothing, and the similarity floor under which nothing is returned was measured rather than picked.

## Eyes, and what they are allowed to report

The camera path is deliberately narrow.

- **Presence** answers booleans and nothing else. Is somebody there, are they facing the screen. No image and no description leaves the module.
- **Face identity** may confirm and may never accuse. An uncertain answer changes nothing, because the cost of being wrong is the assistant going quiet at a person who is sitting right there.
- **The privacy shield is the single exception**, and it inverts that rule on purpose. There, not knowing is a reason to act, because being wrong about a stranger means a stranger read your screen while being wrong about you means some frosted glass you clear by leaning back into frame.
- **Looking through the camera at something, and taking a selfie**, happen only when asked out loud, and the camera is opened for a bounded window after you speak to it rather than kept open.

Face detection is YuNet, a 230 KB ONNX model that answers in about two milliseconds on the CPU. The first attempt used a heavier framework that wanted TensorFlow in process and cost seconds just to import, which is not a thing you can put on a loop.

## Reading a screen, in three rungs

Cheapest first, and it never escalates on its own.

1. **The window title**, through a ctypes call that costs about a microsecond, watched for changes on a sweep that was already running.
2. **The window text**, through UI Automation, about a quarter of a second, and only when a sentence actually points at the screen.
3. **The vision model**, only when you ask, because it is the only rung that costs seconds and reads pixels.

## Guards

Three checks stand between the language model and your trust, and all three run on the way out where the model cannot argue with them. The full reasoning is in [ENGINEERING-NOTES.md](ENGINEERING-NOTES.md).

Separately, anything irreversible is confirmed by name before it is pressed, shutdown and lock are gated on the owner's voice, and the one action that reaches another person cannot have its confirmation switched off.

## Tests

3,973 cases, about eleven minutes, nothing beyond the standard library. Nothing touches the real database, the microphone, the network or the model, so the suite runs while the assistant is running. Policy lives in classes that a test can drive with a fake camera and a fake clock, which is most of why the camera behaviour is testable at all.

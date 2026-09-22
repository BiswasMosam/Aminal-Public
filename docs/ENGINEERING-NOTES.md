# Engineering notes

The bugs and the decisions worth keeping. Most of these cost a day and changed how I build the next thing, which is the only reason to write them down.

Every test in the suite comes from one of these, so nothing here is hypothetical.

---

## Trusting a language model with your trust

### It is not allowed to take credit for things it cannot do

The conversational fallback runs only when nothing matched a real command, which means that in that reply the assistant has **no hands**. It cannot have set, opened, sent or called anything. Saying it did is a lie by construction, and a worse one than an invented fact, because you then rely on it.

The prompt forbade it. A prompt is not a guard: a three billion parameter model that has been told not to will still do it. The guards are three checks on the way out that do not depend on the model cooperating.

**"I've set that for you."** Every tense of every verb that means something was carried out, the future promise included. A reply claiming one is thrown away and replaced with an admission that nothing happened.

**"I've called your mother."** The same lie with more at stake. Asked four times to call a family member, back when there was no command for calling anybody at all, the model produced four different fake outcomes inside a minute: that the call had been made, that I had already made it myself, and a message back from the person. An invented timer wastes ten minutes. Believing a call went through means you stop waiting for an answer from somebody who was never contacted.

**"She says she's fine."** The worst of the three, and no check on *actions* could catch it, because nothing was claimed to have been done. It invents a real person's words, and those get repeated to other people. The assistant has never spoken to anyone but me, so anything in the present tense about what somebody else is saying is false however much it knows about them. Repeating what *I* said about them is untouched, because that is most of what its memory is for.

The third guard needed a rule the other two did not: **anything it has no hands for is answered before the model is asked at all.** If there is no command for calling a person, the honest answer is already known, and every trip to the model is one more chance for it to narrate a different one.

### Ask the machine, not the model, where the machine can be asked

A birthday is a lookup, not a generation. Personal facts are answered out of the knowledge base directly and are never handed to a model to paraphrase, because a paraphrase of a date is a new date.

### A rule in a prompt loses an argument with another rule in the same prompt

Ambient screen context did not work at first, and the reason was not the vision path. The screen text was being folded in with the other facts, and the prompt's own critical rules say the assistant has no file access, so the small model sided with the rule and ignored the screen it had been handed. The screen arrives as its own labelled block now. When a prompt contradicts itself, the model does not pick the more recent instruction, it picks one, and which one is not up to you.

---

## Privacy is a measurement, not an intention

### A tint is not a privacy shield

The obvious build for frosted glass is a dark translucent overlay, or the platform's own acrylic blur behind. I built both, put them over a screen full of text, and photographed the result. **The text read straight through both of them.**

What ships throws the pixels away instead. Each screen is sampled down to about a fourteenth of its size, blurred at that size, and scaled back up, so the detail is gone rather than dimmed. It is a still, taken as the glass rises, and that is deliberate: nothing underneath can leak into it afterwards and there is no live frame for anything to intercept.

The lesson is narrower than "test your work". It is that for anything whose whole job is that a person cannot read it, the test is a photograph and a pair of eyes, and no amount of reading the code substitutes.

### The same photograph caught the bug that mattered more

The first version made one window the size the system reports for the screen and put it at the origin, which on this desk covered a little over half the pixels. The second monitor here is portrait and sits at negative coordinates, well to the left of and above the origin. A privacy shield that covers most of your screens is not a privacy shield, it is a worse one than none, because you would trust it.

The display module already knew the real layout of every monitor. The mistake was not asking. There is now one window per monitor, placed in virtual desktop coordinates by a process that has told the system it understands scaling.

### It can never lock you out

A full screen always on top window is the classic way to make a machine unusable. The overlay takes **no focus and eats no clicks**, so the mouse and keyboard pass straight through to whatever is underneath and you can carry on working blind.

And it watches the assistant's own process by **process id and start time**, not by id alone, because the operating system hands an id straight back out when the process holding it ends. A crashed assistant whose number had been taken by a browser tab would otherwise read as one that is still running, and leave frosted glass over every monitor until the machine was rebooted.

### Where "I am not sure" points in opposite directions

Everywhere in this program, a face may confirm and may never accuse: an uncertain answer changes nothing, because the cost of being wrong there is the assistant going quiet at somebody who is sitting right in front of it.

The privacy shield inverts that, and it is the only thing that does. Being wrong about a stranger means a stranger read your screen. Being wrong about you means some frosted glass you clear by leaning back into frame. So it waits a couple of seconds before covering up when it merely loses you, because one dim frame in twenty must not blank the screen you are working on and a shield that is usually up is not a privacy feature but a broken monitor, and it waits for nothing at all when it sees a second face, because somebody standing behind you is the entire reason the mode exists.

Writing that contradiction down in the same document as the rule it breaks is the point. An exception nobody recorded is indistinguishable from a bug.

---

## The camera

### Six things that are not a wave

Each of these was a wave once, and the last two came back from a day of actually using it.

- **A head turning to answer the door**, which is the largest blob of sideways change this camera ever sees. The face is cut out of the picture before anything is measured.
- **A hand reaching for a mug.** Real sideways motion, and simply below the chin. Everything under the shoulders is ignored.
- **The desk lamp coming on**, which changes every pixel at once and drags the centre of "every pixel" across the frame. There is a ceiling on how much of the frame may be moving, and a person walking behind you trips it too.
- **An empty room where the curtain moved.** No face in frame, no reading taken.
- **A clap.** Two hands coming together is one wide blob whose centre of mass slides sideways as the halves change size, which, if the centre is all you measure, is exactly a hand crossing the frame. So the *width* of the moving thing is measured too, and a wave has to cover more ground than it is wide. On this webcam a wave covers about thirteen times its own width and a clap covers one and a half. It is a ratio and not a size on purpose, so it means the same thing close to the camera and across the room.
- **The run up into your own sweep**, which made this actively wrong rather than merely annoying. To sweep right to left you must first carry your hand over to the right, and that is a perfectly good left to right sweep. A version that fired on the first sweep it saw therefore hid the windows at the exact moment somebody was gesturing to bring them back.

The fix for the last one changed the shape of the detector. **Nothing is decided until the hand stops.** Readings are collected while it moves, the whole burst is judged at once when it stops, and the widest swing in the burst wins, which is the deliberate stroke rather than the run up into it. A wave that never stops never fires, and one burst can only ever produce one answer.

### A detector that says nothing looks exactly like a detector that is broken

Silence is the normal output of a gesture detector. So the tuning mode prints, for every burst that was **not** a wave, which gate it failed and by how much. The same reasoning made the routine learner print the habits it rejected. If the only observable state is "it did not fire", you cannot tell tuning from debugging.

### Left and right are yours, not the camera's

A camera is not a mirror. It hands back the room as a photograph, so the hand you move to *your* right travels *left* across the raw frame. Everything the assistant reports is said from where the person is sitting, and because that is exactly the kind of thing no amount of reading the code settles, there is a mode that prints one line per wave so you can check it in ten seconds and flip one setting if they are swapped.

### The cheap answer, measured

Face detection is a 230 KB ONNX model that answers in about **two milliseconds** on the CPU. The first attempt used a well known framework whose current release had moved the module I needed, shipped no bundled face model, wanted a whole deep learning runtime in process, and cost **seconds** just to import. Nothing that costs seconds can go on a loop, so the loop is what should pick the model.

Opening the camera costs four to five seconds. Taking a look costs thirty milliseconds. That ratio is the whole design: the camera is held open across a series of looks rather than opened per look, shut while you are obviously at the keyboard, and put away when the screen locks.

And an unreadable camera means **unknown, never absent**. The difference matters because absent triggers an auto lock, and a video call is exactly when the camera cannot be read.

---

## Other people's software

### The accessibility tree that only exists once something is watching

The window automation module documents, in its own docstring, that apps built on web technology publish almost nothing through UI Automation. WhatsApp Desktop is WinUI 3 with a WebView2 inside it, which is precisely that shape, so I measured before writing anything. The first measurement said it was hopeless: the document was there with a single child under it and nothing else.

**That reading was wrong, and the way it was wrong is the interesting part.** Chromium builds its accessibility tree only once it believes something is watching, and it does it asynchronously. Looking is what starts it. A second look moments later found **167 nodes**: the search box, every chat in the list, and the call buttons.

So the retry is not defensive coding. It is the entire reason the feature exists rather than a note in a file explaining why it could not.

### A pattern that succeeds is not a thing that worked

A chat row in that list offers a selection pattern. Selecting it returns successfully. The app carries on showing whatever it was showing. A different method is the one that opens it. The only proof is looking afterwards to see whether the screen changed, which is why a chat counts as open only once its call buttons are actually present.

### The name in the list is not the person's name

A row in that chat list is called something like `Riya Wednesday Video Starred chat`: the contact, then the day, then what the last message was, then the badges. A match is made on the front of that string and never anywhere inside it, or "call Riya" would find a group chat of forty people that merely mentions her. And once a chat is open the name is all over the message bubbles too, so matches come back sorted by depth and the shallowest wins.

### Confirm with the fact, not with the word you heard

Calling somebody is the only thing in this program that reaches another person. A wrong screenshot costs a second. A wrong call rings a phone in another building at whatever time it happens to be, and nothing undoes it.

So the confirmation cannot be switched off, and it reads back **the name in the app's own chat header**, never the name the speech recogniser guessed. Asking "shall I call Riya?" using the word it thought it heard would confirm the mishearing along with the call.

And if the header cannot be read, it refuses rather than asking. The first version said "I've got whoever this chat is with open, shall I call them?", which is not a confirmation. It collects a yes without giving you the one fact the yes is about, at the exact moment where yes rings a stranger.

---

## Tests, and measuring things

### Drive the entry point, not just the module

A `NameError` shipped past **835 green tests**. Every test drove its own module directly and the suite was completely happy, because nothing in it ever started the program the way a person starts the program. Unit coverage is not a claim about the application; it is a claim about the units.

Running the real thing is now part of finishing, not part of checking afterwards.

### Documentation that a test holds to the code

The user guide claims to list every command there is. The command table is the only thing that actually knows. A test holds the two sets equal in both directions, so a new command cannot be added without being written up, and a renamed one cannot leave the guide promising a sentence that no longer does anything. Documentation rots the moment it is maintained by memory.

### Do not loosen a threshold to make a feature speak

The routine learner reads the conversation log and proposes habits. On my real log it finds **zero**, and that is the correct answer: sixty days hold only fifteen active days and the commands are scattered across the clock. The temptation to relax the gates until something came out was the most dangerous hour of that feature. A detector tuned until it fires is a detector that tells you nothing.

### Embedding everything made the answers worse

The semantic index covers prose only. Adding source code to it made results confidently wrong, which is worse than finding nothing, because a confident wrong answer ends the search. The similarity floor under which nothing is returned was measured against real queries rather than picked, and below it the system falls back to plain text search.

---

## The interface

### One hook, so nothing has to be taught

Every reply leaves through a single function, and that function hands the on screen pill the reply along with the action that produced it. Every branch already went out that way, so **every command appears on the island including the ones not written yet**, and no future feature has to remember to. The action name is used for exactly one thing, which is picking a heading, and most replies get none, because "It's twenty past four" under a heading reading GET TIME is worse than no heading at all.

### The state that earned its place

The pill shows what the speech recogniser actually heard while the assistant works out what to do about it. Half of what looks like the assistant misunderstanding you is the assistant understanding perfectly well what it was given and being given the wrong words, and before that state existed the first you knew of it was the wrong thing happening.

### Damping applied the obvious way goes negative

The pill's size is sprung rather than eased. Written the obvious way, the velocity gets multiplied by one minus damping times elapsed time on every frame, and a single frame running late makes that factor negative. The width reached minus four thousand within a second of the first size change, every layout after that was too small to draw, and the window sat on top of everything painting nothing at all. No exception, nothing in the log, just an assistant that had apparently stopped having a face.

Damping has to be applied implicitly, and a frame time has to be clamped, because the thing about a dropped frame is that it happens on the machine you are demonstrating on.

### The window never resizes, only the drawing inside it does

It is one fixed transparent canvas with the pill painted in the middle. Growing from a dot to a paragraph is a picture changing rather than the window manager resizing a window, which is what keeps the movement smooth instead of flickering at every size it passes through.

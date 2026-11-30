# Where it is going

AMINAL is a project I use every day and extend when using it shows me something missing. It is not finished and it is not polished in every corner. That is the honest state of it, and writing the state down is more useful than a list of promises.

This page separates three things that are usually blurred together: what is definitely next, what is only an idea, and how work actually arrives.

## Definitely next

Each of these is a known gap with a known shape. Nothing here is speculative.

**Calibration a person can run, instead of numbers I measured.** Several thresholds were measured on this desk, on this webcam, under this lamp: how far a head has to turn to count as looking away, how much wider than itself a wave has to travel, how confident a voice match has to be over the runner up. They are all settings with the reasoning written beside them, but a setting whose right value you have to discover is not finished. The tuning modes that print live readings are the start of this, not the end of it.

**The capabilities that have never run in anger.** Three of them. Routine learning correctly finds nothing in a log with only fifteen active days. Camera presence has never auto locked anything for real. Head turn detection has only ever been calibrated here. Each needs to be used on purpose, in the situation it was built for, before I would call it working rather than written.

**A replayed recording of my voice.** The voice check that guards shutdown, restart and the other protected actions was attacked in November with five voices that are not mine: the first version let 19 of 20 commands through, which made it a fingerprint, not a gate. It was replaced by a speaker model, with my face as a second check when the camera is already on, and the same attack got 0 of 20 through. A recording of me still passes, because nothing checks that the voice is live.

**Hearing from across the room, and in Hindi-English.** Fifty new sentences, written before they were recorded and scored once, came out at 30 of 50. Across the room it missed its own name on five of sixteen, and Hindi-English verbs like "band karo" fell through a table written in English. These are the next fixes, and they will be measured on a set that has not been seen yet, not on the one that found them.

**Windows that publish no accessibility tree.** Most games and some apps built on web technology hand back nothing usable, so they cannot be worked by name. The vision model can already read a screen, so the fallback is obvious in shape: when the tree is empty, look at the pixels. It is not built.

**One colour conversion in the photo pipeline instead of three.** The three finishing steps in the selfie developer each do their own round trip between colour spaces, which costs about 0.24 levels of rounding noise out of 2.57. Merging them is roughly ten percent of the noise for free, and it is measured, not guessed.

**A smoke run of the real program inside the test suite.** A `NameError` once shipped past 835 green tests because everything drove its modules and nothing drove the entry point. Running the app is part of how I finish work now, but a habit is weaker than a test.

## Ideas, not commitments

Written down because they are where my head is, not because they are scheduled.

**Running on a machine that is not mine.** There is already a travel copy that carries the program and the voice model to a pen drive with no personal data in it, audited. Turning that into something another person could install is a different and much larger job: models to fetch, a GPU to detect, a first run that teaches it a face and a voice, and every measured number above turned into something the setup asks about.

**Reaching people, carefully.** Calling somebody on WhatsApp is the only thing in here that touches another person, and the pattern it needed is now clear: confirm with the fact rather than the word that was heard, read the confirmation out of the other application's own interface, and refuse rather than ask when the fact cannot be read. Anything else that reaches a person should reuse that pattern or not be built.

**Routines that eventually fire.** The habit learner is correct to stay silent today. What I want to see is the first proposal it makes when there is a year of history behind it, and whether the manners around it hold up: once a day at most, never to an empty chair, never for something already done, and three refusals retire the idea permanently.

**Fewer things I have to say.** The best features so far are the ones that removed a sentence rather than adding one: the screen frosting on its own, the birthday arriving unasked, the pill showing what it heard before it acts. That is the direction, and it is a taste rather than a plan.

## How work actually arrives

There was a roadmap of ten features once, and all ten shipped. There is no eleventh item on it, and the absence is deliberate.

New work now comes from living with the thing. An answer that was wrong. A threshold that needs moving by two hundredths. A sentence I said three times before realising it was never going to work. Six of the items on this page came from a single day of ordinary use, and the wave detector's worst bug was invisible until somebody, having hidden their windows, waved to get them back.

So the honest summary is that it is growing, it is imperfect in named and written down ways, and the next thing it does will probably be something that annoyed me on a Tuesday.

# What you can say

125 commands, grouped. Every one of them is documented in the private user guide, and a test holds that guide and the real command table to the same set, so this list cannot quietly drift from what the program does.

Names in the examples are placeholders.

## Time, weather, and the day

| Say | It does |
| --- | --- |
| "Aminal, what time is it?" | The time, and the date |
| "Aminal, what's the weather?" | Live weather for your city, no API key |
| "Aminal, should I carry an umbrella?" | Answers the question, with the rain chance and when it lands |
| "Aminal, what's my day look like?" | Today's calendar |
| "Aminal, what's next?" | Your next meeting |
| "Aminal, any new email?" | Unread mail from the last day, read only |
| "Aminal, sports news" | Top headlines by topic, no API key |

## Apps, files and the machine

| Say | It does |
| --- | --- |
| "Aminal, open Chrome" | Launches any installed app, Microsoft Store apps included |
| "Aminal, open GTA 5" | Launches games behind Steam and the Epic launcher |
| "Aminal, close Spotify" | Closes a running app |
| "Aminal, open Instagram" | Opens a site from your own shortcuts list |
| "Aminal, open file resume" | Finds and opens a file from your user folders |
| "Aminal, find invoice" | Searches Desktop, Documents, Downloads, Pictures |
| "Aminal, create folder College Notes" | A new folder on your desktop |
| "Aminal, take a screenshot" | Full screen capture, timestamped |
| "Aminal, what are my computer specs?" | CPU, RAM, GPU, disk, battery |
| "Aminal, how many monitors do I have?" | Counts your displays and their resolutions |
| "Aminal, is my keyboard connected?" | Checks your input devices and names them |
| *(nobody asks)* | Says "new device detected" on its own when hardware appears or disappears |
| "Aminal, clear my cache" | Empties the temp folders, skipping whatever is in use |
| "Aminal, lock the computer" | Locks Windows instantly |
| "Aminal, shut down" | Asks for voice confirmation first, then does it |

## Working a window, not just opening one

| Say | It does |
| --- | --- |
| "Aminal, what can I click?" | Lists the controls in the window in front of you, by name |
| "Aminal, click italic" | Presses one of them, by name, with no pixel coordinates |
| *(anything irreversible)* | Read back and confirmed before it is pressed |
| "Aminal, take dictation" | Types everything you say into the focused window |

## Sound, and the four volumes

They are four different requests and it is wrong to treat them as one.

| Say | Which volume |
| --- | --- |
| "Aminal, volume up" / "set volume to 40" | The computer's master volume |
| "Aminal, turn the music down" | Spotify's |
| "Aminal, turn the TV down" | The television's |
| "Aminal, lower your voice" | How loudly AMINAL itself speaks |

## Music

| Say | It does |
| --- | --- |
| "Aminal, play Bohemian Rhapsody" | Plays a song, or a playlist, on Spotify |
| "Aminal, pause" / "skip" | Playback control |
| "Aminal, what's playing?" | Names the current track |
| "Aminal, play Kesariya" then "who sings it?" | Follow ups resolve their own pronouns |

## Things that happen later

| Say | It does |
| --- | --- |
| "Aminal, remind me to call home at 5 pm" | A timed reminder, announced out loud when due |
| "Aminal, remind me to stretch in 20 minutes" | Relative reminders too |
| "Aminal, set a timer for 10 minutes" | A timer or an alarm, spoken when it is up |
| "Aminal, wake me up at 7 am" | The same thing, said the way you would say it |
| "Aminal, pause the timer" / "restart the timer" | Holds and resets the countdown |
| "Aminal, count down from 10" | Says the numbers out loud, then "go" |
| "Aminal, show my tasks" | Reads your task list with due times |
| "Aminal, when my battery drops below 20 percent, close Chrome" | A standing order, filed and acted on later |
| "Aminal, tell me when Steam closes" | Watches for it and says so, once |
| "Aminal, when I say work mode: open VS Code, mute Spotify" | Teaches a phrase, and then the phrase does all of it |

## Memory, and the people in it

| Say | It does |
| --- | --- |
| "Aminal, Riya is my friend" | Learns a fact, and the same for birthdays, likes and dislikes |
| "Aminal, who is Riya?" | The latest on somebody, anchored to one fact |
| "Aminal, when is Riya's birthday?" | Answers from its own memory |
| *(proactive)* | "Riya's birthday is in 4 days. She likes black, a good time for a gift." |
| "Aminal, what were my hackathon notes about?" | Searches your own documents, by keyword and by meaning |
| "Aminal, show my stats" | Your usage analytics, from the conversation log |

## The developer's desk

| Say | It does |
| --- | --- |
| "Aminal, any uncommitted work?" | Git status across all your projects |
| "Aminal, what did I commit today?" | Your commits only, across every repository |
| "Aminal, open my portfolio in VS Code" | Opens a project in your editor |

## Eyes

Every one of these is asked for out loud. The camera is not watching in the background.

| Say | It does |
| --- | --- |
| "Aminal, what's on my screen?" | Reads a screen you name, with a local vision model |
| "Aminal, what am I holding?" | Looks through the webcam, once |
| "Aminal, take a selfie" | Shoots a burst and develops one photograph out of it |
| "Aminal, for my eyes only" | Frosts every monitor when it cannot confirm it is you, or when a second face appears |
| "Aminal, for my eyes and ears only" | The same, and it goes quiet at the same moment the glass goes up |
| *(wave a hand)* | Clears the desk, and waves again to bring the windows back |
| "Aminal, hide all my windows" | The same thing by voice, for when the camera is off |

## The television

| Say | It does |
| --- | --- |
| "Aminal, turn off the TV" | Runs a Samsung TV over your own network, no account and no cloud |
| "Aminal, play Netflix on the TV" | Launches apps on it by name |
| "Aminal, mute the TV" | Its volume, kept apart from the other three |

## Being talked to

| Say | It does |
| --- | --- |
| "Aminal, could you knock the volume down a bit" | Understood by the local model, no fixed phrasing needed |
| *(talk over it)* | It stops speaking mid sentence |
| "Aminal, learn my voice" | Restricts shutdown and lock to your voice |
| "Aminal, teach me law 12" | A law of power, reversal included |
| Anything else | Answered conversationally by the local model, which is never allowed to claim it did something |

It also checks in on you. After an hour of silence it asks whether you are there, and locks the machine if nobody answers. Both are configurable, and both can be off.

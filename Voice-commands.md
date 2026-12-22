# Voice commands

Start every command with the wake word, **"Hey Wally"** (or your robot's own wake word), or press his back button, then
speak. Saying the wake word or pressing the button while he is answering interrupts him, so you can ask something new.

The commands are recognised by the voice server, [wire-pod](https://github.com/bornaradusin/wire-pod). The phrases
below are examples: similar sentences work too. Anything that doesn't match a command goes to the AI (see
[Asking the AI](#asking-the-ai)).

The commands are grouped by where they come from:

1. [Default](#default): Vector's original commands from Anki.
2. [WireOS](#wireos): added by WireOS and wire-pod.
3. [Viccyware](#viccyware): changes from Viccyware, which WallyOS includes.
4. [WallyOS](#wallyos): WallyOS's own commands and settings.

Notes used in the tables:

- *Phrases in italics* are extra wordings added by the [WallyOS wire-pod build](https://github.com/bornaradusin/wire-pod).
  The standard wire-pod doesn't know them, but the other phrases on the same row still work with it.
- **On its own**: short words such as "spin", "wheelie", "reverse", "hush", "cancel", "quit" and "thank you" only count
  when you say just that word, so they don't trigger by accident in a longer sentence.
- **Needs the cube**: he needs a working, charged cube.

## Default

Vector's original commands from Anki.

### Talking to him

| Say | What he does |
|---|---|
| "Hello" / "How are you?" | Greets you |
| "Good morning" / "Good afternoon" / *"Rise and shine"* | Morning greeting |
| "Good night" / *"Sweet dreams"* | Says good night |
| "Goodbye" | Says goodbye |
| "I love you" | Shows affection |
| "Good robot" / "Awesome" / *"Well done"* / *"Thank you"* (on its own) | Happy reaction to praise |
| "Bad robot" / "I hate you" / *"Shame on you"* | Sad or grumpy reaction |
| "Sorry" / "Never mind" | Accepts the apology |
| "How old are you?" / *"When is your birthday?"* | Tells you his age |
| "Happy new year" / "Merry Christmas" / "Happy holidays" | Seasonal celebration |
| "Yes" / "Sure" and "No" (on its own) | Answers his questions |

### Names, faces and photos

| Say | What he does |
|---|---|
| "My name is …" | Learns your face and name |
| "What's my name?" / "Who am I?" / *"Do you remember me?"* | Says your name if he recognises you |
| "Look at me" / *"Face me"* | Turns to look at you |
| "Take a photo" / "Take a picture of me" / *"Take a selfie"* / *"Say cheese"* | Takes a photo (of you if you say "me") |

### Moving around

| Say | What he does |
|---|---|
| "Come here" / *"Come over here"* | Drives to you |
| "Move forward" / *"Go straight"* | Drives forward a little |
| "Back up" / *"Reverse"* (on its own) | Backs up |
| "Turn left" / "Turn right" | Turns |
| "Turn around" / *"Spin around"* / *"Spin"* (on its own) | Turns around |
| "Go to your charger" / "Go home" / *"Go to bed"* | Drives back to his charger |
| "Go to sleep" / *"Take a nap"* | Goes to sleep |
| "Explore" / "Start exploring" / *"Go on an adventure"* / *"Roam around"* | Explores the room |
| "Dance" / "Dance to the beat" / *"Bust a move"* / *"Show me your moves"* | Dances, to the music if any is playing |
| "Fist bump" | Lifts his arm for a fist bump |

### Cube

| Say | What he does |
|---|---|
| "Find your cube" / *"Where's your cube?"* | Looks for his cube (needs the cube) |
| "Bring me your cube" / *"Fetch your block"* | Fetches it to you (needs the cube) |
| "Pick up your cube" | Picks it up (needs the cube) |
| "Roll your cube" / *"Show me a cube roll"* | Rolls it (needs the cube) |
| "Pop a wheelie" / *"Wheelie"* (on its own) | Pops a wheelie on his cube (needs the cube) |
| "Do a trick" / "Do something cool" / *"Surprise me"* | Finds his cube and rolls it or pops a wheelie (needs the cube) |

### Games

| Say | What he does |
|---|---|
| "Play blackjack" / "Let's play a game" / *"Deal me in"* | Starts a game of blackjack |
| "Hit" / "Stand" | Your move during blackjack |

### Time, timers and weather

| Say | What he does |
|---|---|
| "What time is it?" | Shows the time on his face |
| "Set a timer for five minutes" | Starts a timer |
| "Check the timer" / *"How much time is left?"* | Shows the time left |
| "Stop the timer" / "Cancel the timer" / *"Cancel"* (on its own) | Cancels it |
| "What's the weather?" / "Weather tomorrow" / "Weather in London" | Weather forecast (needs a weather service set up in wire-pod) |

### Volume, eyes and quiet

| Say | What he does |
|---|---|
| "Volume up" / "Louder" / *"I can't hear you"* | Turns the volume up (all his sounds and his voice) |
| "Volume down" / "Quieter" / *"Turn it down"* | Turns the volume down |
| "Set the volume to low" | Sets the volume: mute, low, medium low, medium, medium high or high |
| "Change your eye color" / "Eye color blue" | Changes his eye colour, or sets purple, blue, yellow, teal, green or orange |
| "Be quiet" / "Stop" / *"Hush"* (on its own) | Stops what he is doing and quiets down |
| "Shut up" / *"Cut it out"* | Goes quiet for a while |

## WireOS

Added by WireOS and the standard wire-pod.

| Say | What he does |
|---|---|
| "Play keepaway" | Plays keepaway with his cube: he pushes it around and you try to grab it (needs the cube) |
| "I have a question" / "Let's talk" | Listens for a question for the AI (you can also just ask it straight away, see [Asking the AI](#asking-the-ai)) |

WireOS also lets you pick your own wake word. Everything else in WireOS that you'd notice by voice is the standard
Default list above, answered by wire-pod instead of Anki's old servers.

## Viccyware

Viccyware doesn't add new phrases of its own. In WallyOS it changes these commands:

| Command | What changes |
|---|---|
| "Play keepaway" | If he doesn't know where his cube is, he looks for it first, then starts the game |
| "Sing me a song" (WallyOS command, below) | The songs come from Viccyware's songbook: more than 35 tunes, from Twinkle Twinkle to the William Tell overture |
| "Change your eye color" | He stays social and looks for you after changing colour |

Viccyware's Cozmo-style face, reactions and sounds also play in many of the Default commands.

## WallyOS

WallyOS's own commands. They need WallyOS on the robot and the [WallyOS wire-pod build](https://github.com/bornaradusin/wire-pod),
which knows their phrases.

### Games and tricks

| Say | What he does |
|---|---|
| "Play with the laser" / "Laser game" / "Chase the dot" | Looks down at the floor and searches for a red laser dot for about 12 seconds; chases and pounces on it when he finds it. Drives off the charger first if needed (WallyOS 1.3.1, not yet tested with a real laser pointer) |
| "Initiate self-destruct" / "Self-destruct" | A joke: a siren, a flashing WARNING and a 10-second countdown, then "It's been real", his screen switches off with a boom... and he peeks out and says "Just kidding!" He stays where he is (WallyOS 1.3.1) |
| "Give me a high five" / "Up top" | Lifts his arm all the way up; slap it and he celebrates |
| "Roll a dice" / "Roll the dice" | Shakes the dice in his arms, throws it, it tumbles across his face and he tells you the number |
| "Flip a coin" / "Heads or tails" | Flicks a coin up, follows it with his eyes and shows heads or tails |
| "Rock paper scissors" | Counts three pumps, then shows his pick on his face |
| "Sing me a song" / "Sing something" | Sings a song from his songbook, a different one each time |
| "Magic 8-ball" (ask your question first, or just say it) | Shakes himself like the ball, then the answer floats up on his face |
| "Staring contest" | Stares you down... and loses dramatically |
| "Count to ten" | Counts out loud with a little arm bounce on every number, then a ta-da |
| "Beatbox" / "Drop a beat" | Beatboxes with his own beeps, head bobbing to the beat |
| "Play dead" | Gasps, wobbles, flops over with X eyes, then pops back up |
| "Goodnight everyone" / "Say goodnight" | Looks around at everyone, waves and says "Goodnight everyone!", then drives to his charger and goes to sleep |

### His voice

| Say | What he does |
|---|---|
| "Talk louder" / "Speak up" | Only his voice gets louder (10 steps); his other sounds stay the same |
| "Talk quieter" / "Speak softer" | Only his voice gets quieter |

His voice has its own volume on top of the main volume. By default he talks a bit louder than his other sounds. Both
volumes are saved on the robot and stay after a restart or an update.

### Reminders

These are handled by the WallyOS wire-pod build (1.0.10 or later), so they work on any robot connected to it. They are
saved, so they survive a restart of wire-pod.

| Say | What he does |
|---|---|
| "Remind me to take the washing out in 20 minutes" | Sets a reminder and says it back to you |
| "Remind me at 5 pm to call mum" / "Remind me tomorrow at 9 to water the plants" | Sets a reminder for a time of day ("half past five", "noon" and "tonight" work too) |
| "What are my reminders?" / "Do I have any reminders?" | Tells you what's waiting |
| "Cancel my reminders" | Cancels them |

When a reminder is due he greets you, rings a little bell on his screen (WallyOS 1.3.1), beeps like a finished timer
and says "Hey *name*, it's time to …" if he has just seen you, or "Reminder: …" if not. If nobody was around, he says
it once more a minute later. He never drives during a reminder. A reminder without a time gets a question back: say it
again with a time.

### Settings

These aren't voice commands. Set them on the robot's settings pages in the WallyOS wire-pod build, or with an app
intent (see [For developers](#for-developers)). They are saved on the robot.

| Setting | Where | Choices |
|---|---|---|
| Speaking volume | **Volume** page, **Speaking** | Mute to High (also by voice, above) |
| Screen brightness | **Screen** page | Auto (dims in a dark room), Low, Medium (default), High (WallyOS 1.3.0) |
| Eye size | **Screen** page | Small, Medium, Normal (Vector's usual size), Large; applies to every animation (WallyOS 1.3.1) |
| Smoother animations (60 fps) | **Animations** page | On or off (off by default); applies after a restart (WallyOS 1.2.0) |

## Asking the AI

Anything that isn't one of the commands above goes to the AI (with wire-pod's knowledge graph set up), so you can just
ask questions and chat. You don't need to say "I have a question" first. While he waits for the answer his face shows
the thinking animation; his normal face comes back when he speaks. If he ends with a question, he listens for your reply
without the wake word, and while he talks the AI plays animations to show how he feels.

With the WallyOS wire-pod build the AI can also make him do things when you ask in your own words ("can you show me a
dance?", "come over and give me a high five"):

- dance, explore, come here, go to the charger
- fist bump, high five, roll a dice, flip a coin, rock paper scissors, sing (WallyOS 1.3.0)
- keepaway (needs the cube)

### His camera

Ask **"What do you see?"**, **"What am I holding?"** or **"What's in front of you?"**. He says "Let me have a look",
counts down 3, 2, 1, takes a photo and describes what is really in it. Photos are only sent to your own AI server for
the answer; they aren't kept. This needs an AI model that understands images (see [wire-pod](https://github.com/bornaradusin/wire-pod)).

## For developers

### Starting actions from an app

An app such as wire-pod can start these with an app intent (the voice commands work as before):

| Action | App intent |
|---|---|
| Dance | `intent_imperative_dance` |
| Explore | `explore_start` |
| Go home | `intent_system_charger` |
| Come here | `intent_imperative_come` |
| Fist bump | `intent_play_fistbump` |
| High five | `intent_wally_highfive` |
| Roll a dice | `intent_wally_rolldice` |
| Flip a coin | `intent_wally_flipcoin` |
| Rock paper scissors | `intent_wally_rockpaperscissors` |
| Sing | `intent_wally_sing` |
| Keepaway (needs a working cube) | `intent_play_keepaway` |
| Speaking volume | `intent_wally_speech_volume` with `1` to `10` |
| Screen brightness | `intent_wally_brightness` with `auto`, `low`, `medium` or `high` |
| Eye size (1.3.1) | `intent_wally_eye_size` with `small`, `medium`, `normal` or `large` |
| 60 fps | `intent_wally_fps60` with `on` or `off` |
| Chase the laser dot (1.3.1) | `intent_wally_laser` |
| Self-destruct joke (1.3.1) | `intent_wally_selfdestruct` |

### How the phrases are matched

- The phrase list is `chipper/intent-data/en-US.json` in wire-pod. Every phrase is matched as a part of what you said,
  except entries marked `requiresexact`, which must be the whole sentence. The WallyOS phrases are listed first, so they
  win over shorter stock phrases ("staring contest" before "stare", "goodnight everyone" before "good night").
- Reminders are caught before everything else (`chipper/pkg/wirepod/ttr/reminders_parse.go`), so the stock timer and
  the AI never get them.
- The WallyOS commands are `wally_*` user intents in `userIntent.clad` and `user_intent_map.json`; the behaviours are in
  `wallyVoiceCommands.json`.

### Robot intents without a voice phrase

The robot knows a few intents that wire-pod has no phrase for, or that are switched off:

- `intent_play_cubedrive` (WireOS: drive him with the cube), `intent_imperative_lookoverthere` (look where you look),
  `intent_status_feeling`, `intent_blackjack_playagain`: no wire-pod phrase. "How are you?" is a greeting, and
  "Let's play a game" starts blackjack.
- Messages (`intent_message_recordmessage_extend`, `intent_message_playmessage_extend`) and Alexa sign-in are off in
  `features.json`, as in WireOS.

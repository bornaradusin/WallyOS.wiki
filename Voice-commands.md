# Voice commands

Start every command with the wake word, **"Hey Wally"** (or your robot's own wake word), or press his back button, then
speak. Saying the wake word or pressing the button while he is answering interrupts him, so you can ask something new.

The commands are recognised by the voice server, [wire-pod](https://github.com/bornaradusin/wire-pod). The phrases
below are examples: similar sentences work too. Anything that doesn't match a command goes to the AI (see
[Asking the AI](#asking-the-ai)).

Every command is in the list below, with what to say and where it comes from:

- **Anki**: Vector's original commands.
- **WireOS**: added by WireOS and wire-pod.
- **WallyOS**: WallyOS's own. These need WallyOS on the robot and the [WallyOS wire-pod build](https://github.com/bornaradusin/wire-pod).
- **wire-pod (WallyOS)**: handled by the WallyOS wire-pod build itself, so they work on any robot connected to it.

Notes:

- *Phrases in italics* are extra wordings added by the WallyOS wire-pod build. The other phrases on the same row also
  work with the standard wire-pod.
- **(on its own)**: short words such as "spin", "wheelie", "reverse", "hush", "cancel", "quit" and "thank you" only count
  when you say just that word, so they don't trigger by accident in a longer sentence.
- **Needs the cube**: he needs a working, charged cube.
- Viccyware adds no phrases of its own, but its Cozmo-style face, reactions and sounds play in many of these commands,
  and his songs come from Viccyware's songbook.

## All commands

| Command | Say | From |
|---|---|---|
| **Hello** | "Hello" / "How are you?" | Anki |
| **Good morning** | "Good morning" / "Good afternoon" / *"Rise and shine"* | Anki |
| **Good night** | "Good night" / *"Sweet dreams"* | Anki |
| **Goodbye** | "Goodbye" | Anki |
| **I love you** | "I love you" | Anki |
| **Praise** (happy reaction) | "Good robot" / "Awesome" / *"Well done"* / *"Thank you"* (on its own) | Anki |
| **Scold** (sad or grumpy reaction) | "Bad robot" / "I hate you" / *"Shame on you"* | Anki |
| **Apology** | "Sorry" / "Never mind" | Anki |
| **His age** | "How old are you?" / *"When is your birthday?"* | Anki |
| **Holidays** | "Happy new year" / "Merry Christmas" / "Happy holidays" | Anki |
| **Yes / no** (answers his questions) | "Yes" / "Sure" / "No" (on its own) | Anki |
| **Learn my face** | "My name is …" | Anki |
| **Who am I?** | "What's my name?" / "Who am I?" / *"Do you remember me?"* | Anki |
| **Look at me** | "Look at me" / *"Face me"* | Anki |
| **Take a photo** | "Take a photo" / "Take a picture of me" / *"Take a selfie"* / *"Say cheese"* | Anki |
| **Come here** (WallyOS 1.3.5 adds an eager start, a happy hello and sometimes "Coming!" or "Here I am!") | "Come here" / *"Come over here"* | Anki |
| **Forward** | "Move forward" / *"Go straight"* | Anki |
| **Back up** | "Back up" / *"Reverse"* (on its own) | Anki |
| **Turn** | "Turn left" / "Turn right" | Anki |
| **Turn around** | "Turn around" / *"Spin around"* / *"Spin"* (on its own) | Anki |
| **Go home** (drives to his charger) | "Go to your charger" / "Go home" / *"Go to bed"* | Anki |
| **Sleep** | "Go to sleep" / *"Take a nap"* | Anki |
| **Explore** | "Explore" / "Start exploring" / *"Go on an adventure"* / *"Roam around"* | Anki |
| **Dance** (to the music if any is playing; WallyOS adds new moves and a light show) | "Dance" / "Dance to the beat" / *"Bust a move"* / *"Show me your moves"* | Anki |
| **Fist bump** | "Fist bump" | Anki |
| **Find the cube** (needs the cube) | "Find your cube" / *"Where's your cube?"* | Anki |
| **Bring the cube** (needs the cube) | "Bring me your cube" / *"Fetch your block"* | Anki |
| **Pick up the cube** (needs the cube) | "Pick up your cube" | Anki |
| **Roll the cube** (needs the cube) | "Roll your cube" / *"Show me a cube roll"* | Anki |
| **Wheelie** (needs the cube) | "Pop a wheelie" / *"Wheelie"* (on its own) | Anki |
| **A trick** (needs the cube) | "Do a trick" / "Do something cool" / *"Surprise me"* | Anki |
| **Blackjack** | "Play blackjack" / "Let's play a game" / *"Deal me in"*, then "Hit" / "Stand" | Anki |
| **The time** | "What time is it?" | Anki |
| **Timer** | "Set a timer for five minutes" | Anki |
| **Check the timer** | "Check the timer" / *"How much time is left?"* | Anki |
| **Stop the timer** | "Stop the timer" / "Cancel the timer" / *"Cancel"* (on its own) | Anki |
| **Weather** (needs a weather service in wire-pod) | "What's the weather?" / "Weather tomorrow" / "Weather in London" | Anki |
| **Volume up** (all sounds and his voice) | "Volume up" / "Louder" / *"I can't hear you"* | Anki |
| **Volume down** | "Volume down" / "Quieter" / *"Turn it down"* | Anki |
| **Set the volume** (mute, low, medium low, medium, medium high, high) | "Set the volume to low" | Anki |
| **Eye colour** (purple, blue, yellow, teal, green, orange) | "Change your eye color" / "Eye color blue" | Anki |
| **Stop** | "Be quiet" / "Stop" / *"Hush"* (on its own) | Anki |
| **Quiet for a while** | "Shut up" / *"Cut it out"* | Anki |
| **Keepaway** (needs the cube; looks for it first if needed) | "Play keepaway" | WireOS |
| **Ask the AI** | "I have a question" / "Let's talk" (or just ask, see [Asking the AI](#asking-the-ai)) | WireOS |
| **Come to my hand** (finds you, drives to your hand, then nuzzles it, holds it, asks to be picked up or gets shy) | "Come to my hand" / "Come to my palm" / "Climb on my hand" / "Hop on my hand" | WallyOS 1.3.2 |
| **What am I holding?** (looks at you first, then takes a photo and says what he sees) | "What am I holding?" / "What's in my hand?" / "What do you see?" / "What's in front of you?" | WallyOS 1.3.2 + wire-pod (WallyOS) |
| **High five** (looks for you first) | "Give me a high five" / "Up top" | WallyOS |
| **Laser chase** (looks for a red laser dot and pounces on it) | "Play with the laser" / "Laser game" / "Chase the dot" | WallyOS 1.3.1 |
| **Self-destruct** (a joke countdown) | "Initiate self-destruct" / "Self-destruct" | WallyOS 1.3.1 |
| **Roll a dice** | "Roll a dice" / "Roll the dice" | WallyOS |
| **Flip a coin** | "Flip a coin" / "Heads or tails" | WallyOS |
| **Rock paper scissors** | "Rock paper scissors" | WallyOS |
| **Sing** (from Viccyware's songbook) | "Sing me a song" / "Sing something" | WallyOS |
| **Magic 8-ball** | "Magic 8-ball" (ask your question first, or just say it) | WallyOS |
| **Staring contest** | "Staring contest" | WallyOS |
| **Count to ten** | "Count to ten" | WallyOS |
| **Beatbox** | "Beatbox" / "Drop a beat" | WallyOS |
| **Play dead** | "Play dead" | WallyOS |
| **Goodnight everyone** (waves, then goes to bed) | "Goodnight everyone" / "Say goodnight" | WallyOS |
| **Hide and seek** (covers his eyes, counts, then comes looking for you) | "Let's play hide and seek" | WallyOS 1.3.5 |
| **Cheer** (pom-pom arms, a cheer and a happy spin) | "Cheer for me" | WallyOS 1.3.5 |
| **Birthday** (confetti, a party spin and Happy Birthday) | "It's my birthday" | WallyOS 1.3.5 |
| **Freeze** (stops dead with frozen eyes, then wobbles back to life) | "Freeze!" | WallyOS 1.3.5 |
| **Kiss** (a wink, a smooch and heart eyes) | "Give me a kiss" | WallyOS 1.3.5 |
| **Fire truck** (his fire truck siren) | "Be a fire truck" | WallyOS 1.3.5 |
| **Animal impressions** | "Be a dog" / "Be a cat" / "Do an animal" | WallyOS 1.3.5 |
| **Workout** (lifts weights with his arm, strong or tired depending on his mood and battery) | "Let's work out" | WallyOS 1.3.5 |
| **Snack** (munches a pretend snack) | "Are you hungry?" | WallyOS 1.3.5 |
| **Wild West whistle** (a cowboy tune with a dance and cowboys on his screen) | "How does the wild west sound?" | WallyOS 1.3.5 |
| **Formula One** (revs like an F1 car, the screen rushes past behind his eyes, a flick on every gear shift) | "How does formula one sound?" | WallyOS 1.3.5 |
| **How bad are you?** (red devil eyes with little horns, and he says it twice) | "How bad are you?" | WallyOS 1.3.5 |
| **Bless you** (no wake word; he thanks you) | "Bless you", right after he sneezes | WallyOS 1.3.5 |
| **Boo** (no wake word; the fright cures his hiccups) | "Boo!", while he has the hiccups | WallyOS 1.3.5 |
| **Voice louder** (only his voice) | "Talk louder" / "Speak up" | WallyOS |
| **Voice quieter** (only his voice) | "Talk quieter" / "Speak softer" | WallyOS |
| **Power off** (says goodnight, then switches off) | "Power off" / "Power down" / "Shut down" / "Turn off" / "Switch off" (exact phrase) | WallyOS 1.3.2 |
| **Restart** (says "be right back!", then restarts) | "Restart" / "Reboot" (exact phrase) | WallyOS 1.3.2 |
| **Set a reminder** | "Remind me to take the washing out in 20 minutes" / "Remind me at 5 pm to call mum" / "Remind me tomorrow at 9 to water the plants" | wire-pod (WallyOS) |
| **My reminders** | "What are my reminders?" / "Do I have any reminders?" | wire-pod (WallyOS) |
| **Cancel reminders** | "Cancel my reminders" | wire-pod (WallyOS) |

### New phrases in WallyOS 1.3.5

The 1.3.5 commands need the [WallyOS wire-pod build](https://github.com/bornaradusin/wire-pod) 1.2.2 or later. Version
1.2.1 brought hide and seek, cheer, birthday, freeze, kiss, fire truck, the animals, workout, snack, bless you and boo;
1.2.2 adds the Wild West, Formula One and "how bad are you" phrases. "Bless you" and "boo!" work without the wake word,
but only right after he sneezes or while he has the hiccups.

### Reminders

Reminders are saved, so they survive a restart of wire-pod ("half past five", "noon" and "tonight" work too). When one
is due he greets you, rings a little bell on his screen, beeps like a finished timer and says "Hey *name*, it's time to …"
if he has just seen you, or "Reminder: …" if not. If nobody was around, he says it once more a minute later. He never
drives during a reminder. A reminder without a time gets a question back: say it again with a time.

### Voice volume

His voice has its own volume on top of the main volume. By default he talks a bit louder than his other sounds. Both
volumes are saved on the robot and stay after a restart or an update.

### Settings

These aren't voice commands. Set them on the robot's page in the WallyOS wire-pod build (Robots, then the robot), or with an app
intent (see [For developers](#for-developers)). They are saved on the robot.

| Setting | Where | Choices |
|---|---|---|
| Speaking volume | **Sound & speech** tab | Mute to High (also by voice, above) |
| Screen brightness | **Screen & eyes** tab | Auto (dims in a dark room), Low, Medium (default), High (WallyOS 1.3.0) |
| Eye size | **Screen & eyes** tab | Small, Medium, Normal (Vector's usual size), Large; applies to every animation (WallyOS 1.3.1) |
| Smoother animations (60 fps) | **Screen & eyes** tab | On or off (off by default); applies after a restart (WallyOS 1.2.0) |
| Longest question | **Listening** tab | 3 to 15 seconds (8 by default) (WallyOS 1.3.2) |
| End-of-question pause | **Listening** tab | 0.2 to 1.5 seconds (0.6 by default), for every robot on that wire-pod (WallyOS 1.3.2) |
| Speech glow | **Sound & speech** tab | His back lights pulse while he talks; on or off (on by default) (WallyOS 1.3.2) |
| Network name | **Network & stats** tab | A second name on your network besides Vector-XXXX.local (Wally.local by default) (WallyOS 1.3.2) |
| Remote log | **Network & stats** tab | wire-pod (the default; kept 7 days, shown on the **Log** page, WallyOS 1.3.3), Off, or your own log server as `address:port` (WallyOS 1.3.2) |
| Back button | **Button & lights** tab | Listen (default), a Home Assistant action, Mute, or Time & weather (WallyOS 1.3.4) |
| Habitat mode | **Button & lights** tab | On: white lines on the floor or desk are his edge; Off (default): lines mean nothing (WallyOS 1.3.5, wire-pod 1.2.1) |
| Back lights | **Button & lights** tab | A light pack (WallyOS by default, Anki, WireOS, Viccyware, purplOS, redOS, RainbOS, ClaudOS) or Custom: a colour and pattern per state (WallyOS 1.3.4) |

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

Ask **"What do you see?"**, **"What am I holding?"** or **"What's in front of you?"**. With WallyOS 1.3.2 he first turns
to you (where your voice came from, then your face), then says "Let me have a look", counts down 3, 2, 1, takes a photo
and describes what is really in it. Photos are only sent to your own AI server for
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
| Come to my hand (1.3.2) | `intent_wally_come_to_hand` |
| Look at the person (1.3.2) | `intent_wally_look_at_person` with `holding` or `see` |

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
- Messages (`intent_message_recordmessage_extend`, `intent_message_playmessage_extend`) are off in `features.json`, as
  in WireOS. Alexa is removed in WallyOS 1.3.2.

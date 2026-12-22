# Voice commands

Start every command with the wake word, **"Wally"** (or **"Hey Wally"**), or press his back button, then speak.
You can also say the wake word or press the button while he is answering to interrupt him and ask something new.

These are the commands handled by [wire-pod](https://github.com/bornaradusin/wire-pod). The wording is flexible: the
phrases below are examples, and similar sentences work too. Anything that isn't a command goes to the AI (see the end).

## Talking to him

| Say | What he does |
|---|---|
| "Hello" | Greets you |
| "Good morning" / "Good afternoon" | Morning greeting |
| "Good night" | Says good night |
| "Say goodnight to everyone" | Looks around at everyone, waves and says "Goodnight everyone!", then drives to his charger and goes to sleep |
| "Goodbye" | Says goodbye |
| "I love you" | Shows affection |
| "Good robot" / "Awesome" | Happy reaction to praise |
| "Bad robot" / "I hate you" | Sad or grumpy reaction |
| "Sorry" / "Never mind" | Accepts the apology |
| "How old are you?" | Tells you his age |
| "Happy new year" / "Merry Christmas" | Seasonal celebration |
| "Yes" / "No" | Answers his questions |

## Names and faces

| Say | What he does |
|---|---|
| "My name is …" | Learns your face and name |
| "What's my name?" / "Who am I?" | Says your name if he recognises you |
| "Look at me" | Turns to look at you |
| "Take a photo" / "Take a picture of me" | Takes a photo |

## Moving around

| Say | What he does |
|---|---|
| "Come here" | Drives to you |
| "Move forward" / "Back up" | Drives forward or backward |
| "Turn left" / "Turn right" / "Turn around" | Turns |
| "Go to your charger" / "Go home" | Drives back to his charger |
| "Go to sleep" | Goes to sleep |
| "Explore" / "Start exploring" | Explores the room |
| "Dance" / "Dance to the beat" | Dances, to music if any is playing |
| "Do a trick" / "Do something cool" | Does a trick |
| "Pop a wheelie" | Pops a wheelie (needs the cube) |
| "Fist bump" | Lifts his arm for a fist bump |

## Cube games

| Say | What he does |
|---|---|
| "Find your cube" | Looks for his cube |
| "Bring me your cube" | Fetches it to you |
| "Pick up your cube" | Picks it up |
| "Roll your cube" | Rolls it |
| "Play keepaway" | Plays keepaway with the cube |

## Games

| Say | What he does |
|---|---|
| "Play blackjack" | Starts a game of blackjack |
| "Hit" / "Stand" | Your move during blackjack |

## WallyOS games and tricks

| Say | What he does |
|---|---|
| "Sing me a song" / "Sing something" | Sings a song from his songbook (a different one each time) |
| "Roll a dice" | Shakes the dice in his arms, throws it, it tumbles across his face and he tells you the number |
| "Flip a coin" / "Heads or tails" | Flicks a coin up, follows it with his eyes and shows heads or tails |
| "Rock paper scissors" | Counts three pumps, then shows his pick (rock, paper or scissors) on his face |
| "Give me a high five" | Lifts his arm all the way up; slap it and he celebrates |
| "Count to ten" | Counts out loud with a little arm bounce on every number, then a ta-da |
| "Magic 8-ball" (ask your question first, or just say it) | Shakes himself like the ball, then the answer floats up on his face |
| "Staring contest" | Stares you down... and loses dramatically |
| "Play dead" | Gasps, wobbles, flops over with X eyes, then pops back up |
| "Beatbox" | Beatboxes with his own beeps, head bobbing to the beat |

## Time, timers and weather

| Say | What he does |
|---|---|
| "What time is it?" | Shows the time on his face |
| "Set a timer for five minutes" | Starts a timer |
| "Check the timer" | Shows the time left |
| "Stop the timer" / "Cancel the timer" | Cancels it |
| "What's the weather?" / "Weather forecast for tomorrow" | Weather for his location |

## Volume and quiet

| Say | What he does |
|---|---|
| "Volume up" / "Louder" | Turns the volume up (all his sounds and his voice) |
| "Volume down" / "Quieter" | Turns the volume down (all his sounds and his voice) |
| "Talk louder" / "Speak up" | Only his voice gets louder (10 steps); his other sounds stay the same |
| "Talk quieter" / "Speak softer" | Only his voice gets quieter |
| "Set the volume to …" | Sets the volume level |
| "Be quiet" / "Stop" / "Shut up" | Stops what he is doing and quiets down |

His voice has its own volume on top of the main volume. By default he talks a bit louder than his other sounds. Both
volumes are saved on the robot and stay after a restart or an update. With [my wire-pod build](https://github.com/bornaradusin/wire-pod)
you can also set both on the robot's **Volume** settings page: **Sounds** and **Speaking**, each from Mute to High.

## Settings and messages

| Say | What he does |
|---|---|
| "Change your eye color" / "Eye color blue" | Changes his eye colour |
| "Record a message for …" | Records a message for someone |
| "Play message" | Plays a recorded message |

## What WallyOS adds

Most of what WallyOS adds isn't a voice command: it's things he does on his own. You'll see them while he roams,
plays and sits on his charger:

- **On the charger:** solar recharge, soaking up the light (daytime only).
- **Exploring:** treasure hunt, tidy-up sweep, sniffing around, getting startled, daydreaming, patrolling, a curious peek.
- **Moods:** happy wiggle (after petting, a fist bump or a high five), grumpy huff, feeling lonely (after about 45
  minutes without seeing anyone), feeling proud (after docking), hiccups, a stretch and a yawn. Gentle ones also play
  on the charger.
- **Tricks (1.3.0):** pounces on a finger held about 5 cm in front of him when he's excited, looks where you look, and
  plays the cube spinner game with a working cube.
- **Laser dot (1.3.1, not yet tested with a real laser pointer):** shine a red laser dot on the floor in front of him
  while he's awake and off the charger. He stops to check it's really a laser, then chases it, pounces on it and
  giggles. When it disappears he looks around for it, and he stops after a few seconds without it or after a minute
  of play. He never follows it off a table edge, backs off when something is close in front of him, and ignores a
  "dot" that never moves (a lamp reflection or a red light). Start it on purpose with the app intent
  `intent_wally_laser` (below); he then looks down and searches for the dot for about 12 seconds.
- **With you:** peekaboo, getting shy, wanting attention, copying you, sweet lines and compliments said to your face.
- **New in 1.1.0, on his own:**
  - **Humming** while he drives around: a tune from his songbook (Can-Can, In the Hall of the Mountain King,
    Beethoven's 5th, Danny Boy, Frère Jacques).
  - **Sneezing:** "ah... ah... CHOO!" with a jolt.
  - **Chasing his tail:** spots his back light and spins after it, then gets dizzy.
  - **Sneaking:** slow tiptoe with shifty eyes.
  - **Mirror moment:** catches his reflection, gasps and admires himself, with a wink.
  - **Air guitar:** strums with his arm and head-bangs to a riff.
  - **Hide and seek:** turns away, rolls off, covers his eyes and counts, then turns back and says "Found you!" when
    he sees you.
  - **Low battery grumble:** when his battery is getting low he gets droopy, grumbles and trudges along slowly.
  - Each one waits a while before it can happen again (20 to 45 minutes), so they stay a surprise.
- **His own sounds** for all of the above, made from Vector's own sound style.

Voice-wise, WallyOS adds:

- **"Wally"** as the wake word.
- **Interrupting him:** say "Wally" or press his button while he is answering, and he listens to you again straight away.
- **"Play keepaway"** from Viccyware (listed above).
- **Games and tricks:** sing, dice, coin, rock paper scissors, high five, count to ten, magic 8-ball, staring contest,
  play dead, beatbox and goodnight everyone (listed above).
- **His own speaking volume:** "talk louder" / "talk quieter".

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
| Screen brightness | `intent_wally_brightness` with `auto`, `low`, `medium` or `high` |
| Chase the laser dot (1.3.1) | `intent_wally_laser` |

## Asking the AI

Anything that isn't one of the commands above goes to the AI (with wire-pod's knowledge graph set up), so you can
just ask questions and chat. You don't need to say "I have a question" first, though it also works. While he waits
for the answer his face shows the knowledge animation; his normal face comes back when he speaks.

He keeps the conversation going: if he ends with a question, he listens for your reply without the wake word.
While he talks, the AI also plays animations to show how he feels.

## Questions to ask him

These go to the AI and he answers in his own words:

- "What's your favourite thing?"
- "Who's your best friend?"
- "What do you dream about?"
- "What do you see?"
- "What am I holding?"

## His camera

Ask things like **"What do you see?"**, **"What am I holding?"** or **"What's in front of you?"**.
He says "Let me have a look", counts down 3, 2, 1, takes a photo and describes what is really in it.
Photos are only sent to your own AI server for the answer; they aren't kept.
This needs an AI model that understands images (see [wire-pod](https://github.com/bornaradusin/wire-pod)).

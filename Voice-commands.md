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
| "Volume up" / "Louder" | Turns the volume up |
| "Volume down" / "Quieter" | Turns the volume down |
| "Set the volume to …" | Sets the volume level |
| "Be quiet" / "Stop" / "Shut up" | Stops what he is doing and quiets down |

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
- **Moods:** happy wiggle, grumpy huff, feeling lonely, feeling proud, hiccups, a stretch and a yawn.
- **With you:** peekaboo, getting shy, wanting attention, copying you, sweet lines and compliments said to your face.
- **His own sounds** for all of the above, made from Vector's own sound style.

Voice-wise, WallyOS adds:

- **"Wally"** as the wake word.
- **Interrupting him:** say "Wally" or press his button while he is answering, and he listens to you again straight away.
- **"Play keepaway"** from Viccyware (listed above).

## Asking the AI

Anything that isn't one of the commands above goes to the AI (with wire-pod's knowledge graph set up), so you can
just ask questions and chat. You don't need to say "I have a question" first, though it also works.

He keeps the conversation going: if he ends with a question, he listens for your reply without the wake word.
While he talks, the AI also plays animations to show how he feels.

## His camera

Ask things like **"What do you see?"**, **"What am I holding?"** or **"What's in front of you?"**.
He says "Let me have a look", counts down 3, 2, 1, takes a photo and describes what is really in it.
Photos are only sent to your own AI server for the answer; they aren't kept.
This needs an AI model that understands images (see [wire-pod](https://github.com/bornaradusin/wire-pod)).

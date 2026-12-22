# Release notes

Every release, newest first. This page updates itself when a release is published; downloads are on the [releases page](https://github.com/bornaradusin/WallyOS/releases).

## [WallyOS 1.3.2](https://github.com/bornaradusin/WallyOS/releases/tag/v1.3.2)

*2026-12-22*

WallyOS 1.3.2 improves how well Wally hears you and how well he sees in low light.

##### Install

- **Any Vector**: open the [WallyOS setup page](https://bornaradusin.github.io/WallyOS/setup/) in Chrome or Edge on a computer or Android phone. It pairs the robot, unlocks it if needed, installs WallyOS and connects it to wire-pod.
- **Already on WallyOS**: nothing to do. He updates himself from this page.
- **From WireOS**: SSH into the robot as root and run:

  ```sh
  update-os https://github.com/bornaradusin/WallyOS/releases/download/v1.3.2/wallyos-1.3.2.ota
  ```

  It downloads and installs in a few minutes and restarts by itself.

For the SSH install you need an **unlocked (dev)** Vector that already runs **WireOS**. Either way you need a voice server such as [wire-pod](https://github.com/kercre123/wire-pod) (or [this build of it](https://github.com/bornaradusin/wire-pod)). Your settings, wake word and robot identity are kept. To go back to WireOS, install WireOS's own update the same way.

##### Changed

- **Commands said straight after "Hey Wally" are no longer cut off.** If you say the whole thing in one breath ("Hey Wally, what time is it"), the words you say while his listening sound plays are now sent too. If you pause after "Hey Wally" and wait for the sound, it works as before.
- **Soft wake words are heard better.** To save power, the wake word detector only listens once the microphones pick up a sound, which could cut off the start of a quiet "Hey". It now also gets the moment just before that sound.
- **Wake word sensitivity** is a little higher by default (0.85, was 0.80).
- **Longer commands:** he now listens for up to 8 seconds after the wake word (was 6), and waits a bit longer for the answer from the server. The longest question is now a setting (3 to 15 seconds) on the wire-pod robot page.
- **"Hey Wally" is heard better while he moves.** His microphones keep their noise reduction on while he drives, so you don't have to shout over his motors.

##### Better in low light

- His camera picture is a little brighter in the dark (camera gamma 2.0, was 1.7), and his camera may now turn its gain up further in a dim room (up to 6, was 3.8).
- In a dark room he looks for faces in a contrast-boosted copy of the picture, so he finds you more easily. Recognising who you are still uses the normal picture. In normal light nothing changes.
- He is less quick to decide that the lights went off.

##### New

- **"Hey Wally, come to my hand"** (app intent `intent_wally_come_to_hand`; in wire-pod "come to my hand", "come to my palm", "climb on my hand", "hop on my hand" and similar). He drives off the charger if needed, turns to where your voice came from with an excited "coming!", finds your face and drives over to you. He can't see hands, so he feels for yours with his front distance sensor, slows down and stops gently 3 to 6 cm in front of it. Then, picked at random so it isn't always the same:
  - he nuzzles your hand, rubbing his face against it with a happy squint and a contented purr,
  - he lowers his arm gently onto your fingers and does a happy little wiggle,
  - he looks up at you, bounces his arms with big hopeful eyes and says what he wants ("Pick me up!", "Up, up!", "Can I have a cuddle?" or "Carry me?"). Halfway through he asks again, more pleading ("Pleeease pick me up!"). Pick him up and he says "Yay!" and snuggles happily; if nobody does within about 20 seconds, he gives a small disappointed "Aww..." and carries on,
  - he gets shy, scoots back a little, peeks at you, then comes back for a nuzzle.

  He can't climb onto a hand (his treads are too low for that), so he never pushes against it or pops a wheelie. If he finds no face and no hand within about 20 seconds he looks confused and gives up. Cliffs and being picked up stop it at once, as always.
- The other endings speak too: "I like your hand!" with the nuzzle, a shy "hehe... hi" when he is shy, "Hold my hand!" with the hand hold, and "Where are you?" if he gives up. All in his normal voice, so the speech volume setting applies.
- **"Pick me up!" on his own**: now and then, when he sees someone he knows close by while he is off the charger, he asks to be picked up (the same ask as above). At most once every 30 to 60 minutes, never in the first 10 minutes after he starts, never on the charger.
- **He looks at you before taking a photo** (with wire-pod 1.1.1 or later): for "what am I holding?", "what's in my hand?" or "what do you see?" he first turns to you (where your voice came from, then your face) with a curious "ooh?", and only then counts down and takes the photo. For something you are holding he tips his head a little lower, at your hands. If he can't find a face within about 4 seconds he keeps facing where your voice came from. On the charger only his head moves; he never drives for this. App intent `intent_wally_look_at_person` (Param `holding` or `see`).
- All of these have their own new animations and sounds.

##### More new things

- **Snake on his screen**: now and then (at most once an hour, never in the first 15 minutes, never within 3 minutes of someone talking to him) he plays a little game of snake on his own face screen, on or off the charger. He gets excited when it starts ("ooh, a game!"), every bite gets a little blip, and at the end he is proud (a great game or a new best), content, or a bit disappointed. No wheels, just his arm "pressing the buttons". The game is Anki's own snake; thanks to Victor-Rebuild / 1.6-rebuild (Switch-modder) for the score-sound and score-based-ending idea.
- **"Hey Wally, power off" / "restart"** (wire-pod 1.1.1: "power off", "power down", "shut down", "turn off", "switch off" / "restart", "reboot", exact phrases only): he says goodnight (or "be right back!") with a little animation, then powers down cleanly or restarts. On the charger he may switch himself back on to charge, as Vector always does.
- **Flashlight eyes**: when he looks for his charger in the dark his eyes turn bright white to light it up, then go back to your eye colour, whatever ends the search. If the first look in the dark finds nothing he has a second, longer one.
- **High five looks for you first**: up to 3.5 s looking for your face, and it still works if he can't find one.
- **Hands**: he reacts to a hand a bit quicker and more readily (faster drive, a hand held a bit higher counts too).
- **More of Anki's own animations**: clips that shipped on Vector but were never played now turn up now and then as extra variants: a second timer-done beep, two more sleeping loops, an extra eyes-only idle, another pounce, another low-light charger search start, another happy petting ending, another eye-colour reaction and another "let me off the charger" ending.

##### Fixed

- The "pew" sound on every touch while petting is gone again (as Anki had it); the purring and the rest of petting stay.
- **Voice was ignored after a fright.** After a big fright (for example a drop), the fright reaction could stay switched on with nothing left to do, so every "Hey Wally" and every command was dropped until he went back on the charger or restarted. It now always ends when its animation finishes, and has a time limit.
- **Picking him up off the charger no longer counts as a drop.** A drop now needs a longer free fall followed by a landing bump. A snatch needs a hard jerk that lasts, and nothing counts in the first moments after he leaves the charger.
- **Charger contact grace minute:** it now waits quietly as intended instead of starting over and over, and stops as soon as you talk to him.
- **Eye size:** a clip is now judged Cozmo-size or Vector-size by its eyes across the whole clip, not just its first frame (often a blink), so no clip jumps size. With "large", wide-eyed clips are kept inside the screen instead of being cut off at the edges.
- Safety net: his come-to-hand and laser-chase reactions end on their own if nothing is happening, so they can never block voice commands.

##### From 1.6-claude

These come from gdh's [1.6-claude](https://gitlab.com/gdh/victor-1.6-claude), adapted for WallyOS. Thank you, gdh!

- **Speech glow:** while he talks, his back lights pulse with his syllables in his eye colour. Can be switched off on the wire-pod robot page.
- **More dances:** sixteen new dance moves (arms up and down, head bobs, glides, rocks, spins, sways and steps), used by three new dances. Poses now hold until the next beat instead of snapping back. A new **light show** dance turns up now and then (at most every 10 minutes): new eye and back light colours on every beat. Anki's and Viccyware's dances all stay.
- **Getting unstuck:** when his treads turn but he doesn't move, he now tries up to 18 gentle escapes (wiggles, shuffles, rocking, backing off, a little firmer each round) instead of full-speed bursts, and asks for help only if none work. Once free he keeps out of that spot for 3 minutes. The "held in my hand" stuck reaction no longer fires on the floor, and he no longer spins his treads for up to 30 seconds when he is stuck while turning to look at you after bumping something.
- **Remote log** (off by default): he can stream his log to a log server on your network (for example a syslog server on TCP port 514). Set it on the wire-pod robot page as `address:port`. With it on, his log also gets a **vitals** line every minute (CPU, memory, every temperature sensor, battery voltage) and a line when a crash dump is written. Crash dumps stay on the robot.
- **Network name:** besides `Vector-XXXX.local` he now also answers to a second name on your network, `Wally.local` by default. You can change it on the wire-pod robot page.
- **End-of-question pause:** how long a pause ends your question (0.2 to 1.5 seconds, 0.6 by default) is a setting on the wire-pod robot page (for every robot on that wire-pod).

##### Robot count

Once a day, at a random time, WallyOS says "a robot is running WallyOS", so we can see how many there are: [bornaradusin.github.io/WallyOS/count](https://bornaradusin.github.io/WallyOS/count/). It sends only:

- the WallyOS version,
- the country of its internet connection (looked up when the message arrives; the address isn't stored),
- an anonymous code that changes every day (so a robot is counted once a day). It can't be traced back to the robot.

No name, serial number or IP address is stored. Addresses are only kept as salted hashes for the day, to stop fake counts. It is part of WallyOS and always on. Thanks to gdh for the idea.

##### Leaner

Removed, so there is less to load and nothing left that talks to old servers:

- **Alexa** (Amazon's AVS SDK and its 26 libraries, about 5.9 MB). WallyOS talks to wire-pod, so Alexa sign-in is no longer offered on the robot.
- **Anki's usage and crash reporting:** `vic-dasmgr` (150 KB) and the upload scripts `vic-crashuploader`, `vic-crashuploader-init`, `vic-log-uploader` and `vic-logmgr-upload` (about 11 KB), plus their settings files. They sent data to Anki's servers, which are gone, and no service started them any more. Crash dumps are still written on the robot, and the remote log reports them.

Voice, wire-pod, the SDK, the robot's settings page and updates are not affected.

SHA256SUMS 84
wallyos-1.3.2.ota 229529600

## [WallyOS 1.3.1](https://github.com/bornaradusin/WallyOS/releases/tag/v1.3.1)

*2026-12-22*

WallyOS 1.3.1 teaches him to **chase a laser dot** and gives his screen a set of **little effects** that make him feel more alive: he gets scared, sneezes his eyes apart, gets dizzy upside down, shows off his battery, takes polaroids, jams to music, watches the stars and more. Every effect comes with its own sounds and eye, head or body movement, and they are extra choices next to his usual reactions (nothing was removed).

##### Install

- **Already on WallyOS**: nothing to do. He updates himself from this page.
- **From WireOS**: SSH into the robot as root and run:

  ```sh
  update-os https://github.com/bornaradusin/WallyOS/releases/download/v1.3.1/wallyos-1.3.1.ota
  ```

  It downloads and installs in a few minutes and restarts by itself.

You need a Vector with an **unlocked (dev) bootloader** that already runs **WireOS**, and a voice server such as [wire-pod](https://github.com/kercre123/wire-pod) (or [this build of it](https://github.com/bornaradusin/wire-pod)). Your settings, wake word and robot identity are kept. To go back to WireOS, install WireOS's own update the same way.

##### New

- **Chase the laser dot** (not yet tested with a real laser pointer): shine a red laser dot on the floor in front of him while he is off the charger and awake. He stops for a moment to check that it's really a laser, says "ooh!", then chases the dot like a puppy, pounces when he catches it and giggles. If the dot disappears he looks around for it and gets excited when it comes back. After about 5 seconds without the dot, or after a minute of play, he stops (happy if he caught it, a little disappointed if he didn't).
  - Start it on purpose with the app intent `intent_wally_laser`, for example from wire-pod ("play with the laser"). He drives off the charger if needed, looks down at the floor and searches for the dot for about 12 seconds.
  - He only looks for a dot at the floor in front of him, a few times a second, and only while he is exploring or looking around off the charger. On the charger, while asleep and right after a game he doesn't look at all. Looking costs him almost nothing (no measurable extra CPU or heat).
  - Safety: he never chases off a table edge (his cliff sensors stop him and the cliff reaction takes over), he stops and backs up a little when something is close in front of him, and he gives up on a "dot" that never moves (a lamp reflection or a red LED) and leaves it alone for 10 minutes. A brief false alarm (he stops for about a second and carries on) makes him check less often.
  - Works best in a dim or normally lit room. Bright sunlight on the floor can hide the dot.

##### New screen effects

All of these are drawn on top of his normal eyes, in his own eye colour and with his screen filter. They are rare enough not to get repetitive (each has a cooldown) and none of them drives him anywhere.

- **Scared glitch**: when a loud sound startles him, he gets stopped suddenly or is snatched up, his screen sometimes glitches for a moment (torn strips and a white flicker) with a zap, a flinch and trembling eyes, then snaps back. It's one of the choices next to his usual startle reactions.
- **Big fright (TV static)**: after a real drop, or if he is snatched up very fast, his screen bursts into TV static over wide, trembling eyes with a crackle and a gasp. He stays a bit scared until he is held still or put down, then sighs with relief. At most every 2 minutes, never on the charger.
- **Big sneeze**: now and then a sneeze is so big that his eyes burst into pixels, which drift back together. He blinks, looks embarrassed and giggles.
- **Upside down**: hold him upside down and his eyes slide to the top of the screen with a "whoa", wobbling dizzily (with the odd giggle). Turn him back and they drop into place with a relieved shake.
- **Self-destruct** (a joke): "Hey Wally, initiate self-destruct" (app intent `intent_wally_selfdestruct`). A siren and a flashing red WARNING, a 10-second countdown that ticks every second (the last three in red), then his eyes come back and he says "It's been real." His screen switches off like an old TV, there is a boom and a flash, a few seconds of darkness... then he peeks out, giggles and says "Just kidding!". He stays where he is, on the charger too.
- **Charge meter**: right after he docks, a little battery meter fades in under his eyes and fills up to his real battery level, one chirp per segment. He watches it, blinks and looks proud (relieved when it's low). After about 10 seconds it fades away. This is his proud moment on the charger, so he doesn't do both.
- **Camera mode**: when he takes a photo, viewfinder corners and a blinking red recording dot appear, then the shutter closes and opens with a flash. When the screen shows what his camera sees (for example "what do you see?" in wire-pod), the camera view stays and only the corners and the dot are added.
- **Polaroid**: right after the shutter, the photo he just took slides in beside his eyes in a white frame. He looks at it, then at you, proud, and it slides away. It flows straight on from the shutter animation.
- **Sparkle**: when you pet him, or when he greets you after a while, a star sometimes twinkles in the corner of his eye with a little twinkle sound.
- **Music bars**: while he dances to music, small equaliser bars bounce under his eyes on the beat (most dances). He has new jamming moves too: eyes squashing on the beat, happy squints, head bobs and tilts.
- **Stargazing**: when the room goes dark at night, now and then (at most every 2 hours) a few stars twinkle above his eyes. He looks up at them dreamily, hums, yawns and dozes off.
- **Morning start-up**: his first wake-up of the morning (5:00 to 12:00, once a day) switches his screen on like an old gadget (a dot, a line, a flicker), then a start-up chirp and a big stretch.
- **Effort meter**: when he lifts his cube, he sometimes squeezes his eyes and a little strength meter wobbles up the side of his screen, then a relieved "phew" and a proud giggle.
- **Treasure counter**: after a treasure hunt, a star with his treasure count ticks up by one, with a chirp and a proud squint. The count is kept across reboots.
- **Reminder bell**: the clip `anim_wally_fx_reminder_01` (a bell swings and rings above his eyes; he looks up at it, bounces excitedly and looks at you). wire-pod can play it before a reminder.

##### Changed

- The **Laser** feature switch is now on (it turns on Anki's laser dot detector, which no behaviour used until now).
- While a game darkens his camera to find the dot, and for 5 seconds after, he ignores the room brightness, so he doesn't think the lights went off.
- Sounds for the new effects are new WallyOS sounds (made for WallyOS) plus a few of Vector's own.

## [WallyOS 1.3.0](https://github.com/bornaradusin/WallyOS/releases/tag/v1.3.0)

*2026-12-22*

WallyOS 1.3.0 makes him **drive more carefully**, makes him **calmer at night**, makes his **moods show more often**, adds a **screen brightness** setting and turns on a few more of his tricks.

##### Install

- **Already on WallyOS**: nothing to do. He updates himself from this page.
- **From WireOS**: SSH into the robot as root and run:

  ```sh
  update-os https://github.com/bornaradusin/WallyOS/releases/download/v1.3.0/wallyos-1.3.0.ota
  ```

  It downloads and installs in a few minutes and restarts by itself.

You need a Vector with an **unlocked (dev) bootloader** that already runs **WireOS**, and a voice server such as [wire-pod](https://github.com/kercre123/wire-pod) (or [this build of it](https://github.com/bornaradusin/wire-pod)). Your settings, wake word and robot identity are kept. To go back to WireOS, install WireOS's own update the same way.

##### New

- **Screen brightness**: Auto, Low, Medium or High. Medium is the normal brightness and the default. Auto is medium in a lit room and fades to low after about 30 seconds of darkness, then comes back up when the light returns. Set it with the app intent `intent_wally_brightness` (`auto`, `low`, `medium` or `high`). The setting is saved on the robot. He still dims his screen when he sleeps, whatever the setting.
- **Pounce**: when he is excited and off the charger, hold a finger about 5 cm in front of him and move it. He tries to catch it.
- **Look where you look**: he can follow where you are looking ("look over there").
- **Cube spinner** game with his cube (needs a working cube).
- More actions can be started by an app (for example from wire-pod): `intent_play_fistbump`, `intent_wally_highfive`, `intent_wally_rolldice`, `intent_wally_flipcoin`, `intent_wally_rockpaperscissors`, `intent_wally_sing` and `intent_play_keepaway`. Dancing (`intent_imperative_dance`), exploring (`explore_start`), going home (`intent_system_charger`) and coming to you (`intent_imperative_come`) already could. The voice commands work as before.

##### Changed

- **Smarter driving** (from WireOS): his route planning now checks the whole curve of a turn for obstacles. Obstacles stay on his map until he has seen them gone a few times, so one misread no longer makes them vanish. A sudden obstacle needs a few readings before he reacts. He stops a little further from things (16 cm instead of 12 cm) and takes a quick look before driving up to something. He skips the scan-turn when there's no room to turn, and he no longer plans routes through the back of his charger. His deliberate pokes and pushes stay as they were.
- **Safer driving animations**: the humming, hide and seek and low battery animations now move him only about 4 cm instead of up to 19 cm. While exploring, he only hums or grumbles when nothing is close in front of him.
- **Moods show more often**: he looks proud after he docks on his charger, happy after petting, a fist bump or a high five, and lonely after about 45 minutes awake without seeing anyone. Each one plays at most every 45 minutes.
- **A few gentle idles on the charger**: hiccups, a yawn, a sneeze or a daydream now and then, using only his face and head (he doesn't drive or move his lift).

##### Fixed

- **Flickering charger contact**: if the charger contact drops while he is charging and sitting still, he now waits up to a minute for it to come back instead of wandering off half charged. Picking him up or a voice command ends the wait.
- **Going home in the dark**: when the room goes dark while he is off the charger, he now really heads home (this used to fail quietly).
- **Music listening**: his own motor and animation sounds no longer make him stop and listen for music. He only listens on his own after he has been still and quiet for a few seconds and the beat has lasted. He never does this while asleep, at night, or on the charger in the dark. Real music still gets him dancing, and "dance to the beat" works right away.
- **Night**: after waking up in the dark at night, he reacts to the darkness once and goes back to sleep, instead of looking around every 30 seconds for 10 minutes.

## [WallyOS 1.2.1](https://github.com/bornaradusin/WallyOS/releases/tag/v1.2.1)

*2026-12-22*

WallyOS 1.2.1 makes him **start faster** and keeps **no recordings** of what he hears.

##### Install

- **Already on WallyOS**: nothing to do. He updates himself from this page.
- **From WireOS**: SSH into the robot as root and run:

  ```sh
  update-os https://github.com/bornaradusin/WallyOS/releases/download/v1.2.1/wallyos-1.2.1.ota
  ```

  It downloads and installs in a few minutes and restarts by itself.

You need a Vector with an **unlocked (dev) bootloader** that already runs **WireOS**, and a voice server such as [wire-pod](https://github.com/kercre123/wire-pod) (or [this build of it](https://github.com/bornaradusin/wire-pod)). Your settings, wake word and robot identity are kept. To go back to WireOS, install WireOS's own update the same way.

##### Changed

- **Faster start-up**: most of his animations are now stored in the compact format the robot loads quickest. They are the same animations; each one was checked to be identical after the change.
- **No wake word recordings are saved**: he no longer keeps copies of "Hey Wally" and what you say after it on the robot. Old recordings are removed when he starts.
- **Listens for music less often on the charger**: if he listens and hears no beat, he waits 10 minutes before listening on his own again. Real music still gets him dancing, and "dance to the beat" works right away.
- **Keepaway**: removed a duplicate setting, so "play keepaway" looks for his cube and starts the game.
- Diagnostics reporting that WallyOS doesn't use is turned off, as in WireOS.

## [WallyOS 1.2.0](https://github.com/bornaradusin/WallyOS/releases/tag/v1.2.0)

*2026-12-21*

WallyOS 1.2.0 adds a switch for **smoother animations (60 fps)** and brings the latest WireOS updates, including a **faster camera**.

##### Install

- **Already on WallyOS**: nothing to do. He updates himself from this page.
- **From WireOS**: SSH into the robot as root and run:

  ```sh
  update-os https://github.com/bornaradusin/WallyOS/releases/download/v1.2.0/wallyos-1.2.0.ota
  ```

  It downloads and installs in a few minutes and restarts by itself.

You need a Vector with an **unlocked (dev) bootloader** that already runs **WireOS**, and a voice server such as [wire-pod](https://github.com/kercre123/wire-pod) (or [this build of it](https://github.com/bornaradusin/wire-pod)). Your settings, wake word and robot identity are kept. To go back to WireOS, install WireOS's own update the same way.

##### New

- **Smoother animations (60 fps)**: his face and animations can run at 60 frames per second instead of 30. It is **off by default**, because it uses more power and makes him a bit warmer. Turn it on or off in [wire-pod](https://github.com/bornaradusin/wire-pod) 1.0.7 or later (robot settings, **Animations**), or with the app intent `intent_wally_fps60` (`on` or `off`). The choice is saved on the robot, stays after updates, and applies after he restarts.

##### Changed

- **Faster camera**: camera images are processed faster and compressed on their own thread, so he reacts to what he sees a little quicker.
- Built with WireOS's newer toolchain and libraries (OpenCV, TensorFlow Lite, protobuf, Alexa SDK).

## [WallyOS 1.1.1](https://github.com/bornaradusin/WallyOS/releases/tag/v1.1.1)

*2026-12-21*

WallyOS 1.1.1 adds **Mute** to his speaking volume.

##### Install

- **Already on WallyOS**: nothing to do. He updates himself from this page.
- **From WireOS**: SSH into the robot as root and run:

  ```sh
  update-os https://github.com/bornaradusin/WallyOS/releases/download/v1.1.1/wallyos-1.1.1.ota
  ```

  It downloads and installs in a few minutes and restarts by itself.

You need a Vector with an **unlocked (dev) bootloader** that already runs **WireOS**, and a voice server such as [wire-pod](https://github.com/kercre123/wire-pod) (or [this build of it](https://github.com/bornaradusin/wire-pod)). Your settings, wake word and robot identity are kept. To go back to WireOS, install WireOS's own update the same way.

##### Changed

- **Speaking volume**: apps can now set level 0 to mute his voice (app intent `intent_wally_speech_volume`, level 0 to 10). He still moves his face while he talks. "Talk louder" brings his voice back. [wire-pod](https://github.com/bornaradusin/wire-pod) 1.0.6 uses it for Mute on the Volume page.

## [WallyOS 1.1.0](https://github.com/bornaradusin/WallyOS/releases/tag/v1.1.0)

*2026-12-21*

WallyOS 1.1.0 brings **a speaking volume of his own** ("talk louder", "talk quieter"), **eleven new voice games and tricks** (**sing**, **roll a dice**, **flip a coin**, **rock paper scissors**, **high five**, **count to ten**, **magic 8-ball**, **staring contest**, **play dead**, **beatbox** and **goodnight everyone**), and **eight new things he does on his own**: **humming while he drives**, **sneezing**, **chasing his tail**, **sneaking**, **a mirror moment**, **air guitar**, **hide and seek** and **a low-battery grumble**.

The new voice commands need the matching update of [this build of wire-pod](https://github.com/bornaradusin/wire-pod) (it knows the new phrases).

##### Install

- **Already on WallyOS**: nothing to do. He updates himself from this page.
- **From WireOS**: SSH into the robot as root and run:

  ```sh
  update-os https://github.com/bornaradusin/WallyOS/releases/download/v1.1.0/wallyos-1.1.0.ota
  ```

  It downloads and installs in a few minutes and restarts by itself.

You need a Vector with an **unlocked (dev) bootloader** that already runs **WireOS**, and a voice server such as [wire-pod](https://github.com/kercre123/wire-pod) (or [this build of it](https://github.com/bornaradusin/wire-pod)). Your settings, wake word and robot identity are kept. To go back to WireOS, install WireOS's own update the same way.

##### New

- **His own speaking volume**: "Talk louder" / "Speak up" and "Talk quieter" / "Speak softer" change only his voice, in 10 steps. Apps can also set it directly (app intent `intent_wally_speech_volume`, level 1 to 10). By default he talks a bit louder than his other sounds. "Volume up" and "Volume down" still change everything. Both are saved on the robot and stay after a restart or an update.
- **"Sing me a song"**: sings a song from his songbook, a different one each time.
- **"Roll a dice"**: shakes the dice in his arms, throws it, it tumbles across his face and he tells you the number.
- **"Flip a coin"** / **"Heads or tails"**: flicks a coin up, follows it with his eyes and shows heads or tails.
- **"Rock paper scissors"**: three pumps with beeps, then his pick on his face.
- **"Give me a high five"**: lifts his arm all the way up; slap it and he celebrates.
- **"Count to ten"**: counts out loud with a little arm bounce on every number, then a ta-da.
- **"Magic 8-ball"**: shakes himself like the ball, then the answer floats up on his face and he says it.
- **"Staring contest"**: stares you down, his eyes start to tremble, and he loses dramatically.
- **"Play dead"**: gasps, wobbles, flops over with X eyes, then pops back up with a giggle.
- **"Beatbox"**: beatboxes with his own beeps, head bobbing to the beat.
- **"Say goodnight to everyone"**: looks around, waves and says "Goodnight everyone!", then drives to his charger and goes to sleep.
- **Humming while he drives around**: a tune from his songbook (Can-Can, In the Hall of the Mountain King, Beethoven's 5th, Danny Boy, Frère Jacques).
- **Sneezing**: "ah... ah... CHOO!" with a jolt.
- **Chasing his tail**: spots his back light, spins after it and gets dizzy.
- **Sneaking**: a slow tiptoe with shifty eyes.
- **Mirror moment**: catches his reflection, gasps, admires himself and winks.
- **Air guitar**: strums with his arm and head-bangs to a riff.
- **Hide and seek**: turns away, rolls off, covers his eyes and counts, then turns back and says "Found you!" when he sees you.
- **Low-battery grumble**: when his battery is getting low he gets droopy, grumbles and trudges along slowly.
- **New sounds** in Vector's style: sneeze, humming, giggle, gasp, ta-da, beatbox, "found you", air guitar and more.
- **Pictures on his face** for the games: dice, coin, rock, paper, scissors, magic 8-ball answers and X eyes.

##### Changed

- The things he does on his own each wait 20 to 45 minutes before they can happen again, so they stay a surprise.
- **WallyOS everywhere**: his info screen shows "WallyOS" and its version, his built-in web pages are called WallyOS, and the system calls itself WallyOS instead of the base image's name.
- Voice commands that don't need driving (dice, coin, rock paper scissors, count, magic 8-ball, staring contest, beatbox) also work on his charger without him driving off.

##### Fixed

- **Shaking him** no longer crashes him between November and February: the winter snow-globe reaction now loads its animations properly.

## [WallyOS 1.0.0](https://github.com/bornaradusin/WallyOS/releases/tag/v1.0.0)

*2026-12-21*

WallyOS 1.0.0 is the first public WallyOS release for Vector: **Viccyware's personality on top of WireOS**, the **"Wally" wake word**, **amber-gold eyes**, a **solar-charge boot screen**, **Wally's own behaviours, animations and sounds**, a **listening fix** so you can interrupt him, and **automatic updates from GitHub**.

##### Install

- **Already on WallyOS**: nothing to do. He updates himself from this page.
- **From WireOS**: SSH into the robot as root and run:

  ```sh
  update-os https://github.com/bornaradusin/WallyOS/releases/download/v1.0.0/wallyos-1.0.0.ota
  ```

  It downloads and installs in a few minutes and restarts by itself.

You need a Vector with an **unlocked (dev) bootloader** that already runs **WireOS**, and a voice server such as [wire-pod](https://github.com/kercre123/wire-pod) (or [this build of it](https://github.com/bornaradusin/wire-pod)). Your settings, wake word and robot identity are kept. To go back to WireOS, install WireOS's own update the same way.

##### New

- **Viccyware merged into WireOS**: Viccyware's eye drawing, behaviours, user intents, animations and sounds, with WireOS filling the gaps. Every animation has one copy and all of them play. Includes **Play keepaway** by voice and the snow-globe reaction.
- **"Wally" wake word**: his own wake word model, at a higher sensitivity (0.80) so he hears it more easily. A custom wake word you set on the robot still takes priority. The unused "Hey Cozmo" wake word is gone.
- **Amber-gold eyes** by default.
- **Solar-charge boot screen** while he starts up, and a Wally picture in place of the WireOS splash before it.
- **WallyOS on his screens**: WallyOS names on the info and fault screens.
- **Wally lights**: one backpack light set in Wally yellow for listening (a bright yellow chase across the three lights), thinking, idle, petting, sleeping and dancing. Charging, offline, muted and other status lights keep their colours.
- **On his charger**: solar recharge, soaking up the light (daytime only, every 40 minutes at most).
- **While exploring**: treasure hunt, tidy-up sweep, sniffing around, getting startled by his own shadow, daydreaming, patrolling and a curious peek. They take turns in one random slot, so he doesn't do them back to back.
- **Moods**: happy wiggle, grumpy huff, feeling lonely and feeling proud, when he really feels that way. Hiccups and a stretch and yawn when he's idle.
- **With you**: peekaboo, getting shy, wanting attention ("Pet me!"), copying you, and sweet lines and compliments said to your face while he follows you with his eyes.
- **His own sounds** for all of the above, made in Vector's sound style from his own sounds and new ones.
- **Petting**: WireOS's end-of-petting animations and a colour-swapping petting light.
- **Updates from GitHub**: WallyOS robots update themselves from the WallyOS releases page.

##### Changed

- **Voice and volume**: WireOS's voice settings are kept; the default volume is 3.
- **Charging**: he stays on the charger up to 90 minutes, for bigger replacement batteries.

##### Fixed

- **Listening**: saying "Wally" or pressing his button while he answers now starts listening again straight away, and the wake word has more time to be picked up by what he's doing.
- **Crashes**: a vic-anim crash and a crash in the sound engine (both from Viccyware).

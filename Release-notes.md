# Release notes

Every release, newest first. This page updates itself when a release is published; downloads are on the [releases page](https://github.com/bornaradusin/WallyOS/releases).

## [WallyOS 1.3.7](https://github.com/bornaradusin/WallyOS/releases/tag/v1.3.7)

*2026-12-26*

WallyOS 1.3.7: one-click updates from wire-pod, scan lines and face overlays.

Use wire-pod 1.2.7 or newer for the new settings.

##### Install

- **Any Vector**: open the [WallyOS setup page](https://bornaradusin.github.io/WallyOS/setup/) in Chrome or Edge on a computer or Android phone. It pairs the robot, unlocks it if needed, installs WallyOS and connects it to wire-pod.
- **Already on WallyOS**: nothing to do. He updates himself from this page.
- **From WireOS**: SSH into the robot as root and run:

  ```sh
  update-os https://github.com/bornaradusin/WallyOS/releases/download/v1.3.7/wallyos-1.3.7.ota
  ```

  It downloads and installs in a few minutes and restarts by itself.

For the SSH install you need an **unlocked (dev)** Vector that already runs **WireOS**. Either way you need a voice server such as [wire-pod](https://github.com/kercre123/wire-pod) (or [this build of it](https://github.com/bornaradusin/wire-pod)). Your settings, wake word and robot identity are kept. To go back to WireOS, install WireOS's own update the same way.

##### New

- Update button in wire-pod, under Robot & network: when a newer WallyOS is out, one click and he downloads and installs it straight away, then restarts by himself on the new version. wire-pod shows the progress. If something on the robot stops updates (a developer install or an update-off file), wire-pod says what.
- Scan lines setting in wire-pod, under Screen & eyes: off, faint, light or normal.
- Face overlay setting in wire-pod, under Screen & eyes: a picture inside his eyes that moves with them: pride flags, a frog, a rainbow, a galaxy, or your own 184 x 96 picture, with its opacity. Overlays from WireOS.
- Home Assistant (WallyOS integration 1.2.0): his WallyOS update with Install, scan lines and face overlay.

##### Fixed

- When he already ran the newest version, every update check was logged as a failed download.

## [WallyOS 1.3.6](https://github.com/bornaradusin/WallyOS/releases/tag/v1.3.6)

*2026-12-26*

WallyOS 1.3.6: bedtime and wake-up time, sound and animation style switches, and power buttons in wire-pod.

Use wire-pod 1.2.5 or newer for the new settings.

##### Install

- **Any Vector**: open the [WallyOS setup page](https://bornaradusin.github.io/WallyOS/setup/) in Chrome or Edge on a computer or Android phone. It pairs the robot, unlocks it if needed, installs WallyOS and connects it to wire-pod.
- **Already on WallyOS**: nothing to do. He updates himself from this page.
- **From WireOS**: SSH into the robot as root and run:

  ```sh
  update-os https://github.com/bornaradusin/WallyOS/releases/download/v1.3.6/wallyos-1.3.6.ota
  ```

  It downloads and installs in a few minutes and restarts by itself.

For the SSH install you need an **unlocked (dev)** Vector that already runs **WireOS**. Either way you need a voice server such as [wire-pod](https://github.com/kercre123/wire-pod) (or [this build of it](https://github.com/bornaradusin/wire-pod)). Your settings, wake word and robot identity are kept. To go back to WireOS, install WireOS's own update the same way.

##### New

- Bedtime and wake-up time: at bedtime he goes to his charger and sleeps, and noises, pokes or the lights don't wake him before the wake-up time. "Hey Wally" and touching him still do. Set them under Sleep & behaviour in wire-pod.
- Style switches: turn the Viccyware or WallyOS animations and sounds on or off. Vector's own are always on. Turn on Test features under Robot & network in wire-pod to see them.
- Restart and Power off buttons in wire-pod, under Robot & network.
- Robot count three times a day, so a robot that updated overnight shows its new version the same day.

##### Fixed

- "How bad are you?" showed dark yellow devil eyes instead of red.
- The Wild West sunset was drawn in his eye colour.
- His eyes were drawn over the dice, coin, rock paper scissors, magic 8-ball, play dead and solar panel pictures.
- Pictures on his face were too dark.

## [WallyOS 1.3.5](https://github.com/bornaradusin/WallyOS/releases/tag/v1.3.5)

*2026-12-26*

WallyOS 1.3.5: 15 new tricks and games, moods, Habitat mode, and more variety in his idle tricks.

Use wire-pod 1.2.3 or newer: it brings the new voice phrases, the Habitat mode switch and the lighter Home Assistant link. wire-pod 1.2.2 still works, just without that saving.

##### Install

- **Any Vector**: open the [WallyOS setup page](https://bornaradusin.github.io/WallyOS/setup/) in Chrome or Edge on a computer or Android phone. It pairs the robot, unlocks it if needed, installs WallyOS and connects it to wire-pod.
- **Already on WallyOS**: nothing to do. He updates himself from this page.
- **From WireOS**: SSH into the robot as root and run:

  ```sh
  update-os https://github.com/bornaradusin/WallyOS/releases/download/v1.3.5/wallyos-1.3.5.ota
  ```

  It downloads and installs in a few minutes and restarts by itself.

For the SSH install you need an **unlocked (dev)** Vector that already runs **WireOS**. Either way you need a voice server such as [wire-pod](https://github.com/kercre123/wire-pod) (or [this build of it](https://github.com/bornaradusin/wire-pod)). Your settings, wake word and robot identity are kept. To go back to WireOS, install WireOS's own update the same way.

##### New

- Idle tricks don't repeat as often, and the same one never comes twice in a row while others can run.
- Snake game at most every few hours, and never at night or in the dark.
- More cute idles on the charger in the evening while the room is lit; lights off means bedtime.
- Songs, fist bumps and keepaway at most every 20 minutes to an hour.
- "Sing a song" picks a different song than the last two.
- When his battery is low and he can't find his charger, he asks for help and goes to sleep. Picking him up, touching him or putting him on the charger starts the search again.
- He has moods: ignore him for a long time or handle him roughly and he gets a bit grumpy; pet him, talk to him or play with him and he cheers up.
- Messages and announcements play as soon as they arrive, day or night.
- Remembers what he did recently even after a restart, so he doesn't repeat himself.
- Habitat mode switch in wire-pod: he stays fully playful and just treats white lines as the edge (works on a desk with lines, no walls needed).
- The setup page sees when a robot already runs the newest WallyOS and skips the install.
- A "don't auto-update" setting left over from another firmware is cleared once, so WallyOS updates arrive.
- Sleeps more calmly at night: no stirring.
- Snores for a few seconds as he falls asleep, then sleeps quietly.
- A bad eye colour setting falls back to the default colour.
- Peekaboo: hide your face and show it again, and he says "Peekaboo!".
- Ticklish: a few quick taps on his back make him giggle and wriggle.
- "Let's play hide and seek": he covers his eyes, counts, then comes looking for you.
- "Come here" has new ways to answer: an eager start, a happy hello when he gets to you, and sometimes "Coming!" or "Here I am!".
- "Cheer for me": pom-pom arms, a cheer and a happy spin.
- When he gets close to his temperature limit he wilts, fans himself with his arm and rests until he has cooled down.
- "It's my birthday": confetti, a party spin, and he sings Happy Birthday.
- "Freeze!": he stops dead with frozen eyes, then wobbles back to life.
- Say "bless you" after he sneezes and he thanks you.
- Shout "boo!" while he has the hiccups and the fright cures them.
- "Give me a kiss": a wink, a smooch, and his eyes turn into hearts.
- "Be a fire truck": he does his fire truck siren, and sometimes does it by himself.
- Animal impressions: "be a dog", "be a cat" or "do an animal", and now and then on his own.
- "Let's work out": he lifts weights with his arm, strong or tired depending on his mood and battery. When he is lively he works out by himself too.
- "Are you hungry?": he munches a pretend snack, and has one by himself when his battery gets lower.
- Wild West whistle: he whistles a cowboy tune with a dance and cowboys on his screen; say "how does the wild west sound".
- "How does formula one sound?": he revs like an F1 car, the screen rushes past behind his eyes, and he flicks on every gear shift.
- "How bad are you?": red devil eyes with little horns, and he says it twice.
- Runs cooler: less work while he's idle.
- Looks for faces once a second when nobody is around, and five times a second when someone is in view.
- Tells Home Assistant when he is touched, picked up, charging or on his charger only when it changes, so wire-pod no longer keeps a busy connection open to him (needs wire-pod 1.2.3).

##### Fixed

- The glitchy-eyes moment came far too often when he saw a face.
- The camera view kept running after you left it.
- Snoring, slurping while eating and three bored-moment animations played no sound.
- In some of his own animations the left eye wasn't a mirror of the right (grumpy, lonely, focused, droopy and scheming looks, and the swapped versions of his tricks).
- His own sounds played louder than Vector's.
- Some of his own animations held his head lower than Vector's do.
- The volume setting now controls all his sounds evenly.

## [WallyOS 1.3.4](https://github.com/bornaradusin/WallyOS/releases/tag/v1.3.4)

*2026-12-23*

WallyOS 1.3.4: messages from Home Assistant, voice commands come first, and a new system layer under WallyOS.

##### Install

- **Any Vector**: open the [WallyOS setup page](https://bornaradusin.github.io/WallyOS/setup/) in Chrome or Edge on a computer or Android phone. It pairs the robot, unlocks it if needed, installs WallyOS and connects it to wire-pod.
- **Already on WallyOS**: nothing to do. He updates himself from this page.
- **From WireOS**: SSH into the robot as root and run:

  ```sh
  update-os https://github.com/bornaradusin/WallyOS/releases/download/v1.3.4/wallyos-1.3.4.ota
  ```

  It downloads and installs in a few minutes and restarts by itself.

For the SSH install you need an **unlocked (dev)** Vector that already runs **WireOS**. Either way you need a voice server such as [wire-pod](https://github.com/kercre123/wire-pod) (or [this build of it](https://github.com/bornaradusin/wire-pod)). Your settings, wake word and robot identity are kept. To go back to WireOS, install WireOS's own update the same way.

##### New

- **Messages from Home Assistant**: he tells you a message came in, shows it in large letters in his eye colour, and offers to read it out.
- **Announcements from Home Assistant**: a chime and a hop, then he reads it out.
- Messages wait until he's done listening, and until morning unless urgent.
- **Back-button options**: a single press can listen, run a Home Assistant action, mute, or tell the time and weather.
- **Back-light packs**: lights from WallyOS, Anki, WireOS, Viccyware, purplOS, redOS, RainbOS and ClaudOS, or your own colour and pattern for each state.
- Tells wire-pod when he falls asleep or wakes up, and his battery, CPU and head temperatures.
- Shows the WallyOS version instead of the internal number.
- **Voice commands come first**: pouncing, petting and flinches don't interrupt something you asked him to do.
- **Back to your command after a scare**: after a fright like a cliff edge, he goes back to what you asked.
- **Restarts by himself after a Bluetooth install.**
- **New system layer** under WallyOS:
  - zram: compressed memory, more headroom when memory runs short
  - his own SSH host keys, made on first start (the root login key is unchanged)
  - old crash reports deleted after 14 days
  - leaner: no developer tools, smaller logs in memory
  - automatic updates allowed

##### Fixed

- Face learning turned only a few degrees to look for the person.
- Face learning could delete someone he already knew.

##### Removed

- Alexa leftovers removed completely (settings, console options, wake-word model, screens, animations and sounds)
- Debug-log upload to Anki's old servers removed
- No more Anki addresses: when no server is set, he looks for wire-pod, and the network check pings wire-pod

## [WallyOS 1.3.3](https://github.com/bornaradusin/WallyOS/releases/tag/v1.3.3)

*2026-12-23*

WallyOS 1.3.3 gives Wally more of Anki's own sounds.

##### Install

- **Any Vector**: open the [WallyOS setup page](https://bornaradusin.github.io/WallyOS/setup/) in Chrome or Edge on a computer or Android phone. It pairs the robot, unlocks it if needed, installs WallyOS and connects it to wire-pod.
- **Already on WallyOS**: nothing to do. He updates himself from this page.
- **From WireOS**: SSH into the robot as root and run:

  ```sh
  update-os https://github.com/bornaradusin/WallyOS/releases/download/v1.3.3/wallyos-1.3.3.ota
  ```

  It downloads and installs in a few minutes and restarts by itself.

For the SSH install you need an **unlocked (dev)** Vector that already runs **WireOS**. Either way you need a voice server such as [wire-pod](https://github.com/kercre123/wire-pod) (or [this build of it](https://github.com/bornaradusin/wire-pod)). Your settings, wake word and robot identity are kept. To go back to WireOS, install WireOS's own update the same way.

##### New

- **More variety:** 40+ of Anki's own sounds that shipped on Vector but were never played (about 170 recordings) turn up every so often as extra choices next to the usual ones:
  - Cozmo-style grumbles when he is annoyed
  - a longer startled jolt of his treads
  - waking-up sounds and a big yawn when he goes to sleep or stretches
  - little counting chirps among the timer beeps
  - laughs and groans when he wins or loses at blackjack, snake or the staring contest
  - "off we go" and "here we are" while he explores
  - sad sighs when his battery is low
  - a curious "huh?" when he hears a sound
  - happy squeaks while you pet him
  - Cozmo's hiccup among his own hiccups
- **Head and arm movements that were silent have sound.** 40 head and arm moves that Anki left without a sound play a matching Vector head or arm sound.
- **Thinking:** while he waits for an answer he sometimes gives a quiet, short "hmm". It stops as soon as the answer arrives.
- **Power off and restart** end with Vector's own power-off sound.
- **Eyes:** about one in ten idle blinks, glances and squints uses Anki's extra eye sounds.
- **Holiday lights:** from 1 December to 6 January he puts on Anki's holiday lights show by himself every one to three hours (off the charger).
- wire-pod's robot page shows the settings saved on the robot.
- His log goes to wire-pod, which keeps the last 7 days (Remote log: off or your own server also work).

All of these are sounds and animations that were already on the robot; nothing extra is downloaded.

## [WallyOS 1.3.2](https://github.com/bornaradusin/WallyOS/releases/tag/v1.3.2)

*2026-12-22*

WallyOS 1.3.2: come to my hand, better hearing, better sight in the dark and a lot more.

##### Install

- **Any Vector**: open the [WallyOS setup page](https://bornaradusin.github.io/WallyOS/setup/) in Chrome or Edge on a computer or Android phone. It pairs the robot, unlocks it if needed, installs WallyOS and connects it to wire-pod.
- **Already on WallyOS**: nothing to do. He updates himself from this page.
- **From WireOS**: SSH into the robot as root and run:

  ```sh
  update-os https://github.com/bornaradusin/WallyOS/releases/download/v1.3.2/wallyos-1.3.2.ota
  ```

  It downloads and installs in a few minutes and restarts by itself.

For the SSH install you need an **unlocked (dev)** Vector that already runs **WireOS**. Either way you need a voice server such as [wire-pod](https://github.com/kercre123/wire-pod) (or [this build of it](https://github.com/bornaradusin/wire-pod)). Your settings, wake word and robot identity are kept. To go back to WireOS, install WireOS's own update the same way.

##### New

- **"Hey Wally, come to my hand"**: he finds you, drives to your hand and stops gently in front of it. Then he nuzzles it, holds it, gets shy, or asks to be picked up ("Pick me up!", "Can I have a cuddle?"), with a "Yay!" when you do.
- **He asks to be picked up on his own** when he sees someone he knows close by (at most every 30 to 60 minutes, never on the charger).
- **He looks at you before taking a photo** for "what am I holding?" and "what do you see?".
- **"Hey Wally, power off" / "restart"**: he says goodnight or "be right back!", then switches off or restarts.
- **Snake**: he sometimes plays Anki's snake game on his face screen (at most once an hour).
- **Flashlight eyes**: his eyes turn bright white while he looks for his charger in the dark.
- **Speech glow**: his back lights pulse with his words while he talks.
- **Sixteen new dance moves**, three new dances and a light show dance.
- **Getting unstuck**: gentle wiggles and shuffles when his treads spin without moving, and help is asked only if none work.
- **Settings on the wire-pod robot page**: longest question (3 to 15 s), end-of-question pause, speech glow, a second network name (`Wally.local`) and a remote log with a vitals line every minute.
- **Robot count**: once a day an anonymous message counts the robots running WallyOS, shown on the [count page](https://bornaradusin.github.io/WallyOS/count/). It sends only the WallyOS version, the country of the internet connection and a code that changes every day. No name, serial number or IP address is stored.
- More of Anki's own unused animations play as extra variants.

##### Hearing

- Commands said in one breath ("Hey Wally, what time is it") are heard in full.
- Soft wake words are heard better, also while he drives.
- Wake word sensitivity 0.85 and up to 8 seconds to say a command.

##### Low light

- A brighter camera picture in the dark, so he finds faces more easily.

##### Fixed

- Voice commands were ignored after a big fright until he went back to the charger.
- Picking him up off the charger counted as a drop.
- The charger grace minute restarted over and over.
- The "pew" sound on every touch while petting.
- Some animations switched eye size mid-clip, and large eyes were cut off at the screen edges.
- High five didn't look for you first.

##### Removed

- Alexa and Anki's old usage and crash reporting, which no longer had anything to talk to.

Thanks to gdh's [1.6-claude](https://gitlab.com/gdh/victor-1.6-claude) for speech glow, the dances, getting unstuck, the remote log and the robot count idea, and to Victor-Rebuild for the snake ideas.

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

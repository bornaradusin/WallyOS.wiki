# WallyOS guide

[Repository](https://github.com/bornaradusin/WallyOS) · [Downloads](https://github.com/bornaradusin/WallyOS/releases)

**On this page:** [Features](#whats-new) · [Habitat mode](#habitat-mode-135) · [Bedtime](#bedtime-and-wake-up-time-136) · [Style switches](#style-switches-136) · [Scan lines and face overlays](#scan-lines-and-face-overlays-137) · [Update button](#update-button-137) · [Home Assistant](#home-assistant-134) · [Ideas](#ideas-welcome) · [Requirements](#requirements) · [Build and install](#install) · [Source](#source) · [Credits](#credits)

WallyOS is custom firmware for the Anki / Digital Dream Labs **Vector** robot, and a complete firmware of its own:
its own Linux system (WallyOS Linux), its own personality with new behaviours, moods, games and sounds, its own look
(amber-gold eyes, a solar-charge boot screen, the wake word "Hey Wally"), and its own tools: a setup page for any
Vector, automatic updates, a Home Assistant integration and a wire-pod build with WallyOS settings.

It runs on its own Linux system, **WallyOS Linux**, with Wally's own programs on top. It started from
[WireOS](https://github.com/os-vector/wire-os-victor)'s code, brings over the playful features, animations and sounds of
[Viccyware](https://github.com/The-Viccyware-Group/Viccyware), and keeps the voice features, so he can still answer
questions through [wire-pod](https://github.com/kercre123/wire-pod).

## What's new

### Behaviours
Twenty new animations, each with its own sound, mixed in with Vector's own behaviours (none of them replace anything):

| When | What he does |
|---|---|
| **With you** | Peekaboo, gets shy, copies you, tells you you're beautiful (with a giggle), says sweet things ("You make me happy!", "You're my favourite human!"), and sometimes asks for attention: "Pet me!" or "Pick me up, I need some love!" |
| **Exploring** | Sniffs around, gets startled, daydreams, goes on patrol, tidies up, finds treasure, peeks at things curiously |
| **Moods** | A happy wiggle after petting, a fist bump or a high five, grumbles when he's frustrated, gets lonely after about 45 minutes without seeing anyone, looks proud after docking on his charger. Ignore him for a long time or handle him roughly and he gets a bit grumpy; pet him, talk to him or play with him and he cheers up (1.3.5) |
| **Idle** | Hiccups, stretches and yawns (also on the charger, using only his face and head), plays snake on his face (1.3.2) |
| **On the charger** | Solar recharge (daytime only) |
| **On his own** | Hums a tune while he drives, sneezes, chases his tail, sneaks around, admires himself in a mirror, plays air guitar, plays hide and seek ("Found you!"), and grumbles when his battery gets low |
| **Tricks** | Pounces on a finger held in front of him, looks where you look, plays the cube spinner game, chases a laser dot on the floor (1.3.1, not yet tested with a real laser), comes to your hand and asks to be picked up (1.3.2) |
| **Voice games** | Come to my hand, sing, roll a dice, flip a coin, rock paper scissors, high five, count to ten, magic 8-ball, staring contest, play dead, beatbox, goodnight everyone (see [Voice commands](Voice-commands)) |

Each behaviour has a cooldown, so they stay a nice surprise rather than a routine. Since 1.3.5 the same idle trick never
comes twice in a row while others can run, and he remembers what he did recently even after a restart. Snake comes at
most every few hours and never at night or in the dark; songs, fist bumps and keepaway at most every 20 minutes to an
hour; "sing a song" picks a different song than the last two.

### Tricks and games (1.3.5)
Fifteen new tricks and games. Most can be asked for by voice (see [Voice commands](Voice-commands)), and some he also
does by himself:

| Trick | What he does |
|---|---|
| **Peekaboo** | Hide your face and show it again, and he says "Peekaboo!" |
| **Ticklish** | A few quick taps on his back make him giggle and wriggle |
| **Hide and seek** | He covers his eyes, counts, then comes looking for you |
| **Come here** | New ways to answer: an eager start, a happy hello when he gets to you, and sometimes "Coming!" or "Here I am!" |
| **Cheer** | Pom-pom arms, a cheer and a happy spin |
| **Too hot** | Close to his temperature limit he wilts, fans himself with his arm and rests until he has cooled down |
| **Birthday** | Confetti, a party spin, and he sings Happy Birthday |
| **Freeze** | He stops dead with frozen eyes, then wobbles back to life |
| **Bless you** | Say "bless you" after he sneezes and he thanks you |
| **Boo** | Shout "boo!" while he has the hiccups and the fright cures them |
| **Kiss** | A wink, a smooch, and his eyes turn into hearts |
| **Fire truck** | His fire truck siren, sometimes by himself |
| **Animal impressions** | A dog, a cat or another animal, and now and then on his own |
| **Workout** | He lifts weights with his arm, strong or tired depending on his mood and battery; when he is lively he works out by himself too |
| **Snack** | He munches a pretend snack, and has one by himself when his battery gets lower |

He also has three voice tricks: a **Wild West whistle** (a cowboy tune with a dance and cowboys on his screen), a
**Formula One** rev (the screen rushes past behind his eyes and he flicks on every gear shift) and **"How bad are you?"**
(red devil eyes with little horns).

### Sounds
His own sounds for everything above, made new in Vector's style or remixed from Vector's own sounds: a happy tune,
grumble, lonely hello, proud ta-da, sniff, startle squeak, dreamy hum, patrol beep, shy giggle, pick-me chirps, sneeze,
hums, gasp, beatbox, "found you" and more. Since 1.3.5 his own sounds play at the same volume as Vector's.

### Look and feel
- **Amber-gold eyes** by default (you can still pick any colour in the app).
- **Solar charge boot screen** while he starts up.
- **"Hey Wally" wake word** built in, with higher sensitivity (1.3.2 and later; earlier versions listen for "Wally"). A custom wake word you set yourself still takes priority.
- **Speech glow** (1.3.2): his back lights pulse with his words while he talks.
- **Better listening:** saying the wake word again, or pressing his button, while he's answering makes him listen again straight away.
- **Smoother animations (60 fps), optional:** off by default, because it uses more power and makes him warmer. Turn it on or
  off on the robot's **WallyOS extras** settings page in [my wire-pod build](https://github.com/bornaradusin/wire-pod) (1.0.7 or
  later), or with the app intent `intent_wally_fps60` (`on` / `off`). It's saved on the robot and applies after he restarts.
  Turn it off again if he runs warm.

### Under the hood
- **Screen brightness:** Auto, Low, Medium (default) or High, with the app intent `intent_wally_brightness`
  (`auto` / `low` / `medium` / `high`). Auto dims his screen after about 30 seconds in a dark room. It's saved on the robot.
- **Smarter driving:** better obstacle checks when planning a route, obstacles don't vanish from his map after one
  misread, he stops a bit further from things, takes a quick look before driving up to something, and keeps clear of the
  back of his charger. His driving animations move only a few centimetres, and only when nothing is close in front.
- **Charger contact:** if the contact flickers while he charges, he waits up to a minute for it to come back instead of
  wandering off half charged.
- **Calmer at night:** after waking in the dark at night he reacts once and goes back to sleep. Since 1.3.5 he doesn't
  stir in his sleep, snores for a few seconds as he falls asleep and then sleeps quietly. On the charger in the evening
  he does more cute idles while the room is lit; lights off means bedtime.
- **Music:** he only stops to listen for music when he has been still and quiet and the beat has lasted a few seconds,
  never at night or on the charger in the dark.
- **App actions:** fist bump, high five, dice, coin, rock paper scissors, sing, keepaway, dance, explore, go home and
  come here can be started by an app (see [Voice commands](Voice-commands)).
- **Faster start-up:** most animations are stored in a compact format, so he is ready in about half the time.
- **No recordings:** no wake word or voice audio is saved on the robot; old recordings are cleared when he starts.
- **Fixes:** shaking him in winter no longer crashes him, adding a face from wire-pod works, keepaway uses one correct copy.
- **1.3.2:** hears you better (also while he drives), sees better in the dark, gets unstuck gently, answers to `Wally.local`
  on your network, can send his log to a log server, and Alexa and Anki's old usage reporting are removed.
- **1.3.4:** voice commands come before pouncing and other reactions, face learning looks around properly and
  never deletes someone he knows, and he shows "WallyOS 1.3.4" instead of the internal version number.
- **1.3.5:** messages and announcements play as soon as they arrive, day or night; when his battery is low and he can't
  find his charger, he asks for help and goes to sleep (picking him up, touching him or putting him on the charger starts
  the search again); the setup page skips the install when he already runs the newest WallyOS; a "don't auto-update"
  setting left over from another firmware is cleared once; his left and right eyes mirror each other in all of his own
  animations.
- **1.3.6:** pictures on his face (devil eyes, the Wild West sunset) show in their own colours at full brightness, and his
  eyes move off screen while a picture shows.
- **Runs cooler (1.3.5):** he looks for faces once a second when nobody is around and five times a second when someone
  is in view, and does less work while idle, so he runs cooler awake and asleep.
- **Newer toolchain:** faster camera processing and newer libraries.

### WallyOS Linux
WallyOS has its own Linux system ([wallyos-system](https://github.com/bornaradusin/wallyos-system)) under Wally's programs.
Its releases are named after the robot software they are built on: WallyOS 1.3.7 uses **WallyOS System 3.0.2.122d**.
- **Firmware name:** the system itself is called WallyOS.
- **Compressed memory (zram):** more headroom when memory runs short.
- **Leaner:** release images leave out developer tools and kernel debug info, and the kernel copy in /boot is gone.
- **Smaller logs in memory:** the journal's RAM copy is capped at 2 MB.
- **Unique SSH keys:** every robot makes its own host keys on first start instead of sharing the same ones.
- **Tidy:** crash reports older than 14 days are deleted automatically.
- **Automatic updates** are on, so WallyOS keeps itself up to date. Since 1.3.7, one click on **Update** in wire-pod gets a
  new version straight away.

### Habitat mode (1.3.5)
For a desk or floor with white lines and no walls. With Habitat mode on, white lines are his edge: he stays as playful as
anywhere else and backs off when he reaches a line, except on the way to his charger. With it off, lines mean nothing.

Turn it on or off on the robot's page in [my wire-pod build](https://github.com/bornaradusin/wire-pod) (1.2.1 or later):
Robots, then the robot, **Sleep & behaviour** tab, **Habitat mode**: On or Off. It's saved on the robot.

### Bedtime and wake-up time (1.3.6)
At bedtime he goes to his charger and sleeps. Until the wake-up time, noises, pokes and the lights coming on don't wake
him and he doesn't get up to look for people; "Hey Wally", touching him, picking him up, timers and messages still do.
At the wake-up time he gets up by himself. With no bedtime set he keeps his usual night (21:00 to 07:00).

Set it on the robot's page in [my wire-pod build](https://github.com/bornaradusin/wire-pod) (1.2.5 or later):
**Sleep & behaviour** tab, **Bedtime** and **Wake-up time**. The **Robot & network** tab has **Restart** and
**Power off** buttons, each asks first.

### Style switches (1.3.6)
Wally's animations and sounds come from three places: Vector's own (through WireOS), Viccyware's Cozmo-like ones and
WallyOS's own. The **Viccyware** and **WallyOS** switches turn those groups on or off; Vector's own are always on. With
a style off he picks from the rest, and a moment that only has animations of styles that are off plays as before.
Changes show within a second, no restart.

They are a test feature: on the robot's page in wire-pod 1.2.5 or later, turn on **Test features** on the
**Robot & network** tab, then open the **Test features** tab.

### Scan lines and face overlays (1.3.7)
On the robot's page in wire-pod 1.2.6 or later, **Screen & eyes** tab:
- **Scan lines:** off, faint, light or normal (normal is Vector's usual look).
- **Face overlay:** a picture inside his eyes that moves with them: the lesbian, gay, bi, trans and pan flags, a frog, a
  rainbow, a galaxy (all from WireOS), or **My picture**: upload your own 184 x 96 JPEG. The **opacity** slider sets how
  strongly it shows.

Changes show straight away, no restart.

### Update button (1.3.7)
WallyOS looks for updates by itself every hour and installs them; the new version starts at his next restart. On the
robot's page in wire-pod 1.2.7 or later, **Robot & network** tab, **WallyOS update** shows his version and the newest
release. The **Update** button is greyed out while he runs the newest. When a newer one is out, one click and he
downloads and installs it, then restarts by himself on the new version; the button shows the progress. **Check now**
looks on GitHub again. If something on the robot stops updates (a developer install or an update-off file), wire-pod
says what.

### Home Assistant (1.3.4)
With [my wire-pod build](https://github.com/bornaradusin/wire-pod) 1.2.0 or later and the
[WallyOS integration](https://github.com/bornaradusin/wire-pod-homeassistant), each robot becomes a device in Home Assistant:
- **Message:** he tells you a message came in, shows it in large letters in his eye colour, and offers to read it out.
- **Announce:** a chime and a hop, then he reads it out. Messages wait until morning unless they're urgent.
- **Sensors:** battery level and voltage; battery, CPU and head temperatures; charging, on charger, asleep, touched and picked up.
  Since WallyOS 1.3.5 he sends touched, picked up, charging and on charger himself when they change, so wire-pod 1.2.3
  or later no longer keeps a busy connection open to him.
- **Back button:** a single press can listen, run a Home Assistant script, scene or switch, mute, or tell the time and weather.
- **Back lights:** light packs from WallyOS, Anki, WireOS, Viccyware, purplOS, redOS, RainbOS and ClaudOS, or your own
  colour and pattern for each state.
- **Settings** (integration 1.2.0, wire-pod 1.2.6): Habitat mode, the style switches, bedtime and wake-up time, scan lines,
  face overlay and its opacity, and **Restart** and **Power off** buttons.
- **WallyOS update** (integration 1.2.0, WallyOS 1.3.7): his version and the newest release; **Install** updates him in one go, restart included.

Install the integration from the Home Assistant Marketplace (custom repository
`https://github.com/bornaradusin/wire-pod-homeassistant`), then add **WallyOS** under Settings → Devices & services with
the access key from wire-pod's **Home Assistant** page.

### Brought over from Viccyware
Cozmo-style face and eyes, extra reactions, games, singing, performances, behaviour tuning, no snoring at night,
sleeping backpack lights and keepaway fixes. The sound banks are merged so every Viccyware sound plays *and* his
voice keeps working.

## Community

Join the [Discussions](https://github.com/bornaradusin/WallyOS/discussions):
- **[Ideas](https://github.com/bornaradusin/WallyOS/discussions/categories/ideas):** suggest something new for Wally,
  and give a thumbs up to the ideas you'd like most.
- **[Q&A](https://github.com/bornaradusin/WallyOS/discussions/categories/q-a):** help with setup, wire-pod or anything
  that isn't a bug.
- **[Show and tell](https://github.com/bornaradusin/WallyOS/discussions/categories/show-and-tell):** photos, videos and
  fun things your robot did.
- **[Announcements](https://github.com/bornaradusin/WallyOS/discussions/categories/announcements):** every new release.

Something broken? [Report a bug](https://github.com/bornaradusin/WallyOS/issues/new/choose).

## Robot count

Three times a day, at a random time, a WallyOS robot sends one small message so we can see how many robots run WallyOS:
[the robot count page](https://bornaradusin.github.io/WallyOS/count/). It sends only the WallyOS version, the country
(of its internet connection; the address isn't stored) and an anonymous code that changes every day, so each robot counts once a day. No name, serial number or IP address is
stored; addresses are only kept as salted hashes for the day, to stop fake counts. It is part of WallyOS and always on.

## Requirements

- Any Vector. The [setup page](https://bornaradusin.github.io/WallyOS/setup/) unlocks it if needed (this resets the robot).
- A voice server: the standard [wire-pod](https://github.com/kercre123/wire-pod) works as is.
  [My wire-pod build](https://github.com/bornaradusin/wire-pod) adds a local Whisper option and listens until you've
  finished talking. For all of WallyOS 1.3.5's voice phrases use it at version **1.2.2 or later** (1.2.1 brought most
  of them and the Habitat mode switch; 1.2.2 adds "how does the wild west sound", "how does formula one sound" and
  "how bad are you"). Use **1.2.3 or later** for the lighter Home Assistant link; 1.2.2 still works, just without that saving.
  Use **1.2.5 or later** for WallyOS 1.3.6's bedtime, style switches and Restart / Power off buttons, and **1.2.7 or later**
  for WallyOS 1.3.7's scan lines, face overlays and Update button.

## Voice commands

All voice commands are listed on the [Voice commands](Voice-commands) page.

## Install

Download-and-install, no building needed. Pick one:

- **Any Vector:** open the [WallyOS setup page](https://bornaradusin.github.io/WallyOS/setup/) in Chrome or Edge on a
  computer or Android phone. It pairs the robot, unlocks it if needed, installs WallyOS and connects it to wire-pod.
- **With [my wire-pod build](https://github.com/bornaradusin/wire-pod):** open **Bot Setup** and follow **Set up WallyOS**.
- **From WireOS over SSH:** log in as root and run `update-os` with the address of the `wallyos-….ota` file in the
  [newest release](https://github.com/bornaradusin/WallyOS/releases/latest), for example:

  ```sh
  update-os https://github.com/bornaradusin/WallyOS/releases/download/v1.3.7/wallyos-1.3.7.ota
  ```

  On a robot already running WallyOS, `update-os latest` is enough.

It installs in a few minutes and restarts by itself. An SSH or wire-pod install keeps your settings, wake word and robot
identity. After that, WallyOS keeps itself up to date from [Releases](https://github.com/bornaradusin/WallyOS/releases).
To go back to WireOS, install WireOS's own update the same way.

### Build it yourself

```sh
git clone --recurse-submodules https://github.com/bornaradusin/WallyOS
cd WallyOS
./build/build-v.sh
WALLYOS_ROOT=.. sh wallyos/prepare_inputs.sh && sh wallyos/overlay_assets.sh
```

The first build downloads the toolchain and dependencies and takes 20 to 30 minutes; later builds take a few minutes.
`prepare_inputs.sh` fetches Viccyware's assets and the sound-bank tool next to the repository, and `overlay_assets.sh`
merges the sounds and animations into the build.

To put a build on the robot, put its IP address in `robot_ip.txt` and its SSH key in `robot_sshkey` (both are ignored
by Git, never commit them), run `./build/deploy-v.sh`, then reboot the robot. This replaces only the `/anki` folder; it
doesn't touch the base OS, boot partitions or the robot's identity.

## Source

WallyOS has two parts:
- **Wally's programs:** this repository, branch `main`. It started from WireOS's code and has taken its updates up to
  commit `3cec4844` (November 2026).
- **WallyOS Linux:** [wallyos-system](https://github.com/bornaradusin/wallyos-system), WallyOS's own Linux system with
  its own optimisations, built with Yocto from WireOS's system build. Its releases are named after the robot software
  they are built on, for example **WallyOS System 3.0.2.122d** (tag `system-v3.0.2.122d`).

Each release packs Wally's programs onto WallyOS Linux in one update.

## Credits

- **[bornaradusin](https://github.com/bornaradusin)**: author of WallyOS (Wally's behaviours, sounds, animations, look, voice features and releases).
- **Anki** and **Digital Dream Labs** created Vector and its original software.
- **[WireOS](https://github.com/os-vector/wire-os-victor)** by Kerigan Creighton (kercre123) and contributors: the code WallyOS started from.
- **[Viccyware](https://github.com/The-Viccyware-Group/Viccyware)** by the Viccyware Group (Switch-modder, lrdsnow,
  thommomc and contributors): the features, animations and sounds brought over. Cherry-picked commits keep their original authors.
- **[wire-pod](https://github.com/kercre123/wire-pod)**: the voice server.
- **[1.6-claude](https://gitlab.com/gdh/victor-1.6-claude)** by gdh: speech glow, extra dances, stuck recovery, the remote log, the Alexa removal and the robot count idea, adapted for WallyOS.
- **[wwiser](https://github.com/bnnm/wwiser)** by bnnm: used to inspect Wwise sound banks while merging them.

WallyOS is a hobby project. It is not affiliated with Anki, Digital Dream Labs, the WireOS project or the Viccyware Group.

## License

See [LICENSE](https://github.com/bornaradusin/WallyOS/blob/main/LICENSE) and [LICENSE-README](https://github.com/bornaradusin/WallyOS/blob/main/LICENSE-README), which apply as in WireOS. Third-party components keep their own licenses.
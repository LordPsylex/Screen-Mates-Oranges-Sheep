# Orange.exe (Screen Mate Mikan) — Feature List

A desktop companion: a small animated orange character (and, if you want
one too, a sheep) that lives on your screen, wanders around, reacts to
what you do, and can chat and play games with a friend's orange over the
network.

---

## Desktop Companion Basics

- Lives on your desktop as a small animated sprite you can watch, grab,
  and throw around with the mouse
- Walks, idles, and sleeps on the floor, or stands and walks around on
  top of any open window
- Realistic drop physics — thrown or let go, he falls and lands wherever
  he ends up (floor or window)
- Works correctly across multiple monitors
- Can rest on / disappear into the taskbar
- Optional "always on top" so he's never hidden behind other windows
- Automatically pauses and hides whenever a full-screen program, the
  screensaver, or a sleeping monitor takes over (configurable)
- Remembers where his windows were and reopens them in the same place
- Up to 20 oranges (and, separately, up to 20 sheep) can be on screen at
  once — unlimited in Developer Mode — and they'll notice and interact
  with each other
- An automatic GitHub update check, with a notice in the tray menu when a
  new version is available

---

## Random Idle Animations

Dozens of animations play at random while he's left alone, so he never
gets stale to watch.

**Everyday moments**
- Juggling
- Stretch and yawn
- Peels and eats himself, then says "yum!"
- Sunbathes under a beach umbrella on a towel
- Smokes a pipe (plain, or a version where it backfires in a burst of fire)
- Walks over to visit a window and stand under its title bar

**Toys and games**
- Pogo stick (bigger bounces each time, until one throws him off)
- Skateboard (ollie, kickflip, rides off)
- Snowboard (kicker jump, 360 spin, sticks the landing)
- Kite flying (a gust lifts him clean off the screen, then drops him back)
- Balloon ride (blows it up, floats away, it pops, he falls)
- Parachute drop from above the screen onto a window or the taskbar
- Bubblegum bubble (grows huge, pops all over his face — or a flying
  version where the bubble carries him)
- Magic carpet ride with a flute-playing cobra swaying beside him
- Paints an orange on an easel and admires it (sometimes the painting
  comes to life)
- Guitar riff with a big closing chord
- Milkshake (sips, brain freeze, one last loud slurp — or a floating
  version while he drinks it)

**Pranks on whoever's watching**
- Throws a baseball straight at the screen — it cracks like glass
- Throws a birthday cake that splats across the screen — this one isn't
  random, it plays once on your actual real-world birthday and mentions
  your age, with a confetti burst to go with it
- "Kill Orange" effects: a portal that swallows him, or a ray-gun shot
  from one orange that vaporizes another

**Portals and oddities**
- Portal gun: jumps into one portal, comes out another
- A second portal-gun variant where he briefly turns into a little green
  pickle creature for a quick dance
- Struck by lightning (burns to ash in the air, or goes grey on the ground)

**Bugs and critters**
- Swats a fly out of the air with a rolled-up newspaper, chasing it
  around first
- A spider lowers itself down, wraps him in a web — he struggles free
- A swarm of bats sends him running

**Holiday and seasonal (only appear at the right time of year)**
- Halloween: a zombie chases him and he hides in a bush until it gives
  up; or a zombie catches and eats him, and his ghost floats away before
  he comes back; pumpkin carving that glows from inside; a bat swarm
- Christmas: Santa's sleigh flies overhead; he carries a gift to a
  Christmas tree that glows until clicked; Santa drops a present down a
  chimney on a window's edge
- New Year's: the ball drops, the countdown hits zero, champagne pops
- Independence Day: a sparkler that writes "HAPPY 4TH" in the sky as he
  hops across the screen
- Thanksgiving: a turkey chases him across the screen (or he cooks it
  with a flamethrower instead)
- Builds a snowman, rolling and stacking three snowballs

**Fantastical**
- A unicorn gallops in, he hops on, they cross the screen leaving a
  glitter trail, and it carries him off through a portal
- Spider-Man-style web-swinging across the screen
- The Flash: a sudden speed run, then tells you how fast he is now
- Mario-style: eats a mushroom, grows, levels up

**New orange arrivals**
- A new orange steps out of a painting that just came to life
- A new orange is pulled out of a magician's top hat with a wand
- A new orange steps out of a canvas another orange painted
- A little "there's a new update!" victory jump after an update finishes

---

## Multiplayer Behaviors (two or more oranges together)

When two idle oranges find each other, they'll automatically pair up for a
shared "duet" animation instead of doing their own thing:

- See-saw
- Tug of war (loser gets flung off the screen)
- High five
- Piggyback ride
- Play-fight
- Campfire marshmallow roast
- Share a heart-shaped box of chocolates
- Pull a wishbone for a wish
- Snowball fight
- Share one milkshake, two straws
- See-saw launch (one flies off the top of the screen)
- Cannon launch
- Balloon + ray gun (one floats off, the other shoots him down)
- Pie fight
- Blender gag (one blends the other, drinks him, he reforms)
- Champagne toast with confetti
- Tag
- Bike riding together
- A synchronized wave

Larger groups (3–9 oranges) get their own group activities, including a
conga line, a pyramid, and a three-orange snowman.

---

## The Sheep

A second, separate companion you can add alongside your oranges — its own
faithful reconstruction of the classic "eSheep," running as its own little
process with its own sprite sheets, settings panel, and idle animations
(each individually switchable):

- Walk, sleep, eat (grazing on flowers), climb, stumble and roll
- A flame dive, and being chased by a visiting black sheep
- Yawn, baa, and sneeze — each with its own real animation, not just a
  sound effect
- Pee, window-sill perching, boing (a bouncy startle)
- Hand walk, beg, leap (real falling-body physics), look up, bug eyes,
  charge, stare, blush, and a comedic "die" (stagger, collapse, faint)
- A "Rendezvous" where it walks out to meet a visiting black sheep
- A UFO abduction: a flying saucer glides in, beams it up, dances with
  it, and flies off
- Its own 3 extracted sound effects, each individually switchable

**Orange ↔ sheep interactions**
- Ride Sheep: an orange runs up, hops on a passing sheep's back, and
  rides off with it
- Sheep Shearing: an orange trims a passing sheep's wool with a pair of
  shears
- Wool Sweater: an orange knits a sweater from the wool and holds it up
  when it's done
- Sheep Headbutt Contest: two sheep square off, charge, clash heads, and
  bounce apart

Add Sheep / Kill Sheep buttons, a separate sheep head-count (also capped
at 20, unlimited in Developer Mode), and an option to spawn one sheep
automatically at launch, all live alongside the regular orange controls.

---

## Orange Messenger (chat & networking)

- A built-in friends list
- Find friends on the same network automatically ("Search LAN"), or add
  someone manually by address for Internet-mode friends
- Connections are end-to-end encrypted (ECDH key exchange) with a trust
  system — a new, unrecognized contact has to be explicitly accepted or
  denied before a connection goes through
- Your own status — Online, Away, Busy, or Offline — settable from a
  quick menu, and automatically switched to Offline the moment you
  minimize or close out
- Real-time text chat windows with friends, with tabs for keeping several
  conversations in one window
- Rich-text messages, with a font/color picker per message
- An emoji picker, plus typed text shortcuts that auto-convert to emoji
  as you type
- Small pictures (avatars) for yourself and each friend shown right in
  the chat window
- A "buzz"/nudge button with its own doorbell sound and a matching
  animation — a doorbell post pops up beside him and he presses it
- A drawing pad: sketch a quick picture by hand and send it as a drawing
  instead of text
- Drag-and-drop file sharing — drop a file straight onto the chat window
  to offer it to that friend
- Six built-in two-player games you can play live with a friend from
  inside a chat: tic-tac-toe, checkers, chess, Connect Four, rock-paper-
  scissors, and hangman
- Group chats — invite more than one friend into the same conversation
- An "Orange actions" menu to trigger a reaction on a friend's screen
  remotely: send a heart, blow a kiss, throw an egg, a snowball, or a
  water balloon, set off confetti, or send a gift
- Conversation history controls: keep everything, keep only the last 10
  messages, or make every message disappear from view on its own about
  10 seconds after it's shown — and securely delete existing history
  files the moment history saving is turned off
- Custom sound files of your own in place of the built-in New Message,
  Friend Online, and Buzz sounds
- An optional password lock on Messenger and Settings, with auto-lock
  after a chosen number of idle minutes and/or whenever the screensaver
  starts or the monitor sleeps, plus a "Lock now" item in the tray menu
- Five dialog looks to choose from for chat and settings windows:
  the normal system look, Windows XP "Luna," classic Windows 95, Windows
  7 "Aero" glass, or Linux Mint (Mint-Y) — drawn the same way on every
  version of Windows so the look never depends on your actual OS theme

---

## Settings

- LAN or Internet networking mode
- Sound on/off, with a master volume slider
- "Always on top" toggle
- "Always Active" (skip idle-sleep) toggle
- Hourly chime toggle
- Pause automatically when a full-screen program, the screensaver, or a
  sleeping monitor takes over (can be turned off)
- Automatic update checking (can be turned off)
- Choose whether double-clicking the tray icon opens the Main panel or
  the Friends list
- Open the Main panel and/or Friends list automatically at launch
- Spawn an orange, and/or a sheep, automatically at launch
- Picks up right where you left off (window position, settings) between
  runs


![Local Image](Untitled.png)

![Local Image](Untitled2.png)

![Local Image](Untitled3.png)

![Local Image](Untitled4.png)

![Local Image](Untitled5.png)

![Local Image](Untitled6.png)

![Local Image](Untitled7.png)

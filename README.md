# Zoom ChatFX

Animated chat messages for the Zoom Web App. Pick an effect from a live preview gallery, type your message, and ChatFX posts it and plays the animation by editing your own message frame by frame — so everyone in the meeting sees it move.

It's a single userscript for Tampermonkey or Violentmonkey. No server, no account, no Zoom API key: it runs in your browser and only ever touches messages you send yourself.

> **Status:** the source code isn't published here yet. This README describes version 2.3.1.

<p align="center">
  <img src="docs/media/pride-flag.gif" width="420" alt="Live preview of the Pride Flag effect: six rainbow stripes ripple above the caption LOVE IS LOVE">
  &nbsp;
  <img src="docs/media/cloud-nine.gif" width="420" alt="Live preview of the Cloud Nine effect: clouds drift past twinkling stars above the caption ON CLOUD NINE">
</p>

<p align="center">
  <img src="docs/screenshots/panel.png" width="344" alt="The ChatFX panel: a live preview of the Disco Ball effect above the effect gallery, filtered to Party effects">
  &nbsp;
  <img src="docs/screenshots/announce.png" width="344" alt="The Announce tab: the detected meeting, the announcement template, and a preview with the meeting link filled in">
</p>

---

## Features

- **78 effects** in a gallery where every tile is a live preview playing *your* text. The previews use the same frames that get posted, not videos or GIFs.

  <img src="docs/media/gallery.gif" width="438" alt="Gallery tiles animating live: Record Scratch, Graphic EQ, LED Sign, Countdown, Bass Countdown and Rainbow">
- **Filter by category:** Party, Pride, Clouds & smoke, Motion, Colour, Type, Patterns and Christmas.
- **Big live preview** of the selected effect, at your frame speed.
- **Text styling:** 13 Unicode "fonts" (script, blackletter, double-struck, monospace, small caps…), capitalisation, and bold / italic / underline that can follow each effect's own style or be forced on or off.
- **Per-effect colour**, limited to Zoom's own chat colours so others see exactly what you see.
- **Playback control:** frame speed, loop count (or loop forever), and width/rows for the effects that use them.
- **Two ways to play:** post a new animated message, or animate the last message you already sent.
- **Announce tab:** posts a meeting-reset announcement with the meeting link and ID filled in, a set number of times at a set interval.
- **Pop-out window**, a draggable panel, and a small launcher pill when the panel is hidden.
- Every setting is remembered between sessions.

<p align="center">
  <img src="docs/screenshots/popout.png" width="500" alt="ChatFX popped out into its own window, with the gallery three tiles across">
  <br><sub>Popped out into its own window, the gallery widens to three tiles across.</sub>
</p>

## Install

1. Install [Tampermonkey](https://www.tampermonkey.net/) or [Violentmonkey](https://violentmonkey.github.io/) in your browser.
2. Install `zoom-chatfx.user.js` once it's published in this repo.
3. Join a meeting in the Zoom Web App (`https://app.zoom.us/wc/…` or `https://<subdomain>.zoom.us/wc/…`) and open the **Chat** panel.

The ChatFX panel appears on top of the meeting.

## Usage

1. Type your message (some effects call it a *caption* or ask for *two words*).
2. Pick an effect in the gallery. The preview at the top shows exactly what will be posted.
3. Set Zoom's **To** picker in the chat to whoever should see it.
4. Press **Post & animate**, or **Animate last** to animate a message you already sent.
5. Press **Stop** whenever you like. The message keeps whatever frame it was on.

| Shortcut | Action |
| --- | --- |
| `Alt+Shift+A` (`⌥⇧A` on Mac) | Show or hide the panel |
| `Alt+Shift+S` (`⌥⇧S` on Mac) | Stop the running animation |

## Effects

Every screenshot below is the gallery itself: each tile is a live preview, shown here mid-animation.

### Party (14)

<img src="docs/screenshots/effects-party.png" width="480" alt="Gallery tiles for the Party effects">

<img src="docs/media/led-sign.gif" width="420" alt="Live preview of the LED Sign effect: giant pixel letters scroll between two rows of chasing bulbs">

| Effect | What it does |
| --- | --- |
| Dance Floor | Flashing coloured tiles under every letter |
| Dance Pad | Follow the dance-pad sequence |
| Disco Ball | A turning mirror ball throwing sparkles |
| Mirror Ball | A mirrored ball throws changing glints |
| Club Lasers | Two beams sweep across the room |
| Confetti | Confetti rains around a caption |
| Confetti Cannon | A burst of confetti arcs and falls |
| Fireworks | Rockets burst over a caption |
| VIP Rope | The velvet rope opens at the door |
| Record Scratch | A turntable needle cuts back and forth |
| Graphic EQ | Equaliser that tags whoever is speaking |
| LED Sign | Giant pixel letters scroll past |
| Countdown | Big 3-2-1, then the drop |
| Bass Countdown | Countdown into a big bass hit |

### Pride (9)

<img src="docs/screenshots/effects-pride.png" width="480" alt="Gallery tiles for the Pride effects">

| Effect | What it does |
| --- | --- |
| Rainbow | Every letter cycles hue |
| Rainbow Wall | Diagonal colour stripes |
| Pride Flag | A waving six-stripe flag |
| Pride Banner | Six rainbow stripes unfurl |
| Pride Heart | A beating rainbow heart |
| Heart Beat | A pixel heart beats twice |
| Fan Snap | A folding fan snaps open |
| Vogue Runway | Strut, pose and catch the flash |
| Kiss Relay | Two kisses meet in the middle |

### Clouds & smoke (9)

<img src="docs/screenshots/effects-chill.png" width="480" alt="Gallery tiles for the Clouds & smoke effects">

| Effect | What it does |
| --- | --- |
| Cloud Nine | Fluffy clouds drift past the stars |
| Cloud Drift | Drifting clouds reveal a caption |
| Cloud Curtain | Cloud banks part to reveal your message |
| Smoke Rings | Rings float up and fade |
| Smoke Trail | Expanding rings rise in a staggered trail |
| Hotbox | Smoke curls up around your caption |
| Fog Machine | Low fog pours in across three lanes |
| Lava Lamp | Slow, glowing blobs |
| Drop & Splash | A drop splashes in per caption |

### Motion (7)

<img src="docs/screenshots/effects-motion.png" width="480" alt="Gallery tiles for the Motion effects">

| Effect | What it does |
| --- | --- |
| Slide | Zig-zags side to side |
| Marquee | Scrolling ticker tape |
| Sine Wave | Letters ride a wave |
| Typewriter | Types it out, then deletes |
| Spinner | Loader, then a reveal |
| Bass Drop | The whole message rattles on the drop |
| Rocket Launch | Lift-off, then your caption |

### Colour (5)

<img src="docs/screenshots/effects-colour.png" width="480" alt="Gallery tiles for the Colour effects">

| Effect | What it does |
| --- | --- |
| Pulse | The whole word shifts colour |
| Fire | Flickering flame colours |
| Sparkle | A close-fitting halo of twinkling stars |
| Highlighter | A coloured underline sweeps across |
| Matrix | Digital rain reveals your word |

### Type (7)

<img src="docs/screenshots/effects-type.png" width="480" alt="Gallery tiles for the Type effects">

| Effect | What it does |
| --- | --- |
| Font Cycle | Steps through Unicode fonts |
| Ransom Note | Every letter a different font |
| Scramble | Decodes a list of phrases |
| Glitch | Corrupted neon flicker |
| Zoom Punch | Grows from tiny to giant |
| Flip | Flips upside down and back |
| Custom | Your own frames, played in order |

### Patterns (20)
Repeating text patterns that scroll endlessly. The word patterns use the first two words you type.

<img src="docs/screenshots/effects-pattern.png" width="480" alt="Gallery tiles for the 20 pattern effects">

| Effect | What it does |
| --- | --- |
| Wave | Tildes fold in and out |
| Braided Lines | Two strands cross and re-cross |
| Diamond Lattice | A scrolling diamond mesh |
| Hourglass | Sand-glass stripes pinch and open |
| Zipper | Teeth zip up the side |
| Checkerboard | A rolling two-tone checker |
| Falling Stars | Stars drift down past your text |
| Snow & Flurries | Flurries fall around your text |
| Rain | Streaks of rain fall |
| Orbit | Specks circle a planet |
| Signal Bars | Bars swell and shrink |
| Heartbeat Line | An ECG line slides by |
| Scalloped Line | A rainbow scalloped border slides by |
| Arrow Line | Arrows slide by |
| Alternating Words | Two words step across in turn |
| Call & Response | A word answers back |
| Wide to Narrow | A word squeezes and stretches |
| Letter Cross | Two letters swap sides |
| Number Ladder | Numbers climb and descend |
| Two-Sided Steps | Words step left, then right |

### Christmas (7)

<img src="docs/screenshots/effects-christmas.png" width="480" alt="Gallery tiles for the Christmas effects">

| Effect | What it does |
| --- | --- |
| Christmas Lights | A string of blinking bulbs |
| Snowfall | Flakes drift past a caption |
| Christmas Tree | Twinkling star and baubles |
| Tree Trimming | Deck the tree and light the star |
| Present | A gift box pops open |
| Gift Unbox | A gift box pops open with your message |
| Sleigh Radar | Track the sleigh to its arrival |

## How it works

Zoom chat has no animation feature, but it does let you edit your own messages. ChatFX builds an animation as a list of frames (rich-text HTML), posts the first frame, then repeatedly opens **Edit** on that message, swaps in the next frame and saves, just as you would by hand. Everyone in the chat sees the message change.

A few things make the result look the same for everyone:

- **Only Zoom's colours.** Zoom's composer offers 7 text colours and 7 highlight colours. Any other colour shows on your screen but reaches everyone else as plain text, so every colour is snapped to the nearest Zoom swatch and written the way Zoom's own colour menu writes it.
- **Alignment that survives a proportional font.** Zoom's chat font isn't monospaced, so ASCII art that lines up for you drifts for others. Picture effects are drawn on a grid of braille characters, which all share one width, or with a single family of block characters, so rows stay lined up on every screen. Spacing uses the braille blank (`U+2800`), which Zoom never trims.
- **Unicode "fonts"** use Mathematical Alphanumeric characters, which survive Zoom. Full-width letters don't, because Zoom converts them back to normal letters, so they're avoided.

### Limits

- Every frame is a separate edit, so real playback in the chat is slower than the frame speed setting. The preview shows the ideal speed.
- Each frame is capped at 900 visible characters.
- ChatFX relies on the Zoom Web App's page structure (chat composer, message menu, **Edit** item). A Zoom update can break it until the selectors are updated.
- It only edits **your own** messages, and only in the browser where it's installed.

## Compatibility

- Zoom **Web App** with a userscript manager. Built and tested in Chrome; other Chromium browsers (Edge, Brave, Arc) should behave the same.
- Not the Zoom desktop or mobile apps.
- The **Edit** menu item is recognised in English, Swedish, German, French, Spanish and Italian.

## Privacy

ChatFX has no network code. It reads the page you're on (the chat, the meeting ID from the address, and participant mute status for the Graphic EQ's speaker tag) and stores its settings with your userscript manager. Nothing is sent anywhere except the chat messages you choose to post.

## License

Not chosen yet.

# MCVSAID — MultiCam Video Stream AI Director

**Turn a handful of Android phones, and network PTZ cameras that send [NDI®](https://ndi.video/) or SRT, into a multi-camera live production, kept in sync, and directed automatically.**

**[Why MCVSAID?](WHY-MCVSAID.md)** What it does that other phone multicam tools and auto-directors don't, and how it
compares. **[Try the demo](https://demo.mcvsaid.com/)**: the real dashboard with simulated cameras, in your browser.
The project's site is **[mcvsaid.com](https://mcvsaid.com)**.

MCVSAID makes ordinary Android phones into remotely managed cameras for live music and events. Each phone streams
its picture to a production computer, where the programme is made either by [OBS](https://obsproject.com/) or (new)
by MCVSAID's own programme engine, with OBS kept as the fallback. A manager on that computer keeps every feed in
step, watches the health of every phone, matches their colours, and can choose the shots itself with a vision model
running on the computer's own graphics. Cameras can be mounted out of reach: everything is done from a browser.
**You choose the cameras:** any recent Android phone, from a used Galaxy S23 to a phone with a 10x lens, phones on
gimbals, and network PTZ cameras that send NDI or SRT, such as a Tenveo VX30M-Ultra with 4K at 60 fps and 30x optical zoom, side
by side in one show (see [A network camera beside the phones](#a-network-camera-beside-the-phones)).

It directs **live music, church services, podcasts and talk shows, panels and conferences, theatre and comedy, and
cooking shows, and karaoke nights**, each with its own camera roles, pacing and way of choosing shots, and has a **Creator Studio** for
people recording themselves, where you define the framings yourself. And it runs at the level of **AI assistance** a
production wants: none at all, a vision model on the computer itself, or that model plus recognition of consenting
performers.

**New: the programme without OBS.** The manager's own programme engine can now make, record and stream the
programme itself, with the overlay laid on, every camera on a Monitor at the dashboard and the programme's sound to
listen to there, and a supervisor that starts it again within seconds if it stops; OBS can stay closed, or open as the
fallback. In a test it recorded six phones and a PTZ camera for three hours while streaming to a Twitch channel, and the
stream never dropped (its sound had short cuts, since fixed); it has not yet been used at a show (see
[Recordings](#recordings)). A whole run can now be made with OBS never opened, the Show page's pictures included (not
yet tried with cameras).
**New: Get ready, one press before a show.** It opens OBS, adds any camera scenes that are missing, starts every phone,
lines up sound and picture from the [stage beacon](#live-music-worship-podcasts-panels-theatre-cooking), and lists what is left for a person. It starts no recording and no live
stream, asks before the beacon makes its noise, and stops whenever you say. With six phones it took 80 seconds, and left
their pictures within a few thousandths of a second of each other (tried with the programme engine; the beacon's
sound steps are not yet tried this way). It now matches the cameras' colours by itself as well, without asking, and
leaves OBS closed when the programme engine makes the programme (both new, not yet tried with cameras).
**New: a Director View camera for a PTZ.** A phone fixed right beside a network PTZ camera, showing the whole stage,
is its **Director View camera**: whoever the director wants is found in that picture, and that is the way the PTZ
should turn, however far back they stand (checked against simulated cameras, not yet a real pair). The same phone times the PTZ against
the others and gives it its colour reference: see [A network camera beside the phones](#a-network-camera-beside-the-phones).
**New: no recording of nothing.** Press Record or Start stream while the programme's sound is set to come from a
phone that is not streaming, or the camera on air has no picture, and nothing starts: the manager says what is
missing, with buttons that put it right at a press (start that phone, put another camera on air, take the sound from
another camera), and starts once nothing is in the way (tried in tests and with simulated cameras, not yet at a show).
**New: lined up before doors open.** The **Pre-show calibration check** on one phone says what is ready, lets a
**stage beacon** (a spare phone on a stand, two orbs glowing softly on its screen) settle every camera's lip sync it can, and walks you to the
rest. Or press **Do what is due from the stage beacon** on the computer or a tablet, and nobody goes on stage at all:
the beacon does what it can, asks about colours only at the end, and lists the rest (tried in tests and the demo, not yet at a show). Colours are matched by what the cameras see, a network PTZ camera's own white balance and exposure included: see
[Colour that matches from phone to phone](#colour-that-matches-from-phone-to-phone).
**Karaoke night.** Guests sign up from their phones with a QR code, the host calls up each singer, and the words
go onto a screen facing them, lit as they are sung: see [Karaoke night](#karaoke-night-sign-up-from-a-phone-sing-to-the-screen).
**A teleprompter that follows the speaker.** The script on a tablet beside the camera, at
`https://teleprompter.mcvsaid.local` with a PIN, the word being said lit as it is said, karaoke style; the recipe's
steps in Cooking, lyrics at a concert, readings at worship: see [Teleprompter](#teleprompter-the-script-on-a-tablet-lit-as-it-is-said).
**Voices that line up with mouths.** The manager keeps each camera's sound in step with its picture by itself, measured
from whatever is heard in the room while OBS is neither recording nor streaming (new, and still being tried); and
*Calibrate sync* measures it through OBS itself from a phone or tablet that flashes and beeps in front of the cameras: see
[Live music, worship, podcasts, panels, theatre, cooking](#live-music-worship-podcasts-panels-theatre-cooking).
**Recipes made for the show:** *Prep for the show* turns a long recipe into short steps the cook can call out, and you
choose when the recipe card is on screen: always, at key moments, or only when asked ("show the recipe", "hide the
recipe").
**A host's back and forth:** when a host looks into their camera the director cuts to them as they turn to it, and
back to the shot it left when they look away: see [The director](#the-director).
**Operate from a tablet:** steer gimbal cameras with an Xbox controller (tested from a tablet) or on-screen buttons, at
the aim and zoom speeds you set, from `https://operate.mcvsaid.local`: see
[Gimbals](#gimbals-aim-a-camera-or-let-it-follow-experimental).
**Keys instead of calls:** a remote control on a phone or tablet, at `https://remote.mcvsaid.local`: programmable
buttons on one page, each with an icon for what it does. One press puts a camera on air, or turns a gimbal camera to a
saved angle and zoom and then cuts to it.

**Linux or Mac.** The production computer can run Linux or macOS. It was built on a Linux workstation and now runs live
on a **MacBook Pro with an M5 Pro and 48 GB of memory**: OBS, the manager and the shot-choosing model all on the one
laptop (see [The production computer](#the-production-computer)).

This repository holds the **signed builds of the camera app**, under [Releases](../../releases). A phone being set up
fetches the app from here; the app does nothing by itself until it is paired with an MCVSAID manager.

> The screenshots below are from a demonstration manager with six made-up phones, a made-up network camera and drawn
> pictures, not a real show.

### Join the beta

MCVSAID is in a **private beta**. If you are interested in filming live events with phones (a church, a theatre, a school, a venue, a band,
a podcast or a kitchen) and would like to try it, email **beta@mcvsaid.com** with:

* what you film, and how often;
* the computer you would run it on (Mac or Linux, and its memory);
* the phones you could set aside for it, and your network.

Testers get the manager from a private repository, a tester guide, and a direct line for feedback. Camera phones must
be **dedicated phones, factory-reset and used for nothing else**: the app becomes each phone's device owner.

---

## How it fits together

```
 Android phones (camera app)                    Production computer (Linux or Mac)
 ┌──────────────┐  picture + sound (SRT)   ┌──────────────────────────────────┐
 │ Stage Left   │ ───────────────────────▶ │ camera relay: keeps each stream  │
 │ Stage Right  │                          ├──────────────────────────────────┤
 │ Drums  …     │                          │ programme engine (or OBS): every │──▶ recording,
 │              │  control (TLS, pinned)   │ camera, split screens, overlay   │    live stream
 │              │ ◀──────────────────────▶ ├──────────────────────────────────┤
 └──────────────┘                          │ MCVSAID manager                  │◀── browser on the
                                           │  · readiness and health          │    computer, a tablet,
                                           │  · feed alignment                │    or a phone
                                           │  · shot choosing (by hand or AI) │
                                           │  · colour matching               │
                                           │  · recordings                    │
                                           ├──────────────────────────────────┤
                                           │ vision model, person detector    │
                                           │ (optional, on this computer)     │
                                           └──────────────────────────────────┘
```

* Each phone streams over **SRT**. It can also record its own full-quality copy, if it stays cool enough doing both;
  the production computer can instead keep every camera's stream itself, as it arrives.
* Every picture carries a small **timing strip**, which the manager reads to line all the feeds up to the frame; OBS
  never shows it. It says when the phone's camera took the picture, not when the phone had finished with it, so a
  phone that spends longer on its pictures is not left behind the others.
* The **camera relay**, on by default, holds the look-ahead as compressed video rather than OBS holding it as pictures:
  six 4K cameras took OBS from 11.0 GB of memory to 2.6 GB. It can also keep each camera's own file of a recording,
  and (new, being tried) hold each camera from when its pictures were taken, so a moment of slow Wi-Fi costs a held
  picture rather than leaving a camera behind the others. Each time a camera's stream ends, the relay and the phone
  both say when and why (new): whether the phone closed it or nothing came, with the connection's round trip and
  losses just before, so a stream that keeps dropping can be traced to the network or the phone.
* The control connection is **encrypted and pinned** to the manager's certificate. Phones find the manager by its
  address or by a name on the local network.
* Each camera's **stream is encrypted** with a passphrase of its own, which the manager hands to its phone over that
  connection: only the paired phone can send a camera's picture, and nobody else on the network can watch it.

---

## The show at a glance

![Show page: ready for a show, every camera streaming, the programme being recorded](docs/screenshots/01-show.png)

The dashboard is grouped by when things are needed: **Show** (Show, Recipe in Cooking, Karaoke at karaoke night, Cameras, Operate, Teleprompter,
Stage Shots, Temperatures, Computer), **Set up** (Stage layout, Director, Sound, Live stream, Colour, People), **Library** (Recordings) and **Administration** (System).
The show's state (ready, on air, recording) stays in view at the foot of the side bar.
If the manager stops answering, a banner says so and the state is greyed, so the page never passes old news off as current.

**Get ready** starts and lines up everything in one press, short of recording or going live: OBS, the scenes, every
phone, sound and picture from the stage beacon, and the cameras' colours. A phone that is off, or has to be armed by
hand, is named, and the others go on without it. The colours are matched to one camera without a question being asked
(not yet tried with cameras): on the colour chart standing by the stage beacon when every camera sees it, otherwise by
the view the cameras share, so point them at the same view first; a camera whose match was not good enough keeps what
it had and is named with why.

One line answers the question that matters before doors open: **is everything ready?** It is worked out continuously
from the computer (OBS, memory, processor, recording space, the camera network, the relay, the model) and from every
camera (connection, clock, power, temperature, Wi-Fi, stream target, pieces of its stream lost on the way, picture in
OBS, frame rate, colour, sounds, its cooler), and names what
needs attention, with what to do about it. The manager watches its own work too: if one of its background jobs (the
director, the timing in OBS, the watchers) fails, the line says which, and the job is started again by itself. Below it: the programme, what is on air, any camera or split screen one press
away, recording and streaming, starting and stopping every camera at once, and a heat outlook for the length of the
show.

## Live music, worship, podcasts, panels, theatre, cooking

![The kind of event, chosen in the side bar: here a house of worship](docs/screenshots/19-event-worship.png)

The kind of event is chosen at the top of the side bar. Each kind offers its own roles for what a camera shows (a
pastor, a reader, the choir and the congregation for a service; a host and guests for a podcast; a moderator and
panelists; a performer and the house for theatre), uses its own words with the shot-choosing model, and keeps its own
pace. For podcasts, panels and services, with each microphone on its own channel of a mixer, the director **switches to
whoever is talking**, allowing for bleed between mics, coughs and pauses; laughter and applause bring in the audience
camera.

**Cooking** treats the food as the star as much as the cook: the board while hands cut, the stovetop while something is
in the pan, the oven while its door is open, the plate at the end, with the kitchen's own sounds pointing to the busy
station. Load a recipe from a web page or pasted text on its own **Recipe** page and the director follows its
preparation and steps, gives each step's station a lift in the model's ratings as the step begins (a weight that
fades, never a forced cut, so the most interesting shot stays in the mix), marks the steps in the recording, and can
show the recipe, a QR code to it and step captions in OBS: always, at moments (after Record starts, as each step
begins, at the end) or only when asked, the steps listed with the one being cooked picked out as each step begins,
with its details if you like, in time with the programme. Every step is
listed with its time and key shots; go to any step, mark it done or skipped, and undo; **Edit steps** lets you change,
add, delete and drag steps into order, before or during the show, and **Edit as text** opens the whole recipe,
ingredients and equipment too. **Prep for the show** turns long steps into short ones the cook can call out, one action
each ("grind the beans"), keeping the full wording as each step's details, checks that a camera covers every step, and
lists what to say for each, to rehearse. With spoken cues on (Standard or Plus AI), the cook says "let's see that
recipe" (and "hide the recipe"), "step two", "next step" or "on to the next one", forward or back, or calls out an
ingredient,
and the recipe, the step or the ingredient's line goes on screen (ingredients named together stacked; a line comes up
while the ingredients are gone over and in the steps that use it, not on a passing word) while the AI keeps directing the shots; speech is
recognised on the production computer and nothing heard is kept. The recogniser is told the recipe's title and
ingredients before it listens, and any words you add (names, the venue), so it spells them as you do (new). Reading a step out does not move it on: a step
moves when the host calls it, taps Next, or the operator moves it (the director can follow by itself too, if chosen).
Within the step called, the director follows its parts by itself (new): "Switch the oven off. Scatter the chips… Then
spread the chocolate" is three parts, and the caption and the cameras it favours move on when the model sees the next,
its station sounds busy, or the host says its verb ("spread"), never the step itself.
Pressing Record starts the recipe afresh. The host reads it from their own tablet on the counter like a teleprompter,
off the programme: at `https://recipe.mcvsaid.local`, the step being cooked and every ingredient on the screen at once,
never scrolled, the words as large as fit; the ingredients to tick off, timers for the times a step
names, and Next and Back that move the director along, with buttons to show or hide the recipe on screen and pop the
step's name up (on a tablet the operator has set up once; anyone else on the Wi-Fi can only read it). When recording starts it brings up the ingredients first, ticks each as the host names it, and then
moves on to the preparation and the first step; or as a prompter, the step and the ingredients in the biggest type that fits, following as the host calls the steps out. A red
REC says the show is being recorded, and an operator can start and stop the recording from there. In the kitchen the
director puts two cameras side by side only when both show the step being cooked and something is happening in each,
and never for long: no more half a screen of crackers waiting while the pot boils.

**Explain the director, on the video.** For demo videos, switch on *Explain the director* and the programme carries
caption cards saying what the AI did and why: each cut and who made it, a solo heard, a gimbal tracking someone or turning to the soloist, a
lens change, a voice call, and now and then a feature in use. They are recorded with the programme, so the video shows
how it was made. Performers are never named.
Each card comes up as the programme shows the moment it explains, and in Cooking they keep to the corner away from the
recipe.

**Look back to bring the camera back.** With gaze on, a cook who called "cut to the stove" brings the shot back to
themselves just by looking into the front camera: a new look ends the called shot's hold, once it has run a few seconds.
After a short look into a camera, looking away goes back to the shot before, unless the camera they looked into is
still the best picture (they are still talking, or looking down at the work). With a host, the gaze is quicker: it cuts
to them just before they turn to the camera, and a glance away no longer cuts away and straight back. A look given to
a gimbal camera just before it was turned to a saved target, or called back from one, is not cut to: the programme runs
a few seconds behind, and would otherwise show that look after the camera has turned away (new, checked on a recorded
show, not yet with a real gimbal). A step called
while the host talks into their camera keeps the host on air: the step's camera comes up as they look away to the work,
and stays a few seconds before a glance back can take it off. And while the host is talking, the director does not
leave them for a camera where nothing is happening (a tray sitting untouched, however good it looks), unless that
camera is the step's own, such as the oven through a bake (new, checked on a recorded show, not yet in a real kitchen).

**The programme's sound levelled by itself.** A phone across a room hears a voice quietly. Switched on, the manager
turns each camera heard in the programme up (or down) in OBS until its loud moments peak near a set level: slowly,
not while nothing is heard, and with a limiter to catch the peaks.

**Programme sound from one camera.** Every phone's microphone can be in the programme; choose the one that leads, and
the others join it only while they are lined up with it, measured from the cameras' own streams, so nothing echoes. Or
let it **follow the speaker**, opening only the microphone that hears them best. New, and still being tried: the
**programme mix** keeps every phone's microphone in time with the leading one (each phone's clock runs a little
fast or slow) and mixes them as one sound, keeping its pace when a phone loses some of its sound on the way. If OBS
comes to play that mix late against the picture, the manager says so, with how late, and starts the mix afresh
(by itself before the show; on one press during it). That check is new and not yet tried through a show.
**If the phone carrying the sound stops** during a show, the manager moves the programme's sound to another phone that is
streaming, within a few seconds, where the whole programme used to go silent until that phone came back. Every page
says which phone took over, with a button to go back (new; tried with six phones while recording, not yet with a phone
losing its Wi-Fi).
**Lip sync** moves the sound against
the picture, and **Calibrate sync** measures it for you: a phone or tablet flashes and beeps in front of the cameras,
OBS records a few seconds of the programme, and each camera's sound is measured against its own picture and set to
match, even a second and a half out. New, and still being tried: the manager also **measures it by itself, with no
flashes**, from talking or music in the room, a phone by its timing strip and a network camera by its own stream,
and sets it only when the measure is sure. They are on the **Sound** page, with the voice calls. New, first tried on
real cameras in November 2026 and not yet through a show: a **stage beacon**, a spare phone left on a stand facing the cameras, lets the manager check
every camera's lip sync by itself, even during a show: two orbs glow softly on its screen and it hisses quietly for twenty
seconds, a gentle "shhh" that swells in and dies away, nothing like a flash or a beep, and nothing goes on air. The
same soft glow keeps a network (NDI) camera in time with the phones: at each run, before the show or at a break, the
manager finds it in both pictures and holds the network camera so the two show the same moment together (in a show it
runs for this by itself only if you choose that). In between,
the times stamped on the network camera's own NDI frames keep it there (new, and not yet tried through a show): the
manager follows any change in its network's delay from one timing to the next, and its card says so. The
beacon phones are managed from the dashboard: made a beacon or a camera again, tested, and watched for battery and heat.
Tapped, or started from the dashboard, a beacon shows a large running stopwatch instead, for a long test of the cameras
facing it: every camera films the same time in every frame, so a dropped or held frame shows. Under the figures the
same time is drawn as a band a computer reads from any recording, frame by frame, and a soft tick every ten seconds
shows sound against picture all through the test; meanwhile the beacon reads every camera now and then without
changing anything (new, tried on made-up recordings only, not yet on real cameras).
Put the beacon on the room map and it can set a camera's lip sync from nothing, too, allowing for how far away it is.
And with the programme mix it can set the mix's own timing before the show, with nobody back on stage: for about
half a minute one camera is put on air and OBS records, then everything is put back (new: its first tries on real
cameras found the mix itself about 4 seconds early, which the manager now holds itself; tried again, the beacon read
the mix within a few tens of milliseconds and set it). New, and in use on real cameras for a day so far: the manager
**measures how long OBS really takes to show each camera**, which
is a second or more beyond its delay settings and moves by itself, and holds the programme's sound and places each
camera's own file by that; after every recording it checks the edit and the sound against a camera's file and says
if either is off.

**Voice shot calls.** In Cooking and Creator Studio the host can call a shot aloud: "cut to the overhead", "show the
stove", "wide shot". The director cuts to that camera just as the call reaches the programme, together with any zoom
asked for, and holds it before choosing again by itself. Each camera
answers to its name, what it shows (each word of which you can switch off for it) and phrases you give it, after a call word ("cut to", "let's take a look at",
or words of your own for each kind of event); a name in passing, a question or "don't cut to the stove"
does nothing, a call only a phone heard waits for the computer to hear it too, and two cameras called in one breath
cut to neither. A breath between the call word and the camera ("Let's take a look at… the stove top") still calls it. Off by default where music, a congregation or several talkers could call cameras by mistake, and
switched on or off for each kind of event on the Sound page.

**The mixing desk, live, and on air.** New, and waiting for its first mixer: an audio node beside the mixing desk
sends every channel of the desk to the manager as it plays (eighteen for a Midas MR18), and the Sound page shows it
as a desk: a strip a channel with its name and colour, the cameras that show it (and which of them is on air), a meter, a clip light that stays lit until it is cleared, a
fader and a mute, with whether anything was lost on the way and how far the mixer's clock drifts in a line above. With
no second computer, the mixer's USB can be plugged into the production computer itself and captured there the same
way, every channel kept while the show records (new, not yet tried with a mixer). It
only listens: nothing on the page changes the desk. The desk can lead the programme's sound, those faders and mutes
making its mix (or the board's own stereo stream mix taken as it is), timed
to the picture by the clocks so that voices fall with the mouths, and falling back to the cameras' microphones by
itself if the desk's sound goes missing, before the stream hears the gap. At sound check it can name the channels
for you: while the band line-checks, it listens to each channel on its own and proposes what it carries (the kick,
the snare, overheads, bass, a guitar, keys, a vocal, playback) with how sure it is, a name and colour, and the
cameras that show it, applied only when you accept (tried on made-up sound only so far). From then on each accepted
channel tells the director when its instrument plays and who takes a solo, and the cameras can be asked what they see:
the vision model suggests each one's *What it shows*, told the band's instruments, and accepting links each channel to
the camera that shows it; with two guitarists, which camera shows whose channel is worked out by watching each picture
move as each channel plays (new; not tried on a real band or concert pictures yet). It is the first step towards
a stream mix made from the desk's own channels that sounds like the room.

**Voice zoom calls.** "Close up", "zoom in", "pull back": the camera on air zooms, gliding on the phone and handing over to
its telephoto on the way, and the director holds the shot. A band can give it a cue of its own that nobody sings ("camera,
close on me") for a performer to call a tighter shot themselves. Your own phrases are caught by a quick phrase spotter
the moment you finish saying them, a fifth of a second or so, with Whisper hearing everything else. A phrase that
turns a camera, cuts to it or moves the recipe is acted on only once a second listener has heard it too, so a word the
spotter only thinks it heard moves nothing: Whisper on the computer, or, on a phone that spots phrases itself, a
second listener on the phone, which hears you as you speak rather than through the stream.

**"Show the pot."** Aim a gimbal camera at the pot, zoom in and press **Save as target** on its card. Then "show the pot"
swings it there and zooms, going on air once it has arrived so the swing isn't seen, and "back to me" puts it back as it
was, following you again. Each kind of event keeps its own targets, with other words for each if you like. Walked
somewhere else? Say "and remember where we are" first, and "let's bring it back" returns there after the pot instead;
"let's bring it back home" sends it to the home position you set. A target saved at a station its camera is given
answers to the station's words too: with the sauce pan saved on the stovetop camera, "let's take a look at the stove
top" swings to the pan.

![The Recipe page: the step being cooked with Back, Next and Undo, and the preparation done, each step with its time and key shot](docs/screenshots/22-recipe.png)

![A recipe on screen in OBS: the preparation done and folded away, the method with the current step picked out, a QR code to the recipe in the other corner and the step's caption](docs/screenshots/23-recipe-overlay.png)

![Spoken cues on the Recipe page: what the cook was heard saying, and what each phrase did](docs/screenshots/22c-recipe-voice.png)

![The cook's cues on screen: a step popped up and an ingredient named, as a lower third](docs/screenshots/23b-recipe-cues.png)

**Creator Studio** is for one or a few people recording themselves, and nothing in it is preset: build your own
framings from body regions (head, shoulders, hands, hips, knees, feet), choose how close each camera shoots and when it
cuts. Switch a camera's framing from its card or the Operate page, or just say it: "give me the hands", and that camera
shows the hands alone, turning to them on a gimbal. It needs
Plus AI's person detector and a body keypoint model, both run on the computer.

## Every camera, in detail

![Cameras page: a card per camera with its state, readiness, temperature and controls](docs/screenshots/02-cameras.png)

Each camera has a card: online and streaming, a readiness summary, temperature with its trend and a forecast, battery,
network, free space, and its controls. The rest folds away until needed. **Band profiles** save who stands where, so
the same band on the same stage is set up in one step.

<img src="docs/screenshots/03-camera-detail.png" alt="A camera card opened out: what it shows, picture and stream, maintenance and its cooler" width="300" align="right">

Opened out, a card sets which performers or instruments the camera shows (up to eight), where to zoom during a solo,
whether the director may use its **telephoto lens**, the stream size and latency, the lens and **sensor zoom**, its
cooler where it has one, and its app version and maintenance: all from the computer, while the phone stays on its mount. Clocks are set
automatically, and app updates roll out one unarmed camera at a time.

<br clear="right">

## Stage Shots

![Stage Shots: the cameras laid out as on the stage](docs/screenshots/04-stage-shots.png)

The cameras laid out as they stand on the stage, by what they show, read from the back of the stage to the audience,
with stage left and right as the performers have them. Press one to put it on air, or pick two to nine for a split screen: side by side, three columns, two over two, then
rows of three. A split of three or more is made in OBS the first time you ask for it.
A tight shot is a narrow button and the whole band a wide one, and a mark on each shows where its camera stands,
which way it points and how wide it sees, and the room map's wedges are drawn across the stage behind the buttons.
**Room view** puts the buttons on the room map's stage, among the cameras that film them.
The page can be offered to phones on the camera network, behind its own passcode, so someone in the crowd can call the
shots by hand, at `https://stageshots.mcvsaid.local` with no port to type.

## Stage layout

![Stage layout: place cameras from the wide shot, the room map, the buttons arranged by hand, and the set](docs/screenshots/04b-stage-layout.png)

Where the cameras and the performers stand is set up once, on one page under **Set up**, and Stage Shots is laid out
from it. Start with one button: experimentally, **Place cameras from the wide shot** finds each
camera's picture inside the wide camera's and offers where its button should go: on the performer it shows, with the
person detector. With a vision model it also suggests who that is, and asks "guitar or bass?" when it cannot tell.
It is a first guess to check: nothing changes until you apply it, and you can undo it.
Below it, a **room map** from above places and turns each
camera and shows the wedge it sees, worked out from its lens and zoom, and the buttons can be moved and sized by hand.
Expand the map over the whole window and the chosen camera's own picture sits beside it: press the stage's corners in
the picture and the manager works out where that camera stands, how high, which way it points and how far it tilts,
offered on the map to take or leave. Or press nothing: **Find it on the map** matches the camera's picture against the
set's map from photos (or the wide shot) and works out all of that, field of view too, saying how sure it is. A network
PTZ camera found that way is asked its pan, tilt and zoom, and the map then follows it live as it turns and zooms
(new, and not yet tried with a real camera at a real venue).
Or let a camera phone place itself: mounted where it stands, its AR finds the
floor, you mark the set's corners (on its screen, or on the picture it sends to the dashboard, with nobody at the
phone; on a kitchen counter's top when the counter hides the floor), and it works out its own place, height, aim, tilt and field of view (new, and not yet tried on the phones). A camera given a height and a tilt is drawn by what it really sees of the floor,
with a side view of it against a performer.
Each kind of event can have **a set of its own** under the
map: take a photo or two of the set with any phone, press four points on the floor round something you know the size
of, and it is straightened into a map from above, to scale (or measure the set with a camera phone's AR, which marks
its corners in metres and needs nothing pressed; or simply walk round it with a phone, which scans the floor, the walls
and every counter, stage and riser at its height, L-shaped counters and walls hidden behind cabinets included, and
proposes the whole set, sized exactly by a tape length if you give one, with the room itself drawn in 3D from the
phone's depth as it was seen, to check and take: both new, and not yet
tried on the phones); or give it **one photo of the set** and a depth model on the computer works out the whole set
in 3D, with nobody walking round it: the stage, risers and counters with their heights, the ceiling, the map, and
where the camera stood, sized by one length you know (new, and not yet tried on a real set); or give a floor plan (a
picture or a PDF), or start from a
template (a kitchen's counter, stove and prep table, a podcast table with its microphones) and move the shapes.
Give the shapes their heights (a stage a metre up, a drum riser on it, a counter, the lighting bars and the ceiling;
the templates start with usual ones) and the gimbals are tilted to performers standing on the stage, not the floor
below it. A camera phone's AR shows the height of a raised floor it is aimed at (new, and not yet tried on the
phones). **The set in 3D** shows it all at its heights, to turn round, move and zoom: each camera where it stands with
what it sees, on the floor and at head height, and a gimbal camera following its phone live. A fixed camera knocked on
its stand since it was placed is noticed from its picture and said on the map, with nothing changed for you (new, and
not yet tried with a real knock).

![The room map: each camera placed and turned, with the wedge it sees](docs/screenshots/04e-room-map.png)

![A set for Cooking: a kitchen's floor plan with the template's counter, stove and prep table, the cameras placed round it, and a set made from photos, a floor plan or a template](docs/screenshots/30-set-map.png)

## Temperatures, run by run

![Temperatures: one show set beside another, and each phone's cooler](docs/screenshots/05-temperatures.png)

Every phone's temperature is kept from every run, so one show can be set beside another: which camera ran hottest, how
long it took to settle, and whether a change of mount or picture size helped. Phones with a cooler clamped on have it
listed beside them: the cooler's own temperature, its fan and its lights. (In the demonstration, Stage Left and Drums
have one.)

**And what the show costs the computer.** The **Computer** page does the same for the computer the manager runs on:
its processor, graphics chip, memory and chip temperature as they are now, with a warning when macOS holds the
processor back for heat, and each recording or streaming run drawn over its length, one run set beside another. Beside
the cost is what it was spent on: how many cameras came in over SRT and over NDI, each camera's picture size, bitrate
and link (round trip, packets lost), the programme's size and bitrates, the mixing desk's sound, what each of the
show's programs took, and how many frames came late. So what a show of a given size needs is read from shows, not
guessed. (New: seen so far with the demonstration's made-up show, not yet with a recording from real cameras.)

## AI assistance: none, Standard or Plus

![AI assistance: each step of the set-up, checked as it stands](docs/screenshots/17-ai-assistance.png)

How much AI helps is a choice for each installation, so a modest computer can still run a show:

| Level | What it does | What it needs |
| --- | --- | --- |
| **No AI** (the default) | Shots by hand, from Stage Shots, by timed rotation, or switched to whoever is talking; the safety rules still cut away from a camera that fails | Nothing extra: no model is downloaded or run |
| **Standard** | A vision model on the computer rates every camera, zooms in on and follows a performer, listens for the instrument to the fore, and can cut to the camera a performer looks at | About 7 GB of graphics memory: an Apple silicon Mac with 32 GB or more, or an NVIDIA card with 8 GB or more. About 4 GB with the smaller of the two models the manager can run |
| **Plus** | Standard, and consenting performers recognised: stars given priority on any camera, cameras that follow a named performer, framed ten times a second by a fast person detector | Standard's, and a small person detector (YOLOX-s) |

Choosing a level shows its set-up as steps, each checked live: a button for what the manager can do itself (download
the model, run it as a service on the computer only, point the director at it, add the detector), and a ready-to-copy
command for what needs an administrator's password. It also says honestly whether a level fits the computer. Listening
for instruments has its own steps, down to the OBS settings that let the manager hear the programme.

On the Director page this is a single line (for example "Plus AI: 10 of 16 steps done") with a button to continue; the steps
sit in a fold, closed until you open it. The screenshot above shows the steps unfolded.

## The director

![Director page: how shots are chosen](docs/screenshots/06-director.png)

Shots are chosen by a **vision model** running locally (any OpenAI-compatible server; llama.cpp with Qwen3-VL 8B here,
or the smaller Qwen3-VL 4B, which costs OBS less on the same graphics chip and has not yet directed a real performance),
guided by plain-language wishes ("stay on whoever is singing; the drums for fills"). A **look-ahead** holds the
programme a few seconds behind real life, so the model sees each moment in the phones' own pictures before it airs and
it can pass over an empty or blurred shot before it airs. The director can also:

* **zoom in on a performer and follow them**, leading a walker with room ahead, and never zooming in on nobody: empty
  pictures, boxes no person could fill and scenery the model keeps mistaking for a person are all refused;
* use a camera's **telephoto lens** for tight shots, changing lens only while that camera is off air, and keep it in
  focus (new): a phone's telephoto can go soft on a still scene, or as the phone warms, so the phone focuses each time
  the telephoto takes over, and the manager has it focus again as it warms, only while that camera is off air (both
  tried on a Galaxy S23 and an S23+; not yet with the director choosing by itself through a show);
* **cut to the camera the performer is looking at** (on a Mac, with Apple's Vision framework; off unless chosen);
* **listen** to the programme sound to favour the camera on the instrument that is to the fore, or, once the mixing
  desk's channels are accepted at sound check, hear each instrument from its own channel (new);
* show the **crowd camera** when the crowd is lively and the stage is quiet.

Without a model it can rotate through the cameras on a timer, or leave the choice to a person.

**A camera out of step stays off the programme** (new; tried in tests only, not yet on real cameras). On a Wi-Fi
that loses packets, one camera's picture can slip a fraction of a second behind the others. The manager reads that
from the timing in each picture, and while the director chooses the shots it does not cut to such a camera, takes
it off air if it is on, lines it up off air and chooses it again once it reads in step. One camera always stays.
When you choose the shots yourself it is only labelled, unless you ask for the swap: then it is announced ten
seconds ahead, with a button to keep the camera on air. Each recording's log says how long any camera was on air
out of step.

**One switch says who is choosing** (new). On the Show page and Stage Shots, three buttons: **By hand**, **Rules**
(timed rotation, whoever is talking, the safety rules) or **AI**. A badge at the top of every page says which is in
charge: *AI choosing*, *AI starting…* while the model loads, *AI not answering* when its answers fail (the rules choose
meanwhile), or *AI off*. While the show is recording or streaming and the AI could be choosing but is not, the badge
flashes, and the Show page offers **Switch to AI** or **Not this show**. With the model on the same computer, it is
stopped five minutes after the switch leaves AI, so its graphics memory is free for OBS, and loaded again (up to 90 s)
when the switch goes back to AI or something else asks it.

**The model and OBS share the graphics chip, and the manager watches what that costs** (new). On a Mac with many 4K
cameras and a 4K recording, a model asked without a pause can push OBS past the time a frame lasts. The manager reads
OBS's own count of late frames, tells the seconds the model worked from the seconds it rested, and says on the Show
page when the model's work is costing frames. Switched on (Director page), it then rests the model between its looks
until the late frames are few again, and says so in the audit log. A computer with room is never slowed.

### Scene Chat: guiding the director through the show

![Scene Chat beside the Show page: the wishes in force, the show's chat and the director's replies](docs/screenshots/24-scene-chat.png)

Down the right of the Show and Stage Shots pages, **Scene Chat** feels like talking to the director. A **standing
brief** says what holds all show; during it, type wishes as they come ("more focus on the keyboards", "less on the
drums") and they go on top of the brief, newest first, for the model's next look. The director answers each at once
("More on the keyboards.") with a canned reply, so the chat never costs the model any time, and notes what came of it
("Cut to Keys: rated best by the model."). A wish that names an instrument, the audience or a camera moves that camera's
rating itself, so it changes the shots and is not only advice to the model, and never puts an empty or blocked shot on
air. About a minute after it first moves a shot, the director asks **"Is this better?"**: *Better* keeps it, *Too much*
halves it, *Undo* clears it. Type "cycle" or "mix it up" and it goes round the cameras worth showing until "stop
cycling" (all new, tried in tests only, not yet at a show). A newer wish about the same thing replaces the older, four at most are in
force, each lasts 15 minutes unless cleared, and "clear" goes back to the brief. **Again**, under a wish you sent
earlier, sends it once more without retyping. And when you want two cameras side by side now, not when the model
agrees, type "split Keys and Drum Cam" (or "split keys, drums and bass"): that one is a command, and the split is on air at once. A pair you want side by side
whenever both are worth showing can be ticked under **Favoured split screens** on the Director page. On a tablet it opens over the page,
on a phone it is a sheet from the bottom; it needs Standard or Plus AI, and keeps the show's chat until New show.

### Search: find the button, or ask how

Nobody remembers where every setting lives. **Search**, at the top of the side bar on every page (or press `/`), takes
what you are looking for in your own words: "record the programme", "pair a gimbal", "shot length". It opens the page
the thing is on, scrolls to it and outlines it. It searches the guide too, to read without leaving the page. And with
Standard or Plus AI you can simply ask ("How do I add a phone?"): the model on your own computer answers from the
guide, with the parts it used a press away. While the programme is on air the guide's own words are shown instead, so
the director's model is never kept waiting; nothing asked is kept, and nothing leaves the computer.

## People: consenting performers, and nobody else

![People page: made-up performers enrolled under a contract, stars and the cameras that follow them](docs/screenshots/18-people.png)

At Plus, performers who have agreed can be enrolled on the day: take a picture from a camera, click the performer the
detector outlines, and give a name, a role (a **star** gets priority on any camera) and the cameras that **follow
them**. Reference pictures are taken in what they will perform in.

* **Consent per purpose**: being recognised during the show, and, separately and optionally, helping improve MCVSAID.
  One tick confirms a performer's signed release, or the production says once that releases are handled by contract.
* **Nobody else is identified.** The director only ever recognises enrolled performers, and never zooms in on someone it
  does not recognise.
* **Faces only with their own consent.** Where a performer's release covers their face, a clear face is used beside
  how they look; otherwise only their appearance is.
* **Kept briefly and encrypted**: a small thumbnail and appearance (and, where agreed, face) descriptors, deleted
  at the end of the show day unless the production chooses longer, and at once on removal or "Delete all performer data". Logs say "performer 2",
  never a name. Pictures kept to improve MCVSAID are pseudonymised, with everyone else in them blurred.
* **Faces, only with their own consent.** Where a performer's release covers their face, a clear face is used beside
  how they look, and outweighs a matching costume.
* While recognition is on, every page says so.

The people in this screenshot are made up, and their pictures are drawn figures.

## Face blur (experimental)

<img src="docs/screenshots/25-face-blur.png" alt="Face blur settings: the audience camera blurring every face on its phone, with this computer as a backup, at ten looks a second" width="360" align="right">

**On the phone first.** A camera whose picture must never leave it unblurred can blur every face **on the phone
itself**, before anything is recorded or sent: its stream, OBS, the computer's copy and the phone's own recording are
all blurred for good, and no unblurred copy exists anywhere. The phones now find faces with the same detector as the
computer (YuNet), which finds turned and small faces too: on test scenes it found 78–84% of faces, against 31–38% for
the phones' earlier detector.

**The computer as a backup.** With *On the phone, with this computer as a backup*, the production computer keeps
watching that camera a few seconds ahead of the programme and covers in OBS any face the phone left showing: one
walking in before the phone has looked, or one it lost for a moment. The phone reports where it blurred each frame,
so the computer knows which faces it already covered and adds only what was missed. If the phone's own looks stop, it
blurs its whole picture.

**On the computer alone**, faces are blurred live in OBS for the whole show or camera by camera: every face, everyone
except consenting performers, or only chosen performers, covered before OBS shows them, with a fail-safe that blurs a
camera whole if its pictures were not all looked at in time. Recordings can be blurred again afterwards, every picture
looked at more closely.

**It is experimental and can miss faces**, especially small, turned or fast-moving ones, so it is hidden and off until
an administrator switches it on, and it should not be relied on to hide anyone.

<br clear="right">

## Colour that matches from phone to phone

![Colour page: white balance and exposure on every phone, and a LUT per camera](docs/screenshots/07-colour.png)

Phones of different makes see the same stage differently. From one page, every phone is set to the same **white
balance** (in kelvin, where the phone allows it, or its nearest preset) and its **exposure locked**, and each camera
gets a correction **LUT** in OBS: fitted from a colour chart, or by matching every camera to one of them on the part
of the scene both show, found in their pictures, no chart needed. The LUTs go with each recording's camera files, for the edit. No chart to hand? Open
`https://calibrate.mcvsaid.local` on a tablet: its **colour card** shows a 24-patch chart, an 18% grey, a grey scale
and colour bars, and its **sync flash** is the one Calibrate sync uses.

**A chart that stays by the stage beacon.** Leave an X-Rite ColorChecker standing beside the beacon and the manager
finds it in every camera's picture by itself, reads it after each beacon run and every ten minutes, and shows each
camera's distance from the reference camera on it and whether it has gone darker, warmer or greener. A camera that
drifts is matched to the reference again (a network PTZ camera's own white balance and exposure first, before the
show), never while it is on air. A cable or glare across the chart's greys is noticed and said, not fitted on.

**A set of corrections for each light** (new; checked on recorded footage, not yet tried live). Name a **lighting setup**,
"day", "lamp" or "stage wash", and each colour match is kept in the one in use; one press puts every camera on another's.
When the light has moved away from the one the corrections were made in for a few minutes, the Colour and Show pages say so,
and name the saved setup that fits better if there is one. It never switches by itself.

**One person calibrates from the stage.** Give whoever sets up a **setup tech** account: it opens Set up ›
**Calibrate**, and the Operate page's gimbal positions, and nothing else. They walk on stage with a phone, log in on the calibrate page and hold it up. **Calibrate
sound** flashes and beeps while the manager measures every camera's lip sync; **Calibrate colour** shows a chart that
the manager finds in every camera by itself (no clicking corners), fits each camera's colours and puts the corrections
in OBS; a network PTZ camera's own white balance and exposure are brought to the phones' first, on the same chart,
once that is allowed for it. With a network camera, **Time the network cameras** flashes while the manager times it against the phones by
the flashes both see. The Calibrate page at the PC follows along. A run left half-way (the page closed, the phone
put away) is picked up where it was or ended from the phone, and never keeps the next one from starting.

**Try things out without risking a show.** A **tester** account, at the manager PC, sees what an operator sees, and can
change things only for the hours an administrator allows and while OBS is neither recording nor streaming, or only
recording a test run the administrator confirmed. Every dashboard page says **testing mode** across the top, with a button to
end it.

**Before the show, one list says what is lined up.** The same page gathers what the manager already knows and says of
each thing that it is ready, needs doing (and what to do) or cannot be told: first whether OBS itself is open and answering, with a **Start OBS** button when it is closed, so a closed OBS is never found out part way through a check (and an OBS that has frozen, answering but no longer drawing pictures, is said across the top of every page, with what to do: quit it and open it again); each camera's lip sync and whether
anything has moved it since it was measured (the manager measures it again by itself from the room's sound, or at a button), the programme measured since its sound was last changed, the programme
mix's timing, each network camera timed against a phone and its input volume, each camera's colour match and whether
its white balance, its exposure or the light on the stage changed since, whether OBS has each camera's sound with its picture, the camera relay on the manager's release, and any camera that dropped its connection in the last hour, with the reason it gave. On the phone, the **Pre-show
calibration check** offers the stage beacon first when one stands ready: it sets each camera's lip sync and times a
network camera from where it stands, so that you walk only to the cameras it leaves, then takes you from camera to camera: hold the phone in front of each one and tap, and the manager puts that
camera on air with its own microphone and sets its lip sync; a network camera with a Director View camera is timed
at that phone's stop. When the cameras' colours need matching they are matched by what the cameras see (a network
camera's own white balance and exposure brought to the phone's first), and each is
shown on the phone beside the one it is matched to, to keep or leave; it ends by asking where the
programme's sound should come from: one camera, or every microphone joined in time.

**A camera with a view of its own keeps its own colours.** An overhead camera over the drums, facing the other way
from the rest, shares no view to be matched on. When a match finds such a camera, the manager names it, says what it
saw and asks, with one button, whether to leave it out of colour matching; it never leaves one out by itself. Left out,
it is not matched by the view again and no longer counts as needing a colour match, until someone puts it back from
the Colour page. (New: not yet tried with cameras.)

## Recordings

![Recordings on the phones: copied over the network and verified, step by step](docs/screenshots/08-recordings-local.png)

**On the phones.** Each phone can record its own full-quality copy while it streams, and the copies are taken to the
computer over the network after the show, verified, and filed by camera. Phones' copies are only ever cleared when that
is explicitly switched on. Recording and streaming together makes a phone work harder and run hotter: in testing it ran
some phones too hot to use, so **test it on the intended phones**, at the intended picture size, for the full length of
a show. A clamped-on phone cooler changes that: see [Phone coolers](#phone-coolers-experimental).
The page walks through it in four steps (window, copy, check, clean up) with the one to do now marked, and each
notice at the top carries the button it names.

![Recordings on the computer: the programme, each camera's own file, the edit and the camera relay](docs/screenshots/09-recordings-pc.png)

**On the computer.** The production computer can keep every camera's stream as it arrives (camera files, through the
camera relay), at no cost to the phones. Each programme recording then comes with one file per camera, the cuts as an edit (EDL) a
videographer can open in Resolve or Premiere and re-cut, and each camera's colour LUT. It also comes with **every camera
in time on one timeline**, for anyone who would rather record now and cut later, with or without the AI: a multicam clip
for Final Cut Pro with the show already switched in it, and a track for each camera with the live cut for Premiere Pro and
DaVinci Resolve (new; checked on two real recordings, not yet opened in the three editors). A network camera
has its file too: the relay keeps the stream the camera itself serves, untouched. Camera files are a
setting of their own, off until chosen, since they take disk space.
Where the programme is recorded is chosen on the page, an external drive included. If that drive is unplugged, every
page says so in red and Record waits until it is back or another folder is chosen; pulled out in the middle of a
recording, it ends the recording only, and the programme and the live stream go on (new: tried with a disk image pulled
out by force, not yet with a real drive during a show).
**Record** and **Stop** wait for the programme, which runs a few seconds behind, so the file starts and ends with what
was happening as they were pressed, and recipe steps are marked where the file shows them.
From the camera files the programme can also be made again afterwards with every camera in step to within a frame
(`render-programme`): each camera's picture is placed by the moment the phone took it, read from the timing strip it
draws, not by when it reached the computer. That render is a clean master: the same cuts, splits, fades and zooms,
network cameras included, without the overlay, from a recording made by OBS or by the engine. The **programme engine** (new) does the same live: a service beside the
manager makes a 4K programme of its own as the show goes, with the same cuts, splits and zooms as OBS, every camera
placed by when its picture was taken and one delay behind real life, so a camera whose Wi-Fi stalls freezes in place
for a moment rather than falling behind. Its programme carries the programme mix, placed by when the sound was taken
on the same timeline as the picture, and a switch puts it on air, with OBS's own cameras a click away as the fallback.
**Now it can do without OBS** (new): Record and Stop record the engine's own programme, a file named and filed as
OBS's are, with its cut log, camera files and edit beside it; the live stream comes from the engine too, with the
overlay drawn by the manager and laid on in the engine, a 1080p stream that connects again by itself if the line drops,
and can go out through a network adapter of its own with a backup (a phone's hotspot, say). It is set up on one page,
**Live stream**: pick YouTube, Twitch, Facebook Live, Vimeo, Restream or any other RTMP address, paste the stream key,
and choose a quality from 720p to 4K with a bitrate suggested for that service; the page says how much upload it needs
and warns when a limit is passed (the page is new, and no stream set up on it has gone out yet). OBS can be closed, or left
open and idle as a second fallback. The Operate page's **Monitor** takes the place of OBS's multiview: every camera
in use as a small picture, the engine's own picture of the programme, and how the engine is doing (frames late or
skipped, any camera frozen or missing, its recording and its stream); **Listen** plays the programme's sound in the
browser with a level meter. The voice calls and the recipe's spoken cues hear the programme's sound straight from the
engine, a second or so sooner than through OBS, with no loopback sound device to set up. If the engine stops, a
supervisor starts it again within seconds: a recording carries on in a second part beside the first, missing only the
few seconds it was down, a stream connects again, and every page says so meanwhile. So far it has recorded with six phones and
a PTZ camera for about 45 minutes with OBS open but idle and 58 minutes with OBS closed, and streamed at 1080p for 34
minutes to a test receiver on the same computer with no reconnects or dropped frames. Then, with OBS closed, it recorded
the same cameras for three hours while streaming to a Twitch channel at 1080p: no reconnects, and every picture arrived,
but the sound cut out 32 times for a moment, about ten seconds in all, when one phone's Wi-Fi stalled. The cause is
since fixed, and tried in recordings of up to 16 minutes, not yet over three hours. It has not been used at a show; the Monitor and Listen are not yet tried with phones
streaming. A whole run can be made with OBS never opened (new, not yet tried with cameras): Get ready leaves it
closed and sees that the engine is on air, the programme has its sound and takes in a camera that starts later, the
director is shown pictures and can choose a network camera that comes through the relay, and the Show page shows the
engine's own picture of the programme and each camera's picture from the relay with its colour match on. If the engine
is lost it comes back by itself rather than handing the programme to an OBS that is not there. Face blur in the
programme and a network camera over NDI still need OBS. Each camera keeps its colour match there (its LUT
applied on the graphics chip, as OBS applies it), and a camera whose pictures stop coming in time is taken off air by
the director until they do. The
stage beacon measures how far each phone's clock is from the others' (light reaches every camera at once) so the
engine can put each one right.

**Social cuts, made by the AI after the show (new; tried on one real cooking show).** One press turns a finished
cooking show (or podcast, panel, service or creator video) into a cut for social media: one unbroken run with nothing
skipped, every word at normal speed and the waiting fast-forwarded, with a ▶▶ badge saying how fast and a word on what
is happening ("Baking"), and the show's own recipe card and step captions as the programme showed them, its ingredient lines at the words that name them.
It comes in two versions: the full one, and a short one that keeps at normal speed only what must be said, each
ingredient and step of the recipe where the cook says it, and says what it covers. Each comes 16:9 and 9:16, with the
subtitles in an `.srt` beside it. The pictures come from each camera's own clean file, lined up with the programme by
its pictures; the director's model finds where each step is said, names the waits and swaps an unreadable close-up
for a clearer camera. A second pass with the whole show heard catches what the live director missed: "if we look at
the oven" shows the oven as it is said and keeps it on while the bake is talked about, a call missed live is taken at its word, and quick glances back and forth are
left out, so the cut can come out better than the livestream. Then you review and edit it in an editor laid out like an editing program's: a media bin, a source monitor
to mark in and out points on any camera's own file, a program monitor playing the edit, and a multitrack timeline
(V1 the cut's camera, V2 and V3 for your own clips over it, A1 the programme's sound and A2 your clips' sound,
mixed), where a camera or a pace can be given to any stretch by dragging: what to check first is listed, each shot shows every
camera's picture to choose from, and the short version's lines can be ticked or unticked; your choices are kept for every later cut.
And the cuts learn from your reviews: each shot you change is kept with what was said around it, and later cuts show the
director's model the corrections most like the moment it is deciding, as examples, listed on the page for you to remove.
Everything runs on the production computer, after the show, never during one.

**Every mixer channel, after the show (new; tried on made-up recordings only).** With an audio node, or the
production computer capturing the mixer's USB itself, recording the mixer's channels, one command fetches them and lines them up with the programme recording by their sound, the
mixer's clock drift taken out and any lost sound put back as silence where it was lost. Each channel comes out as a
24-bit BWF whose timecode matches the edit, with a REAPER session and the gaps marked, or as one Matroska file of
the picture and every channel, ready to remix the show.

## Adding a phone

![System: cameras and devices, with battery protection and silence while armed](docs/screenshots/10-add-phone.png)

Plug a phone in by USB and the manager installs the app, grants its permissions, makes it the phone's manager (so it
can be armed, restarted and updated remotely), exempts it from battery saving and pairs it: each step checked first and
skipped when already done, so the same page repairs a phone whose settings have drifted.

<img src="docs/screenshots/16-setup-code.png" alt="A set-up code for a factory-reset phone (hidden)" width="420" align="right">

**No cable at all:** a factory-reset phone taps its welcome screen six times and scans a code. It joins the Wi-Fi,
downloads the app from this repository, checks it is signed with the installation's key, sets itself up, moves to the
camera network and connects. The code carries everything the phone needs; the manager keeps none of its secrets.

<br clear="right">

## A network camera beside the phones

A camera that is not a phone, such as a PTZ camera on the network, can be one of the show's cameras. OBS takes its
picture over **NDI**; the manager knows it by a name, a slot and the NDI source it sends, and lists the NDI sources it
finds for you to choose from. "Refresh OBS scenes" makes its source and its scenes, its card says whether OBS shows
its picture, and the director cuts to it like any other camera. In a split screen it fills its half, centred on
the middle of its shot. It has no timing strip, so the manager lines it up
with the phones by what the pictures show: when the same things are seen to happen in its picture and a phone's, it
sets the camera's delay by itself, and keeps doing so through the show. The camera's sound is a second check on
that, and takes over when the stage is still but the music is not. To set it at once, before anything has happened
on stage, hold the calibrate page up where it and a phone camera both see it: the page flashes, and the delay is set
from the flashes both saw.

Give its card the address of the camera's own stream and, with camera files on, each programme recording comes with
the network camera's own file beside the phones', kept as the camera sent it. **Start stream** and **Stop stream** work
on it as on a phone (new; tried on a Tenveo over SRT, not yet over NDI): on its card, on the Operate page and with
every camera at once, and Get ready starts it. Stopped, nothing of it reaches the computer and the director leaves it
out; its readiness says it is stopped rather than at fault.

Where NDI does not keep steady time, as it may not over Wi-Fi, a camera that can send **SRT** can come in the way the
phones do instead: chosen on its card, the camera calls the manager's camera relay, which passes its stream to OBS,
holds it in step with the phones and keeps it for its camera file, and its scenes in OBS are changed over for you.
A camera that sends its sound only by RTSP still has it in its camera file, kept while the programme is recorded and
lined up with its picture.
(New: the camera's stream has been tried on a real camera, the rest not yet.)

Its card shows only what applies: no battery, temperature, lens, recording or app, and none of those counts against
it. It needs the free [NDI runtime](https://ndi.video/tools/) and the DistroAV plugin in OBS; without them everything else runs as before and the
camera says what is missing.

A network PTZ camera can follow the way the phone cameras do. MCVSAID chooses who it should be following and aims it
there; the camera's own tracker holds the shot. You set its control address on its card and arm Following, and
nothing is sent to it until you do. Its named shots are the camera's own presets ("show the pot"), and "stop
tracking" and "close up" work on it. The catch is that the camera picks its own subject within the area it is aimed
at, so it cannot be pinned to one named person. Where performers keep to their places, a preset for each stage area
does the job. Tried on a real Tenveo VX30M-Ultra so far: aiming, zooming, home, presets and its tracker switched by
hand. The manager aiming it by itself while the camera's own tracker runs has passed its tests against a stand-in
camera only; in a first try the real camera ignored an aim sent while its tracker was on.

**One clock for every camera.** The manager serves its computer's clock over NTP on the camera network, and a
network camera's card has **Keep its clock here**, which points a Tenveo's own clock at it, asked every minute. The
times every camera writes into its pictures are then on one clock, the one MCVSAID lines the feeds up by, with or
without the internet. (New: tried on a Tenveo VX30M-Ultra, whose clock, months out, was set right at once.)

**The Director View camera.** Mount a phone right beside the PTZ camera, still (not on a gimbal) and showing the
whole stage, and it becomes the PTZ's **Director View**: the view the director aims it by. The two look from the same
place, so wherever someone is in the Director View's picture is the way the PTZ turns, however far back they stand,
with no room map needed. Choose it as the **Director View camera** on the PTZ camera's card, aim the PTZ at the middle
of that phone's picture and press Set. The Director View is also the PTZ's stop in the Pre-show calibration check,
where the PTZ is timed by its flashes and matched by its chart, and it is a camera of the show in its own right: the
wide shot the director cuts to. Not yet tried with a real camera and phone side by side.

On the Operate page it sits beside the phones: its picture as OBS has it, and the same Xbox controller or on-screen
buttons to aim and zoom it, stop it, set its home and send it back there, and switch its tracker on or off, with its
presets as its Positions. If the page closes while it
is turning, the manager stops it.

## Cameras that look after themselves

Phones mounted out of reach have to keep going on their own:

* **A frozen picture is revived.** If a phone stops producing pictures while its sound goes on, the app reopens the
  camera, then restarts the capture, by itself; the manager also rebuilds an OBS source that plays with no picture, and
  opens again one that plays its picture without its sound.
* **A stream sent into nothing is restarted.** If the production computer moves to another address (its network
  cable pulled and its Wi-Fi taking over, say), phones paired by name send their picture to the new address by
  themselves, and the manager restarts any phone's stream that says it is streaming while nothing of it arrives
  (new; not yet tried with phones). With the cable out and the computer's Wi-Fi on the camera network, System ›
  Network offers the Wi-Fi with a button.
* **A stream that is stopped and started comes back as it was**: at the phone's own zoom, and a stop is confirmed within
  a second or two (tried on six phones).
* **The camera Wi-Fi is rejoined** by an armed phone that loses it (a router restarted, say), without anyone touching it,
  and by a phone that is on it but cannot reach the manager (after roaming between a router's access points, say).
* **Battery protection.** A phone charging all show from its Ethernet hub holds its battery short of full, which keeps
  it cooler, where the phone has a charge limit.
* **A charger that does not keep up.** A phone says it is charging whenever it is plugged in. The manager watches
  each phone's battery level over time, and when one on power is still losing charge while it streams, its card
  says how fast and how long it has left, in time to give it a stronger charger or cable.
* **Something else using the computer.** The manager tells the show's own programs from everything else running on
  the computer, and says so when another logged-in user's programs, or other programs of your own, take a good share
  of the processor: which account, which program and how much, before the show and in the chat during it.
* **Looking only as often as it needs to.** A phone following someone with its gimbal looks for them often while they move
  and seldom while they stand framed: about 40% fewer looks on recorded footage, with people as well framed (new; not yet
  run on a phone at a show).
* **One decoder a camera.** The manager decodes each camera once for everything in it that looks at the picture: with
  seven 4K phones replayed, about a third of the processor time and a sixth of the memory it took before (new; not yet
  measured at a show).
* **Stepping down for heat.** A phone that Android says is getting hot looks for faces less often while following,
  then sends its stream at a lower bitrate, without a break in the picture, and comes back to full a minute after it
  has cooled. Its own recording, if it makes one, stops first, as before, so the stream survives.
* **Silence while armed.** An armed phone plays no notification, call, alarm, key click or charging sound that its
  microphone could carry into the show, and gets its owner's settings back once disarmed.
* **Clocks.** A camera whose clock has drifted is shown with a **Fix** button that takes it off air, sets its clock and
  brings it back, in step. A phone that restarted without the time, its clock months out, still reconnects and is set
  right by itself.
* **Phone coolers.** A clamped-on Black Shark cooler is controlled from the dashboard over Bluetooth: see
  [Phone coolers](#phone-coolers-experimental).
* **Gimbals.** A phone on a Hohem gimbal is aimed, and can follow someone, from the dashboard: see
  [Gimbals](#gimbals-aim-a-camera-or-let-it-follow-experimental).

## Gimbals: aim a camera, or let it follow (experimental)

<img src="docs/screenshots/05c-gimbal.png" alt="A camera card on a gimbal: hold-to-aim arrows, Follow set to the most prominent face at Normal speed, following" width="300" align="right">

A phone on a **Hohem iSteady X3 or MT3** gimbal becomes a camera you can point from the dashboard. The camera app talks
to the gimbal over Bluetooth, so nothing else is needed: no extra box or cable, and no Hohem app running.

* **Aim it.** Hold an arrow on the camera's card and it turns, at the speed chosen; let go and it eases to a stop. If
  the page closes or the network drops, it stops by itself within half a second.
* **Let it follow.** Choose **Follow → the most prominent face** and the phone finds faces in its own picture and keeps
  that face a little above the middle, turning the gimbal calmly, easing into and out of each turn rather than in jolts, at a **Calm, Normal or Quick** pace, or quicker wide and calmer zoomed in. Someone who turns
  away or walks too far for their face to be found is still followed **by their body**, and someone who walks out of the
  side of the shot is followed on round that way to meet them coming back in, as is someone who crouches or stands up
  out of the top or bottom of it; lose them altogether and it **searches**, zooming out, looking first the way they
  went and swinging wider each way until it finds them again, and if it does not, it looks again a little later. Zoomed in, the top of the head keeps its room. Touch an arrow and you have it
  for three seconds; then following carries on.
  Following, it zooms to keep them about waist up, in as they walk away and out as they come nearer, and it turns
  faster when they are close or walking towards it.
* **Follow a performer** (Plus AI): choose a named, consenting performer, and the manager recognises them in that
  camera's picture about once a second and points the phone at them, so the director's zoom on that camera follows
  them too.
* **Solos and guests** (Plus AI): give a gimbal camera a **follow plan**: its performers in order, with **solos taking
  over** (the sound hears a guitar solo and the gimbal turns to the guitarist, even one this camera doesn't usually
  follow), optionally **prominent players** too, and **anyone** when none of them is in view, so a guest who walks on
  from the other side of the stage is followed. It holds each choice a few seconds so it doesn't flit, and says why it is
  on whom it is.
* **The zoom follows the plan**: the director's zoom on that camera frames whom the plan is on, the soloist or a guest,
  not just a listed performer.
* **Home position**: **Set home** where it points now, at the zoom it has, and **Home** turns it back there and zooms it as it was. After the phone restarts, aim
  it at home and Set home again, and every saved target lines up again, or press **Find home**: it matches what the
  camera sees now against the room it saw as its home was set, and finds home and every target by itself.
* **Checked by what it sees**: after Home or a saved target, the camera's picture is matched against the room it saw
  when that spot was saved, and a degree or two of drift is turned off before it goes on air.
* **Saved targets**: aim it at the pot and **Save as target**; "show the pot" turns and zooms it there in one eased
  move, as someone at the camera would reframe the shot, and "back to me" puts it back as it was. **Go** and **Back**
  on the card too.

  <img src="docs/screenshots/29-gimbal-targets.png" alt="Saved targets on a gimbal camera's card in Cooking: the pot and the chopping board, each one press away">
* **Tracking and zoom off, live**: switch the automatic tracking or the automatic zoom off for one camera from its card,
  or for every camera from the Show page, Operate or Stage Shots. The gimbal stops where it points, the zoom in OBS holds where it is (or as you frame it by hand), **Whole picture** undoes a zoom gone wrong,
  and switched on again each takes up from there. Or say "stop tracking" and "tracking on".
* **If it loses them**, the director takes that camera off air before the audience sees an empty shot (the programme
  runs a few seconds behind): to the best other camera when the AI rates one, otherwise to the stage shot, and it
  doesn't cut back until the gimbal is following again.
* **Aimed from the stage** (Plus AI): with the cameras on the room map, and the gimbal aimed at centre stage and **Set**
  once, the manager uses the wide shot to turn a gimbal that has lost someone back towards where they are, and one
  given a performer towards them before the director needs it. The phone's own following takes over once they are in
  its shot.
* **An MT3's own AI tracker** is shown on the card when it is tracking, and the arrows warn that they would fight it.
* **Hung upside down** from a bar or truss: one tick turns both arrows round, and **Turn picture 180°** (for any phone
  mounted upside down) turns the picture itself. A camera left with a portrait picture shows **Back to landscape**.
* **Portrait or landscape, from the dashboard** (an X3): one button rolls the phone to portrait or to either
  landscape, and the camera turns its picture to match (a running camera is stopped for a few seconds and started
  again). It stays that way while the camera is aimed or follows someone. **Recentre**, the gimbal's **mode** (pan and
  tilt follow, pan follow, all locked, POV) and its **battery** are on the card too.
* **Pairing from the dashboard.** A phone looks for a gimbal or cooler when asked; one can be moved from one camera to
  another, and all coolers re-paired at once, each to the phone it is clamped to.

**Steer it with an Xbox controller.** The **Operate** page shows the cameras you choose live, with no look-ahead, for
the administrator or an operator, at the PC or from a tablet on the camera Wi-Fi (an Xbox controller paired to a tablet
has been tested). The right stick aims the gimbal, the triggers zoom, **A** puts that camera on air,
**View** goes back to the stage shot and **Y** to the previous shot, a right-stick press sends the gimbal home; the
bumpers change camera, and several controllers can drive several cameras at once. Each tile arms, streams and records
its camera (for operators too) and shows its temperature, and the bar's **Arm all cameras** and **Start all camera streams**
get every camera ready at once, asking first with the list. Every camera in use is there, gimbal
or not, each with the same *What it shows* as its card, to change mid-show. Each tile says which lens is making the
picture (main, telephoto or ultrawide) and the zoom, and its live picture can run at 24 frames a second. Each tile has the same Follow
control and follow plan as the camera's card, and Home and Set home: Home stops following while it turns, and a
camera that was following picks it up again once it is home.
**Positions are set up here too:** under each gimbal camera's picture, aim and zoom it and press **Save as…**; **Go**
checks one, **Update to here** fixes it, and Remote's keys and voice calls use the same positions. Hold the
controller's **Menu** and press A, B, X or Y to go to positions 1 to 4. A **setup tech** can open this page to line the
shots up from a phone on stage before the show, with nothing that cuts, arms, streams or records.
No controller? On-screen arrows and zoom buttons do the same, and **Aim** and **Zoom** sliders set how quick they are.
All the live pictures come over one connection, so the page keeps up on a tablet, at `https://operate.mcvsaid.local`
on the camera network.

![The Operate page: Tracking, Auto zoom and Whole picture for every camera, and the same switches on each camera's tile](docs/screenshots/28-operate.png)

Gimbal control is MCVSAID's own and is not supported by Hohem, so a firmware update could change it. (In the
demonstration, Stage Right is on a gimbal; its pictures are drawn, so nothing moves.)

<br clear="right">

## Phone coolers (experimental)

Heat is what limits a phone camera: a phone streaming 4K for a whole show can run warm enough that recording its own
copy at the same time is not safe, and the app stops recording at 47 °C to protect the phone and the file. A
**clip-on thermoelectric cooler** removes most of that heat.

**What we measured** (one evening each, so treat them as early results):

| | Without a cooler | With a Black Shark MagCooler 5 Pro |
| --- | --- | --- |
| Galaxy S23, 4K at 25 Mb/s | streaming only: 43–44 °C within the hour | **streaming and recording together for 2¼ hours: 22–25 °C** |
| Galaxy S20 FE, 4K at 25 Mb/s | streaming only: up to 50 °C | streaming, and briefly recording too: 5–15 °C |

So with a cooler, **recording on the phone while it streams becomes practical**, for a full-quality copy of every
camera even when the network or the production computer has a bad moment.

**Recommendations**

* **Smart fan mode** (the default here): the cooler follows the phone's temperature. Use more only if a phone still
  warms up.
* **Watch for condensation.** These coolers can chill a phone below the room's temperature (the S20 FE read 5 °C), and
  water can then form on it, inside it or on the lens, in a humid room especially. Keep it in Smart, and let a cold
  phone warm up before taking the cooler off.
* **Power the cooler from its own USB charger**, not from a PoE-to-USB-C adapter on the camera network's switch: one
  such adapter took a whole camera network down in testing.
* **Its auto shutdown is kept off** by the camera app: when its timer runs out the cooler turns itself off and cannot
  be woken over Bluetooth until its button is pressed, so the phone switches it off and checks every half minute that
  it stays off.
* **Test on your own phones** for the full length of a show, recording and streaming, before relying on it.

<img src="docs/screenshots/05b-cooler.png" alt="A camera card's Cooler fold: the fan mode, the lights kept off, the cooler's name and firmware" width="300" align="right">

**Managed from the dashboard (experimental, in development).** The camera app finds the cooler clamped to its phone
and controls it over Bluetooth: the fan mode chosen on the phone's card, **its lights kept off** so they never show in
a shot or a reflection, and the cooler's temperature and fan speed shown beside the phone's own, with the Temperatures
page listing each cooler and the readiness check warning if one goes missing. This control is MCVSAID's own and
is not supported by Black Shark, so a firmware update could change it; only the MagCooler 5 Pro has been tried.
Close Black Shark's app while the camera app is in charge: only one of them can hold the cooler at a time.

**Chargers on smart plugs.** The USB charger hubs for coolers and gimbals can sit on TP-Link Tapo smart plugs, switched on
and off from the dashboard's Power page, which also shows whether each is on and whether it answers, and which gimbals and
coolers each one charges: which camera each is on now, and a gimbal's battery. Switching one off says what stops charging,
and warns when a cooler on it is keeping an armed phone cool. The manager reaches the plug directly on
your network rather than through TP-Link's cloud, though the plug must first be added in the Tapo app and wants that account's login,
which stays on your computer. Only the buttons switch it: nothing turns it off by itself in the middle of a show.

**The Mac stays awake through the show.** An unattended laptop running the show won't doze off mid-performance: while OBS
records or streams, or a camera does, the manager keeps the Mac awake with macOS's own caffeinate, and for a while after,
between sets. Add the times of your shows to its schedule, weekly or on a date, or keep it awake for the next few hours while
setting up. It warns when the Mac is on battery or its lid could close, which no program can stop.

<br clear="right">

![The Power page: the charger hubs on Tapo plugs, switched on and off, and the gimbal and coolers each one charges](docs/screenshots/27-power.png)

## System and locations

![The camera relay, on by default: what each camera passes to OBS and how long it is held](docs/screenshots/12-relay.png)

System › This computer shows the camera relay at work, the AI assistance level and how OBS decodes each camera; System ›
Updates has the manager's updates and the phones' camera app together. The relay can be switched off there, under *Advanced: troubleshooting*; without the SRT library it falls back
by itself to cameras streaming straight to OBS, and says why.

![System, Network: how the phones find the manager, and the camera Wi-Fi](docs/screenshots/11-system-network.png)

How the phones find the manager (by its address, or a name announced on the network), the camera Wi-Fi they rejoin,
named **users**, each logging in as themselves as an administrator, an operator (who can run a show from a tablet on the
camera network, with fewer powers than an administrator) or Stage Shots on a phone, everyone logged in,
and updates of the manager itself from the dashboard.

![The Users page: everyone who can log in, by name, each with a role an administrator can change](docs/screenshots/26-users.png)

![Locations: sets of cameras for different places](docs/screenshots/13-locations.png)

A **location** is a set of cameras with its own way of running a show. One computer can move between venues, with
restore points to go back to an earlier set-up, and a whole location can be exported (encrypted) to set up another
computer. A camera a location does not always use can be set **Set aside**, so it never holds up the readiness
check or appears in the show, a camera can be **renamed** at any time (its OBS source and scenes take the new name
too, without a cut), and one can be **removed** for good, its pairing revoked.

## Teleprompter: the script on a tablet, lit as it is said

Write a script on the **Teleprompter** page, a heading for each section, and open it on a tablet beside the camera at
`https://teleprompter.mcvsaid.local` with its PIN (nothing else of the manager opens with it). The words are large, the
one being said is lit as it is said, karaoke style, and the script keeps it at the reading line. It listens with the
speech recognition already on the production computer, so no words leave the building or are kept.

* **Made for the event.** In Cooking the recipe is a script of its own, a section for each step with its concise
  wording first, and it moves with the recipe (and the recipe with it). At a concert a section is lyrics, lit a line at
  a time and moved on by hand; worship has readings followed by voice and sermon points as notes; podcasts and panels
  an opening, ad reads and questions; theatre the MC's links.
* **By hand too.** Section and line buttons, **Play** at a speed you set, a page-turner pedal (it sends Page Down), or
  an Xbox controller. **Mirror** for teleprompter glass, and the words as large as you like.
* **On air at a glance.** The top of the tablet shows REC and the camera on air.

## Karaoke night: sign up from a phone, sing to the screen

![The Karaoke page: the singer up now, the line of guests waiting, and the code they scan to sign up](docs/screenshots/31-karaoke.png)

Choose **Karaoke night** as the kind of event and the cameras become the singer, a duet partner, the host, the stage and
the crowd: the director stays on the singer, goes to the crowd as it sings along, and to the stage between singers.

* **Sign up from a phone.** Guests scan the QR code (on the Karaoke page, and on the singer's screen between songs),
  give a first name and pick a song. No app, no account. The host approves each one, reorders the line and calls up
  the next singer.
* **The words on a screen facing the singer**, at `https://karaoke.mcvsaid.local` with the teleprompter's PIN: who is
  singing and who is next, each line lit as it is sung.
* **Your music, your words.** The track plays from your own karaoke setup. Songs are written or pasted in by you, so
  show only words you have the right to show.
* **Only what the night needs.** A first name and the song, cleared at *New night* or after 18 hours; nothing sung is
  kept.

## On a phone or tablet

<p>
<img src="docs/screenshots/14-phone-show.png" alt="The Show page on a phone" width="280">
&nbsp;
<img src="docs/screenshots/15-phone-cameras.png" alt="The Cameras page on a phone" width="280">
</p>

On a phone the main pages sit along the bottom, with More for the rest; a tablet gets an icon strip that opens out.

---

## The production computer

Everything but the cameras runs on one computer: the manager, the camera relay, the programme engine or OBS (or both)
and, if used, the shot-choosing model. It runs on **Linux or macOS**. These figures come from the two computers it has run on; check them on the one
that will run your show, with every camera streaming at its intended size for the length of a show.

| | Mac (runs it live) | Linux workstation (built on) |
| --- | --- | --- |
| **Computer** | MacBook Pro, M5 Pro (18 cores), 48 GB unified memory, macOS 26.6 | Intel i9-14900HX, 32 GB, NVIDIA RTX 4090 Laptop GPU, Linux Mint |
| **Decoding the cameras** | in hardware (VideoToolbox): six 4K cameras for 27% of one processor core | on the processor: six 4K cameras for about 16% of it (the graphics card's decoder filled up at three 4K and three 1440p) |
| **AI** | Standard (the Plus detector measured there too) | Standard |
| **Shot-choosing model** | llama.cpp natively on the Mac's graphics (Metal), Qwen3-VL 8B: about 0.6 s an answer idle, about 2.2 s to rate six cameras during a show | llama.cpp in Docker on the graphics card: about 1 s an answer |
| **Software** | OBS for macOS, Homebrew (Python 3.13, ffmpeg, SRT), launchd services | OBS (Flatpak), Python 3.12+, systemd user services |

**Memory on the Mac.** Measured with six cameras at 4K (25 Mb/s each), a 1080p programme and a 5.5 s look-ahead:

| | Camera relay off | Camera relay on |
| --- | --- | --- |
| OBS (the look-ahead held as pictures, or compressed in the relay) | 11.0 GB | 2.6 GB |
| Shot-choosing model | about 8 GB (2.4 GB of its own and 5.7 GB of weights on the graphics) | the same |
| **The whole Mac in use**, other apps included | **38.8 GB** | **30.7 GB** |

The processor was 42% busy and the graphics 65%. In use, with five cameras at 4K, the Mac's memory in use has been seen
to approach 40 GB (that reading includes OBS's canvas and recording and whatever else is open). So:

* **48 GB is recommended for five or six cameras at 4K with the shot-choosing model**, with the camera relay on (the
  default), which saved about 1.4 GB of memory per 4K camera.
* **32 GB** is enough for fewer or smaller cameras, or at No AI. The person detector for Plus adds little: about 11 ms
  a picture on the M5 Pro.
* On a Mac the video decoder's load cannot be read, soundcheck by sound needs Linux (PipeWire), and listening for
  instruments needs a loopback sound device such as BlackHole.

**Everything else**

* **Disk** for the programme (about 6 GB an hour) and, if the computer keeps each camera's stream, about 13 GB
  an hour per 4K camera (25 Mb/s), twice that until a recording's files are made. The readiness check works this out
  from the cameras' real rates.
* **A wired gigabit network adapter** on the cameras' own network: six 4K cameras are about 150 Mb/s. Phones on USB-C
  Ethernet adapters (with PoE, one cable for data and power) are steadier than on Wi-Fi at that rate. Phones on
  Wi-Fi can ask for a longer SRT latency (500 to 2000 ms) to ride out interference without falling out of step, as
  every camera is held to one delay, moved by the difference the moment a phone comes back with another latency. A
  camera that falls out of step while it is on air, in a split screen too, is put right there, its picture stopping
  once for about a second and a half, or is kept off the programme until it is lined up again (new; tried in tests
  only). A separate connection is needed for streaming out.

## The camera app

* Android 8 or later; tested on Pixel 3, 4a and 8, and Galaxy S20 FE, S23 and S23+. The latest version is under
  [Releases](../../releases).
* 1080p, 1440p or 4K at 30 fps, H.264 with AAC sound, over SRT, or HEVC on phones that can encode it, which takes about 40%
  less of the Wi-Fi for the same picture (new, still on trial); recording on the phone alongside, where the phone stays
  cool enough.
* Runs as the phone's device manager, so it can be armed, restarted, updated and have its clock set remotely, with the
  screen lock left on.
* White balance and exposure set from the manager; a frozen picture revived by itself; the camera Wi-Fi rejoined by
  itself; its battery held short of full while charging; silent while armed; a clamped-on cooler controlled over
  Bluetooth.
* A Hohem iSteady X3 or MT3 gimbal aimed over Bluetooth, and steered by the phone itself to follow a face or a person.
* Face blur on the phone (experimental): every face found (YuNet) and blurred before anything is recorded or sent, and
  where it blurred each frame reported to the computer, which backs it up.
* Each release here is signed with the installation's release key, and the checksum of each file is published beside
  it. New versions are built, signed and published here automatically.

## Security, briefly

* Phones and manager authenticate each other: a per-camera credential (kept on the computer only as a hash) and a
  pinned certificate.
* The dashboard is reachable from the computer itself; from the camera network over HTTPS, with an operator login, or
  an administrator's password and a code from an authenticator app (a device can be trusted for 30 days) once that is
  switched on at the computer. One login (and one trusted device) serves every easy address of the dashboard
  (`operate.`, `remote.`, `calibrate.`), never Stage Shots or the teleprompter, which keep their own. What an
  administrator at the computer keeps there stays out of reach of the network.
* Set-up codes and USB set-up hand each phone its own pairing; passwords typed for a code are not stored.
* Nothing is sent from an installation to the project: no usage reporting, crash reporting or footage.

Found a security problem? Please report it privately to **security@mcvsaid.com**, never in a public issue.

*NDI® is a registered trademark of Vizrt NDI AB.*

*Other product names belong to their owners. MCVSAID is independent of the makers of the cameras, gimbals,
coolers, plugs and software it works with, and is not affiliated with or endorsed by them.*

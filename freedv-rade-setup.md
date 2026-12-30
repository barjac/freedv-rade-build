# freedv-rade-setup (test version)

freedv-rade-setup sets up the sound routing and rig control for FreeDV on a
Linux PC that already has FreeDV installed with **freedv-rade-build**. It
asks simple questions; if you're not sure, press Enter for the recommended
answer.

It makes, for one radio:

- the four FreeDV "virtual cables" (null sinks) and the links between them,
  your radio's sound card and your headset/speakers,
- fixed names for your USB sound cards (they stay the same after a reboot),
- rig control through Hamlib's rigctld (CAT and PTT),
- an optional transmit band-pass filter,
- if kiwiclient's kiwipanadapter is installed, optionally starting it (a
  KiwiSDR waterfall) together with FreeDV,
- a start script, a desktop icon ("FreeDV", or "FreeDV radio *name*" once
  there is more than one radio) and a FreeDV
  configuration just for this radio. Your existing FreeDV settings and start
  scripts are not changed.

**This is a test version.** Please send any problems, with the log file
(see below), to G4MKT.

## Before you start

- If this PC matters to you, take a backup or system snapshot first (on
  Linux Mint: Timeshift). On a spare test machine that's not needed.
- FreeDV needs **PipeWire**. If your PC still uses PulseAudio, the setup
  will offer to switch it to PipeWire. It shows you the commands to undo the
  switch *before* asking, and saves them in
  `~/.config/freedv-rade-setup/undo-pipewire-switch.txt`. It only switches
  if you answer **y**.
- Have your radio connected and switched on, and know which USB sound card
  is the radio's and which is your headset's.

## Running it

Start **freedv-rade-update** as usual (its desktop icon or
`~/freedv-rade-build/freedv-rade-update`) and choose **(A)udio & radio
setup** from the first menu. That also brings freedv-rade-setup up to date.

Or in a terminal:

    cd ~/freedv-rade-build
    ./freedv-rade-setup --check     # only checks your system (fixes are offered, each with a question)
    ./freedv-rade-setup             # the full setup

When it asks you to plug a USB sound card in, plug it into the socket it
will **always** stay in: its fixed name belongs to that socket.

At the end it offers a test: it links your radio, headset and filter to
FreeDV's FDV_ boxes and shows them in **qpwgraph**, then tidies up again.
FreeDV itself isn't shown in the test. Its own links to the FDV_ boxes
appear only when FreeDV is running and you press **Start Modem**.
Changes you make in qpwgraph only last for now: each time you start FreeDV
for this radio, its links are set up again from a saved list. If you change
any links during the test and want to keep them, type **S** then Enter at the
last question to save them to that list.

When qpwgraph first opens, the boxes are piled on top of each other and the
links look like a heap of spaghetti. Click and drag the boxes apart until they
look like the picture below. Drag any boxes that have no links (other sound
cards, other programs) to the bottom, out of the way. qpwgraph remembers where
you put them, so you only need to do this once.

This is how it should look without FreeDV running (the test, or before you
press Start Modem):

![qpwgraph with the FDV_ boxes linked to the radio, headset and filter](freedv_basic_qpwgraph.png)

- Left: **Radio input** feeds FDV_RX_in, and **Headset input** (your
  microphone) feeds FDV_TX_in.
- Right: FDV_RX_out feeds your **Headset output** (here also the PC's
  speakers, because both were chosen), and FDV_TX_out goes through the
  transmit filter (the two "Fdv-bpf" boxes, labelled with its passband) to
  **Radio output**.
- The speakers box is named after your PC's sound card. If you chose no
  filter there are no Fdv-bpf boxes, and FDV_TX_out links straight to Radio
  output.

With FreeDV running and **Start Modem** pressed, FreeDV's own four boxes
appear between the FDV_ boxes:

![qpwgraph with FreeDV running, unused boxes moved to the bottom](freedv_basic_qpwgraph_with_FDV.png)

- Receive (top): FDV_RX_in → **FreeDV [Radio to FreeDV]**, and
  **FreeDV [FreeDV to Speaker]** → FDV_RX_out.
- Transmit (lower): FDV_TX_in → **FreeDV [Mic to FreeDV]**, and
  **FreeDV [FreeDV to Radio]** → FDV_TX_out.
- The boxes along the bottom aren't used by FreeDV (MIDI, the cards'
  "[Monitor]" outputs, the PC's built-in input), so they're moved out of
  the way there.

### Changing the transmit filter

A FreeDV build with both RADE V1 and V2 has **Tools > TX Filter**:

- **Auto** uses the wide filter (675-2275Hz) for RADE V1, the 1k filter
  (981-1956Hz) for RADE V2, and none in analog.
- **Wide**, **1k** and **Off** stay in use whatever the mode, until FreeDV is
  closed. They can be changed while transmitting, to compare them; there is
  a gap of up to about 0.1s in the audio.

The start script loads both filters, for any build, and connects the one in
use (for a V1 or V2 only build, the one for its mode). The other uses next to
no processor time. In a terminal, `~/freedv-rade-build/freedv-tx-filter off`
(or `wide`, `1k`) changes it, with any build, and with nothing after it, it
shows which is in use. Run freedv-rade-setup
again to get this in a radio's start script made before it was added.

The menu is greyed out if you chose no filter in the setup.

### A software radio (Quisk)

If your radio is an SDR run by a program on this PC, such as **Quisk**,
choose **(S)oftware radio program** at the radio sound card question. It
asks for the command that starts the program (`quisk`). The radio's start
script then closes the program if it is running, restarts the sound, and
starts it again. The sound restart would otherwise cut it off. The program
is left running when FreeDV closes.

Set Quisk up for FreeDV first, in its Config window:

- Add your radio on the **Radios** tab, and use that one. The
  **ConfigFileRadio** settings come from a file and can't be changed in the
  window. Quisk can't delete the radio it is running, so to replace one, add
  the new radio, choose it in "When Quisk starts, use the radio", and
  restart Quisk.
- On that radio's **Sound** tab, set **Digital Rx0 Output** to
  `pulse: Use name QuiskDigitalOutput.monitor` and **Digital Tx0 Input** to
  `pulse: Use name QuiskDigitalInput` (both at the end of their lists). Quisk
  makes these two sound boxes when it starts, so restart it afterwards.
- Don't use `hw:` devices on that tab (for example **Radio Sound Output**
  `hw:0`). They take the sound card away from the sound system, and FreeDV's
  receive audio then comes in short bursts with gaps. Use `pulse:` devices,
  or leave Radio Sound Output empty.
- On its **Remote** tab, the **Hamlib port** (normally 4532) is what FreeDV
  uses to change the frequency and switch to transmit. The setup finds it.
- Use a DGT mode (DGT-U) in Quisk. FreeDV selects it through hamlib.

Running it again later lets you test or change a radio (sound card, headset,
rig control, filter), or set up another radio.

If you have more than one FreeDV build in slots (see `freedv-slot --help`, e.g. `v1`
for RADE V1 and `v2` for RADE V2), the setup makes one icon per slot for
the radio ("FreeDV v1", "FreeDV v2", or "FreeDV radio *name* v1" ... with
more than one radio); in a terminal use
`~/freedv-radio-name --slot v1`. Each slot keeps its own FreeDV settings for
the radio, `freedv-v1.conf`, `freedv-v2.conf` and so on, so things like the
TX level can differ. Each is copied from the radio's `freedv.conf` the first
time that slot starts, so check its TX level then. Running the setup again
keeps the sound, rig control and station settings the same in all of them,
and adds or removes icons to match the slots. Without slots there is one
icon and `freedv.conf`, as before.

## If something goes wrong

- Everything the setup did is logged in
  `~/freedv-rade-build/freedv-rade-setup.log` (the previous run is in
  `freedv-rade-setup.log.1`). Please send that file.
- To go back to PulseAudio, run the commands in
  `~/.config/freedv-rade-setup/undo-pipewire-switch.txt`, then reboot (or
  restore your snapshot, if you took one).
- If a script stops with "the sound server is stuck", reboot. This usually
  means a USB sound device dropped out while in use.

## What it looks like when it works

The whole Linux Mint 22.1 screen: FreeDV, started from the "FreeDV radio
*name*" icon, with **Start Modem** pressed and receiving RADE V1 on 60 m,
and FreeDV Reporter below it:

![FreeDV and FreeDV Reporter running on Linux Mint 22.1](freedv_Mint-22.1.png)

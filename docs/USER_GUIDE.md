# StyleLab — User Guide

*Polish version: [INSTRUKCJA.md](INSTRUKCJA.md)*

StyleLab is a set of three programs for Yamaha Genos styles:

| Program | Use it to… |
|---|---|
| **StyleLab Pads** | Combine two styles on two decks, drag pads/sections between them, audition live over MIDI. |
| **StyleLab Editor** | Open one style, audition sections, edit notes, change programs, send it to a USB stick. |
| **StyleLab Remixer** | Copy whole channels or sections from style B (source) into style A (target) using a grid. |

> **Your originals are never overwritten.** Every save asks for a new file name.

## 1. First start

1. Connect the Genos by USB and switch it on (a MIDI OUT port is needed only for listening).
2. Start the program. If the Genos was switched on later, press **⟳** next to the port list to rescan.
3. Choose the **MIDI OUT** port of the Genos. The choice is remembered.
4. Optional: choose your style folder with **Folder…** in the *Styles* window (and the voice list folder in the *Voices* window, the `.pad` folder in the *Multi Pad* window).
5. The 🌐 button (top right) switches **EN ⇄ PL**; the change applies after a restart.

Close **Genos LIVE** or any other program that holds the MIDI port — only one program can use it at a time.

### Getting your files from the Genos

StyleLab does not talk to the Genos' internal storage — it works on **files on your computer**. Before you start:

The installer creates the folders `Documents\StyleLab\Styles`, `Pads` and `Voices` and points the programs at them on first run, so you only need to drop your files there (you can still pick other folders with **Folder…**).

1. Copy your **styles** (`.sty`, `.prs`, `.T…` files) from the Genos to a USB stick (*Style → USB*, or copy them in the Genos file manager), then to a folder on the computer.
2. Do the same for **Multi Pads** (`.pad` files) and for the **voice list** used by the *Voices* window.
3. Point StyleLab at those folders with **Folder…** in the *Styles*, *Voices* and *Multi Pad* windows. The choice is remembered.
4. When you are done, save as a **new** file and bring it back with **USB→Genos** (see section 6).

Live audition over MIDI needs the Genos connected by USB, but editing, saving and copying files work without it.

## 2. StyleLab Pads

### Layout

![Two decks](img/decks.png)

![StyleLab Pads](img/pads.png)

- **DECK A / DECK B** — each deck holds one style. Rows are the eight style channels (Rhythm 1/2, Bass, Chord 1/2, Pad, Phrase 1/2); columns are the sections (Intro, Main A–D, Fill, Ending). Each cell is a **pad**.
- **Side panels** — *STYLES* (library), *VOICES*, *★ FAVOURITES*, *PAD* (Multi Pad). Open them with the buttons at the top right.
- **Top bar** — port selector with **⟳**, **▶ A + B** (play the selection from both decks), **■ STOP**, and the *what to paste* chips.

### Loading a style
Drag a style from the *Styles* list onto a deck, or select it and press **→ DECK A / → DECK B** (double-click also works).

### Pasting a fragment between decks
1. Select a pad (click). **Ctrl+click** selects pads as layers; you can also click a section button.
2. Drag the selection onto a pad of the other deck (the pad you drop on decides the target channel), or onto a section button.
3. Choose beforehand **what to paste** with the chips:

| Chip | Meaning |
|---|---|
| **NOTES** | Copy the notes. |
| **VOICE** | Copy the voice and the whole channel setup: volume, pan, reverb/chorus/variation sends, cut-off/resonance, EQ, insertion effect. |
| **CASM** | Copy the chord rules (which chords the channel plays). |
| **LOOP PHRASE** | If the pasted phrase is shorter than the target section, repeat it to fill the section. |
| **ALL CHORDS** | After pasting, enable the channel for all chord types (useful if the bass/chords were silent on some chords such as minor). |
| **HEADER** | Also write the voice/effect setup to the style header so the Genos really applies it. Leave on. |
| **CLEAR CHANNEL** | Wipe the target channel before pasting, so nothing of the old setup stays. |
| **LOOP** | Audition in a loop. |
| **AUTO ▶** | Start playing automatically after a drop or selection. |

After a paste a short message tells you whether the channel is now identical to the source (*1:1 ✔*) or lists the differences.

4. The deck's **Save as…** button writes a new style file. Copy it to the Genos (see *Sending to the Genos*).

### Pad menu (right-click a pad)
Solo preview · Edit notes (piano roll) · Insert fragment from a MIDI file · MIDI on a piano grid · Voices · Change voice · Copy all settings (voice, mix, CASM) from another channel · Add to favourites · Clear pad.

### Voices
Open the *Voices* window and click a voice to hear it (with *TRY ON CLICK*), then **drag it onto a pad**. *THIS SECTION ONLY* limits the change to the current section. **Shift + mouse wheel** over a pad steps through neighbouring voices.

### Multi Pad (`.pad` files)
The *Multi Pad* window lists your Genos Multi Pad banks in pages (P1, P2, …). Click a pad to hear it, then drag the pad (⠿ handle) onto a pad of a deck. **Open .pad…**, **New** and **Save as…** manage files; *mix as in the style* applies the channel's volume/reverb/EQ/effects while auditioning; *loop to end of section* repeats the pad.

### Favourites
Select cells and press **★ To favourites** to store a fragment in a bank. Drag a fragment from *Favourites* onto a pad or section any time later. Banks can be renamed, moved or deleted from the list menu.

### Shortcuts
**Space** stop · **Ctrl+Z** undo last change on the active deck · **Esc** cancel a drag.

## 3. Piano-roll note editor

![Piano roll](img/piano-roll.png)


Open it from a pad menu (**Edit notes**) in Pads, or by selecting one channel in the Editor (double-click also opens it).

- **Add a note**: double-click in the grid. **Delete**: right-click a note, or select and press **Delete**.
- **Move / resize / select**: drag; rubber-band to select; **Shift** adds to the selection.
- **Keyboard (left)**: click a key to hear it through the Genos with the channel's voice.
- **Toolbar**: grid size, velocity, **Quantize**, **Duplicate**, **Undo / Redo**, **Zoom**.
- **Playback bar**: port, channel, BPM, **Loop**, **▶ Play**. While the loop plays, your edits join in at the next pass — no need to restart.
- **Apply to style** writes the notes into the style (you still save the style afterwards).

| Key | Action |
|---|---|
| Space | Play / stop |
| ↑ / ↓ | Move selection up / down a semitone (**Shift** = octave) |
| ← / → | Move selection in time |
| Ctrl+A / Ctrl+D | Select all / duplicate |
| Ctrl+Z / Ctrl+Y | Undo / redo |
| Delete | Delete selected notes |

### Recording from a MIDI keyboard
1. Choose the **Input** (your keyboard's MIDI IN) and input channel (0 = any).
2. Set **Count-in** bars and **Metronome**.
3. Mode **overdub** adds to the existing notes, **replace all** starts from an empty part. **Quantize to grid** snaps the result. **Echo to OUT** lets you hear what you play through the Genos.
4. Press **● Record**. Notes recorded in earlier passes are heard in the next ones. **■ Finish recording** adds the notes (Ctrl+Z undoes) and starts the loop.

## 4. StyleLab Remixer

![Remixer](img/remixer.png)


1. Load the **SOURCE** (style B) and the **TARGET** (style A) from the library: double-click = source, button = target.
2. In the source grid (channel × section) select cells — or a whole row/column by clicking its header.
3. Choose *what to copy* (notes / voice / CASM), *where to paste* (same section, or the section selected in the target) and press **⬇ COPY selected cells to the target**. **map channels…** lets you route each source channel to a different target channel.
4. **⬇ Replace WHOLE sections** swaps entire sections; **Clear selected in the TARGET** empties cells.
5. **▶ Preview selection** / **▶ Play together (source + target)** to audition. **Save TARGET as…** writes a new file.

## 5. StyleLab Editor

Load a style, select a section and press **▶ Preview section**. Use the buttons to *copy channels B → A*, *replace a section*, *edit channel notes*, *change a channel program*, *assign channels*, *clear* or *transpose* channels, *import a MIDI fragment*, and open the Remixer. **Save style A** writes a new file.

## 6. Sending to the Genos

Use **⇪ USB→Genos**: pick the USB stick, the folder and press *Send to USB stick* (optionally eject safely). Plug the stick into the **USB TO DEVICE** socket and load the style from the Genos *Style → USB* menu.

### Experimental: AI control (MCP)

StyleLab can be driven by an AI assistant (for example Claude) through the Model Context Protocol: the assistant can open styles, read and edit notes, change voices, and audition sections while you watch the result in the program. This is **experimental** and is **not part of the installer** — it needs Python and manual setup on the AI client side, so it is currently available on request only. As always, original styles are never overwritten; every save asks for a new file name.

### Uninstalling

Use **Uninstall StyleLab** in the Start menu, or run `uninstall.cmd` from the release page. To remove it by hand, delete the folder `%LOCALAPPDATA%\StyleLab` and the Start menu folder *StyleLab*. Your own files in `Documents\StyleLab` (styles, pads, voices) are **not** touched.

## 7. Troubleshooting

| Problem | What to do |
|---|---|
| No port / port busy | Close Genos LIVE and other MIDI programs, switch the Genos on, press **⟳**. |
| Nothing is heard | Check the selected port and that the Genos is switched on and its volume is up. |
| A pasted bass/chord part is silent on some chords | Switch **ALL CHORDS** on and paste again. |
| Pasted part sounds different from the original | Switch **HEADER** and **CLEAR CHANNEL** on, then paste again and read the *1:1 / differences* message. |
| Wrong language | Press 🌐 and restart the program. |

Still stuck? Open an [issue](../../../issues/new/choose) with the style name, the section/channels and what you expected to hear.

## 8. Roadmap

Planned, not yet available — no dates promised:

- **Online sharing between users** — publish your own edited styles, pad sets (`.pad`) and fragments, browse what others shared, and download them straight into StyleLab.
- **MCP in the installer** — AI control without needing Python.
- Ratings, tags and search (genre, tempo, Genos model).
- Uploads will be opt-in and only contain what you choose to share; the author keeps the rights to their work. Commercial or Yamaha-owned material will not be accepted.

Send ideas via [issues](../../issues/new/choose).

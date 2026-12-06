# StyleLab

Tools for building and remixing **Yamaha Genos** styles — drag fragments between styles, edit notes, and audition everything over MIDI.

> This repository contains **releases, documentation and the issue tracker only**. StyleLab is closed-source freeware; see [LICENSE](LICENSE).

## What's inside

![StyleLab Pads](docs/img/pads.png)


| Program | What it does |
|---|---|
| **StyleLab Pads** | Two decks (A / B): drag pads, sections and Multi Pad fragments between styles. A pasted fragment keeps its voice, volume, pan, reverb/chorus/variation sends, EQ, insertion effect and CASM chord rules, so it sounds like the original. Live MIDI preview of styles and Multi Pads on the Genos. |
| **StyleLab Editor** | Open a style, audition sections, edit notes in a piano roll, change channel programs, send the style to a USB stick. |
| **StyleLab Remixer** | Copy whole channels or sections from style B into style A, with channel mapping and a favourites library. |

Highlights: piano-roll editor with live (in-loop) editing and MIDI recording, favourites banks, Multi Pad (`.pad`) browser, Genos voice list, English / Polish interface (switch with the 🌐 button).

## Requirements

- Windows 10 / 11
- A MIDI connection to the Genos (USB) for audition — editing works without it
- Original styles are never overwritten; every save asks for a new file name

## Download

Download **[StyleLab-Setup-0.9.2.exe](https://github.com/Maximusr-1975/StyleLab/releases/tag/v0.9.2)** (v0.9.2, pre-release, Windows 10/11) from the [Releases](../../releases) page and run it. It installs the three programs for the current user and adds Start menu shortcuts. The installer is not code-signed, so Windows SmartScreen may warn: choose *More info → Run anyway*. The version number is shown in each program's title bar; see the [changelog](CHANGELOG.md).

## Uninstalling

Use **Uninstall StyleLab** in the Start menu, or run `uninstall.cmd` from the release page. To remove it by hand, delete the folder `%LOCALAPPDATA%\StyleLab` and the Start menu folder *StyleLab*. Your own files in `Documents\StyleLab` (styles, pads, voices) are **not** touched.

## Using it

> StyleLab works on files on your computer: first copy your styles, Multi Pads and voice list from the Genos via a USB stick (see the [guide](docs/USER_GUIDE.md#getting-your-files-from-the-genos)).

1. Drag a style from the **Styles** list onto **DECK A** and **DECK B**.
2. Pick the MIDI OUT port at the top (⟳ rescans the ports).
3. Select pads or sections, choose what to paste (notes / voice / CASM chips) and drop them onto the other deck.
4. **Save** as a new style and copy it to the Genos (USB stick, or the *USB→Genos* button).

## Roadmap

Planned, not yet available — no dates promised:

- **Online sharing between users** — publish your own edited styles, pad sets (`.pad`) and fragments, browse what others shared, and download them straight into StyleLab.
- **MCP in the installer** — AI control (currently experimental, on request) shipped without needing Python.
- Ratings, tags and search (genre, tempo, Genos model) for shared items.
- Uploads will be opt-in and only contain what you choose to share; the author keeps the rights to their work. Commercial or Yamaha-owned material will not be accepted.

Ideas and votes are welcome in the [issues](../../issues/new/choose).

## Experimental: AI control (MCP)

An AI assistant such as Claude can drive StyleLab through the Model Context Protocol — open styles, edit notes, change voices, audition sections. Experimental, not in the installer, available on request. Details in the [user guide](docs/USER_GUIDE.md#experimental-ai-control-mcp).

## Documentation

- [User guide (English)](docs/USER_GUIDE.md)
- [Instrukcja obsługi (polski)](docs/INSTRUKCJA.md)

## Legal notices

- **Trademarks.** *Yamaha* and *Genos* are registered trademarks of Yamaha Corporation. They are used here only to state compatibility (nominative use). StyleLab is an independent project, not made, sponsored, approved or endorsed by Yamaha Corporation.
- **Photographs.** Any photograph of a keyboard shown in this repository was taken by the project author and is the author's own work (all rights reserved; not covered by any open licence). It depicts a privately owned instrument for illustration only. No Yamaha product images, manuals, firmware, styles, voices or other Yamaha content are included.
- **Your data.** Style (`.sty`/`.prs`) and pad files you use with StyleLab remain yours or their original authors'. Only process and share material you have the right to use.
- **No warranty.** The software is provided "as is"; see [LICENSE](LICENSE). Keep backups of your styles and of the Genos before sending files to the instrument.

## Feedback

Found a bug or have an idea? Open an [issue](../../issues/new/choose). Please include the Genos firmware version, the style name and what you expected to hear.

## Disclaimer

StyleLab is an independent project and is not affiliated with or endorsed by Yamaha Corporation. *Yamaha* and *Genos* are trademarks of Yamaha Corporation. Use at your own risk and keep backups of your styles.

---

### PL — krótko

StyleLab to zestaw programów do łączenia i przerabiania styli Yamaha Genos: przeciąganie fragmentów między stylami z zachowaniem brzmienia, miksu, efektów i CASM, edytor nut z nagrywaniem MIDI oraz odsłuch na żywo. To repozytorium zawiera tylko wydania, dokumentację i zgłoszenia błędów; program jest darmowy, ale zamknięty (zob. [LICENSE](LICENSE)).


Planowane: **udostępnianie online** styli i zestawów padów między użytkownikami (zob. [Roadmap](#roadmap)).

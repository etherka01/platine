<div align="center">

<img src="docs/images/icon.png" width="128" alt="">

# Platine

**Burn CDs, fill old iPods, copy MP3s and record cassettes, straight from your playlists.**

[Download](#download) · [Quick start](#quick-start) · [What you need](#what-you-need) · [Help](#help)

**English** · [Français](README.fr.md)

![Windows 10 and 11](https://img.shields.io/badge/Windows-10%20%7C%2011-1d1d1f)
![macOS 13 or later](https://img.shields.io/badge/macOS-13%2B-1d1d1f)
![Free for personal use](https://img.shields.io/badge/free-for%20personal%20use-1d1d1f)

<img src="docs/images/home-en.png" width="860" alt="Platine's home screen: drop your music on a large CD">

</div>

Platine takes a playlist, or a folder of your own music, and puts it on the device you want to listen to it on. No playlist at hand? Build one inside: search for a song or an album, and tick. Platine finds each track in the best sound available, keeps an eye on the space left and guides you through the rest. No account, no ads, no tracking.

## What it does

| | |
| --- | --- |
| **CD** | Real audio CDs that play in any CD player. Tracks are spread over as many discs as needed, with a printable cover, back and spines. Optionally, tracks play without gaps, their names show up on your car stereo, and the disc is read back to check it's good. |
| **iPod** | Writes songs, artwork and the playlist to click-wheel iPods, without going through iTunes. What was already on the iPod stays there. It also works the other way: get the music and playlists off an old iPod, neatly filed on your computer. |
| **MP3** | Tagged 320 kbps files with artwork, in a folder, on a USB drive, a memory card or an external disk. |
| **Cassette** | Splits the playlist over two sides, helps you set the level, counts you in, and prints the J-card. |
| **Records and tapes** | Digitizes them: pick the album, record each side, and Platine splits and names the tracks. You get FLAC files, ready for a CD or an iPod. |

And along the way:

- Plays the whole CD or tape before you make it, exactly as it will sound.
- Shows how good every track sounds, dynamics included, and looks for a clearer version when one is muffled.
- Uses the tracks you already own first, if you show it your music folder.
- Same volume for every track, silences trimmed: optional, playlist by playlist, and off until you want them.
- Burns your own files from the originals, FLAC included, and never changes them.
- Offers ten typefaces for your cover titles. Or design covers yourself: export the template, drag your images onto it in Canva or Figma, and Platine shows your design on the case before printing it.
- Sorts tracks by energy: build-up, wave or wind-down.
- Keeps every burned CD on a shelf: burn it again, or redo its cover whenever you like. It also tells you whether it's a CD-R or a reusable CD-RW.
- In English and French, light and dark.

<table>
  <tr>
    <td><img src="docs/images/playlist-en.png" alt="A playlist and its CD"></td>
    <td><img src="docs/images/search-en.png" alt="Searching for songs and albums, and adding them to the CD"></td>
  </tr>
  <tr>
    <td><img src="docs/images/burn-en.png" alt="A CD being burned"></td>
    <td><img src="docs/images/cover-en.png" alt="Designing the cover"></td>
  </tr>
  <tr>
    <td><img src="docs/images/type-en.png" alt="A typeface for the title"></td>
    <td><img src="docs/images/design-en.png" alt="A cover designed in another app, on its case"></td>
  </tr>
  <tr>
    <td><img src="docs/images/ipod-en.png" alt="Filling an iPod"></td>
    <td><img src="docs/images/cassette-en.png" alt="Recording a cassette"></td>
  </tr>
  <tr>
    <td><img src="docs/images/jcard-en.png" alt="The cassette J-card, unfolded"></td>
    <td><img src="docs/images/digitize-en.png" alt="Digitizing one side of a record"></td>
  </tr>
</table>

## Download

| System | File | Requirements |
| --- | --- | --- |
| **Windows** | [`Platine-Setup-Windows.exe`](https://github.com/etherka01/platine/releases/latest/download/Platine-Setup-Windows.exe) | Windows 10 or 11, 64-bit, about 600 MB free |
| **macOS** | [`Platine-Setup-Mac.dmg`](https://github.com/etherka01/platine/releases/latest/download/Platine-Setup-Mac.dmg) | macOS 13 or later, Apple silicon (M1 or newer), about 400 MB free |

**This page is the only official place to download Platine.** If you find it elsewhere, or if someone sends you the file, don't open it. [How Platine keeps you safe](SECURITY.md)

### On Windows

1. Download [`Platine-Setup-Windows.exe`](https://github.com/etherka01/platine/releases/latest/download/Platine-Setup-Windows.exe).
2. Run it, pick your language and click **Install**. No administrator rights needed, and nothing else to install.
3. Platine is on your desktop and in the Start menu.

> [!NOTE]
> The installer isn't signed yet, so Windows may show “Windows protected your PC”. Click **More info**, then **Run anyway**. If you'd like to check the file first, [here's how](SECURITY.md#check-your-download).

When a new version is out, an **Update** button appears in Platine: it downloads, installs and reopens by itself. To uninstall, use **Settings › Apps**. Your playlists and MP3s are kept in both cases.

### On a Mac

1. Download [`Platine-Setup-Mac.dmg`](https://github.com/etherka01/platine/releases/latest/download/Platine-Setup-Mac.dmg).
2. Open it and drag **Platine** onto **Applications**.
3. Open Platine. macOS stops it the first time: allow it as shown below.

> [!IMPORTANT]
> **macOS shows a warning the first time. That's expected.** It says Apple could not verify that Platine is free of malware. It doesn't mean anything was found: you get this message with every app whose developer doesn't pay for an Apple certificate. To allow Platine:
>
> 1. In the warning, click **Done**, not *Move to Trash*.
> 2. Open **System Settings › Privacy & Security** and scroll down to **Security**.
> 3. Next to the message about Platine, click **Open Anyway**. The button only stays for about an hour: if you don't see it, open Platine again and come back.
> 4. Confirm with **Open Anyway**, and enter your Mac password if asked.
>
> You only have to do it once. Apple explains it [on this page](https://support.apple.com/en-us/102445).

macOS may also ask for access to a folder or a USB drive the first time you use one. The microphone is only used to digitize a record or a tape: Platine never listens outside that screen.

When a new version is out, an **Update** button appears in Platine. If macOS refuses the replacement, drag the newer version over the old one. To uninstall, move Platine to the Trash. Your playlists and MP3s are kept in both cases.

## Quick start

1. **Pick a device** at the top of the home screen: CD, iPod, MP3 or Cassette.
2. **Bring your music**, whichever way you like:
   - **Build your playlist**: click **Create**, search for a song, an album or an artist, and tick. Edits and unreleased tracks that catalogs don't know come from YouTube and SoundCloud.
   - **Take it from your music service**: click **Import** and pick Spotify, Deezer, Apple Music, YouTube Music or another. Platine takes you to the right place, then opens your playlist as soon as the file lands in your downloads.
   - **Start from your own files**: drop your folder onto the window. MP3, FLAC, WAV, AIFF, ALAC, WMA, OGG and more. A folder goes straight onto the CD, under its own name.
3. **Tick the tracks you want**, click **Select all**, or let Platine fill the disc. Tracks marked *To check* are the ones it isn't sure about: listen and pick the right version.
4. **Click the main button**, bottom right, and follow along. **Settings**, just below it, holds the options for the sound and the disc.

## What you need

| To make… | You need |
| --- | --- |
| A CD | A USB **CD/DVD burner** (a plain reader can't burn) and blank 80-minute **CD-R** discs. A CD-RW works too and can be reused, but many players can't read it. DVDs won't do. |
| An iPod | Its USB cable. On Windows, keep iTunes and Apple Devices closed. See the models below. |
| MP3s | Nothing. Optionally a USB drive or a memory card. |
| A cassette | A tape deck with a **REC** button, a **3.5 mm to 2 RCA** cable, and a blank C60 or C90 tape. |
| A digitized record or tape | A USB turntable, or a small USB box that takes its two plugs, red and white, with a PHONO input if your turntable has no preamp. Platine shows you how to connect it. And about 5 GB free while recording. |
| A cover | A printer set to **100%**, without fitting to the page. |

<details>
<summary><b>Which iPods are supported?</b></summary>

| Supported | Not supported |
| --- | --- |
| Click-wheel iPods from the 2nd generation to the classic | iPod nano 5th, 6th and 7th generation |
| iPod mini and iPod photo | iPod shuffle |
| iPod nano, 1st to 4th generation | iPod touch and iPhone |

On Windows the iPod must be formatted for Windows (FAT32), and there's no setting to change. A Mac reads both formats, but the iPod has to show up as a disk: select it in the Finder and turn on **Manually manage music, movies, and TV shows**.

Before its first change, Platine saves the iPod's library, and can put everything back as it was.

iPods that run [Rockbox](https://www.rockbox.org) work too: Platine copies the songs into ordinary folders, and adds the playlist to Rockbox's **Playlists** menu.

</details>

## Where things are

| | Windows | Mac |
| --- | --- | --- |
| MP3s, covers and J-cards | `Music\Platine`, or the folder you choose | `Music/Platine`, or the folder you choose |
| Digitized records and tapes | `Music\Digitized` | `Music/Digitized` |
| Music from an iPod | `Music`, in a folder with its name | `Music`, in a folder with its name |
| Playlists and settings | `%APPDATA%\Platine` | `~/Library/Application Support/Platine` |
| The application | `%LOCALAPPDATA%\Programs\Platine` | `Applications` |

## Help

<details>
<summary><b>Windows blocks the installer</b></summary>

Click **More info**, then **Run anyway**. It happens with every new application that isn't signed with a paid certificate.
</details>

<details>
<summary><b>macOS refuses to open Platine</b></summary>

It isn't the firewall, and nothing is wrong with your download. Try to open Platine, click **Done**, then go to **System Settings › Privacy & Security**, scroll down to **Security** and click **Open Anyway**. The button disappears after about an hour: open Platine again to bring it back. All the steps are [here](#on-a-mac).
</details>

<details>
<summary><b>My burner isn't detected</b></summary>

Plug it directly into the computer rather than into a hub, and check that the model really says “writer” or “burner”. Close any other burning software.
</details>

<details>
<summary><b>My iPod isn't recognized</b></summary>

You don't need iTunes, and it's best to close it. In Platine, click **Plug in your iPod**: if your computer sees the iPod but can't open it, Platine tells you why. The usual reasons:

- **The cable only charges.** Try another one, plugged straight into the computer.
- **iTunes or Apple Devices is open.** They take over the iPod, then eject it. Close them, unplug the iPod, and plug it back in.
- **The iPod was set up on a Mac.** Windows can't read its disk. Use it with a Mac, or restore it in iTunes, which erases it. If Windows offers to format it, say no.
- **Your Mac hasn't given Platine access.** Say yes when macOS asks about files on a removable volume. If you said no, change it in **System Settings › Privacy & Security › Files & Folders**.
- **It runs Rockbox, and iTunes is installed.** On the iPod, open **Settings › General Settings › System**, set **USB HID** to **No** (in recent versions, open **USB** first), then plug it back in.
</details>

<details>
<summary><b>A track is the wrong version, or can't be found</b></summary>

Click its status in the list. You can compare versions, search with other words, paste a link, or use a file from your computer. Dropping an audio file onto a track also replaces it.
</details>

<details>
<summary><b>Downloads stop with “YouTube is asking for a break”</b></summary>

YouTube limits how much can be fetched in a short time. Platine waits and resumes by itself.
</details>

<details>
<summary><b>How do I change the language?</b></summary>

Click the playlist's name, then **Français** or **English**. On the very first screen, the button is at the top left.
</details>

Still stuck? [Open an issue](https://github.com/etherka01/platine/issues/new/choose) with your version of Platine, your system and what you see on screen.

## Project status

The software side is covered by automated tests, and **burning has been confirmed with a real USB burner** on Windows, as has filling a real iPod classic running Rockbox. Some features still need to be tried on real hardware: tracks without gaps, their names on the CD and the disc check, digitizing, getting music off an old iPod, burning on a Mac, USB drives, tape decks and printed covers. iPods running Apple's own software have been checked, model by model, against genuine library files, but not on a real device yet. If you try one, tell us how it went: nothing helps more.

## Legal

Platine is a personal tool. **Only use it with music you have the right to copy**: your own recordings, music you bought, or freely licensed music. Copyright law differs between countries, and downloading from a website may go against its terms of use, YouTube's included. How you use Platine is your responsibility. Platine doesn't remove any copy protection.

It is not affiliated with Apple, Spotify, YouTube or Google.

## License

**Free for personal use, all rights reserved.** You can download Platine and use it at home for free. You can't copy or reuse its code or design, modify it, redistribute it, or publish your own version without written permission. Its source code isn't published. The full text is in [LICENSE](LICENSE).

Platine relies on [FFmpeg](https://ffmpeg.org), [yt-dlp](https://github.com/yt-dlp/yt-dlp), [Electron](https://www.electronjs.org), [Inter](https://rsms.me/inter/) and the iPod research of the [libgpod](https://sourceforge.net/projects/gtkpod/) community, each under its own license: see [THIRD_PARTY.md](THIRD_PARTY.md).

# Third-party software

Platine itself is covered by [its own license](LICENSE). It relies on the work below, each under its own license.

| Component | Used for | License | Source |
| --- | --- | --- | --- |
| [Electron](https://www.electronjs.org) | The application window | MIT, plus Chromium's licenses | [electron/electron](https://github.com/electron/electron) |
| [FFmpeg](https://ffmpeg.org) | Converting, trimming and measuring audio | LGPL 2.1 or later | Windows: the `lgpl-shared` build from [BtbN/FFmpeg-Builds](https://github.com/BtbN/FFmpeg-Builds). Mac: built from [ffmpeg-9.1.tar.xz](https://ffmpeg.org/releases/ffmpeg-9.1.tar.xz), unmodified |
| [LAME](https://lame.sourceforge.io) | Writing MP3s, inside FFmpeg | LGPL 2.0 or later | Mac: [lame-3.100.tar.gz](https://downloads.sourceforge.net/project/lame/lame/3.100/lame-3.100.tar.gz), unmodified |
| [SoX Resampler](https://sourceforge.net/projects/soxr/) | Changing the sample rate, inside FFmpeg | LGPL 2.1 or later | Mac: [soxr-0.1.3-Source.tar.xz](https://downloads.sourceforge.net/project/soxr/soxr-0.1.3-Source.tar.xz), unmodified |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) | Fetching audio | Unlicense; its standalone program bundles GPLv3+ components | [yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp) |
| [PDF.js](https://mozilla.github.io/pdf.js/) | Reading the cover you designed in another app | Apache License 2.0; its image decoders are OpenJPEG and PDFium's JBIG2, under BSD licenses | [mozilla/pdf.js](https://github.com/mozilla/pdf.js) |
| [Inter](https://rsms.me/inter/) | The typeface | SIL Open Font License 1.1 | [rsms/inter](https://github.com/rsms/inter) |
| Jost, Archivo, Anton, Michroma, Gloock, EB Garamond, Caprasimo, Courier Prime, Pirata One | The title on a cover | SIL Open Font License 1.1 | [Fontsource](https://fontsource.org), unmodified |

FFmpeg and yt-dlp are separate programs that Platine runs. Their source code is available at the links above. On Mac, FFmpeg's libraries are separate files inside the application (`Contents/Resources/engine/ffmpeg`), next to the licenses of FFmpeg, LAME and SoX Resampler, and can be replaced.

## iPod library signature

The iPod classic and the 3rd and 4th generation nano only accept a signed library. Platine implements that signature after the work of wtbw, as described in libgpod's `itdb_hash58.c`:

> Copyright (c) 2007, Christophe Fergeau. All rights reserved.
>
> Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:
>
> - Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.
> - Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution.
> - The name of the author may not be used to endorse or promote products derived from this software without specific prior written permission.
>
> THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT OWNER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

## Names and images

The playlist in the screenshots is made up. Track titles and album covers belong to their respective owners and are shown for illustration only.

CD, iPod, iTunes, Spotify and YouTube are trademarks of their owners. Platine is not affiliated with any of them.

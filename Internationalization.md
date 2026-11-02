One of the most critical aspects of portability is translation. OpenMATB users should be able to use the software in their native language or, if necessary, easily create the translated version.

### Table of contents
- [Translate visuals](#how-to-translate-visuals-)
- [Translate audio files](#how-to-translate-the-audio-files-)

## How to translate visuals ?
Set `language` in `config.ini` (e.g. `language=fr_FR`). Translations are gettext catalogs: `locales/<code>/LC_MESSAGES/openmatb.po`, compiled to `openmatb.mo`. The template is `locales/openmatb.pot` (see [locales/README.md](https://github.com/juliencegarra/OpenMATB/blob/master/locales/README.md); e.g. with [Poedit](https://poedit.net/)).

To add a language, create `locales/xx_XX/LC_MESSAGES/` with `openmatb.po` and `openmatb.mo`, and set `language=xx_XX`. Available on master: `en_EN`, `fr_FR`. In the web version, the language can also be chosen in the page address: `?lang=fr_FR`.

## How to translate the audio files ?

### How to call for a specific audio file ?
The audio files are located in the `includes/sounds/<idiom>/<gender>/` folder, according to their idiom and their gender (male, female). By defaults, the voice idiom is `english` and its gender is `male`. If one wishes to select another voice, one should state it explicitly in the scenario. For instance, if a french female voice is required, one should add the following two lines in the scenario : 

```
0:00:00;communications;voicegender;female
0:00:00;communications;voiceidiom;french
```
Note that the arguments (`female`, `french`) should be exactly the same as the names of the folders that contain the required files.

### Build a new voice
In OpenMATB, every communication audio file is built on the fly, using a combination of elementary audio files (letters, digits, instructions...), with the following general syntax : "[CALLSIGN], [CALLSIGN],  turn your [RADIO] radio to frequency [FREQUENCY]". For instance : "A-B-D-1, A-B-D-1, turn your COM-1 radio to frequency 1-2-0 point 3"

Hence, the only thing to do when an original voice is required is to record the following audio samples and put them in the corresponding folder : 
* Letters : A, B, C, ..., X, Y, Z (a.wav, b.wav, c.wav, ..., x.wav, y.wav, z.wav)
* Digits : 0, 1, 2, ..., 7, 8, 9 (0.wav, 1.wav, 2.wav, ..., 7.wav, 8.wav, 9.wav)
* Radio names : COM 1, COM 2, NAV 1, NAV 2 (com_1.wav, com_2.wav, nav_1.wav, nav_2.wav)
* The expressions : "turn your", "radio to frequency" and "point" (radio.wav, frequency.wav, point.wav)
* A short silence (empty.wav)

Obviously, depending on the language, you may have to adapt the linking expressions (e.g., "turn your"). Moreover, it could be that in your mother tongue, the basic syntax of such a phrase is really different. In that case, do not hesitate to contact us, so we can implement the relevant syntax in our audio file generator.

### The recording
For the record, we recommend to use a free audio recording software like [Audacity](https://www.audacityteam.org/), and to record the entire list at one time. Do not hesitate to leave some silence between two sounds, so we can easily distinguish sounds and split your recording into multiple small files.

![OpenMATB : record new audio files with Audacity](https://user-images.githubusercontent.com/10955668/49248292-ab4b5200-f419-11e8-8cdc-ba8bd0932f23.png)

For the ease of further processing (see below), please note the recording sequence or follow the default sequence if possible, so we can process the record correctly, even if we do not understand the language.

The default recording sequence is the following (adapt it to your idiom !) : 
(each comma is a silence)

"Turn your, radio to frequency, com 1, com 2, nav 1, nav 2, point, 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, a, b, c, d, e, f, g, h, i, j, k, l, m, n, o, p, q, r, s, t, u, v, w, x, y, z"

Be careful to keep the intonation equal throughout the recording and not to pronounce the end of the list as the end of a sentence. Indeed, each recorded piece can be used at any point of the generated sentence.


### Audio files properties
Each audio file should be a **mono**, **16-bit wav** file, sampled at **44100 Hz**.

### Automatic splitting
You can split your record yourself or, alternatively, send it to us and we'll split it for you.

We split our records with [SoX](https://linux.die.net/man/1/sox), which can analyze an audio record, locate silences and use them to split the record into multiple audio files (our former script, in Python 2, also filtered the record with `highpass 200` and `lowpass 1500`, and added a light brown noise to every piece of audio, for sounds consistency):

```bash
sox record.wav part.wav silence 1 0.01 0.2% 1 0.1 0.2% : newfile : restart
```

Then rename the resulting files (`part001.wav`, `part002.wav`...) following the recording sequence (radio.wav, frequency.wav, com_1.wav...).

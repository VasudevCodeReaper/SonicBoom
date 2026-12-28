# SonicBoom

Sends text through the air as sound. One laptop plays tones, another one listens and writes down the message. No cable, no Wi-Fi, just a speaker, a microphone and Python.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/VasudevCodeReaper/SonicBoom/main/docs/img/boom.png">
  <img src="docs/img/boom.webp" width="100%" alt="What the receiver hears: three copies of a word as dashes in the noise. They read ROOM, FOOM and BOGM. The majority of each bit gives BOOM.">
</picture>

<sub>A real run of the receiver in a simulated room, where the noise is 14 times stronger than the tones. In 52 runs like this one it got the word 51 times, and it never printed a wrong one.</sub>

## Try it

Use two devices side by side, or two terminals on one laptop. Python 3.12 or newer.

```bash
pip install -r requirements.txt
python receiver_v1.py
```

While it records, start the sender on the other side:

```bash
python fsk_crc.py
```

```
Preamble found at: 2.475 seconds
CRC check: passed
Received message: HELLO WORLD
```

The text is `message_to_send` in `fsk_crc.py`. Each letter takes 1.2 seconds, and the receiver listens for 35, so raise its `recording_seconds` for more than about 18 letters. Linux also needs `libportaudio2`.

## How it works

1. **Two tones.** 1500 Hz is a 0 and 3000 Hz is a 1. Each one lasts 50 milliseconds.
2. **A wake-up call.** Sixteen alternating tones tell the receiver where the message begins.
3. **A packet.** The length, the text, and a check number (CRC-32).
4. **Three copies.** The receiver compares every tone with both frequencies, then lets the three copies vote on each bit.
5. **No guessing.** If the check number doesn't fit, it prints `No valid packet found.` instead of a wrong text.

## Speed

0.83 bytes a second. A 1 MB photo would take two weeks, so pictures are only shrunk, cut into packets and put back together for now, not played. The next version needs many tones at once (OFDM with QPSK).

## If nothing arrives

- Start the receiver first, and let it use the microphone.
- Move the devices closer, or raise the volume `0.15` in `fsk_crc.py` a little. If it crackles, lower it.
- The settings at the top of both files have to be the same.

## Files

| File | What it does |
| --- | --- |
| `fsk_crc.py` | The sender |
| `receiver_v1.py` | The receiver |
| `fsk_ber_test.py` | Plots how many bits go wrong as the noise grows |
| `image_compress.py`, `image_packet.py` | Shrink a picture, cut it into checked packets, and rebuild it |
| `tone.py`, `fsk.py`, `crc.py`, `record_test.py` | The small steps that led here: one tone, two tones, a check number, a microphone test |

[MIT licence](LICENSE)

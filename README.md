# Hearing test

A single-page listening check taken from the hearing check in Hearing Range Remapper (alpha 0.1.27). Same bands, pink-noise test signals, loudness offsets and Faintly boost sliders as the app.

This is a listening check, not a medical test. It does not diagnose anything and does not replace a hearing test by an audiologist.

## Taking it

- Use headphones.
- If possible, take the test without hearing aids in (and later listen to the processed tracks without them too).
- Play 1 kHz first and set a comfortable volume, then rate each band Clearly / Faintly / Can't hear.
- For Faintly bands, raise the boost until the band sounds close to the other bands, never louder; if in doubt, slightly lower while still very clearly audible.
- The lowest bass bands may not play on all equipment (small speakers and earbuds may play nothing there).

## Modes

- **Both ears** (default): one set of answers; each band plays in both ears.
- **Separate ears**: a Left | Right switch; Play plays the band in the selected ear only (the other channel is silent). Ratings, Faintly boosts and band set are kept per ear. Test Left, then Right. Headphones are required.
- Switching Both ears to Separate ears copies the current answers to both ears; switching back uses the Left ear's answers.

Answers, the mode and the selected ear are kept in the browser (localStorage) until changed.

## The result

The page shows a JSON text below the test with a Copy button. Send that text to whoever asked you to take the test.

To use it: save the text as a `.json` file and open it with **Load** in Hearing Range Remapper. It carries the band set, the ratings and the Faintly boosts in the app's profile format:

```
{"app":"hearing-range-remapper","version":1,"name":"hearing-test","saved":"<ISO time>","settings":{"bandSet":14,"ratings":{...},"faintBoost":{...}}}
```

In Separate ears mode each ear carries its own band set, ratings and Faintly boosts:

```
{"app":"hearing-range-remapper","version":1,"name":"hearing-test","saved":"<ISO time>","settings":{"earMode":"separate","ears":{"left":{"bandSet":14,"ratings":{...},"faintBoost":{...}},"right":{"bandSet":14,"ratings":{...},"faintBoost":{...}}}}}
```

## Third-party code

None. All code is from Hearing Range Remapper's own hearing check and output limiter.

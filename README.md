# SpeakX 1.0: languages and films

The app fetches these by itself, the first time you pick a language or open a film.

- `packs/` one file per language: text, native-accent audio and the sound templates the checker listens against
- `films/` one short tutor film per chapter, subtitles burned in
- `index.json` the list the app reads, with sizes and checksums

`main` still serves SpeakX 0.4. Nothing here changes it.

Voices: Supertonic 3 (OpenRAIL-M), Kokoro (Apache 2.0), AI4Bharat Indic-TTS, IIT Madras (CC BY 4.0), Piper Urdu and Swahili, Coqui's OpenBible Hausa (CC BY-SA 4.0).

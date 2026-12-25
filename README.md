# install

Saved work from a Viral Shorts Machine session.

- `MaquinaShorts/perfil.json`: setup (horror and legends, English, ElevenLabs voice "Jack", cinematic stickman style)
- `MaquinaShorts/pesquisas/`: YouTube search results
- `MaquinaShorts/videos/2026-12-25-never-answer-the-wendigo/`: script, narration, word timings, scene plan (`motor/filme.json`), post caption and `final.mp4`

The tool itself is not included. Install it from your own copy of the zip.

To rebuild on a fresh install:

- Copy `MaquinaShorts/` to your home folder.
- The profile uses `elevenlabs` as the voice provider, which the stock tool rejects. Allow that value in `comum/perfil.py`.
- If word timing fails with `metadata_errors`, run `pip install "av>=14,<18"`.

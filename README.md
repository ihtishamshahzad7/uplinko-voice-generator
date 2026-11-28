# 🎙️ Uplinko Voice Studio

A Google Colab UI for long-form voiceovers with [Chatterbox TTS](https://github.com/resemble-ai/chatterbox) (MIT). Upload a voice reference and a script, then download an enhanced MP3.

**Uplinko Tech** · YouTube [@uplinkotech](https://youtube.com/@uplinkotech) · ✉ ehtishamshahzad675@gmail.com

## How to use
1. Open `uplinko_voice_studio.ipynb` in Colab.
2. Go to **Runtime → Change runtime type → T4 GPU → Save**.
3. Run the cell. If you get a torchvision error, use **Runtime → Restart session** and run it again.
4. Upload your voice reference (WAV/MP3, 10–30 s, clean) and your script (.txt).
5. Click **Generate**. The MP3 downloads when it finishes.

## Recommended settings
Expressiveness 0.50 · CFG 0.50 · Speed 1.00

## Notes
- Clone only voices you have permission to use.
- Voice reference files are excluded from the repo through `.gitignore`.

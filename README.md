# Lens

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

![Lens](docs/screenshot.png)

Point your camera at something and get a short, grounded explanation — optionally
read aloud. One static page, no build step, no server.

Built for the Pollinations community quest **#20023**.

## What it does

1. **Look.** Start the camera (`getUserMedia`, rear lens preferred), upload a
   photo, or press *Try a sample*. The frame is downscaled to 1024 px and encoded
   as JPEG in the browser.
2. **Ask.** Three modes share one vision call:
   - *What is this?* — identify the object or scene and one notable detail.
   - *Why does it happen?* — explain the phenomenon or material.
   - *Read the text* — transcribe any visible text and translate it.
3. **Hear it.** *Read aloud* sends the answer to `openai/tts-1`; the MP3 is played
   locally and never stored.

## Paying with your own balance

Sign-in only — there is no key field. The header carries the
[`polli-connect`](https://github.com/pollinations/pollinations/blob/main/BRING_YOUR_OWN_POLLEN.md)
element: visitors authorise with their Pollinations account and the page spends
from **their** balance, not the author's. Nothing is kept in `localStorage`.

The element works without an App Key. Adding one (`app-key="pk_…"` plus this
page's URL as a redirect URI) shows the app name on the consent screen and lets
the author earn from usage.

## Models

| Job | Default | Note |
|---|---|---|
| Vision + explanation | `openai/gpt-5.4-nano` | image input, cheapest reliable option |
| Alternatives | `moonshotai/kimi-k3.1-pro`, `openai/gpt-6.1-terra` | more detail, higher cost |
| Speech | `openai/tts-1` | six voices |

All are `paid_only: false`. A typical explanation costs a fraction of a cent; the
balance meter on [enter.pollinations.ai](https://enter.pollinations.ai/pollen)
shows the exact spend.

## Run it locally

```bash
git clone https://github.com/<you>/camera-lens
cd camera-lens
python -m http.server 8000     # a camera needs a secure context: localhost counts
# open http://localhost:8000
```

Opening `index.html` from disk works for the upload and sample paths, but
`getUserMedia` and `fetch` of the sample need `http://` or `https://`.

## Deploy (GitHub Pages, free)

1. Push the repository.
2. Settings → Pages → *Deploy from a branch* → `main` / `root`.
3. Live at `https://<you>.github.io/camera-lens/`. HTTPS, so the camera works on
   phones too.

## Design notes

- **Consent first.** The camera starts only on a click; the page never opens a
  stream on load. Denied permission degrades to upload and sample instead of a
  dead end.
- **Small frames.** 1024 px and JPEG q0.82 keep the vision call cheap and fast;
  the model does not need more for a two-sentence answer.
- **Answers, not essays.** The prompts cap length and forbid lists: the value is
  a quick grounding, and long text is unusable while holding a phone.
- **Read aloud is local playback.** The MP3 is a blob URL; revoking it on the next
  answer keeps memory flat.

## Privacy

Frames go to Pollinations vision models and are not stored by this app; there is
no backend. Do not point the camera at documents, screens with personal data, or
faces without consent.

## License

MIT — see [LICENSE](LICENSE).

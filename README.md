# Prompt an Arcade

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

Describe a game in one line. Get a small, playable one with its own look and rules.

**Live app:** https://knu-acc3.github.io/prompt-an-arcade/

![Prompt an Arcade screenshot](docs/screenshot.png)

## What it does

1. Type a pitch, or tap one of the examples.
2. One text request asks a Pollinations model to design a tiny arcade game:
   title, tagline, scene, palette, player, collectible, hazard and how to play.
3. The JSON is validated and clamped in the browser, then handed to a local
   canvas engine. The result is playable immediately: collect the goal items,
   dodge the hazards, beat the one-minute clock.
4. Move with arrow keys or WASD, or drag on the game on touch screens.
5. Play again, or write a new pitch. The last pitch is remembered locally.

The engine itself is fixed and local, so a generated game is always playable
even if the model returns something odd. If the request fails, the page falls
back to a ready-made game instead of leaving a blank screen.

## How it uses Pollinations

| Step | Model | Endpoint |
|---|---|---|
| Design one game | `openai/gpt-5.4-nano`, falling back to `deepseek/deepseek-v4.1-flash` | `POST /v1/chat/completions` |

Both models are **not paid-only**, so Quest balance can run the app. One game
uses one text request, paid from the visitor's own balance. Sign-in uses the
[`<polli-connect>` drop-in](https://github.com/pollinations/pollinations/blob/main/BRING_YOUR_OWN_POLLEN.md#-drop-in-button-no-build-step)
with `budget="1"` and `expiry="1"`. Its `app-key` is the public
[OAuth Client ID Metadata Document](oauth-client.json) served from this site, so
the consent screen shows the app name and the key stays scoped to this page.
No pasted keys.

The model is asked for a strict JSON object. The page sanitises every field:
colours must be hex, values are clamped to playable ranges, emoji are reduced
to one grapheme, and unknown scenes fall back to stars. The drawing, physics
and collision code never come from the model.

## Privacy

The pitch is sent to Pollinations for the design request. The page keeps the
last pitch and nothing else in `localStorage`; there is no server, analytics or
storage of generated games. The access key is kept in `sessionStorage` by
Pollinations Connect and disappears when the tab closes.

## Run locally

Any static server works:

```sh
python3 -m http.server 8902
# open http://127.0.0.1:8902/
```

No build step and no dependencies: one HTML file.

## License

MIT

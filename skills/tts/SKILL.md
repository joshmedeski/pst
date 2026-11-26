---
name: tts
description: Summarize conversation feedback and speak it aloud using the local tts binary (Kokoro or another stock-voice model via mlx-audio, or macOS's built-in say), and control always-on / verbose voice modes. Use when the user runs "/pst:tts", says "read this back to me", "summarize and speak", "text to speech", wants an audio summary, or wants the assistant to keep speaking throughout the session. Trigger on any request to hear something spoken aloud, including when the user names a stock model or voice ("using say's robot voice", "with kokoro's British guy"). Only if the user describes how the voice should sound without naming a stock model (e.g. "calm and somber", "like an old pirate"), use the tts-design skill instead.
---

# TTS - Text to Speech

Speak text aloud with the local `tts` binary, and manage two voice-mode dials:
**cadence** (on-demand vs. always) and **style** (terse vs. verbose narration).

## Argument parsing

Recognize these tokens in the arguments, in any order:

- `off` — turn always-mode off: run `pst-voice clear`, confirm, and stop.
- `always` — turn on always-mode. `always verbose` also turns on narration.
- `verbose` **without** `always` — narrate the CURRENT turn only (one-shot);
  write no state.
- `conversation` — summarize the entire conversation instead of just the
  latest response.
- No argument → summarize only your latest response (the last assistant
  message before this invocation). Do not recap earlier turns.
- Any other argument → treat it as literal text to speak.

`pst-voice` is on the plugin's PATH. Set/clear state with:

```bash
pst-voice set always            # always, terse
pst-voice set always verbose    # always + narration
pst-voice clear                 # off
```

After `set`/`clear`, briefly confirm to the user which mode is active, then
behave accordingly for the rest of this turn.

## Speaking (all modes)

Run the summary or narration through `tts` in the background:

```bash
tts "Your spoken message here"
```

Do not pass `--model` or `--voice` unless the user asks for a specific one:
`tts` resolves both from `$PST_TTS_MODEL` / `$PST_TTS_VOICE` and the defaults
saved with `tts --set-default-model` / `tts --set-default`.

## Picking a model or voice from the request

When the user names a model or describes a voice ("using the say command's
robot voice, tell me everything's going to be all right"):

1. Map the model words to a model name from `tts --models` ("say command",
   "macOS voice", "the built-in one" → `say`; "kitten" → `kitten-nano`).
   If only a voice is described and the model in use has no good match, pick
   the model that does.
2. Run `tts --model <model> --voices` and pick the closest voice, using the
   hints below. Exact names the user gives win.
3. Pass `--model` and `--voice` for this call only. Never run
   `--set-default` / `--set-default-model` unless the user says to make it the
   default.
4. Speak only the message itself, not the instructions about the voice.

Voice hints where the name doesn't say how it sounds:

- **say**, character voices: `Zarvox` and `Trinoids` robot, `Fred` classic
  80s computer, `Whisper` whisper, `Albert` croaky old man, `Bad News` and
  `Good News` sung (gloomy / cheerful), `Bells`, `Cellos`, `Organ`,
  `Superstar` sung, `Jester` silly, `Bubbles` underwater, `Wobble` wobbly,
  `Bahh` bleating, `Boing` bouncy, `Junior` child, `Ralph` deep man.
  Natural voices: `Samantha` (US woman), `Daniel` (UK man), `Karen` (Australian
  woman), `Moira` (Irish woman), `Rishi` (Indian man), `Tessa` (South African
  woman). `Grandma`, `Grandpa`, `Eddy`, `Flo`, `Reed`, `Rocko`, `Sandy`,
  `Shelley` come in many languages; pass the full name, e.g.
  `"Grandpa (English (UK))"`, to choose the accent.
- **kokoro**: prefix is accent + gender (`af_` American woman, `am_` American
  man, `bf_`/`bm_` British, `ef_`/`em_` Spanish).
- **vibevoice**: prefix is language, suffix is `_man` / `_woman`.
- **voxtral**: names read as tone + gender (`cheerful_female`, `neutral_male`).

ALWAYS run `tts` via the Bash tool with `run_in_background: true` and **no**
trailing `&`. A trailing `&` is redundant, trips a command-safety prompt, and
fires the completion notification before the audio finishes playing.

## Cadence and style behavior

- **On-demand (default):** speak once when invoked, then stop.
- **always (terse):** at the end of each turn, speak a concise 1-3 sentence
  spoken summary of what happened.
- **always verbose / one-shot verbose (medium narration):** speak a one-line
  opener of the plan at the start, a short note at each significant decision or
  when you change approach, and a one-sentence wrap-up at the end.

While always-mode is on, a plugin hook injects a `[pst voice]` reminder into
your context at the start of each turn. Treat that reminder as the signal to
speak this turn per the active style. (You do not need to re-read state
yourself — the hook does it.)

## Guidelines

- Keep spoken text conversational and natural — it will be spoken aloud.
- Focus on actionable takeaways: what was decided, what changed, what to do next.
- Avoid technical syntax, file paths, code snippets, or markdown in spoken text.
- If the user provides literal text (e.g. `/pst:tts "custom message"`), speak
  that directly instead of summarizing.
- Escape any quotes or special shell characters before passing to the command.
- Say "id" as "eye-dee" (e.g. "click up id" → "click up eye-dee").
- Say "Nutiliti" as "newtility" (a play on "new utility", new-TIL-ih-tee).
- The `tts` binary streams audio live as it generates — nothing is saved to
  disk, so there is no file management.

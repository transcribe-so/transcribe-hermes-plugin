# transcribe.so for Hermes Agent

Find who said what and exactly when in a YouTube video, podcast or recording.

This package connects [Hermes Agent](https://github.com/NousResearch/hermes-agent) to the hosted
[transcribe.so](https://transcribe.so) MCP server. Ask Hermes for a transcript with speaker labels and
timestamps, chapters, highlights, quotes with who said it and when, subtitles (SRT or VTT), translations or
short clips, and ask questions about a recording or your whole library with answers cited to the moment they
were said.

## Install

```bash
hermes plugins install transcribe-so
```

The first time a tool runs, Hermes opens a browser so you can sign in to your transcribe.so account (OAuth with
PKCE and dynamic client registration). No API key or secret goes into your Hermes configuration. A free account
works, and new accounts get free credit to try it.

## What it does

- Transcribe a public video, podcast or audio link, or a file uploaded through the transcribe.so web app.
- Read results: transcript with speakers and timestamps, chapters and sections, word timings, subtitles.
- Find quotes and moments: search a transcript or your library and get the speaker and exact time.
- Ask questions about one recording or many, with answers cited to timestamps.
- Translate transcripts and subtitles, and render short captioned clips.
- Free price quotes before any paid call, and an optional `max_charge_usd` ceiling that refuses a call before
  any charge.

Full tool reference: https://transcribe.so/developers/docs

## Disclosure

- Hosted-only connector. This package is configuration only (`plugin.json` and `mcp.json`): no local code, no
  local process, no shell commands, no reads outside its own files, no credentials stored in the package.
- Every tool call goes to https://transcribe.so/mcp. Media links you pass are fetched by transcribe.so's
  servers. Transcription and AI steps run on servers transcribe.so operates and on third-party providers acting
  on its behalf, as the privacy policy describes.
- Paid tools (`transcribe`, `requestTranslation`, `renderClip`) draw on the connected account's plan hours or
  balance. The package marks the server `untrusted`, so Hermes asks before write-capable tools run.
- The tool set is served by the remote server at runtime and is not covered by the pinned commit.
- Privacy policy: https://transcribe.so/privacy-policy
- Support: support@transcribe.so

## License

MIT

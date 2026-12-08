# scenes.json schema

This is the contract between scripting and editing. Remotion compositions will read it directly, so keep it valid JSON with no comments in the real file.

```json
{
  "slug": "sky-bri-streamers",
  "format": "short",                // "short" (1080x1920) | "long" (1920x1080)
  "title": "Why Every Streamer Invites Sky Bri",
  "voice": { "engine": "kokoro", "voice": "af_heart", "speed": 1.05 },
  "framing": "4:5",                     // Shorts default: landscape footage in a 4:5 window on black (alt: "fill" | "1:1")
  "music": { "mood": "sensual" },        // sensual | calm | tension | upbeat → file picked by tools/music.py
  "pron": { "Sky Bri": "Sky Bree" },   // phonetic hints for TTS
  "scenes": [
    {
      "id": "s01",
      "section": "hook",               // hook | context | block-N | mid-cta | rehook | climax | outro | cta | loop
      "vo": "Every big streamer has had Sky Bri on. That's not an accident.",
      "text": "NOT an accident.",        // on-screen text (null if none); captions are auto from vo
      "visual": {
        "type": "clip",                // clip | image | graphic | stat | split | text-card
        "query": "Sky Bri Adin Ross stream clip",   // what to find
        "source": null,                // URL once found (filled in by footage stage)
        "in": null, "out": null,       // trim points in seconds
        "treatment": "zoom-punch",     // ken-burns | zoom-punch | blur-bg-fill | split | shake | none
        "zoom": 1.3, "anchor": "top"   // optional (vertical clips): push burned-in source text/subs out of the caption zone (~y 1300–1440). top → text moves down into the Shorts UI zone; bottom → moves up (e.g. keep a comment card visible above captions)
        "zoomX": 0.85,                  // optional: horizontal zoom origin (0 = keep left edge, 1 = keep right edge, default 0.5): zoom onto the subject when she is off-centre
        "fit": "width",                 // optional (Shorts): show the WHOLE clip at full 1080 width, no side crop/zoom, sitting just above the hook text + captions (user prefers this for landscape footage, 2026-12-08). Pre-crop burned-in title boxes away first.
      },
      "sfx": "bass-hit",               // optional: whoosh | bass-hit | riser | record-scratch | ding | silence
      "poster": { "wiki": "Knives Out" },   // optional: only in a quick filmography run, poster slides in top-right.
                                       // Use the exact English Wikipedia page title (e.g. "Yesterday (2019 film)").
      "est_sec": 3.2
    }
  ]
}
```

Rules:
- **Posters only during a filmography run**: the quick-fire stretch where the VO lists a person's films ("Then came Blade Runner. Knives Out. A Bond movie."). Not on every film mention, not on the hook, and not on story scenes. This is the user's rule.
- A **Short has 10–18 scenes, 1.5–3.5s each.** A **long-form has 60–150 scenes, 3–8s each.** One scene equals one visual.
- `vo` across all scenes, concatenated, is the full script. Don't put VO anywhere else.
- `est_sec` ≈ words ÷ 2.5. Duration after TTS is the source of truth.
- `visual.query` must be specific enough to search (a person + an event + the platform), not "b-roll".
- `graphic` and `stat` scenes put their content in `text`. For example a stat card: `"text": "$2.3M | 11 months"`.
- **Own-audio scenes** (her real voice as the audio): `"vo": ""`, `visual.volume` > 0, and optional `"say"` with the exact quote. `tools/tts.py` captions them with faster-whisper word timings (`say` overrides whisper's spelling). Leave `est_sec` out so the clip length sets the duration.
- **`visual.cover`** `{"in": a, "out": b}`: keeps the audio from `in`–`out` but shows a different shot from the same source (or `cover.source`) under it, e.g. to skip a shot that crosses a red line. `tools/fetch.py fill` downloads both and muxes them. The cover range must be at least as long as the audio range.

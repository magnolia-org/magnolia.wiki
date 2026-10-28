Magnolia supports extensions written in [Rhai](https://rhai.rs). An extension is a single `.rhai` script that adds either a **torrent tracker**, **subtitle source** or **debrid service**. Extensions are installed from a local file or a URL via **Settings -> Extensions -> Manage**, and are stored in `<app data dir>/extensions/`.

The trackers included with Magnolia are themselves preinstalled
extensions, see [`src-tauri/crates/magnolia-core/extensions/`](https://github.com/magnolia-org/magnolia/tree/master/src-tauri/crates/magnolia-core/extensions) as example implementations.

## Manifest

Every extension must define a `manifest()` function returning a map, here's an example:

```rhai
fn manifest() {
    #{
        name: "my cool extension",      // required, this also determines the extension id
        version: "1.0.0",
        author: "you",
        icon: "iVBORw0KGgo...",         // optional 64x64 base64 encoded PNG
        type: "tracker",                // required: "tracker" | "subtitles" | "debrid"

        // for tracker extensions:
        tracker_name: "My Cool Tracker",      // required - shown on tracker buttons & results
        is_anime: false,                // required - auto mode uses anime trackers for anime

        // for subtitle extensions:
        subtitle_source_name: "My Subs", // required - shown as the badge in the subtitle menu
        can_auto_fetch: true,            // required - fetch automatically on playback, or only
                                         // via the "Fetch subtitles" button in the player

        // for debrid extensions:
        debrid_name: "My Debrid"         // required - shown in the streaming client setting

        // optional configurable fields, editable in the extension manager:
        fields: [
            #{
                key: "api_key",        // required, unique
                label: "API Key",
                type: "text",          // "text" / "number" / "checkbox" / "select"
                hidden: true,          // for text fields only: render as a password input
                placeholder: "...",
                default: "",
                // options: ["a", "b"] // required for type: "select"
            }
        ]
    }
}
```

## Entry points

### Trackers: `search(ctx)`

```rhai
fn search(ctx) {
    // ctx.query      - normalized search query
    // ctx.media_type - "anime" | "tv" | "movie" | ()
    // ctx.imdb_id    - "tt1234567" or () when unavailable
    // ctx.season     - int or ()
    // ctx.episode    - int or ()
    // ctx.fields     - map of configured field values (typed by field type)

    [
        #{
            title: "...",          // required
            magnet_link: "magnet:?xt=urn:btih:...", // required
            size: "1.34 GB",
            seeds: 123,
            peers: 4,
            // optional - anything omitted is parsed from the title automatically:
            season: 1, episode: 5, quality: "1080P", encode: "X265",
            is_batch: false, audio_codec: "AAC",
        }
    ]
}
```

### Subtitle sources: `fetch_subtitles(ctx)`

```rhai
fn fetch_subtitles(ctx) {
    // ctx.tmdb_id, ctx.imdb_id, ctx.media_type ("tv" | "movie"), ctx.season, ctx.episode, ctx.fields

    [
        #{
            url: "https://...",    // required - direct link to a subtitle file or a ZIP
            lang: "en",
            language: "English",
            is_hearing_impaired: false,
            // optional: id, display, name, release_name
        }
    ]
}
```

Subtitle download URLs may point at a raw `.srt`/`.ass`/`.vtt`/`.sub` file or a ZIP containing one.

### Debrids: `list_files(ctx)`, `resolve(ctx)`

```rhai
fn list_files(ctx) {
    // ctx.magnet, ctx.fields

    [
        #{ id: 0, name: "Show.S01E01.mkv", size: 1502345678 },
        #{ id: 1, name: "Show.S01E02.mkv", size: 1499123456 },
    ]
}
```

```rhai
fn resolve(ctx) {
     // ctx.magnet, ctx.file_name, ctx.file_index, ctx.season, ctx.episode, ctx.media_type, ctx.fields

     #{ url: "https://cdn.example.com/stream/abc.mkv" }
}
```

## Magnolia API

| Function | Description |
|---|---|
| `http_get(url)` / `http_get(url, headers)` | GET request, returns body text, throws on failure |
| `http_post(url, body)` / `http_post(url, body, headers)` | POST request |
| `json_parse(s)` | JSON string -> Rhai value |
| `json_stringify(v)` | Rhai value -> JSON string |
| `regex_matches(pattern, text)` | `true` if pattern matches |
| `regex_group(pattern, text)` | first capture group of first match, `""` if none |
| `regex_capture(pattern, text)` | array `[whole, group1, ...]` of first match |
| `regex_capture_all(pattern, text)` | array of capture arrays for all matches |
| `regex_replace_all(pattern, text, replacement)` | regex replace |
| `url_encode(s)` | percent-encoding |
| `html_unescape(s)` | decode `&amp;` etc. |
| `format_size(bytes)` | `"1.34 GB"` |
| `parse_int_or(value, default)` | lenient int parsing (accepts strings/ints/unit) |
| `parse_title_meta(title)` | map with `season`, `episode`, `quality`, `encode`, `is_batch`, `audio_codec` |
| `log(s)` / `print(s)` | write to the app log |
| `sleep_ms(ms)` | block script for set amount of ms (capped at 15000) |

Tips:

- When using backtick strings for regex patterns, no escaping is needed: `` regex_group(`<size>(\d+)</size>`, xml) ``.
- Rhai string methods like `replace` and `trim` mutate in place; copy first (`let x = s; x.replace(...)`).
- Throwing errors (or failed `http_get`) aborts the extension for that search; wrap optional
  requests in `try { } catch { }`.

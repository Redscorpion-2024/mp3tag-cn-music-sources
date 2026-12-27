# Mp3tag Chinese Music Sources (QQ Music / Douban Music)

[简体中文](README.md) | **English**

Unofficial [Mp3tag](https://www.mp3tag.de/) Web Tag Sources for **QQ Music** (QQ音乐) and **Douban Music** (豆瓣音乐), with matching **Cover Art** sources.

All four scripts only use anonymous `GET` requests against public web endpoints. No account, cookie, API key or proxy is needed.

## Included scripts

| File | Where in Mp3tag | What it does | Pre-filled search |
|---|---|---|---|
| `QQMusic.src` | Tag Sources → QQ音乐 | Search songs, import album-level tags + 800×800 cover | artist + title (falls back to artist + album) |
| `Cover Art#QQ音乐.src` | Tag Sources → Covers → QQ音乐 | Download the 800×800 cover only; other tags are left untouched | artist + title (falls back to artist + album) |
| `Douban.com.src` | Tag Sources → Douban.com | Search albums, import album tags + large cover | artist + album (falls back to artist + title) |
| `Cover Art#Douban.com.src` | Tag Sources → Covers → Douban.com | Download Douban's large cover only; other tags are left untouched | artist + album (falls back to artist + title) |

> The `Cover Art#` prefix is how Mp3tag recognises cover-only sources — **do not rename these files**.

## Features

- **Auto-filled search term** — the search box is pre-populated from the file's existing `ARTIST` / `TITLE` / `ALBUM` tags (e.g. `小法哥 卦卦无缘`, `SHINee Hello`), so you can open a source and just hit Enter. The text stays editable.
- **Cover thumbnails in the result list** — columns are `preview | song/album | artist | album`, so picking the right version is easy.
- **QQ Music searches by song** — uses the full search endpoint `search_cp`, which is far better than the autocomplete endpoint `smartbox` (e.g. `SHINee Hello`); after you pick a song, the script loads its parent album for details.
- **Douban no longer relies on the retired API** — it parses the `window.__DATA__` JSON embedded in the search page and the album page HTML.
- **Tags and cover together** — the tag sources output the standard `coverurl`, so cover art comes along when importing tags.
- **CJK-safe** — all scripts are UTF-8 with BOM, so Chinese titles do not get garbled.

## Fields written

**QQ Music** (album level)

`ALBUM`, `ARTIST`, `ALBUMARTIST`, `YEAR`, `RELEASETIME`, `GENRE`, `PUBLISHER`, `TRACK`, `TITLE`, `WWW`, cover `coverurl` (800×800)

> Note: QQ Music's anonymous album endpoint only provides album-level data. Per-track fields such as lyricist/composer cannot be obtained (the script does not fabricate them).

**Douban Music**

`ALBUM`, `ARTIST`, `ALBUMARTIST`, `YEAR`, `RELEASETIME`, `GENRE`, `PUBLISHER`, `MEDIATYPE`, `BARCODE`, `ISRC`, `TRACK`, `TITLE`, `WWW`, cover `coverurl` (`/view/subject/l/public/` large image)

## Installation

1. Find the `sources` folder inside Mp3tag's **data folder**:
   - Installed version: `%APPDATA%\Mp3tag\data\sources`
   - Portable version: `<Mp3tag program folder>\data\sources`
   - The active data folder is shown in Mp3tag under *Tools → Options → Folders* (open `data\sources`).
2. Download the 4 `.src` files from this repository and copy them into `sources` (keep the exact filenames, including the `Cover Art#` prefix and the Chinese names).
3. Restart Mp3tag.
4. Select one or more tracks, then:
   - Tags: *Tag Sources → QQ音乐* or *Douban.com*
   - Covers: *Tag Sources → Covers → QQ音乐* or *Douban.com*

## FAQ

- **The result list is empty**
  - Make sure the files live in `data\sources` (not the program root, not a top-level `sources` folder), then restart Mp3tag.
  - The endpoint may be temporarily rate-limited or the site structure changed. Try again later; open an issue if it stays broken.
- **The search box shows `Invalid IF2 syntax`**
  - Older script versions passed too many arguments to `$if2` (it only accepts two). This is fixed — please use the latest files from this repository.
- **A Douban album cannot be found**
  - Douban Music may not have that album (many new releases are missing), or the search got rate-limited (empty list). Wait a bit and retry.
- **QQ Music finds the song but tags are incomplete**
  - That is the limit of QQ Music's album endpoint (no lyricist/composer or other per-track fields).
- **Mp3tag version**
  - Tested with Mp3tag v3.37.2 on Windows.

## Implementation notes (for people hacking on the scripts)

- Endpoints:
  - QQ Music index: `https://c.y.qq.com/soso/fcgi-bin/search_cp?p=1&n=20&format=json&w=<keyword>`
  - QQ Music album: `https://c.y.qq.com/v8/fcg-bin/fcg_v8_album_info_cp.fcg?albumid=<albumid>&format=json`
  - Cover: `https://y.gtimg.cn/music/photo_new/T002R800x800M000<albummid>_1.jpg`
  - Douban index: `https://search.douban.com/music/subject_search?cat=1003&search_text=<keyword>` (page embeds `window.__DATA__`)
  - Douban album: `https://music.douban.com/subject/<id>/` (parses `#mainpic`)
- Mp3tag Web Source gotchas we hit:
  - `[ParserScriptIndex]` must emit one line per row using only `say` / `sayrest` in `[IndexFormat]` column order; `outputto` is for `[ParserScriptAlbum]` only (tags and `coverurl`). Using `outputto` in the index parser yields an empty list.
  - `$if2(x,y)` takes exactly two arguments; nest it for multi-level fallbacks.
  - Use `json "ON" "current"` for JSON mode and `json_foreach ... json_foreach_end` to loop over arrays.
  - Files need a UTF-8 BOM, otherwise Chinese text may be garbled; CRLF line endings are recommended on Windows (this repo was committed through the web editor, so line endings are LF).

## Disclaimer

- Unofficial scripts written by an individual; not affiliated with Tencent (QQ Music) or Douban.
- All data comes from public pages/endpoints and is only parsed and reorganised here, **for personal learning and music tag organisation**.
- Endpoints and page structures can change at any time; follow each site's terms of service and do not hammer them.
- Album covers and metadata remain the property of their respective rights holders.

## License

[MIT](LICENSE)

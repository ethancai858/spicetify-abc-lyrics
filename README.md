# ABC Lyrics

Sing along to Chinese songs on Spotify in the script you can actually read, in Spotify's lyrics or as word-by-word karaoke in [Lyrics Plus](#karaoke-with-lyrics-plus).

![Spotify lyrics with pinyin under each character](preview.png)

**Who it's for**

- **Singing along:** Spotify's Chinese lyrics only come in Traditional characters. Read Simplified? Switch to it. Can't read characters at all? Show pinyin only and sing from that.
- **Chinese learners:** keep the characters and put pinyin above or below each one, then add an English translation to see what you're singing. Every song becomes reading practice.

A [Spicetify](https://spicetify.app) extension for Spotify's built-in lyrics and the Lyrics Plus app:

- **Traditional → Simplified** Chinese conversion (via [opencc-js](https://github.com/nk2028/opencc-js))
- **Pinyin** with tone marks (via [pinyin-pro](https://github.com/zh-lx/pinyin-pro)): below the characters, above them, or pinyin only
- **English translation** under each line (off by default)

Click the **拼** button in the top bar to change the options.

## Karaoke with Lyrics Plus

![Lyrics Plus karaoke: the line lights up word by word, with pinyin over each character](karaoke.png)

ABC Lyrics works inside [Lyrics Plus](https://github.com/spicetify/cli/tree/main/CustomApps/lyrics-plus), the lyrics app that ships with Spicetify. In its **Karaoke** tab the line lights up word by word as it is sung, and each word's pinyin brightens with it. Simplified characters, every pinyin mode and English translation all work there too, and in its Synced tab.

Lyrics Plus comes with Spicetify; turn it on with

```sh
spicetify config custom_apps lyrics-plus
spicetify apply
```

then open it from the sidebar and pick **Karaoke**. Karaoke timing comes from Lyrics Plus's lyrics sources, so it is only as fine as the song's source: some songs light up a phrase at a time rather than a word at a time.

## Install

On macOS or Linux, run:

```sh
curl -fsSL https://raw.githubusercontent.com/ethancai858/spicetify-abc-lyrics/main/install.sh | sh
```

Or search for **ABC Lyrics** in the Spicetify Marketplace, or install it by hand: copy `abc-lyrics.js` into your Spicetify `Extensions` folder, then run

```sh
spicetify config extensions abc-lyrics.js
spicetify apply
```

## Notes

- English translation sends each song's lyric lines to Google Translate's public endpoint. It's off until you turn it on.
- Pinyin uses each character's most common reading, so characters with several readings (了, 长, 行…) are sometimes wrong.
- Both libraries are bundled into `abc-lyrics.js` by `build.sh`. Edit `src/abc-lyrics.js`, then run `./build.sh`.

## License

MIT

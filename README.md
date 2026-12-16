# LilithMod

An unofficial mod for *The NOexistenceN of Lilith*. It lets you talk to Lilith
by text or voice. She answers in character, remembers past conversations,
reacts to what you do, and sometimes speaks first.

[Download the latest release](https://github.com/pat58151/LilithMod/releases/latest) ·
[Install or update](#install) ·
[Report a bug](https://github.com/pat58151/LilithMod/issues/new)

![Lilith in game](image/ui1.png)

> Fan-made. Not affiliated with or endorsed by the game's developers or
> publishers. See the [Disclaimer](DISCLAIMER.md).

## Talking to her

- **Chat.** Press F7 and type. Subtitles follow your game language.
- **Speech input.** Press F8 and speak. Speech recognition runs on your PC.
  Microphone audio is not uploaded.
- **Wake word.** Say her name and she starts listening. No key needed.
- **Languages.** English, Japanese, or Chinese. You can switch mid-conversation.

![Chatting with F7](image/f7.png)
![Speaking with F8](image/f8.png)

## Her voice

- She can speak her replies while subtitles show in game.
- No voice is bundled. You choose or train the voice she uses.
- The game's original voice stays available.
- Cached game lines still play while the voice server is starting or down.
  Uncached lines show subtitles only.
- The voice model warms up once at startup. Lilith can prepare the next
  sentence while she speaks.
- She reads Japanese dates aloud without changing the subtitles.

Voice is optional. Text chat works without it.

## Memory

She remembers recent conversations and can recall past events across languages.
You can update what she remembers in chat.

- “Remember that my cat’s name is Miso.”
- “Actually, my cat’s name is Mochi.”
- “Forget about my cat.”

Tell her “My interview is Friday” and she may ask how it went afterward.
She asks at most once and skips the question if you already told her the result.
Check-ins need automatic memory and spontaneous remarks turned on.

To turn off check-ins, close the game and set `FollowUps = false` under
`[Memory]` in `BepInEx\config\LilithMod.cfg`. She can still remember your chats.

## What she notices

- Your local date and time
- Whether she is active, resting, or asleep
- Your touches and other interactions
- The name of the game or app in the foreground
- Music you play through the game

By default, the mod reads the foreground app’s name without taking screenshots.
If you enable `MultiModal`, your AI service can also receive screenshots of
your whole screen.

## Other features

- **Speaking first.** She sometimes starts a conversation on her own.
- **Notes.** After enough time together she may leave a note in the in-game
  inbox.
- **Music.** She knows which track you picked from the music folder. The mod
  adds a separate music volume control.
- **Weather.** Ask and she looks up current conditions.
- **Web search.** She can look things up through public SearXNG servers or your
  own.
- **Local servers.** By default, closing the game stops the AI, voice, and
  speech services it started. Servers you started yourself keep running.
- **Opacity.** Make her more see-through so she does not block your screen.

## Privacy

The mod saves memories on your PC in plain text. You can read them in
`BepInEx\plugins\LilithMod\MEMORY.md`. Editing this file won’t change what
she recalls.

Your AI service receives typed messages, speech transcripts, recent chat,
and relevant memories.
With automatic memory on, it also receives batches of messages to pick out
facts and events. If the AI runs on this PC, that processing stays here.

Forgetting a topic leaves saved letters, external backups, and any copies
held by your provider intact.

See [What she sends out](SETUP.md#what-she-sends-out) for details on
screenshots, web searches, and weather.

## Requirements

- *The NOexistenceN of Lilith* on Windows, updated to the December 15, 2026
  Mono build
- An API key for an AI service or a local AI server

Voice output, speech input, and the wake word are optional.

## Install

1. Update the game through Steam, then close Lilith.
2. Download `LilithMod-Setup-<version>.exe` from the
   [latest release](https://github.com/pat58151/LilithMod/releases/latest).
3. Run it and select the folder containing `Lilith.exe`. The installer
   replaces the old IL2CPP loader and keeps your settings, memories, and notes.
4. Start the game through Steam. See the [setup guide](SETUP.md) to connect
   an AI service and set up voice.

**Manual ZIP upgrade from IL2CPP.** Run the old mod’s uninstaller first.
Choose **Yes** to keep personal data and **No** if asked to remove voice and
speech runtimes. Extract the ZIP into the folder containing `Lilith.exe`.

## Docs

- [Setup](SETUP.md) covers AI services, voice, speech input, and troubleshooting.
- [Design techniques](TECHNIQUES.md) explains how the mod works.
- [Disclaimer](DISCLAIMER.md) describes the project’s scope.
- The [MIT license](LICENSE) covers the code only. Game assets and voice
  models you add have their own terms.

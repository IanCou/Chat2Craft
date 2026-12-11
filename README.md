# Chat2Craft

**Play survival Minecraft with your voice.** Hold a key, say what you want ("mine the block under me", "craft a wooden pickaxe", "turn around and walk forward"), and the mod turns it into real in-game inputs.

Built as an accessibility mod for players who can't use a keyboard, mouse or controller comfortably. Everything runs inside the mod: speech is transcribed locally with [whisper.cpp](https://github.com/ggerganov/whisper.cpp), and Gemini's function calling plans the actions.

## How it works

```
hold V ──► record mic (16 kHz mono)
release ──► whisper-cli ──► transcript
        ──► snapshot of player state (position, facing, health, inventory, nearby chest)
        ──► Gemini (conversation history + 17 tool declarations)
        ──► tool calls ──► validator ──► queued and executed on the game tick
        ──► results fed back to Gemini, so the next command has context
```

- **17 action primitives**: `move`, `look`, `left_click`, `right_click`, `jump`, `sneak`, `sprint`, `select_slot`, `drop`, `craft`, `respawn` and more. Each one maps to a real keybind or inventory action, so the game behaves exactly as if you pressed the keys.
- **Crafting by name**: looks up the recipe and uses the ore dictionary, so any plank counts as "planks". It uses the 2×2 grid when the recipe fits and otherwise finds a crafting table within reach.
- **Safety rails**: each voice command is limited to 5 steps, 5 s per step and about 20 blocks of movement, so a misheard command can't send you off a cliff.
- **Macros**: name a sequence once in `config/voicecommand_macros.json` (e.g. "mine routine") and trigger it by voice.
- **HUD indicator**: shows when it's listening and when it's transcribing.

## Requirements

| | |
|---|---|
| Minecraft / Forge | 1.12.2 / 14.23.5.x |
| Java | 8 (e.g. Azul Zulu 8) |
| Speech-to-text | `whisper-cli` from whisper.cpp (`brew install whisper-cpp`) plus `ggml-base.en.bin` in the `.minecraft` folder |
| LLM | A Gemini API key, as `GEMINI_API_KEY` or a `gemini.key` file in the `.minecraft` folder |

## Build and install

```sh
export JAVA_HOME=/path/to/java8
./gradlew build                     # → build/libs/voiceannounce-1.12.2-1.0.0.jar
```

1. Copy the jar into your Forge 1.12.2 instance's `mods/` folder (Prism Launcher works well).
2. Put `ggml-base.en.bin` and your Gemini key in that instance's `.minecraft` folder.
3. On macOS, grant the launcher microphone access.
4. Launch, hold **V**, and talk.

`hot-reload.sh` rebuilds on file changes and copies the jar into the instance during development. Restart the game to pick up changes.

## Status and limits

- Singleplayer only for crafting; a client-side mod can't change server inventories.
- `deposit`, `withdraw`, and furnace, anvil, enchanting and brewing are stubbed and reply "not yet implemented".
- The full design spec is in [`design.md`](design.md).

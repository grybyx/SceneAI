# SceneAI

## English

This repository holds the model catalog for "On Demand Scene Description", an optional feature planned for [Accessibility Mods by Grybyx](https://github.com/grybyx/). With it, a blind player can press a key combination, the game pauses, and an AI running on the player's own PC describes the picture. No picture is sent to the internet.

`catalog.json` tells the mods which tested AI models and which version of the AI program they may offer, where to download them, and which checksums the files must have. **The models themselves are not stored here.** They are downloaded from their original sources, and only after the player agrees and accepts the license.

| Model | Download | In short | License |
| --- | --- | --- | --- |
| LFM3-VL-2B | 1.25 GB | faster, recognition errors are quite possible | [LFM Open License v1.0](https://huggingface.co/LiquidAI/LFM3-VL-2B-GGUF/blob/main/LICENSE) |
| Qwen 3.5 4B | 3.3 GB | more accurate, but slower depending on the PC | [Apache License 2.0](https://huggingface.co/Qwen/Qwen3.5-4B/blob/main/LICENSE) |

The AI program is [llama.cpp](https://github.com/ggml-org/llama.cpp) (MIT License).

AI descriptions can be wrong. They are meant to give an impression of a scene, not to replace the spoken menus and sounds of the mods.

### For developers

- Address for the mods: `https://raw.githubusercontent.com/grybyx/SceneAI/main/catalog.json`
- `schema` is the file format. Ignore a catalog with an unknown schema and keep the previous one.
- `number` goes up with every change. The highest number wins.
- Only accept downloads over HTTPS from `huggingface.co` and from the llama.cpp releases on `github.com`, and only if size and SHA-256 match.

The catalog and texts in this repository are released under the MIT License. The models and llama.cpp have their own licenses.

## Deutsch

In diesem Repository liegt der Modell-Katalog für die „Szenenbeschreibung auf Abruf“, eine geplante, abschaltbare Funktion der [Accessibility Mods by Grybyx](https://github.com/grybyx/). Ein blinder Spieler drückt damit eine Tastenkombination, das Spiel hält an, und eine KI auf dem eigenen PC beschreibt das Bild. Es wird kein Bild ins Internet geschickt.

`catalog.json` sagt den Mods, welche geprüften KI-Modelle und welche Fassung des KI-Programms sie anbieten dürfen, woher sie geladen werden und welche Prüfsummen die Dateien haben müssen. **Die Modelle selbst liegen nicht hier.** Sie werden von ihrer Originalquelle geladen, und nur, wenn der Spieler zustimmt und die Lizenz annimmt.

| Modell | Download | Kurz gesagt | Lizenz |
| --- | --- | --- | --- |
| LFM3-VL-2B | 1,25 GB | schneller, Erkennungsfehler sind durchaus möglich | [LFM Open License v1.0](https://huggingface.co/LiquidAI/LFM3-VL-2B-GGUF/blob/main/LICENSE) |
| Qwen 3.5 4B | 3,3 GB | genauer, je nach Rechnerleistung aber auch langsamer | [Apache License 2.0](https://huggingface.co/Qwen/Qwen3.5-4B/blob/main/LICENSE) |

Das KI-Programm ist [llama.cpp](https://github.com/ggml-org/llama.cpp) (MIT-Lizenz).

KI-Beschreibungen können falsch sein. Sie sollen einen Eindruck der Szene geben und ersetzen nicht die gesprochenen Menüs und Töne der Mods.

### Für Entwickler

- Adresse für die Mods: `https://raw.githubusercontent.com/grybyx/SceneAI/main/catalog.json`
- `schema` ist das Dateiformat. Einen Katalog mit unbekanntem Schema verwerfen und den bisherigen behalten.
- `number` steigt mit jeder Änderung. Die höchste Nummer gilt.
- Downloads nur über HTTPS von `huggingface.co` und aus den llama.cpp-Releases auf `github.com` annehmen, und nur, wenn Größe und SHA-256 stimmen.

Katalog und Texte in diesem Repository stehen unter der MIT-Lizenz. Für die Modelle und llama.cpp gelten deren eigene Lizenzen.

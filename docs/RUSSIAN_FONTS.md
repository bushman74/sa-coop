# Russian localisation for sa_modern / GTA SA 1.0 US

This branch is intentionally separate from `modern/integration`: it contains only the Russian GXT builder and its
documentation. It is based on `upstream/main` and stores no GTA text data; the tool reads the user's own Russian
`american.gxt`.

## What was wrong

The Russian installation from the GTA San Andreas CD (`D:\User Files\Downloads\Compressed\GTA_SA_CD`, Russian setup
choice) contains:

- `text/american.gxt` in PC GXT v4/8-bit format (`04 00 08 00`) with the old Russian localisation encoded through
  the Russian `models/fonts.txd` mapping (Volapuk-style Latin letter substitution);
- `models/fonts.txd` with Cyrillic glyphs in the mapped cells.

Two things broke this pairing in the workspace `sa_modern` test installations:

1. The `sa_modern` v0.4.0 release overlay copies its own stock `text/*.gxt` files over the game's files. Its
   `text/american.gxt` is English, so English words were drawn through the Russian-mapped `fonts.txd`
   (`ЛОАД`, `ENTEЯ ВЫБОР`, ...).
2. `sa_modern`'s PS2-style menu (`MenuStyle=1`) injects literal English key names (`ENTER`, `ESC`, ...) into menu
   helper strings such as `~x~ BS6OP`. With the Russian font mapping those become mixed Latin/Cyrillic glyphs
   (`ENTEЯ`), even after restoring the Russian GXT.

The original Russian GXT also lacks 51 keys added by `sa_modern` for its new Display/Graphics/Interface/HUD settings,
so those rows would be empty.

## Fix

- Start from the user's own Russian `text/american.gxt`.
- Keep its original Russian texts intact.
- Add Russian translations for every key added by `sa_modern` (the 51 keys in `tools/russian_gxt_keys.tsv`), encoded
  as UTF-8 Cyrillic.
- Write the file with the UTF-8 GXT header (`04 00 38 55`) so `sa_modern` renders the added Cyrillic text with its
  own UTF-8 fonts while the legacy ASCII translit strings still use the traced Russian `fonts.txd` glyphs.
- Set `MenuStyle=0` in the user's `sa.ini` so the classic PC menu style is used (the PS2 menu style's English key
  labels are the source of the `ENTEЯ` mixing).

The generated file is installed locally in both workspace test installations:
`test_game_x64\text\american.gxt` and `test_game_x64_b\text\american.gxt`; `ud_host` and `ud_partner` `sa.ini`
have `MenuStyle=0`. A copy of the generated file is kept at `scratch/american_ru_utf8.gxt`.

## Tool

`tools/russian_gxt.py` is a self-contained Python 3 script (no dependencies, no game data included):

```bat
python tools\russian_gxt.py ^
  --base "D:\User Files\Saved Games\GTA SA\text\american.gxt" ^
  --out  "D:\Temp\GTA_SA_Experiments\test_game_x64\text\american.gxt" ^
  --sa-ini "D:\Temp\GTA_SA_Experiments\ud_host\GTA San Andreas User Files\sa.ini"
```

Options:

- `--base` — original Russian `american.gxt` (typically from the GTA_SA_CD Russian installation);
- `--out` — output path (writes a UTF-8 GXT, preserving all 127 tables);
- `--keys` — defaults to `tools/russian_gxt_keys.tsv` (tab-separated `KEY<TAB>Russian text`);
- `--sa-ini` — optional; updates `MenuStyle=0` in place.

The script verifies its output by parsing it again and checking every key in `russian_gxt_keys.tsv` is present and
matches.

## Verification (workspace)

- Output parsed by an independent GXT parser: 127 tables, 5,479 `MAIN` keys, all 51 added keys present; semantically
  identical to the generated `scratch/american_ru_utf8.gxt` (757,564 bytes).
- Screenshot checks in `scratch/menu_ru_pc2.png`, `scratch/probe_main.png`, `scratch/probe_display_final.png`:
  main menu reads `НАЧАТЬ ИГРУ`, `ОПЦИИ`, `ВЫЙТИ ИЗ ИГРЫ`; Display page reads `ЭКРАН`, `ГРАФИКА`,
  `ИНТЕРФЕЙС`, `HUD`, `ДРУГОЕ`, `НАЗАД`.
- `testrun.py smoke-host`/full suite still pass with the Russian GXT and `MenuStyle=0`.

## Limits

- `MenuStyle=1` (PS2 menu) remains mixed because `sa_modern` hardcodes English key labels in that menu style; use
  `MenuStyle=0`.
- Other GXT language slots (`french.gxt`, etc.) are unaffected and remain stock `sa_modern` files.
- The generated `american.gxt` is game data from the user's own installation and is not committed to this repository.

This commit was written entirely by deepseek-v4.1-flash-1214 as per user's request.

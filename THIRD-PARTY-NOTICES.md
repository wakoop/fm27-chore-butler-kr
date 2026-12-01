# Third-party notices

## Season Recap KR

Parts of `FM27ChoreButler/Game/` (the binding-tree reader `GameReader.cs`, property discovery `TypeProperties.cs`,
the hidden-value filter `HiddenValues.cs`, game text helpers `GameText.cs` and hotkey polling `Hotkey.cs`) are
adapted from Season Recap KR v0.5.4 (by way of MOTTA FM27 출전시간 알림 & 단톡방).

```
MIT License

Copyright (c) 2026 Season Review contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Paperlogy (font)

`FM27ChoreButler.dll` carries the Paperlogy font files `Paperlogy-5Medium.ttf` and `Paperlogy-7Bold.ttf`, unmodified.
When no Paperlogy is found on the PC (the mod's font folder, the selected skin, Windows fonts, other MOTTA mods), it
writes them with their licence to `BepInEx\FM27ChoreButler\fonts` (`Paperlogy-OFL.txt`). They are licensed under the
SIL Open Font License, Version 1.1 (full text in `Paperlogy-OFL.txt`, also next to this file in the ZIP).

```
Copyright © 2024 PT&
Paperlogy. Redesigned by Lee Juim, glyphs from Gmarket Sans & Montserrat.
Source: https://freesentation.blog/paperlogyfont
```

## MOTTA mods (same author)

The window toolkit (`UI/Ui.cs`) and the click blocker (`UI/ClickBlocker.cs`) come from MOTTA FM27 Transfer Deadline
Alert; the auto-updater (`Updater.cs`) and the dated log (`Diagnostics/`) from MOTTA FM27 유럽 대항전 추첨 보기 and
MOTTA FM27 출전시간 알림 & 단톡방. These are the same author's own mods; no third-party licence applies.

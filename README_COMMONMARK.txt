# LibCompression

*Packs text for SavedVariables with LZSS or LZW.*

## Dependencies

No required dependencies.

Optionals for additional features:
- **LibAPH:** lists this add-on's build hash in /libaphhash.

Packs long text, such as saved code, into a shorter string that SavedVariables can hold, and unpacks it again. APH-CodeRunner uses it to save code when its Compression box is ticked.

## Functions

- `LibCompression.Compress(text, method)`: packs text. `method` is `"lzss"` (default) or `"lzw"`.
- `LibCompression.Decompress(packed)`: gives the text back from a packed string or a table of pieces, or `nil` and a message.
- `LibCompression.GetCompressionMethods()`: lists the methods.
- `LibCompression.GetCompressionMethod(packed)`: names the method a packed text uses.
- `LibCompression.SplitSavedText(text)`: cuts text into pieces under the 2,000-character SavedVariables limit, never inside a UTF-8 letter.
- `LibCompression.StoreCompressed(pool, text, method)`: packs text into a pool table and returns its key. The same text shares one key; storing it with another method repacks it.
- `LibCompression.ReadCompressed(pool, key)`: reads stored text back and checks it against its key.
- `LibCompression.DropUnusedCompressed(pool, used)`: removes pool entries whose key isn't in `used`.

**Console Testing Notes:** This addon was developed and tested on **PC / Steam Deck** (using Force Console Flow for console testing).

## License

Copyright © 2026 @APHONlC. All rights reserved. See LICENSE.md

This add-on is not created by, affiliated with, or sponsored by ZeniMax Media Inc. or its affiliates. The Elder Scrolls® and related logos are registered trademarks or trademarks of ZeniMax Media Inc. in the United States and/or other countries. All rights reserved.

For permissions or inquiries, contact @APHONlC on ESOUI.

## Credits

I would like to thank the following, for providing resources and their awesome projects:

- ESOUI Wiki
- @sirinsidiator
- @Flat-Badger-1971
- @SinusPi, @merlight, @Rhyono, @Dolgubon (Zgoo High Isle)
- @Baertram (Mer Torchbug - Fixed and Improved "Variable inspector/Scripts/Events/and more")

Testers & Suggestions:
- @Drakius192

Check out my other addons/projects:
- Auto Lua Memory Cleaner
- Permanent Memento
- Tamriel Trade Center, HarvestMap, ESO-Hub, ESOUI Auto-Updater (Linux, macOS, SteamDeck, & Windows)
- APH Search
- APH-On Manager
- APH Profiler
- APH FPS Graph
- APH CodeRunner
- Character Bound Item Hider
- One APH a Time
- ALC Benchmark
- LibAPH

## Bug Reports

If you encounter any issues, please submit a report on ESOUI

For feature requests, please submit them on ESOUI

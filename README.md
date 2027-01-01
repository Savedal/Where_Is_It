# Where Is It?

A home inventory lookup for Flipper Zero. Never lose track of your
things again: search an item and the Flipper tells you where you put it.

Boxes, cables, keys, tools, documents, discs in a case - anything you
store somewhere and later cannot find.

## How it works

Your list lives in a plain text file on the SD card:
apps_data/where_is_it/items.txt

On first run the app creates that file with a few examples. Edit it on
your PC, one item per line, name and location separated by a pipe:

    Passport|Desk, top drawer
    Spare keys|Kitchen, blue box
    Cloudpunk (DVD)|DVD-004, slot 12

Lines starting with a hash sign are ignored. Semicolons and commas
also work as separators, so a simple two-column CSV can be dropped in
as-is. Up to 1000 items, sorted alphabetically by the app.

## Controls

- **Browse all** - scroll the whole list (Left/Right jumps by 10)
- **Search by letter** - pick a letter, see only matching items
- **OK** - show the item and its location
- **Back** - go back / exit

## Build

Install uFBT (pip install ufbt) and run ufbt in this folder. The
compiled where_is_it.fap appears in the dist folder. Copy it to
apps/Tools/ on the Flipper SD card, or deploy directly with
ufbt launch while the Flipper is connected via USB.

## License

Copyright (C) 2026 Savedal

GPL-3.0 - see the LICENSE file.

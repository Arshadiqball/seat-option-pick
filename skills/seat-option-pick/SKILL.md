---
name: seat-option-pick
description: "Checks that the seat you mention is one of the options on the screen. Use when asking someone to pick a flight seat."
license: MIT
---

# Seat option

The seat is one of the offered options.

This is for Travelers picking a seat the app actually offered. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the quotes you were actually given, then the one you are choosing.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "quotes": [
    "aisle 14C for 22",
    "window 14A for 35"
  ],
  "chosen": "aisle 14C for 22"
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show which quote you picked. Do not type a third price.

Ask: Ship it, or change it?

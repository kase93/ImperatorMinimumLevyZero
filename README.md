# ImperatorMinimumLevyZero

Sets the minimum levy size to zero, so levies are no longer padded to a fixed number of cohorts.

**Game:** Imperator: Rome 2.0.5 · **Workshop ID:** `3482919698`

## What it changes

`common/defines/MLZ_defines.txt`:

| Define | Value | Meaning |
| --- | --- | --- |
| `NLevy.MIN_SIZE` | `0` | minimum number of cohorts raised as a levy |

With the floor at zero a levy can exist without the game adding extra cohorts, which keeps small
nations from being pushed into oversized levies.

## Notes

- Single-define mod: conflicts with any other mod that overrides `common/defines`.
- Applies on load, so it also affects existing saves.

## Installation

Copy the folder into the game's user mod directory and enable it in the Paradox launcher:

```
%USERPROFILE%\Documents\Paradox Interactive\Imperator\mod\<FolderName>\
```

`descriptor.mod` must stay at the root of the folder.

## License

Released under the MIT License (see `LICENSE`). Game assets, vanilla script files and trademarks
remain the property of their respective owners; only the changes made here are MIT.

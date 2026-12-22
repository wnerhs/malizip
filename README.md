# AToolsBridge

Unofficial Vulkan driver packages for **Mali** GPUs, in adrenotools zip format.
Not for Adreno GPUs.

| Package | Use |
|---|---|
| `base` | No tuning. Try this first in most apps. |
| `safe` | Less waiting between GPU jobs, merged render passes. |
| `fast` | Everything in `safe`, tuned further. Fastest, most experimental. |

Tested only on a Mali-G925 (Immortalis) device. The tuned packages may flicker
or crash in some games. Back up your saves.

## Install
Download a zip from Releases and import it as a custom GPU driver.
Do not unzip it.

## Credits
**MaliBridge by ASEbrahim** - https://github.com/ASEbrahim/MaliBridge

The core of AToolsBridge is MaliBridge. It does the hard work of making desktop
style Vulkan run on Mali GPUs. AToolsBridge adds the adrenotools packaging and
its own GPU synchronization and render pass tuning on top.

This is an unofficial, modified build. It is not an official MaliBridge release
and is not made or endorsed by its author. Please do not report AToolsBridge
problems upstream. It is also not affiliated with the adrenotools project.

## Licence
GPL-3.0-or-later. Source is attached to every release.

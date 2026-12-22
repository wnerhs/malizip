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

AToolsBridge is a modified build. It is not MaliBridge and is not made or
endorsed by its author. It is also not affiliated with the adrenotools project.
Please do not report AToolsBridge problems upstream.

## Licence
GPL-3.0-or-later. Source is attached to every release.

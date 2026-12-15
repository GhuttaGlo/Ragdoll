# Ragdoll for Vodka + Kerosene

A GTA VI story-mode addon for manual ragdoll, ground movement, launch, and recovery control.

**[Download Ragdoll v0.23.0](https://github.com/GhuttaGlo/Ragdoll/releases/download/v0.23.0/Ragdoll-0.23.0.zip)** · [Release notes](https://github.com/GhuttaGlo/Ragdoll/releases/tag/v0.23.0) · [Report a bug](https://github.com/GhuttaGlo/Ragdoll/issues/new)

## Install

**Requirements** — Windows x64, Vodka with VISE and its ViceHook bridge, Kerosene 0.12.1-alpha, and game profile 1.0.2.1. For offline story mode.

1. Close the game and download the ZIP above.
2. Copy `plugins\Ragdoll.asi` from the ZIP into `vodka-win64\plugins`.
3. In Vodka, enable **Ragdoll.asi** under **Mods → VISE**. Leave Kerosene’s **No Ragdoll** option off.
4. Load into the game and open **F4 → Addons → Ragdoll**.

## Controls

| Action | Input |
| --- | --- |
| Ragdoll | Tap **F6**, double-click **R3**, or select **Ragdoll now** |
| Get up with Auto get up off | **Xbox A**, **PlayStation Cross**, or **Space** |
| Steer while down | **Left stick** or **WASD** with **Move while ragdolled** enabled |

Use **Extras** to adjust movement speed, launch in five directions, or enable falls on hits and random falls. Random falls use a fresh 1–15 minute delay. Recovery protection gives you time to stand between automatic falls.

## Support and credits

**Fall on hit (God Mode)** is experimental. God Mode can hide hit records, so some strikes may be missed or misclassified. For hit-detection reports, include what happened, whether God Mode was on, and the relevant Ragdoll lines from `vise.log`.

The download includes a README with troubleshooting and a `Notices` folder with third-party credits and licenses.

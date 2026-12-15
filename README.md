# Ragdoll for Vodka + Kerosene

A GTA VI story-mode addon for manual ragdoll, ground movement, launch, and recovery control.

**[Download Ragdoll v0.23.0](https://github.com/GhuttaGlo/Ragdoll/releases/download/v0.23.0/Ragdoll-0.23.0.zip)** · [Release notes](https://github.com/GhuttaGlo/Ragdoll/releases/tag/v0.23.0) · [Report a bug](https://github.com/GhuttaGlo/Ragdoll/issues/new)
![Ragdoll Button Mod showcase with a character tumbling above the city at sunset](./upscaled.png)


## Compatibility

**The only tested setup is the Vodka runner with the Kerosene menu.** The target setup is Windows x64, VISE with its ViceHook bridge, Kerosene 0.12.1-alpha, and game profile 1.0.2.1 in offline story mode.

**Fall on hit (God Mode)** is experimental. God Mode can hide hit records, so some strikes may be missed or misclassified.

## Install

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

## Support

[Open a GitHub issue](https://github.com/GhuttaGlo/Ragdoll/issues/new) for Ragdoll bugs. Include your Vodka and Kerosene versions, what you expected, what happened, and steps to reproduce it. For hit-detection issues, include whether God Mode was enabled and the relevant Ragdoll lines from `vise.log`.

## Credits

- **ACDevkit and the Kerosene contributors**, including **NaVAWU**, for Kerosene and its addon API. [Kerosene](https://github.com/ACDevkit/Kerosene)
- **Ethan Aldrich** for ViceHook and its SDK. [ViceHook](https://github.com/0x000NULL/vicehook)
- **ApolloVulpez** for the timed ragdoll request layout adapted from QuicksilverVI. [QuicksilverVI](https://github.com/ApolloVulpez/QuicksilverVI)
- **ScriptHook VI contributors** for the GTA VI NativeDB used by the ViceHook wrappers. [ScriptHook VI](https://github.com/modpapi/scripthook-vi)
- **VISE contributors** for the native profile and plugin environment. [VISE](https://github.com/letilav0/VISE)

Full attribution and third-party licenses are in the release ZIP’s `Notices` folder.

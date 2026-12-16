# The Nightmare Seed
Designed by [Nexus](https://www.twitch.tv/nexusupnext) and [Shura](https://www.twitch.tv/itsshura).

[Join the IGNITE Discord](https://discord.gg/ignitesouls) | [Downloads](#available-versions--downloads) | [Leaderboard](#solo-leaderboard)

---

## Table of Contents

- [Introduction](#introduction)
- [The Nightmare Seed: Director's Cut](#the-nightmare-seed-directors-cut)
- [Requirements](#requirements)
- [Available Versions & Downloads](#available-versions--downloads)
- [Installation](#installation)
- [Legacy Troubleshooting & Known Issues — Version 1.7](#legacy-troubleshooting--known-issues--version-17)
- [Technical Support](#technical-support)
- [Leaderboard & Run Submissions](#leaderboard--run-submissions)
- [Solo Leaderboard](#solo-leaderboard)
- [Seamless Co-op Leaderboard](#seamless-co-op-leaderboard)
- [Credits](#credits)

---

## Introduction

Hear y— AHEM!

Hear ye, hear ye, good citizens of [IGNITE](https://discord.gg/ignitesouls)!

Sorry, I was so choked up from this momentous occasion, I had to compose myself for this insane announcement. An announcement of all announcements. Surely, it will drive you to strip to your skivvies and embrace the three-fingered hug, as you will give in to frenzy long before you find victory, or solace for that matter.

We want to apologize in advance, actually. We cooked up an absolutely malicious and evil Elden Ring randomizer mod. Our apologies will do nothing to help you, though, because there is no help where you're going.

We speak of **THE NIGHTMARE SEED**.

Yes, the one you've heard whispers of for months.

It's available. NOW.

It cannot be overstated how difficult **THE NIGHTMARE SEED** truly is. It is in your best interest to understand that this is the most unfair Elden Ring experience you may ever have, and prepare accordingly, lest your subconscious mind suffer a catastrophic Aeonian explosion, lest you feast upon the corpses of your fallen comrades, and lest you descend into the madness that can only be upheld by the strength of the stalwart honse Leonard.

So much effort, passion, and **EVIL SCHEMING** went into the creation of this mod. Let's all give our thanks to Nexus and Shura for this insanely complex endeavor.

There were other contributors to **THE NIGHTMARE SEED**, and if you explore the mod, you may even find acknowledgements for their contributions within the game.

Truly, we are blessed with evil. Let us confront our fears and conquer the deep of unconsecrated night.

Good luck, and have fun!

---

## The Nightmare Seed: Director's Cut

The **Director's Cut** is our final goodbye and love letter to the Nightmare Seed.

With this version, we set out to resolve unintended bugs, revisit encounters, and implement changes throughout the seed that we had originally envisioned during its development.

The Director's Cut also introduces something completely new, designed by **Psiphicode**, that we hope the community will be able to uncover and figure out for themselves.

This is the most refined and definitive version of the Nightmare Seed.

**The Nightmare Seed: Director's Cut is even more challenging — but when has that ever stopped you?**

---

## Requirements

To play any version of the Nightmare Seed, you will need:

- Elden Ring
- Shadow of the Erdtree DLC

---

## Available Versions & Downloads

There are several ways to experience the Nightmare Seed, depending on the type of challenge you're looking for and whether you want to suffer alone or with friends.

| Version | Experience | Download |
| --- | --- | --- |
| Nightmare Seed: Director's Cut | Ultimate solo challenge | [Download](https://github.com/ignitesouls/Nightmare-Seed/releases/tag/Director's-Cut) |
| Nightmare Seed: Director's Cut — Seamless Co-op | Ultimate cooperative challenge | [Download](https://github.com/ignitesouls/Nightmare-Seed/releases/tag/Director's-Cut-SeamlessCoop) |
| A Very Bad Dream: Director's Cut | More forgiving solo challenge | [Download](https://github.com/ignitesouls/Nightmare-Seed/releases/tag/Director's-Dream) |
| A Very Bad Dream: Director's Cut — Seamless Co-op | More forgiving cooperative challenge | [Download](https://github.com/ignitesouls/Nightmare-Seed/releases/tag/Director's-Dream-SeamlessCoop) |

### Nightmare Seed: Director's Cut

The ultimate Nightmare Seed experience.

If you're looking for the definitive challenge, with all of its intended restrictions and difficulty, this is the version for you.

**[Download Nightmare Seed: Director's Cut](https://github.com/ignitesouls/Nightmare-Seed/releases/tag/Director's-Cut)**

### Nightmare Seed: Director's Cut — Seamless Co-op

The ultimate Nightmare Seed experience, but this time you don't have to suffer alone.

Bring your friends and discover whether friendship is enough to overcome the nightmare.

**[Download Nightmare Seed: Director's Cut — Seamless Co-op](https://github.com/ignitesouls/Nightmare-Seed/releases/tag/Director's-Cut-SeamlessCoop)**

### A Very Bad Dream: Director's Cut

A more forgiving version of the Nightmare Seed, with many of its restrictions lifted.

If you find the Nightmare Seed too daunting but still want to experience what it has to offer, this is the recommended alternative.

Don't let the name fool you, though. A bad dream is still a bad dream.

**[Download A Very Bad Dream: Director's Cut](https://github.com/ignitesouls/Nightmare-Seed/releases/tag/Director's-Dream)**

### A Very Bad Dream: Director's Cut — Seamless Co-op

The more forgiving Nightmare Seed experience, with the added benefit of bringing your friends along for the journey.

**[Download A Very Bad Dream: Director's Cut — Seamless Co-op](https://github.com/ignitesouls/Nightmare-Seed/releases/tag/Director's-Dream-SeamlessCoop)**

### Older Versions

Although the Director's Cut variants are the recommended way to experience the Nightmare Seed, older versions remain available for those who wish to experience the original challenge.

**[View All Releases](https://github.com/ignitesouls/Nightmare-Seed/releases)**

---

## Installation

Installing the Nightmare Seed is straightforward.

1. Download the ZIP file for your preferred version using one of the links above.
2. Extract the contents of the ZIP file anywhere on your PC.
3. Open the extracted folder.
4. Run `launchmod_nightmare.bat`.
5. Begin your nightmare.

Older versions of the Nightmare Seed may instead use `launchmod_rando.bat`.

It is recommended that you back up your existing Elden Ring save files before playing any mod.

---

## Legacy Troubleshooting & Known Issues — Version 1.7

> **IMPORTANT: VERSION 1.7 ONLY**
>
> The following troubleshooting instructions, known issues, and item recovery exceptions apply exclusively to Version 1.7 of the original Nightmare Seed.
>
> They do **NOT** apply to the Director's Cut, A Very Bad Dream: Director's Cut, or their Seamless Co-op variants.

This information is retained for players who choose to experience Version 1.7 of the original Nightmare Seed.

### Overlay Troubleshooting

If Version 1.7 is not launching, you may need to disable the overlay.

1. Open `config_eldenringrandomizer.toml`.
2. Locate the `external_dlls` section.
3. Remove the entry associated with the overlay.
4. Save the configuration file and attempt to launch the mod again.

Your configuration file should look like this:

```toml
[modengine]
debug = false
external_dlls = [

]

[extension.mod_loader]
enabled = true
loose_params = false
mods = [
    { enabled = true, name = "randomizer", path = "Nightmare v1" },
]
```

### Problematic Items

In Version 1.7, certain items may not consistently appear after defeating their associated encounters.

These items are intended to be obtainable. If you do not receive them after completing the corresponding encounter, you are permitted to spawn in the missing item.

| Intended Reward | Obtained After |
| --- | --- |
| Discarded Palace Key | Makar replacement |
| Somberstone Miner's Bell Bearing [3] | Fire Giant replacement |
| Somberstone Miner's Bell Bearing [5] | Loretta, Knight of the Haligtree replacement |

**Only spawn these items if you have completed the corresponding encounter and did not receive the intended reward.**

### Scadutree Fragment Safety Check

In Version 1.7, a safety check for missing Scadutree Fragments has been placed as the **Ailment Talisman** replacement at the **Abandoned Ailing Village**.

**Do not collect this safety check unless you were unable to obtain all 16 intended fragments.**

These exceptions exist exclusively for Version 1.7 to prevent unintended bugs from compromising otherwise legitimate runs. They are not intended to provide players with an advantage and do not carry over to any of the Director's Cut variants.

---

## Technical Support

If you encounter any issues while playing the Nightmare Seed, regardless of version, join the [IGNITE Discord](https://discord.gg/ignitesouls) for assistance from the community.

When reporting an issue, please include:

- The Nightmare Seed version you are playing.
- A description of the issue.
- Any relevant error messages.
- Screenshots or video footage, if applicable.

---

## Leaderboard & Run Submissions

Have you conquered the Nightmare Seed?

Want to earn your place on the leaderboard alongside the likes of Ginomachino?

The Nightmare Seed leaderboard recognizes players who have successfully completed the challenge and whose runs can be verified.

We acknowledge that there are players who have legitimately completed the Nightmare Seed without recording their runs. However, to maintain consistency and competitive integrity, only verifiable completions are included on the official leaderboard.

### Submission Requirements

To have your completion added to the leaderboard:

- Complete the Nightmare Seed without breaking any applicable rules.
- Provide VODs of your run for verification.
- Contact Shura directly or make a post in `#challenge-run-submissions` in the [IGNITE Discord](https://discord.gg/ignitesouls).
- Tag @Shura when submitting your run.

### Recommended Submission Format

**Player Name:**

**Nightmare Seed Version:**

**Blind or Non-Blind:**

**Total Deaths:**

**Completion Time:**

**VOD Links:**

For Seamless Co-op submissions, include the names and individual death counts of all participating players.

### Submission Review

All submissions are reviewed manually, and occasionally a submission may slip through the cracks.

If a week has passed since your submission and your name still hasn't appeared on the leaderboard, feel free to tag Shura again.

---

## Solo Leaderboard

The following players have endured and conquered the Nightmare Seed through verified runs.

The solo leaderboard is ordered by total deaths, from lowest to highest.

**Legend:**

- `*` — Director's Cut completion
- `^` — Non-Blind completion

| Rank | Player | Deaths | Approx. Time |
| ---: | --- | ---: | ---: |
| 1 | NekoCamiloV\*\^ | 223 | 29:29:04 |
| 2 | a.khapper\^ | 237 | 31:47:42 |
| 3 | Ginomachino | 240 | 34:35:23 |
| 4 | Cell\*\^ | 354 | 33:49:00 |
| 5 | Abisxoxo\*\^ | 411 | 25:44:14 |
| 6 | Eypomate\*\^ | 420 | 45:36:26 |
| 7 | PingouinDuTurfu\*\^ | 587 | 45:57:05 |
| 8 | itsbackx | 775 | 47:51:00 |
| 9 | SnoozyVibin\* | 792 | 64:57:46 |
| 10 | TheFrigidWolf\*\^ | 815 | 67:02:00 |
| 11 | Mannarage | 839 | 50:24:41 |
| 12 | Bender | 841 | 71:20:13 |
| 13 | Mast3rHax0r\* | 844 | 52:24:20 |
| 14 | NPT | 888 | 41:42:21 |
| 15 | Skumnut | 889 | 52:46:35 |
| 16 | Elymis | 908 | 38:00:00 |
| 17 | Strump | 937 | 30:50:46 |
| 18 | Rawlight | 937 | 49:15:34 |
| 19 | LilAggy\* | 941 | 50:26:32 |
| 20 | AzaZ | 966 | 47:29:15 |
| 21 | Zifirax | 974 | 57:53:51 |
| 22 | GingerGaming08 | 999 | 36:55:10 |
| 23 | RomainJacques | 1054 | 49:00:00 |
| 24 | SurgeSouls\* | 1082 | 77:07:32 |
| 25 | Cweaver\* | 1106 | 61:09:03 |
| 26 | beagleplays | 1117 | 60:43:00 |
| 27 | Mucky\* | 1125 | 66:27:58 |
| 28 | RattyRy | 1132 | 45:00:00 |
| 29 | Youwy | 1137 | 49:00:00 |
| 30 | Dinossindgeil\* | 1153 | 47:46:00 |
| 31 | b4ronyx | 1190 | 48:54:00 |
| 32 | HooZher | 1253 | 45:45:16 |
| 33 | Saidor | 1279 | 53:49:06 |
| 34 | Merl1n | 1306 | 41:39:06 |
| 35 | Vswed\* | 1333 | 115:52:02 |
| 36 | Riirex | 1448 | 60:51:15 |
| 37 | Ashasin7 | 1457 | 76:50:00 |
| 38 | JACK FROMSOFT* | 1518 | 89:52:31 |
| 39 | BlyFy\* | 1531 | 86:06:00 |
| 40 | iiALM7trf\* | 1685 | 94:38:07 |
| 41 | Lorian | 1702 | 59:48:07 |
| 42 | Yaaz\* | 1741 | 76:44:39 |
| 43 | TomahZz (TREU)\* | 1741 | 88:27:39 |
| 44 | Rony | 1834 | 85:00:00 |
| 45 | serfanoff\* | 1943 | 78:31:30 |
| 46 | sheesh\* | 1963 | 75:19:22 |
| 47 | Repaz\* | 1967 | 96:00:00 |
| 48 | Sushi\* | 2368 | 90:41:34 |
| 49 | ShowSomeMercy (TR)\* | 2417 | 122:44:32 |
| 50 | AvegaX\* | 2555 | 114:00:00 |
| 51 | Walferdia | 2624 | 104:40:00 |
| 52 | Hoschi\* | 2633 | 109:00:00 |
| 53 | MrDrRaven\* | 3127 | 106:06:50 |
| 54 | krokoboss\* | 3474 | 215:18:37 |
| 55 | sucukmitei669\* | 3949 | 187:44:16 |


---

## Seamless Co-op Leaderboard

For those who decided that suffering alone simply wasn't enough.

The cooperative leaderboard is ordered by combined deaths.

**Legend:**

- `*` — Director's Cut completion
- `^` — Non-Blind completion

| Rank | Players | Individual Deaths | Total Deaths | Approx. Time |
| ---: | --- | ---: | ---: | ---: |
| 1 | Walferdia & 53\* | 647 + 712 | 1359 | 53:22:36 |
| 2 | beagleplays & itsbackx\* | 785 + 752 | 1537 | 64:15:36 |
| 3 | BluVery & MsSteak\* | 1031 + 1167 | 2198 | 56:12:15 |
| 4 | VasilevMax\* & Pancake\* | 1202 + 1363 | 2565 | 75:14:11 |

---

## Credits

The Nightmare Seed would not have been possible without the work, creativity, and dedication of its contributors and the Elden Ring modding community.

### Design & Development

| Contributor | Contribution |
| --- | --- |
| [Nexus](https://www.twitch.tv/nexusupnext) | Design |
| [Shura](https://www.twitch.tv/itsshura) | Design |
| [Psiphicode](https://www.twitch.tv/psiphicode) | Event scripting |
| Loeless Shade | Run testing |
| Saytari | Run testing |

### Mods Used

Special thanks to the creators of the following mods:

- [The Fifth Matt's Item and Enemy Randomizer](https://www.nexusmods.com/eldenring/mods/428)
- [Unalloyed Malenia](https://www.nexusmods.com/eldenring/mods/4253)
- [Rellana Overhaul](https://www.nexusmods.com/eldenring/mods/7113)
- [Godfrey Overhaul](https://www.nexusmods.com/eldenring/mods/7198)

### The Community

Thank you to everyone who has played, streamed, tested, supported, and endured the Nightmare Seed.
---

## Join the Community

Whether you're beginning your first attempt, looking for assistance, sharing your suffering, or submitting your completion, you're welcome to join us.

**[Join the IGNITE Discord](https://discord.gg/ignitesouls)**

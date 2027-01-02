# Universal CPU Overhaul

> [!WARNING]
> **Rogue Duelist Expanded includes Universal CPU Overhaul and enables it by default. Do not load both mods together.** If you use Rogue Duelist Expanded, disable the standalone CPU mod in Mods and restart the game.

Standalone CPU improvements for Yu-Gi-Oh! Rogue Duelist. For use with vanilla and third-party duelists. Use this download only if you play without Rogue Duelist Expanded.

[Download v1.1.26](https://github.com/tKwNw/Rogue-Duelist-CPU-Overhaul/releases/download/v1.1.26/Rogue_Duelist_Universal_CPU_Overhaul_1.1.26.zip) · [Release notes](https://github.com/tKwNw/Rogue-Duelist-CPU-Overhaul/releases/tag/v1.1.26) · [VirusTotal hash lookup](https://www.virustotal.com/gui/file/17641d034a1a4235dafc2b26a22f4d17e906b6e5f04e5824d891c49442261d7c/detection) · [Changelog](#changelog)

For Rogue Duelist 0.2.75.

<details>
<summary>SHA-256 for Rogue_Duelist_Universal_CPU_Overhaul_1.1.26.zip</summary>

`17641d034a1a4235dafc2b26a22f4d17e906b6e5f04e5824d891c49442261d7c`

</details>

## Which mod should I use?

| Mod | When to use it |
| --- | --- |
| [Rogue Duelist Expanded](https://github.com/tKwNw/Rogue-Duelist-Expanded) | Add eras, campaign content, relics, shop settings and optional CPU improvements. |
| [Universal CPU Overhaul](https://github.com/tKwNw/Rogue-Duelist-CPU-Overhaul) | Improve opponent decisions when playing without Rogue Duelist Expanded. |
| [Ultimate Mod Compatibility](https://github.com/tKwNw/Rogue-Duelist-Ultimate-Mod-Compatibility) | Review conflicts, choose priorities and manage mod load order. |

## How it works

Use this standalone version to change how vanilla and compatible custom opponents play without installing the era collection. It works with the cards already available to each duelist and respects custom controllers and CPU hints.

- Plans summons and preserves materials for follow-up plays.
- Weighs removal targets, defensive responses, battle outcomes and the risk of running out of cards.
- Improves optional effect timing, revival choices and relic decisions.

It does not edit deck lists or add new cards. Rogue Duelist Expanded players already have this feature.

## Install from GitHub

1. Back up your saves between runs.
2. Open **Mods** and paste the repository address below.
3. Choose **Install from link**. Review the mod details and choose **Trust and install** if you trust the code.
4. Enable the mod and restart the game. Choose **Start modded** again.

```text
https://github.com/tKwNw/Rogue-Duelist-CPU-Overhaul
```

For manual installation, download the mod ZIP attached to a release and open it through **Mods → Install a mod…**. Leave it zipped. GitHub's source code archives do not contain the mod.

## Updates

If you installed an older ZIP without GitHub updates, install the current release once using the steps above. In **Mods**, turn on **Update automatically** to opt in. The game may ask you to trust changed code again. Restart after updating.

For Tag Duels, both players should use the same game version, mod versions, load order and options.

## Changelog

Release history from the bundled mod manifests, newest first within each mod.

### Universal CPU Overhaul

#### 1.1.26 · 2027-01-02

- The CPU saves direct attacks for monsters that can deal battle damage and makes better use of combat relics.
- The CPU now plans Gimmick Puppet Xyz Summons, chooses better Frog plays and uses the new ZEXAL relics.

#### 1.1.25 · 2027-01-01

- Millennium Puzzlebox now plans each duel around your current Main and Extra Decks, including cards acquired during a run.
- Improved Pendulum Summoning for both CPUs. Millennium Puzzlebox uses removal Spells more effectively and avoids futile direct attacks against Tornado Wall.

#### 1.1.24 · 2027-01-01

- The CPU makes better use of relics, combos and Pendulum Summons when it plays your deck. It also avoids spending your last LP to activate a Spell under Spell Jammer.
- Fixed endless dice rolls and coin tosses with Divine Gambler on both CPU sides. The CPU also handles forced placements in an Extra Monster Zone.

#### 1.1.23 · 2026-12-30

- The CPU avoids lethal reflected damage and looks for safer attacks against face-up defenders.
- Battle decisions now account for column bonuses, battle protection and the ATK bonus Dragoncaller Magician grants to a summoned monster.

#### 1.1.22 · 2026-12-26

- The CPU is more likely to Set a weak monster or choose Defense Position when a stronger attacker threatens it. It still considers attacks, effects and summon combos.
- The CPU makes better use of Xyz Summons, monster effects and Spells before ending its turn with a vulnerable monster in Attack Position.

#### 1.1.21 · 2026-12-26

- The CPU now uses Splash Mage’s revival effect before a Link Summon when possible and avoids using Perfectron Hydradrive Dragon as material for weaker Link Monsters.

#### 1.1.20 · 2026-12-24

untested, might be scuffed

Fixes a startup error that prevented Universal CPU Overhaul from loading on Android in Rogue Duelist 0.2.67.

#### 1.1.19 · 2026-12-24

untested, might be scuffed

Restores CPU Overhaul on desktop and itch.io in Rogue Duelist 0.2.67. When possible, the CPU now Special Summons Superheavy Samurai Big Waraji from the hand instead of Normal Summoning or Setting it.

#### 1.1.18 · 2026-12-22

- Improved attack and battle position decisions when visible effects change ATK or DEF during combat.
- The CPU now distinguishes damage prevention from protection against destruction and takes account of effects that block responses during battle.

#### 1.1.17 · 2026-12-21

- Fixed a CPU loop when Galaxy Trance summons Galaxy-Eyes Photon Dragon with its effects negated. Other available Chain choices remain selectable.
- Improved Crystal Slipstream decisions when exchanging a weak Tuner can preserve a stronger Normal Summon.
- Fixed Xyz Material selection and guarded against unsupported Chain queries during effect resolution.

All-in-One already includes CPU improvements. Use this standalone mod if you play without All-in-One.

#### 1.1.16 · 2026-12-20

- The CPU checks for an opposing target before using Predaplant Chimerafflesia’s banishing effect and prioritizes stronger opposing monsters.
- The CPU avoids wasting Crystal Raigeki, Mektimed Blast and Infernity Break on Elemental HERO Wildheart or Tenkabito Shien while their Trap immunity is active. It can still target other vulnerable cards.

#### 1.1.15 · 2026-12-18

- Improved defensive effect timing, threat recognition and combo sequencing to match All-in-One 2.1.5.
- The CPU now considers protection effects such as Lyrilusc - Assembled Nightingale when facing lethal damage or threats to valuable monsters.
- Improved target selection, combat decisions and combo sequencing for strategies including Infernity, Sunavalon, Tindangle, Timelord and Crystal Beast.

#### 1.1.14 · 2026-12-17

- Install from the GitHub repository link once. You can then turn on automatic updates in Mods.

#### 1.1.13 · 2026-12-16

- Improved combo planning, material selection, optional effects, relic decisions and play against Maiden in Love. Uses cards already available in the duel.

#### 1.1.12 · 2026-12-15

- Prefer the Normal Summon option for Simoon and use an available Gale Special Summon before passing with Simoon.

#### 1.1.11 · 2026-12-15

- CPU Overhaul VII improves battle decisions, removal priorities and deck-out awareness.

#### 1.1.10 · 2026-12-14

- CPU Overhaul VI improves finishing plays, defensive reactions, summoning, revival, effect targeting and battle positions. Includes the Neos fixes.
- Optional for vanilla and compatible third-party opponents. Keeps custom CPU controllers and card hints.

#### 1.1.9 · 2026-12-14

- CPU Overhaul V improves battle positioning, effect-based attacks and recognition of lethal counterdamage.
- Yubel can stay in Attack Position or use Limit Reverse to evolve. Supported Superheavy Samurai can use DEF when attacking.
- Works with vanilla and third-party opponents. Disable Optional Vanilla CPU or Universal CPU 1.1.6 first. Update Universal 1.1.7 or 1.1.8 in place.

#### 1.1.8 · 2026-12-14

- CPU Overhaul IV improves defensive responses, Timelord decisions, Fusion materials and recovery after repeated passes.
- Works with vanilla and third-party opponents. Disable Optional Vanilla CPU or Universal CPU 1.1.6 first. Update Universal 1.1.7 in place.

#### 1.1.7 · 2026-12-14

- New package ID. Disable or remove Optional Vanilla CPU 1.1.5 or Universal CPU 1.1.6 before enabling this version.
- Extends the optional vanilla CPU to custom opponents.
- Supports reservations for mod authors, respects cpu.json instructions, and skips built-in era AI.

#### 1.1.5 · 2026-12-14

- Optional CPU Overhaul III for vanilla opponents. Works independently. No changes to decks or starting resources.

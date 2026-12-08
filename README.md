# Phosphor

A theme for the dashboard of [rpg-engine](https://github.com/stefanocaronia/rpg-engine), for any game system: by night the phosphor of a terminal on black, by day the paper of a company manual and of carbon forms. Titles in a condensed face and capitals, the story in a terminal's monospaced type, the grid of a net drawn in wire at the head of the page. Light and dark, both checked for contrast by the engine.

![Phosphor on the dashboard, by day](preview-light.png)

![Phosphor on the dashboard, by night, in its green](preview-dark.png)

| | Light | Dark (Green) |
|---|---|---|
| Page | `#e9e7df` paper | `#040806` black |
| Text | `#1b1d24` ink | `#c6e2ce` pale phosphor |
| Accent | `#2b3889` carbon blue | `#4cf08a` phosphor |
| Strong | `#874300` rust | `#6dffa0` bright phosphor |

## Its colours

The night comes in three phosphors, which you choose in **Settings › Dashboard › Colours**, under the theme: **Green**, the theme as written; **Amber**, toward its orange on a cold black; **Blue-white**, an office monitor's cold light. Each is one phosphor alone: what counts, the main action, the dice, your turn, is its fullest and brightest tone, lit, not another hue; danger keeps its red, friends their own colour. The day is one, whatever the variant: paper, and the blue of the carbon.

## Its shapes

Cards with a cut corner, a register mark and a dotted grain; cut buttons and square tabs; bars and marks slanted; sharp shadows; round portraits in a thin frame; maps as an office floor plan by day and a terminal's schematic by night, in the variant's phosphor. By night the titles and the big numbers glow a little, as a screen does. The glow and your turn's lit frame come from its own style sheet, `style.css`. Needs rpg-engine 0.45 or later.

## Install

- In the dashboard: **Packages › Add**, paste `https://github.com/stefanocaronia/rpg-engine-theme-phosphor`, or find it in the catalog under Themes.
- Or from a terminal: `rpg package install https://github.com/stefanocaronia/rpg-engine-theme-phosphor`.

Then choose it in **Settings › Dashboard › Theme**, and its colours in **Settings › Dashboard › Colours**. It is installed for every campaign on this computer; `rpg package uninstall phosphor` takes it away.

## Working on it

The dashboard reads the theme from your own folder and shows each change as you save it.

1. Clone it wherever you like: `git clone https://github.com/stefanocaronia/rpg-engine-theme-phosphor`.
2. Link it, from any folder: `rpg package install <the folder you cloned> --link`. It takes the place of the Phosphor installed.
3. Open the dashboard of any campaign on this computer and choose Phosphor in **Settings › Dashboard › Theme**.
4. Change `theme.yaml`, `style.css` and the pictures in `icons/` and `images/`: the page follows in a few seconds.

The net at the head and the page's grid are drawn without colours of their own, in `currentColor` and, for the one box of the net that is not as the others, `var(--ink-2)`: each mode and variant gives them its inks (`page-ink`, `head-ink`, `head-ink-2`), so a new variant needs only colours.

When a change fails a check, such as two colours that do not read on each other, the page goes back to its own look until it is fixed: `rpg package list`, or the dashboard's Packages page, says what is wrong and which colour would do. What each value changes is in rpg-engine's [game-systems.md](https://github.com/stefanocaronia/rpg-engine/blob/main/docs/game-systems.md#theme) and [dashboard-style.md](https://github.com/stefanocaronia/rpg-engine/blob/main/docs/dashboard-style.md#the-games-style).

`rpg package uninstall phosphor` takes the link away, never your folder; install it again from GitHub to go back to the published one.

For a theme of your own, `rpg package new "My theme"` makes one to start from, in the folder where you write it, already linked.

## Fonts

| Face | Used for | Licence |
|---|---|---|
| [Saira Condensed](https://github.com/Omnibus-Type/Saira), the Saira Project Authors | titles, numbers | SIL Open Font License 1.1, `fonts/OFL-Saira.txt` |
| [IBM Plex Sans](https://github.com/IBM/plex), IBM | text | SIL Open Font License 1.1, `fonts/OFL-IBMPlex.txt` |
| [IBM Plex Mono](https://github.com/IBM/plex), IBM | story | SIL Open Font License 1.1, `fonts/OFL-IBMPlex.txt` |

All come unchanged.

## Licence

The theme, `theme.yaml`, `style.css`, `icons/` and `images/`, is © 2026 Stefano Caronia under [CC BY 4.0](LICENSE). The fonts stay under their own SIL Open Font License, beside them.

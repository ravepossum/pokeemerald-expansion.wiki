# RavePossum's Pokeemerald Expansion Feature Branches

This is a feature branch repo for [RHH's pokeemerald-expansion](https://github.com/rh-hideout/pokeemerald-expansion) based on [pret's](https://pret.github.io/) pokeemerald decomp.

These are all currently up-to-date with pokeemerald-expansion version 1.9.0. I would highly **highly** recommend making sure you're up-to-date before pulling.

Please credit me and any other creators listed if you use any of these branches. Also, please reach out to me on discord @ravepossum if you find any bugs with them.

## Install instructions for any branch:

With a clean working directory, run the following commands:
```bash
git remote add ravepossum https://github.com/ravepossum/pokeemerald-expansion.git
git pull ravepossum <branch name goes here>
```

Then sort out any merge conflicts and commit the merge.

# Branches

## bw_summary_screen_expansion
- [Branch link](https://github.com/ravepossum/pokeemerald-expansion/tree/bw_summary_screen_expansion)

![newbwss1](https://github.com/user-attachments/assets/e1144b28-977c-4fc7-b8a0-4e27fc4c0d7f)
![newbwss2](https://github.com/user-attachments/assets/6e564a90-19dd-4804-9846-9d2b2bd1dc24)
![newbwss3](https://github.com/user-attachments/assets/69de7298-f9f6-4096-924d-c0260c746fe3)

- This is only for pokeemerald-expansion - [please go here for the vanilla pokeemerald version.](https://github.com/ravepossum/pokeemerald/tree/bw_summary_screen)

- This is a demake of the summary screen from Gen 5. It is based heavily on the work of [Againsts's classic binary resource](https://www.pokecommunity.com/threads/fr-bw-summary-screen.399121/) for FRLG and uses most of its tiles with a few extra Emerald-specific ones I've created. 
- It features configs in `include/bw_summary_screen.h` for things like:
    - Auto-formatting move descriptions
    - Nature colors and arrows
    - PSS icons
    - Showing IV/EVs
    - Showing stat grades
    - Decapitalization
    - Showing an icon to indicate friendship level
    - Scrolling animated background
    - Alpha blending UI
    - Mon idle animations
    - Mon shadows
- NOTE: This completely replaces the file used by the summary screen, so you will no longer receive updates to the summary screen from pokeemerald-expansion. I plan to keep this branch up-to-date with expansion but I cannot promise it will be updated in a particular timeframe. Additionally, I will *only* be supporting the master branch of expansion for this - not upcoming.
- I have refactored the graphics and this is now on the "V2" of sorts. If you prefer the old look, it still exists under the `bw_summary_screen_old` branch. This is the only branch I will support going forward.
- I plan to continue to work on this to add a few more things like support for longer move descriptions and support for displaying hidden power.
- Credits:
    - Againsts (tiles)
    - Sphericalice (grade sprites)
    - Vexx (auto-format code)
    - Buffelsaft (IV/EV code)
    - Dizzyegg (nature color code)
    - Zeturic (wrapping summary screen)
    - Greenphx9 (referencing code in their pokefirered version)
    - Skeli (graphic for heart indicator based on Unbound's)
    - Zatsu (Tera type icons)
    - Lhea (status icons)

## hgss_battle_ui_expansion
- [Branch link](https://github.com/ravepossum/pokeemerald-expansion/tree/hgss_battle_ui_expansion)

![hgss_battle_ui](https://github.com/user-attachments/assets/d264d5eb-8dee-463d-b8cf-8c1f05b1eded)

- This is a demake of HGSS's battle UI.
- Single, double, and safari battles are all implemented.
- All of the battle gimmicks in pokeemerald-expansion are implemented.

## hgss_dex_darkest_mode
- [Branch link](https://github.com/ravepossum/pokeemerald-expansion/tree/hgss_dex_darkest_mode)

![Darkest mode screenshot](https://github.com/ravepossum/pokeemerald-expansion/assets/145081120/1bbeb9cc-9bda-4a42-bf42-557822601d5d)

- This adds a *darkest* mode to the HGSS Pokedex and refactors the color modes of the HGSS dex to make it a bit easier to add new color schemes.
- Simply pull the branch and change HGSS_COLOR_MODE to select the color you want. You could make it an in-game option pretty easily too.

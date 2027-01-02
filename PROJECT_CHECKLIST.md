# Hoenn 550-Pokemon Project Checklist

## To Do

- [ ] Skip the forced clock-setting step in the opening sequence and grant the Running Shoes at the start, while preserving story progression.
- [ ] Add an option to skip Wally's Pokemon-catching tutorial.
- [ ] Verify in-game that Birch's National Mode explanation displays two lines before each prompt.
- [ ] Audit how each selected non-Legendary/Mythical Pokemon can be obtained; identify any gaps.
- [ ] Restrict wild encounters to the selected roster and distribute available Pokemon through the game in route order.
- [ ] Update the remaining non-rival trainer teams outside the Gym Leaders, Elite Four, and Champion Wallace to use only Pokemon from the selected roster.
- [ ] Rebalance wild encounter and remaining trainer levels to fit the agreed curve, including progress between major battles.
- [ ] Add a special quest or event for each included Legendary/Mythical Pokemon; these are exempt from normal obtainability.
- [ ] Test changes in stages with save checkpoints, then do a full progression check for Pokedex entries, availability, levels, trainer teams, and quests.

## Project Notes

- The current game-code changes target Emerald. FireRed and LeafGreen starter choices are unchanged.
- The 550-Pokemon roster is the source of truth for future Pokedex, encounter, and trainer-team changes.
- The roster selection intentionally includes seven additional Legendary/Mythical Pokemon from Generation 7 or earlier.
- Working highest-level Pokemon targets for Gym Leaders 1-8: about 18, 25, 32, 39, 46, 54, 63, and 71; Elite Four: about 76-82; Champion Wallace: about 85. These are planning targets and may be adjusted after playtesting.
- Tate & Liza rematch aces target levels 71, 75, 80, and 84; Juan's target levels are 76, 79, 82, and 84. Each of their battle versions should have six distinct roster Pokemon.
- The opening clock-setting scene currently advances the intro state through the room, clock, and TV sequence; the Running Shoes are currently granted later by Mom after Birch's rescue. The `FLAG_SET_WALL_CLOCK` check appears confined to the clock scene and has no other direct script references.

## Completed

- [x] Curate a 550-Pokemon roster with complete evolutionary families, including every Generation 3 Pokemon.
- [x] Save the roster in `pokemon_selection_550.xlsx` and the starter-triangle options in `starter_triangle_options.xlsx`.
- [x] Change the Emerald starters to Sandile, Rolycoly, and Frigibax; leave FireRed/LeafGreen starters unchanged.
- [x] Confirm all three starter evolutionary lines are in the 550-Pokemon roster.
- [x] Update Brendan/May's starter-counter teams throughout the story, using each rival Pokemon's level and the repository's evolution levels.
- [x] Update all Gym Leader, Elite Four, and Champion Wallace teams to use distinct Pokemon from the selected roster, realistic evolution stages, balanced levels, and a unique highest-level ace.
- [x] Give Tate & Liza and Juan six distinct roster Pokemon in each battle version and set their rematch ace levels to the agreed targets.
- [x] Set the National Pokedex to unlock when Birch gives the Pokedex and list the 550 selected Pokemon in National Dex order, hiding unseen details.
- [x] Agree on working level-curve milestones, with the Elite Four reaching roughly level 80 and higher-level postgame Champion target.
- [x] Build the Emerald ROM successfully with `make -j4`.
- [x] Confirm in-game that the new starters appear and the Route 103 rival team uses the expected counter-pick.
- [x] Confirm in-game that the National Pokedex records seen starters and early-route Pokemon.

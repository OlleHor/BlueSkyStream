# Hoenn 550-Pokemon Project Checklist

## Completed

- [x] Curate a 550-Pokemon roster with complete evolutionary families, including every Generation 3 Pokemon.
- [x] Save the roster in `pokemon_selection_550.xlsx` and the starter-triangle options in `starter_triangle_options.xlsx`.
- [x] Change the Emerald starters to Sandile, Rolycoly, and Frigibax; leave FireRed/LeafGreen starters unchanged.
- [x] Confirm all three starter evolutionary lines are in the 550-Pokemon roster.
- [x] Update Brendan/May's starter-counter teams throughout the story, using each rival Pokemon's level and the repository's evolution levels.
- [x] Build the Emerald ROM successfully with `make -j4`.
- [x] Confirm in-game that the new starters appear and the Route 103 rival team uses the expected counter-pick.

## To Do

- [ ] Limit the in-game National Pokedex to the 550 selected Pokemon, ordered by National Pokedex number.
- [ ] Restrict wild encounter data to Pokemon from the selected roster.
- [ ] Make every non-Legendary/Mythical Pokemon in the roster obtainable through wild encounters, evolution, NPC trades, or another suitable method.
- [ ] Update all non-rival trainer teams, including Gym Leaders and the Elite Four, to use only Pokemon from the selected roster.
- [ ] Research and agree on a full-game level curve, accounting for slow-evolving Pokemon (especially from Generation 5); level 80 for the Elite Four is a provisional goal.
- [ ] Rebalance wild-area levels and all trainer levels, including Gym Leaders and the Elite Four, to match the approved curve.
- [ ] Add a special quest or event for each included Legendary/Mythical Pokemon; these are exempt from normal obtainability.
- [ ] Test the updated Pokedex, encounters, availability, and trainer teams in-game.

## Project Notes

- The current game-code changes target Emerald. FireRed and LeafGreen starter choices are unchanged.
- The 550-Pokemon roster is the source of truth for future Pokedex, encounter, and trainer-team changes.
- The roster selection intentionally includes seven additional Legendary/Mythical Pokemon from Generation 7 or earlier.

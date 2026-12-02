# Opening Hand Odds (Pokémon TCG Pocket)

A calculator that estimates how likely you are to have the cards you need by the end of turn 1 and turn 2 in Pokémon TCG Pocket. It runs **300,000 simulated games** in your browser (a Monte Carlo simulation) and reports how often your conditions are met.

> Fan-made and unofficial. Not affiliated with or endorsed by Nintendo, The Pokémon Company, Creatures or GAME FREAK. Pokémon names are trademarks of their respective owners. Free to use, no data collected.

**Card database:** about 1,400 cards (every set up to Dual Fusion, C1) are built in. Type a card name and pick it from the list to fill in its type, stage, evolves-from, HP, element and Mega ex flag.

---

## How to use it

### 1. Enter your search and switch cards
In **Search and switch cards**, set how many copies (0, 1 or 2) you run of each card the simulation can play:

| Card | Type | What the simulation does |
|---|---|---|
| Poké Ball | Item | Puts a random Basic Pokémon from your deck into your hand |
| Pokémon Communication | Item | Swaps a Pokémon in your hand for a random Pokémon in your deck |
| Rare Candy | Item | Held in hand (counts toward targets, never played) |
| Professor's Research | Supporter | Draw 2 cards |
| Serena | Supporter | Puts a random Mega Evolution Pokémon ex from your deck into your hand |
| Serena's Choice | Supporter | Look at the top 3 cards of your deck, take 1 |
| May | Supporter | Puts 2 random Pokémon from your deck into your hand, then shuffles 2 Pokémon from your hand back |
| Copycat | Supporter | Shuffle your hand into your deck, draw as many cards as your opponent has in hand |
| Juliana | Supporter | Puts a random Stage 2 Pokémon from your deck into your hand |
| Wallace | Supporter | Evolves one of your Water Pokémon in play (50 HP or less) with a random Water Pokémon from your deck that evolves from it |
| X Speed | Item | Active's Retreat Cost 1 less this turn (played only to retreat) |
| Leaf | Supporter | Active's Retreat Cost 2 less this turn (played only to retreat) |
| Skyla | Supporter | Switches an Active Stage 1 Pokémon with a Benched Pokémon |
| Rising Star | Supporter | Switches the Active with a Benched Pokémon, if you have 3 or more Pokémon types in play |
| Peculiar Plaza | Stadium | Psychic Pokémon's Retreat Cost 2 less (played only to retreat) |
| Inflatable Boat | Tool | Water Pokémon's Retreat Cost 1 less (attached only to retreat) |
| Small Balloon | Tool | Basic Pokémon's Retreat Cost 1 less (attached only to retreat) |
| Big Air Balloon | Tool | Stage 2 Pokémon has no Retreat Cost (attached only to retreat) |

### 2. Enter the rest of the deck
In **Rest of the deck**, add every other card: start typing its name, pick it from the list, and set the copies. Its **type, stage, what it evolves from, HP, element and Retreat Cost come from the card database** and are shown as a summary.

- **Versions:** when a card has been printed with different stats (HP, Retreat Cost and so on) across sets, a version list appears, labelled with the stats and sets. The newest is selected first; pick the one you play. Reprints with identical stats count as one version.
- **Split versions:** to run one copy each of two versions, add the card twice with 1 copy each and pick a different version in each row. Targets, evolution and the 2-copy limit treat both as the same card; each copy keeps its own stats (for example its Retreat Cost when it is the Active).
- **Edit** lets you change anything else by hand. **Use database values** undoes that.
- A card that isn't in the database (for example from a set newer than the snapshot) shows a red note and the fields to fill in by hand.
- If you type one of the search and switch cards here, it gets its effect. Just don't also list it in that table.
- The counter turns red until the deck is exactly **20 cards**. Each name holds at most 2 copies in total.

### 3. Set the hand and board you want
In **Hand and board you want**, fill in any of these fields. All are optional, but at least one must be set:

| Field | Met when |
|---|---|
| **Stadium** | That Stadium is in play |
| **Active Pokémon** | That Pokémon is your Active (top card) |
| **Bench Pokémon** (up to 3) | Each listed Pokémon is on your Bench (top card); the same name twice needs two of them |
| **In hand** (up to 3) | Each listed card is in your hand; these cards are kept, never played |

The state is checked at the **end of turn 1, before any turn-end Ability resolves**, and at the **end of turn 2**.

### 4. (Optional) Set Copycat's opponent hand size
Enter your opponent's hand size when you play Copycat, going 1st and going 2nd. The default is 4.

### 5. Run
Click **Run 300,000 games**. Results:

- **Four headline numbers:** chance of reaching the whole target state by turn 1 and by turn 2, going 1st and going 2nd.
- **Where turn-1 hits come from:** how many hits come from the opening 6 cards, from items, and from the Supporter, plus misses.
- **Supporter that completed the target:** how often each Supporter was the missing piece.
- **Most likely way to get there:** the most common sequence among the games that reached the target, by end of turn 1 and turn 2. It shows where each piece came from (guaranteed Basic, opening hand, a turn's draw, Poké Ball, a Supporter), how it evolved (from hand, Rare Candy, Wallace) and how the Active switched in. The next two most common sequences are folded underneath.
- **Suggest a swap:** tries every one-card swap (remove 1 copy of a card in the deck; add 1 copy of a search or switch card, or a second copy of a card you run at 1), screens each with 5,000 games, rechecks the best six with 100,000 and lists those that improve your chosen turn by more than 0.3 points, for the turn order selected. **Apply** makes the swap and reruns. Each swap is also compared with adding a card that does nothing: if the gain comes only from cutting a card (for example an extra Basic that crowds out the guaranteed Basic you want), it says so and offers **Remove**, leaving an empty row for a card of your choice. It only measures this target, so ignore swaps that cut cards your deck needs for other reasons.
- **Compare deck versions:** pin a result as the baseline, change your list, run again, and see the difference in percentage points under each number.

### 6. Step-by-step tree
The **Step-by-step tree** tab shows how the games split at each step: Active, opening 6 cards, items, Supporter, then turn 2. Each box shows its share of all games and its share of the step above. Red boxes are hits; dashed boxes are misses.

Your deck and targets are saved in your own browser only. Other visitors see their own lists.

---

## Assumptions

### Game rules
1. **Deck:** exactly 20 cards, at most 2 copies of any card name.
2. **Opening hand:** the game puts **one random Basic Pokémon from your deck** into your opening hand first, then deals **4 more cards at random** from the remaining 19.
3. **Starting Active:** the guaranteed Basic from rule 2 starts as your Active.
3a. **Retreating:** if the starting Active is not on your Active target's evolution line, it can retreat **once per turn**, but only when its Retreat Cost can be brought to **0**. That means a 0-cost Pokémon, or reductions from X Speed, Leaf, Peculiar Plaza (Psychic), Inflatable Boat (Water), Small Balloon (Basic) or Big Air Balloon (Stage 2). **Energy:** one Energy is attached to the Active each turn, **from turn 1 when going 2nd and from turn 2 when going 1st**, and can be discarded to pay the Retreat Cost. Energy builds up if it isn't used: going 2nd, a 2-cost Pokémon can retreat on turn 2 with no cards. Skyla and Rising Star switch without retreating. The Benched Pokémon furthest along the target's line is switched in, and evolving can happen before or after the switch.
4. **Both players draw on turn 1.** You see 6 cards by your first action on turn 1 and 7 by turn 2, before any search.
5. **Turn order affects Copycat** (the opponent's hand size) **and Energy for retreating** (rule 3a). With neither in play, the going 1st and going 2nd results come from one run.
6. **One Supporter per turn.** Items have no limit.
7. **Board limit:** Active plus 3 Bench, so 4 Basics in play at most.
8. **Evolution:** no evolving on turn 1, except through Wallace, which can evolve on turn 1. On turn 2, a Pokémon in play since turn 1 can evolve once from hand: Stage 1 on Basic, Stage 2 on Stage 1, or Basic straight to Stage 2 with Rare Candy. A Pokémon put into play on turn 2 cannot evolve that turn. Only Pokémon heading toward an Active or Bench target are evolved.
8a. **Stadium:** a target Stadium is played as soon as it is in hand.

### How the simulated player plays
9. **Bench placement:** Basics needed for Bench targets are benched first. Other Basics are benched only while spare slots remain after keeping one slot for each unmet Bench target. Cards listed under In hand are never played.
10. **Poké Ball is always played** as soon as it is in hand, unless it is listed under In hand.
11. **Pokémon Communication** is played only when all three are true: a target is still unmet, you hold a Pokémon that no target needs, and the deck still has a Pokémon you need.
12. **Rare Candy** is played only on turn 2, to evolve a Basic straight into a Stage 2 target. **Retreat Tools, X Speed and Peculiar Plaza** are used only when, together, they bring the Retreat Cost to 0 so the right Pokémon can switch in. Other Tools are never played.
13. **Supporter choice:** each turn, if the targets are not yet met after items, the simulation plays the Supporter most likely to make progress. It estimates this from the cards left in the deck, **never from cards it hasn't drawn yet**:
    - Professor's Research / Serena's Choice: chance that the cards drawn or seen include something useful (a needed card, or a Poké Ball or Communication that could find one).
    - Serena / Juliana: share of Mega ex / Stage 2 cards left in the deck that you need.
    - May: chance that at least one of the 2 random Pokémon is needed.
    - Copycat: considered only if your hand holds nothing the target needs; then the chance the new draw contains something useful.
    - Wallace: share of eligible Water evolutions left in the deck that you need.
    - Leaf, Skyla, Rising Star: chosen when the right Pokémon is already on the Bench and that card makes the switch possible.
14. **Serena's Choice** takes a needed card if one is in the top 3, otherwise a Poké Ball or Communication, otherwise any card.
15. **May** shuffles back Pokémon you don't need first. It returns a needed one only if nothing else is in hand.
16. **Copycat** shuffles back your whole remaining hand. Basics already in play and Poké Balls already used are no longer in hand.
17. **Each turn:** draw, play the Stadium, bench Basics, evolve (turn 2), items, a Supporter if the target is still unmet, then items and evolving again.

### Accuracy
18. With 300,000 games the margin of error is about **±0.2 percentage points** (95% confidence, worst case), and about ±0.25 points when comparing two versions.
19. The simulation was checked against exact calculations on simple decks and matched within that margin.
20. The bigger uncertainty is the play rules above, not the number of games. A human player may sequence differently, especially with Copycat, May and Communication.

---

### Card data
21. Stage, evolves-from, HP, element, Retreat Cost and ex/Mega flags come from the card database, for the version you pick (newest by default).
21a. Cards are matched by **name**, the same way the 2-copy limit works. A name can be split across two versions (1 copy each); each copy keeps its own stats.
22. Fossil cards are Items. They are not counted as Basic Pokémon for the opening hand or for Poké Ball.
23. The database is a snapshot. Cards released after Dual Fusion (C1) are not in the list yet, but you can still add them by hand.

## Known limitations
- Abilities (including turn-end and retreat-related Abilities), attacks, Lyra, coin flips and any effect not listed above are not modelled.
- Cards whose effects are not modelled (Sabrina, Cyrus, Giovanni, Red Card, Tools and so on) take up deck slots but are never played.
- Wallace's behaviour follows its published card text; check it against your in-game card.
- The opponent is not simulated, apart from the hand-size setting for Copycat.

## Credits and licence
- Card data: [chase-mew/pokemon-tcg-pocket-cards](https://github.com/chase-mew/pokemon-tcg-pocket-cards) (AGPL-3.0-or-later), taken from the bundled snapshot in [Spibane/PackProphet](https://github.com/Spibane/PackProphet). The data originally comes from [Limitless TCG](https://pocket.limitlesstcg.com/cards). Only names, card category, stage, evolves-from, HP, element, Retreat Cost and ex/Mega flags are included; no card text or artwork.
- Because the card data is AGPL-3.0-or-later, this calculator is released under the **GNU Affero General Public License v3.0 or later**. See [LICENSE](LICENSE). You may use, change and share it, provided any version you publish keeps the same licence and makes its source available.

## Running it yourself
It's a single file, `index.html`, with no build step and no server. Open it in any modern browser, or host it on any static host such as GitHub Pages. The only outside resource is the Archivo font from Google Fonts; without it the page falls back to a system font.

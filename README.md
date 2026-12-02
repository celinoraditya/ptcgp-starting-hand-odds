# Opening Hand Odds (Pokémon TCG Pocket)

A calculator that estimates how likely you are to have the cards you need by the end of turn 1 and turn 2 in Pokémon TCG Pocket. It runs **300,000 simulated games** in your browser (a Monte Carlo simulation) and reports how often your conditions are met.

> Fan-made and unofficial. Not affiliated with or endorsed by Nintendo, The Pokémon Company, Creatures or GAME FREAK. Pokémon names are trademarks of their respective owners. Free to use, no data collected.

---

## How to use it

### 1. Enter your turn-1 search cards
In **Turn-1 search cards**, set how many copies (0, 1 or 2) you run of each card the simulation can play:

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

### 2. Enter the rest of the deck
In **Rest of the deck**, add every other card with its name, copies and type:

- **Pokémon** need their stage (Basic, Stage 1, Stage 2).
- **Mega ex**: tick it for any Mega Evolution Pokémon ex (Serena looks for these). A Mega ex with no pre-evolution, like Mega Mewtwo ex, should be set to **Basic**.
- **Evolves from**, **HP** and **Water** matter only for Wallace.
- **Items, Tools, Supporters and Other** cards without a listed effect are held in hand and never played. Set filler cards to **Other**, not Basic. A filler card left as Basic changes the odds.

The counter turns red until the deck is exactly **20 cards**. Each name can appear only once (up to 2 copies).

### 3. Set what you need
In **What you need in hand or in play**:

- Each row reads "at least N of" one or more cards.
- **Every row must be met** (AND).
- **Within a row, any listed card counts** (OR). Example: "at least 1 of Mega Gyarados ex *or* Serena".
- A card counts if it is in your hand, in play, or was played (for example, a Pokémon that was evolved).

### 4. (Optional) Choose your Starting Active
Tick the Basics you'd accept as your **Active Pokémon**. A game counts only if the Basic the game guarantees in your opening hand is one you ticked (see the opening-hand assumption below). Leave all boxes unticked if any Basic will do.

### 5. (Optional) Set Copycat's opponent hand size
Enter your opponent's hand size when you play Copycat, going 1st and going 2nd. The default is 4.

### 6. Run
Click **Run 300,000 games**. Results:

- **Four headline numbers:** chance of meeting every condition by turn 1 and by turn 2, going 1st and going 2nd.
- **Where turn-1 hits come from:** how many hits come from the opening 6 cards, from items, and from the Supporter, plus misses.
- **Supporter that completed the hand:** how often each Supporter was the missing piece.
- **Compare deck versions:** pin a result as the baseline, change your list, run again, and see the difference in percentage points under each number.

### 7. Step-by-step tree
The **Step-by-step tree** tab shows how the games split at each step: Active, opening 6 cards, items, Supporter, then turn 2. Each box shows its share of all games and its share of the step above. Red boxes are hits; dashed boxes are misses.

Your deck and targets are saved in your own browser only. Other visitors see their own lists.

---

## Assumptions

### Game rules
1. **Deck:** exactly 20 cards, at most 2 copies of any card name.
2. **Opening hand:** the game puts **one random Basic Pokémon from your deck** into your opening hand first, then deals **4 more cards at random** from the remaining 19.
3. **Starting Active:** if you tick Active boxes, the guaranteed Basic from rule 2 must be one of them. Copies of that Basic among the other 4 cards, or found later, do not make it your Active.
4. **Both players draw on turn 1.** You see 6 cards by your first action on turn 1 and 7 by turn 2, before any search.
5. **Turn order affects only Copycat** (through the opponent's hand size). With no Copycat in the deck, the going 1st and going 2nd results come from one run.
6. **One Supporter per turn.** Items have no limit.
7. **Board limit:** Active plus 3 Bench, so 4 Basics in play at most.
8. **No evolution from hand is modelled.** Stage 1 and Stage 2 cards in hand count toward targets but are not played. Wallace is the only effect that evolves a Pokémon, and it is assumed to work on turn 1.

### How the simulated player plays
9. **Basics go into play immediately**, up to the board limit. A Basic in play still counts as "having" it.
10. **Poké Ball is always played** as soon as it is in hand.
11. **Pokémon Communication** is played only when all three are true: a target is still unmet, you hold a Pokémon that no target needs, and the deck still has a Pokémon you need.
12. **Rare Candy and Tools are never played.** They count toward targets while in hand.
13. **Supporter choice:** each turn, if the targets are not yet met after items, the simulation plays the Supporter most likely to make progress. It estimates this from the cards left in the deck, **never from cards it hasn't drawn yet**:
    - Professor's Research / Serena's Choice: chance that the cards drawn or seen include something useful (a needed card, or a Poké Ball or Communication that could find one).
    - Serena / Juliana: share of Mega ex / Stage 2 cards left in the deck that you need.
    - May: chance that at least one of the 2 random Pokémon is needed.
    - Copycat: considered only if your hand holds nothing you need; then the chance the new draw contains something useful.
    - Wallace: share of eligible Water evolutions left in the deck that you need.
14. **Serena's Choice** takes a needed card if one is in the top 3, otherwise a Poké Ball or Communication, otherwise any card.
15. **May** shuffles back Pokémon you don't need first. It returns a needed one only if nothing else is in hand.
16. **Copycat** shuffles back your whole remaining hand. Basics already in play and Poké Balls already used are no longer in hand.
17. **Turn 2** repeats the turn-1 routine: draw, play Basics, items, Supporter if still needed, items again.

### Accuracy
18. With 300,000 games the margin of error is about **±0.2 percentage points** (95% confidence, worst case), and about ±0.25 points when comparing two versions.
19. The simulation was checked against exact calculations on simple decks and matched within that margin.
20. The bigger uncertainty is the play rules above, not the number of games. A human player may sequence differently, especially with Copycat, May and Communication.

---

## Known limitations
- Abilities, attacks, coin flips and any effect not listed above are not modelled.
- Cards whose effects are not modelled (Sabrina, Cyrus, Giovanni, Red Card, Tools and so on) take up deck slots but are never played.
- Wallace's behaviour follows its published card text; check it against your in-game card.
- The opponent is not simulated, apart from the hand-size setting for Copycat.

## Running it yourself
It's a single file, `index.html`, with no build step and no server. Open it in any modern browser, or host it on any static host such as GitHub Pages. The only outside resource is the Archivo font from Google Fonts; without it the page falls back to a system font.

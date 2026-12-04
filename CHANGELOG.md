# Changelog

## 0.1.0 — first public release

First GitHub release of the PS Vita edition of Nasi Lemak Rivals, a native port of the original HTML card game (SDL2 + QuickJS-ng). Version numbering starts here; earlier test builds were numbered up to 3.06.

### Gameplay
- Two rule sets: **Rivals** (recipe menu, special ingredients, new action cards, target 6) and **Classic** (original rules, target 5).
- Recipe menu: Classic Nasi Lemak (1), Ayam / Rendang / Sambal Special (2), Nasi Lemak Royale (3). The Mak Cik card is a shortcut to a 1-point Classic Nasi Lemak and never earns a bonus.
- Market events: Lunch Rush, Ingredient Shortage, Night Market Festival, Supplier Promotion, Recipe of the Day.
- Game modes: Quick game, Tournament, Boss battle, Night Market Survival, Cooking Championship, Challenge Mode.
- Five AI personalities with signature moves, three difficulties and three bosses.
- Choose your discards at the hand limit; stalemate rule after 5 rounds without cooking.

### PS Vita
- Full button controls and touch drag-and-drop; swappable ✕/○ and L/R; hold R to fast-forward rival turns.
- START pause menu with save / load; three player slots with their own progress and saves.
- Round counter in the turn panel; discard pile viewer; match statistics.
- Character voices: per-character babble, or recorded clips from `ux0:data/NasiLemakRivals/voice/`.
- Achievement pop-ups, card collection, stall customisation, daily challenges.
- Data folder `ux0:data/NasiLemakRivals/`; data from the old `NasiLemakCardGame` folder is moved automatically.
- Rewritten How to play and tutorial.

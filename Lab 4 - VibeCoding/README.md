# Lab 4 — VibeCoding: Match-3 Gem Swap Game

**Student:** Ahana Srinivas Sivaram  
**SRN:** PES1UG24CS910  
**Section:** H  
**Assigned repository:** [`SETAPESU26/57_match_three_gem`](https://github.com/SETAPESU26/57_match_three_gem)

This lab uses an existing Python/Pygame Match-3 game and an LLM as a debugging and pair-programming assistant. The goal is to inspect the supplied code, fix the reported issues, implement the requested features, and keep the original and modified code available for comparison.

## Lab Materials and Evidence

- **[Lab 4 — Vibe coding PDF](<Prompt Chat History.pdf>)** — assignment handout and exported chat-history/conversation record documenting the iterative requests and responses.
- **[Before video](<before.mp4>)** — recording of the game before the changes.
- **[After video](<after.mp4>)** — recording of the game after the changes.
- **[Original source](<ORIGINAL_57_match_three_gem/README.md>)** — original repository snapshot.
- **[Modified source](<MODIFIED_57_match_three_gem/README.md>)** — modified project snapshot and its run notes.

## Game Overview

The game is a grid-based Match-3 puzzle built with Python and Pygame. Players select gems and swap adjacent gems to form matches. The game includes match detection, clearing, gravity/refill, scoring, a move budget, and win/loss states.

## Tasks and Implemented Changes

The work recorded for this lab covers the original bug-fix tasks and additional requested features:

1. **Invalid swap handling:** invalid swaps revert and should not deduct a move.
2. **Cascade scoring multiplier:** multiplier progression of ×1, ×1.5, ×2, ×2.5, capped at ×3.
3. **Four-in-a-row special gems:** horizontal and vertical four-gem matches create special gems during gameplay; activating them clears the relevant row or column.
4. **Idle hint:** after more than five seconds without interaction, a hint highlights a valid adjacent swap; interaction should dismiss the hint.
5. **Selection and swap animation:** selected gems receive a glow/pulse, two selections briefly highlight, and adjacent swaps animate while preserving existing gameplay behavior.
6. **Selection cancellation:** clicking outside the board clears the active selection/glow.
7. **Startup/restart behavior:** the board should begin without special gems; specials are created from valid gameplay matches.
8. **Non-adjacent selections:** non-adjacent cells may be briefly highlighted as requested, but must not swap or consume a move.

The exact implementation is in the modified source tree. The presence of code or a recording in the repository should not be taken as a claim that every graphical behavior has been independently tested on every machine; perform the final checks locally.

## Requirements

- Python 3.10 or newer
- Pygame

Install the dependency:

```bash
python -m pip install pygame
```

## Run the Modified Game

Open a terminal in the modified project directory:

```bash
cd "MODIFIED_57_match_three_gem"
python -m pip install pygame
python main.py
```

The main entry point is `main.py`. The relevant game logic is under `game/`, including `board.py` and `game_engine.py`.

### Controls

- **Left-click** gems to select and swap them.
- **R** restarts the game.
- Click outside the board to cancel a current selection.

## Final Verification Checklist

- [ ] The game launches without Python errors.
- [ ] Invalid swaps return the gems to their original positions and do not deduct a move.
- [ ] Cascade multipliers progress ×1, ×1.5, ×2, ×2.5, then cap at ×3.
- [ ] Horizontal and vertical four-in-a-row matches create special gems during gameplay.
- [ ] Activating a special gem clears the intended row or column.
- [ ] The idle hint appears after five seconds of inactivity, indicates a valid swap, and disappears after interaction.
- [ ] Selection animation works for both adjacent and non-adjacent second selections.
- [ ] Non-adjacent selections never swap gems or deduct a move.
- [ ] Clicking outside the board cancels the selection glow.
- [ ] Restart resets selection/animation and does not start with special gems.
- [ ] Scoring, gravity, refill, move counting, restart, and win/loss behavior remain correct.
- [ ] All new/modified code has clear comments.

## Folder Structure

```text
Lab 4 - VibeCoding/
├── README.md
├── Prompt Chat History.pdf
├── before.mp4
├── after.mp4
├── ORIGINAL_57_match_three_gem/
│   ├── main.py
│   └── game/
└── MODIFIED_57_match_three_gem/
    ├── README.md
    ├── main.py
    └── game/
        ├── board.py
        └── game_engine.py
```

# BlackJack

A terminal Blackjack game in Python, written as the final group project for the introductory programming course of my BSc in Economics at IE University (February 2025).

You buy in with a bankroll, bet each round against the dealer and play until you cash out or run out of money.

## Rules implemented

- Double deck (104 cards), reshuffled every round
- Player and dealer get two cards; one dealer card stays hidden until the dealer's turn
- Hit or stay; going over 21 busts
- Aces count as 11, or 1 when 11 would bust the hand
- Dealer draws to 17
- A natural Blackjack pays 3:2 (2.5x the stake returned); a tie is a push
- Input validation on buy-in and bets, with the dealer commenting on bad input

## Run

```bash
python3 blackjack.py
```

No dependencies beyond the standard library.

## Structure

The game is split into small, documented functions: `create_deck`, `shuffle_deck`, `deal_card`, `card_value`, `calculate_total` (ace handling), `display_hand`, and `main` for the betting loop.

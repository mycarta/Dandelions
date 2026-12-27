# Accessibility

Dandelions should be playable by as many people as possible: on a phone or a desktop, with a mouse, a keyboard or a screen reader, with low vision or colour blindness, and with motion sensitivity.

This note records where the game stands and what is planned. It's checked against WCAG 2.2, level AA where that applies.

**Status (December 2026):** audit done and fixes built. They're live for testing; real screen-reader testing hasn't been done yet.

## Principles

- **No separate accessibility mode.** Every fix is always on. Most make no difference to how the game looks; the rest help everyone.
- **Follow the player's own settings.** If the phone or computer is set to reduce motion, the game does too.
- **Keep the game as it is.** No fix changes the rules, the board, the compass, the look of flowers and seeds, the colours, or the tutorial's steps and wording.

## What already works

- **Square states are shown by symbol, not colour alone:** ✱ for a flower and • for a seed. Colour-blind players can read the board.
- **Text contrast is good,** at 5:1 or better against its background (the minimum for normal text is 4.5:1).
- **The board works with a keyboard.** Tab moves between squares, and Enter or Space plants a flower.
- **The status line is announced** to screen readers whenever it changes. Directions are spoken in full ("Wind blows north-east!").
- **There are no time limits.**
- **The tutorial gives positions in words** ("second from top, fourth from left"), not only by highlighting.

## Barriers found, and the fix for each

| # | Barrier | Who it affects | Fix |
|---|---|---|---|
| 1 | Squares are announced only as "Row 1 column 2", never as empty, seed or flower. | Screen-reader users can't follow the board. | Add the state to each square's spoken label, updated as the board changes. |
| 2 | The page blocks pinch-zoom (`user-scalable=no, maximum-scale=1`). | Low-vision players on Android. iOS already ignores this. | Allow zoom, and use `touch-action: manipulation` so a double tap doesn't zoom by accident. |
| 3 | Used compass directions have about 1.5:1 contrast, and are marked by dimming alone. | Low-vision players can't tell which directions are left. | A brighter grey (about 3.9:1) plus a strike-through, so used directions stay dimmed but readable. |
| 4 | In 2-player mode the Wind's compass can't be reached by keyboard, and screen readers don't announce it as buttons. | Keyboard and screen-reader users can't play the Wind. | Make each available direction a focusable button with a spoken label. |
| 5 | The mode and difficulty buttons show which one is selected by colour only. | Screen-reader users can't tell what's selected. | Mark the selected button with `aria-pressed`. |
| 6 | New tutorial messages aren't announced. | Screen-reader users miss the tutorial. | Make the tutorial message a polite live region, as the status line is. |
| 7 | The game ignores the "reduce motion" setting. The tutorial's highlight pulses endlessly, and confetti and wilting animations always play. | Players with motion sensitivity. | Stop or calm the animations when `prefers-reduced-motion` is set. |

Smaller items, also done:
- **Emoji are hidden from screen readers.** Without this, messages are read out as "pointing finger, tap the glowing square…".
- **Focus moves to the Ready button** when the pass-the-phone screen appears in 2-player mode.
- **The keyboard focus ring is thicker.**
- **Keyboard focus follows the turn** in 2-player mode: to the first available direction for the Wind, back to the last planted square for the Dandelions.
- **At launch, the status line points to the Tutorial button.** It returns to the normal line after the first move, a reset or the tutorial.
- **The header buttons stay as they are.** They're about 26–29 px, which passes the 24 px minimum, and taller buttons would cost room on short screens.

## Not yet checked

- **Testing with real screen readers** (VoiceOver on iPhone and Mac, TalkBack on Android). The findings above come from reading the code and computing contrast ratios.
- **Languages other than English.**

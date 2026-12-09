# ADOS UX and visual design spec (v0.1)

Status: **Draft for founder review** · Visual version: the "ADOS Design System and Screens" design canvas (colour, type, components and four phone screens, with sample data).

Scope: mobile-first PWA, English only (D-04), low bandwidth, Android mid-range phones, one hand, sunlight. Desktop is the same design in a wider column for the owner and accountant.

## 1. Rules every screen follows
1. **Summary first.** Open on the number that matters, then a short "Needs you" list.
2. **One decision per screen.** No long forms, no hidden tabs.
3. **Defaults do the work.** Full quantity, last customer, suggested match.
4. **Say what is verified.** Money and bags always show Verified, Provisional or Disputed.
5. **Never lose work.** Save on the phone first, sync later, correct instead of delete.
6. **Fit the person.** Each role sees only its own tasks (permission-matrix.md).

## 2. The three-step cap

A step is one screen with one decision. No task may take more than three. Optional detail moves to after the task is saved.

| Task | Who | Steps | Count |
|---|---|---|---|
| Record a sale | Sales | 1 Customer and bags · 2 Payment · 3 Confirm | 3 |
| Receive stock | Storekeeper | 1 Pick the delivery note · 2 Count and confirm | 2 |
| Record a payment | Sales, accountant | 1 Pick the order · 2 Amount, method, save | 2 |
| Match a bank credit | Accountant | 1 Review the best match · 2 Match and verify | 2 |
| Dispatch an order | Storekeeper | 1 Order, truck and driver · 2 Confirm load | 2 |
| Confirm a delivery | Driver | 1 Bags received (full by default) · 2 Customer code | 2 |
| Raise a dispute | Driver, accountant | 1 Delivery and reason · 2 Amount and submit | 2 |
| Count and adjust stock | Storekeeper, owner | 1 Product · 2 Count and reason · 3 Second person approves | 3 |
| Add a customer | Sales | 1 Name and phone · 2 Save | 2 |
| Close the day | Owner | 1 Review · 2 Sign off | 2 |

How the cap is met: the customer, product and amount are suggested from what the system already knows; credit limit, address and notes are asked later; the approval step belongs to a different person so it is not the user's own step.

## 3. Screens designed so far

| Screen | Role | Key choices |
|---|---|---|
| Today | Owner | Delivered and billed as the big number; provisional and disputed beneath with icon and word; Sell, Deliver, Payment as quick actions; "Needs you" list of three; stock on hand next to available to sell. |
| New sale (interactive) | Sales | Progress bar and "Step n of 3"; bag steppers in tens, capped at what is available, with a plain warning at the limit; payment as three large choices; review shows what the customer will owe; success offers an SMS share link (D-25). |
| Confirm delivery | Driver | Offline banner at the top; bags default to the full load; 4-digit customer code; "Report a problem" is always visible; confirm button states what is missing. |
| Match bank credit | Accountant | Best match boxed with "Exact amount"; before and after balance; two exits for other cases; reminder that mistakes are corrected, not deleted. |

Still to design: login, stock count, dispatch, receive stock, dispute, day close, customer list, empty states, error states, desktop owner dashboard. Next UX task.

## 4. Design tokens

**Colour** (light / dark)
| Token | Light | Dark | Use |
|---|---|---|---|
| Ground | #F5F3EE | #0F1512 | Screen background |
| Surface | #FFFFFF | #172019 | Cards |
| Line | #E1DDD3 | #2A362E | Borders |
| Ink | #17201C | #EEF2EE | Text |
| Muted ink | #5B665F | #9AA79E | Secondary text |
| Action | #1F3F8F | #9DB4F2 | Buttons, links, focus |
| Verified | #1B6B3A on #E1F2E7 | #7FD39B on #14301E | Verified |
| Provisional | #84540A on #FBEFD0 | #F0C36B on #35280C | Provisional |
| Disputed | #A32B1F on #FBE4E0 | #FF9C8F on #3B1914 | Disputed, errors |

Blue is only for "you can act". Green, amber and red are only for status and always come with an icon and a word.

**Type**: Hanken Grotesk with system fallback. Display 40/700, Title 26/700, Heading 20/700, Body 16/500, Body small 14/500, Label 13/600. Tabular figures on for all money and quantities.

**Space**: 4, 8, 12, 16, 24, 32, 48. **Radius**: 8 chips, 12 buttons and inputs, 16 cards, full for badges. **Depth**: 1 px lines, no shadows except floating sheets.

## 5. Components and states
Every component has rest, pressed, focus (3 px ring), disabled, error and loading. Lists have an empty state that says what to do next. Sync has four visible states: Saved on phone, Sending, Sent, Needs attention.

## 6. Accessibility and low bandwidth
- Text at least 4.5 to 1 in both themes; status never by colour alone.
- Touch targets 44 px or more with 8 px gaps; primary action pinned at the bottom.
- Real buttons, labelled fields, visible focus.
- No images in task flows; system font fallback; each flow works with the connection dropped.
- Plain verbs from the glossary: Sell, Deliver, Match, Verify.

## 7. Open UX questions
- Are driver drops printed or only on the phone? (Affects the day-start sync.)
- Does the owner want a desktop view at launch, or phone only for R1? (Recommended: phone only.)
- Who sees prices and margins: only owner and accountant? (permission-matrix.md says yes; confirm.)
- Order number while offline: show "Pending number" (see architecture-review.md B2).

## 8. Test before building
Five-second test of Today: "What do you owe, and what needs you?" Task test of New sale with a real storekeeper on a real phone: time under 60 seconds with practice, zero help. Run both in the first discovery interviews.

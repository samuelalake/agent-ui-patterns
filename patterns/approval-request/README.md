---
pattern: approval-request
archetype: composite
status: draft
outputs: [react-storybook, swiftui-docc, figma-from-code]
---

# Approval request

**Intent.** The agent stops before one action and asks the person to allow it, showing exactly what will happen. Allow covers what is shown and nothing else.

Spec sections: Intent · When to use / don't · Anatomy · Variants · States · Timing · Copy · Accessibility · Tokens · References · Code. A live demo, guidance and consumer notes are added once the reference implementation lands.

## When to use / don't

- **Use** when one action speaks or spends for the person, reaches someone else, or can't be undone.
- **Use** when a setting would allow the action but a guardrail holds it (a spend limit, a daily cap).
- **Don't** for a choice between options: use a question with options.
- **Don't** for an action already taken under the person's setting: use a receipt with Undo (the action preview with undo window pattern).
- **Don't** to hand over a page the person must operate: use the take control pattern.

## Anatomy (top to bottom)

1. **Glyph:** the kind of action (mail, calendar, call, web, money).
2. **Question:** yes/no, verb first. "Send this reply?"
3. **Key fact:** the one line that decides it. "To pat@example.com"
4. **Details:** label and value rows, every field the action will use. Collapsible past 4 rows.
5. **Amount:** only when money moves, on its own line.
6. **Meta line:** risk, expiry, and why it's asking when a setting would have allowed it.
7. **Notice:** fields the agent couldn't show, or a failed answer.
8. **Actions:** primary uses the action's own verb (Send, Add, Call, Submit, Pay); secondary is Decline.
9. **Outcome line:** replaces the actions once decided.

## Variants

| Dimension | Values | Purpose |
|---|---|---|
| Risk | standard, elevated | Elevated adds a warning glyph and the words "Can't be undone" or "Spends money". |
| Surface | inline (chat), row (queue/list), sheet (phone, long details) | Same anatomy, different density. |
| Details | complete, incomplete | Incomplete names the missing fields. |
| Hold | none, held by guardrail | Held explains why it asks although allowed. |

## States

| State | Shows | Actions |
|---|---|---|
| Waiting | full card | verb, Decline |
| Answering | "Allowing…" / "Declining…" | none |
| Answer failed | the failure in the server's words | verb, Decline (same request) |
| Allowed, running | "Allowed · sending…" | none |
| Done | "Sent" + time | none |
| Failed | what failed | none on the card; retry is a new request |
| Declined | "Declined" | none |
| Expired | "Expired" | "Ask again" offer |
| Replaced | "Replaced by a newer request" | none |
| Unconfirmed | "Couldn't confirm it happened" | none; never retry |
| Changed while open | new content + "Updated" | verb re-enabled after the person sees it |

## Timing

- Show expiry as a time when over 1 hour away, in minutes under 1 hour, and as a live countdown only in the last 60 seconds.
- Answering appears within 100 ms of the tap; the outcome replaces it when the server confirms.
- A request that changes while open never keeps a tap that was aimed at the old version.
- Arrival doesn't steal focus or play motion beyond a 150 ms fade; reduced motion turns it off.

## Copy

- Question: yes/no, under 6 words, the action's verb first.
- Primary button: the action's own verb, never a bare "Approve" when the verb is known. Fallback question "Allow this request?" with Allow.
- Secondary: Decline.
- Details: values exactly as the action will use them. No summaries in place of addresses, amounts or times.
- Missing fields: "The agent didn't send this request's When or Source. Allow covers exactly what is described here."
- Outcome lines are past tense and short: Sent, Added, Declined, Expired.

## Accessibility

- Card is a group labelled by its question; details are a description list.
- Buttons at least 44 pt; Decline and the verb are equal size so neither is the default.
- No button takes focus on arrival; Enter never allows by default.
- Outcome changes announce politely; a failed answer announces as an alert.
- Countdown announces at 60 and 10 seconds only.
- Elevated risk is said in words and a glyph, never colour alone.
- iOS: VoiceOver custom actions for the verb and Decline; Dynamic Type to AX5 without truncating the key fact.

## Tokens (neutral)

- **Type:** system font stack (SF on Apple, system-ui on web); sizes body, callout, footnote.
- **Colour:** gray 0–900 scale, one accent for the primary button and focus ring. No second hue: elevated risk uses words and a glyph.
- **Shape:** radius card, radius control; border hairline gray-200; surface gray-0, inset gray-50 for details.
- **Space:** 4-pt scale.
- Products theme these; nothing product-branded ships in this repo.

## References

- **Approvals in chat:** an inline card in the conversation, using the action's own verb, with the decision resolved in place on the card.
- **Approvals in a browser** (submitting a form on a site): the same anatomy, shown before the submit, with every field the form will send.
- Each finished state is checked against reference screenshots before it is called done.

## Code

- React: `patterns/approval-request/react/`, one Storybook story per state and variant.
- SwiftUI: `patterns/approval-request/swiftui/`, a `#Preview` per state and one DocC article generated from this file.
- Figma: generated from the React build and tokens. No Code Connect.

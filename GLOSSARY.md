# insidejoke glossary

The words insidejoke uses, what each one means, and the rules that go with it. Use these exact words in code, copy and prompts. If a rule changes, change it here in the same pull request.

Checked against the code on Dec 22, 2026. Where the README disagrees, this file is right.

## Lists and items

| Word | Means | In the code |
|---|---|---|
| **List** | A page of things someone would love, shared with one link. Not an event or an invite. | `lists` |
| **Item** | Anything on a list: a wish or a treat. | `items` |
| **Wish** | An item with a quantity of 1 or more. Giving stops when it's covered. | `items.quantity >= 1` |
| **Treat** | An unlimited item friends can give again and again. Never covered. | `items.quantity = 0`, shown as `unlimited` |
| **Treat list** | A list made for treats only. Always has the Treat cover. | `lists.treats = 1` |
| **Wish list** | Any other list. Can hold wishes and treats. | `lists.treats = 0` |
| **Covered** | A wish has collected its price × quantity. | `withProgress()` in `lib/lists.js` |
| **Cover** | The artwork on the front of a list. Not related to "covered". | `lists.design`, `lib/cover-designs/` |
| **Archived** | Closed: off the profile, no more gifts. Its waiting money unlocks. | `lists.status = 'archived'` |

- A list is **public** (anyone with the link) or **private** (only its owner, members and the numbers it was texted to; the founder can open one to help someone). One rule decides this everywhere: `canSeeList()` in `lib/access.js`.
- Covers never show progress or money.

## People

| Word | Means | In the code |
|---|---|---|
| **Owner** | Whose list it is, and who can cash it out. | `lists.owner_id` |
| **Organiser** | The owner of a list made for someone else, until that person claims it. | `lists.owner_id`, role `organiser` |
| **Collaborator** | Someone invited to build a collab. Can add and edit items. | `list_members.role = 'collaborator'` |
| **Viewer** | Someone picked to see a private list. Not on the team. | `list_members.role = 'viewer'` |
| **Giver** | Someone who gives a gift. | `contributions.giver_id` |
| **Receiver** | The person who gets the money. On a surprise, the person it's for. | `lists.recipient_*` |
| **Friend** | A two-way connection. Also made automatically when someone signs up from your link. | `friends` |

- A phone number is the account. No passwords.
- **Collab** is a list built together with other people, usually for someone else. It's invite-only: nobody can add themselves.
- **Surprise** is a private collab. The person it's for can't see it until it's sent. **Claiming** it makes them the owner.

## Gifts and money

| Word | Means | In the code |
|---|---|---|
| **Gift** | Money given toward an item. The word for people is "gift"; the table is `contributions`. Don't add a third word. | `contributions` |
| **Clearing** | A bank payment that hasn't gone through yet. | `contributions.pending = 1` |
| **Waiting** | Money on a wish that isn't covered yet, on a list that's still open. | `unpaidGifts()` |
| **On hold** | Unlocked, but the payment hasn't settled or is inside the 3-day card hold. | `held` in `unpaidGifts()` |
| **Ready** | Can be cashed out now. | `ready` in `unpaidGifts()` |
| **Wallet** | Everything a person has been given and not cashed out. | `lib/wallet.js` |
| **Cash-out** | Moving ready money to the receiver's bank. | `cashOut()`, saved in `payouts` |
| **Ledger** | The permanent record of every money event. Add rows; don't rewrite history. | `lib/ledger.js` |

- **Givers pay no fees.** They're charged exactly what they give.
- **The receiver pays all fees, at cash-out:** the processing cost of each gift + insidejoke's 5% + a flat $2.50. Numbers live only in `lib/payments.js`.
- **Smallest cash-out is $25.** A list that has closed can go below that, if anything is left after fees.
- **Giving stops at covered.** A gift bigger than what's left is reduced to what's left. The smallest gift is $1.
- **What unlocks money:** treats and covered wishes, anytime. A partly covered wish unlocks when its list closes, or when the owner removes the item and chooses to use its gifts.
- **A list closes for money** when it's archived or its date has passed. A passed date doesn't hide the list or stop gifts.
- **Card gifts wait 3 days.** Bank gifts wait until they clear and settle.
- **Cashing out a collab closes it.** Your own list stays open unless you choose to close it.
- **Refunded and disputed gifts are never paid out.** If one was already cashed out, it comes off the receiver's next cash-out.
- **Amounts stay private.** Friends see % covered, never dollars given. Dollars show only on the give screen and in the owner's own view.

## Social

| Word | Means | In the code |
|---|---|---|
| **Lately** | The activity feed. On your profile: only what's connected to you. On the Friends tab: your friends' activity. | `lib/feed.js` |
| **Thanks** | A thank-you from the receiver to a giver. | `thanks` |
| **Text blast** | One text an owner or collaborator sends to everyone on a list. | `blasts` |
| **Message** | A private in-app thread between two friends. Never sent as a text. | `dm_messages` |

- A private list shows only in its creator's Lately. Surprises never show.
- On a collab, each person's actions show only in their own Lately. A gift shows to whoever added that item.
- A private gift's giver is visible to the receiver, never to friends.

## Where the code doesn't match yet

- **Refunds and disputes still count toward covered.** A refunded or disputed gift is kept out of the wallet, but `withProgress()` and `unpaidGifts()` still count it, so a wish can stay "covered" with money missing.
- **Treat lists accept wishes.** The rule is treats only, but `addItem()` and `updateItem()` don't check it.

## Still being decided

Don't build these until they're final:

- Payment provider, and whether giving is bank-only.
- Changing the processing fee to 3% + $2.50 per cash-out, with insidejoke's 5% on top.
- How givers in Europe and Canada pay.

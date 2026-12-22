# Working on insidejoke

- Read `GLOSSARY.md` before changing anything. Use its words in code and copy, and follow its rules.
- If a request conflicts with a rule there, say so before building. If the rule changes, update the glossary in the same pull request.
- Money rules live in `lib/payments.js` (fees, minimum, hold) and `lib/wallet.js` (what's ready to cash out). Call those functions; don't work the numbers out again somewhere else.
- Keep Stripe calls in `lib/` and `app/api/`. Pages and components shouldn't call Stripe directly. The one exception is the payment field in `components/stripe-pay.jsx`.
- Copy is genderless.
- Until the January 2027 trials are done, don't reorganize working code. Fix real bugs only.

# Engineering cases

These are independent projects. The recorded examples use synthetic data. The results below measure specific tests. Customer performance and hosted-model quality remain unmeasured.

## 1. Agent Eval Lab · Would a final-answer check catch a premature refund?

**My decision** was to evaluate both the text and the ordered tool trace. A readable support reply can hide a refund request that came before the approval step.

I ran the 75-case support suite twice. In the second run, I deliberately swapped two logged calls in the three approved-refund fixtures. All replies and structured outputs stayed identical. The reference run passed 75 of 75 cases. The altered run passed 72. Both the approval and sequence checks caught each altered trace.

The approval check examines when permission was requested. A real payment system would have to verify who approved which order and amount, and whether that grant is still valid. A passing fixture alone cannot establish that.

[Compare traces](https://alimokhtari-ai.github.io/#refund) · [Reproduce the experiment](https://github.com/alimokhtari-ai/alimokhtari-ai.github.io/tree/main/refund) · [Agent Eval Lab v0.3.0](https://github.com/alimokhtari-ai/agent-eval-lab/releases/tag/v0.3.0)

## 2. CRM automation · What if the destination saved the request but never replied?

**My first question for the operator** is whether the destination can enforce a unique ID for each incoming event. Without that contract, a retry could create a second record.

I built a local Python router with a SQLite destination. It shares only the topic and plan with a fixed classifier, checks the output schema and holds sensitive or uncertain requests. A missing acknowledgement triggers one retry using the same ID. A second timeout leaves the outcome pending.

Seven synthetic deliveries produced two saved records, three cases for review, one duplicate replay and one pending case. The lost-confirmation case needed two attempts for one record. The replay added none. The demo has no live CRM, persistent queue or external classifier.

[Explore all seven deliveries](https://alimokhtari-ai.github.io/#inquiry) · [Run the tests and read the design](https://github.com/alimokhtari-ai/alimokhtari-ai.github.io/tree/main/inquiry)

## 3. Bilingual support · How expensive is a wrong article?

**The trade-off** is between answering too often and missing useful answers. I compared the same lexical ranker under two policies, using 16 English and 16 Persian questions for a fictional product.

| Outcome | Always show a result | Check scope first |
| --- | ---: | ---: |
| Correct route and source | 14/32 | 30/32 |
| Wrong articles shown | 18 | 0 |
| Answerable questions missed | 0/14 | 2/14 |

The selective policy showed 12 answers, withheld 14 and flagged six for review. It missed both versions of “Where do I find my invoices?” because the rule required an action word. For a pilot, I would ask a support lead to label fresh examples and set a limit on unnecessary escalations.

These tests were written alongside the rules. They exercise a small retrieval system with no generative model. They cannot establish accuracy on unseen customer questions.

[Compare examples](https://alimokhtari-ai.github.io/#lookup) · [Inspect all queries and labels](https://github.com/alimokhtari-ai/alimokhtari-ai.github.io/tree/main/lookup)

## 4. RAVAL · Who decides the final price?

**I separated language from arithmetic.** An optional adapter can extract a Persian vehicle request. A validated, versioned CSV determines eligible rows. Decimal arithmetic computes the quote, and the workflow requests clarification when it cannot identify a unique match.

I ran 80 Python tests, including malformed output and gateway failures. External calls were simulated. Sample prices and financing assumptions are educational. The example establishes neither a commercial offer nor a live deployment.

[Watch the Persian demo](https://alimokhtari-ai.github.io/raval/) · [Read the source and setup](https://github.com/alimokhtari-ai/alimokhtari-ai.github.io/tree/main/raval) · [Calculation assumptions](https://github.com/alimokhtari-ai/alimokhtari-ai.github.io/blob/main/raval/docs/FINANCE-fa.md)

## 5. DAKHL · Can a ledger stay on the user's device?

I built a browser-based ledger with integer amounts in tomans, Jalali months and validated backup imports. Keeping records in the browser removes the need for a hosted account. It also makes backups important because clearing local data can erase the ledger. I ran 15 JavaScript core checks. Use sample values in the demo.

[Open DAKHL](https://alimokhtari-ai.github.io/dakhl/) · [Review the source and tests](https://github.com/alimokhtari-ai/alimokhtari-ai.github.io/tree/main/dakhl)

## Teaching the handoff

For each case, I ask a learner to predict the result, change one assumption and explain the new failure. I apply the same clarity test to [Persian interface text](https://github.com/alimokhtari-ai/human-simple-frontstage) and [English product copy](https://github.com/alimokhtari-ai/plain-language-product-copy). Both skills include examples. Human comprehension has yet to be measured.

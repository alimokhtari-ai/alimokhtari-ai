# How I think about AI

Technology is not the starting point. A person's problem is.

I am interested in the places where AI becomes useful when it is combined with an understanding of people, a business process, and conventional software. A good system does not need to look intelligent. It needs to help someone do something they could not do before, or do it with less difficulty.

## 1. Start outside AI
A solution can come from an unrelated field. Imagine borrowing the idea of monitoring a physical signal to create a personalized design, or borrowing the idea of a checklist from a high-stakes workflow to make an AI agent safer. These are examples of a creative method, not products I claim to have delivered.

## 2. Use the right tool for the job
When a workflow involves ambiguous language, a model can help interpret it. When a result requires exact arithmetic or an enforceable permission, conventional code is often the right tool. RAVAL is one implementation of this distinction: a model adapter can extract intent, but the quote calculation is deterministic and traceable to a versioned source.

## 3. Make reliability observable
An attractive demonstration is not a reliability claim. Agent Eval Lab records tool calls, output contracts, faults and regression checks. Its reference and mock agents are synthetic; their results do not prove how a real hosted model performs.

## 4. Respect agency and privacy
People should know what a system is doing, what data it uses and which actions require approval. DAKHL demonstrates a narrower design: a local-only ledger with an explicit backup path, avoiding a hosted account and unnecessary AI calls.

## 5. Make the frontstage simple
Complexity can live under the hood. Human Simple Frontstage and Plain Language Product Copy focus on making product language understandable without deleting conditions, risks or facts.

## 6. Teach independence
My teaching direction is to explain the concept, show a concrete example, practice together, and let the learner try independently. The goal is not to make someone memorize a tool: it is to help them recognize where the tool is useful and where it is not.

These principles are working design choices, not a claim that every system I build meets every requirement. Each project should make its evidence, assumptions, and limitations explicit.

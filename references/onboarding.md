# ONBOARD

Start with the whole requested scope. Read root guidance, manifests, entry points, tests and relevant nested instructions. In a monorepo distinguish applications, shared contracts, runtime boundaries and independent deployments. Say which parts you inspected. For large trees group components by responsibility and flag omissions.

With no focus, aim for a one-screen overview. Give the purpose and users, a compact subsystem map, one short end-to-end example, one design tradeoff, two likely edits with starting files and checks, and a suggested exercise. Include known gaps. Recommend one starting point.

Accept any subsystem name as a scope, optionally combined with a focus. For example, "onboard edge runtime" traces only the edge path. If ambiguous, show likely matches. For "deep" cover all views below in order, with a short reading path and relevant build, test and deployment commands per application.

- architecture — Map responsibilities, interfaces, data ownership, dependencies and failure boundaries. Explain what each major decision buys, its cost and a plausible alternative. Label inferred motives.
- runtime — Trace one concrete action through functions and data to the observable result. Follow the final consumer. Include timing, asynchronous work, error handling and how to reproduce with a fixture or test.
- concepts — Define each principle briefly in plain English and connect it to a mechanism. Explain one from first principles, including a counterexample, tradeoff and transfer to another domain.
- ownership — Map change request to starting file and symbol, affected contracts or paired changes, regression risk and verification command from the right directory.
- learning — Distinguish gaps in inspection from the developer's learning goals. Prioritize up to three topics by goal and prerequisites. Give each a source anchor, independent exercise and observable success criterion. Use self-assessment or demonstrated work only. Leave proficiency unknown otherwise.

For a learning-oriented walkthrough, use the teaching guide and end with one well-specified prediction or exercise. Skip exercises for quick navigation. Keep the answer hidden until requested. Do not edit or launch services during orientation.

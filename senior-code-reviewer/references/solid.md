# Engineering principles
Evaluate against concrete change scenarios, not class counts.
- SRP: independent reasons to change; identify mixed policy, IO and UI responsibilities.
- OCP: recurring extension points should avoid repeated modification; do not abstract hypothetical variants.
- LSP: implementations preserve preconditions, postconditions, invariants and error contracts.
- ISP: consumers should not depend on operations they do not need.
- DIP: high-level policy should not depend on infrastructure details; distinguish dependency inversion from dependency injection.
- Separation of concerns: UI, orchestration, business rules and persistence have clear ownership.
- Cohesion/coupling: inspect shared mutable state, cyclic imports, hidden globals, temporal coupling, and unrelated responsibilities.
- DRY: eliminate duplicated knowledge, not coincidental syntax. KISS/YAGNI: reject needless layers, factories and premature generalization.
- Clean code: meaningful names, explicit types/contracts, manageable complexity, no dead code or unexplained constants, consistent conventions, readable async flow.
- Extensibility: describe a realistic future change and which files/contracts it would affect. Testability: isolate IO and nondeterminism when valuable. Prefer composition where inheritance creates fragile coupling.

Apply these principles to functions, modules, packages, services and interfaces as well as classes. In procedural or functional code assess boundaries, data flow and contracts without requiring object-oriented patterns. Report concrete maintenance or correctness consequences rather than scoring pattern compliance.

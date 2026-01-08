# GPT2_Paris_Circuit_Analysis
I’ve been tracing the "factory line" that allows GPT-2 to recall facts like "The Eiffel Tower is in the city of Paris." It turns out the process is a coordinated hand-off between layers rather than a single lookup.
The Investigation:

Early Fact Lookup: Almost immediately at Layer 0, the MLP calculates a "Paris" signal. This gut instinct contributes ~8% to the final logit score before the model even processes the rest of the sentence.

The Landmark Bottleneck: Using activation patching, we found a critical window in Layers 6 and 7 (position 4). This is where the model categorizes the subject as a "Landmark." Disrupting the model here causes it to lose the conceptual "anchor" needed for the fact.

The Polysemantic Relay: We identified attention heads (L9H0, L6H7) that act as "couriers." Interestingly, max activating examples show they aren't landmark experts; they are polysemantic heads that move diverse data (dates, numbers, names) based on syntax.

Causal Proof: Using an SAE at the Layer 7 pre-hook, we isolated Feature 15319 (Significant Places). By steering this feature into a neutral prompt about a fox, we forced the model to hallucinate a geographical location ("Maharf Island farm"), proving this feature is a causal switch for the model’s behavior.

Tracing a fact from a "gut instinct" in L0 to a "conceptual label" in L7 and a "delivery relay" in L9 shows just how structured these internal circuits actually are.


<img width="685" height="297" alt="Screenshot 2026-01-07 172034" src="https://github.com/user-attachments/assets/c33d0014-cec0-4979-a665-947ec3d94370" />
<img width="1863" height="706" alt="Screenshot 2026-01-08 120556" src="https://github.com/user-attachments/assets/514832be-f189-46e8-9465-e463cc6a8d1b" />
<img width="1863" height="706" alt="Screenshot 2026-01-08 120556" src="https://github.com/user-attachments/assets/829ed83f-6f76-4b27-b975-591e629abc73" />


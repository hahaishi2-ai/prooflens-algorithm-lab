# ProofLens
Offline algorithm-complexity reasoning aid. Open index.html directly in a browser. No installation, internet requests, login, persistent storage or accounts required.

## What it does
Four scenarios: binary search, a bounded nested loop, breadth-first search, and early exit. A small local multinomial naive Bayes model uses unigrams and bigrams to surface possible misconception language, show relative weights and token evidence, and abstains for short, unrelated, or ambiguous inputs. A separate deterministic operation-count calculator shows the correct reasoning for each explicit scenario. It does not grade the user or verify arbitrary proofs.

## Evidence and reproducibility
The model trains on 55 of 65 invented English phrases, with 10 held out by fixed per-class index rule. No exact text overlap; the forced top label is correct in 8/10; 9/10 accepted, 7/9 correct among accepted. These small synthetic results are not meaningful estimates of real learner performance; valid reasoning can be misclassified. Test results are recalculated on each load. Model weights are not calibrated probabilities. No student records or user studies were used.

Open the audit panel to examine all held-out rows. Node can require model.js and call evaluate(). The standalone page includes model.js inline; shell.html is the template. Tested in Chromium 1280×900 and mobile simulation 360×800; checked four scenario labels with example inputs, exact operation counts at n=128, unknown input and clear, safe text handling, no network or JS errors, no horizontal overflow. Physical phones and assistive technology not tested.

## AI disclosure
Google Gemini 4 Neon High produced the initial HTML concept, synthetic dataset and Naive Bayes design. ChatGPT Dot refined the HTML, model safety/abstention and added independent exact scenarios, tested the browser workflow and prepared the demo. The entrant approved publishing the source and demo and confirmed solo student eligibility.

Created December 23, 2026 during the ForgeHacks build window. The demo is a sequence of real interface screenshots, not a continuous screen recording.

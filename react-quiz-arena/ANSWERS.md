# React Quiz Arena: Answers

Name:Jude Anthony L. Bagarinao+
GitHub username:Bajudjud

## Part B · Predict, then run
Write each answer BEFORE you run the code. Do not change an answer after you run it:
a wrong prediction with a correct explanation of what really happened still earns 1 point.

P1:B, because <StrictMode> in src/main.jsx runs effects twice during development, sending two fetch('/questions.json') requests.
P2:B, because Vite serves index.html (HTML, not JSON) for the missing /question.json, causing res.json() to throw a syntax error that hits the catch block and dispatches 'failed', rendering Could not load the questions..
P3:C, because 'strat' falls through to the reducer's default: case, which throws new Error('Unknown action: ' + action.type), causing an uncaught error in the Console and blanking the page.
P4:A, because "A string of HTML" is wrong (0 / 120 points), and optionClass checks i === correct first (turning the right option green/teal), then i === answer (turning your chosen option red), and fades the remaining two options.
P5:
P6:
P7:
P8:
P9:
P10:

## Part C · Bug hunt
For each bug: what you saw, why it happened, and how you fixed it.

Bug 1:
Bug 2:
Bug 3:
Bug 4:
Bug 5:

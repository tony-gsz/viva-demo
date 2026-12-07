# Viva demo

Viva won 1st place at the 2026 FEIT Hackathon at the University of Melbourne. We built it for the Airwallex problem statement in a team of 5.

**Try it: https://tony-gsz.github.io/viva-demo/**

## What Viva does

Junior engineers write a lot of code with AI now. The code can be correct while the engineer does not understand it. Viva checks the understanding.

Before an AI-assisted pull request is merged, the junior does a 3-minute defense. Viva asks two questions about the change. How does the core logic work, and why was it built this way. The answers get a score. A senior only looks at the ones that need a second look.

## What I did

I led the pitch and I built this demo. Everything in this repo is my code.

- Plain HTML, CSS and JavaScript. No framework and no build step.
- The backend is simulated in the browser (`js/sim.js`). So the whole flow works without a server.
- The camera and microphone are real. The recording stays in your browser.

The team repo is [here](https://github.com/Hackathon-2026-Flying-Chinese/hackathon-2026). My teammates wrote a real Python backend on another branch after I finished the demo.

## How to use the demo

1. Open the link above in Chrome.
2. Press **Start interview** and allow the camera and microphone.
3. Answer the two questions. You can speak or type.
4. Read the results page. The avatar at the top right opens the portfolio page.

If the first try scores under 70 you can try again with new questions.

## Pages

| Page | What it is |
|---|---|
| `index.html` | The check, the interview and the results |
| `portfolio.html` | Points and understanding score for one engineer |
| `review.html` | The senior reviewer's view with the recording and the transcript |

## What is simulated

The scoring, the GitHub check and the reviewer link are simulated and marked in the UI. The company in the demo, Harbourpay, is made up.

## Run it locally

```bash
python -m http.server 8790
```

Then open `http://127.0.0.1:8790/`. The camera needs localhost or https.

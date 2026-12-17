# Investment Guru

A portfolio app for everyday investors: see all your stocks and funds in plain language, check portfolio health, and run "what-if" scenarios that suggest how to rebalance.

Built at the **JSOMxGS hackathon** at UT Dallas for the challenge *"Navigating the Unknown: Intuitive Portfolio Management & Dynamic Rebalancing for the Everyday Investor."*

<!-- TODO: add 2-3 screenshots (dashboard, what-if scenario, rebalancing result) in docs/screenshots/ -->

## Features

- **Guided onboarding**: pick goals and a risk appetite, no jargon
- **Unified dashboard**: holdings, allocation, and a portfolio health score
- **What-if rebalancing**: scenario analysis with a rebalancing solver (`src/solvers/rebalanceSolver.js`)
- **Live market data** from Yahoo Finance through a small Node server
- **Stock Inspector, Top Stocks, This vs That** comparison tools
- **Guru Ji chat**: an LLM assistant (via OpenRouter) for investment questions
- **Firebase authentication** with protected routes

## My role

I was the team lead in a group of three. I set the product direction and coordinated the build through to the hackathon demo.

## Tech stack

React 18 · Vite · Tailwind CSS · Node.js · Firebase Auth · Yahoo Finance API · OpenRouter

## Run it locally

Requires Node.js 16+.

```bash
git clone https://github.com/CanaBanana96/Investment-Guru.git
cd Investment-Guru
npm install
cp .env.example .env     # add your Firebase and OpenRouter keys
npm start                # http://localhost:5173
```

Or run `./setup-and-run.sh`, which installs and checks everything.

## More detail

The problem statement, full feature list, and architecture diagram are in [SOLUTION.md](SOLUTION.md).

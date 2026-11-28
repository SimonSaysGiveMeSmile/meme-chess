# Meme Chess

Meme Chess is a browser chess game built with Next.js that lets you play against Anthropic Claude models as the AI opponent, for chess players and anyone curious how well large language models play chess.

![Meme Chess in the browser: a chessboard in the starting position, chess clocks for White and Black (AI), the Neural Link settings panel with API key, base URL and model picker, a board theme picker and the move timeline](docs/screenshot.png)

Live demo: https://meme-chess-flax.vercel.app

## Features

- Play White against a Claude model playing Black (the AI opponent)
- Pick the opponent model in the app, from Claude Haiku 4.5 (fast, cheap default) up to Claude Opus models (`src/lib/models.ts`)
- Bring your own Anthropic API key and base URL in the "Neural Link" settings panel; the key is sent with each move request to the app's `/api/ai-move` route, which calls the Messages API
- If the chosen model fails, the server retries with the default model; if that also fails, the AI plays a random legal move
- 10-minute chess clocks for both sides
- Move history ("Timeline")
- Ten board color themes: Official, Dank Meme, Ferrari Red, Cyberpunk, Vaporwave, Minimalist, Deep Forest, Deep Ocean, Luxury Gold, Dark Mode
- Legal-move validation with chess.js; pawns auto-promote to a queen

## How it works / Tech stack

- Next.js (App Router), React, TypeScript, Tailwind CSS
- [chess.js](https://github.com/jhlywa/chess.js) for rules and move validation, react-chessboard for the board
- The client sends the current position as a FEN string to `POST /api/ai-move` (`src/app/api/ai-move/route.ts`); the route asks the selected Claude model for the best legal move in algebraic notation (SAN) and returns it

## Getting started

This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

Install dependencies, then run the development server:

```bash
npm install
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result. Enter your Anthropic API key in the settings panel to let the AI move.

Production build: `npm run build` then `npm run start`.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Project structure

```
src/
├── app/
│   ├── page.tsx              home page (renders the game)
│   └── api/ai-move/route.ts  server route: asks a Claude model for the next move
├── components/
│   ├── GameApp.tsx           board, clocks, game loop
│   ├── SettingsPanel.tsx     API key, base URL, model picker
│   ├── ThemePicker.tsx       board themes
│   └── MoveHistory.tsx       move timeline
└── lib/
    ├── models.ts             list of selectable Claude models
    ├── themes.ts             board color themes
    └── ai.ts                 standalone helper that calls the Messages API directly (not used by GameApp)
```

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.

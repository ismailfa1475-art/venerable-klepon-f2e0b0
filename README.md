# NAABOMMA

A marketing site with an AI-powered product assistant, built with TanStack Start and deployed on Netlify.

## Tech Stack

- **Framework:** TanStack Start (React 19, TanStack Router v1)
- **Build:** Vite 7
- **Styling:** Tailwind CSS 4
- **AI:** TanStack AI with multi-provider support (Anthropic, OpenAI, Gemini)
- **Language:** TypeScript 5.7 (strict mode)
- **Deployment:** Netlify

## Getting Started

Install dependencies:

```bash
npm install
```

Set up your AI provider API key in a `.env` file:

```
ANTHROPIC_API_KEY=your_key_here
# or OPENAI_API_KEY / GEMINI_API_KEY
```

Start the development server:

```bash
npm run dev
```

The app will be available at [http://localhost:3000](http://localhost:3000).

## Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start development server |
| `npm run build` | Production build |
| `npm run preview` | Preview production build |

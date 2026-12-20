# AI Stock Analyst

AI Stock Analyst is a React application that uses Google Gemini to generate an educational analysis of stock fundamentals entered by the user.

**Important:** The current application does not fetch live market data or connect to Yahoo Finance. Users manually enter the stock price, P/E ratio, market capitalization, 52-week range, optional growth and debt metrics, and market sentiment.

## What it does

- Accepts stock and company details through a form.
- Sends the supplied inputs to Google Gemini.
- Displays a generated company overview, strengths, weaknesses, risks, a model-generated recommendation score, and a Buy / Hold / Avoid label.
- Includes an educational-use disclaimer.

The generated score and verdict are model outputs, not validated investment signals or financial advice. Check all inputs and independently verify important information.

## Technology stack

- **Frontend:** React 19
- **Build tool:** Vite 6
- **Language:** TypeScript
- **AI integration:** Google GenAI JavaScript SDK (`@google/genai`)
- **AI model configured in the code:** `gemini-3-flash-preview)

## Project structure

```text
Ai-Stock-Analyst/
├── components/
│   ├── Header.tsx
│   ├── StockForm.tsx
│   └── AnalysisResult.tsx
├── services/
│   └── geminiService.ts
├── App.tsx
├── index.tsx
├── types.ts
├── package.json
├── tsconfig.json
├── vite.config.ts
└── README.md
```

## Run locally

### Prerequisites

- Node.js (LTS recommended)
- npm
- A Google Gemini API key for local testing

### Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/Tousif18/Ai-Stock-Analyst.git
   cd Ai-Stock-Analyst
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Create a `.env.local` file in the project root:

   ```env
   GEMINI_API_KEY=your_gemini_api_key
   ```

4. Start the development server:

   ```bash
   npm run dev
   ```

5. Open the local URL printed by Vite (the current Vite configuration uses port 3000).

## API key security note

The current Vite configuration injects the Gemini key into the frontend bundle through a build-time define. A key used this way can be exposed to anyone who can access the deployed application. Do not use a production or privileged API key with this configuration. For a public production deployment, move Gemini requests behind a backend service and keep the key on the server.

## Deployment

The frontend is a Vite application and can be deployed to static hosting platforms that support Vite builds, such as Vercel or Netlify. Configure the required environment variable for the build, keeping the API-key exposure warning above in mind.

## Disclaimer

This project is for educational and demonstration purposes only. It does not provide financial advice, and its AI-generated outputs should not be used as the sole basis for investment decisions.

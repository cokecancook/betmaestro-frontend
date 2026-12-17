# BetMaestro Frontend

Interactive Next.js product prototype for **BetMaestro** (an EDEM AI Master's interdisciplinary capstone project), allowing users to explore AI-assisted sports analytics strategies, manage a simulated wallet, and track bets.

<img width="1137" height="639" alt="betmaestro" src="https://github.com/user-attachments/assets/aa05de71-18f4-4cb3-82e1-040d1badf1ca" />

## Demo Mode Note

This repository is the standalone Next.js frontend prototype built for product demos and user-flow exploration. Because the companion GCP backend ([betmaestro](https://github.com/cokecancook/betmaestro)) is paused to avoid ongoing cloud costs, this frontend currently operates in self-contained demo mode using local strategy fixtures (`src/data/dummy-bet-strategy.json`).

---

## Features

- **Chatbot Betting Assistant**: Interact with an AI-powered assistant to receive strategy recommendations based on your wallet balance and chosen stake.
- **Wallet Management**: View your simulated balance and top up with a single click.
- **My Bets**: Track simulated placed bets, including teams, odds, results, and returns sorted by game date.
- **User Profile**: Switch between Basic and Premium demo tiers and customize profile details.
- **Theme Toggle & Responsive UI**: Seamless light/dark mode and minimalist card-based navigation across devices.

---

## Getting Started

1. **Clone the repository:**
   ```sh
   git clone https://github.com/cokecancook/betmaestro-frontend.git
   cd betmaestro-frontend
   ```

2. **Install dependencies:**
   ```sh
   npm install
   ```

3. **Set up your environment variables:**
   Create a `.env.local` file in the root directory and add your Gemini API key:
   ```env
   GEMINI_API_KEY=your-gemini-api-key-here
   ```

4. **Run the development server:**
   ```sh
   npm run dev
   ```
   The app will be available at [http://localhost:3000](http://localhost:3000).

## License

MIT
